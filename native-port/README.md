# Voxcord 0.9.0 — native Rust client

Voxcord uses Rust and Slint for the complete desktop interface. It does not embed Discord's website, Electron or WebView2. The engine is a GPL-3.0-or-later fork of [Yapfast](https://github.com/yapfast/yapfast), pinned to `28174c7227e9b5a7a7dd222378086e88a62cbdb1`; `yapfast.patch` contains the complete changes, including branding and the Windows icon. Every build distributes the patched source and dependency notices alongside the portable executable.

## New in 0.9.0

- **Every server's soundboard sounds are listed**, in a call and out of one, where a click plays them for you alone. Discord only plays another server's sounds in a call with Nitro, so those have a lock, as in its own client; they can still be previewed.
- **The phone remote is in the app.** The soundboard panel's Phone tab turns it on and shows the QR code. No browser opens on the PC, and nothing listens on the network while the remote is off.
- **Global shortcuts are in the app too**, in the Shortcuts tab. Keys are recorded by the keyboard's layout, so AZERTY letters are right.
- **A better camera.** Calls send 720p at 2.5 Mbit/s instead of 1.5, with an economical choice for slow connections. The picture can be improved automatically (light in dark rooms, grain, sharpness) or by hand, and the preview shows the result. It costs about 2 ms a frame while filming, and nothing when off.
- **A better microphone.** Four voice tones, and a seven-second check that names what is wrong (nothing heard, clipping, quiet, noisy, or a sensitivity that cuts the voice) and offers to fix what settings can.

## New in 0.8.0

- **A new look.** The window is lit by a soft aurora in the theme's own accent, with the channel list, the account dock and the conversation as rounded glass panels over it. Call tiles glow in each person's colour, speaking rings ripple, and the call controls float in one capsule. The layout stays the one Discord users know: servers, channels, chat, members, voice. Every built-in and custom theme gets the new look; on Windows 11 the title bar follows the theme.
- **Cameras the right way up.** Phones say in each packet how they are held, and the client ignored it. Portrait cameras now show in portrait, and upside-down ones are turned upright. Checked against a simulated Discord call with cameras turned a quarter and a half turn, not yet with a real phone.
- **Hear your own microphone during a call.** The ear button in the voice dock, or Voice & Video, plays back either exactly what the others receive or the raw microphone, to tell a bad microphone from bad processing.
- **One soundboard panel inside the app.** Discord's sounds, your own and Myinstants are three tabs of the same panel, opened from the dock, the call controls or the server rail. Importing, favorites, search, both volumes and stop no longer need the browser.
- **Screen sharing that rests when it can.** A picture that has not changed is no longer converted, scaled and encoded again, a stream nobody watches slows down until a viewer arrives, and your own preview is capped at 15 fps. Motion still goes out at the chosen frame rate at once. Connection details say when the picture is still or nobody is watching.
- **Voxcord extensions as cards** in Settings, lit while they're on.

## Features

- Full profiles follow Discord's two-column layout: banner, avatar, status, About Me, Member Since and roles on the left; Activity, Mutual Friends and Mutual Servers tabs on the right. The editor shows the editable fields alongside a live profile preview when the window is wide enough.
- Windows receives Discord Rich Presence from local apps such as Nova. The profile shows the track, artist, album, cover and playback progress when provided. A detected game can remain visible alongside the music.
- Clicking a focused camera or stream tile returns it to the grid; double-clicking toggles full screen. A return-to-grid button remains available, including in full screen. The Go Live dialog has pill tabs for applications, screens and video devices, then a review with the source preview, streaming channel, resolution and frame-rate choices, and sound options.

- Test the selected camera and microphone in Voice & Video. Camera preview tries three capture formats without blocking the window. The microphone test plays the input back in real time on the selected output until stopped, during a call too.
- In Discord calls, direct microphone mode is the default. Voice activity opens the microphone on the first block that crosses the sensitivity threshold. Push-to-talk is also available. Direct mode bypasses Voxcord's echo cancellation, denoising, automatic gain and leveling. Windows raw capture is requested when the device supports it.
- Hover over a server to see the participants in its visible voice rooms, using the Discord voice states that Voxcord already has. Names and video or stream indicators update as voice states arrive.
- Import sounds, find clips on Myinstants and play them into the current Discord call from the soundboard panel. Its Phone tab turns the remote on and shows a QR code to scan with a phone on the same network. Ctrl+Alt+N opens the panel by default. The Shortcuts tab records global shortcuts for camera, mute, deafen, voice input mode, streamer mode, settings, leave call, stop sounds and individual clips. Voice actions also work when the main window has been released to the system tray.

- Replace the speech-bubble face with a segmented V signal mark. A dark violet app tile and lavender mark identify the Windows executable and installer; a monochrome version is used in the UI, with a separate lower-right unread badge in the tray. The ICO contains 16, 20, 24, 32, 40, 48, 64, 128 and 256 px images.

- Preserve a camera's RTP reassembly when subscriptions change or op 12 repeats. Restart only the camera that was hidden/replaced; periodically request an initial keyframe and request another after a decoder error.
- Migrate existing profiles to a quiet taskbar once. Flashing remains an explicit opt-in, and turning it off cancels an existing attention request.
- Measure FPS from complete frames sent through UDP rather than the selected preset; show the target separately. Skip missed capture slots instead of catching them up in bursts. Actual size, encoder, measured bitrate, target bitrate and retransmissions remain visible in call connection details.
- Apply the Voxcord name and vector mark to the native window, UI copy, tray, executable, portable launcher and Windows installer. Retain the earlier NovaCord Native data directory and credential namespace to preserve linked accounts. The installer's stable AppId also allows upgrading the previous native test build.
- Retain native Discord soundboard search, messages, servers, DMs, cameras, voice and Go Live from the engine.

- Choose French or English in Appearance. French translations are bundled in the native executable. Native extensions include silent typing, clean links, replies without mentions, blocked-message hiding and a streamer mode that suspends desktop notifications and message notification sounds.
- The personal soundboard loads the account’s server catalogue on demand and keeps imports, categories, favorites, colors, volumes and phone pairing in the same controller.
- Choose Capture sound for screens, windows and camera shares. Window sharing captures the selected application’s process tree on Windows. Changing sources updates the audio scope after the new source produces a frame. Disabling sound stops its capture.

## Verification

The workflow builds the Windows application and test executables, runs camera subscription/reassembly tests, RTP tests and the screen media tests on Windows, then installs the EXE, runs its smoke test and checks that a native window opens. These are automated regression/startup checks. They do not prove successful multi-person calls or physical camera/audio behavior on a user's machine.

Download the `Voxcord-Windows-Setup` artifact from the successful workflow run and extract `Voxcord-Setup.exe`. The `Voxcord-portable-and-source` artifact contains the portable version and corresponding source.

## Logo assets

`voxcord.svg` is the full application icon; `voxcord-mark.svg` is the transparent monochrome symbol. Both share the same two paths. The engine patch includes these SVGs and the Windows ICO. To regenerate the ICO after changing the application SVG, use the engine's `scripts/make-windows-icon` (ImageMagick). Keep the monochrome viewBox at 24 units so the tray unread badge stays aligned.
