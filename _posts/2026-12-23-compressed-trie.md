---
layout: default
title: "Compressed Binary Trie"
excerpt: "The idea that ByeTrie uses to improve UnibitTrie is very common. Batching..."
---

# Compressed Binary Trie

A trie is a key-value data structure providing an additional search operation that looks not only for exact keys but also for their prefixes. This operation is commonly referred to as `match_longest` or LPM (Longest Prefix Match).

In networking applications, especially in ones that deal with routing, this operation is very useful. For example, routers try to use the most specific route when forwarding a packet. Routers don't contain distinct route information for each existing IP address in the world, but rather for networks. So they use this kind of data structure to map a network (CIDR) to route information. When a packet tries to reach 192.168.1.100, the router will use this LPM to find a route for this IP address, and the result will be 192.168.1.96/28 if the router contains these three records: 192.168.1.0/24, 192.168.0.0/16, 192.168.1.96/28.

In the title the word 'binary' means that the data structure doesn't semantically interpret the data any further than its binary form. The data structure uses integer keys and implements the prefix operator on their binary forms. For example prefix of length three of the key `0b11010` is `0b110`. This is sufficient to form relations between CIDRs and IP addresses. To return to the earlier example, if you compare 192.168.1.100 and 192.168.1.96/28 in their binary forms then you'll see that the latter is the prefix of length 28 of the former. Although ByeTrie works on raw bytes in the interface, it is not very hard to adapt the data structure to work with CIDRs. In fact, the project contains such an adapter for `boost::asio::ip::network`.

