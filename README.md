# CursorJump

A personal software KVM written in Rust. A Windows PC shares its keyboard and mouse with a Mac over the local network, so the cursor moves off the PC's screen edge onto the Mac as if it were another monitor, and copy/paste works in both directions.

Clean-room statement: this project is written from scratch using only public OS documentation and license-compatible crates. It contains no code from CursorHop or any other proprietary implementation.

## What it does

- **Edge crossing**: pushing the cursor against the PC screen edge on the side the Mac sits (set in settings) moves control to the Mac at the matching position; it returns the same way.
- **Keyboard by physical key**: Windows scancodes are translated to macOS virtual keycodes, with a default modifier map (Ctrl to Cmd, Win to Control, Alt to Option). All held keys and buttons are released on every crossing and on disconnect, so nothing sticks.
- **Shared clipboard** both ways for text, formatted text and images, with a configurable size limit.
- **Gaming rule**: the edge acts as a wall while a game has clipped or hidden the cursor, or an exclusive full-screen app is running.
- **Low-footprint input on the PC**: no global input hooks while the cursor is on the PC (edge detection uses cursor polling and Raw Input); low-level hooks are installed only while the Mac is in control; no input is injected into Windows apart from placing the cursor on return.
- **Pairing**: a 6-digit code derived from both devices' certificate fingerprints and per-session nonces, confirmed on both screens. Paired peers are pinned by fingerprint afterwards.
- **Discovery**: mDNS, with a UDP broadcast fallback for routers that filter multicast, and a hidden manual address option.
- **Desktop integration**: tray icon with a live latency readout, settings window, start at login (Windows Run key, macOS LaunchAgent), emergency return hotkey (Ctrl+Alt+Shift+H).
- **Wi-Fi hiccup mode (macOS)**: an optional root helper holds the AWDL interface down while asked, because its channel hopping adds latency spikes to the Wi-Fi link.

## Architecture

```
   Windows PC (server)                               Mac (client)
 ┌─────────────────────────┐   QUIC over LAN    ┌──────────────────────────┐
 │ app/cursorjump (win/)   │  datagrams: motion,│ app/cursorjump (mac/)    │
 │  Raw Input, LL hooks,   │  pings             │  CGEvent injection,      │
 │  clipboard, tray        │◄──────────────────►│  clipboard, permissions, │
 │                         │  control stream    │  power, tray             │
 │ cj-core: pc_state       │  clipboard streams │ cj-core: mac_state       │
 └─────────────────────────┘                    └───────────┬──────────────┘
                                                            │ Unix socket
                                                 ┌──────────▼──────────────┐
                                                 │ cursorjump-netd (root)  │
                                                 │  holds awdl0 down       │
                                                 └─────────────────────────┘
```

Cargo workspace:

- `crates/cj-core`: platform-free logic. Wire protocol (versioned, `postcard`), keymap, edge geometry, motion and scroll scaling, modifier tracking, clipboard model, latency statistics, config, and the PC and Mac state machines written as pure reducers so they test without an OS.
- `crates/cj-net`: one encrypted QUIC connection per session (`quinn` + `rustls`). Unreliable datagrams carry motion and pings, a long-lived reliable stream carries control messages, and each clipboard item gets its own unidirectional stream. Self-signed identities (`rcgen`), pinned-fingerprint TLS verifiers, pairing code, and LAN discovery.
- `app/cursorjump`: the desktop app with `win/` and `mac/` platform layers and a shared egui settings UI.
- `app/cursorjump-netd`: a small macOS root daemon (std and libc only). It talks a line-based protocol over a `root:staff 0660` Unix socket, accepts only the allowed user and root, toggles the interface with `ioctl` rather than spawning `ifconfig`, and only undoes interface state it caused itself.

## Stack

Rust (2024 edition, stable toolchain), Tokio, quinn, rustls (ring), rcgen, sha2, mdns-sd, serde, postcard, toml, eframe/egui, tray-icon, tao, tracing. Platform APIs via the `windows` crate (Win32) and `objc2` bindings (AppKit, Core Graphics, IOKit).

## Status

- Phase 1 (mouse, keyboard, clipboard) is complete and merged.
- Acceptance results are recorded in `docs/ACCEPTANCE.md`. In a 10-minute run with the Mac on Wi-Fi and the PC wired, median round-trip time was 3.4 to 3.7 ms with no spikes over 40 ms, with the Wi-Fi hiccup mode both on and off. Some hands-on checks (games, deep sleep, reboots, display changes) were deferred.
- Phase 2 (file drag-and-drop) has not been designed or built yet.
- Built for one Windows PC (US ANSI keyboard) and one Mac.

## Testing

- `#[test]` functions across 44 source files, mostly inline unit tests of the pure logic in `cj-core`, plus end-to-end session tests over real QUIC on loopback in `crates/cj-net/tests/loopback.rs`. The netd tests are hermetic (fake interface, temp sockets).
- GitHub Actions runs on `windows-latest` and `macos-latest`: `cargo fmt --check`, `cargo clippy -D warnings`, build, and tests. App tests run on Windows; on macOS they are compiled only, because they need Accessibility and the user's pasteboard.

```bash
cargo test -p cj-core -p cj-net
cargo test -p cursorjump          # Windows
cargo test -p cursorjump-netd     # macOS
```

## Build and install

Windows (installs to `%LOCALAPPDATA%\CursorJump` and turns on start at login):

```powershell
powershell -ExecutionPolicy Bypass -File scripts\win\install.ps1
```

macOS (creates a local code-signing certificate once, then builds, signs and installs to `/Applications` with a LaunchAgent):

```bash
./scripts/mac/make-signing-cert.sh
./scripts/mac/install.sh
./scripts/mac/install-netd.sh      # optional root helper; --uninstall removes it
```

Grant Accessibility to CursorJump on the Mac. On first contact both machines show a 6-digit code; confirm it on both to pair. Settings and the device identity live in `%APPDATA%\CursorJump` and `~/Library/Application Support/CursorJump`.

Built by Matt Jacobson.
