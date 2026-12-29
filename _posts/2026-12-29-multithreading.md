---
layout: default
title: "Multi-threading from an ordering perspective"
excerpt: "The operations ordering breaks when a program has more than one thread. The second thread can peek into the behind scenes of what is going on in the first thread and observe the effects that otherwise wouldn't be observable in the program..."
---

# Multi-threading from an ordering perspective

When you use higher level abstractions, for example mutexes, channels, or semaphores, you think about critical sections, avoiding data races, and minimizing race conditions. But these are built on top of an ordering abstraction. I'll try to explain what the ordering is, and give an example of how knowing it can be useful.

I was introduced to multi-threading later in my career, when I had already established an intuitive understanding of how programs work: instructions are executed one by one; each following instruction sees results of the previous instruction.

This is a imperative thinking.

In an imperative program the instructions are perfectly sequenced only on the surface. There is a contract that a PL promises. This contract usually coincides with what is intuitively expected from a program. The compiler takes care of implementation details in such a way that on the one hand it adheres to the PL contract and on the other hand it generates efficient CPU instructions. The compiler can reorder operations and use values from the registers, thus avoiding expensive memory reaches, as long as this doesn't affect the observable behavior.

For example I have:
```
x = a + b;
y = c + d;
```
The operations have a particular order - x, then y - but they can be reordered, because the program doesn't depend on the order. When the compiler can determine that such a reordering can improve the program it'll do it. But we can never observe these kinds of reordeings:
```
x = a + b;
cout << x << y;
y = c + d;
```
In the above program we'll always see 'x' have the new value and 'y' the old one.

The program can be generated differently depending on whether there is an observer or not. This reminds the quantum physics a little bit, doesn't it?

Even though under the hood things can be unordered, we always get what we expect to get as per the PL contract about sequential nature of operations.

This PL contract breaks when a program has more than one thread. The second thread can peek into the behind scenes of what is going on in the first thread and observe the effects that otherwise wouldn't be observable in the program. As I said, the compiler can reason about instruction dependencies and implement the contract (maintain the observable effects right, and reorder behind the scenes for faster code) within one thread, but it can't prevent the second thread seeing these "behind the scenes shenanigans", not without the programmer's manual help.

What does exactly mean the programmer's manual help? There are certain operations (atomic operations) that prevent these reorderings and establish a point of reference across two threads. The latter ones are called synchronization points and they denote a single common event across two threads relative to which you can reason about other events.

Mutexes implicitly establish such synchronization points and prevent reordering out of the critical section and across it, but we usually don't think in these lower level details, and only keep in mind that mutexes grant exclusive access to the critical section, which is usually enough, which means that a mutex is a good abstraction.

When I say operations or events, I mean reads and writes.

I have a different native language than English. One of the most puzzling parts of English grammar were the verb tenses. For example, the past perfect tense talks about an action that happened before another action in the past. 

> The train had already left when I arrived at the station.

The reference action here is similar to a synchronization point between two threads. We can reason about events in other threads only relative to the synchronization points. While in real life we can pick any past event and reason about other events relative to it, in multi-threaded programming we can only pick certain types of events from other threads relative to which we can reason about ordering. In fact we intentionally put such special operations in places of interest in order to establish temporal relationship across two threads. Me coming to the English language world and having hard time learning that it is required to use special forms of verbs in order to establish temporal relationships between two actions is similar to a programmer coming to muti-threaded programming world and learning that he needs to put certain special operations in order to establish temporal ordering across two threads. In my native language these orderings are inferred from contextual cues combined with adverbs and conjunctions. In English you have to use special forms of past tense. 

