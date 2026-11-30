# Agent context: InnoViewDualMonitorDriver

## Project
User-space macOS menu bar app (Objective-C + C, ~3000 lines, no Xcode project, no kext/DriverKit/libusb)
that drives the top screen of the InnoView INVPM009 dual stacked monitor. That screen is a USB display on a
MacroSilicon MS9132 chip (USB `345f:9132`, "USB Video" by "YC"). The app replaces the vendor driver
(MSDisplayManager / `UsbDisplay_macOS_*.pkg`). The bottom screen is DP Alt Mode and needs no driver.
Bundle id `com.newparadigma.innoviewdualmonitordriver`, version 0.1, `LSUIElement` (no Dock icon).
Target: Apple Silicon, macOS 14+. README.md is the user-facing doc (hardware table, install,
troubleshooting, how it works).

## Pipeline
1. `CGVirtualDisplay` (private API) named "InnoView USB", modes 1920x1080 and 1280x720 @60, no HiDPI.
2. ScreenCaptureKit captures it as BGRA sRGB, up to 60 fps, with dirty rects.
3. Dirty rects are converted from BGRA to UYVY in a "shadow" frame buffer (chip format, full frame). This
   runs on the GPU (Metal, default) or the CPU (NEON). With the panel upside down, the rect is rotated 180°
   during conversion.
4. The device thread sends one bulk packet per step: the union of all pending changes.

## Files (`InnoViewDualMonitorDriver/`)
- `build.sh`: compiles every `src/*.c` (`-std=c11`) and `src/*.m` (ARC) with `-O2 -g -Wall -Wextra
  -mmacosx-version-min=14.0`. Deletes old `.o` files first. Links AppKit, IOKit, CF, CG, CoreMedia,
  CoreVideo, ScreenCaptureKit, ServiceManagement and Metal. Renders the icon only when it changed.
  Then it signs the app, `touch`es the bundle (icon cache) and installs to `~/Applications`: it copies to
  `.new` and swaps it in. `run` sends SIGTERM to the running copy, waits for it to exit, then `open`s the new one.
  Output goes to `InnoViewDualMonitorDriver/build/` (gitignored).
  `./build.sh dist` (added 2026-11-30): `strip -S` before signing, no install, packs
  `build/InnoViewDualMonitorDriver.zip` with `ditto --norsrc --noextattr` (no local `com.apple.provenance`
  xattrs as `._` entries). The recipient must remove quarantine (`xattr -dr com.apple.quarantine`) or use
  "Open Anyway"; README "Giving a build to someone else" covers this.
- `justfile` (repo root): `build run dist clean stop start probe pattern log`.
- `icon/AppIcon.svg` + `icon/render_iconset.m`: the SVG is rendered by AppKit into an iconset, then
  `iconutil` makes the `.icns`.
- `src/main.m`: `--probe` / `--pattern <sec> [full]` CLI modes log to stderr only. Otherwise the menu bar
  app runs. SIGTERM/SIGINT go through dispatch sources to `[NSApp terminate:]`, which does a clean shutdown.
- `src/AppDelegate.m`: status item and menu. The menu is rebuilt in `menuNeedsUpdate`. A 0.5 s timer (common
  modes) updates the fps/MB/s line. NSWorkspace sleep/wake/screens notifications are forwarded to the
  controller. The menu holds: modes, GPU/CPU, Launch at Login, Open Log, Quit, a relaunch helper and
  Settings links. For the relaunch, an `sh` loop waits for the PID to exit and then runs `open`.
- `src/Controller.m` (~1000 lines): core logic, see below.
- `src/Capture.m`: SCStream wrapper. Queue depth 4, cursor shown, only `SCFrameStatusComplete` frames.
  Dirty rects come from `SCStreamFrameInfoDirtyRects`. More than 64 rects, or unparseable ones, give
  `dirty == NULL` (full frame).
- `src/VirtualDisplay.m`: private classes are looked up with `NSClassFromString`, and protocols declare their
  API. Vendor 0x6474, product 0x95AF, 344x194 mm, serial from EDID bytes 12-15 (or 1), sRGB primaries and
  D65 white point. The termination handler is forwarded to the main queue.
- `src/GPUConverter.m`: the Metal shader is compiled from source at run time. The CVPixelBuffer becomes a
  texture through `CVMetalTextureCache` (flushed at most once per second). One thread writes one macropixel.
  The output is a shared `MTLBuffer`, and the call waits synchronously (`waitUntilCompleted`).
- `src/frame.c`: rect union/align/rot180, NEON + scalar BGRA->UYVY and BGRA->RGB888 rows (read
  reversed for 180°), in-place 180° rotation of a UYVY image (reverse macropixels, swap Y0/Y1),
  packet builder.
