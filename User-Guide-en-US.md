# SHCdyna User Guide

Downloads · [Android 1.4.2](https://github.com/RuolunWeng/SHCdyna/releases/tag/v1.4.2) · [Desktop 1.4.0](https://github.com/RuolunWeng/SHCdyna/releases/tag/v1.4.0)

SHCdyna turns Faust DSP into a touchable, motion-aware mobile instrument. This
manual is for musicians, students, teachers, and performers. It covers the
Desktop Companion, Android, and iOS without assuming programming knowledge.

## 1. Platforms and the runtime model

| Platform | Main job | Runtime |
| --- | --- | --- |
| Desktop Companion | Create, browse, package, transfer Pieces, build Android AOT | Windows/macOS |
| Android | Import, perform, read sensors, optionally run verified AOT | Interpreter first; AOT opt-in |
| iOS | Receive and perform Pieces or Collections | libfaust Interpreter |

`.FaustPiece` and `.FaustPieceCollection` are shared transfer formats.
Teaching Collections are presets, not a separate format. A custom Collection can
contain any selected valid Pieces.

## 2. Install and prepare

### Desktop on Windows

Run `SHCdyna-Desktop-Setup-x64.exe` and launch **SHCdyna Desktop**.
Open **Setup** and choose **Check Again**. The Windows package includes the
Android platform tools and a WebView2 bootstrapper. **Open Guided Installer** can
help install Faust, Wasmtime, Bash, jq, and archive tools. Restart Desktop after
tool installation. **App ready** is enough for authoring; Android transfer needs
**Android ready**; Android AOT needs **AOT ready**.

For a distributed copy, choose **Import or Renew License** in Setup and select
the `.SHCdynaLicense` supplied with the installer. The same license format works
on Windows and macOS and is not tied to one computer. Setup shows its UTC
expiration and remaining days. Import a newly supplied signed file to renew it.

### Desktop on macOS

Open the signed DMG, drag the app to Applications, then inspect **Setup**.
Use **Open Guided Installer** for Android and AOT tools. macOS provides the
system sharing service used by **Share to iOS...**.

Import the supplied `.SHCdynaLicense` from Setup in the same way as Windows.
When a license is missing or expired, authoring, browsing, export, and backup
remain available; transfer, iOS sharing, and Android AOT operations are blocked.

### Android and iOS

Install the trusted Android APK and allow microphone access on first launch.
For Desktop transfer, enable Developer options and USB debugging, connect by
USB, and accept the authorization prompt. Install iOS SHCdyna from its trusted
App Store source; received Pieces can be opened without Desktop.

## 3. The normal workflow

```mermaid
flowchart LR
  A[Faust source] --> B[FaustPiece]
  B --> C[Desktop Browse]
  C --> D[Android interpreter]
  C --> E[iOS interpreter]
  D --> F[Export request]
  F --> G[Desktop verified AOT build]
  G --> H[Android AOT]
```

Select a `.FaustPiece` in **Browse Sources**. It becomes **Current Piece**.
Choose **Send to Android** or **Share to iOS...**. Android first runs the
interpreter. Only then should you open **Deploy**, refresh requests, check the
matching row, and choose **Build + Deploy**. A fresh verified Android AOT is
shown with `[AOT]`; otherwise the protected interpreter fallback is expected.

**AOT means Ahead-Of-Time compilation:** the executable module is compiled
before performance rather than while the phone opens the Piece. A
`.FaustPiece` contains Faust source and resources, so Android can run it
immediately with Interpreter/MIR. The Android Wasmtime runtime only loads a
compatible precompiled `.cwasm`; it is not a complete arbitrary on-device
Faust/Wasm/AOT compiler.

Bundling that complete toolchain would add substantial package, dependency,
and OS compatibility cost. An AOT module must also match the exact Piece
source and resources, Android ABI, Wasmtime version, and build settings. The
request therefore binds one device, one Piece, and one source revision to the
Desktop build:

```text
Phone receives Piece -> Interpreter runs immediately
-> phone exports a Piece/device request
-> Desktop compiles with the complete trusted toolchain
-> Desktop returns AOT with manifest, provenance, and SHA-256
-> Android verifies an exact match before execution
```

After source or resources change, the old AOT is stale and must be rebuilt.
Android rejects a target, digest, capability, startup, or audio-health mismatch
and returns to the matching Interpreter Piece. The extra steps provide correct
targeting, exact version correspondence, and protection from incorrect or
replaced executable material. This rule applies to both a standalone
`.FaustPiece` import and a Collection member update: Android marks the old
same-name AOT stale, stops it if it is running, loads the new source through
Interpreter, and exports a fresh request. The old AOT files remain only for
diagnosis; do not delete the whole Piece just to update it. Refresh Desktop
requests and use the matching row's **Build + Deploy** or **Generate + Rebuild
AOT**. iOS currently remains interpreter-only.

## 4. Collections

In **Browse Sources**, choose a teaching preset (85, T30, C30, P20, or A5), or use
the custom builder to check any valid Piece rows. Give the package a name and,
for durable updates, a stable Collection ID. Build once, verify it, and transfer
that exact `.FaustPieceCollection`.

To open a Collection received from a teacher, student, or another computer,
choose **Browse Sources → FaustPiece Collection → Open Collection File...**.
Desktop validates the archive, safely copies it into the managed Collection
library, and restores its name, stable ID, and members. It can then be edited or
sent directly to Android.

First, remember: a **Collection is a package plus management history, not a
folder on the phone**. After import, every `.FaustPiece` remains an independent
Piece that can be opened and deleted on its own.

**Collection updates are authored in Browse Sources, not in Deploy.** Browse
selects Pieces, accepts the Collection ID, rebuilds the package, and transfers
it. **Deploy > Imported Collection AOT** consumes that exact package after
Android import; it generates requests and builds/deploys AOT. Deploy does not
edit members, rebuild a second package, or replace Android Pieces.

To publish an update:

1. Rebuild the package with the same `collectionId`. The same ID means “a new
   revision of this Collection”; it produces a new revision value.
2. Transfer that exact new `.FaustPieceCollection` to Android. Do not replace
   files manually on the device or build a second package in Deploy.
3. Android reviews each member as new, unchanged, update, or conflict. New and
   provable updates are checked by default; you may uncheck individual members.
4. Only checked members change. Unchecked members stay as they are. A member
   missing from the new package is retained; an update never silently prunes it.

The result is:

| Situation | Android Piece | Existing AOT |
| --- | --- | --- |
| Same bytes | Kept | Remains valid |
| Confirmed update | Replaced | Marked stale; rebuild and deploy |
| New member | Added | No AOT yet |
| Conflict or unchecked | Old version kept | Kept as-is |

Updating a Collection therefore does **not** automatically rebuild every AOT.
The import updates the interpreter Pieces first. In Desktop Deploy, click **Use Selected** to build AOT for a subset. With no locked selection, the action targets all Collection members. The updated Piece uses the Interpreter until a matching AOT build is deployed.

When an updated Piece was running through AOT, Android stops that old runtime
and immediately falls back to the updated Interpreter Piece. The Piece menu and
Runtime status show `AOT stale — rebuild required`; Desktop Deploy offers
**Generate + Rebuild AOT**, which refreshes its request and then builds/deploys
the matching AOT in one confirmed action.

### Update one Piece

You do not need to remember the old name, ID, or every member. In **Browse
Sources**, select the saved package under **Existing collection**, then choose
**Open for Editing**. Desktop verifies the package, restores its name and
`collectionId`, extracts every original member into the **Collection Editing
Workspace**, and selects all members.

In the **Update an existing Collection** panel, choose the original member and
then **Choose Replacement FaustPiece...**. Select the new export from FaustIDE
or Playground. Its download filename may differ: Desktop keeps the original
member name, validates that the replacement is a readable archive containing
DSP source, and only then replaces the editing copy. Invalid replacements keep
the original member; identical content is reported as unchanged. Choose
**Package Updated Collection** or **Package + Send to Android**. On Android,
check only the Update row and choose **Import Selected**. Reopen the Piece in
the Interpreter before AOT work. The source-scan workflow remains available for
multi-member changes.

For a new AOT, select the sent Collection in **Deploy > Imported Collection
AOT**. Search for and check the changed Piece, then click **Use Selected** to
lock that scope before **Generate Requests (Selected or All)**. Keep that scope
for **Android Build + Deploy AOT**. If **Use Selected** is not clicked, every
Collection action targets all members. The old AOT becomes stale but is not
physically deleted. Use **Android Delete AOT** only when you explicitly want to
remove it; this keeps the updated Piece.

The same package can be transferred to iOS through AirDrop, Files, iCloud Drive,
or Finder. iOS remains interpreter-only; Android AOT controls do not apply.
Deletion depends on what you want to remove:

| Action | Result | Does not do |
| --- | --- | --- |
| Delete or move the Desktop `.FaustPieceCollection` file | Removes only the local transfer package | Does not remove imported Android Pieces |
| **Android Delete AOT** | Removes AOT for the locked selection, or all Collection members by default | Keeps Pieces and controls |
| **Android Delete Pieces** | Removes Pieces and AOT/deploy records for the locked selection, or all members by default | Does not remove Desktop sources |

Whole-Collection deletion is available when no selected scope is locked and
always requires confirmation. Use it carefully: a Piece may be used independently or referenced by another
Collection. If a Piece is omitted from the next revision, it can be removed from
that Collection's membership while remaining on the phone for another
Collection. Physical deletion is different: the current **Android Delete
Pieces** action deletes the selected Piece by name and its AOT/deploy records; it
is not a membership-only detach action. Do not use it for a shared Piece.

Use **Android Delete AOT** when only the AOT should go away. Use **Android Delete
Pieces** only after confirming that no other installed Collection references the
Piece.

Collection actions default to all members. To limit the scope, search or check
rows and click **Use Selected**; checkmarks alone do not change the active
scope. Clear the locked scope to return to all members. Running, locally
modified, unowned, or ambiguously owned Pieces can be excluded and reported.
Deleting the Desktop package does not undo a previous phone import.

## 5. Teaching Collection tutorial

The learning path is **T fundamentals -> C combinations -> P performance
systems -> A mobile course adaptations**. T01-T05 teach signal foundations; T06-T10 touch; T11-T15 motion;
T16-T20 microphone; T21-T25 rhythm and form; T26-T30 synthesis and space.
C01-C30 combine these modules. P01-P20 add soundfiles, source routing, cues,
and performance systems. A01-A05 reinterpret selected Faust DSP course lessons
as phone-first instruments using large touch regions and motion sensors.

### T01: the smallest complete instrument

```faust
freq = hslider("Frequency [unit:Hz] [SHCUI: Tone hslider 0 0 72 24 40 170 255 220]",
               440, 80, 1600, 1) : si.smoo;
amp = vslider("Amplitude [SHCUI: Tone vslider 72 0 28 72 40 255 150 220]",
              0.2, 0, 0.5, 0.001) : si.smoo;
gate = checkbox("Play [SHCUI: Tone checkbox 0 24 72 48 40 220 90 220]") : si.smoo;
process = os.osc(freq) * amp * gate <: _,_;
```

The oscillator creates the tone, the sliders set frequency and level, and the
gate makes the instrument safe to start. `si.smoo` removes zipper noise from
touch changes. The `SHCUI` annotation places the controls as percentages of the
mobile surface.

### T06: one XY Pad, two parameters

The Pad writes `FilterPad_X` and `FilterPad_Y`. X is mapped to filter cutoff,
Y to resonance, and the visible touch state gates the noise source. Hidden
`_X`/`_Y` leaves are written by SHCdyna; they are not extra visible sliders.

### T11: motion is a control signal

`[motion:ixp]` connects inclination to a hidden Faust parameter. It changes the
pitch, but a separate visible `Play` gate still controls sound. A motion Piece
does not become touch-controlled when sensors are unavailable. Provide a visible
SHCUI control in the Faust code when no-sensor operation is required.

### T16, T25, T27, C01, and P01

- T16 mixes microphone input with a tilt-controlled low-pass filter; grant mic
  permission, then enable the effect.
- T25 teaches scenes: Cue selects Silence, Drone, Wind, or Pulse while Next,
  Previous, and Reset change the scene state.
- T27 separates FM carrier frequency, ratio, and modulation index; change one at
  a time to hear the spectrum expand.
- C01 combines a touch Pad note, tilt pitch bend, and shake-controlled FM index.
- P01 loops a bundled soundfile; tilt controls speed and gyroscope controls a
  filter. Missing input resources should be fixed, not hidden by switching to AOT.

For every motion lesson: grant permission, observe the still baseline, move one
axis slowly, return to center, try a quick gesture, then compare Interpreter and
AOT. A hidden motion parameter is not a touch control.

## 6. SHCUI styles and OSC on Android

Open the built-in **SHC_UI** Piece to try tabs, buttons, sliders, XY Pads, numeric entries, knobs, menus, radio choices, meters, motion, microphone level, and cues. SHC_UI is a silent interface test. Use a teaching Piece to hear the sound engine.

| Faust widget and SHCUI type | Optional metadata | Android display |
| --- | --- | --- |
| `hslider`, `vslider`, `nentry` | `[style:knob]` | Rotary control with a linear range |
| `hslider`, `vslider`, `nentry` | `[style:menu{'Low':48;'Middle':60;'High':72}]` | Menu with explicit DSP values |
| `hslider`, `vslider` | `[style:radio{'A':0;'B':2;'C':5}]` | Visible choices backed by the listed values |
| `hbargraph`, `vbargraph` | `[style:led]` or `[style:numerical]` | LED or numeric meter |
| `nentry` | `[unit:Hz]` (optional) | Numeric entry with step controls and direct editing |

Android control styles arrived in 1.4.0. Android 1.4.2 saves OSC and MIDI preferences per Piece and applies them on the next Piece load. OSC is off by default on new installs; upgrades preserve the previous OSC behavior. MIDI is off by default and can be used independently of OSC. Both Interpreter and verified AOT support OSC and bidirectional MIDI 1.0 CC. Both Interpreter and AOT exchange full Faust parameter paths and the short aliases declared in the DSP. Double-tap **Setting** to change the destination IP, the phone's listening port, or the destination port. Start with UDP 5510 in and 5511 out. When the input port is busy, AOT tries later available ports and reports the actual port in the Android log. Choose an Android MIDI device in Settings to route mapped CC controls.

An alias such as `[osc:/gain]` maps 0–1 onto the parameter's DSP range. For a range of −60 to 0 dB, sending 0.25 sets −45 dB, and outgoing alias feedback uses the inverse mapping. An explicit range such as `[osc:/note 48 72]` lets the sender use MIDI note values directly. Send 48, 60, or 72 for this menu. Use two devices on the same reachable network and send to the phone's actual listening port.

[SHCUI and OSC reference](https://github.com/RuolunWeng/SHCdyna/wiki/Manual_EN)

iOS 1.5.2 expands SHCUI with knobs, menus, radio selectors, numeric entries, LED indicators and numerical meters. iOS continues to run Pieces with the libfaust Interpreter.

## 7. Troubleshooting

| Symptom | First response |
| --- | --- |
| Blank Desktop window | Restart; check WebView2 and App ready |
| Android not found | Enable USB debugging, accept authorization, Refresh Devices |
| Send failed | Check SHCdyna installation, selected device, and archive validity |
| Collection conflict | Inspect local changes and select members explicitly |
| AOT unavailable | Check AOT ready, matching request, and stale status |
| AOT noise | Compare Interpreter; check sample rate, input, motion, and soundfiles |
| Motion does nothing | Check permissions/system sensors and the mapped Faust path |
| No iOS AOT | Normal: iOS uses the Interpreter |
| Delete failed | Refresh, select explicit rows, and retry the intended scope |

When reporting a problem, include version, platform, Piece name, runtime mode,
steps, and approximate time. Do not send device serials, signing files, private
audio, or credentials.
