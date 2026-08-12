[Home](https://github.com/RuolunWeng/SHCdyna/wiki) · [简体中文](https://github.com/RuolunWeng/SHCdyna/wiki/User-Guide-zh-CN) · **English** · [Français](https://github.com/RuolunWeng/SHCdyna/wiki/User-Guide-fr-FR)

# SHCdyna 1.1.0 User Manual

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

Run `SHCdyna-Faust-Desktop-Setup-x64.exe` and launch **SHCdyna Faust Desktop**.
Open **Setup** and choose **Check Again**. The Windows package includes the
Android platform tools and a WebView2 bootstrapper. **Open Guided Installer** can
help install Faust, Wasmtime, Bash, jq, and archive tools. Restart Desktop after
tool installation. **App ready** is enough for authoring; Android transfer needs
**Android ready**; Android AOT needs **AOT ready**.

### Desktop on macOS

Open the signed DMG, drag the app to Applications, then inspect **Setup**.
Use **Open Guided Installer** for Android and AOT tools. macOS provides the
system sharing service used by **Share to iOS...**.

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
replaced executable material. iOS currently remains interpreter-only.

## 4. Collections

In **Browse Sources**, choose a teaching preset (80, T30, C30, or P20), or use
the custom builder to check any valid Piece rows. Give the package a name and,
for durable updates, a stable Collection ID. Build once, verify it, and transfer
that exact `.FaustPieceCollection`.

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
It updates the interpreter Pieces first; AOT still requires an explicit checked
selection in Desktop Deploy. A stale AOT is not run and does not affect other
Pieces.

The same package can be transferred to iOS through AirDrop, Files, iCloud Drive,
or Finder. iOS remains interpreter-only; Android AOT controls do not apply.

Deletion depends on what you want to remove:

| Action | Result | Does not do |
| --- | --- | --- |
| Delete or move the Desktop `.FaustPieceCollection` file | Removes only the local transfer package | Does not remove imported Android Pieces |
| **Android Delete AOT** | Removes AOT for checked Pieces | Keeps Pieces, controls, and other AOT |
| **Android Delete Pieces** | Removes checked Android Pieces and their AOT/deploy records | Does not remove Desktop sources or unchecked Pieces |

There is intentionally no “delete the whole Collection and empty the phone”
shortcut. A Piece may be used independently or referenced by another
Collection. If a Piece is omitted from the next revision, it can be removed from
that Collection's membership while remaining on the phone for another
Collection. Physical deletion is different: the current **Android Delete
Pieces** action deletes the selected Piece by name and its AOT/deploy records; it
is not a membership-only detach action. Do not use it for a shared Piece.

Use **Android Delete AOT** when only the AOT should go away. Use **Android Delete
Pieces** only after confirming that no other installed Collection references the
Piece.

An empty selection is rejected, never interpreted as “all”. Running, locally
modified, unowned, or ambiguously owned Pieces can be excluded and reported.
Deleting the Desktop package does not undo a previous phone import.

## 5. Teaching Collection tutorial

The learning path is **T fundamentals -> C combinations -> P performance
systems**. T01-T05 teach signal foundations; T06-T10 touch; T11-T15 motion;
T16-T20 microphone; T21-T25 rhythm and form; T26-T30 synthesis and space.
C01-C30 combine these modules. P01-P20 add soundfiles, source routing, cues,
and performance systems.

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

## 6. Troubleshooting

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