- `src/ms9132.c`: IOKit IOUSBLib protocol (details below). Not thread-safe.
- `src/tools.c`: `--probe` prints chip id, status 0x32, reg 0xFB07, EDID and monitor name, and changes
  nothing. `--pattern` sends color bars, a grey ramp, a checkerboard and a moving 160 px box at 60 fps, as
  partial or full updates.
- `src/log.c`: `~/Library/Logs/InnoViewDualMonitorDriver/driver_YYYYMMDD_HHMMSS.log` + stderr. Keeps the
  last 20 logs, writes under a mutex and flushes every line.

## MS9132 protocol (ms9132.c)
- Discovery: `IOServiceMatching(kIOUSBHostDeviceClassName)` with idVendor/idProduct, takes the first match.
  `USBDeviceOpen`, set configuration if 0, open the first vendor-class (0xFF) interface with a bulk OUT pipe
  (interface 3, ep 0x04). `kIOReturnExclusiveAccess` maps to `MS_ERR_BUSY` (vendor driver running).
- Control: HID feature report 0 (wValue 0x0300, wIndex 0) on the default pipe, 1 s timeouts.
  Read reg: SET `[B5 hi lo]`, then GET, value in byte 3. Write reg: `[B6 hi lo val]`.
  Command: `[A6 cmd data...]`, then poll the ack register until it reads 0 (100 tries x 10 ms).
- Commands: power `07 {on,02}` ack 0xC454; video_on `05 {on}` ack 0x118D; transfer_mode `03 {3}` ack
  0x1026; video_in `01 {w16,h16,fmt,0}` ack 0x1123; video_out `02 {vic,0,w16,h16}` ack 0x1125;
  start_trans `04 {1}` with no ack.
- Registers: 0x0031 video port (5 = HDMI), 0x0032 status (bit 0x01 HPD, 0x04 panel upside down),
  0xFB07 bit 0x02 = screen off (only touched when port == 5), 0xC000 EDID, 0xFF00 chip id (3 bytes).
- Modes: 1920x1080@60 VIC 0x81, 1280x720@60 VIC 0x4f. Pixel formats: UYVY 0x22 (used), RGB888 0x11
  (experimental, enabled by user default `ExperimentalRGB`; GPU path is UYVY only).
- Packet: header `FF 00` + x/16 (8 bit), x&15 <<4 | y>>8, y&FF, w/16, w&15 <<4 | h>>8, h&FF; rows;
  trailer `FF C0 00..`. Rect x/width aligned to 16 px. Send timeout 3 s. On timeout `AbortPipe`;
  on stall or timeout `ClearPipeStallBothEnds`.
- Conversion: BT.601 limited range, Q14 fixed point; chroma is the average of the pixel pair. NEON, the
  scalar path and the Metal shader produce identical bytes.

## Controller (Controller.m)
- Threads: the main thread owns the virtual display, capture and UI. The capture queue runs `ingestFrame`.
  The device thread (QoS user-interactive) owns `ms_dev`. Shared state is under `_fl` (mutex + cond).
  The UI snapshot (`state/detail/usbSpeed`) is under an `os_unfair_lock`; stats use atomics.
- Device loop: open (retry 1 s; 2 s if busy) -> `initDevice` (power_on 1, video_on 0, screen_on 0) ->
  poll HPD every 0.5 s until connected -> read status/EDID -> request the virtual display -> `streamStep`
  loop. Any USB error -> `deviceFailed`: release without the polite power-off, wait 0.5 s, reopen.
- `streamStep`:
  - Checks HPD every 0.5 s. 2 misses in a row mean disconnected.
  - Waits up to 1 s for new content, or for keepalive (0.5 s after the last send while the screen is on).
  - If the frame generation changed: `ms_configure_stream`, then a resync.
  - The chip double-buffers, so it sends `union(pending, previous dirty)`. A resync makes the next two
    sends full frames.
  - Keepalive adds a 16x16 rect at the origin and is not counted in stats.
  - After the first successful send: screen_on(1) + video_on(1) (vendor order).
- Virtual display lifetime: wanted while the device is present and HPD is high. It is removed 5 s
  (`DISPLAY_GRACE_S`) after unplug or HPD loss. Removal sets `_screenOffReq`: the panel stops unless a new
  frame has already arrived.
- Frames: `_captureEpoch` is bumped by `discardFrames` (sleep, display sleep, display removal), so late
  frames of an old capture are dropped. `_gen` is bumped when the shadow buffer is reallocated (size
  change). The shadow buffer is a Metal shared buffer when Metal is available, otherwise `realloc`.
