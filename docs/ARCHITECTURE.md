# Architecture notes

Implementation details through Milestone 10. Paths below are relative to the repository root. See [README](../README.md) for build/run instructions and current status.

## Portable deployment

`global.json` selects SDK 11.0.100 or a later stable 11.0 feature band. All three
applications and the verification helper target `net11.0-windows`, using the
default C# language version for .NET 11. Version 0.10.1 publishes include .NET 11
reference/runtime dependencies. The historical M10 version 0.10.0 ZIP retains
its original bundled 8.0.32 runtime.

The .NET 11 migration passed Release builds, the three-scene 15/30/60 FPS and
allocation suite, fullscreen and maximized-window checks, session/power notification
tests, and independent lifecycle/crash recovery. A short Balanced Maple sample
measured 29.68 FPS and 0.313% machine-normalized CPU with zero render-thread
allocations and no handle growth. Packaged Settings/tray controls and real
lock/unlock resume were also verified.

`scripts/publish-portable.ps1` publishes the WPF controller, renderer, and tray as
separate self-contained `win-x64` .NET 11 applications. It places the controller
at the root and the companion publishes in `Renderer/` and `Tray/`. The
controller's regular copy targets are skipped in this mode so each companion
comes from `dotnet publish`. The script keeps build intermediates in its staging
directory, checks required app hosts, runtime components, renderer dependencies
and PNGs, includes dependency notices, then creates the ZIP. Embedded shader
bytecode ships in the renderer DLL.

