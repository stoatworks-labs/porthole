# Porthole

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. The projection maths is
> checked numerically by an offline harness that drives the real plugin class in a
> headless GL context: the GLSL is measured against an independent C++ implementation
> across 120 parameter combinations, and the defish inverts the fish to within 0.001 of
> an 8-bit level (see [Status](#status)). It's **since been run inside Resolume on real
> content**. Windows binaries are built and shipped in the release, but I've only used
> the plugin in Resolume on macOS. Check it in your own rig before you trust it in a show.

A variable fisheye and defish warp for [Resolume](https://resolume.com) Arena and
Avenue, as an FFGL effect. Put it on a clip and it looks like it was shot through the
spyhole in a hotel room door, or turn it round and flatten fisheye footage back out.

**Video:** [What it does, in 45 seconds](https://www.youtube.com/watch?v=BJjHqfk8XB8)

The [project page](https://stoatworks-labs.com/software/porthole/) has the downloads, the [user guide](https://stoatworks-labs.com/software/porthole/guide/) and the video.

![Equidistant fisheye on the geometry card](docs/hero.jpg)

<sub>The repo's geometry test card through the default lens. The grid shows the
shape of the distortion, the rings confirm the map stays radial, and the frame
stays full. Rendered by `phtest`, the offline harness.</sub>

Rather than drawing a bulge, Porthole **re-photographs the picture through a
different lens**: every output pixel stands for a ray at some angle off the
optical axis, the lens model says where a ray at that angle lands on the image,
and the picture is resampled accordingly.

That means the Projection control picks *which lens*, rather than how strong the
effect is. The slider is a single continuous family that passes exactly through all
five projections that have names:

| | |
| --- | --- |
| ![Rectilinear](docs/rect.jpg) | ![Stereographic](docs/stereo.jpg) |
| **Rectilinear**, `r = tan θ` — an ordinary lens, and the identity | **Stereographic**, `r = 2 tan(θ/2)` — "little planet", preserves angles |
| ![Equidistant](docs/equi.jpg) | ![Orthographic](docs/ortho.jpg) |
| **Equidistant**, `r = θ` — the classic fisheye | **Orthographic**, `r = sin θ` — the mirror-ball |

Three things fall out of modelling it this way rather than fitting a curve that
looks about right, and all three are consequences rather than features:

| What you get | Why |
| --- | --- |
| **Rectilinear does nothing at all**, at any field of view | A flat picture re-photographed through a flat lens is the same picture. The maths says so without being told. |
| **Defish exactly undoes fish** | It is the same formula with source and destination swapped, not a similar-looking inverse curve. Measured at 0.001 of a level. |
| **The frame always stays full** | The reference radius is a fixed point of the map. Only the interior is redistributed, so strength changes the *character* of the warp instead of shrinking the picture into a black field. |

![Defish](docs/defish.jpg)

<sub>The same card, defished. Pincushion instead of barrel. The corners go
transparent because undoing a fisheye needs picture from beyond the frame, and
there isn't any.</sub>

There's **no wet/dry mix**, on purpose. Cross-fading two different geometries
double-exposes the picture rather than easing between them. The null is Field of
View at zero, where every projection agrees anyway.

## Try it in your browser

**<https://porthole-demo.stoatworks-labs.com>**

It isn't the plugin. It's the GLSL from `source/Shaders.cpp`, copied across unedited and
run in WebGL2 over clips generated in the page, with the parameters this plugin's
constructor declares and the conversions its own code applies. There's nothing to
install, and nothing you load leaves your machine.

You can check two of the claims below there in a few seconds: set Projection to
rectilinear and the picture is untouched at any field of view, and turning Defish on with
nothing else changed puts a fisheye back flat.

It's a port, so it isn't evidence about the plugin: a browser isn't Resolume,
GLSL ES 3.00 isn't desktop GL 4.1 core, and nothing on that page measures
anything. The page says so itself, in a disclosure at the foot. The numbers worth
trusting are in [Status](#status) and come from the offline harness in this repo.

<!-- downloads:start -->

## Download

**[v1.0.6](https://github.com/stoatworks-labs/porthole/releases/tag/v1.0.6)** — prebuilt for macOS, Windows and Linux. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`porthole-1.0.6-macos-universal.dmg`](https://github.com/stoatworks-labs/porthole/releases/download/v1.0.6/porthole-1.0.6-macos-universal.dmg) | 195 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`porthole-macos-universal.zip`](https://github.com/stoatworks-labs/porthole/releases/latest/download/porthole-macos-universal.zip) | 160 KB |
| Universal (Apple Silicon + Intel) · .zip archive (OpenFX — Resolve, Vegas, Nuke) | [`porthole-ofx-macos-universal.zip`](https://github.com/stoatworks-labs/porthole/releases/latest/download/porthole-ofx-macos-universal.zip) | 236 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`porthole-1.0.6-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/porthole/releases/download/v1.0.6/porthole-1.0.6-windows-x86_64-setup.exe) | 213 KB |
| x64 · .zip archive | [`porthole-windows-x86_64.zip`](https://github.com/stoatworks-labs/porthole/releases/latest/download/porthole-windows-x86_64.zip) | 105 KB |
| x64 · .zip archive (OpenFX — Resolve, Vegas, Nuke) | [`porthole-ofx-windows-x86_64.zip`](https://github.com/stoatworks-labs/porthole/releases/latest/download/porthole-ofx-windows-x86_64.zip) | 67 KB |

</details>

<details>
<summary><b>Linux</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .zip archive (OpenFX — Resolve, Vegas, Nuke) | [`porthole-ofx-linux-x86_64.zip`](https://github.com/stoatworks-labs/porthole/releases/latest/download/porthole-ofx-linux-x86_64.zip) | 712 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/porthole/releases](https://github.com/stoatworks-labs/porthole/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## OpenFX — Resolve, Vegas, Nuke, Natron

The same effect also builds as an OpenFX plugin, so it runs in DaVinci Resolve
(Edit and Color pages, and Fusion), Vegas Pro, Nuke and Natron. It's the identical
lens family: the OpenFX build links the same Projection.cpp the probe measures the
shader against.

Grab the `porthole-ofx-*` zip for your platform from the release and copy
`Porthole.ofx.bundle` into the standard OpenFX folder, then restart the host:

```
macOS    /Library/OFX/Plugins/
Windows  C:\Program Files\Common Files\OFX\Plugins\
```


## Controls

**Lens**

| Control | What it does |
| --- | --- |
| **Projection** | Which lens. Rectilinear at 0, stereographic at 0.25, equidistant at 0.5, equisolid at 0.75, orthographic at 1. Everything between is a real projection too. |
| **Field of View** | How wide an angle the frame spans, up to 178°. This is the strength: at zero every projection agrees and nothing happens. |
| **Defish** | Swap the direction. Off warps a flat picture into a fisheye; on takes a fisheye picture flat again. |
| **Chromatic** | Lateral chromatic aberration — the same lens at three slightly different scales, growing with the square of the radius the way real glass does. Independent of distortion, because a lens can have one without the other. |

**Frame**

| Control | What it does |
| --- | --- |
| **Fit** | Where the reference circle touches. *Diagonal* pins the corners (the photographic convention), *Width* and *Height* pin those edges, *Stretch* drops the aspect correction so the circle becomes an ellipse filling the frame. |
| **Centre X / Y** | Move the optical axis off centre. |
| **Zoom** | Magnify about the axis, two stops either way. |

**Output**

| Control | What it does |
| --- | --- |
| **Edges** | What to show where the lens looks past the edge of the picture: Transparent, Black, Clamp, Mirror or Wrap. A ray from *behind* the lens (past 90° off the axis, which a wide field of view reaches outside the image circle) has no picture at all, so it shows nothing whatever this says: transparent under Transparent, black under the rest. |
| **Quality** | Samples per pixel: 1, 4 or 16 on a rotated grid. A wide fisheye minifies its outer band hard, and one sample per pixel aliases there badly. |

**Preset**

| Control | What it does |
| --- | --- |
| **Preset** | Seven named looks: Classic Fisheye, Full-Frame Fisheye, Action Cam, Little Planet, Mirror Ball, Defish Action Cam, Cheap Plastic Lens. Picking one sets the lens, frame and edge controls; touching any of them afterwards drops it back to *Custom*. Centre and Quality are left where you put them. |

## Install

Build (see below) or take a release, then drop `Porthole.bundle` (macOS) or
`Porthole.dll` (Windows) into Resolume's plugin folder:

```
~/Documents/Resolume Arena/Extra Effects
```

`Avenue` instead of `Arena` for that edition. On macOS `cmake --install build`
does it for you. The macOS releases are signed and notarised; the Windows ones are
unsigned (see [docs/UNSIGNED.md](docs/UNSIGNED.md)).

## Presets in Resolume's own menu

Porthole also puts eight presets in **Resolume's own preset menu** for the
effect: the seven looks above, plus **Door Viewer**, a peephole lens. There is
nothing to install. The first time Arena or Avenue loads the plugin, it writes
them into

```
~/Documents/Resolume Arena/Presets/Video Effects/SW Porthole/
```

before Resolume reads that folder, so they are there on the first launch. They
are ordinary Resolume presets, so they carry Opacity and can be overwritten
with Resolume's own *Save Preset*. Porthole only replaces a file it wrote and
you haven't changed since: edit one and yours stays, delete one and it stays
deleted (delete the whole `SW Porthole` folder to have them all back). Set the
environment variable `STOATWORKS_ARENA_PRESETS=off` to stop it writing anything.

## Build

```bash
git clone --recursive https://github.com/stoatworks-labs/porthole
cd porthole
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

macOS needs nothing beyond the system OpenGL framework. Windows needs GLEW,
which the bundled `vcpkg.json` will fetch.

The macOS build is universal (arm64 + x86_64) by default so it loads in both
builds of Resolume. Add `-DCMAKE_OSX_ARCHITECTURES=arm64` for a faster dev
build, and check the artefact rather than the log:

```bash
lipo -archs build/Porthole.bundle/Contents/MacOS/Porthole
```

## Status

A warp is unusually testable, because where a pixel went is a number rather than
a matter of taste. `tools/verify.sh` runs the lot.

| Check | Result |
| --- | --- |
| **GLSL against C++**, 120 combinations of fit × projection × field of view × direction | agree to **0.6 of an 8-bit level**, which is the quantisation of the test ramp rather than the maths |
| **Fish → defish round trip**, 64 combinations | **0.001 levels** mean error at moderate settings; 16 of the 64 are too extreme to judge and say so rather than claiming a pass |
| **Behind the lens**, 60 combinations × 5 edge modes | every pixel more than 90° off the axis draws nothing; 19 of the 60 reach that far, and the other 41 say so |
| **Dead-control sweep** | all 10 parameters measurably affect the output |
| **Arena presets** | all 8 listed by Arena 7.29 and recalled to the exact values asked for (`arena_presets.py check`) |
| **Universal binary** | `x86_64 arm64`, exports `plugMain` |
| **Loaded in Resolume** | **yes** — run on real content, on macOS |
| **Windows build** | run in **Arena 7.27.1 on Windows** (a VM on software GL, so not a GPU figure): the plugin-bench gate passes 9 of 9 (loads, all 17 controls as declared, renders, 12 controls move the picture, no shader errors) and all 8 presets install and recall exactly |
| **Performance** | never measured |

The lens maths exists twice, on purpose: in C++ for readability and testing, and
in GLSL because it has to run per pixel. `phtest --probe` feeds in a picture
whose brightness *is* the normalised radius, so what comes back out says which
source radius the GPU actually sampled from, and it compares that against the C++.
That's what makes having it twice safe.

Both measurements decline to answer where the picture can't support the question
(a radius that falls outside the frame, or a region the fish already compressed
past 2:1) rather than reporting a failure that's really just physics.

## Diagnostics

If the effect turns up in Resolume but does nothing, the shader didn't compile.
The host doesn't say anything about that, so the plugin logs it:

```
~/Library/Logs/porthole/porthole.<date>.log
```

<!-- attributions:start -->
This project is built on other people's work — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
<!-- attributions:end -->

## Licence

MIT — see [LICENSE](LICENSE).
