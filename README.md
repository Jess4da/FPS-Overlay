# FPS Overlay

Steam-like FPS/CPU/GPU/RAM bar, plus a minimal FPS-only counter, drawn over the
game you are playing. The overlay appears only while a game is the foreground
window and gets its FPS from ETW present events — no injection, no hooks.

## Requirements

- Windows 10 1809+ x64.
- **Administrator**: the kernel ETW provider needs it. The exe relaunches itself
  through UAC when it is not elevated; declining the prompt exits silently.
- **Borderless or windowed games.** Exclusive fullscreen is not supported (same
  as the original).
- Stock `nvml.dll` (NVIDIA driver) is used, when present, for GPU temperature and
  clock. Everything else is native Windows APIs.

Run `fps-overlay.exe`. A `config.ini` is written next to the exe on first start.
Change settings from the tray (applied immediately), or edit the file and restart.
Only one instance runs per user session: starting it again (e.g. Start with
Windows plus a manual launch) exits the new copy silently. If its ETW session is
stopped from outside (`logman stop FPSOverlayRs_ETW -ets`), the overlay starts a
new one on the next focus change or tick, so it recovers without a restart.

## Hotkeys

Active **only in game**, polled (never registered), so the game still receives
the key.

| Action | Default key |
|---|---|
| Show/hide the overlay | `Insert` (45) |
| Mute/unmute the focused game | `Alt+M` |
| Exit | `End` (35) |

`Alt+M` holds the app of the focused window muted, whether you alt-tab away or
not, until you press it again on that app or exit FPS Overlay. It is a live
hold, not a persistent one. While the focused game is held muted, the bar starts
with a red `MUTED` group (`fps-only`: a red `M` before the number). A mute set in
the Windows volume mixer is not shown.

A tray icon ("FPS Overlay") is always present:

- **Double-click** it to open **Settings**: every `config.ini` option in one
  window, in an **Overlay** tab (appearance, bar, game detection, hotkeys) and a
  **Mute** tab (the mute list and the mute hotkey). Scale, Background opacity
  and Minimum FPS have a slider plus a number box; the Min FPS slider tops out
  at 240 but the box accepts up to 1000. **Save** validates, writes `config.ini`
  and applies immediately (no restart); **Cancel** discards.
