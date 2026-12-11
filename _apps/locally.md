---
layout: default
title: "Locally: Device Ecosystem"
excerpt: Locally is a cross-platform, peer-to-peer text and file exchange app focused on making data transfer between devices as seamless as possible.
---

# Locally: Device Ecosystem

Locally is a cross-platform, peer-to-peer text and file exchange app focused on making data transfer between devices as seamless as possible. It connects devices on the same local network by default.

Features:
* Transfers never leave the local network — no Internet required by default.
* Instant device discovery.
* Unfinished transfers are saved and can be resumed later.
* Transfers are as fast as your network allows — up to 40 MB/s on some home networks and 80 MB/s on some mobile hotspots.
* Uses Noise_XX_25519_ChaChaPoly_SHA256 protocol for encrypting network traffic.
* Uses Ed25519 for mutual peer authentication.

## Downloads

### Android

[Link to Google Play](https://play.google.com/store/apps/details?id=com.trand.locally).

### iOS, macOS, iPadOS

[Link to App Store](https://apps.apple.com/us/app/send-locally/id6475152818).

### Windows 11, 10

* [Link to Microsoft Store](https://apps.microsoft.com/store/detail/9PK23SM3CJH7?cid=DevShareMCLPCS).
* Portable zip: <a href="/other/Locally-Portable-1.5.18-x64.zip">v1.5.18</a>
* Installer <a href="/other/Locally-Installer-1.5.18-x64.exe">v1.5.18</a>

### Linux

* Arch Linux: <a href="/other/archlinux-locally-1.5.18-1-x86_64.pkg.tar.zst">v1.5.18</a>

#### Debian based (*.deb)

* Ubuntu 24.04: <a href="/other/ubuntu_24.04_locally_1.5.18_amd64.deb">v1.5.18</a>
* Ubuntu 22.04: <a href="/other/ubuntu_22.04_locally_1.5.18_amd64.deb">v1.5.18</a>
* Kubuntu 22.04: <a href="/other/ubuntu_22.04_locally_1.5.18_amd64.deb">v1.5.18</a>

#### Red Hat based (*.rpm)

* OpenSUSE Tumbleweed: <a href="/other/opensuse-tumbleweed-locally-1.5.18-1.x86_64.rpm">v1.5.18</a>

## Help

On some operating systems, you may need to manually open port 37789 to enable device discovery and file reception.

The app encrypts network traffic using the Noise_XX_25519_ChaChaPoly_SHA256 protocol configuration. There is an option to disable it. The encryption setting is synchronized across two devices - the latest setting is applied to both devices.

To elaborate on the details, after the app install or upgrade to the version 1.5.18 an ED25519 keypair is generated and saved in the app's private data dir. This becomes the device's identity, and the DeviceId (PeerId) is derived from the public component of it. The connections use symmetric encryption as per Noise protocol. On each connection a new session keypair is generated and used to encrypt the three step message exchange of constructing a common symmetric secret key. During the three step handshake, the identity key is used to authenticate the peer and sign the static key. When the handshake is complete the channel switches to use the common symmetric secret key, which is known only to the two peers, and yet it has never been transferred during the handshake.

The above is a succinct description of the Noise protocol, with addition of ED25519 identity keypair. This means, knowing that the protocol configuration is Noise_XX_25519_ChaChaPoly_SHA256 you can follow https://noiseprotocol.org/noise.html to get more details on the encryption.

## A note for French users

The app is not available for you on Apple devices, I'm sorry. This is temporary though. Since the new version brings encryption, I have to write a declaration for your country, which has to be reviewed by Apple. The former part is done, the latter is still in the process. I'll enable the app for France as soon as Apple completes the review.

### Known operating systems that need manual port opening

1. OpenSUSE Tumbleweed connected to mobile Hotspot network.

    ```
    sudo firewall-cmd --zone=public --add-port=37789/tcp
    sudo firewall-cmd --zone=public --add-port=37789/udp
    ```

    or manually search for _firewall_ in your application menu and open the port 37789.

Even with restrictive firewall rules, the app can still discover other devices and exchange files — as long as the other device allows incoming connections.

## Contact

<p><a href="mailto:nicktrandafil@gmail.com">nicktrandafil@gmail.com</a></p>

## Gallery

<!-- iOS Screenshots Section -->
<h2 style="text-align: center;">iOS</h2>
<div class="screenshot-row">
  <div class="phone-frame">
    <img src="/assets/images/ios_nearby_devices.png" alt="Nearby Devices">
  </div>
  <div class="phone-frame">
    <img src="/assets/images/ios_chat.png" alt="Chat">
  </div>
  <div class="phone-frame">
    <img src="/assets/images/ios_settings.png" alt="Settings">
  </div>
</div>


<!-- Android Screenshots Section -->
<h2 style="text-align: center;">Android</h2>
<div class="screenshot-row">
  <div class="phone-frame">
    <img src="/assets/images/android_nearby_devices.jpg" alt="Android Nearby Devices">
  </div>
  <div class="phone-frame">
    <img src="/assets/images/android_chat.jpg" alt="Android Chat">
  </div>
  <div class="phone-frame">
    <img src="/assets/images/android_networks.jpg" alt="Android Networks">
  </div>
</div>


<!-- macOS Screenshot Section -->
<h2 style="text-align: center;">macOS</h2>
<div class="screenshot-row">
  <div class="phone-frame">
    <img src="/assets/images/macos.png" alt="macOS Screenshot">
  </div>
</div>


<!-- iPad Screenshot Section -->
<h2 style="text-align: center;">iPad</h2>
<div class="screenshot-row">
  <div class="phone-frame">
    <img src="/assets/images/ipad.png" alt="iPad Screenshot">
  </div>
</div>

<!-- Linux Screenshot Section -->
<h2 style="text-align: center;">Linux</h2>
<div class="screenshot-row">
  <div class="phone-frame">
    <img src="/assets/images/linux.png" alt="Linux Screenshot">
  </div>
</div>

