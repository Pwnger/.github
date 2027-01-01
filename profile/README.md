<div align="center">

<img src="icon.svg" width="112" alt="">

# Pwnger

**A private messenger over Tor, without accounts and without servers of its own.**

**English** | [Русский](https://github.com/Pwnger/.github/blob/main/profile/README.ru.md)

[How it works](https://github.com/Pwnger/core/blob/main/docs/architecture.md) · [Comparison](https://github.com/Pwnger/core/blob/main/docs/comparison.md) · [Limits](https://github.com/Pwnger/core/blob/main/docs/limits.md) · [Privacy policy](https://github.com/Pwnger/core/blob/main/PRIVACY.md) · [Security](https://github.com/Pwnger/core/blob/main/SECURITY.md)

</div>

---

Your device is a service in the Tor network, and messages go straight from one device to the other. An identity is 24 words made on the device: no phone number, no email. Without the internet messages go over Wi-Fi and Bluetooth, through people nearby.

## How it works

<p align="center"><img src="protocol.svg" width="820" alt="How a message travels"></p>

## Highlights

- **Hybrid encryption.** ML-KEM-1024 and ML-DSA-87 together with P-384, AES-256-GCM and SHA-384. Keys are renewed as the conversation goes on.
- **Only Tor.** The client is [arti](https://gitlab.torproject.org/tpo/core/arti), built in. It writes no state to the disk: only the chosen entry relays are kept, in the encrypted database. It knows a few bridges for blocked networks, and you can add your own.
- **No accounts and no servers of the project.** Nobody holds a list of who talks to whom; what can still be guessed from the time of traffic is in [Limits](https://github.com/Pwnger/core/blob/main/docs/limits.md). A mailbox for the time you are offline is optional and runs on a Linux computer of yours.
- **Works without the internet.** Messages pass through other people's phones, which cannot read them but do see the address each one goes to.
- **Text, voice, photos, video, files up to 256 MB, places, stories, checklists, stickers and sets of them, groups up to 32 people, channels.**
- **Translation on the device.** Messages in 59 languages; nothing leaves the device.
- **View once, disappearing messages, hidden chats, a duress password, an encrypted backup.**

## Repositories

| Platform | Repository | What it is |
|---|---|---|
| **Android** | [android-client](https://github.com/Pwnger/android-client) | APK for Android 10 and newer |
| **Linux** | [linux-client](https://github.com/Pwnger/linux-client) | deb, rpm, AppImage, Flatpak, Snap for x86_64 and aarch64; a window, also for phones, and a console |
| **Windows** | [windows-client](https://github.com/Pwnger/windows-client) | installers for x64 (Windows 10 1809 and newer) and Arm64 (Windows 11); no Bluetooth yet |
| **macOS** | [macos-client](https://github.com/Pwnger/macos-client) | dmg for Apple silicon, macOS 15 and newer; no Bluetooth yet |
| **iOS** | [ios-client](https://github.com/Pwnger/ios-client) | in work |
| **Core** | [core](https://github.com/Pwnger/core) | protocol, encryption, network |
| **Mailbox** | [core, a guide](https://github.com/Pwnger/core/blob/main/docs/mailbox.md) | keeps mail while you are offline, on a Linux computer of yours |
| **Stickers** | [stickers](https://github.com/Pwnger/stickers) | [the page](https://pwnger.github.io/stickers/) that makes sets of stickers from photos, GIFs and videos |

> [!IMPORTANT]
> There has been no external security audit. Do not rely on Pwnger where a mistake can cost somebody their safety.