In Figure 1 the two operations 'op2' establish synchronization point. In thread 1 the 'op2' is an atomic release operation, while in the second thread an atomic acquire operation. You can read about these special kinds of operations [here](https://en.cppreference.com/cpp/atomic/memory_order).

<figure>
  <img src="/assets/images/synchronizes-with.jpg" alt="Synchronizes-with">
  <figcaption><strong>Figure 1: </strong>Synchronizes-with</figcaption>
</figure>

Before I show a practical example, lets first make order in our own terms.

A CPU has several parallel physical cores with their own L1 cache. The cores share L2 cache, L3, cache, and the memory. Obviously, when you change something in the local cache L1, these changes need to propagate to the L2, L3, and eventually to the memory. The order in which these changes can propagate may be different for different cores. So, these discussed ordering rules are an abstraction that tries to control the order of value propagations across caches.

The example. Imagine a stream, for example a TCP stream of bytes. Imagine you have to multiplex this stream. In other words, have many logical streams over one physical stream.

To implement this you have to assign each message an ID, a stream ID. The straightforward approach to drive the messages is to spawn a thread that would read messages, parse IDs, and delegate the messages to the appropriate virtual stream. There has to be some kind of actor in this approach. But there is a different approach, not necessarily better, but which can be more convenient. I call this approach hot potato. A virtual stream reads a message, if the message is his, it consumes it, if not, it hands it over to the appropriate stream and continues reading until it gets his message. There can be only one active reader, and it can be any of the virtual streams. This approach doesn't have to spawn an additional thread. Here there is no actor. The stream that tries to read or write first does all the job until his own job has been completed. This lack of necessity to manage a thread was a better suit for me in a project.

So, below is an exempt of the most interesting part of the example. You can explore the full example [here](https://github.com/nicktrandafil/hot-potatoe).

```cpp
void read(std::vector<uint8_t>& buf, uint32_t id) {
    // We need to see a `hop` value not older than a `queue` value.
    uint32_t hop2 = hop.load(memory_order::relaxed); // can't be reordered after unlock (1)

    // We find and remember our queue. It can't change across the call to `read`.
    Queue* my_bytes_queue = nullptr;

    while (true) {
        {
            auto const lock = std::lock_guard{m}; // lock (1)

            if (!my_bytes_queue) {
                auto const it = stash.find(id);

                // we can't read without subscribing; subscribing creates the entry;
                // we can't read past unsubscribing; unsubscribing removes the entry;
                assert(it != stash.end());

                my_bytes_queue = &it->second;
            }

            if (!my_bytes_queue->queue.empty()) {
                buf = my_bytes_queue->queue.front();
                my_bytes_queue->queue.pop_front();
                --my_bytes_queue->size;

                // Since the thread that relinquishes the turn notifies only one thread, we need to pass this notification downstream when we are not going
                // to use our turn.
                hop.notify_one();

                return;
            }

            // unlock (1) synchronizes-with (2)
        }

        auto const my_turn = !turn.exchange(true, memory_order::acquire); // (4)
        LOCALLY_SCOPE_EXIT {
            if (my_turn) {
                turn.store(false, memory_order::release);
                hop.fetch_add(1, memory_order::release); // synchronizes-with (3) and (4)
                hop.notify_one();
            }
        };

        if (my_turn) {
            // Other thread may have put a message for us after the check (1).
            // We use queues only when they are locked. We can read the emptiness here without locking though, because since we have the `turn`, there is nobody to modify it concurrently.
            // Note, this is not a concurrent access to `stash`, it is a concurrent access to a value within it, and values in an `unordered_map` are never invalidated, unless they are removed.
            // We see the queue modification thanks to (4).
            if (!my_bytes_queue->queue.empty()) {
                continue;
            }

            while (true) {
                io.read(buf);
                std::array<uint8_t, 4> id_bytes;
                std::copy_n(buf.data(), 4, id_bytes.begin());
                auto const id2 = byteswap(bit_cast<uint32_t>(id_bytes));
                buf.erase(buf.begin(), buf.begin() + 4);

                // We got our value, exit.
                if (id2 == id) {
                    return;
                }

                auto lock = unique_lock{m}; // (2)
                auto const it = stash.find(id2);
                if (it != stash.end()) { // The stream might have unsubscribed.
                    it->second.queue.push_back(Bytes(buf.begin(), buf.end()));
                    atomic_ref(it->second.size).fetch_add(1, memory_order::relaxed); // (4)
                    lock.unlock(); // synchronizes with lock (1)
                    hop.fetch_add(1, memory_order::release); // synchronizes-with (3)
                    hop.notify_all();
                }
                buf.clear();
            }
        } else {
            while (true) {
                hop.wait(hop2, memory_order::acquire); // (3)
                ++hop2;

                if (!turn.load(memory_order::relaxed))
                    break;

                if (atomic_ref(my_bytes_queue->size).load(memory_order::relaxed) > 0) // happens-before
                    break;
            }
        }
    }
}
```

The example has naive benchmarks that show that hot potato has about ~4 times improvement over the simpler approach (with an actor) in throughput and latency on x86_64, and about 15% improvement on an M1 arm chip. As I said, I had a different motivation for writing hot potato, but it is still curious to see the benchmarks.

I'm not sure the hot potato implementation is correct though. It looks correct to me, and it passes the tests, but I still don't feel 100% fine about it because my knowledge in this area is limited and the tests are subject to race conditions. In this case, and similar cases I try to have a way out lest the implementation enter an unintended path. For example in this case in the production code I have a stream closing member function, which sets a closed flag, increments hop, and signals all threads. This is a protection from dead-locks. In general, when it comes to testing multi-threaded algorithms there are two approaches. The first one is to abstract away the threading implementation and provide a specialized one for tests. The specialized threading would provide control over thread scheduling and the tests would test different combinations of thread wake-ups across all sleep points. This approach gets more complex if the algorithm relies on atomics and ordering. Anyways, this approach assumes that the programmer doesn't have gaps in his knowledge, therefore this approach rather tests accidental errors. But you don't know what you don't know, and his is exactly how I feel about ordering rules. So, this approach can be completed by fuzz testing. You don't substitute anything, but try to construct a randomized test and run it for significant amount of time or input.

Here are some highlights worth mentioning.

In the memory ordering in C++ there is this concept of the 'read' value. `x.load()` doesn't return the current (last) value, it rather returns a value. Values of the variables around this load are contingent on this exact read value. Read-modify-write operations are exception to this - they read the last value in the modification order of a variable. Here `auto const my_turn = !turn.exchange(true, memory_order::acquire);` we have a read-modify-write operation, thus when we do `io.read(buf);`, there are no yet unobserved messages from the `io`. What does this mean behind the abstraction is that by the time a cached value has been propagated to a different core, the variable might have a new value in the original core. Memory ordering tries to capture and propagate dependent values together when writes and reads have release-acquire relationship.

When there exists an `atomic_ref` around a variable all reads and writes to the variable should happen through that or other `atomic_ref`, else is UB. The standard has stronger requirement for accessing subobjects but we don't have that situation here. In our implementation atomic and non-atomic accesses to the `size` are sequenced by a `mutex`.