- Rotation: `applyStatus` flips the existing shadow in place, marks the full frame pending and resyncs.
- Power: `systemWillSleep` discards frames, sets `_sleepReq` and waits up to 2 s while the device thread
  releases the device politely (stop stream + power off). Display sleep only blanks (`ms_stop_stream`), and
  HPD is still checked every 2 s. Wake restarts capture: a fresh stream starts with a full frame.
- Permission: one `CGRequestScreenCaptureAccess` per launch, then the silent `CGPreflightScreenCaptureAccess`
  is polled every 2 s. If SCK still refuses (`SCStreamErrorUserDeclined`), the app sets `needsRelaunch`,
  removes the display and stops retrying. If SCK does not see the display yet, it retries up to 10 times
  quietly. Other capture errors retry after 0.1 s within 3 s of wake, otherwise after 0.5 s.
- Mode switch: menu -> `CGConfigureDisplayWithDisplayMode` (permanent). The reconfiguration callback
  restarts capture when the size differs, and the new size reallocates the shadow and reconfigures the chip.
- Stats: one log line every 5 s while sending: captured/sent fps, % full frames, MB/s, USB busy %, ms per
  transfer.
- `shutdown` (app quit): sets `_quit` and waits up to 2 s for the device thread, which releases politely.

## User defaults
`ConvertOnGPU` (default YES), `ExperimentalRGB`, `LoginItemOff`, `LoginItemSetUp` (login item is
registered once and only from `/Applications` or `~/Applications`).

## Decisions (keep unless re-tested)
- Protocol follows Linux `ms912x` and the command order of the vendor macOS driver 3.3.1.56.
- Keepalive is needed: the screen goes dark a few seconds after the last transfer (the vendor driver sends
  about 2 fps).
- Display sleep only blanks. `power_on(0)` does not turn the backlight off and makes USB re-enumerate
  (tested 2026-10-12). The top screen stays lit black during sleep; this is known, and the vendor driver
  does the same.
- Without HPD there is no virtual display, otherwise windows would be stranded on it.
- The virtual display exists only while the Screen Recording permission is granted. Never call SCK without
  it, because every refused call opens a system dialog. A running app keeps the permission until it quits
  (checked 2026-10-17).
- Wake signal: NSWorkspace display wake, which arrives up to 0.65 s late. Other signals were tried on
  2026-10-12 and were unreliable.
- The ad hoc signature uses an identifier-only designated requirement, so the TCC permission survives
  rebuilds. Trade-off: any ad hoc binary with that identifier shares the permission. `CODESIGN_IDENTITY`
  ties it to a certificate.
- The private CGVirtualDisplay API is resolved at run time: there is no link-time dependency on private
  symbols.

## Verified (2026-10, Mac mini M4, macOS 27.0.1, USB 3 5 Gbit/s)
- 1080p/720p switching, partial updates, auto rotation, replug (~2.5 s), Mac and display sleep/wake.
- 25 fps full-screen video: all frames delivered, ~104 MB/s, ~4% CPU with GPU conversion.

## Not verified / open
- USB 2.0 link (the monitor sometimes enumerates USB as 2.0; replug helps).
- Auto start at a real login; other Macs (M1-M3, Intel); macOS 14-26; RGB888.
- Other MS9132 devices and other InnoView models.
- No automated tests; only hardware checks and `just probe` / `just pattern`.

## Observations from code reading (2026-11-30, not acted on)
- `_edidRead` is never reset, so after a different monitor is plugged in, the virtual display keeps the
  first EDID serial until the app restarts.
- `_edidSerial` is written on the device thread and read on the main thread without a lock. The race is
  benign in practice.
- `systemWillSleep` blocks the main thread for up to 2 s. `shutdown` proceeds after 2 s even if the
  device thread has not stopped.
- `ms_read_edid` reads at most block 0 plus one extension block.
- `ms_open` takes the first matching device: only one MS9132 is supported at a time.

## Notes
- Development notes (former `NOTES.md`) were moved to the ignored `tmp/` folder, which is absent in this
  checkout as of 2026-11-30.
- Git: `main`; the latest commit is `ac26ead`.

## Current state
2026-11-30: added `dist` mode (build.sh, justfile, README) to send a build to another person's Mac mini
on macOS 27. Verified: zip ~0.8 MB, arm64 only, minos 14.0, no `/Users/` paths in the bundle, signature
valid after `ditto -x -k`, unpacked binary runs `--probe` (device absent here). Not tested on the
recipient's Mac (Gatekeeper and quarantine flow). Nothing committed yet: build.sh, justfile, README.md,
agent_context.md are modified.
