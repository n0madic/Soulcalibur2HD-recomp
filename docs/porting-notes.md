# Porting notes

What had to be changed in the [ps3recomp](https://github.com/sp00nznet/ps3recomp) toolkit (pinned at `d81c393e`, v0.20.0)
and added around it to make Soulcalibur II HD Online (PS3, version 01.00 or with update 01.01) run. The changes to the toolkit are `patches/`, applied
in order to a fresh clone by `scripts/build_host.sh` (one patch per area, each with its own description; see "Patches" below); the port's own code is in `src/`. The toolkit's README lists macOS as
"runs a recompiled game: no": its boot scaffold had never been booted on macOS before this port.

## What differs from the toolkit template
- `main.cpp`: on Apple the guest runs on a secondary thread (256 MB host stack) and the main thread is the frame clock.
  Metal creates its window with `dispatch_sync(main queue)`; with the guest on the main thread that call never returned, the
  RSX FIFO was never drained and the game waited forever on its first fence label.
- `main.cpp`: reads `PARAM.SFO` (`PS3_PARAM_SFO`) so `cellGame` knows title id and category.
- `cellGameBootCheck` reports an HDD game for `CATEGORY=HG` (the game aborts unless the type is 2); the toolkit does so since v0.16.0 (#359).
- `sc2hd_hle.cpp`: `_sys_spu_printf_initialize`, `sceNpDrmIsAvailable`, the `*WithRevision` font entry points. The cellFiber scheduler API
  (`InitializeScheduler/CreateFiber/RunFibers/WaitSignal/SendSignal/JoinFiber/FinalizeScheduler`) this port wrote is the toolkit's since v0.17.0 (#400).
- Game data: the runtime cannot decrypt licensed EDATs, so `sc2hd install` (`install.cpp`) decrypts them under their own names
  (`ROOT.EDAT`, `UPDATE.EDAT`) and `EBOOT.BIN` into `EBOOT.elf` when it unpacks the packages.

## Open toolkit pull requests
A toolkit pull request this port needs before it is merged is imported as the PR's own diff into `patches/upstream/` (header: PR number, author,
head commit), applied before `patches/`, and its file is deleted when the pinned revision contains it. v0.16.0 merged every one this port had
imported (#326, #327, #333, #334, #338, #340, #343, #347, #348, #349) and the ones it had sent (#358 the NV3089 source origin, #359 cellGame
type, #360 MsgDialog buttons, #361 D3D12 vertex program cache, #362 SPU thread image, #363 SPU user-event port); v0.17.0 merged #399
(saturating log counters), #400 (cellFiber scheduler API) and #402 (MinGW tests, time zone from the system). Where one of this port's patches
overlapped something upstream, upstream's code was kept and the patch reworked on top of it.

v0.18.0 merged #416 (a thread created above its creator's priority runs until it blocks, `PS3_PRIO_START=1`, set by the launcher: the SurMixer
start-up race, where the opening movie sometimes had no sound; imported as `patches/upstream/01-pr416` until then), #424 (shadow compare is
`depth FUNC reference`, was `patches/0019`) and #243 (`SPU_PCSAMPLE` read once, was a hunk of `patches/0002`), and with them #446, #482, #485, #499,
#501, #526 and #547.

v0.20.0 merged the rest of what this port had sent: #569 (tiles over main memory), #585 (compressed volume textures), #604 (depth snapshot
released once), #605 (`PS3_DEV_FLASH` with several roots, was in `0001`), #606 (`AUDIO_WAV` / `AUDIO_PEAK` / holes in `AUDIO_RATE` on
every platform, was in `0003`), #610 and #611 (`ppu_loader.cpp` with MinGW GCC, the optional LGPL ATRAC decoder, were in `0010`), #612 (the
cellPad keyboard fallback on macOS and with SDL, was `0004`), #613 (Metal Quit item, key events dropped, was in `0007`) and #614 (resizable
window with a letterboxed picture and `PS3RECOMP_FULLSCREEN` on Metal and Vulkan, was in `0007`, `0013` and `0014`). Nothing is imported at the
moment (`patches/upstream/` does not exist; `build_host.sh` copes). Open: #718, #757 (not needed by this port).