[ByeTrie](https://github.com/nicktrandafil/bye_trie) is an efficient C++ implementation of such a data structure. I'll walk through the internals of it, but first I'll build a simple trie - UnibitTrie. It will demonstrate the basic algorithm behind all tries more plainly.

The [UnibitTrie](https://github.com/nicktrandafil/unibit-trie) data structure is a binary tree, where each node represents a single bit of a CIDR, see Figure 1. Here the word binary means binary tree data structure - each node has at most two children. UnibitTrie works with integers in their binary form too.

<figure>
  <img src="/assets/images/bits-trie.png" alt="A binary trie">
  <figcaption><strong>Figure 1: </strong>A binary trie for IP prefixes</figcaption>
</figure>

Here's how the LPM algorithm works:

* Start at the root node.
* Read the next bit of the IP prefix (CIDR).
    * If the bit is 0, move to the left child.
    * If the bit is 1, move to the right child.
* Repeat this process for each bit in the IP prefix.
* At each step, remember the node if it contains a value.
* Stop when no more child nodes exist, or the prefix is exhausted.
* Return the most specific matching prefix (the last recorded node with a value).

> ...remember the node if it contains a value...

A node might not be associated with a value. This kind of nodes are called stubs and they exist to maintain the structure of the trie.

It is good to to minimize the amount of stubs in the trie to reduce memory overhead. Therefore I'll compress consecutive stubs in the middle of branches. To simplify the implementation I'll store the prefixes in the nodes.

Figure 2-a presents a trie that contains one value and doesn't employ compression, Figure 2-b presents a trie that contains the same value but employs compression, and Figure 2-c presents a trie that adds one more value to the trie from Figure 2-b.

<figure>
  <img src="/assets/images/bits-trie-compressed.png" alt="Compression demonstration">
  <figcaption><strong>Figure 2: </strong>Compression demonstration</figcaption>
</figure>

Here is a exempt from the implementation of such a simple trie:

```cpp
template <class T>
struct Node {
    std::array<Node*, 2> branches;
    Node* parent;
    Prefix prefix;
    std::optional<T> value;
};

template <class T>
class Trie {
    ...
     std::pair<DfsIterator<T>, bool> insert(Prefix const& prefix, T&& value) {
        auto node = &root;
        find_leaf(node, prefix);
        extend_leaf(node, prefix);

        if (node->value) {
            return std::pair{DfsIterator{node}, false};
        } else {
            node->value = std::move(value);
            return std::pair{DfsIterator{node}, true};
        }
    }

    DfsIterator<T> match_longest(Prefix const& prefix) noexcept {
        auto node = &root;
        Node<T>* longest = nullptr;
        find_leaf(node, prefix, [&](auto node) {
            if (node->value) {
                longest = node;
            }
        });
        if (node->value && node->prefix == prefix) {
            return DfsIterator<T>{node};
        } else if (longest) {
            return DfsIterator<T>{longest};
        } else {
            return end();
        }
    }

    /// \post one of: (1) `node` is exact match with `prefix`, (2) `node` is prefix of `prefix` (3) `prefix` is prefix
    /// of `node` (4) neither
    template <class F = Noop>
    void find_leaf(Node<T>*& node, Prefix const& prefix, F&& on_each = Noop{}) {
        while (length(node->prefix) < length(prefix) && node->prefix == truncate(prefix, length(node->prefix))) {
            on_each(node);
            if (auto const branch = node->branches[bit_at(prefix, length(node->prefix))]) {
                node = branch;
            } else {
                break;
            }
        }
    }

    /// \note we refer to the post conditions of `find_leaf`
    void extend_leaf(Node<T>*& node, Prefix const& prefix) {
        // (1)
        if (node->prefix == prefix) {
            return;
        }

        auto const l = common(prefix, node->prefix);

        // (2)
        if (l == length(node->prefix)) {
            auto const new_node = new Node{
                    .branches = {},
                    .parent = node,
                    .prefix = prefix,
                    .value = {},
            };
            node->branches[bit_at(prefix, l)] = new_node;
            node = new_node;
            return;
        }

        // (3) or (4)

        auto const new_node = new Node{
                .branches = {},
                .parent = node->parent,
                .prefix = truncate(prefix, l),
                .value = {},
        };

        if (node->parent) {
            auto const b = bit_at(node->prefix, length(node->parent->prefix));
            node->parent->branches[b] = new_node;
        }

        node->parent = new_node;

        new_node->branches[bit_at(node->prefix, l)] = node;

        if (l == length(prefix)) { // (3)
            node = new_node;
        } else { // (4)
            node = new_node->branches[bit_at(prefix, l)] = new Node{
                    .branches = {},
                    .parent = new_node,
                    .prefix = prefix,
                    .value = {},
            };
        }
    }
    ...
};
```

It should be enough for understanding the LPM algorithm, but if it isn't then here is the full implementation with tests: https://github.com/nicktrandafil/unibit-trie/tree/main.

Now I'll return to the ByeTrie.

The implementation is based on the paper [Tree Bitmap : Hardware/Software IP Lookups with Incremental Updates](https://cseweb.ucsd.edu/~varghese/PAPERS/ccr2004.pdf).

The idea that ByeTrie uses to improve UnibitTrie is very common. Batching. Instead of one bit of information a node holds many bits of information. This reduces meta data per useful data. It also reduces the amount of memory accesses performed to retrieve a value. ByeTrie is a multiway tree.

The size of batching is determined by the parameter _stride_. It specifies the amount of bits of a prefix stored in a node. The parameter is configurable at compile time with the optimal default five. It will later be clear why I think five is optimal in terms of memory and time complexities for 64 bit processors.

The basic principle of ByeTrie is the same as in UnibitTrie, which is, they both walk from the start of the prefix towards the end while using one bit (or several bits) to dispatch further down.

With _stride=5_ a node can hold 31 values and 32 branches at most. The formulas for general case are: Vs=2^stride - 1, Bs=2^stride correspondingly, which will be self evident in a moment.

A node consists of two bitmaps - values bitmap and branches bitmap, and one pointer to a heterogeneous dynamic array. The bitmaps are metadata that help to interpret the content of the dynamic array. A bit in the values bitmap denote whether a value at the bit's position is present or not. The branches bitmap work in the same way, but there is a difference in how the bimaps are indexed (how the slice interpreted as a position and how that position is organized in the bitmap).

Imagine we chunk a real prefix into pieces of size _stride_. The last piece (leaf) may be incomplete and may be of _stride_ possible sizes. For _stirde_=5 it can be 'x', 'xx', ..., 'xxxxx'. The values bitmap encodes this information while the branches bitmap doesn't, because there are no branches on leaves.

To index into branches bitmap we simply interpret the integer value of the slice as position in that bitmap. In terms of bit operations: `bitmap & slice.value()`. The size of the branches bitmap is 32.

Indexing into values bitmap is a little bit more complicated, since the slice varies in length. To accommodate this, the values bitmap is partitioned into as many sections as many variants of slice length there may exist. For _stride_=5 it is 5. We index first into the section using the slice length and then we index within the section in the same way as we do for branches bitmap. This two step indexing can be combined into one step by summing all section sizes before the section of interest and the index within the section of interest. In terms of bit operations for _stirde_=3 it can be explained as:

```cpp
if slice.len() == 3 {
    bitmap & (6 + slice.value()) // there are two prefixes of length 1, four of length 2
} else if (slice.len() == 2 {
    bitmap & (2 + slice.value()) // there are two prefixes of length 1,
} else /* slice.len == 1*/ {
    bitmap & (0 + slice.value()) // this section is located at the beginning of the bitmap.
}
```

The size of values bitmap for _stride=5 is 2^1 + 2^2 + 2^3 + 2^4 + 2^5 = 62 bits.

There are two details in the indexing that don't work well. Look how disproportionate the sizes of the bitmaps are - 32 and 62 bits. We'd have to use a 128-bit integer as storage and as a result would waste 34 bits due to alignment rules. The second problem is that our nodes don't consider the zero length prefix `0/0`. We could handle this by having an extra variable and an `if` condition, but there is another way that solves the both problems.

We elevate the special case of zero-length prefix to a general case by adding a section of size one to the values bitmap at the beginning. Now any node can store zero length prefixes. Then we remove the last section from the end of the bitmap. As a result, nodes can accommodate slices of [0.._stride_-1] bits long. To accommodate slices of _stride_ bits long we need one extra level of nodes. Remember when we chunked a prefix we determined that the last chunk could be of any of the five sizes. With this trick the prefixes that have five bits long last chunks will be pushed to the next level and will be stored in the first section of the values bitmap, which is dedicated to zero length prefixes. To reach that next level we will use up the five bit long chunk to index and branch down to the next level, so at the next level the prefix will be exhausted and will have length zero.

Thus, the length of the values bitmap with _stride=5_ become 2^0 + 2^1 + 2^2 + 2^3 + 2^4 = 31. `uint64_t` can accommodate both bitmaps and we only waste one bit. There are potential optimizations that can use this bit. To summarize, at the expense of having one additional level we reduced the the size of the backing storage for the bitmaps.

The bitmap says "yes, there is value associated with this slice", but how do we get this value? We need to get it from the heterogeneous dynamic array. The storage of the array is at ``ErasedNode<N>* children;` and the interface through which we work with the array is `NodeVec<N>`. There are two reasons for having this custom container type, but there comes no reason to my mind as to why the interface should be separated from the storage, maybe this should be refactored.

The first reason is to be able to distinguish a value from a branch without any additional tag field. The storage is partitioned into two sections. In the first section, which is located at the beginning of the storage are placed branches, and in the second section - values. We know how many branches there are in the node from the external bitmap, so the second section begins at the offset `pointer + branches_count`.

The second reason is to have cumulative offset compression as part of the container. You see, we address items in the array by their index, and this compression eliminates empty slots. For example, we insert a slice '1/1'. If we were to use a `std::vector`, we'd have to allocate two elements and put the slice under index 1 leaving the first element empty. This would be a waste of space. But we know how many slices there are before the index that we are inserting. We know that by counting 1s in the bitmap before that position:
```cpp
unsigned before(Stride<N> x) const noexcept {
    return popcount(((u1 << x.value()) - 1) & inner);
}
```
Instead of using the index 1, we use the index 0. This is cumulative offset compression. When a new element inserted in the middle, then all elements past that element are rotated by one to the right:
```cpp
class NodeVec {
    template <class Alloc>
    ErasedNode<N>* insert_branch(unsigned i, Node<N> branch, Alloc& alloc) noexcept(noexcept(alloc.realloc(MemBlk{}, 0))) {
        assert(i <= branches_count);
        auto const old_size = inner.size() * sizeof(ErasedNode<N>);
        auto const new_size = old_size + sizeof(ErasedNode<N>);
        auto const blk = alloc.realloc(MemBlk{inner.data(), old_size}, new_size);
        branches_count += 1;
        inner = std::span{static_cast<ErasedNode<N>*>(blk.ptr), inner.size() + 1};
        std::rotate(inner.begin() + i, inner.end() - 1, inner.end());
        inner[i].node = branch;
        return inner.data();
    }
...
};
```

The snipped above, which inserts a new branch, reallocates new block and then uses `std::rotate` to shift the elements. Invariant:
1. `ErasedNode<N>* ptr` supplied to this object when the ByeTrie is empty is `nullptr`;
2. `insert_branch` uses `std::realloc` to allocate some memory, which produces arrays of objects.
3. Subsequent `NodeVec` objects will always be supplied either `nullptr`s or arrays of objects. So, using `std::span` here is correct.
4. The array elements are required to be trivially copiable, so the values are valid after `std::realloc`.

In the below image are shown two states. The first is after insertion of '0b010001/6', and the second one after insertion of '0b0101//4'.

<figure>
  <img src="/assets/images/bye-trie-nodes.jpg" alt="Internal node states">
  <figcaption><strong>Figure 2: </strong>Compression demonstration</figcaption>
</figure>

Note following part captured in the Figure 3. You can see how the storage holds a value (`y`) and child node (`Node<N>`). This is implemented via `enum ErasedNode`.

<figure>
  <img src="/assets/images/heterogeneous-storage.jpg" alt="The dynamic array has two objects of different types">
  <figcaption><strong>Figure 3: </strong>Heterogeneous dynamic array</figcaption>
</figure>

Now, that we understand better the internals of the data structure, it is easier to intuitively feel how much more performant this data structure is compared to the simpler UnibitTrie. Algorithmically, for _stride_=5, this should reduce the memory accesses by five times, because when searching for a 32bit key we access only 7 nodes and one values array, compared to accessing 32 nodes in case of UnibitTrie. Although other operations in ByeTrie are more costly, we ignore them in the estimation because the cost of memory accesses dominates.

Estimating memory complexity is more tricky. Lets consider both tries with 32bit keys, 64bit values, and 1'000'000 IPs. We will give two estimates per trie: min and max, because, in case of UnibitTrie the values may reside on leafs or intermediate nodes, which depends on key values; in case of ByeTrie, the values may be packed in one node or require a dedicated node, which also depends on key values. The more close keys are to each other the better packing happens in both tries. With the internet IPs, I guess the estimation is much closer to min, because they are not random integers.

Lets start with UnibitTrie. It will have 19 levels for min estimation and 20 levels for max estimation. In min estimation the intermediate nodes hold as many values as possible. Thus, ~500K values will reside on leaves and ~500K in intermediate nodes, so in total 1M nodes. A node uses 8 bytes (due to alignment) for the key, 16 bytes for children pointers, and 16 bytes for the value (due to alignment). 40 bytes per node * 1M = 38MB. Max estimation would be twice as much ~ 76MB.

The ByeTrie will have 7 levels (32 / 5) regardless of packing. The intermediate nodes have no values and the leaves have no children pointers (this is true for IPs, but not CIDRs). In min estimation all leaves are packed fully, so the level 7 has 1M / 31 = 32258 nodes. In max estimation each value resides on its own node, so the level 7 has 1M nodes. Lets estimate the amount of intermediate nodes.

```
Max nodes the level can accommodate | min                                                 |  max
32^0=1                              | 1     * (8 + 8 + (8 * 32)) = 272                    |  1       * (8 + 8 + (8 * 32)) = 272
32^1=32                             | 32    * (8 + 8 + (8 * 32)) = 8704                   |  32      * (8 + 8 + (8 * 32)) = 8704
32^2=1024                           | 1008  * (8 + 8 + (8 * 1))  = 24192                  |  1024    * (8 + 8 + (8 * 32)) = 278528
32^3=32768                          | 1008  * (8 + 8 + (8 * 1))  = 24192                  |  31250   * (8 + 8 + (8 * 32)) = 8500000
32^4=1048576                        | 1008  * (8 + 8 + (8 * 1))  = 24192                  |  1000000 * (8 + 8 + (8 * 1))  = 24000000
32^5=doesn't matter                 | 1008  * (8 + 8 + (8 * 32)) = 274176                 |  1000000 * (8 + 8 + (8 * 1))  = 24000000
32^6=doesn't matter                 | 32258 * (8 + 8 + (8 * 31)) = 8516112                |  1000000 * (8 + 8 + (8 * 1))  = 24000000
-------------------------------------------------------------------------------------------------------------------------------------------------
                                                                   8871840 bytes or 8.4M                                    80787504 bytes or 77M
```

Note, that in min estimation, 1008 nodes are enough to produce 1M branches, which is reached at level 2, therefore we fix that value. The similar reasoning is applied in max estimation. We use `(8 * 32)` when a node has 32 branches, `(8 * 1)` when it has 1 branch, and `(8 * 31)` when it has 32 values.

The project also has benchmarks and they approximately support these theoretical calculations. Internet's 900K CIDRs consume about 6M of RAM. I don't have benchmarks for exacat this UnibitTrie, but I've seen some benchmarks on a similar implementation, that showed the RAM consumption around 80-90MB.

To summarize, ByeTrie uses:
* cumulative offset compression to avoid allocating branches and values that do not exist;
* `std::realloc` to mitigate copying values due to insertion in the middle of a vector;
* `void*` for type erasure in different contexts (heterogeneous vectors, memory recycling in the destructor to avoid allocating and be `noexcept`);
* placement new, `std::start_lifetime_as`, and `std::bit_cast` to prevent UBs due to the type erasure.