Each process loads its local runtime. The renderer avoids the Windows Desktop
runtime used by WPF and WinForms. This duplicates some files in the ZIP and lets
each executable start independently. Trimming is disabled for WPF and WinForms
compatibility. Folder publishing preserves executable-relative lookup, and
ReadyToRun is disabled pending a measured startup benefit.
[.NET publishing options](https://learn.microsoft.com/en-us/dotnet/core/deploying/)
[Windows trimming compatibility](https://learn.microsoft.com/en-us/dotnet/core/deploying/trimming/incompatibilities)

Lookup is based on `AppContext.BaseDirectory`. The controller finds both companion
executables under its own directory, the tray looks one level up for the controller
and renderer, and the renderer loads PNGs under its own `Assets/`. Preferences
and diagnostics continue to live in LocalAppData. An opt-in startup registration
uses the extracted renderer's absolute path, so moving the folder requires
registering the new path if startup is desired.

## Optional tray and sign-in startup

`PixelWallpaper.Tray` is a separate Windows Forms `NotifyIcon` application with
one message loop, a context menu, and a hidden window for registered broadcasts.
It starts explicitly from WPF, and has its own session-local instance mutex.
The menu refreshes on open, renderer exit/ready, and preference-change messages.
There are no periodic checks. Exit Tray removes the icon, lets any current command
finish, and disposes the connection. The renderer and its GPU resources stay live.
Open Settings starts the normal WPF application; an existing instance receives
the open-settings broadcast and restores its window.

Both controls use `src/Shared/RendererClient.cs` and `SettingsStore.cs`. Settings
persist within the same command gate as live mutations or scene replacement. When
the renderer is stopped, the client compares its last observed preferences with
disk before writing. A real save posts a preferences-changed message, so the
other control can refresh; a read of unchanged preferences sends no message.

`StartupRegistration` in the WPF project owns the current user's `PixelWallpaper`
value in `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`. The value contains
the quoted renderer executable path and `--startup`. The checkbox reads the
registration. Windows controls launch timing and can disable it through Startup
Apps. Startup uses the same renderer instance mutex as manual and preview mode. It retries
Explorer discovery every 500 ms for about 15 seconds (plus any final discovery
call), before any GPU setup. The render window marks initialization for clients
while startup reads saved preferences under the existing command gate. Exhausted
retries or fatal initialization errors write the bounded renderer diagnostic and
exit. Startup launches neither WPF nor the tray, and retains the existing behavior
on Explorer loss. [Windows Run key documentation](https://learn.microsoft.com/en-us/windows/win32/setupapi/run-and-runonce-registry-keys)

## Independent lifecycle and live-state authority

The controller now owns only its connection handle, not the renderer lifetime.
`ControllerLifetime` and private `--owner` arguments were removed. Start uses
`ShellExecute` for a standalone renderer WinExe, with no controller-owned stdio
pipes. Normal Close waits for the current command, disposes the connection, then
exits WPF. A controller crash also leaves the renderer alive. Explicit Stop sends
a bounded close request and waits for process exit. The existing hotkey/`--stop`
and Explorer-host loss paths remain unchanged.

`RendererClient.ConnectAsync` discovers the hidden control HWND, retains the real
process handle, checks its image/session, window PID and protocol signature, then
reads one atomic packed status message. This carries scene, performance mode,
fullscreen preference, stopping flag and revision. The live renderer is authoritative:
The clients update controls and save those values to JSON.
Stopped-state preferences still come from JSON. Start finding an existing renderer
adopts it without applying stale launch defaults. Reconnection occurs at opening,
focus activation or menu opening, and the renderer Ready broadcast.

The renderer-instance mutex still prevents duplicate renderers, including raw
simultaneous executable launches. A separate `Local\PixelWallpaper.Commands.v1`
mutex serializes controller transactions across processes. `RendererCommandGate`
waits at most fifteen seconds and releases in finally; abandoned ownership after
a crashed controller is accepted. A command runs synchronously on one Task worker
so OS mutex ownership never crosses an await. There is no resident gate thread or
service. A scene switch retains the gate through old exit, replacement startup,
and persistence.

Before mutation, the client compares the observed process creation time/revision
with fresh live status. The renderer also atomically checks the expected revision
on its message thread before applying FPS/fullscreen changes. Stale settings are
rejected and actual values are refreshed for retry. Process handles and HWND PID
checks guard stale/reused identities. Status reads, acknowledgements and settings
decoding allocate only during explicit controller work; the warmed renderer loop
has no new allocation or resource recreation path. Stop ignores preference-only
revision changes but rejects a replacement process unseen by that client.

Each IPC send is bounded to one second and process-exit waiting to five seconds.
After manual Start, the control surface checks for the endpoint every 100 ms for
up to seven seconds.
An initializing or stopping renderer produces a bounded wait/actionable error;
it is never force-killed or automatically restarted. A controller crash between
the Stop and Start of a scene change can leave the wallpaper stopped. Reopen and
explicitly Start to recover; a slow initialization may finish after its timeout.

`RendererDiagnostics` writes a single bounded local error file only on a background
renderer failure. Startup readback matches PID plus creation time. No log stream
stays open; direct standalone launches retain their error dialog. The local Win32
IPC/version checks are compatibility/identity checks, not an authentication boundary.
Same session/elevation and a compatible renderer are required; older renderers
must be stopped via `--stop` before upgrading. No automatic Explorer recovery.

## Giant Maple Tree

`MapleTreeScene` reuses the static background and Campfire's existing sprite path.
No renderer, shader, frame-pacer, pause-manager, or desktop-host changes are needed.
The trunk, hill, clouds, and most canopy pixels are baked into one 480×270 image.
Only four 32×24 canopy accents, three 32×12 grass patches, and up to four 8×8
leaves move. The three small overlay textures total 5 KiB of decoded pixels.

`LocalizedSwayLayer` is shared by canopy and grass. Each instance loads one texture
once and retains its placement/offset arrays. Campfire's `SpriteAnimationClock`
supplies a 64-tick cycle at 8 Hz (eight seconds), independent of the render cap.
Offsets are recalculated only on clock changes and rounded to whole pixels;
canopy amplitude is two pixels and grass amplitude one. Phase offsets keep the
patches from moving in unison. No individual blades or branches are simulated.

`FallingLeafParticleLayer` has four value-type slots and one retained PRNG. It
attempts a single spawn after 1.5 scene seconds, then every 3.5–5.5 seconds. A full
pool skips that attempt. Leaves drift down at 7–10 pixels/second for 10–13 seconds,
with slight horizontal drift, a three-pixel oscillation, and fade-in/out. Two 8×8
silhouettes alternate at 2 Hz instead of adding rotation machinery. Slots recycle
in place. Draws reuse the existing six-vertex sprite buffer and stack quad.

All motion uses scene delta time. The unchanged blocked pause/resume path freezes
sway clocks, spawn countdown, positions and lifetime without a catch-up burst.
There are 9–13 small draw calls including background/upscale, depending on the
number of active leaves. No new dependency, shader, render target or frame buffer.
Scene construction unwinds already-loaded textures on failure; disposal releases
leaves, grass, canopy, then background before the renderer is disposed.

Static clouds were chosen deliberately: localized tree/grass/leaf motion tests the
milestone without another moving layer. The existing process restart on scene
selection remains unchanged. `maple-tree` is one new accepted settings ID and IPC
scene code 3; the JSON schema, defaults and live performance/fullscreen options
are unchanged. Older settings files continue to load.

## Campfire and scene selection

`SceneFactory` selects `RainyForestScene`, `CampfireScene`, or `MapleTreeScene` from
the validated scene setting. Each implements the same `IScene` interface.
The existing Rainy Forest implementation and art are unchanged. No scene knows
about WPF, Explorer, IPC, or Windows pause notifications.

Campfire draws a reused `StaticBackgroundLayer`, a `LightweightFireGlowEffect`,
a `SpriteAnimationLayer`, then an `EmberParticleLayer`. Glow precedes the fire
so transparent light does not wash out the flame. There are five draw calls in
total including the upscale pass; Rainy Forest retains its three draws.

`SpriteAnimationClock` accumulates scene delta time at a configurable animation
rate. The fire strip has eight 32×40 frames at 8 FPS, independent of the renderer's
15/30/60 FPS cap. Only the selected UV cell changes on animation ticks. Paused
scenes receive no updates; the unchanged pacer resets the resume delta, so fire,
embers and glow do not advance through time spent paused.

The sprite path adds one six-vertex dynamic buffer, one small vertex/pixel shader
pair, an input layout, and a straight-alpha blend state. They are created lazily
only when loading a sprite texture. A stack-allocated six-vertex quad uploads
120 bytes per sprite draw. It reuses the existing point sampler, internal target,
and presentation path. Opaque background and upscale draws explicitly reset the
blend state. There are no extra render targets, constant buffers or postprocesses.
WIC uploads immutable straight-BGRA textures once; no files stay open.

`EmberParticleLayer` keeps 12 structs and 72 colored vertices. Recycle overwrites
one struct, using a retained seeded PRNG. Integer pixel coordinates, upward motion,
small horizontal drift and age-based alpha create a sparse effect. The existing
particle buffer/color shader draws them with alpha blending. Rain keeps its
original opaque path. Glow is a 64×48 quantized-alpha ellipse with a bounded
scene-time accumulator and a small opacity oscillation; there is no bloom or blur.

Changing only the scene makes `RendererClient` await a full clean stop before
starting the selected scene with `--scene`. The controller stays open. This avoids
runtime scene/resource replacement and keeps GPU ownership at process lifetime.
Only one renderer exists at a time; startup failure leaves an actionable stopped
state. Performance mode/fullscreen preferences travel to the replacement process.
Changing those preferences within the same scene still uses the original live
scalar messages. `ReadScene` adds a scalar scene identity for attaching to an
existing renderer; the unsupported zero response from Milestone 5 means Rainy
Forest. The existing packed performance/fullscreen payload is unchanged.

The JSON schema and location are unchanged. Older Rainy Forest settings remain
valid; `campfire` and `maple-tree` are also accepted wallpaper IDs. No dependency was
added. Constructor failure releases partially loaded scene textures; normal
shutdown releases the scene before the renderer's shared sprite pipeline.

## WPF controller and renderer boundary

`src/PixelWallpaper.App` is a small `net11.0-windows` WPF executable. The existing
renderer remains a separate executable. WPF does not host the swap chain or load
Vortice; its package graph has no third-party UI dependencies. Development builds
copy the renderer and tray outputs into their companion subdirectories. The
project references are build dependencies with assembly referencing disabled.

`MainWindow` contains the two buttons, data-driven wallpaper/mode lists, fullscreen
checkbox, and status/error text. There are three wallpaper IDs. No scene
manager, plugin discovery, tray lifetime, or MVVM framework was introduced.
`RendererClient` tracks a `Process` handle, serializes user actions through the UI,
and uses process-exit events for status updates. There is no recurring UI timer.
Startup endpoint discovery is bounded to seven seconds with 100 ms waits on a
command worker; those checks stop after connection.

`src/Shared` contains small source files linked into the executables:
settings, protocol, command gate and error diagnostics. A hidden
`RendererControlWindow` receives scalar Win32 messages. The payload contains a
validated FPS value (15, 30, or 60) and one fullscreen-pause bit. `SendMessageTimeout`
bounds command waits to one second, and an acknowledgement/readback confirms
application. No pointers, image data, or JSON cross this process boundary.
All option changes execute on the existing message/render thread, so no locks or
GPU-resource reconstruction are needed. The endpoint also exposes frame starts,
pause reasons, and allocation counts for explicit verification; the WPF app does
not continuously read these counters.

A single registered startup broadcast allows an open WPF window to discover a
new standalone renderer. The controller also checks for an existing renderer when
opening. A compatible attached renderer supplies live preferences; older
prototypes need a clean stop/restart before using the new lifecycle protocol.
Process IDs are checked before control/stop requests. The existing renderer mutex
prevents duplicates; a second renderer exits with code 2 before desktop/D3D setup.
A separate controller mutex prevents duplicate settings windows.

`SettingsStore` reads/writes three JSON preferences under the current user's
`LocalApplicationData/PixelWallpaper/settings.json`. Defaults are Rainy Forest,
Balanced/30 FPS, and fullscreen pause enabled. Validation rejects unknown scene
IDs/modes; missing or invalid data uses defaults with an error message for invalid
files. Saves flush a temporary file and replace the destination on the same
volume. Clients read settings on demand and sign-in startup reads them once.
Running state is not persisted. The opt-in Windows registration controls sign-in
launch independently of the three JSON preferences.

Closing the settings window waits for any in-flight control action and disconnects
without Stop. WPF's final Close is dispatched after its original Closing callback
returns. Minimizing leaves both processes active; closing removes the WPF process.
Only an explicit Stop waits for renderer shutdown and reports timeout for retry.
Preferences do not affect the 480×270 scene, texture sampling, desktop hierarchy,
mandatory WTS/power pause reasons, or resource ownership.

References: [bounded Win32 messages](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-sendmessagetimeoutw),
[process exit events](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.process.enableraisingevents?view=net-8.0),
and [WPF application lifetime](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/app-development/application-management-overview).

## Desktop host and recovery

Desktop integration is isolated under `Windows/`. `RainyForestScene`, its layers,
`D3D11Renderer`, shaders, and `FramePacer` have no Explorer knowledge and were
unchanged for Milestone 3. Milestone 4 adds a small runtime manager and a pause
input to the pacer; the renderer, scenes, and desktop host remain unchanged.
No dependency was added.

Explorer's hierarchy is inspected at startup, rather than inferred from an OS
version number. On the tested Windows 11 raised-desktop layout, `Progman` owns a
layered `SHELLDLL_DefView` icon surface and a `WorkerW` wallpaper sibling. Our
opaque layered child is parented to `Progman`, below the icons and above that
wallpaper sibling. On the older layout, discovery looks for the Explorer-owned
top-level `WorkerW` immediately following the icon host in Z-order and parents
the renderer there. Every selected host is checked against Explorer's process.
Input-transparent/no-activate styles keep desktop input with Explorer.

Discovery uses `FindWindow`, `FindWindowEx`, `EnumWindows`, and a one-second
`SendMessageTimeout` for Explorer's undocumented `0x052C` request. Attachment uses
`SetParent`, explicit child/window styles, and `SetWindowPos`. The render HWND is
created with the host's DPI awareness context to avoid a cross-process DPI reset.
The selected primary monitor's full bounds are mapped to the parent's coordinates,
including the area underneath the taskbar. Display/settings and host-location
messages update bounds; the existing resize path updates the swap-chain buffers.
This does not enumerate or render additional monitors.

Two Explorer-scoped WinEvent hooks report host destruction and location changes.
A hidden top-level control HWND receives shutdown, display/settings, and
`TaskbarCreated` messages. Events post work to the same message/render thread;
there is no host polling thread, periodic host scan, or per-frame discovery.

Shutdown releases the pacer, scene, and D3D resources first, unregisters runtime
notifications and destroys their hidden window, then removes desktop hooks and
the hotkey, hides/detaches the owned render window, restores its original parent,
styles and bounds, and destroys the owned windows. Partial initialization also
cleans up. The application does not hide/destroy Explorer windows, change Explorer
styles, or change the saved wallpaper. A shell-created WorkerW remains Explorer-owned.

If discovery/attachment fails, the application releases its resources and reports
the error; `--windowed` is an explicit fallback. If Explorer destroys/replaces the
host during a run, rendering stops and the process exits. **After restarting
Explorer, launch the renderer again manually.** Automatic reattachment is deferred.

### Compatibility limits

The raised-desktop branch was tested on Windows 11 25H2.
The legacy WorkerW branch is implemented but has not been verified on Windows 10.
Custom shells and unrecognized hierarchies are rejected. The shell request and
animated-wallpaper placement are undocumented contracts and may change in future
Windows updates. Changing themes/desktop modes can recreate host windows and
therefore require a manual relaunch too. Automatic device-loss recovery is also
outside this milestone. Normal or maximized application windows continue to allow
rendering; completely covering the desktop with ordinary windows is not an
additional pause condition.

The approach follows the observed modern hierarchy discussed by the
[Lively maintainer](https://github.com/lively-community/lively/issues/2074), with
our own checked attachment/lifetime code. Microsoft's
[SetParent documentation](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setparent)
documents the style and DPI constraints. The documented
[IDesktopWallpaper API](https://learn.microsoft.com/en-us/windows/win32/api/shobjidl_core/nn-shobjidl_core-idesktopwallpaper)
controls images/slideshows rather than hosting a continuously rendered HWND.

## Runtime pausing and suspension

`RuntimeStateManager` owns a separate hidden top-level notification HWND. It runs
on the existing message/render thread in both desktop and preview modes. It has
no scene or D3D references, worker threads, task loops, or managed timers.
`PauseReason` is a small flags enum:

| Reason | Source / clearing condition |
| --- | --- |
| `None` (active) | No pause reasons remain. |
| `Fullscreen` | Foreground application covers the wallpaper's primary monitor; clears after it leaves fullscreen or loses foreground. |
| `Locked` | WTS lock/unlock messages for this process's Windows session. |
| `DisplayOff` | `GUID_SESSION_DISPLAY_STATUS`: off (0) pauses; on (1) or dim (2) clears. |
| `Suspended` | `PBT_APMSUSPEND`; cleared by critical, normal, or automatic resume notifications. |
| `Disconnected` | WTS console/remote disconnect or logoff; cleared on connect/logon. |

Reasons overlap. Unlocking does not resume while display-off is still set, and
a power-resume notification does not clear a session lock. Registration occurs
before reading initial `WTSSessionInfoEx`, so startup does not assume an unlocked,
connected session. The native WTS buffer is freed immediately. Registration or
initial-session-query failures report an error and clean up rather than silently
disabling required suspension behavior.

### Fullscreen decision

`FullscreenDetector` checks only the foreground top-level window. It excludes
the renderer's process, desktop/taskbar surfaces, minimized, invisible, and DWM
cloaked windows. The foreground window must be on the wallpaper's primary monitor.
Both DWM's visible frame bounds (without invisible resize borders) and the client
rectangle mapped to screen coordinates must cover the **full monitor bounds**,
rather than just its work area. Queries use per-monitor DPI awareness for consistent
coordinates and reuse stack/value data. An ordinary maximized window normally
fails because the client area excludes its title bar and/or taskbar space.

An out-of-context `EVENT_SYSTEM_FOREGROUND` hook queues a coalesced refresh when
focus changes. One native `WM_TIMER` check every **1 second** catches F11, resizing,
and fullscreen transitions within the same foreground HWND. No fullscreen query
runs each frame. This timer is removed while locked, disconnected, suspended, or
display-off, and reinstated when interactive again. While paused for fullscreen
alone, the one-second check stays available so in-place exits are detected.

This is a practical visibility heuristic, not an authoritative query of a game's
exclusive swap-chain mode. Borderless content covering the full screen counts as
fullscreen. A custom borderless maximized application whose client area covers the
entire monitor is indistinguishable from borderless fullscreen and also pauses.
Foreground overlays can cause rendering to resume even while a game remains
underneath. A window on another monitor does not pause this primary-monitor
wallpaper; multi-monitor policy remains out of scope. If geometry/DWM information
cannot be read, the detector conservatively leaves rendering active. Transitions
within one HWND may take about a second to be detected; Windows message scheduling
can add delay. Mixed-DPI and exclusive-game combinations have not all been tested.

### Blocking and resume

`FramePacer` pumps messages and checks pause state before allowing another frame.
While paused it cancels the frame timer and excludes both frame timer and DXGI
readiness handles from its infinite message-aware wait. Scene updates, resize
work, drawing, and `Present` are skipped together. Notifications and shutdown
messages remain responsive. An already-submitted frame can finish after a pause
event; no further frames are submitted after that event is processed.

Every reason change increments a small timing version. The pacer resets elapsed
time when that version changes, even if suspend and resume are processed in one
message batch. The first resumed particle update receives zero delta; there is no
catch-up burst. Previously consumed DXGI readiness stays latched correctly until
the next actual frame. The device, texture, buffers, and scene remain allocated;
pausing does not promise lower RAM/VRAM usage. Normal shutdown still disposes them.

Power handling uses supported `WM_POWERBROADCAST` notifications and
`RegisterPowerSettingNotification`, without changing power plans, preventing
sleep, requesting execution-state overrides, or waking the machine. Display
status is session-wide, not an independent per-monitor power reading. A monitor
switched off with a hardware button may not notify Windows. Modern Standby and
driver notification order can vary; display-off and lock reasons are retained
until their own corresponding resume events. GPU removal/driver reset during
sleep still uses the existing error-and-exit path; automatic device-loss and
Explorer recovery remain out of scope.

API references: [WTS session registration](https://learn.microsoft.com/en-us/windows/win32/api/wtsapi32/nf-wtsapi32-wtsregistersessionnotification),
[initial session flags](https://learn.microsoft.com/en-us/windows/win32/api/wtsapi32/ns-wtsapi32-wtsinfoex_level1_w),
[session display-status notifications](https://learn.microsoft.com/en-us/windows/win32/power/power-setting-guids),
and [DWM window attributes](https://learn.microsoft.com/en-us/windows/win32/api/dwmapi/ne-dwmapi-dwmwindowattribute).

## Scene and layer structure

```text
IScene (Update, Render, Dispose)
└── RainyForestScene
    ├── StaticBackgroundLayer  — one immutable GPU texture + shader resource view
    └── RainParticleLayer      — fixed arrays of drops and colored vertices
```

`Program` constructs one renderer and one `RainyForestScene`. The renderer owns
the frame, internal render target, reusable vertex upload buffer, and presentation.
The scene supplies the draw order: background, then rain. Only the rain receives
updates. The two layers are small concrete classes; no scene manager, layer
registry, or additional layer interface is needed for this milestone.

`StaticBackgroundLayer` owns its `TextureResource`. Construction uses Windows
Imaging Component (WIC) to decode the PNG into BGRA pixels, creates a 480×270
immutable Direct3D texture once, then releases the decoder, COM objects, file
handle, and temporary pixel buffer references. No image data is retained on the
CPU by the scene. Each frame reuses the same shader resource view. The background
and final upscale use the existing point-sampled fullscreen-triangle pipeline.

## Code map

| File/class | Responsibility |
| --- | --- |
| `Program.cs` | Owns startup, one-thread message/render loop, shutdown, and error reporting. |
| `Control/RendererArguments.cs` | Validates standalone/controller launch options. |
| `Control/RendererControlWindow.cs` | Acknowledges live settings on the render thread; supplies development counters. |
| `Shared/RendererCommandGate.cs` | Bounded cross-process serialization of explicit commands. |
| `Windows/RenderWindow.cs` | Creates the HWND, processes close/resize/DPI messages, and records minimization. |
| `Windows/NativeMethods.cs` | Small set of Win32 interop declarations. |
| `Windows/DesktopNative.cs` | Explorer discovery, parenting, styles, DPI, events, and hotkey interop. |
| `Windows/DesktopHostInfo.cs` | Finds and validates the modern Progman or legacy WorkerW host. |
| `Windows/DesktopHost.cs` | Attaches/sizes the render window, handles host events, and restores window state on disposal. |
| `Runtime/PauseReason.cs` | Independent overlapping reasons for pausing; zero means active. |
| `Runtime/RuntimeStateManager.cs` | Notification HWND, WTS/power subscriptions, foreground hook and one-second geometry fallback. |
| `Windows/FullscreenDetector.cs` | Allocation-free foreground client/frame/monitor checks. |
| `Windows/RuntimeNative.cs` | Small set of WTS, power, timer, foreground and DWM declarations. |
| `Rendering/D3D11Renderer.cs` | Owns device, swap chain, buffers, shaders, render targets, and disposal. |
| `Rendering/ColoredVertex.cs` | Compact 12-byte position/color vertex. |
| `Rendering/Shaders/` | Simple color and point-sampled upscale shaders, source and embedded bytecode. |
| `Rendering/PngTextureLoader.cs` | Startup-only WIC PNG decode, validation, upload, and partial-failure cleanup. |
| `Rendering/TextureResource.cs` | Owns a texture and its shader resource view. |
| `Scenes/IScene.cs` | Minimal scene contract: update, render, and disposal. |
| `Scenes/RainyForestScene.cs` | Composes background and rain in draw order; owns its layers. |
| `Scenes/Layers/StaticBackgroundLayer.cs` | Loads once, draws the same texture, and disposes it. |
| `Scenes/Layers/RainParticleLayer.cs` | Reusable fixed arrays, delta-time motion, and batched rain geometry. |
| `Timing/FramePacer.cs` | 15/30/60 FPS caps and blocking waits that also service window messages. |

## Timing and resource use

The window and Direct3D immediate context run on the same thread. A monotonic
`Stopwatch` deadline enforces the selected 15/30/60 FPS interval (30 by default). A
one-shot Windows waitable timer sleeps until the deadline;
`MsgWaitForMultipleObjectsEx` also wakes for window messages. No `SpinWait`,
`Sleep(0)`, periodic callbacks, or `timeBeginPeriod` is used. The timer requests
per-timer high resolution on Windows 10 1803+ so a 33.33 ms deadline does not
regularly round to about 46.9 ms (21 FPS). Older systems fall back to an ordinary
timer. It wakes for frame deadlines only and is canceled while minimized.
The ordinary-timer fallback allows 1 ms coalescing tolerance; high-resolution
timers use zero tolerance. Scheduler jitter and presentation can make actual FPS lower
than the cap; this is an upper limit, not a promise of exact cadence. A live mode
change cancels the pending timer, schedules the new interval, and resets particle
delta time. No device/scene recreation is involved.

A two-buffer flip-discard swap chain uses a DXGI frame-latency waitable handle
and maximum frame latency of one. Both deadline and DXGI readiness are required
before drawing, including the first frame. Once readiness is consumed, the
pacer remembers it until a frame begins; it never repeatedly waits on a ready
handle. VSync handles presentation; it does not supply the selected FPS cap.

When minimized, the timer is canceled, timer/DXGI handles are excluded from the
wait, and only window messages wake the thread. Resume resets elapsed time.
Late frames never cause catch-up bursts; movement delta is clamped to 100 ms
after other long interruptions, such as dragging the window.

Each active frame clears the small scene target, draws one background triangle
and one rain batch, then draws one upscale triangle into the window back buffer. The scene is
redrawn in full; this milestone does not implement dirty rectangles. There are
no per-frame managed allocations in the intended render path after warmup.
The two window-sized swap-chain buffers still consume GPU memory, even with a
small internal texture. The background adds one 480×270 BGRA texture (about
506 KiB of pixel storage before driver overhead). GPU, driver, and .NET runtime overhead must be measured.

Resources are created once and reused. Resize releases all references to the old
back buffer before `ResizeBuffers`; the fixed internal scene texture is retained.
`using` releases the control endpoint, pacer, scene texture, renderer, runtime
subscriptions/window, desktop host, then render window,
including on exceptions.
Renderer construction cleans up partial initialization. Shutdown clears context
bindings, releases resources and COM wrappers, closes wait handles, flushes
deferred destruction once, and releases context/device. No GC-forced cleanup or
per-frame GPU synchronization query is used.

The app stops with an error dialog on initialization/device/presentation failure;
automatic device-loss recovery is outside this milestone.

## Dependencies and shaders

Direct packages: `Vortice.Direct3D11`, `Vortice.DXGI`, and `Vortice.Direct2D1`,
all pinned to 3.8.3. The last package supplies the `Vortice.WIC` image-decoding
types; this application does not create a Direct2D renderer. The compatible
Vortice assemblies reuse the existing Vortice/SharpGen dependencies.
`packages.lock.json` records the resolved dependency graph. Vortice pulls in
`Vortice.DirectX`, `Vortice.Mathematics`, `SharpGen.Runtime`, and
`SharpGen.Runtime.COM`, with the latter two currently using 2.4.2-beta as required
by Vortice. The .NET 11 framework supplies Microsoft runtime libraries such as
System.Text.Json. Referencing these assemblies does not start background JSON
processing or any browser/framework service.

No shader compiler is loaded by the running renderer. The six small `.cso`
files are embedded resources, generated from the adjacent HLSL files. After
editing HLSL, regenerate and rebuild:

```powershell
& .\tools\Compile-Shaders.ps1
dotnet build .\PixelWallpaper.sln -c Release
```

The development script uses the Windows `d3dcompiler_47.dll` through a temporary
PowerShell `Add-Type` wrapper, without an additional NuGet dependency or requiring
the Windows SDK shader tools. Pixel shader resources explicitly disable culture
inference because `ps` is also a language code.