- **Right-click** it for **Settings…**, **Start with Windows** (checkmark toggle;
  also a checkbox in Settings; off by default), **Check for updates** (offers to
  install a newer release, else says you're up to date) and **Exit FPS
  Overlay**. Start with Windows creates a Task Scheduler logon task named
  `FPS Overlay` that runs the exe at highest privileges, so there's no UAC
  prompt at login. Untick it to delete the task. If you move the exe, untick and
  tick again.
- **Ignoring an app** the overlay shouldn't show for: after it appears, right-click
  the tray → **Don't show for `name.exe`** (saved and applied at once). Or in
  Settings, **Add…** next to the ignore list picks from running apps with a window.
- **Muting an app in the background:** right-click the tray → **Mute `name.exe`
  in background** for the last app you had focused (not FPS Overlay itself, not
  the taskbar); the item reads **Stop muting `name.exe`** once it is listed. Or
  use the `mute` list in Settings (**Add…** picks from running apps). A listed
  app is muted while it is not the foreground window and unmuted when you focus
  it again. Unlisted apps are never touched, and it works without a game or the
  overlay. Details:
  - Only mutes FPS Overlay set are undone. An app you muted yourself in the
    volume mixer stays muted, even when you focus it.
  - Only the default playback device (the one set in Windows Sound settings)
    is muted. Other outputs, e.g. a DualSense whose audio drives its haptics,
    are left alone; switching the default device moves the mutes with it.
  - Apps FPS Overlay currently keeps muted are written to `muted.txt` next to
    the exe (deleted when empty). Exit, logoff/shutdown, an update restart and
    removing an app from the list unmute them. If FPS Overlay crashes or is
    killed, the next start reads `muted.txt` and re-adopts those mutes, so a
    still-listed app is unmuted when you focus it. Remove an app from the list
    only while FPS Overlay runs (or unmute it in the volume mixer), since an
    unlisted app is never touched.
  - Limits: apps using exclusive-mode audio have no mixer session to mute; UWP
    apps show up as `ApplicationFrameHost.exe` and are not supported.
- **Updates:** at each launch, a background thread asks GitHub for the latest
  release (one `curl.exe` request, then the thread exits). If it's newer, you get
  a Yes/No prompt. **Yes** downloads the release zip, swaps the exe (the old one
  is kept as `fps-overlay.exe.old` and deleted on the next start) and restarts.
  Needs Windows 10 1803+ for the inbox `curl.exe`/`tar.exe`.

## Layouts

- `layout=steam` (default): one line `FPS 180 | 1% 142 | 0.1% 61 | CPU 15% | 5545 MHz | GPU 25% 54°C | 2505 MHz | VRAM 25% 2.0/8G | RAM 80% 12.8/16G`
  plus a process line `RocketLeague.exe (Rocket League)`. The `1% 142` group is
  optional (`show_low=1`): nearest-rank p99 frame time over the last 10 s,
  `---` until 100 frames. The `0.1% 61` group is optional too (`show_low01=1`):
  nearest-rank p99.9 frame time over the last 30 s, `---` until 1000 frames.
  It catches rare stutters the 1% low hides.
- `layout=fps-only`: a single FPS number with a drop shadow, no background by
  default. CPU/GPU/RAM are never polled in this layout (PDH, DXGI and NVML are
  never loaded).

Corner and scaling follow `position` and `scale` on the monitor that holds the
game window.

## config.ini (`[Overlay]`)

| Key | Default | Range |
|---|---|---|
| `layout` | `steam` | `steam`, `fps-only` |
| `fps_only_background` | `0` | `0`/`1` (fills a black background behind the FPS-only number) |
| `position` | `top-left` | `top-left`, `top-right`, `bottom-left`, `bottom-right` |
| `scale` | `100` | 50–200 (%) |
| `background_opacity` | `100` | 0–100 (%) |
| `show_fps`, `show_cpu`, `show_cpu_clock`, `show_gpu`, `show_gpu_clock`, `show_vram`, `show_ram`, `show_process` | `1` | `0`/`1` |
| `show_low` | `0` | `0`/`1` (Steam-like bar: 1% low after FPS) |
| `show_low01` | `0` | `0`/`1` (Steam-like bar: 0.1% low after 1% low) |
| `fahrenheit` | `0` | `0`/`1` |
| `min_fps` | `20` | 1–1000; a foreground app below this is not treated as a game |
| `fullscreen_only` | `0` | `0`/`1`; show only while the game covers its whole monitor (exclusive fullscreen or borderless). Detection still runs for windowed games, the overlay just stays hidden |
| `ignore` | `explorer.exe,dwm.exe,chrome.exe,msedge.exe,firefox.exe,discord.exe` | comma-separated exe names |
| `mute` | empty | comma-separated exe names to mute while not focused. Empty = no audio code runs until you press the mute hotkey |
| `toggle_key` | `45` (Insert) | 1–254 (virtual-key code) |
| `exit_key` | `35` (End) | 1–254 (virtual-key code) |
| `mute_key` | `77` (M) | 0–254 (virtual-key code); `0` = hotkey off |
| `mute_mod` | `alt` | `none`, `alt`, `ctrl`, `shift` |

Missing file → defaults are written. An out-of-range or unparsable value falls
back to the default for that key.

## Build

```
cargo build --release
```

Single static-CRT exe, two crates (`windows`, `windows-core`, both from the
same `windows-rs` release). `pdh.dll`, `dxgi.dll`, `version.dll` and
`dwmapi.dll` are delay-loaded, so the FPS-only layout never maps them;
`ole32.dll` and `wtsapi32.dll` are delay-loaded too, so they stay unmapped
while `mute` is empty.

## CI and releases

- `.github/workflows/ci.yml`: every push to `main` and every PR runs
  `cargo fmt --check`, clippy `-D warnings`, tests and a release build; the exe
  is uploaded as a workflow artifact.
- `.github/workflows/release.yml`: pushing a semver tag `vMAJOR.MINOR.PATCH`
  (optionally `-pre`, published as a pre-release) builds and publishes a GitHub
  release with `fps-overlay-vX.Y.Z-x86_64-windows.zip` and its SHA-256. The tag
  must match `version` in `Cargo.toml`.

**Updating:** exit FPS Overlay from the tray (a running exe can't be
overwritten), then extract the zip into the install folder and replace. The zip
holds only `fps-overlay.exe`, so `config.ini` and Start with Windows are kept.

```
# bump version in Cargo.toml first, commit, then:
git tag v0.5.0 && git push origin v0.5.0
```

## Footprint

Release build measured on this machine:

- `fps-overlay.exe`: 531,456 bytes (~519 KB; budget 550 KB), no DLLs to ship.
- With `mute` empty (and no `muted.txt`), COM is never initialised until you
  first press the mute hotkey; `ole32`, `wtsapi32` and the audio stack
  (`mmdevapi.dll`) stay unmapped and no extra timer runs. With `mute` set,
  muting is event-driven (foreground change, audio
  session/device change, unlock) plus one 150 ms one-shot debounce per
  foreground change.
- Import table: system DLLs only (`kernel32`, `user32`, `gdi32`, `shell32`,
  `advapi32`, `combase`, `oleaut32`, `ntdll`); delay-loaded: `pdh`, `dxgi`,
  `version`, `dwmapi`, `ole32`, `wtsapi32`.
