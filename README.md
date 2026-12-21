# ZeroID · Secret Chat

**[Start a chat in your browser](https://connect.vovakirdan.ru/) · [Download for Windows or Linux](https://github.com/vovakirdan/ssc/releases/latest) · [На русском](README.ru.md)**

ZeroID is a private chat for two people. Send one invitation link, compare a code and talk without creating an account. Either person can use a browser on a phone or computer. The desktop app can also connect by QR code.

![A temporary chat with a countdown, reactions and a shared route file](screenshots/chat-v4.png)

*The interface is in Russian. The screenshots use a sample conversation.*

## Start a temporary chat

1. Open [Secret Chat](https://connect.vovakirdan.ru/) and select **Создать чат** (Create chat). Keep the tab open.
2. Send the link privately to one person. They have **5 minutes** to select **Войти** (Join). Opening the preview alone leaves the invitation available.
3. **Compare the entire code** in person or over a call where you recognise the other person. If any part differs, leave and start over. Both people must confirm the match before they can send messages.

The countdown shows how much of the **one-hour session** remains. To leave early, use the arrow or **Выйти** in the header and confirm. Refreshing or closing the tab ends your session. You cannot reopen the link to recover the conversation.

<p align="center">
  <img src="screenshots/web-v4.png" width="62%" alt="Create a chat in the browser">
  <img src="screenshots/mobile-v4.png" width="28%" alt="Light theme on a phone-sized screen with the exit arrow and timer">
</p>

## Messages and files

- Send text, photos, videos and files up to **100 MiB each**. Photos and voice messages up to **5 MiB** can arrive automatically. Other attachments require acceptance. Each chat has a **200 MiB** attachment buffer. Save anything you need before leaving.
- Record up to **5 minutes** of audio, listen back, then send or discard it. Hiding the window stops recording. Received audio never plays automatically.
- Pick one of six reactions per message. The random name above incoming messages is a local nickname for this conversation. It tells you nothing about the other person's identity.
- Switch between light, dark and system themes. Use the eye icon to hide the conversation and the info icon to read about encryption.

**Check files before sharing.** ZeroID preserves the bytes it receives from the file picker. Photo metadata can reveal location, time, date or identity.

## Desktop connections

Download the x64 archive for your system from [Releases](https://github.com/vovakirdan/ssc/releases/latest). Extract it and run `ssc.exe` on Windows or make `ssc.AppImage` executable and run it on Linux. Each archive has a matching SHA-256 file. Both participants need protocol v4 clients (0.4.x). Invitations from 0.3.x are incompatible.

<details>
<summary>See the desktop connection options</summary>

![Desktop connection screen with link, temporary chat and manual QR options](screenshots/desktop-v4.png)

</details>

| Who is joining? | Choose on desktop |
| --- | --- |
| Someone with a browser | **Временный чат без установки** creates the temporary link described above. |
| Another desktop user | **По короткой ссылке** exchanges the connection details automatically. |
| Two desktop users exchanging details manually | **Создать приглашение** and **Принять приглашение** let you share the offer by QR or text and send the answer back. |

Temporary rooms include limited guest access to the project's TURN relay. For ordinary desktop connections, the generic app first tries direct connectivity with STUN. If your networks require a relay, choose **Свои серверы** in Settings to use your own TURN, or enter a one-use activation code from the operator and select **Активировать**. The code expires after seven days and activates one installation for future connections. [Personal installers](scripts/packaging/README.md) activate automatically.

## Privacy and trust

The clients use fresh X25519 keys, HKDF-SHA256 and ChaCha20-Poly1305 over a WebRTC DataChannel. Messages, attachments, filenames and reactions are encrypted on the devices. The invitation service helps peers connect. When TURN relays traffic, it carries ciphertext. The service and relay can still observe network metadata such as IP addresses and timing. A direct connection can reveal your IP address to the other person.

The browser runs code delivered by the website, so you must trust the site and both devices. ZeroID keeps no recoverable chat history. Clearing the chat cannot remove saved copies, screenshots or every trace in operating system memory. Windows can block some capture methods. A browser cannot reliably prevent screen recording.

Read the [protocol specification](docs/DESKTOP_PROTOCOL.md), [security model](docs/SECURITY.md) and [known limits](docs/ROADMAP.md).

## Build and contribute

Use Node.js 24, stable Rust and the [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/). From the repository root, run `npm ci`, then `npm run tauri dev` for desktop development or `npm run tauri build` for a desktop build.

The web client uses the same [Rust protocol](crates/ssc-protocol) through WebAssembly.

```sh
rustup target add wasm32-unknown-unknown
cargo install wasm-bindgen-cli --version 0.2.130 --locked
npm run web:build
```

See [web development and tests](web/README.md) for the room service and origin configuration. The static build alone cannot create rooms.

Before submitting changes, run `npm run lint`, `npm test` and the relevant Rust tests.

```sh
cargo test --locked --manifest-path crates/ssc-protocol/Cargo.toml
cargo test --locked --manifest-path src-tauri/Cargo.toml --lib
```