Upstream work in v0.18.0 that replaced parts of this port's patches, in the same spirit: the Vulkan engine batching (`VK_DRAW_BATCH=1`, #532, #552;
`main.cpp` turns it on) replaced the batching of `0006`; controller hot-plug (#472) replaced the SDL pad thread of `0004`; Cmd+Q and the window's close
button reach the guest (`ps3_host_quit`, #544); the offline NetStartDialog answer (#503) is `0001`'s former cellNetCtl hunk; the audio mix thread's
priority (#514), the vertex program hash memo (#459) and the release of a stale depth snapshot (#502) overlapped `0003` and `0005`.
In v0.20.0 the toolkit builds its Vulkan backend for Windows itself (#746), in a Win32 window of its own with resizing, F11 / Alt+Enter
fullscreen and the letterbox: that replaced `0006` (the same backend in an SDL window; SDL is no longer built for Windows) and the rest of
`0013`. The POSIX mix thread is paced by the toolkit's `audio_pace.h`. v0.20.0 itself did not build for Windows with the Vulkan backend on
(`rsx_present_thread_now` exists only in the POSIX half of `rsx_present_thread.h`, #746 and #752 merged side by side); `0010` adds the Windows one.

## Patches
| Patch | Area |
|---|---|
| `0001-ppu-system-hle` | cellSaveData: first boot without a save, saves under `PS3_HDD0_ROOT` |
| `0002-spurs-and-spu-runtime` | SPURS workloads, SPU wake-ups, taskset generations, LS hooks |
| `0003-audio` | the Windows mix paced on the block clock, a lead in the WASAPI queue, raw mode, soft knee |
| `0005-gcm-draw-engine` | display lists, supersampled resolve on the GPU, snapshots, vertex program memo |
| `0007-metal-backend` | `PS3RECOMP_METAL_PRESENT_DUMP` (the presented frame, FXAA included) |
| `0009-window-icon` | window icon hook |
| `0010-portability` | module accessors, MinGW msvcrt (`timespec_get`), Windows build of the present-thread clock |
| `0011-loading-overlay` | "Loading..." over the black window while the game boots |
| `0014-metal-fullscreen` | Metal: Ctrl+Cmd+F toggles fullscreen (`PS3RECOMP_FULLSCREEN=1` is the toolkit's) |
| `0015-escape-pause` | Esc is the keyboard's START (pause menu) instead of closing the window |
| `0016-unlock-in-memory` | `SC2HD_UNLOCK` (the launcher's `--unlock`): save flags set in memory only |
| `0017-gpu-resolve-downscale` | a resolve out of a surface held at sample resolution is a GPU downscale (Metal, Vulkan) |

## SPURS queues
The port has no Sony firmware code. cellSpurs is the toolkit's HLE; the one part it cannot do, the lock-free work queues the game
feeds from the PPU while its SPU tasks pop them, is `src/spurs_lfqueue.cpp`: `_cellSpursLFQueueInitialize` and
`_cellSpursLFQueuePushBody` (the only two the game imports) for ANY2ANY queues (direction 3, the kind RPCS3 has no code for),
moving the same fields of the 128-byte queue line as the SPU side does (layout and protocol at the top of the file). Its
SPURS-instance side comes from `patches/0002` (every taskset is its own workload: unique wid, bit in `wklEnabled`, taskset EA in
`wklInfo1[wid].arg`), which is where a pushed entry finds the task to signal. Attach/DetachLv2EventQueue stay no-ops, so a blocking
push on a full queue ends in STAT, as on the console without an attached event queue.
- Not implemented (the game does not call them): `_cellSpursLFQueuePopBody`, push on directions 0..2, waiting on the event queue (TODO markers).

## Status
The game runs: Namco / Bandai Namco logos, Project Soul logo, title screen, attract demos, MODE SELECT, CHARACTER SELECT, the
VS screen and a full Arcade fight (Talim vs Xianghua: stage, health bars, timer, animations) render in Metal at full brightness.
Verified with `RSX_ENGINE_SNAP_DIR` snapshots and scripted input (`PAD_SCRIPT=12:0x0008,20:0x4000,26:0x4000,...`: START, then
CROSS presses). 10 of 10 consecutive launches reach the title screen.

What was needed to get here (beyond the SPURS work above):
- `sail_hle.cpp`: cellSail player lifecycle (events, descriptors, futures) and the two adapters. The game's callback tables live on its
  stack and are copied at `*AdapterInitialize`. A picture is delivered as RGBA into a buffer the game allocated through the graphics
  adapter's alloc callback; `GetFrame` returns the frame status in its result (`NEXT << 8 | sync`, 0 = none) and the game
  draws nothing when told there is no frame, so the previous picture is returned again (`REPEATED`) between two movie frames
  (the game polls at 60 Hz, the movie runs at 29.97). Sound is handed out as float32 PCM, never more than 250 ms ahead of the
  stream clock. Decoding is in `src/media/` (see docs/architecture.md). Without the player the boot job waited on the movie forever.
- `sc2hd_hle.cpp`: `SBCSstoUTF8s` with its real 5-argument signature (it was reading a NULL at 0x1D), `cellSpursLFQueueDetachLv2EventQueue`.
- `patches/0001`: `CELL_MSGDIALOG_BUTTON_NONE` is -1.
- `patches/0004` (the toolkit's since v0.20.0, #612): macOS keyboard fallback for cellPad (arrows, Z=CROSS, X=CIRCLE, A, S, Q, W, 1, 2, Return=START, Tab=SELECT).
- `patches/0005`: RSX display lists are copied when walked; the game's 4x supersampled scene is resolved by the NV3089 2:1 tile blits into
  the LDR texture the final pass reads.
- `patches/0001`: first boot has no save. `cellSaveDataAutoLoad2` used to report that as CELL_OK, so the game decoded an all-zero
  buffer as its options (brightness step 0: the picture came out at a tenth of its brightness, "dark" or "black"). `main.cpp` now sets
  `PS3_SAVEDATA_NODATA_OK=2` (ERROR_CBRESULT, which is what the hardware returns when the stat callback answers ERR_NODATA): the game
  offers to create a save, `AutoSave2` writes it, later runs load it. Saves live under `<data>/hdd0/home/...`.
- `patches/0005`: the game double-buffers its display lists assuming the RSX is at most a frame behind, and queues a dozen frames
  while the walker is starting or stuck in present(). A one-off list (it carries the 2D vertex-program matrix) was overwritten
  before the walker reached it in about every second launch and the whole UI stayed black. Lists are now copied when the guest
  stores `put` (in the toolkit's `cellGcm_put_on_store` hook of `vm_write32`), up to their RET. `main.cpp` also starts the guest only after the RSX backend is up.
- `patches/0005`, `patches/0017`: since toolkit v0.15.0 the engine keeps an antialiased surface at sample resolution (the game's 2560x1440
  supersampled scene), so `rsx_draw_engine_resolve_read` (which expects the host surface at display size) no longer matched it and the
  six 2:1 resolve tiles went through the generic NV3089 copy, which read the whole surface back every frame (fights at 43 frames a
  second on Metal). The copy loops counted the 12.4 source origin as `origin << 8` instead of `<< 16` (the steps have 20 fractional bits), so the
  tiles' 1-pixel source offset (`uv=0x00100010`) started at column 0 while the engine write-back started at 1: the first row and
  column of every tile stayed black, a grid over the picture; fixed in the toolkit since v0.16.0 (#358). `0017` adds an optional backend call, `color_target_resolve`, a 1/k downscale on the GPU
  (Metal: one pass with a linear sampler; Vulkan: linear blits), which the engine uses for the tiles when the blit is
  INTERPOLATOR_FOH from a corner origin, as this game's is: fights at 56-60 frames a second. The tile's source starts at the
  guest position, i.e. one texel in (RPCS3 does the same for a corner origin), which puts the picture about 0.75 pixel up and left
  of what the nearest-sample copy gave. `RSX_ENGINE_GPU_RESOLVE=0` turns the GPU path off.
- `patches/0005`: `RSX_ENGINE_SNAP_DIR=<dir>` (+ `RSX_ENGINE_SNAP_EVERY_S`, default 5) writes the presented frame to PPM every n seconds,
  which is how a run is followed without watching the window.

Debug aids: `SC2HD_FPS=1` (presented frames per second, every 5 s), `PAD_SCRIPT="<sec>:<mask>,..."` and `PAD_FILE=<path>` (cellPad masks: START 0x0008, UP 0x0010, DOWN 0x0040, LEFT 0x0080,
RIGHT 0x0020, CROSS 0x4000, CIRCLE 0x2000, TRIANGLE 0x1000), `PS3_FSLOG=1` (aio reads), `SC2HD_SAIL_TRACE=1`, `RSX_ENGINE_PASS_DUMP=<dir>`
(+ `_AFTER`, `_MAX`, `_DRAWS`), `RSX_CONST_LOG=<lo>,<hi>`, `NV3089_GATE=<file>`.

Memory: the depth-map snapshot of every frame stayed allocated (3-4 MB a frame, 28 GB after two minutes of a fight);
the toolkit releases it since v0.18.0 (#502; `patches/0005` did before it), the process stays around 0.6 GB.

Audio works (BGM, voices, effects through SDL). The game's audio engine is Sony MultiStream: an SPU program
(image 3) plus an MP3 decoder `flashMP3.pic` that it loads from `/dev_flash`. What it took:
- An SPU thread's lifted image is chosen by the content of its image (two images had code at the entry address 0xD0/0xF0
  and MultiStream ran the wrong one); an event sent by an SPU through the interrupt mailbox waits a few ms for the PPU's
  `connect_event` that follows `group_start` (it answered ENOTCONN and ended the SPU program). Both in the toolkit since v0.16.0 (#362, #363).
- `main.cpp` sets `SPU_CH_BLOCK=1` (a read of an empty mailbox blocks instead of returning 0) and `SPU_INTERP_UNLIFTED=1`.
- The SPU program returns through a link register into the middle of its own functions, which the lifter had not made
  entries; `launcher/helpers/make_sc2_overlays.py` adds every call's return point. Its two DSP plugins are loaded into local store at 0x33680
  and are not patched after the copy; the script writes images of them at that address and registers them by their first
  16 bytes (`spu/sc2_overlays.c`). Interpreted, they made the SPU run at a third of real time: the game wrote 4 blocks of
  audio per 12 and the output was gated 33%, i.e. heavily distorted.
- `AUDIO_PEAK=1`, `AUDIO_WAV=<file>` (`patches/0003`, the toolkit's since v0.20.0, #606). (The interpreter's double-precision SPU instructions this port first added are in the toolkit since v0.15.0.)
- Metal backend gets a main menu with a "Quit <title>" item (the toolkit's since v0.20.0, #613); closing the window ends the process (`main.cpp` calls `_exit(0)` when `rsx_backend_pump()` reports the close), Cmd+Q and the item ask the guest to quit (`ps3_host_quit`, toolkit #544).
- `patches/0002`: `spu_register_ls_hook`, `SPU_GETLOG=<lo>,<hi>` (log MFC transfers touching an LS range), lr in the "synthesised stop" message. `patches/0001`: see below.
- The Metal window drops key down/up events (#613) (the pad polls the keyboard itself), so a keypress no longer plays the system alert sound.
- Image quality on the Metal path. The game renders 1280x720 with no anti-aliasing of its own. Since v0.16.0 the toolkit has FXAA 3.11 and
  contrast-adaptive sharpening in the present (`PS3_AA=fxaa`, `PS3_SHARPEN=0..1`) and anisotropic filtering of mipmapped samplers
  (`PS3_ANISO=2..16`), all off unless set; the launcher sets FXAA and 16x by default (`--no-fxaa`, `--af N`). FXAA also softens the
  HUD a little, it filters the whole frame. The old non-engine (vtable) path's anisotropy
  (`PS3RECOMP_METAL_AF`) was dropped with v0.20.0. `PS3RECOMP_METAL_HEADLESS=1 PS3RECOMP_METAL_PRESENT_DUMP=<dir>` (`patches/0007`) writes every 120th presented frame (and the unfiltered one as `_raw`).
- The window is resizable without stretching (`patches/0007`, the toolkit's since v0.20.0, #614). The drawable follows the window's size in device pixels (a Retina window
  is now presented 1:1 instead of being upscaled by the compositor), and the display pass fits the 16:9 picture into it and centres
  it, black elsewhere. Rendering itself stays 1280x720: the game's projection and UI are 16:9, so a different aspect would only
  stretch it. `PS3RECOMP_METAL_WINDOW=WxH` / `--window WxH` sets the initial window size. Only the draw-engine path does this.
- Online Mode (was `patches/0001`; the toolkit's since v0.18.0, #503). `cellNetCtlNetStartDialog*` used to report "connected" even though `cellNetCtlGetState` fails offline, so the
  game went on to create NP matching contexts whose callbacks never come and its menu sat on "Communicating. Please wait." for good.
  Offline the dialog now ends with `CELL_NET_CTL_ERROR_DIALOG_CANCELED`, and the game shows its own "You must be signed in to
  PlayStationNetwork to access online features." with Confirm; the menu stays usable. Online Mode itself is unreachable (the check
  happens when it is entered). `PS3_NET_ONLINE=1` restores the old "connected" answers.
- `patches/0010`: accessor functions for the thread-local state of the PPU trampoline and the SPU context, so a separate module can reach it (see docs/architecture.md). The LGPL ATRAC3plus decoder is optional (`PS3RECOMP_ATRAC_LGPL`, the toolkit's since v0.20.0, #611), the host is built without it.
- An SDL keyboard fallback for cellPad on Linux and Windows (the same pad mapping; the toolkit's since v0.20.0, #612).
- Windows (MinGW): the PPU loader builds with GCC (the toolkit's since v0.20.0, #610; `__thread` instead of `__declspec(thread)`, which GCC ignores, is the toolkit's since v0.16.0); cellAudio never mixes two blocks back to back on WASAPI (`patches/0003`); window icon hook (`patches/0009`).
- Windows, what kept the game at a frame a second with broken sound after the intro, and what got it running (measured on an
  Intel Core Ultra 7 258V with Arc 140V graphics):
  - The D3D12 backend keyed its vertex program cache on the microcode store from the start slot to the end of
    everything uploaded, so every upload behind the drawn program missed the cache and ran `D3DCompile` on the FIFO thread.
    The game's audio engine is fed from the same frame loop, which is where the "6 of every 14 blocks" came from. Fixed in the toolkit since v0.16.0 (#361).
  - The host is built with clang (`scripts/mingw-w64.cmake`): GCC's emulated TLS was a tenth of the SPU threads' time.
  - The Vulkan backend on Windows (`patches/0006`; the toolkit's since v0.20.0, #746, in a Win32 window). The D3D12 backend renders the scene into the 2x supersampled target but has
    no resolve for it (the engine's `patches/0005`), so the picture stayed black; Vulkan runs the same draw engine as Metal.
  - `patches/0005`: the engine released the previous depth snapshot on every new one, but the Vulkan backend reuses one
    snapshot per depth target, so the engine freed the texture it had just been handed and the shadow map (and the frame)
    came out magenta. Also one whole-surface readback per picture instead of one per resolve tile or band.
  - `patches/0006`: the Vulkan engine backend waited on the GPU after every draw, upload and clear (three frames a second in a
    fight); the work is now recorded into one command buffer and submitted at readbacks and presents (the toolkit's `VK_DRAW_BATCH=1` since v0.18.0, which
    `main.cpp` turns on; `0006` used to carry its own).
  - `patches/0005`: the per-frame front-buffer copy is a row copy instead of an accessor call pair per pixel.
  - `patches/0003`: with the frame faster, 5-10% of the audio blocks in a fight came out silent (crackle): the first fix, a
    4 ms minimum gap between two mixed blocks, measured from a `Sleep(1)` that wakes late, often left the game's audio
    thread less time than that. The mix is now paced on the 5.33 ms block clock with a high-resolution timer: 0% silent
    blocks and exactly 187.5 blocks a second (`AUDIO_RATE=1`, `AUDIO_WAV=`).
  - Raspy hits and voices on Windows only, two causes (`AUDIO_RATE=1` shows both): the device ran dry (`patches/0003` kept it one or two blocks
    ahead in a 20 ms buffer, a late wake of the mix thread was a click: up to 29 in 5 s; now 3 blocks ahead in a 100 ms buffer, mix thread
    above the game's threads), and the game's audio engine (an emulated SPU program) fell behind its 5.33 ms blocks, so a sound starting
    out of silence got only every other block for a few ticks ("holes"; 65 in 150 s of the title demos at normal priority, 7-15 at high).
    `main.cpp` sets `HIGH_PRIORITY_CLASS` and opts out of power throttling.
    Then WASAPI raw mode (no driver effects; `PS3_AUDIO_NO_RAW=1` for the shared-mode default) and a soft knee above 0.8 instead of a flat clip (76 clipped blocks in a 6-minute match).
  - What still held a fight at 20-35 frames a second was the frame thread (the one that drains the FIFO and presents):
    - `patches/0005`: the game resolves its 2x supersampled scene with six NV3089 tiles into VRAM and draws that to the
      screen with one full-screen pass; the engine read the scene back mid-frame, stored it into guest memory and then
      decoded and uploaded the same 3.6 MB as a texture. The resolve is now a GPU copy into a target the engine keeps
      for that guest image, and the full-screen pass samples it; guest memory gets the pixels only when a texture of
      another shape, a 2D transfer or a surface store touches those bytes (`RSX_ENGINE_GPU_RESOLVE=0` stores every
      resolve as before). Compared on the same frames with the old path: identical. About 38 frames a second.
    - `patches/0006`: a present was three submissions and three waits, one of them a full-frame readback for a debug
      hook; now one of each (toolkit since v0.18.0, #532/#552). The front-buffer copy's readback reuses its staging buffer. About 49.
    - `patches/0005`: every draw re-walked, byte-hashed and re-analysed the vertex program (hundreds a frame); that is
      now kept until the program changes. With `main.cpp`'s frame loop sleeping 1 ms instead of 4 (a finished frame
      waited out the sleep before it was drained and flipped), a fight runs at the 60 Hz cap.
    - Still left on the frame thread: the per-draw vertex fetch and command recording (about 9 ms of a frame in a
      fight) and the front-buffer copy to main memory (the game copies its picture out every frame; no draw reads it,
      so it is presumably for the CPU and stays a readback).
  - Tried and dropped: a fast path in the guest memory accessors that skipped their idle diagnostic hooks (well over half of
    the game thread in a fight). The frame thread limits the frame rate, so it gained nothing there, and with the old 4 ms
    audio gap it made the late audio blocks worse (17-20%).
  - `main.cpp`: a guest frame is presented (and its flip completed) at most once per 60 Hz vblank, as on a PS3 driving a 60 Hz
    output. On a 120 Hz display the FIFO swapchain otherwise let the game flip about 110 times a second. The game's
    animation advances a step per frame, so that is double speed: on a ProMotion Mac (CAMetalLayer at 120 Hz) menus and
    movies ran at 120 frames a second once the frame thread had become fast enough. The vblank clock is 1000/60 ms (it
    was a flat 16 ms, i.e. 62.5 Hz and everything 4% fast).
  - Only the Windows build of the Vulkan backend (`0006`, the toolkit's since v0.20.0), and the WASAPI mix thread in `0003` are
    Windows-only (the 1 ms frame-loop sleep is not). The rest of `0005` and `0006` changed the Vulkan backend, the draw engine and NV3089, which Linux
    shares (macOS shares the draw engine and NV3089), and the vblank cap applies everywhere. On Linux they fixed
    the same magenta picture after the intro: the first commit, run in WSLg on llvmpipe, showed only magenta in the attract
    demos at 0-8 frames a second; with the patches the demos draw correctly at about 10 (still the CPU rasteriser).
- The `if (_n++ < N)` log caps used signed counters that wrapped negative after 2^31 calls and then printed on every call (millions of `[spu] drain-resume` lines in battle); they saturate in the toolkit since v0.17.0 (#399).
- MP3 without firmware: MultiStream loads Sony's decoder `flashMP3.pic` into local store and calls one function of it per
  frame. `src/mp3_hle.c` answers that call on the host (decoder core: `src/third_party/dr_mp3_core.h`, dr_mp3/minimp3,
  public domain), through `patches/0002` (`spu_register_ls_hook`: host code in place of runtime-loaded SPU code at an LS
  address). The real decoder writes one 1152-sample big-endian s16 buffer per channel (left at heap+0x900, right 0x1000 bytes after it; the right one must be written or a stereo stream plays stale data as hiss) and keeps the voice's state in
  the two 4992-byte blocks MultiStream DMAs around every call; the contract is documented at the top of `mp3_hle.c`.
  `MP3_HLE=compare` runs the real `.pic` next to it (needs `SC2HD_REAL_PICS=1` so the real files are used): about 9% of the
  frames differ from the real one by more than 4 LSB (up to ~1400), all MS-stereo frames at transients, where the real
  decoder also differs from ffmpeg; the host output matches ffmpeg. `MP3_HLE=off` interprets the real `.pic`;
  `MP3_DUMP=<prefix>` writes the frames and PCM for offline checks.
- The loader needs the two `.pic` files to exist, with the right sections (it reads the section headers): `launcher/helpers/
  make_firmware_stubs.py` writes same-shaped stand-ins (no Sony code) to `<data>/games/<id>/run/dev_flash_stubs`, and the
  launcher puts that directory first in `PS3_DEV_FLASH`, a ':'-separated list (the toolkit's since v0.20.0, #605). The firmware's `.pic` files are not used, and
  nothing else is read from `/dev_flash`.

Open:
- Movie audio/video sync ignores the game's `UpdateAvSync` feedback: pictures follow the PCM the game has taken (the game's audio
  output runs a little slower than the wall clock, so a wall-clock video clock drifts away from the sound), minus a fixed 100 ms.
- Input was only driven through `PAD_SCRIPT`/`PAD_FILE`; the keyboard fallbacks (macOS, Linux; Linux only with synthetic key events) and real controllers are untested.
- Rare FIFO decode failures (`FIFO JUMP to unmapped IO ... drain stops`, 0-3 per minute, most often while a battle loads) lose that frame's commands.
- `[mfc] REJECTED malformed transfer` from SPU image 2 appears now and then.
- Windows draws through the Vulkan backend (fights at the 60 Hz cap on an Arc 140V once the stage's shaders are built), Linux draws through the toolkit's Vulkan backend in an SDL2 window (null backend without a display; only seen on llvmpipe, under Xvfb and in WSLg, never on a GPU); `rsx_live_draw.c` (D3D12) lacks the supersample resolve of `patches/0005`.
- "chain gives up" after 20 s is harmless (job chains starting with a GUARD the game has not notified yet).
