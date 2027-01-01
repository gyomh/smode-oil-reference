# Smode Oil API — Unofficial Reference

*[Version française](README.fr.md)* · *[CLASSES.md](CLASSES.md): 94 classes (texture modifiers, masks, generators, 3D geometry) with every plain setting, its Oil class, default and choices, read in SMODE R15*

> Smode Tech does not publish documentation for the Oil/SmodeSDK API for external control.
> Everything below comes from reverse engineering (live introspection through `dir()` / `Oil.docMe()`)
> and real-world feedback, accumulated while building features with the
> [smode-mcp MCP bridge](https://github.com/gyomh/smode-mcp). Verified on Smode Compose R13 and later versions.
> Contributions welcome — see CONTRIBUTING at the bottom of the file.

## Table of contents
- [Safe introspection](#safe-introspection)
- [Golden rule: configure before adding, never after](#golden-rule-configure-before-adding-never-after)
- [A Compo without a target is never evaluated by the engine](#a-compo-without-a-target-is-never-evaluated-by-the-engine)
- [The `.linked` trap](#the-linked-trap)
- [Resolutions](#resolutions)
- [Polymorphic pointers (OwnedPointer)](#polymorphic-pointers-ownedpointer)
- [Enums: never guess the index](#enums-never-guess-the-index)
- [Project tree map](#project-tree-map)
- [3D geometry: GeometryLayer, placement, angles (confirmed R15, 06/10/2026)](#3d-geometry-geometrylayer-placement-angles-confirmed-r15-06102026)
- [3D lights (R15, 07/10/2026)](#3d-lights-r15-07102026)
- [Lock and activation (ActivationState)](#lock-and-activation-activationstate)
- [Shared materials, references, depth (R15)](#shared-materials-references-depth-r15)
- [Surface components, a bank in the Show, shared elements (R15, 2026-11-16)](#surface-components-a-bank-in-the-show-shared-elements-r15-2026-11-16)
- [Compo camera (R15)](#compo-camera-r15)
- [Text (TextLayer)](#text-textlayer)
- [Parameter banks linked to a Script (R15)](#parameter-banks-linked-to-a-script-r15)
- [Checking visually (outside the API)](#checking-visually-outside-the-api)
- [Nested Scene (nested Scene layer)](#nested-scene-nested-scene-layer)
- [Parameters / Links / Cues system](#parameters--links--cues-system)
- [Timeline (TimelineCue)](#timeline-timelinecue)
- [Modifiers, generators and masks (overview)](#modifiers-generators-and-masks-overview)
- [2D layer placement, masks and exposure](#2d-layer-placement-masks-and-exposure-r15-18-20102026)
- [2D shapes and groups: ShapeLayer, GroupLayer, 2D rigs](#2d-shapes-and-groups-shapelayer-grouplayer-2d-rigs-r15-30102026)
- [Particles (R15, 31/10/2026)](#particles-r15-31102026)
- [3D masks and fragment effects](#3d-masks-and-fragment-effects-r15-03112026)
- [Function cues](#function-cues-automatic-animation-without-the-main-timeline-r15-03112026)
- [Multiplying particle systems](#multiplying-particle-systems-shared-element-instantiate-point-renderers-r15-03112026)
- [Particles: text of sand, bank links](#particles-text-of-sand-bank-links-reading-errors-r15-05112026)
- [Multi-video ISF shaders, bank states, data textures](#multi-video-isf-shaders-bank-states-data-textures-r15-05112026)
- [A "plugin" Script: shared globals, document, shared videos](#a-plugin-script-shared-globals-document-shared-videos-r15-12112026)
- [Audio reactive](#audio-reactive)
- [Scripts created programmatically (PythonScriptTool)](#scripts-created-programmatically-pythonscripttool)
- [Imported 3D files, image textures and material compos](#imported-3d-files-image-textures-and-material-compos-r15-08102026)
- [File references, Media Directories and relink](#file-references-media-directories-and-relink-r15-08102026)
- [Web interface served by a Script](#web-interface-served-by-a-script-r15-08102026)
- [Widget Tool (R15, 09/10/2026)](#widget-tool-r15-09102026)
- [Video export from a script](#video-export-from-a-script-r15-11102026)
- [Findings of a full mirror of the tree (Node Editor agent)](#findings-of-a-full-mirror-of-the-tree-node-editor-agent-r15-13-16112026)
- [OSC input: links driven by OSC messages](#osc-input-links-driven-by-osc-messages-r15-23112026)
- [A setting exposed as a percentage, animated by a cue](#a-setting-exposed-as-a-percentage-animated-by-a-cue-r15-24112026)
- [Known UI bugs](#known-ui-bugs)
- [Observed instabilities](#observed-instabilities)
- [The MCP bridge (reminder)](#the-mcp-bridge-reminder)

---

## Safe introspection

There is no Python stub (`.pyi`): `site-packages/Smode/Oil.py` is a ~80-line wrapper around
extensions compiled into `Smode.exe`, without the real class definitions.

Reliable methods, to be used in this order:
1. `obj.getOilClassName()` — the real class name.
2. `dir(obj)` — list of attributes/methods, lightweight, no known risk.
3. `Oil.createObject("ClassName")` inside a `try/except` — test whether a class exists without
   having to guess it from the docs.
4. `Oil.docMe(obj)` — full introspection officially documented (types, hierarchy).
   **Works well on an isolated object** (just created, or cleanly read from the tree). Avoid
   calling it on an object you have just handled in a risky append/removeAt (see the
   instabilities section) — not confirmed as THE cause of a crash, but correlated once.
5. Oil `Map` (e.g. `TimelineCue.elementTracks`): no access by integer index (`map[0]` raises
   `TypeError`, it expects a key object) — iterate with `.items()` (returns ordinary Python
   key/value pairs).
   No per-key removal either: a `Map` only offers `clear()`, `items()`, `size()`, `isEmpty()`.
6. `Oil.getObject(space, uniqueIdentifier)` exists ("Get the Oil object of the given uniqueIdentifier
   within the given space") but returned `None` for every format tried with the address of a live
   element (`"space"` / `"@space"` + `<uuid>` / `@<uuid>` / `{<uuid>}`, R15). The `@space/<uuid>`
   addresses shown by `WeakPointer.toString()` change at every session (not the uuids of the saved
   file). Not a usable lookup so far.

## Golden rule: configure before adding, never after

The pattern that works reliably and reproducibly:

```python
obj = Oil.createObject("MyClass")
obj.property = value            # configure everything HERE
obj.subObject.property2 = ...
parent.collection.append(obj)   # append last of all
# NEVER touch `obj` again after the append
```

Two ways to break this, observed in practice:
- **Re-fetching after the append, then accessing a sub-property** (e.g. `parent.areas[0].placement`)
  → `RuntimeError: Access violation - no RTTI data!`, and a following attempt can outright
  crash Smode (HTTP connection forcibly closed). The "Owned" vector seems to transfer ownership
  of the object at append time — the original Python reference becomes invalid.
- **Configuring an object BEFORE the append, then reading it back afterwards** (e.g.
  `VideoOutput.label`, `.outputDevice.deviceName/.factory`): the configured values do NOT always
  stick — seen reverting to defaults (`"Video Output 1"` / `"Remote Video Output"`) after the
  append into `pipeline.outputs`. Confirmed on engine-linked objects (`engine.*`); not reproduced
  on scene objects (Compo/GeometryLayer/AffineCamera — those keep their configuration after the
  append). So this rule is solid for the scene tree, to be re-checked case by case on the
  `engine.*` side.

## A Compo without a target is never evaluated by the engine

General rule, independent of the Timeline/Link case where it was discovered (details and a
complete example in the [Timeline (TimelineCue)](#timeline-timelinecue) section): a `Compo`
embedded through a `TextureLayer` (`compoLayer.generator = compo`) whose
`TextureLayer.renderer.target` has **never been assigned to a rendering destination** (typically
a `ContentMap`, in `script.project.pipeline.contentMaps`) is **not evaluated by the engine** —
neither its visual rendering, nor its `Link`s, nor its internal "At Every Update" `Script`s,
**even if everything else is structurally correct**. What repeatedly looked like "object built by
script that does not activate" bugs (inert Links in particular) actually came from this. Reflex
for any script that builds a Compo meant for live behaviour (not only static):

```python
contentMaps = script.project.pipeline.contentMaps
if len(contentMaps) > 0:
    compoLayer.renderer.target.set(contentMaps[0])
```

Assigning the target at construction time (before adding content that must be live inside it,
same logic as the Timeline before/after-insertion rule) is enough; no additional manual action
is needed afterwards.

## The `.linked` trap

Every 2D size/resolution has a `.linked` flag (Boolean), **True by default**, which silently
forces `width == height` (or X == Y) as soon as only one of the two values is modified —
**no error**, just a wrong visual result. Always:

```python
obj.size.linked = False   # BEFORE
obj.size.width = 1000.0
obj.size.height = 200.0
```

Concerned: `Canvas2dSize` (placement/scale), `Size3d(PositiveMeters)` (3D geometry — **also has a
`.linked`, True by default**: on a `BoxGeometryGenerator`, `size.x = 1.0; size.y = 0.1;
size.z = 0.1` gives 0.1 / 0.1 / 0.1 without error, fixed by setting `size.linked = False` BEFORE;
fixing it afterwards on an already appended object works), `InheritableImageResolution`,
`ImageResolution`, `CheckerBoardTextureGenerator.size/.balance`.

Solid colour generator ("Uniform" layer in the UI): `UniformTextureGenerator` — `.color` is an
`HsvColor` (`.red`/`.green`/`.blue`/`.hue`/`.saturation`/`.value`/`.alpha`, each a `Percentage`
with `.get()`/`.set()`). To be assigned to `TextureLayer.generator` (not plain `"Uniform"`, that
name does not exist as an Oil class).

## Resolutions

Two different classes depending on the context:
- `InheritableImageResolution` (Compo.rasterizer, ContentArea.resolution, ContentMap.rasterizer/
  rootArea.resolution): has a `.preset` (enum `ImageResolutionPreset`, a wrapper class with
  `.get()`/`.set()`, NOT assignable with a direct `=` — `obj.preset = 40` raises
  `TypeError: invalid 'preset' variable type: expected ImageResolutionPreset, not <class 'int'>`)
  that starts at **41 = "Inherited"** — in this state, `.width`/`.height` are **completely
  ignored** (the UI shows "Inherited" even if width/height were explicitly set), the resolution
  comes from the parent. You need `.preset.set(40)` ("Custom...") BEFORE setting width/height.
  If the custom values match a named preset exactly (e.g. 1280x720 = "HD 720"), `.preset`
  automatically shows that name again — cosmetic only, the values stay correct.
- `ImageResolution` (NDI device, etc.): no "Inherited" notion, direct `.width`/`.height`
  (with `.linked` all the same).

Classic trap: setting the resolution of an internal generator (e.g. `GradientTextureGenerator.
resolution`) thinking it changes the size of the Compo shown on screen — it does not, it only
drives the internal sampling of THAT generator. The real size always comes from
`Compo.rasterizer.resolution`.

## Polymorphic pointers (OwnedPointer)

Some properties are `OwnedPointer(BaseClass)` — null/not instantiated until a concrete object is
explicitly assigned to them:
- `GeometryLayer.generator` (`OwnedPointer(GeometryGenerator)`), `.renderer`
  (`OwnedPointer(GeometryRenderer)`)
- `AffineCamera.placement`, `ContentArea.placement` (`OwnedPointer(Placement2d/3d)`)

```python
cube.generator = Oil.createObject("BoxGeometryGenerator")   # direct assignment, not .set()
cube.renderer = Oil.createObject("SurfaceGeometryRenderer")
```

`VideoOutput.outputDevice` is NOT an owned pointer to a concrete device but a
`VideoOutputDeviceSelector` (fields `deviceName`/`factory`/`hostName`/`preferredAddress`) — a
selector by name, not a direct instance.

## Enums: never guess the index

The same property name can reference **different** enums depending on the owning class. Always
check `prop.getOilClassName()` before setting an index. Confirmed values:

| Enum | Known values |
|---|---|
| `BlendingMode` (effects/renderer) | 10=screen, 12=linearDodge, 0=passThrough... |
| `TextureMaskBlendingMode` (masks) | 0=add, 1=remove, 2=multiply, 3=replace |
| `PixelateMode` | 0=downscaleFactor, 1=numPixelsWidth, 2=numPixelsHeight (`.value` remains a plain `Real` whatever the mode — set `.mode` BEFORE `.value`) |
| `NoiseFunctionShapeType` | 0=simplexNoise (default), 1=perlinNoise |
| `CuePlayParameters.launchMode` | 0=manual, 1=restartWithActivation, 2=restartWithIntensity, 3=playWithIntensity |
| `PythonScriptLaunchMode` | 0=manual, 1=atPreload, 2=atActivation, 3=atParameterChange, 4=atEveryUpdate, 5=atDeactivation, 6=atUnload |
| `FunctionWrapMode` | 0=clamp, 1=repeat, 2=mirroredRepeat |
| `ProResProfile` (video export) | 0=proxy, 1=lt, 2=standard (default), 3=hq, 4=profile4444, 5=profile4444xq |
| `ProResColorSpace` | 0=limitedRange601 (default), 1=fullRange601, 2=limitedRange709, 3=fullRange709, 4=limitedRange2020, 5=fullRange2020 |
| `H264Profile` | 0=baseline, 1=main, 2=high (default) |
| `NvencPreset` | 0..6 = p1..p7 (default p7) |
| `AmfQualityPreset` / `H264Quality` | 0=speed, 1=balanced, 2=quality (default) |
| `FFMPEGHapProfile` | 0=hap (default), 1=hapAlpha, 2=hapQ |
| `HapProfile` (GPU / Squish encoder) | 0=hap (default), 1=hapAlpha |
| `HapEncoderQuality` | 0=localGPU, 1=squishLow, 2=squishMedium (default), 3=squishHigh |
| `MJPEGProfile` | 0=profile422 (default), 1=profile444 |
| `FFMPEGPCMComponentType` | 0=pcm_alaw, 1=pcm_f32be, 2=pcm_f32le (default), 3=pcm_f64be, 4=pcm_f64le, 5=pcm_mulaw, 6=pcm_s8, 7=pcm_s8_planar, 8=pcm_s16be, 9=pcm_s16be_planar, 10=pcm_s16le, 11=pcm_s16le_planar, 12=pcm_s24be, 13=pcm_s24daud, 14=pcm_s24le, 15=pcm_s24le_planar, 16=pcm_s32be, 17=pcm_s32le, 18=pcm_s32le_planar, 19=pcm_u8, 20=pcm_u16be, 21=pcm_u16le, 22=pcm_u24be, 23=pcm_u24le, 24=pcm_u32be, 25=pcm_u32le, 26=pcm_s64be, 27=pcm_s64le |

**Listing the values of a native enum** (R15, 18/10/2026): an `Enumeration` has no method that lists its values
(`getNumVariables()` = 0) and `set()` only takes an integer. On a throwaway object (e.g. an exporter created with
`Oil.createObject`, never added anywhere), `set(i)` for i = 0, 1, 2... then `toString()` gives each value. **Past the
last value `set()` does not fail**: `toString()` then returns the number itself (`"6"`) — stop at the first value
that is just its own index. Put the starting index back with `set()` afterwards.

`Oil.CustomEnumeration(("a","b"), 0)`, officially documented, **does not work**
(`AttributeError`). Fix: declare `x: Oil.createObject("CustomEnumeration")` empty, populate it in
the script body with `CustomEnumerator`s (`.label`=text, `.value`=int) through
`.enumerators.append(...)`, guarded by `if len(script.x.enumerators) == 0`. **R15 (07/10/2026):
the attribute is called `enumerators` (`OwnedVector(CustomEnumerator)`); the old names
`elements` / `CustomEnumerationElement` no longer exist** (`AttributeError` / `unknown Oil type
name`). `.set()/.get()` use the label (string), unlike native enums which use an integer.
Simpler alternative if a plain boolean is enough: `Oil.Boolean` avoids this whole bug.

**List filled at compile time (R15, 08/10/2026)**: the declaration accepts any expression; a lambda that
creates, fills and preselects the enumeration avoids the empty list until the first Execute (tested: fresh
compile and recompile over an old empty declaration):
```python
mode: (lambda e: ([e.enumerators.append((lambda n: (setattr(n, "label", lab), setattr(n, "value", i), n)[2])(
    Oil.createObject("CustomEnumerator"))) for i, lab in enumerate(("Relocate", "Consolidate"))],
    e.set("Relocate"), e)[2])(Oil.createObject("CustomEnumeration"))
```
(write it on a single line in the Script).

`Placement3dTargetAxis` enum (`placement.target.axis`, readable through `.toString()`): 0 = xPos,
1 = xNeg, 2 = zPos (default), 3 = zNeg; 4 and 5 are not valid (values tested on a throwaway
object not added to the scene).

## Project tree map

```
script.project
├── masterScene.layers[]           # main scene, layers (TextureLayer, GeometryLayer...)
├── pipeline
│   ├── contentMaps[]              # ContentMap (screen/zone mapping) — NOT a TextureGenerator,
│   │                               # does not fit into a TextureLayer.generator
│   ├── outputs[]                  # VideoOutput (OwnedVector(VideoOutput)), links a pipeline
│   │                               # source to an outputDevice through VideoOutputDeviceSelector
│   ├── channels[]                 # OwnedVector(ChannelV9), abstract, subclasses not identified
│   └── virtualScreens[]
└── topology

Compo                                # no .masterScene: the layers are direct
├── layers[]                         # OwnedVector(Layer), like masterScene.layers
├── rasterizer.resolution            # InheritableImageResolution (Custom/Inherited trap)
└── mainAnimation                    # MainAnimationOwnedPointer, e.g. TimelineCue

engine                              # system level, NOT project (shared between open projects)
├── configuration.timing.requestedFrameRate  # VideoTimeBase (.p/.q) — global frame rate
├── devices.devices[]               # OwnedVector(Device) — detected hardware (storage, capture,
│                                    # audio...) + `deviceConfigurationDirty` (Trigger) to force
│                                    # a rescan. WARNING: an object added manually here
│                                    # disappears after a trig() of deviceConfigurationDirty
│                                    # (rebuilt from the real source of truth, not from our
│                                    # ad-hoc additions)
└── configuration
    ├── videoOutputs[]              # VideoOutputDeviceConfiguration — NOT confirmed as the real
    │                                # binding of the Preferences > Engine > Video Outputs panel
    │                                # (tested empty while a row existed on screen: real
    │                                # location still NOT found, to be investigated)
    ├── graphicsWindows[]           # window/display config, not the video outputs
    └── configurations              # NamedObjectMap, config presets (not explored in detail)
```

**Displaying a Compo in a ContentMap**: NOT through `ContentMap.currentCamera` (false lead — this
`WeakPointer(CameraV9)` does exist but is not the standard display mechanism; leave it
`.reset()`/empty). The real mechanism, visible in the UI layers panel as a "target" column (which
replaces the "Normal" blend mode for top-level layers): the **renderer** of the TextureLayer that
wraps the Compo has a `target` property (`SceneTargetWeakPointer`) to point to the `ContentMap`
(directly, no need for `.rootArea` here — unlike `VideoOutput.source`):
```python
compoLayer = Oil.createObject("TextureLayer")
compoLayer.generator = compo          # the Compo to display
parentScene.layers.append(compoLayer) # default renderer = SingleTextureRenderer

compoLayer.renderer.target.set(cm)    # cm = the ContentMap (already appended in pipeline.contentMaps)
```
A layer with an unresolved `target` is shown in red with `<Missing Target>` in the UI — a reliable
symptom to spot a layer that is supposed to feed a ContentMap but is wired wrongly.

**MAJOR LIMIT CONFIRMED (2026-07-10)**: `renderer.target.set(cm)` through the bridge UPDATES the
value (immediate read-back through `.get()` confirms the right pointer, no error), **but does NOT
trigger the actual rendering**. Tested on 3 different ContentMaps (2 created by script, 1 created
entirely by hand in the UI by Guillaume): in all 3 cases, `set()` through a script leaves the
ContentMap preview black/empty, whereas **manually re-selecting the SAME value in the UI dropdown
makes the rendering appear immediately**. Unlike the "Disconnected" Links bug (fixable by
closing/reopening the project), **closing/reopening the project does NOT fix this one** —
confirmed in real conditions. Conclusion: `.set()` on a `SceneTargetWeakPointer` changes the data
but does not trigger the internal notification that activates the rendering pipeline; only a
direct UI interaction (re-selection in the dropdown) seems to do it. Current workaround: the
script can prepare/wire the value (useful for bulk wiring), but a manual pass in the UI is still
needed to really activate each target. No alternative method found so far (no triggering
`.trig()`/`.refresh()` identified on `ContentMap`, `TextureLayer`, or `SingleTextureRenderer`).
**Update (R15, 20/11/2026): `renderer.target.set(cm.rootArea)` renders at once.** A `TextureLayer` appended to the Show by
script drew nothing (status bar: `<layer> → Single Target is not specified`) until
`layer.renderer.target.set(script.project.pipeline.contentMaps[0].rootArea)`: the viewport showed it on the next frame, no
UI pass. `layer.renderer.target.set(otherLayer.renderer.target.get())` left the target empty (`toString()` `''`): pass the
`ContentArea` itself. `frameProfileRendered` reads `false` on layers that are on screen: not a sign of rendering.

**Linking a ContentMap to a VideoOutput**: `VideoOutput.source` is a `PipelineSourceWeakPointer`
that refuses a `ContentMap` directly (Smode error, UI popup:
`"Wrong target type for pipeline source pointer: it should point to either a Content Area or a
Video Rasterizer"` — not raised as an exception on the bridge side, only visible in the UI). It
must point to its `ContentArea` (`cm.rootArea`, not `cm`):
```python
outputVideo.source.set(cm.rootArea)   # not outputVideo.source.set(cm)
```

**Zones, layer targets and Processors** (R15, 14/10/2026, read on a show project):
- The zones of a ContentMap are `cm.rootArea.areas` (`ContentArea`, named by `.label`, e.g. `SCREEN 01`).
- A layer's `renderer.target.get()` can be one of these zones or the whole map (`cm.rootArea`): find the owner with
  `target.isChildOf(zone)` / `target.isChildOf(cm)` (true for the element itself too).
- `pipeline.processors` holds `ProcessorCompo` items (a compo: `layers`, `rasterizer`, `mainAnimation`...). A
  Processor groups or isolates parts of the pipeline, in any combination: one zone, several zones, one or several
  whole Content Maps, zones taken from different Content Maps... Each source is a `TextureLayer` whose generator
  is a `PipelineTextureGenerator` with `.source` (`PipelineSourceWeakPointer`) on a zone or a map
  (`toString()` = e.g. `SCREEN 01+02 -> SCREEN 01`), placed in the Processor's own frame.


**ContentMap / zones** (`pipeline.contentMaps`):
```python
cm = Oil.createObject("ContentMap")
cm.rasterizer.resolution.preset.set(40)   # 40=Custom, otherwise stays on Inherited (41) and ignores width/height
cm.rasterizer.resolution.linked = False
cm.rasterizer.resolution.width = 3000
cm.rasterizer.resolution.height = 200
cm.rootArea.resolution.preset.set(40)
cm.rootArea.resolution.linked = False
cm.rootArea.resolution.width = 3000
cm.rootArea.resolution.height = 200

zone = Oil.createObject("ContentArea")
# resolution NOT touched: stays on the default Inherited (preset=41) -- see the note below,
# it is the SCALE that defines the final size of a sub-zone, not the resolution
zone.placement.scale.size.linked = False
zone.placement.scale.size.width = 0.5    # fraction of the parent (50% of rootArea's width)
zone.placement.scale.size.height = 1.0   # 100% of the height
zone.placement.position.x = 0.25         # centre of the zone, 0-1 fraction of the parent
zone.placement.position.y = 0.5
cm.rootArea.areas.append(zone)    # configure BEFORE, append last — never touch again afterwards

script.project.pipeline.contentMaps.append(cm)
```

**Resolution vs Scale on a sub-`ContentArea`**: unlike the `rootArea`/`rasterizer` of the
`ContentMap` itself (where `.resolution.preset` MUST go to 40=Custom for an explicit pixel size,
see above), a **sub-zone** (`ContentArea` added to `.areas`) must stay on the default
`.resolution.preset` (**41 = Inherited**) — do not touch it. The final pixel size of the sub-zone
is determined by **`.placement.scale.size`** (fraction of the parent, e.g. `0.5` = 50% of the
parent's width): the `resolution.width` shown in the UI for an Inherited zone is only an
EXTRACTED/computed value (parent × scale), not a value to set yourself. Confirmed by inspecting a
`ContentArea` created manually in the UI by Guillaume: `resolution.preset=41`, `scale.width=0.5`,
`scale.height=1.0`.

**Units of `Canvas2dPosition`/`Canvas2dSize`**: normalised fractions 0.0–1.0 (NOT pixels),
confirmed by reading the defaults of a fresh `ContentArea` (`position=(0.5, 0.5)`,
`anchor=(0.5, 0.5)`, `scale.size=(1.0, 1.0)` = 100%). `position` represents where the anchor
point (`anchor`) is placed INSIDE the 0–1 frame of the parent — with the default anchor at the
centre (0.5,0.5), `position=(0.5, 0.5)` = a centred zone filling the whole parent. To lay N
equal-width zones side by side, set `scale.width = 1.0/N` (scale, not resolution) and compute the
centre of each zone as a fraction of the parent: `position.x = (i + 0.5) / N`. Classic mistake:
passing "pixel-style" values (e.g. `960.0` instead of `0.75`) → accepted without error but
interpreted as a huge fraction (`960.0` becomes `96000%` in the UI), zone out of frame.

Side trap: modifying `.placement.scale`/`.position`/`.resolution` on an already **appended**
`ContentArea` (re-fetched afterwards) falls back into the crash-prone pattern documented above —
in case of a wrong value after the append, prefer `areas.clear()` + recreating the zones cleanly
rather than fixing the existing objects in place.

## 3D geometry: GeometryLayer, placement, angles (confirmed R15, 06/10/2026)

- **Python angles are in RADIANS** (`placement.orientation.z = math.radians(90)`), not degrees.
  Silent trap: writing `77.5` gives 77.5 rad modulo 2π (≈123°), without error. Verified by
  reading back `layer.worldMatrix` (`m.x.x.get()`, `m.x.y.get()` = world X axis, `m.w.x/.y/.z` =
  position).
- `GeometryLayer`: `generator` (`OwnedPointer(GeometryV9Generator)`: `BoxGeometryGenerator`
  `.size`, `SphereGeometryGenerator` `.radius`, `CylinderGeometryGenerator`), `renderer`
  (`SurfaceGeometryRenderer`), `placement` (`PositionOrientationSize3dPlacement`, already
  instantiated): `anchor` (x/y/z Meters), `position` (x/y/z Meters), `orientation` (`EulerAngles`:
  x/y/z Angle + `order` + `axisAngle`), `target` (`Placement3dTarget`: `axis`, `targetObject`,
  `upVector` = native look-at), `size` (`Size3d(Real)`). No parent/child hierarchy between
  `GeometryLayer`s (no `.layers`); `GroupLayer` only has a `Placement2d`.
- **No IK / Bone / Skeleton / Constraint class in Smode** (`createObject` fails; the keywords only
  exist in the FBX / Assimp / NatNet importers). IK has to be computed by hand.
- **Writing a placement from an "At Every Update" Script works** (≈1900 executions without error,
  reading/writing `layer.placement.position.x = v` on layers already appended, no crash). In a
  `PythonScriptTool` placed in `compo.tools`, `script.parentElement` is the **Compo** (`.layers`),
  not the scene. Find the layers by label:
  `{str(l.label.get()): l for l in (comp.layers[i] for i in range(len(comp.layers)))}`.
- The open project is `script.project` (`.masterScene`, `.pipeline`); `engine.content.
  customContent` is always empty, do not look for the project there.
- Complete example (N-bone IK/FK rig, handles, banks): see the
  [smode-ik-rig](https://github.com/gyomh/smode-ik-rig) repository.
- `PlaneGeometryGenerator`: `size.width/height` (`Size2d`, not `.x/.y`), `anchor`
  (`Canvas2dPosition`, 0.5 = centre); **the plane is born lying in the XZ plane (normal = local
  Y)**: to stand it up facing +Z, rotation `orientation.x = -π/2` (columns
  `[[1,0,0],[0,0,1],[0,-1,0]]`).
- `CircleGeometryGenerator` = **outline only**: rendered as a surface → UI error "Surface No
  Triangles information in geometry"; render it with `ThickLinesGeometryRenderer` (`map` =
  `UniformTextureGenerator` whose `.color` sets the line colour; `thickness` in px).
  `SphereGeometryGenerator.precision` = `Precision2d` (`.uniform = False` before setting `.x/.y`).
  `CapsuleGeometryGenerator`: Y axis, pivot at the base.
- **The `GeometryLayer` generators (R15, 14/11/2026)**, all made by `Oil.createObject` on a `GeometryLayer.generator`:
  meshes `PlaneGeometryGenerator`, `BoxGeometryGenerator`, `CapsuleGeometryGenerator`, `CylinderGeometryGenerator`,
  `GeosphereGeometryGenerator`, `SphereGeometryGenerator`, `TorusGeometryGenerator`; curves `CircleGeometryGenerator`,
  `FunctionSplineGeometryGenerator`, `HelixGeometryGenerator`, `KnotGeometryGenerator`, `RectangleGeometryGenerator`,
  `SegmentGeometryGenerator`, `StarGeometryGenerator`, `TextGeometryGenerator`; points `GridPointsGeometryGenerator`,
  `ParticlesGeometryGenerator`, `RandomPointsGeometryGenerator`; others `GroupGeometryGenerator`,
  `StageDisplayGeometryGenerator`, `TrackingSystemGeometryGenerator`. Renderers: `SurfaceGeometryRenderer` (meshes),
  `ThickLinesGeometryRenderer` (`thickness` px, `map`), `TubeLinesGeometryRenderer` (`radius`), `SimplePointsGeometryRenderer`
  (`size` px, `map`), `BallPointsGeometryRenderer` (`ballsRadius`). Curves need a lines renderer, points a points renderer.
- **Sprites renderer (`SpritePointsGeometryRenderer`) on any generator** (seen on a `CircleGeometryGenerator`): an image
  on every point. `maps` is an `OwnedVector(TextureGenerator)` (there is no `map` property), one entry at creation
  (`ImageFileTextureGenerator` "Standard Pack/Texture/Particle/Dot White b.png"); to change it: `maps.removeAt(0)` then
  `append` / `insert`. An entry may be a `ReferenceTextureGenerator` to a `SharedElement(TextureGenerator)` (a shared Compo
  used as the sprite): that is a use of the SharedElement, to count when looking for orphans. No colour of its own (it
  comes from the image). `size.sizeType`: 0 `objectSpace` (metres, `size.objectSpaceSize.width/height`), 1 `screenSpace`
  (pixels, `size.screenSpaceSize`); sprite sheet: `sprites.numSpritesPerRow` / `numSpritesPerColumn`. At creation: 0.1 m,
  10 px, `blendingMode` 2 (normal), `autoIlluminate` 1, `placements.verticalFlip` True.
- **A curve or a point cloud has no triangles**: a `SurfaceGeometryRenderer` draws nothing on it (circle, helix, star, 3D text...).
- **`size.linked` vs `precision.uniform`**: `size.linked` (Size3d) only ties the UI fields; `Precision2d/3d.uniform` FORCES
  one value for every axis (x = y = z). To keep a ratio between axes, leave `uniform` False and compute the values yourself.
- **Shared shapes, texts, geometry**: besides `SharedElement(TextureGenerator)` and `SharedElement(GeometryV9Generator)`,
  `SharedElement(ShapeGenerator)` and `SharedElement(TextGenerator)` exist, with `ReferenceShapeGenerator` /
  `ReferenceTextGenerator` on the layers (`referencer.address.location = 0`, `elementPointer.set(se.getVariableByName("content"))`,
  `shared = True`). **`SharedElement(Light)` does not exist** (`createObject` fails): lights cannot be shared that way.
- **2D shapes by class**: `RectangleShapeGenerator`, `CircleShapeGenerator`, `NSidesShapeGenerator` (`sides`),
  `StarShapeGenerator` (`points`, `innerRadius`, `twist`), `LineShapeGenerator` (`segment.begin` / `segment.end`),
  `TextShapeGenerator` (`text`, `font.name`, `font.size`). In a `GroupShapeGenerator` each sub-shape gets its own colours
  with a `FillColorShapeModifier` / `EdgeColorShapeModifier` (`.color.color`, an `HsvColor`) in its modifiers.
- `NullLayer`: **invisible and not selectable in the viewport** (only in the tree); for a
  clickable handle, use real geometry (a plane).
- `Group3dLayer`: `worldMatrix` readable (columns `m.x/.y/.z/.w`, equals 0 before the first
  evaluation); a layer outside the group does not follow its transformation unless the script
  applies it.
- World matrix: `layer.worldMatrix` → `m.x.x.get()`...; rotation = normalised columns.
- **Pivots and sizes (R15, 30/10/2026)**: `CapsuleGeometryGenerator.height` is the **total** length tip to tip and
  the pivot is the bottom tip (so cap centres at two joints a, b: `height = |ab| + 2r`, position = a - r);
  `CylinderGeometryGenerator` (`radius` = `Size2d`, elliptical) pivot = centre of the bottom cap; `PlaneGeometryGenerator`
  is born lying in XZ (a ground plane as is); a capsule turned along X: `orientation.z = -90°`. `placement.size`
  (`Size3d`, `linked` False) scales a layer per axis (ellipsoid from a sphere).
- **Rig with `Group3dLayer`** (FK): a `Group3dLayer` has `layers` and a `placement`; with `anchor = position = joint`
  its `orientation` turns its children around the joint (checked). Nested groups = hip > knee > ankle > toes.
  `RepeatGeometryModifier` (`count`, `placement` = offset applied per copy) in `generator.modifiers` repeats a
  geometry (fence posts, trees every period) in one layer. **The offset is in the geometry's own space, before the
  layer's `placement.size`**: on a layer scaled x 1.7 an offset D gives copies 1.7·D apart (it broke a seamless loop:
  hedges jumped at the loop point); use `D / size.x`.
- **Rolling ground that loops**: a displacement noise is not periodic, so it jumps at the loop point. Flattened grass
  ellipsoids (sphere radius 1 + `placement.size` = (rx, ry, rz), partly buried), one set per tile of the travel D,
  repeated every D and wider than D, overlap into continuous ridges that are exactly periodic; objects are set on them
  with the analytic height (max over the ellipsoids and their repeats).
- **Writing values**: a `Percentage` / light `intensity` takes a **fraction** (`intensity = 30.0` gave 3000 %, an all-white
  render); several fields of objects already in the tree (camera placement, light bounding box) ignore a direct `=`
  assignment silently: use `.set()`. Float fields refuse Python `int` (`TypeError ... expected Real or float`).

### PBR materials and procedural textures (R15, 30/10/2026)

- **A `GeometryLayer` created by script has no renderer** (`layer.renderer` is None): nothing is drawn, no error. Give it one (for a mesh: `SurfaceGeometryRenderer`, `components.removeAt(1)` to keep the diffuse only) (01/12/2026).
- **PBR plain channels carry an alpha**: `Uniform3dColorizer.color` in `albedo`, `metallic`, `roughness`, `normal`, `emissive`, `occlusion` has `.alpha` besides red / green / blue; the UI shows it as RRGGBBAA (01/12/2026).
- `PBRSurfaceGeometryRenderer` (assigned directly to `layer.renderer`, one renderer object per layer: never share it):
  channels `albedo`, `metallic`, `roughness`, `normal`, `emissive`, `occlusion` (+ `metallicFactor`,
  `roughnessFactor`, `normalLevel`, `side`, `depthBuffer`), each an `OwnedPointer(Colorizer3d)`, by default a
  `Uniform3dColorizer` (`.color`). **Default roughness = black (0 = mirror)**: always set it. Also exist
  `SubstancePBRSurfaceGeometryRenderer` / `SbsarFileTextureGenerator` (Substance), `TextureLayer3dColorizer`,
  `Gradient3dColorizer` (`gradient`, `shape`).
- Texture on a channel: `col = TextureLayer3dColorizer()`, `col.layer = <any TextureGenerator>`,
  `col.transform` (`Parametric2dPlacement`, `scale.scaleFactor` = fraction -> repeats `1/fraction` times),
  `mappingMode` (0 uv, 1 xy, 2 xz, 3 yz, 4 custom), `wrapModes.top/bottom/left/right`
  (`FrameWrapMode`: 0 transparent, 1 black, 2 white, 3 repeat, **4 mirroredRepeat** = any texture tiles without
  seam, 5 edge, 6 blurredEdge); then `renderer.getVariableByName("albedo").set(col)`.
- Procedural generators: `NoiseTextureGenerator` (`gradient` = `BitoneColorFunction` `beginColor` / `endColor` /
  `midPoint`, `scale` = feature size in px, `octaves`, `seed`, `resolution` Custom), `WoodTextureGenerator` (its
  default gradient **ends transparent**: set both colours), `MarbleTextureGenerator`, `BrickTextureGenerator`,
  `LinearGradientTextureGenerator` (`segment.begin/end`), `WhiteNoiseTextureGenerator`. No `DomainWarpingNoise` class.
- **UV axes of a ground plane**: on a `PlaneGeometryGenerator` (lying in XZ) the colorizer's
  `scaleFactor.width` repeats along **Z (the plane's `size.height`)** and `scaleFactor.height` along X: swap them,
  otherwise the texture is streaked along the strip.
- **Normal maps from noise**: `NoiseTextureGenerator` (black -> white) with a `DepthToNormalTextureModifier`
  (`softFactor`) in its `modifiers`, in a `TextureLayer3dColorizer` set on the material's `normal` +
  `normalLevel`: real relief on grass, dirt, bark, foliage, fabric (keep ~0.25-0.3 on clothes, more looks knitted).
- Organic shapes: `GeosphereGeometryGenerator` (`subdivision`) + `PositionNoiseGeometryModifier` (`strength`
  `Size3d`, `noise` = `ProcessedNoiseFunction`: `scale`, `octaves`, `seed.value`) = lumpy foliage clumps with real
  light/shadow detail. `TreeGeometryGenerator` is not instantiable.

## 3D lights (R15, 07/10/2026)

- Classes instantiable with `Oil.createObject` and added **directly to `layers`** (no
  `LightLayer` / wrapper): `SpotLight`, `PointLight`, `DirectionalLight`, `AmbientLight`.
  `AreaLight` is abstract (`cannot instantiate abstract class`).
- Common attributes: `intensity` (`Percentage`), `diffuse` (`LightComponentParameters`: `.color`
  `HsvColor`, `.level`, `.enable`), `specular` (`.color`, `.level`, `.shininess`, `.enable`),
  `placement` (`PositionOrientationSize3dPlacement`, like a `GeometryLayer`), `visibilityScope`
  (`LightVisibilityScope`, default 0 = `compoAndSubCompos`: **a light inside a `Group3dLayer`
  lights the whole compo**, not only the group), `volumetric`, `activation`.
- Specific ones: `SpotLight` (`attenuation`, `radialAttenuation` = `FalloffFunction(PositiveAngle)`
  with `.interval` / `.exponent`, `color`, `backgroundColor`), `PointLight` (`radius`,
  `attenuation`, `areaNoise`, `areaNumSamples`, `directionalMap`), `DirectionalLight`
  (`shadowParameters`). `AmbientLight` only has the common attributes.
- **Aiming at a point**: `light.placement.target.targetObject.set(layer)` (`WeakPointer(Layer)`, a
  `NullLayer` works) + `placement.target.axis` (enum, see "Enums"). **A Spot emits towards its
  local -Z** whereas the default `axis = zPos (2)` aligns +Z towards the target: without
  `axis.set(3)` (zNeg) the light shines the opposite way. Check by script: with zNeg, the `z`
  column of `worldMatrix` has a positive dot product with the light position (it points away from
  the target). Spherical position around the target: `x = d·cos(el)·sin(az)`, `y = d·sin(el)`,
  `z = d·cos(el)·cos(az)` (azimuth 0 = +Z side, +90° = +X).
- Intensity / colour / activation can be modified after the `append` without trouble (in-place
  update of an existing rig from a Script). Complete example: the
  [smode-light-setup](https://github.com/gyomh/smode-light-setup) repository.
- **Directional light (R15, 30/10/2026)**: aiming it like a spot (position + `target.targetObject` + `axis` zNeg) is
  the reliable way to get the wanted direction (Euler angles alone were ambiguous). Shadows are on by default
  (`shadowParameters`: `intensity`, `bias` default 0.1 m = shadows detached, `softRadius`, `softNumSamples`,
  `resolution` 2048). `sceneBoundingBox.automatic` = the whole scene: on a 300 m world the character's shadow
  disappears. Manual box: `automatic` False, `display` False, and **`center` / `size` are in the light's frame**
  (x / y across the beam, z along it: the target is at `center.z = -distance`); a box set in world coordinates
  puts the whole scene in shadow (dark render).
- An `AmbientLight` adds the same colour to every surface: above ~0.15 it washes the image out (grey haze, no
  contrast). Better: a strong warm sun with shadows + 2 weak cool directional "sky" lights without shadows
  (`shadowParameters.intensity = 0`) + a weak ground bounce from below + ambient ~0.1.

## Lock and activation (ActivationState)

- `layer.editable` (the layer padlock: not selectable in the viewport), `layer.activation` (the
  eye: inactive = out of the rendering) and `solo` are **`ActivationState`**s.
- **`.set()` takes a BOOLEAN** (`True` = active / editable, `False` = inactive / locked). Passing
  an integer is read as "true" and changes nothing (silent). `.get()` returns 0 (active) or 2
  (inactive); `.toString()` gives `'active'` / `'inactive'`.
- **Do not**: `Oil.createObject('ActivationState')` nor `dir()` on one of these variables →
  complete Smode crash (observed). Reading/writing the value of an existing object is safe.
- A `MaterialBank`, a `ParameterBank` and a text layer are locked the same way
  (`obj.editable.set(False)`), before or after the `append`.

## Shared materials, references, depth (R15)

- `Group3dLayer.tools` accepts a `MaterialBank` (`Oil.createObject('MaterialBank')`) whose
  `.materials` is an `OwnedVector(GeometryLayerUser)`: you put a `SurfaceGeometryRenderer` in it
  (the material, `label` = its name). Useful settings: `side` (0 front, 1 back, 2 both),
  `autoIlluminate`, `depthBuffer.test` / `.write`, `components[0]` = `DiffuseSurfaceComponent`
  (`map` = any `TextureGenerator`, including a 1024² `Compo` with a transparent background holding
  a `ShapeLayer` → vector icon; `masks` = `GeometryMask`). A new `SurfaceGeometryRenderer` has 2
  components (Diffuse + Specular).
- **Referencing a material from a layer** (`layer.renderer = ...`):
  ```python
  r = Oil.createObject('ReferenceGeometryLayerUser')
  ad = r.referencer.address
  ad.directPointer.set(material)      # the material object read from bank.materials[j]
  ad.location.set(1)                  # 1 = direct pointer; the default value 0 gives
                                      # "Unspecified reference" and the layer disappears
  layer.renderer = r
  ```
  `ad.target.get()` is only non-None when the reference is resolved. **A reference keeps a cached
  state**: after modifying the material (e.g. `depthBuffer.test`), do
  `layer.renderer.referencer.reloadInstance.trig()` on every layer that references it, or recreate
  the reference. A reference set from outside the group that contains the bank can report
  "No direct pointer".
- A plane **rotated to face the camera cuts the other planes**: the depth test hides the half that
  passes behind ("L-cut" handle). For an always-visible handle: material with
  `depthBuffer.test = False` + `reloadInstance` on the references.
- `SphereGeometryMask` (in `components[0].masks`) made the plane invisible in our tests; the
  reliable way to draw a circle/icon on a plane is a texture with alpha (Compo + ShapeLayer).
- Creating a material by script (no UI call): see `make_icon_material` in the
  [smode-ik-rig](https://github.com/gyomh/smode-ik-rig) scripts (`GroupShapeGenerator.shapes` ←
  `LineShapeGenerator` with `segment.begin/end` in 0-1 coordinates; `DefaultShapeRenderer`:
  `fill.enabled`, `stroke.enabled/.color/.thickness` in pixels of the texture).

- **Sharing 3D geometry (R15, 31/10/2026)**: the way Smode's own example does it is a **`SharedElement(GeometryV9Generator)`
  tool** (`Oil.createObject("SharedElement(GeometryV9Generator)")`, appended to the compo's `tools`, `label` = name,
  `getVariableByName("content").set(generator)`) and layers whose `generator` is a **`ReferenceGeometryV9Generator`**
  with `referencer.address.location` = 0 and `referencer.address.elementPointer.set(se.getVariableByName("content"))`
  (the *Pointer variable* `content`, not the generator itself: with the generator the reference stays unresolved,
  `address.target.get()` is None), `referencer.shared` True. Each layer keeps its own `placement` and `renderer`; the
  reference has its own `modifiers`. What does NOT help: a `ReferenceLayer` (re-draws the target, the profile of 20
  of them reads 2.3x a clone's) and a `ReferenceGeometryV9Generator` aimed at another layer's generator with
  `location` 1 + `directPointer` (+7.1 ms for 20 instead of +6.3 for 20 clones). Via the shared element, 20 foliage
  layers cost +0.9 ms on the status-bar frame time (16.7 -> 17.5 ms) instead of +6.3 ms (status-bar reading, frame capped
  at 60 fps: indicative). `frameProfileTime` (every element, ms) is readable by script but only refreshes while the
  Profile column is displayed in the interface; layer times are not additive (a group reads 22 ms for children summing
  26 ms). Other reference classes found by probing `Oil.createObject`: `ReferenceGeometryV9Modifier`,
  `ReferenceTextureGenerator`, `ReferenceTextureModifier`.

- **Wiring shared geometry / materials by script (R15, 31/10/2026)**: the `SharedElement` and the `MaterialBank` have to be
  in the tree before the references can be resolved, so create the layers (with an unresolved `ReferenceGeometryV9Generator`
  / `ReferenceGeometryLayerUser`, `label` used as a key) in one call and link them in a later call: generator ->
  `ref.referencer.address.elementPointer.set(tool.getVariableByName("content"))`, `location` 0, `referencer.shared` True;
  material -> `address.directPointer.set(bank.materials[j])`, `location` 1. `Group3dLayer.tools` accepts both tools.
  A repeat modifier put on the reference is evaluated per layer (its offset is applied before the layer size); in a
  scene of 54 foliage layers, shared geometry + shared materials + coarser LOD (subdivision 4/3/2 -> 3/2/1) only moved the
  trees from ~17 to ~15-17 ms (profile noise is +-2 ms): the per-layer cost is mostly fragment work of the textured PBR
  materials (the same far trees with a plain-colour material read 4.7 ms instead of 8.0), not triangles or generation.
- **A wrapping world slide**: a world that is periodic in D0 only needs copies over one tile if its slide wraps: key
  `x = -D0` with a `StepKeyframeInterpolator` output, then `x = -v*eps` one frame later (instant, invisible jump).

- **Timeline sequences with break markers (R15, 31/10/2026, read from a project built by hand)**: `mainAnimation.timeMarkers`
  holds markers with `breaking` (play stops there until resumed) and `action` (`GotoTimelineAction` -> jumps to another
  marker: a loop that survives). A cue block with `footage.position.automateTransport` False does not drive the cue: the cue
  plays by itself (and loops between its own `parameters.in/out`; with `launchMode` restartWithActivation it restarts when its
  block activates) while a block with automateTransport True drives it. A `ParameterTrack` on the cue's `parameters.speed`
  (SpeedFactor) changes the playback speed of a looping cue. To find which object a parameter track drives, call
  `target.sourceElements()` on the track's target: it returns the track, named "Track <Element> <Parameter>".

- **Starting a transition at the end of a loop cycle (R15, 31/10/2026)**: a Script ("At Every Update", two `Oil.Boolean` buttons
  that it resets itself, since a `Trigger` cannot be read) watches the `transport.position` of the looping cue; a wrap is a
  drop of more than half its in/out range. At that frame it does `mt.transport.position.set(marker + elapsed)` then
  `mt.transport.play.trig()` (both in the same call work) with `elapsed = cue position - in`. Keep the Script's code in a
  string executed once (Smode recompiles the text every frame) and its state in a registry, not in `globals()`.
  `parameters.getVariableByName("in").value` gives the cue's loop range; a breaking marker stops the main timeline while
  the looping cue keeps playing by itself.

- **Driving a Script's `Oil.Boolean` button from a bank (R15, 31/10/2026)**: a `Parameter(Trigger)` links to it with a
  `SetConstantLinkModifier` (`p.modifiers[0].value.set(True)`: its default `False` makes the click do nothing); the Script
  resets its own button, so every click is a new False -> True change. A `Parameter(Boolean)` (on/off) linked to such a
  button needs two clicks: the Script resets the button but the parameter keeps its state, so the next click pushes
  a value the button already has. A bank Trigger fires from Python with `p.value.trig()`.
  Built by script (R15, 17/11/2026): SMODE does not add the modifier itself, append it to the **parameter**
  (`p.modifiers.append(Oil.createObject("SetConstantLinkModifier"))`; a `ParameterLinkTarget` has its own `modifiers` too,
  see *Parameter banks linked to a Script*). Its
  `value` is an `ObjectOwnedPointer`, `None` until given an object: `v = Oil.createObject("Boolean"); v.set(True);
  m.getVariableByName("value").set(v)`. Link target = the Script's setting itself (`target.target.set(tool.mySetting)`).
  **Trap**: making the link (or relinking it) pushes the constant True into the target at once, as if clicked: a Script
  that acts on its button settings must ignore them for a few frames after linking, and after a project load.

- **Key times below 0 are clamped to 0** (`cue.createKeyframe(param, -0.1, False)` stores a key at 0.0, a second one at 0.0 when 0
  is keyed too), keys past the end of the cue are kept. A Smooth (Catmull-Rom) loop therefore needs lead-in keys inside
  the cue: key the cycle from `OFF` (> one key spacing) and loop between `parameters.in = OFF` and `out = OFF + cycle`.
  A script-made block with default settings looped over the WHOLE cue length (1.25 s for a 1 s cycle + 0.25 s of
  neighbour keys), ignoring the cue's own in/out; in a hand-built sequence the cue (`launchMode` restartWithActivation,
  block `automateTransport` False) looped on its in/out (measured 1.0 s). Set the block's `footage.position.in/out`
  explicitly when you create the block by script.
- **A normal map on a very long ground strip made the lighting drift with the world offset (R15, 31/10/2026)**: a 600 m
  `PlaneGeometryGenerator` with a mirrored-repeat normal map got darker/brighter along its length (ground luma 45 -> 67 over
  25 m of slide, then a jump when the loop restarted) although the albedo texture was periodic. Found by switching layers
  off one by one and measuring the mean luma of image zones either side of the loop point; `normalLevel` 0 removed it.

## Surface components, a bank in the Show, shared elements (R15, 2026-11-16)

- **The components of a `SurfaceGeometryRenderer`** (`components`, after the `DiffuseSurfaceComponent` that is always
  there), as the UI lists them, with their own variables (all have `level` and `masks`):

  | Class | Variables | Note |
  |---|---|---|
  | `DiffuseSurfaceComponent` | `map`, `scale`, `wrapModes`, `useTextureOpacity`, `blendingMode` | the base texture |
  | `SpecularSurfaceComponent` | `map`, `scale`, `wrapModes`, `shininess` (80) | highlights of the lights |
  | `AlphaSurfaceComponent` | `map`, `scale`, `wrapModes`, `colorSelector` (`ChannelColorSelector`) | transparency from a texture |
  | `EnvironmentSurfaceComponent` | `map` (`DirectionalMapGenerator`), `blendingMode`, `reflectance`, `useEnvironmentOpacity`, `chromaticDispersion` | environment reflection |
  | `HeightBumpSurfaceComponent` | `map`, `scale`, `wrapModes`, `intensity` (1), `colorSelector` | bump from a height map |
  | `NormalBumpSurfaceComponent` | `map`, `scale`, `wrapModes`, `intensity` (0.5), `rgbInversion` | bump from a normal map |
  | `CheckerBoard3dSurfaceComponent` | `cubeSize` (0.1), `positionOffset`, `orientationOffset` | checker in space, no map |
  | `VertexInfoColorSurfaceComponent` | `blendingMode`, `colorMode` | vertex colours, no map |

  A component's `map` is any `TextureGenerator` (`ImageFileTextureGenerator`, `UniformTextureGenerator`, a generator, a
  `ReferenceTextureGenerator` to a shared element); `map = None` is accepted. A new `SurfaceGeometryRenderer` is born with
  Diffuse + Specular: `components.removeAt(1)` for a bare surface.
- **`EnvironmentSurfaceComponent.map`** is a `DirectionalMapGenerator`: a `CubeMapFileDirectionalMapGenerator` (empty) by
  default; subclasses found: `EquirectangularDirectionalMapGenerator` (`generator` = a `TextureGenerator`, the panoramic
  image; `orientation`, `mirror`, `cylindricalDistort`, `topSmoothing`, `bottomSmoothing`), `SkyDirectionalMapGenerator`,
  `UniformDirectionalMapGenerator`, `SphereDirectionalMapGenerator`. `reflectance`: `PureReflectionReflectanceModel` by
  default, `FresnelReflectanceModel`, `SimpleReflectanceModel`.
- **The Show (master Scene) accepts a `MaterialBank` in its `tools`**, next to the `SharedElement`s: a bank material put
  there can be referenced by any `GeometryLayer` of the project (`ReferenceGeometryLayerUser`, `location` 1 +
  `directPointer`, see above). `bank.materials` also takes a `PBRSurfaceGeometryRenderer`. Removing the material from the
  bank leaves the references with `target.get() = None` (invisible layer): make them again or point them elsewhere.
- **A Compo put into a `SharedElement(TextureGenerator)`** (content cloned into the Show's `tools`) has no parent left to
  inherit its resolution from: with `rasterizer.resolution.preset` = 41 (inherited) SMODE flags the layer "Empty
  resolution" (red cross). Give the clone an explicit resolution (preset 40, `linked` False, `width`/`height` copied from
  the original) before adding it.
- **Replacing the code of a Script in place**: `tool.script.sourceCode.set(text)` on the `PythonScriptTool` (the
  `PythonScript` lives in `tool.script`, not on the tool itself); in "At Every Update" mode the new code runs on the next
  frame, the module globals are lost except what the script keeps by itself.

## Compo camera (R15)

- **Camera of a compo (R15, 30/10/2026)**: editing `compo.defaultCamera` changed nothing on screen. What works: an
  `AffineCamera` with `placement = TargetOrientationDistance3dPlacement` (`target`, `orientation`, `distance`) and
  `frustum = FieldOfViewPerspectiveFrustum`, appended to `compo.cameras`, then `cam.makeCurrent.trig()` **in a later
  bridge call** (in the creation call `currentCamera` stays `None`). In the frustum the **horizontal** angle is the
  master (setting `vertical` was recomputed from it): vertical = 2·atan(tan(h/2) / aspect).
- Post-processing on `compo.modifiers`: `DepthOfFieldTextureModifier` ("legacy"; `focusParameters.automatic` False,
  `distance`, `focalRegion`, `near/farTransition`; `farBlur.radius` in px: ~20 for a photographic background blur, a
  small light halo appears around sharp edges), `AmbientOcclusionTextureModifier` (`radius`, `intensity`,
  `complexity`: low complexity = grainy), `ExposureTextureModifier`. No bloom, motion blur or fog class.
- A 2D layer (gradient sky) placed before the 3D layers is drawn behind them.
- **Photographic pipeline**: compo modifiers process the whole compo, so a grain layer on top would be blurred by the
  depth of field. Put the 3D scene in a sub-compo (`TextureLayer` "shot" whose generator is a `Compo` with its own
  `cameras`, lights, layers and lens modifiers AO / DOF / exposure; its camera made current with
  `sub.cameras[0].makeCurrent.trig()`), then above it in the main compo a vignette (`RadialGradientTextureGenerator`,
  transparent -> black alpha ~0.35) and grain (`WhiteNoiseTextureGenerator`, `blendingMode` overlay, opacity ~0.07),
  and the grade on the main compo (`TemperatureTextureModifier` red 0.54 / blue 0.46, `ChromaticAberrationTextureModifier`
  `distortion` ~0.04). The main timeline still drives keys and blocks inside the sub-compo.
- `BlendingMode` values: 0 passThrough, 1 replace, 2 normal, 3 dissolve, 4 darken, 5 multiply, 6 colorBurn,
  7 linearBurn, 8 darkerColor, 9 lighten, 10 screen, 11 colorDodge, 12 linearDodge, 13 lighterColor, 14 overlay,
  15 softLight, 16 hardLight, 17 vividLight, 18 linearLight, 19 pinLight, 20 hardMix, 21 difference, 22 exclusion,
  23 subtract, 24 divide, 25 hue, 26 saturation, 27 color, 28 luminosity, 29 alpha.
- `BrightnessContrastGammaTextureModifier` with `contrast` 0.12 on this HDR 3D render gave a black image with a few
  saturated spots: left out.
- **3D cost (RTX 4090 Laptop, 1080p)**: a directional light's shadows ≈ 6 ms (the shadow pass of all the geometry;
  `softNumSamples` 8 -> 4 and resolution 2048 -> 1024 changed nothing), the world's noisy geospheres ≈ 5.5 ms, DOF
  ≈ 1.4 ms, AO ≈ 0.6 ms; 256 vs 1024 px procedural textures: no measurable difference. Repeat motifs only as far
  as the camera sees (copies = view width at that depth + the travel, not a fixed count).
- A heavy build call (dozens of materials) can exceed the bridge's reply timeout ("Error executing tool"): the code
  still finishes in Smode; check the result in a next call before running it again.
- A `WeakPointer` cannot be emptied from Python (`set(None)` and `reset()` without its callback are refused).

- `compo.currentCamera.get()` (the current camera, the one from the elements list) can be
  **different** from `compo.defaultCamera` (the internal camera of a fresh Compo). Read
  `currentCamera` first.
- `TargetOrientationDistance3dPlacement` placement ("orbital" camera): `target` (`Position3d`),
  `orientation` (`EulerAngles`, order 0), `distance`; **no `position`** (AttributeError).
  `FieldOfViewPerspectiveFrustum` frustum: `horizontal` / `vertical` in radians.
- World rotation of the camera = `Rz·Ry·Rx(orientation)` (no transpose), position =
  `target + R·(0,0,distance)`. Verified by projecting known points (perspective, 60° FOV) and
  comparing with the pixels of a capture: 4.7 px RMS against 36 px for the following convention.
  A billboard plane = `R_cam · Rx(-90°)`.

## Text (TextLayer)

- `TextLayer` = `generator` `LocalTextGenerator` (`text` MultiLineString `.set('...')`, accents OK;
  `style.size`, `style.foreground` `HsvColor` in 0-1, **`style.background` = `Option(HsvColor)`:
  `.enabled` + `.value` (alpha = opacity of the background)**) + `renderer` `DefaultTextRenderer`:
  `placement.position` (0-1 fractions of the compo), `size.width.type` (0 auto, **1 wordWrap**,
  2 shrinkToFit) + `size.width.size` (px), `size.height.type` (0 auto), `style.alignment` (0
  middleCenter, 1 middleLeft, 2 middleRight, 3 topCenter, 4 topLeft). Compo resolution:
  `compo.rasterizer.resolution.width.get()`.
- To keep a warning text out of the rendering: `layer.activation.set(False)` and an empty text
  when there is nothing to say.
- **Anchor, font, opacity (R15, 31/10/2026)**: `renderer.placement.position` is the **anchor** point, the **centre** of
  the text box by default (a left-aligned text at `position.x = 0.1` runs off the screen). To place the top-left corner:
  `placement.anchor.x = 0.0`, `placement.anchor.y = 0.0`. Font: `generator.font` is a `FontSelector` (`type` =
  `selectName`) whose `font` (`FreeTypeFontName`) is set with `generator.font.font.set("Consolas")` (default `Arial`,
  proportional: a columned log does not line up). `renderer.opacity.set(0.0..1.0)` exists on text and on the
  `SingleTextureRenderer` of a `TextureLayer`.
- **Introspection crash (R15, 31/10/2026)**: chained `dir()` / `getOilClassName()` on `generator.font`,
  `renderer.placement` and `renderer.atlas` of a throwaway `TextLayer`, in one call, **crashed Smode**. The same
  attributes read **one per call** are fine.
- **No bloom/glow class** (`BloomTextureModifier`, `GlowTextureModifier`... do not exist) and `BlurV8TextureModifier`
  has no `blendingMode`: for a glow, show the content twice (sub-compo), one copy blurred in `linearDodge`.

## Parameter banks linked to a Script (R15)

- A `Parameter(Boolean)` / `Parameter(Angle)` / ... (`Oil.createObject('Parameter(Angle)')`)
  carries `label`, `value`, `expose`, `modifiers` and **`targets`: `OwnedVector(LinkTarget)`** — no
  need for a `LinkBank`: `lt = Oil.createObject('ParameterLinkTarget');
  lt.target.set(script.myVariable); p.targets.append(lt); bank.parameters.append(p)`. Initial
  value of the Parameter = current value of the variable. The Parameter takes the colour of its
  bank (`colorLabel`). See also the "Self-installing Scripts" section: the linked Parameter pushes
  its own value back onto the script.
- **Test bench outside the project (checked R15, 22/11/2026)**: a `Compo` made by `Oil.createObject("Compo")` and never inserted
  accepts `tools.append(ParameterBank)`; its `Parameter(Percentage)` / `Parameter(Boolean)` take values (`value.set`) and its
  `Parameter(Trigger)` fire (`value.trig()`); `removeAt` and `label.set` work too. Handy to test the code of a Script that
  builds a bank (give it a fake `tool` whose `parentElement` is that Compo) without adding anything to the open project.
  `Percentage`: `set(0.58)`, `toString()` reads back `58.000`.
  **Links do not run there**: in such a Compo, a `Parameter` linked (`ParameterLinkTarget`, with or without link modifiers)
  to another Parameter of the same bank does not pass its value on, even several calls later (target stayed at 0). Test a
  link inside the project (it can only be removed by a Script or by hand, never through the bridge).
- **`ParameterLinkTarget` (checked R15, 22/11/2026)**: variables `label` (String, settable), `activation`, `modifiers`
  (`OwnedVector(LinkModifier)`: link modifiers per target do exist), `target` (`ObjectWeakPointer`),
  `forceTargetChangedNotificationWhenEquals`. Link modifiers that exist (`Oil.createObject` works): `ToggleLinkModifier`
  (no setting of its own: switches a Boolean), `InverseLinkModifier` (no setting), `ModuloLinkModifier` (`divisor`),
  `RemapLinkModifier` (`inputRange`, `outputRange`, `inverse`), `ClampLinkModifier` (`min`, `max`), `MultiplyLinkModifier`,
  `OffsetLinkModifier`, `SetConstantLinkModifier`, `SmoothLinkModifier`; `FunctionLinkModifier` is abstract (give its types in
  brackets). Unknown names: `Threshold`, `Step`, `Round`, `Quantize`, `Trigger`, `Counter`, `Not`, `Gate`, `Pulse` +
  `LinkModifier`. An `Interval(Real)` (Remap's ranges) has `center`, `size`, `begin`, `end`, `invertible`.
- **Settings of another Script (checked R15, 22/11/2026)**: its declared variables (`name: Oil.Type(v)`) are in
  `tool.dynamicVariables` and attributes (`tool.bandMap`); they have no `getName()`, only `getFriendlyName()`
  (camelCase split: `bandMap` -> `Band Map`, `audioFlash` -> `Audio Flash`; a digit right after a lowercase letter is
  split off: `v1` -> `V 1`, but `audioV1` -> `Audio V1`: compare without spaces). The same variable always comes back as the
  same Python object (`tool.dynamicVariables[0] is tool.port`, `tool.port is tool.port`): `is` is enough to find the
  target of a `ParameterLinkTarget` (`lt.target.get() is var`). A Script put in a Compo that is never inserted does not
  run, not even with `execute.trig()`: no `dynamicVariables` (0, `numExecutions` 0). `getUniqueIdentifier()` of a
  variable raises `TypeError` (juce::Uuid not convertible).
- Scale of a 2D layer: `layer.renderer.placement.scale.scaleFactor` is a linked `Size2d(UnboundedPercentage)`
  (`linked` True): `width.set(0.5)` sets width and height to 50 %. A bridge call that waits (`time.sleep`) blocks SMODE's
  frames: read a moving value in two separate calls.
- The `colorLabel` of any element: `c = o.colorLabel; c.red.set(r/255)` (values 0-1, `SrgbColor`). Trap: a component's
  `toString()` reads back in percent (`64.706` for A5), but `set()` takes 0-1: copying the value read clamps it to FF.
  `c.toString()` gives the hex (`FFA500`).

## Checking visually (outside the API)

The rendering cannot be read by script. Technique that works: PowerShell, `GetWindowRect` of the
Smode process + `Graphics.CopyFromScreen` on that rectangle only (never the whole screen), then
reading the PNG. Crop on the viewport to read an icon; the status bar at the bottom of the window
gives the rendering errors ("No direct pointer", "Unspecified reference", "No Triangles...").
Beware: if the Smode window sits on another screen with other windows over it, the capture will
include them. `Process.MainWindowHandle` of Smode can be a 1x1 window: enumerate the process's visible top-level
windows (`EnumWindows` + `GetWindowThreadProcessId`) and take the largest one. To check an animation, grab a few crops
of the viewport ~0.1 s apart while the timeline plays and lay them out in one contact sheet.
**Without taking the focus (R15, 12/11/2026)**: `PrintWindow(hwnd, hdc, 2)` (`PW_RENDERFULLCONTENT`) from PowerShell captures the Smode window even behind
other windows, rendering included (verified on a 1920 x 1080 output window), about 250 ms per full-frame capture.

**Capturing the picture of a generator (R15, 19/11/2026)**: no object reachable from Python reads the pixels of a texture
back. `PngFreeImageFileExporter` (and the other `...FreeImageFileExporter`) only has its settings (`compression`,
`exportAlpha`, `interlaced`); `TextureDownload` / `PixelToDmxDownload` exist in the DLLs but are not Oil types
(`unknown Oil type name`); video export from Python is locked by the licence (see *Video export from a script*);
`MakeContentScreenshotsTask` (`inputFile`, `outputFile`, `numFrames`, `intervalBetweenFrames`) renders PNGs from a content
**file**, offline, not from a live element of the project.
- **Do not call SMODE's web API live**: an `HttpServer` element added to the project's tools (`httpConfiguration.runServer`,
  listening on 127.0.0.1:8080 by default), then requests on `/api/live/routes` and `/api/live/screenshot`, froze SMODE
  ("Not Responding") for about 6 minutes, connections left in `CLOSE_WAIT`. Remove the element afterwards.
- What works: `PrintWindow(hwnd, hdc, 2)` on the editor window (JUCE class, title "Smode"), from another process, the
  viewer's render included, even behind other windows (1 to 2 s including PowerShell's start). The viewer is not a child
  window (one HWND for the whole editor) and UIA coordinates are not reliable: the area is chosen by hand (a frame laid on
  the frozen capture, kept in window pixels to be taken again). Output windows are separate HWNDs (class `OpenGL`, title
  "Window"). Cut the capture to the visible frame (`DwmGetWindowAttribute` 9, `DWMWA_EXTENDED_FRAME_BOUNDS`): a maximised
  window spills 8 px over.
- `colorLabel.toString()` of an element without a label colour is `000000`. `Oil.createObject(className).getFriendlyName()`
  gives the name shown for a class of generator ("Brick" for `BrickTextureGenerator`).

## Nested Scene (nested Scene layer)

`Scene` is an Oil class in its own right (confirmed `getOilClassName() == "Scene"`), not just the
informal name of `masterScene`. A layer of `masterScene.layers` (or of `Scene.layers`, recursive)
can be directly of class `Scene` (not only `TextureLayer`/`GeometryLayer`) — it then has its own
`layers[]`, `mainAnimation` (`OwnedPointer`, like `Compo.mainAnimation`) and `tools`
(`OwnedVector(Tool)`, like `compo.tools`). This is exactly what the UI shows as "Scene" with its
children "Main Timeline" / "Parameters" / "Animations" / "Links" / (layers).

A freshly created `Scene` (`Oil.createObject("Scene")`) is completely empty: `mainAnimation=None`,
`tools` and `layers` of size 0 — nothing is created by default, everything has to be built by hand.

The 3 banks visible in the UI under a Scene/Compo are 3 different Oil classes, not just labels of
the same `ParameterBank`: `ParameterBank` ("Parameters"), `AnimationBank` ("Animations"),
`LinkBank` ("Links") — all added through `.tools.append(...)`. Their `.label` stays an empty
string even in normal use (the name shown in the UI comes from the type, not from `.label`).

Complete verified pattern (golden rule: configure everything before the last append):
```python
scene = Oil.createObject("Scene")
scene.label = "Scene"

tc = Oil.createObject("TimelineCue")
scene.mainAnimation = tc                       # OwnedPointer, direct assignment like Compo

scene.tools.append(Oil.createObject("ParameterBank"))
scene.tools.append(Oil.createObject("AnimationBank"))
scene.tools.append(Oil.createObject("LinkBank"))

compo = Oil.createObject("Compo")
compoLayer = Oil.createObject("TextureLayer")
compoLayer.generator = compo
compoLayer.label = "Compo"
scene.layers.append(compoLayer)

script.project.masterScene.layers.append(scene)   # last append
```
`label` (on `Scene`/`TextureLayer`, wrapped as `_cppSmodeOil.String`) accepts direct assignment
`obj.label = "text"` as well as `.set()`/`.get()` — both work, unlike enums which require `.set()`.
(Ready-made Script: [smode-new-scene](https://github.com/gyomh/smode-new-scene).)

## Parameters / Links / Cues system

- `ParameterBank` (in `compo.tools`) + `Parameter(Type)` (e.g. `Parameter(Angle)`,
  `Parameter(SpeedFactor)`, `Parameter(Boolean)`) expose controls in the Smode UI.
- Linking a parameter to a target property: create a `ParameterLinkTarget`, `.target.set(var)`,
  then `sourceWithTargets.targets.append(lt)`.
  **A Parameter built by script does not push its start value**: `p.value.set(0.584)` before
  the link exists leaves the target at its own value (measured: Trace layer stays at 0.5 while
  the Parameter shows 0.584, several frames later); the target only follows from the first
  change of `p.value`. Also write the start value into the target (and into every target
  linked through a `ParameterLinkSource` on that Parameter).
  **Links the user can read**: a link made by hand in the SMODE UI on a bank Parameter is a
  `ParameterLinkTarget` in `p.targets`, shown under the Parameter in the tree and auto-named
  `<Element> Position -> Y`. A `Link` in a `LinkBank` whose source is a `ParameterLinkSource` on
  `p.value` works but the UI shows it linked to nothing: put every target of a Parameter in
  `p.targets` (an inverse mapping goes in that target's `.modifiers`), never in a separate LinkBank.
  **Set link targets AFTER the Compo is in the scene, or they break in a Shared Element**: a
  `lt.target.set(var)` done while `var`'s object is not yet in the scene works, but the target is
  empty (`<Disconnected>`) once the user turns the Compo into a Shared Element (UI). Measured on
  the same Compo: target set before insertion lost, target set after insertion kept (like a link
  made by hand). Pointers to objects already in the project (audio device channel) are kept. Build
  everything, insert the Compo, then set all the targets. A plain `compo.clone()` re-points targets
  correctly in both cases.
- **`Interval(Frequency)` (e.g. `AudioSpectrumLinkSource.extractor.frequencyInterval`) has `center` and `size`**
  (`Frequency` variables) besides `begin`/`end`: `center.set(x)` moves both bounds, width kept (40-250 ->
  center 1000 = 895-1105); `size.set(w)` keeps the center. Setting `begin` then `end` one by one is clamped
  by the other bound (begin 895 while end is still 250 -> stays 250). `Frequency` stops at 0; the extractor's
  begin stops at 22.05 Hz.
- **Shifting two parameters by the same amount, visibly**: a Parameter whose `targets` point at the
  `value` of other bank Parameters, each target with an `OffsetLinkModifier` (`offset` = `Real`, also
  `complement` = Trigger). The driven Parameters show the new value AND pass it on to their own targets
  (chain measured over 2 frames). Other link modifiers that exist: `MultiplyLinkModifier` (`factor`),
  `ClampLinkModifier` (`min`, `max`), `RemapLinkModifier`; `AddLinkModifier` / `ScaleLinkModifier` do not.
  A value set in the same call that builds the links is not passed on: set it a frame later.
- **Frequency sliders are logarithmic**: the same Hz added to two `Frequency` Parameters moves the lower one
  further on screen (+980 Hz = x1.73 on 1335 Hz, x1.31 on 3120 Hz). To move a band "the same" on both
  sliders, move it in octaves: a Center Parameter (geometric center sqrt(min x max)) with
  `MultiplyLinkModifier` targets (min = c / k, max = c x k, k = sqrt(max / min)); the extractor's
  `frequencyInterval.center` (arithmetic) gets c x (k + 1/k) / 2, as the first target. Tested 200 Hz <-> 8000 Hz
  jumps both ways: max / min ratio kept.
- `bank.parameters.insert(i, p)` puts a new Parameter at a given place in its bank (OwnedVector `insert` works).
- Moving a shape without touching its layer: `TransformShapeModifier` in `shapeGenerator.modifiers` (its
  `placement` = `Parametric2dPlacement`: `anchor`, `position`, `rotation`, `scale.scaleFactor`). The layer's own
  `renderer.placement.position` is read BEFORE it: a script that reads a shape's position to draw another shape stays
  aligned when both shapes get the same modifier.
- `FunctionCue(Type)` (e.g. `Angle`) + `ParametricScalarFunction({input=Seconds, output=Angle})`
  + a `shape` (`LinearRampFunctionShape`, `NoiseFunctionShape`...) for looping animations.
  **Always set explicitly** `minimum`/`maximum`/`period`/`wrapMode`/`phase`/`offset`/
  `repetitions` — the silent defaults (often `maximum=minimum=0`) give a flat output without any
  error.
- For targets with different output ranges from a single source: do not link directly (same raw
  value everywhere) — give each `ParameterLinkTarget.modifiers` its own
  `FunctionLinkModifier({input=Percentage, output=Percentage})` with a `KeyframeFunction`
  (2 `Keyframe`s minimum, default interpolators = `StepKeyframeInterpolator` → explicitly force
  `LinearKeyframeInterpolator` on `.inputInterpolator`/`.outputInterpolator`).
- **Mirroring a live field into another (e.g. `TimelineCue.transport.position` → `Text` of a
  `LocalTextGenerator`, for a timecode display)**: the right method is **"Expose As..."** (UI
  right-click on the source field) then drag the result onto the target field — Smode creates a
  `Link` in a `LinkBank` (in `compo.tools`) with `.source` = `ParameterLinkSource` (`.target` =
  WeakPointer to the SOURCE field, e.g. `transport.position`; `.modifiers` holds a
  `ToStringLinkModifier` that converts `Seconds` → text formatted as `H:MM:SS:FF` timecode) and
  `.targets` = a `ParameterLinkTarget` (`.target` = WeakPointer to the DESTINATION field, e.g.
  `textGenerator.text`; `.modifiers` empty).
  **Rebuilding this structure by script seemed not to work** on the first try, even when
  faithfully reproducing the complete structure (`Oil.createObject("Link")` +
  `ParameterLinkSource`/`ParameterLinkTarget` + `ToStringLinkModifier` on the source's
  `.modifiers` + `.target.set(prop)` on both ends + `linkBank.links.append()`): the `Link` is
  created without error, structure identical in introspection (classes, resolved targets,
  modifier present) to a native Link, but stayed frozen on its placeholder value.
  **Root cause found: it is not the Link, it is the absence of a `target` on the Compo.** A
  `Compo` embedded through a `TextureLayer` (`compoLayer.generator = compo`) without
  `compoLayer.renderer.target` pointing to a `ContentMap` (or another rendering destination) is
  **never evaluated by the engine** — neither its rendering, nor its `Link`s, nor anything else
  inside, native or script-created. As soon as a target is assigned
  (`compoLayer.renderer.target.set(contentMap)`, with `contentMap` taken from
  `script.project.pipeline.contentMaps`), a scripted `Link` identical to the one described above
  updates continuously **without any manual action**, from its creation — confirmed in active
  reading (`text` following `transport.position` frame by frame). Toggling `link.activation`
  (tried before finding the real cause) gave at best a one-off frozen evaluation — lead
  abandoned, useless once the real problem (missing target) was identified.
  **General rule, not specific to Links**: any Compo built by script and meant for "live"
  behaviour (Links, internal Scripts, animations) must receive a target at construction time,
  otherwise nothing animates inside it, even if everything is structurally correct. Note: this
  does not cancel the limit documented above on `renderer.target.set()` not necessarily
  reactivating the DISPLAY of a ContentMap already used elsewhere (a distinct bug) — here we are
  talking about the evaluation/execution of the Compo's own content, which does work as soon as
  the target is assigned, without any additional manual step.
- **A colour driven by a percentage through a gradient of keys (made by hand in the SMODE UI, read back by script, R15,
  23/11/2026)**: exposing a colour in a `ParameterBank`, then putting a function of type "Keyframes" on its link, gives
  `Parameter(Percentage)` (empty label: the tree shows it as "<Element> Color") → `targets[0]` = `ParameterLinkTarget`
  (`.target` = the `HsvColor` variable) → `modifiers[0]` = `FunctionLinkModifier(Percentage, HsvColor)` → `.function` =
  `KeyframeFunction(Percentage, HsvColor)` → `.keyframes` = `Keyframe(Percentage, HsvColor)` objects (`position` 0..1, `key` = an
  `HsvColor`: `red`, `green`, `blue`, `hue`, `saturation`, `value`, `alpha`, all `Percentage`; `str(key)` = `"FF0000FF"`).
  Keys placed in the UI use `LinearKeyframeInterpolator` (`linkInterpolators` True) and stay in the order they were placed
  (0, 1, 0.48), not in position order. **The same chain can be built by script** (checked on a Compo outside the project):
  `Oil.createObject("FunctionLinkModifier(Percentage, HsvColor)")`, `m.function =
  Oil.createObject("KeyframeFunction(Percentage, HsvColor)")`, `Keyframe(Percentage, HsvColor)` objects appended in position
  order, `linkInterpolators` False and both interpolators set (`LinearKeyframeInterpolator`, or `StepKeyframeInterpolator` for
  steps); the `ParameterLinkTarget` gets its modifier before `target.set(...)`. As the Parameter does not push its starting
  value (see above), also write the starting colour into the target. A `FunctionCue(Percentage)` (+
  `ParametricScalarFunction(Seconds, Percentage)`) on `p.value` animates the position.
  Where an `HsvColor` lives: `UniformTextureGenerator.color` (Solid), `Compo.background`, `ShapeLayer.renderer.fill.color` /
  `.stroke.color`, `PointLight.diffuse.color`, and the plain colour of a 3D renderer: `map.color` of `components[0]` for
  `SurfaceGeometryRenderer`, the renderer's own `map.color` for `ThickLinesGeometryRenderer`, `TubeLinesGeometryRenderer`,
  `SimplePointsGeometryRenderer`, `BallPointsGeometryRenderer` (their `map` is a `UniformTextureGenerator` when created).
- **One gradient for several colours (R15, 01/12/2026)**: one `Parameter(Percentage)` may hold several `ParameterLinkTarget`s,
  each on its own `HsvColor` with its own `FunctionLinkModifier` and `KeyframeFunction` (used with 2 and with 28 colours):
  moving or animating the Parameter changes them all. Linking only the first variable of a setting leaves the others still.

## Timeline (TimelineCue)

- `Compo.mainAnimation` (`MainAnimationOwnedPointer`) accepts an `Oil.createObject("TimelineCue")`
  — direct assignment (`compo.mainAnimation = tc`), not `.set()` (usual OwnedPointer rule).
- `TimelineCue.createBlock(element)` → `(ElementTrack, ElementTrackBlock)`: creates the track AND
  the block for a given layer in one go, positioned at the cursor. Then reposition by hand:
  `block.autoLength.set(False)` then `block.position.set(seconds)` / `block.length.set(
  seconds)` (both in `Seconds`, not frames — convert through the frame rate, see below).
- Underlying structure (visible in clear text in a saved `.compo`/`.project`):
  `TimelineCue.elementTracks` = `Map({key = WeakPointer(Element), value = ElementTrack})`,
  `ElementTrack.blocks` = `OwnedVector(ElementTrackBlock)`.
- Walking the clips: `for element, track in timeline.elementTracks.items()`; `element.get()` gives
  the layer, `track.blocks[0]` the first block (`.position` / `.length` in seconds).
  `elt.isChildOf(layer)` is **true for the layer itself too** (`elt == layer` works as well). For a
  Scene, the owner of the timeline is the layer (`scene.layers` + `scene.mainAnimation`); for a
  Compo layer, it is `layer.generator`. Every created timeline is called "Main Timeline" (cannot
  be renamed).
- **Display bug linked to the construction order** → see "Known UI bugs": building the whole
  timeline (`createBlock` + settings) BEFORE the `Compo` is inserted in the document tree breaks
  the sync of the Timeline panel (invisible layers, playback still correct). Always insert the
  `Compo` into the scene first, build the `TimelineCue` afterwards.
- Global frame rate of the project, to convert frames → seconds:
  `engine.configuration.timing.requestedFrameRate` (`VideoTimeBase` with `.p`/`.q`, e.g. 60/1 =
  60fps). No framerate property on `Compo`/`Pipeline` — it is an engine setting, shared between
  open projects.
- **Parameter animation (R15)**: animating a position with keys creates, in the main timeline
  (`project.masterScene.mainAnimation`, not `compo.mainAnimation`), an entry of
  `TimelineCue.parameterTracks` = `Map(ObjectWeakPointer → ParameterTrack(Seconds, Meters))`; the
  track has `targetParameter` and `function` = `KeyframeFunction` (`.keyframes`, `len()`, time in
  `.input`). One track per axis (`x`, `y`) of each `Placement`. Playback by script:
  `ma.transport.position.set(t)`, `ma.transport.play.trig()` / `pause.trig()`,
  `ma.transport.playing.get()`.
- **Two writers on the same value**: the timeline **rewrites every frame** the parameters it
  animates, including the value held after the last key. An "At Every Update" Script that also
  writes these parameters conflicts; if it compares "position read" with "position I wrote" to
  detect a manual manipulation, it takes the timeline's rewrite for a drag (symptom: animation
  that skips 1 frame out of 2 after the last key). Remedy: only conclude to a manual action if
  the value read changes **also compared to the previous frame** (the timeline rewrites
  identically, a drag changes every frame), or do not write to animated parameters.
- Frame-by-frame diagnosis: make the Script write one line per execution into a file
  (`open(path, 'a')`), play the timeline by script, then analyse the file (bridge calls are not
  synchronous with the frames).
- **Main timeline of the project = `masterScene.mainAnimation`** (can be `None` until one is created;
  `masterScene.mainAnimation = Oil.createObject("TimelineCue")`). Dragging a Scene's timeline into it in the
  UI creates an `elementTracks` entry keyed by the **Scene** (R15, 11/10/2026): `ElementTrack.target` =
  `ElementAutomationTarget` (`element`, `activation`, `intensity` = the Scene's `opacity`, `transport` = the
  Scene timeline's transport), one `ElementTrackBlock` with `autoLength = true` (length = the Scene timeline
  length). Same result by script: `tc.createBlock(scene)[1]`, then `block.position.set(0)` (the block is
  created at the cursor) and `block.autoLength.set(True)`.
- `tc.transport.length.set(seconds)` is enough to resize a timeline: `parameters.targetLength` and
  `timeCode.endTime` follow by themselves. The **End** of a project video export (File > Export Video) is
  initialised with the main timeline length.
- Removing one track: impossible per key (see `Map` above); `tc.elementTracks.clear()` then recreate the
  wanted tracks, or switch a track off with `track.activation.set(False)`. After `clear()`, the Python
  wrappers of the old tracks/blocks point to destroyed objects: never touch them again (crash n°6).
- **Tracks made by `createBlock` are fragile (R15, 20/10/2026)**: they work, show in the Timeline panel and play,
  but as soon as a track is added **from the interface** (dropping an element on that timeline), every track
  created by script is wiped (`elementTracks` keeps only the new one; parameter tracks are not touched). Tracks
  that come from a clone (a cloned Scene) survive. Fix, tested: once the blocks are made, replace the timeline by
  its own clone — `scene.getVariableByName("mainAnimation").set(scene.mainAnimation.clone())`. Element tracks,
  blocks, fades, parameter tracks and keys are all kept (same counts, every weak pointer still resolves) and the
  tracks then survive a drop.
  **The clone has to be applied to every script-made timeline, not only the main one (R15, 31/10/2026)**: cues kept in an
  `AnimationBank` and keyed by `createKeyframe` / `createBlock` lost their tracks too when the user dropped an element on
  them (a loop cue lost its 4 parameter tracks, another its nested block). Pattern that survives: build + key a cue, then
  in a later call `cl = cue.clone(); bank.animations.remove(cue); bank.animations.append(cl)`, leaf cues first (a
  parent's block points at the cue it was made with: clear it and re-create it with the clone), main timeline blocks last,
  then clone the main timeline. Reading an animated value right after `transport.position.set()` in the same call gives
  the previous frame: read it in the next call.
- **Keys by script**: `tc.createKeyframe(parameter, seconds, False)` → `(ParameterTrack, Keyframe)` keys the
  parameter's **current** value (set it first) and creates the track if needed. A new key has
  `StepKeyframeInterpolator` on both sides: set `kf.inputInterpolator` / `kf.outputInterpolator` through
  `kf.getVariableByName(...).set(Oil.createObject("LinearKeyframeInterpolator"))` (also `Ease...`, `Smooth...`,
  `Step...`; `kf.linkInterpolators` = same on both sides). A segment uses the **output** interpolator of its left
  key and the **input** interpolator of its right key (Ease on the output = slow departure, Ease on the input =
  slow arrival). `EaseKeyframeInterpolator` has one variable, `function` (a `ClassObject`, default
  `SineFunctionShape`; `QuadFunctionShape` exists) that has **no setter from Python**. Keying again at the same
  time ADDS a second key; remove keys with `track.function.keyframes.removeAt(i)` / `.clear()`. `kf.position` is
  kept exactly (not rounded to a frame).
- The timeline drives its parameters **only while it plays or when the playhead is moved in the UI**:
  `transport.position.set(t)` from Python on a paused cue does not re-evaluate the keys (parameters keep the last
  value written by the script), so reading a parameter after it is not a check of the animation.
- **Block fades**: `block.footage.intensity.fadeIn` / `.fadeOut` are `Option(OpacityEaseParameters)`:
  `.enabled.set(True)`, `.value.length.set(seconds)`, `.value.getVariableByName("shape").set(
  Oil.createObject("LinearRampFunctionShape" | "SineFunctionShape"))`.
- Timecodes of a video block (`footage.position.in` / `out`, `targetLength`) are written in the **media's** frame
  rate: `0:00:02:28` on a 30 fps clip = 2 s + 28/30, not 28/60 on a 60 fps project.
- **Video block made by `createBlock`** (R15, 30/10/2026): `block.footage.position.automateTransport` is `False`, so the
  video stays on its first frame while the playhead moves ("Automate Transport" in the block's Footage - Position);
  set it to `True` and the video follows the playhead from the start of the block. The block length read back is the
  media's length, not the one written with `length.set()` (seen after cloning the timeline).
- **Activation of an Element or a track**: `obj.activation.set(False)` / `.set(True)`. The value is read as a
  **boolean**: `set(2)` (the "inactive" value) or `set(3)` switches it ON. Read back, `ActivationState` is 0 = active,
  1 = activationRequested (will be active with its parent, e.g. layers of an inactive scene), 2 = inactive. A layer
  switched off this way stays off when its parent compo is activated by a block; a parameter track whose keys were
  cleared can be switched off the same way. **Pitfall (22/12/2026)**: reading `activation.get() != 0` as "switched off"
  takes every layer of an inactive scene (value 1) for an element whose own eye is off; only 2 is the element's own eye
  off. An editor that mirrored that reading kept greying a node it had just switched on.
- **Loading of an Element** (the Load / Unload of SMODE's menus): `obj.loading`, an `ActivationState` like `activation`,
  `set(False)` unloads (0 → 2 on read), `set(True)` loads again. The eye alone keeps the element on the GPU and its Script
  running: to free a tool or a plugin Script, close the eye AND unload; to switch it back on, load first, then open the eye.
  Verified on a `PythonScriptTool` of `project.tools` (16/11/2026). `del tools[i]` is refused on an Oil vector: `tools.removeAt(i)`.
- `scene.clone()` (any Element subtree) gives new UUIDs and remaps the timeline's weak pointers to the copies: in
  the detached clone `WeakPointer.get()` returns `None`, once inserted they resolve to the clone's own elements
  (blocks, fades and keys come along).
- A Scene made with `Oil.createObject("Scene")` has **no** `mainAnimation` (`None`): set a
  `TimelineCue` before inserting it.
- **Looping a timeline**: `tc.parameters.looping.set(True)` (`CuePlayParameters`: also `playMode`, `speed`, `in`/`out`).
- **Cyclic animation (walk cycle, R15, 30/10/2026)**: a `KeyframeFunction` has no repeat/cycle option (only `keyframes` and
  its buffer). Key ONE cycle in its own `TimelineCue` (`transport.length` = cycle length, `parameters.looping` = True) put in
  an `AnimationBank` (`bank.animations.append(cue)`, the bank in the `tools` of a layer/group/compo), then
  `tc.createBlock(cue)` on the main timeline (`createBlock` also takes a cue, not only layers): block `length` = the whole
  timeline, `block.footage.position.automateTransport.set(True)` and `.looping.set(True)`. The cue replays on the main
  timeline's clock (deterministic, loops with it). `cue.createKeyframe(...)` works on such a cue like on the main timeline.
  Applying the clone fix above afterwards keeps the block working.
- Before giving a key different input/output interpolators, `kf.linkInterpolators.set(False)`.
- **Interpolators, exact curves (measured frame by frame, R15, 30/10/2026)**: only `Linear`, `Ease`, `Smooth` and `Step`
  `KeyframeInterpolator` exist (no Bezier/tangent handles). With u = 0..1 across a segment:
  Ease out + Ease in = `(1 - cos(pi*u)) / 2`; Ease out + Linear in = `1 - cos(pi*u/2)`; Linear out + Ease in = `sin(pi*u/2)`.
  **Smooth = uniform Catmull-Rom per segment**: Hermite with tangents (per unit of u) `(p[i+1] - p[i-1]) / 2`, the same
  value used in both segments around a key, so the **speed is continuous only when keys are evenly spaced** (uneven
  spacing = speed jump at the key). First/last key: one-sided tangent `p1 - p0` / `pn - pn-1`, which ignores what comes
  next: a looping cycle keyed from 0 to its length gets a speed jump at every loop.
  Seamless smooth loop: key the cycle on an even grid with **one extra key on each side** (cycle from OFF to OFF + length,
  cue length = length + 2 * OFF), and loop only the cycle with the block's `footage.position` `in` / `out`
  (`Option(Seconds)`: `getVariableByName("in").enabled.set(True)`, `.value.set(OFF)`, same for `out`) + `looping`. Checked:
  the cue loops inside [in, out]. `KeyframeFunction.bufferData` stays empty (not a sampled curve).
- After `compo.getVariableByName("mainAnimation").set(clone)`, `transport.play.trig()` **in the same bridge call** does not
  start the new timeline: play it in a later call.

## Modifiers, generators and masks (overview)

Usage findings (R13-R15), classes seen while building scripts:
- **Post-processing effects of a Compo** (`PixelateTextureModifier`, `FeedbackTextureModifier`...):
  are added to `compo.modifiers` (Compo level), not to `renderer.effects`. A sibling layer placed
  outside the Compo does not receive these effects.
- **Gradient mask**: an inner Compo containing a shape serves as `TextureLayerTextureMask.generator`
  on a `MaskTextureModifier` applied to a `GradientTextureGenerator`; multicolour gradient through
  `QuadritoneColorFunction` (4 colours + 2 intermediate positions).
- **Point-by-point shape**: `PathShapeGenerator.path.points`, each `Path2dControlPoint` has
  `position.x/.y`. Three points at the same X (fixed bottom / oscillating / fixed bottom) give bars
  with flat transitions; alternating fixed/oscillating gives rounded peaks. A point can be the
  target (`ParameterLinkTarget.target.set(cp.position.y)`) of an audio Link.
- **Proportionality**: `ParameterLinkSource` + `MultiplyLinkModifier` (factor per target) links a
  single `Parameter` to N targets at different scales (see also `FunctionLinkModifier` above).
- `TestPatternTextureGenerator`: each component (`grid`, `horizontalBar`, `verticalBar`,
  `diagonals`, `corners`, `cornerCircles`, `centeredCircles`, `edges`, `logo`,
  `coloredCheckerBoard`, `resolutionText`, `tileLabels`, `labelText`; `labelText` and `tileLabels`
  are two distinct components) has its `.enabled`, all active by default depending on the preset:
  to show only one, explicitly disable all the others. The generator also has its own
  `.background` (colour with alpha).
- `UpscaleTextureModifier` (native): `algorithm` 0 = SimpleUpscale, 1 = SuperRes (2 and more
  invalid), `upscaleFactor`, `outputResolution`, `enhence` (sharpness), `intensity`, `strong`,
  `withoutMaxine`. In SimpleUpscale it is **not** AI (nor Maxine): a plain enlargement plus a
  little sharpening, almost no performance cost.
- `StreamDiffusionTextureModifier` (SmodeTech StreamDiffusion-R15 package): `mode` and
  `acceleration` (enum `StreamDiffusionAcceleration`: 0 = none, 1 = torchCompile, 2 = tensorRT)
  are **locked in the UI** as soon as the process is connected, but remain modifiable through
  `.set()` by script and trigger a pipeline reload (`isStreamRecreating = 1`). `modelName` accepts
  a Hugging Face identifier absent from the presets (e.g. `IDKiro/sdxs-512-0.9`). A crashed Python
  process does not restart (`execute.trig()`, `activation` toggle, `resetEvent`: no effect): the
  modifier has to be deleted and recreated. Find it by **name** (recursive search) because its
  index moves when other modifiers are added. Ready-made Script:
  [smode-streamdiff-ctrl](https://github.com/gyomh/smode-streamdiff-ctrl).

## 2D layer placement, masks and exposure (R15, 18-20/10/2026)

Measured while rebuilding pre-rendered clips from their source images (`TextureLayer` in a `Compo`):
- **Stacking**: `compo.layers[0]` is the **bottom** layer (drawn first), the last one is on top.
- **Reordering image layers without `removeAt`** (30/10/2026): swap their files,
  `layer.generator.file.path.set("<Media Directory name>/<folder>/<file>.png")` (same form as `file.path.get()`); no
  object is destroyed. Timeline tracks belong to the layer object, not to the file: apply the keys and blocks again
  after a swap. Adding a layer to a compo: `new = layer.clone()`, configure it, `compo.layers.insert(i, new)` (no
  problem seen, in a scene that was not active).
- `Parametric2dPlacement.position` (`Canvas2dPosition`): fractions of the compo, **y down** (0 = top), the
  anchor (default centre) is placed there. `rotation` (`Angle`) is set in **radians**
  (`rotation.set(10)` = 572.958°), **positive = clockwise** on screen.
- `ScaleFactorPlacement2dScale`: **100 % = the texture's own pixels** (a 2224 px wide image in a 3840 px compo
  covers 0.579 of it). `scaleFactor` is `linked` by default: `linked.set(False)` before setting `width` and
  `height` apart. Another scale mode: `placement.getVariableByName("scale").set(Oil.createObject(
  "SizePlacement2dScale"))`, `size` (`Canvas2dSize`) in fractions of the compo.
- A Parametric placement scales THEN rotates: an image rotated then squashed (a tilted disc) cannot be made with
  it. `Perspective2dPlacement` places the texture by its **4 corners**: `position` is a `Quadrilateral` with `a`,
  `b`, `c`, `d` (top-left, top-right, bottom-right, bottom-left, `Canvas2dPosition` fractions) — any affine or
  perspective placement. Swap it in with `renderer.getVariableByName("placement").set(Oil.createObject(
  "Perspective2dPlacement"))`. (Or nest: rotate inside a square sub-compo, squash the sub-compo layer.)
- `placement.previousMatrix` (`Matrix4d`, row vectors, compo fractions) = the matrix of the last frame
  rendered: the real size and position on screen, once the layer has been drawn.
- `Compo.background` (`HsvColor`, `00000000` by default): `background.alpha.set(1.0)` for an opaque black
  background (like a video).
- `GroupTextureRenderer.renderers`: one texture drawn several times, each `SingleTextureRenderer` with its own
  placement, blend and opacity (each can have its own timeline block).
- **Mask in the image's own space**: `MaskTextureModifier` in `generator.modifiers` (image generator or Compo),
  `masks` = `OwnedVector(TextureMask)`: `ShapeTextureMask` (`shape` = `RectangleShapeGenerator` or
  `CircleShapeGenerator`, each with its own `placement` in fractions of the image, `feather`, `inverse`,
  `blendingMode`) or `GradientTextureMask`. Build it complete before appending it; its placement can be keyed
  (a window that follows a moving image).
- `ExposureTextureModifier` (`exposure` in stops, `offset`, `gamma`, `intensity`) in `generator.modifiers`: keying
  `exposure` -8 ↔ 0 along a block fade gives a nicer fade than opacity alone.
- 16-bit PNG files load fine in `ImageFileTextureGenerator`.

## 2D shapes and groups: ShapeLayer, GroupLayer, 2D rigs (R15, 30/10/2026)

Found while building a side-view walking character out of rectangles and circles:
- **`ShapeLayer`** = `generator` (`OwnedPointer(ShapeGenerator)`, null until assigned) + `renderer` (`DefaultShapeRenderer`:
  `fill` / `stroke` with `.enabled` + `.color` `HsvColor`, `stroke.thickness`, `opacity`, `blendingMode`, `placement`).
  Generators: `RectangleShapeGenerator`, `CircleShapeGenerator` (`RoundedRectangle...`, `Ellipse...`, `Polygon...` do not
  exist). Size and position of the shape = **`generator.placement`** (`Parametric2dPlacement` with a `SizePlacement2dScale`):
  `scale.size.width/height` are fractions of the compo's width/height (`linked.set(False)` first), so a circle with
  `width != height` in pixels is an ellipse. `edgeLength` goes from 0 to 2000 on insertion.
  **The size is reset to 500 px a frame or two after insertion**, even when set before the append, and re-applying it in the
  same bridge call is not enough: re-apply it in a **later** call (see "Known UI bugs").
- **`GroupLayer`** (no `Group2dLayer`) = the 2D group: `layers`, `tools`, `placement` (`Parametric2dPlacement`, scale
  `ScaleFactorPlacement2dScale`). Its children keep coordinates in fractions of the compo. Rotation turns around the
  **anchor**: with `anchor = position = (jx, jy)` the group renders unchanged and `rotation` turns it around the point
  (jx, jy), with no distortion from the compo's aspect ratio. Nested groups give forward kinematics (hip > knee > ankle):
  build every part in its rest pose and put each joint's pivot on its group.
- A translated group still draws children placed **outside** the 0-1 frame (no clipping): a group holding several copies
  of a decor tile, moved by exactly a whole number of tiles, scrolls in a seamless loop.
- `compo.layers[0]` is the bottom layer, and the same inside a `GroupLayer`.
- A solid layer = `TextureLayer` + `UniformTextureGenerator` (fills the compo). Sized rectangle: on `renderer.placement`,
  `getVariableByName("scale").set(Oil.createObject("SizePlacement2dScale"))`, then `scale.size` in compo fractions
  (`linked` False first) and `position`; not reset after insertion, unlike shapes. Rotated, its edges look like a shape's.
- `GroupShapeGenerator` (`shapes` vector, each sub-shape with its own `placement`) also gets its sub-shapes reset to
  500 px after insertion. `edgeLength` is recomputed by the engine (a written value is overwritten a few frames later).

### Render cost (R15, 30/10/2026, RTX 4090 Laptop, compo 1920x1080 at 60 fps)

Measured by toggling layers while the timeline plays (`engine.status.frame.rate.toString()` = `"35.09 ms / 28.5"`,
`frame.deltaTime` = frames skipped per render): **each shape costs ~0.14 ms whatever its size**, also when it is a
sub-shape of a `GroupShapeGenerator` (merging does not help) or drawn in a small sub-compo; a solid layer costs
~0.03-0.07 ms; a `GroupLayer` almost nothing. With 160 shapes the frame went to 35 ms (30 fps, choppy playback).
- When nothing is animated (timeline paused) nothing is re-rendered: 60 fps whatever the content. While playing, a static
  sub-compo is still rendered every frame; a `FreezeTextureModifier` on it does not stop that. `Compo.baker`
  (`CompoBaker`, `SceneBaker`) is not a texture cache.
- Fix that worked (160 shapes -> 30 shapes + 30 solids, 35 ms -> 16.7 ms): rectangles as solid layers, and every
  repeated motif drawn ONCE in a tile `Compo` (custom resolution = tile size) shown N times by a
  `GroupTextureRenderer` on its `TextureLayer` (`renderers.append(SingleTextureRenderer)`, each with its own
  `placement`; default scale = 100 % of the texture's pixels). Shapes crossing a tile edge are repeated on the other
  side (shift of one tile) so the copies join.

## CRT screen look: bloom, barrel warp, scanlines, vignette (R15, 31/10/2026)

Built for a fake-OS animation (see `os_anim_crt.py` pattern), all on `compo.modifiers` / top layers:
- **Bloom is a style of the blur**, not a class: `BlurV8TextureModifier` with `style.blendingModeWithInput.set(12)`
  (linearDodge), `style.luminosityThreshold` (0.30), `style.outputLuminosity` (1.4 = 140 %), `radius` 16. The blur has
  no `blendingMode` of its own; `style` (`BlurStyleParameters`) also holds `aggregator`, `invertBlendingOrder`,
  `maskInterpretation`.
- **Depth of Field (R15, 22/11/2026)**: the one of SMODE's menus is `DepthOfFieldV8TextureModifier` (the older
  `DepthOfFieldTextureModifier` is filed in the "Legacy" presets). Same `quality` / `style` as the blur, plus
  `visualizeLayers`, `depthMap` (`WeakPointer(TextureGenerator)`) and **`cocFunction`** (`LensCocFunction`, the panel's
  "Coc Function · Lens DoF"): `focusDistance` (`Option(PositiveMeters)`: `.enabled` False by default, `.value` 5 m; off, the
  panel shows a computed distance), `clippingDistances` (`ClippingDistanceInterval`: `begin` 0.1, `end` 100, `automatic`
  True, plus `center` / `size` / `invertible`), `focalLength` (mm, 20), `fNumber` (2), `aperture` (mm, 10), `imageDistance`
  (mm), `sensorDensity` (px/mm, 100), `maximum` (px, 20), `coeff`. A path such as `m.cocFunction.focalLength.set(35.0)` works.
- `style.aggregator` is an **owned object whose class is the choice** (`OwnedPointer(ColorAggregator)`): `AverageColorAggregator`
  (default), `MaximumColorAggregator`, `MinimumColorAggregator`; change it by assigning a new object
  (`m.style.aggregator = Oil.createObject("MaximumColorAggregator")`).
- `quality.downSampling` is `Option(DownSamplingFactors)`: `.enabled`, `.value.width` / `.value.height` (`DownSamplingFactor`,
  an index: 0 `one`, 1 `oneOverTwo`, 2 `oneOverFour`... 6 `oneOverSixtyFour`; the panel shows 1 for `one`) and `.value.link`.
  `quality.budget.lookups` is the panel's Budget; `perfectBudget` the "(Perfect: n)" next to it.
- **Barrel / pincushion distortion = `WarpTextureModifier`** (mesh warp, `points` = `OwnedVector(Warp2dPoint)`, each with
  `position` and `delta`, both `Canvas2dPosition` in compo fractions; `precision.x/.y` = subdivisions, `editSource`,
  `perspectiveMapping`, `filtering`). A new Warp starts with the 4 corner points. **Do `points.clear()` first and append
  the grid ROW BY ROW** (leaving the 4 default corners at the head of the vector tears the mesh). 9x9 points with
  `delta = (0.5*u*K*r2, 0.5*v*K*r2)`, `u,v` in [-1, 1], `r2 = u*u + v*v`: **K < 0 = barrel** (edges pulled in, black
  corners), K > 0 = pincushion; K = -0.05 reads as a CRT. Set `editSource.set(False)`; after `modifiers.append(w)` a
  toggle `w.activation.set(False)` then `set(True)` was needed before it rendered. Put it LAST so it bends the bloom and
  the overlays too.
- **Scanlines**: `CheckerBoardTextureGenerator` with `size.linked = False`, `size.width = 4000` (one column), `size.height = 3`,
  `evenColor` alpha 0, `oddColor` black alpha 0.35, on a top `TextureLayer`.
- **Vignette**: `GradientTextureGenerator` (`type` `Circular2dGradient`, `gradient` `BitoneColorFunction`): `beginColor`
  alpha 0 -> `endColor` black alpha 0.95; the circle is `position` (`Ellipse`: `center`, `size` in **pixels**, `rotation`),
  2600 x 1600 on a 1920 x 1080 compo (`size.linked = False` first). `renderer.blendingMode` of a `TextureLayer`: set it
  by index, see "Blending modes" below (17/11/2026; an earlier note here said it could not be driven).
- **`clear()` on a built scene crashes Smode** (31/10/2026, twice): `comp.layers.clear()` + `comp.modifiers.clear()` on a
  Compo holding 100+ layers and a Warp. Rebuild from an empty Compo instead. **Emptying a standalone Compo document (no Scenes to drop) works with `removeAt`, one element at a time** (R15, 31/10/2026, 13 nested layers + Warp + Bloom + a script, no crash): `tools.removeAt(i)` for the script, `modifiers.removeAt(0)` twice, then `layers.removeAt(names.index(name))` from the top down; the timeline tracks of the removed layers disappear by themselves (0 left). **A script that caches layers in `globals()` must key its cache on the script object itself** (`c_ is script`), not on the Compo: after emptying and rebuilding in the same document the Compo is the same Python object, so the cache kept 148 stale (destroyed) layers.

## Timeline-first animation: sub-Compos as animatable "windows" (R15, 31/10/2026)

Built for a 30 s fake-OS animation where every move must be a key the user can edit (no script-driven motion):
- **`GroupLayer` has no opacity** (only `placement`, `layers`, `tools`, `worldMatrix`). To fade/move/scale a set of layers
  with keys, put them in a sub-`Compo` (custom 1920x1080 `rasterizer.resolution`, `preset.set(40)`) shown by a
  `TextureLayer` (`generator = subCompo`): `renderer.opacity`, `renderer.placement.position/anchor`,
  `scale.scaleFactor.width/height` are all keyable. Sub-Compos nested in a Compo **document** render without any target.
  Windows = a wrapper per window; scale about the window centre by setting `anchor` = `position` = centre (fractions of the
  texture = of the compo) and `scale.scaleFactor.linked = False`, then key width then height ("line opens, then window").
- **Keys by `tc.createKeyframe(param, seconds, False)`** work on parameters of layers nested in sub-Compos
  (`tc` = the document's `mainAnimation`), on `TextureLayer.renderer.opacity`, `placement.position.x/.y`,
  `scale.scaleFactor.width/.height`, `scale.size.width` of a solid layer, and on the **declared parameters of a
  PythonScriptTool** (`tool.dynamicVariables[i]`, declaration order, `Oil.Percentage`). 586 keys / 35 tracks created in one call.
  `Step` (default) interpolators make jitter/blink; `Linear`/`Ease` via `kf.linkInterpolators.set(False)` +
  `getVariableByName("inputInterpolator"/"outputInterpolator").set(Oil.createObject("EaseKeyframeInterpolator"))`.
  A step track holds its FIRST key's value before it: add a key at t = 0 with the rest value.
- **Text cannot be keyed** (strings). Pattern: the script declares `Progress` parameters (0..1), keyed on the timeline
  (two keys per typed line: start and end time, value = typed characters / total); the script only does
  `text[:int(progress * len(text))]`. Typing speed/pauses are then edited as keys. Keep ambient motion (bars, gauges, clock)
  in the script only if it is not something the user must retime.
- Keys are evaluated **only while the timeline plays** (or when the playhead is moved in the UI): to check a frame from the
  bridge, `transport.position.set(t - 0.25)`, `play.trig()`, wait ~250 ms, grab the screen, `pause.trig()` (real position
  read back; +-0.4 s). Apply the clone fix (`mainAnimation.set(mainAnimation.clone())`) in a later call.
- **Compo blocks on the timeline = the organisation rule** (31/10/2026): give each top-level object its own block (`tc.createBlock(layer)` -> `(track, block)`; `block.autoLength.set(False)`, `block.position.set(s)`, `block.length.set(s)`) covering only the time it is needed: the layer is displayed only inside its block, and the timeline reads like a file tree (13 tracks for the fake-OS compo). Skip layers that already have a track (`for k, tr in tc.elementTracks.items(): k.get()`), as the user may have placed blocks by hand; then apply the clone fix in a later call (all 13 tracks and 35 parameter tracks survived). **Any animated element gets its block, nested ones included**: `tc.createBlock(layer)` accepts a layer deep in sub-Compos (e.g. `Boot Logo/Progress Bar/Bar Fill`, `Desktop/Icon Network/Highlight`, `Window Terminal/Content`); 20 element tracks in the fake-OS compo, the block spanning the element's keys. Several nested layers can share a label (3 `Highlight`): identify tracks by the layer object, not the label.
- Parameters of a script can be read by `getattr(script, name)` (returns a `Percentage`, `.get()`).

## Project organisation: "folders" in the tree and the timeline (R15, 31/10/2026)

Convention used for the fake-OS compo (and the rule to follow for any Smode project built by script). A sub-`Compo` shown by a
`TextureLayer` is the "folder" of the Elements tree; a leaf layer is a "file". `layer.label` and the sub-Compo's `label` carry the same
readable title-case name (`Icon Network`, never `IC1_G3`).
- **One object = one folder**: an icon, a gauge, a progress bar, a window frame each get their own sub-Compo, containing only their own
  leaves with generic readable names (`Border`, `Background`, `Highlight`, `Glyph 1..n`, `Label`, `Track`, `Fill`...).
- **Tree of the fake-OS compo** (13 top-level entries):
  ```
  Boot Log                         Window Terminal / Window Network / Window System
  Boot Logo                          |- Frame    (Border, Background, Title Bar)
    `- Progress Bar (Border,          `- Content  (Title Text + Terminal Text | Traffic Label, Traffic Bars [Bar 1..24,
       Background, Fill)                          Baseline], Hosts Text | Gauge CPU/Memory/Link [Track, Fill, Gauge Name],
  Desktop                                        Info Text)
    |- Grid (Vertical/Horizontal Line n)
    |- Scan Line
    |- Top Bar (Background, Line, Left Text, Clock)
    `- Icon Terminal / Network / System / Archive (Border, Background, Highlight, Glyph n, Label)
  Cursor (Crosshair Horizontal/Vertical, Cursor Point) | Alert Denied / Granted (Band + text) | Glitch Bars
  Fade To Black | CRT Scanlines | CRT Vignette
  ```
  Order = Elements-panel order = draw order (first = bottom). Modifiers (`Bloom`, `CRT Curvature`) and the script sit beside the layers.
- **Timeline mirrors the tree**: one block per top-level folder, plus one block for every nested element that carries keys
  (`Bar Fill`, the 3 `Highlight`, the 3 `Content`): 20 element tracks, each block spanning the period where the element is needed (see the
  block rule above). `tc.elementTracks` is a flat `Map` keyed by layer: the nesting is NOT stored there, only in the Compo tree, so
  identify a track by its layer object (`k.get()`) or by the full path `Window Terminal/Content`, never by the label alone.
- **Script lookups by path, not by code**: register every layer under its full path and its last two names (`"Icon Network/Glyph 1"`,
  `"Content/Terminal Text"`) while walking `compo.layers` -> `layer.generator.layers` for sub-Compos; build-side helper
  `at("Desktop/Icon Network/Highlight")` descends the same way.
- **Verified in the UI (31/10/2026): the Timeline panel shows the tree, collapsible.** Nested blocks are listed under their parent
  (`Desktop` > 3 `Highlight`; `Window Network` > `Content`), a block expands to the element's sub-elements, and each keyed parameter
  (`Opacity`, `Position -> X/Y`, `Scale -> Scale Factor`...) is a row **under the element it animates**, with its keys as diamonds in
  the lane. Hovering a row gives the full path (`Simulation OS Timeline -> Desktop -> Icon System -> Highlight`), which is how to tell
  apart layers that share a label. So the tree convention above carries over to the timeline for free: a well-named folder
  structure is a well-organised timeline. (The `elementTracks` `Map` itself stays flat; the nesting is rebuilt by the panel from the Compo tree.)

## Old TV in Smode: FBX import, emissive screen, simulated screen light (R15, 31/10/2026)

Built from a Blender FBX (`Apply Transform`, `FBX_SCALE_ALL`: metres, Y up) for a Compo document ("Old TV retro").
- **`subGeometryToUse` addresses a node by its PATH**: `"Old TV Root/TV Body"`, not `"TV Body"` (a bare node name leaves the
  generator in `error: could not retrieve the file information (have you deleted your file?)` although the file is found and
  `Scene3dFile.meshes` / `.vertices` read right). An empty value is shown as `<ALL>` (the whole file). The valid choices are not
  listed by the API (`StringWithChoices` has only `get` / `set`); `Scene3dFile.importAsGroup3dLayer` needs two arguments
  (`group3dImporterClass`, `targetParent`) we could not guess. The `Scene3dFile` of a node with a parent Empty needs the parent in the path.
- **`importAsGroup3dLayer` cannot be called from Python (17/11/2026)**: the method is an Oil object with the variables `self`
  (ObjectAddress), `group3dImporterClass` (**ClassObject**) and `targetParent` (ObjectAddress). The importer classes (strings of
  the DLLs) are `GeometryLayerGroup3dLayerImporter` (GeometryLayers.dll, the "Import as 3D group" of the UI) and
  `StageGroup3dLayerImporter` (Pipeline.dll). A ClassObject cannot be made: a string, an importer instance
  (`Oil.createObject("GeometryLayerGroup3dLayerImporter")` works) or its Python type are refused ("expected ClassObject");
  `Oil.createObject("ClassObject")` gives an empty one with no variable; `Oil.getObject(space, uid)` finds objects by id, not
  classes. Build the group yourself instead (next point).
- **What "Import as 3D group" builds** (FBX from Blender, checked on 14 pieces): a `Group3dLayer` named after the file; in its
  `tools` a `MaterialBank` (empty label) with one `PBRSurfaceGeometryRenderer` per FBX material, named as in the file; per FBX
  node with children a `Group3dLayer` of its name holding a `NullLayer` "Null" (for an Empty) then its children; per mesh node a
  `GeometryLayer` (label = node name) with a `Scene3dFileGeometryGenerator` (same `file.path`, `subGeometryToUse` = node path)
  and a `ReferenceGeometryLayerUser` renderer pointing at the bank material (`referencer.address.location` internalDirect,
  `directPointer`). Each layer's `placement` = the node's `Lcl Translation` (metres: FBX value x `UnitScaleFactor` / 100),
  `Lcl Rotation` (degrees, same X/Y/Z order) and `Lcl Scaling`; the piece's generator has **`useLocalPlacement` True** (the
  piece in its own space, the layer places it; False, the default of a script-made loader, is for a whole-file object). The
  file's unit is a scale of the whole scene: apply `UnitScaleFactor` / 100 to the ROOT nodes only (position and scale). Blender's
  default export writes centimetres with the root at scale 100 and -90 deg on X: root scale 100 x 0.01 = 1, children as they are.
  Checked on a 4-level Blender rig (a mesh with mesh children, non-uniform scales): the world matrices built this way equal
  Blender's `matrix_world` turned Y up ((x, y, z) -> (x, z, -y)) to 1e-7, and the size on screen is the one of a plain
  whole-file import of the same file (SMODE does not convert the vertices of a centimetre FBX: the piece is in its raw
  units, the root's scale x unit gives metres). The same tree built by script with these classes is identical.
- **SMODE's Euler angles = FBX XYZ** (`EulerAngles`, default order): R = Rz . Ry . Rx (column vectors). `layer.worldMatrix` reads
  as 4 rows `x y z w` (each `.x .y .z .w`), row vectors, translation in the `w` row; it stays identity on an element that is not
  computed (a Compo with its eye closed).
  Its materials: albedo = `TextureLayer3dColorizer` on the DiffuseColor texture, else `Uniform3dColorizer` with DiffuseColor;
  emissive = EmissiveColor as is (EmissiveFactor ignored); roughness and metallic 0 (the roughness / metallic textures Blender
  puts on ShininessExponent / ReflectionFactor are not used).
- **A binary FBX is easy to read in Python** (no library): header `Kaydara FBX Binary  \0`, version at byte 23 (>= 7500:
  64-bit record headers); a record = end offset, property count, property bytes, name, typed properties (`Y C I F D L`; arrays
  `f d l i b` with a 12-byte header; strings `S R`). `Objects` (Model: name `"<name>\0\x01Model"`, type "Mesh" / "Null",
  `Properties70` P records), `Connections` (`C "OO" child parent`, `C "OP" texture material "DiffuseColor"`), `GlobalSettings`
  (UpAxis, UnitScaleFactor). Texture files: `RelativeFilename` next to the FBX, else the bare file name next to it.
- **Media Directory path** works for FBX and images: `"Smode Files/Old TV retro/old_tv_v02_textured.fbx"` (copy the files into a
  sub-folder of the Media Directory, folder list in `%APPDATA%\Smode Compose\configurations\Data_15_9.configuration`); `reload.trig()`
  after a fresh copy. Portable, unlike an absolute `G:\...` path.
- **A path can also come back WITHOUT the Media Directory name**: an absolute path given to an FBX loader and an image map
  was read back after saving the project as `"Old TV retro/old_tv_v02_textured.fbx"` (the file is in
  `<Smode Files>\Old TV retro\`). To find the file on disk from `file.path.get()`, try `<name>/rest` against the Media
  Directory names, then the whole path inside each Media Directory folder; or ask SMODE: `ref.file.get().nativeFile.get()`
  gives the absolute path. A third form: a file inside the project's own folder comes back relative to that folder
  (`"Textures/x.png"` for `<project folder>\Textures\x.png`): try the project's folder first.
- **Emptying a 3D file path does not unload it**: `Scene3dFileGeometryGenerator.file.path.set("")` leaves the geometry already
  loaded on screen. Give the layer a new, empty loader (`layer.generator = Oil.createObject("Scene3dFileGeometryGenerator")`).
- **No PBR when only the albedo matters**: a plain `SurfaceGeometryRenderer` with the Diffuse component only (`components.removeAt(1)`
  drops the Specular one). **Emissive-only surface** = that material with `autoIlluminate.set(1.0)` (it is a PERCENTAGE: 1.0 = fully
  self-lit, the surface ignores the lights). `PBRSurfaceGeometryRenderer` has `albedo` / `roughness` / `metallic` / `emissive` / `normal`
  / `occlusion` as `OwnedPointer(Colorizer3d)` (`Uniform3dColorizer`, `Gradient3dColorizer`, `Texture3dColorizer`) but
  `Texture3dColorizer.texture` takes a volumetric `Texture3d` (default `CheckerBoard3dTexture`): **no UV image colorizer was found**,
  so image PBR maps cannot be wired by script this way.
- **Which faces of a mesh a material draws**: `side` (an `Enumeration`, `SurfaceSide`) on `SurfaceGeometryRenderer` AND on
  `PBRSurfaceGeometryRenderer`: `set(0)` = front (default), `set(1)` = back, `set(2)` = both (`str()` gives `front` / `back` / `both`,
  `set(3)` gives nothing). Read and written the same on a `MaterialBank` material and on an object's own renderer (24/12/2026).
- **Sharing an animated compo**: a `ReferenceTextureGenerator` pointed straight at a compo (`location` 1 + `directPointer`) renders a
  FROZEN frame (the one of its creation) and ignores the timeline. Use `SharedElement(Compo)` (tool of the compo, `content` set to the
  compo or a clone) and references with `address.location` 0, `address.elementPointer.set(se.getVariableByName("content"))`,
  `referencer.shared` True: the status says "Parameters are shared across all shared references" (expected). The compo is
  then evaluated once, driven by the main-timeline block of the layer that references it, and the layer, a material map and a light map
  all show the same animation. After changing a material, `layer.renderer.referencer.reloadInstance.trig()` on the geometry layer.
- **Hiding a driver layer**: a layer whose block must drive a shared compo cannot be hidden by `activation.set(False)` or
  `renderer.opacity.set(0)` (the block re-activates it / resets it); park it off-screen with `renderer.placement.position.x.set(6.0)`.
- **Emissive textures do not light the scene in Smode**: simulate the glow with a `PointLight` placed just in front of the glass and
  `directionalMap = EquirectangularDirectionalMapGenerator` (`generator` = a compo of 2048 x 1024 = 360 x 180 deg, `orientation`
  `EulerAngles`) in which the texture sits in a cone (170 deg wide, 4:3, plus a dim ochre base colour of the map background so the
  parts at grazing angles still glow). `orientation.y = pi` points the map forward (+Z, the TV faces +Z in Smode after the Blender
  conversion). `attenuation.interval` defaults to (5 m, 10 m): no falloff nearby. A glow barely lights a surface coplanar with the
  glass (grazing angle): the knobs, grille and antenna catch it, the cabinet front hardly does; intensity 8 on a mostly dark UI texture.
- Other class names found: `PointLight.directionalMap` types `UniformDirectionalMapGenerator`, `EquirectangularDirectionalMapGenerator`
  (`generator`, `orientation`, `mirror`, `cylindricalDistort`, `topSmoothing`, `bottomSmoothing`), `ReferenceDirectionalMapGenerator`.
- A Compo document that becomes a "project" by saving under a new name keeps being a **Compo** for the bridge (`script.project` does not
  exist): `engine.content.customContent.get()` is the open document (`is script.parentElement` is True).

## Particles (R15, 31/10/2026)

- **`.compo` files use "Node" where the Python API says "Geometry"**: `ParticlesNodeGenerator` = `ParticlesGeometryGenerator`,
  `SpritePointsNodeRenderer` = `SpritePointsGeometryRenderer`, `PointAttributesNodeModifier` = `PointAttributesGeometryModifier`,
  `AgeVertexMask` = `AgeGeometryMask`. `createObject` fails on the file names. Other classes keep their name: `GravityField`,
  `TurbulenceField`, `AttractorField`, `VortexField`, `EventParticleRule`, `PlanePositionSampler`, `LinePositionSampler`,
  `PointPositionSampler`, `RandomDirectionSampler`. The official examples are plain text in
  `<Smode>\packs\Features\Particles\*.compo` (field, rule, sprite, collision, colorize examples): the fastest way to learn a setup.
- Structure: `GeometryLayer` with `generator = ParticlesGeometryGenerator` and `renderer = SpritePointsGeometryRenderer` (direct
  assignment). Generator: `emissionParameters` (`rate`, `lifeTime`, `speed`, `initialCount`, `preSimulationQuality`, `maximumCount`,
  `particlesCount` = live count, read only), `fixedUpdateRate` (`.enabled`, `.value`; the examples enable it at 60), `positions`
  (a sampler), `fields` and `rules` (OwnedVectors), `modifiers`. Renderer: `maps[0]` is already an `ImageFileTextureGenerator`
  (`.file.path.set("Standard Pack/Texture/Particle/Dot White b.png")`), `size.objectSpaceSize.width/height`.
- Fade by age: `PointAttributesGeometryModifier` with `selector = AgeGeometryMask` and `opacity` = a `KeyframeFunction`
  (`.keyframes`, each with `.position` 0..1 = age and `.key` = value; clone a key and `append` to add one).
- **Colour / opacity by age, by script (R15, 15/11/2026)**: `PointAttributesGeometryModifier.color` is a
  `KeyframeFunction(Percentage, HsvColor)`, `.opacity` a `KeyframeFunction(Percentage, Percentage)`. Keys made with
  `Oil.createObject("Keyframe(Percentage, HsvColor)")` have **Step** interpolators: one colour, then a jump. Set
  `linkInterpolators = False` and `inputInterpolator` / `outputInterpolator = Oil.createObject("LinearKeyframeInterpolator")`.
  **The 3D viewer shows the particles without the opacity fades**: a gradient over the whole life with long fades shows
  only its middle (a mix of both colours) in the 2D render. Hold the birth colour until the fade-in ends, reach the end
  colour when the fade-out starts. In additive blending, thousands of overlapping particles barely show an alpha fade and
  add their colours (pink + green = beige): fade the colour to black as well.
- **Emitters and directions**: `positions` = `PointPositionSampler`, `LinePositionSampler` (`segment.begin/end`),
  `PlanePositionSampler` (`size`, `linked` first; `placement`), `SpherePositionSampler` (`sphere`, `penetration`),
  `BoxPositionSampler` (`size`). `emissionParameters.directions` = `RandomDirectionSampler`, `ParallelDirectionSampler`
  (`direction`, `spread`), `NormalDirectionSampler`, `TargetDirectionSampler` (`target`, `mode`). **`Direction3d.theta` is
  the angle from straight UP** (pi = down, as in the falling petals example), `phi` the heading: (0, 0) points up.
- Sprites of the Standard Pack: `SpritePointsGeometryRenderer.maps[0].file.path.set("Standard Pack/Texture/Particle/<name>.png")`
  (Dot White a/b/c, Circle Soft a/b/c, Blur a/b/c, Cloud, Disc, Diam a, Star1-4, Shimer 01-03, Rainbow Flare, Erable, Oak...).
  A `TurbulenceField` has its own transport (its noise moves): a script-made one needs a new `StandalonePlayer` too.
- **The generator has its own transport, a `StandalonePlayer` (`generator.transport.player`), not tied to the main timeline.** No
  block on the main timeline is needed (do not add one for a particle system). Parameters: `launchMode` restartWithActivation,
  `automateTransport` true, `looping`, `speed`, `targetLength`.
- **TRAP: the player that comes with a script-created generator never starts.** `transport.state` stays `finalized`, position 0,
  `particlesCount` 0, even after toggling `activation`, `transport.reset.trig()` or `transport.play.trig()`, while the same setup
  built in the UI runs. Fix, tested: `t = generator.transport; t.player = Oil.createObject("StandalonePlayer"); t.play.trig()`
  (state `ready` right after the assignment, `playing` on the next call: 195 particles at 1.95 s). Doing "remove standalone" and
  adding the player back in the UI also works. Check with `transport.state` / `transport.position` in a LATER call.
  From an "At Every Update" agent (14/11/2026), a `play.trig()` in the same call as the assignment was not enough: give the new
  player a few frames in the tree, then `play.trig()` (state 0 ready, 1 playing, 2 paused, 3 finalized).
- Fields: `GravityField.force`, `TurbulenceField` (`intensity`, `forceStrength`, `positionStrength`, `velocityStrength`, `noise`,
  `curlNoise`, own `transport`), `AttractorField` (`position`, `power`, `disperser`), `LorenzAttractorField` (`center`, `scale`,
  `rho`, `sigma`, `beta`, `positionStrength`), `VortexField` (`strength`, `attraction`, `attenuation`, `placement`), `FrictionField`
  (`coefficient`). All have `intensity` and `masks`.
- **Update of the player trap**: `transport.play.trig()` in the SAME call as the player assignment leaves the state at `ready`; trigger
  it in a LATER call. Moving the layer into another compo (UI) puts the player back to `ready` / count 0: same fix. Values read inside one
  call are frozen: sample over several calls.
- **Rules and groups** (confirmed by the user, 03/11/2026): an `EventParticleRule` = `condition` + `groupFilter` (`.enabled`, `.value`; the
  `[n]` shown in the UI) + `actions`. Conditions: `AgeParticleCondition` (`threshold` 0..1), `CollisionParticleCondition`
  (`collidables`), `NullParticleCondition` (always true: use it to apply an action per group). Actions: `BounceParticleAction`
  (`restitution`, `friction`, `traversalChance`), `EmitParticleAction` (`numParticles`, `lifetime`, `speed`, `directions`,
  `inheritParticleSpeed`, sub-`actions`), `ColorizeParticleAction` (`color`, an `HsvColor`), `ChangeGroupParticleAction` (UI name
  "Increase Group by"; `value`, `incremental`). **The group only changes through `ChangeGroupParticleAction`** (not implicitly), and an
  `EmitParticleAction` needs it in its own `.actions`, otherwise the emitted particles stay in the parent's group and trigger the same
  rule again (loop). One group per generation (tree, cascade); colour per group = `ColorizeParticleAction` under a `NullParticleCondition`.
- **Two families**: a particles generator layer (simple emitters: plane / line / point samplers) or an
  `EmitParticlesGeometryModifier` on any 3D object (same `emissionParameters`, `fields`, `rules`, `fixedUpdateRate`, own `transport`).
  Its `operatorMode` (`GeometryOperatorMode`, an "Advanced" parameter in the UI): 0 replace, 1 append, 2 prepend; **replace swaps the
  incoming geometry for the emitted particles** (the generator's own trace vanishes), append keeps both.
- **Emitting from several objects of a file**: one `GeometryLayer` loading the whole 3D file (`Scene3dFileGeometryGenerator`, no `subGeometryToUse`) and referenced for the emission emits from all its objects, where an imported 3D group is one layer per piece (observed on screen with a Blender FBX, 01/12/2026).
- **`GroupGeometryGenerator`** (variables read on an unattached instance, 30/11/2026): `generators` (`OwnedVector(GeometryV9Generator)`, empty at creation), `modifiers`, `merger`, `joiner`, `mergeOpacity`, `normalsBlend`, `texCoordsBlend`, `placement`, `inverse`, `distanceOffset`, `sourceElements`, `sourcePointers`. **Pitfall (same day)**: a group of 8 `ReferenceGeometryV9Generator` on imported meshes (each with Scale and Placement modifiers) followed by an `EmitParticlesGeometryModifier` on the group left SMODE compiling shaders without end, still going after the project was closed and reopened: SMODE had to be quit. Which part is the cause was not isolated.
- Limits: `rate` x `lifeTime` has to stay under `maximumCount` (1e6): a `rate` of 1e10 gave `particlesCount` 0. Renderers: `SpritePointsGeometryRenderer`,
  `SimplePointsGeometryRenderer` (`size` in px, the lightest), `ThickLinesGeometryRenderer`. `MotionLinesGeometryModifier`
  (`steps`, `limitLength`, `maximumLength`) draws the PAST PATH of each moving particle; `ConnectPointsGeometryModifier` is a proximity
  graph (every neighbour inside the distance window), not a polyline: very heavy (4 fps at rate 6000, 1 mm). For a continuous trace use enough
  particles and a sprite larger than the spacing.
- Keys added with `clone()` + `append()` on a `KeyframeFunction` ended up out of position order (0, 1, 0.5) and only the middle colour
  showed; sorting them by position fixed it (not confirmed on screen). Colour per group is more reliable.

## 3D masks and fragment effects (R15, 03/11/2026)

- `renderer.effects` can hold `GeometryMaskDiscardFragmentModifier` ("3D Discard": `invert`, `threshold`, `masks`; binary, `invert` makes a
  hole in the mask volume) and `GeometryMaskAlphaFragmentModifier` ("3D Alpha": `masks` only, multiplies the alpha by the mask value: soft).
- Masks: `BoxGeometryMask` (`size`, `placement`, `exponent`, `roudness`, `roudnessRadius`), `SphereGeometryMask`, `CylinderGeometryMask`
  (`capsulify`), `LinearGeometryMask`, `NoiseGeometryMask` (own `transport`), `FresnelGeometryMask` (`exponent` 5, `ratio` 1; uses the
  normals, poor on a very deformed mesh), `RandomGeometryMask`, `FunctionGeometryMask`, `TextureLayerGeometryMask`, `ColorGeometryMask`,
  `AgeGeometryMask`. No explicit feather: `exponent` softens the edge (0 = hard edge, confirmed by the user).
- `Displace` moves vertices along their normals (a cube's faces separate); `Transform3d` + a mask (noise) modulates the strength of the
  transform per point. Several copies of one compo: a `GroupTextureRenderer` holding N `SingleTextureRenderer` redisplays ONE compo render.

## Function cues: automatic animation without the main timeline (R15, 03/11/2026)

- UI: right-click the PARAMETER to animate: Smode creates the right `FunctionCue` (type `Meters`...) already linked, min/max in the parameter's
  unit, `launchMode` restartWithActivation (starts alone). The element menu (Animation > Footage Cue / Timeline / control cues) does not offer them.
- Script: `Oil.createObject("FunctionCue(Meters)")` (bare `FunctionCue` is abstract), `cue.function = Oil.createObject(
  "ParametricScalarFunction(Seconds, Meters)")` (`None` by default), `function.shape = LinearRampFunctionShape | NoiseFunctionShape`
  (`frequency` 10, `contrast`, `type` 0 simplex / 1 perlin), `function.parameters` (`minimum`, `maximum`, `period`, `phase`, `offset`,
  `wrapMode`, `repetitions`), `cue.parameters` (`looping`, `targetLength`, `speed`, `launchMode`), `animationBank.animations.append(cue)`,
  `cue.targets.append(ParameterLinkTarget)` with `.target.set(param)`, then `cue.transport.play.trig()` in a later call.
- **Every shape needs `phase` = 0.5** (`phase` is a `Percentage`; measured on all the shapes below, 24/11/2026, the cue's
  play head moved step by step over one `period`): then the shape plays whole over one period, as its usual curve
  (`LinearRamp` min -> max, `Sinus` min -> max -> min, `Triangle`, `Square` min then max at mid-period, the easings in-out
  from min to max). With phase 0 every shape plays **only its second half, stretched over the period**: `LinearRamp`
  starts mid-range at half slope, `Sinus` and `Triangle` go from max down to min, the easings from mid-range up. With
  phase 0.25 a `Sinus` rises over the first quarter and falls over the rest: the phase is not a plain time shift. A
  `FunctionCue(Percentage)` clamps its output to 0..1 (`Back`, `Elastic` lose what overshoots). Reading the parameters
  back proves nothing: measure the output. `wrapMode` 1 repeat = abrupt return (scope flyback).
- A linked `Parameter` does NOT forward to its own targets when a cue writes into its `.value` (the link only reacts to UI changes): link the cue
  straight to the final target. `timeline.parameterTracks` is a Map (`.items()`, no index): neutralise a track with `function.keyframes.clear()`
  + `activation.set(False)`.
- Range mapping: `RemapLinkModifier` (`inputRange`, `outputRange` = `Interval(Real)`) in `ParameterLinkTarget.modifiers` (tested: output 0.5..0.5 freezes
  the target); `FunctionLinkModifier(Percentage, Meters)` can be created with its types in brackets. A cue in the target's own unit is simpler.
- A 4 m high frame: `AffineCamera` at distance 3.4641, vertical fov 60 deg (1920x1080): 25 % from the top = +1 m.
- **What the right-click makes (read on a real project, 23/11/2026)**: an `AnimationBank` with an EMPTY `label` in Show's `tools` (the tree
  shows it as "Animations"), holding a `FunctionCue(Angle)` with an empty `label` too (the tree names it "Loop <element> <setting> → X"),
  `function` `ParametricScalarFunction(Seconds, Angle)` (`minimum` 0, `maximum` 2π in radians, `period` 3, `phase` 0.5, `wrapMode` 1),
  `cue.parameters`: `launchMode` 1, `looping` True, `targetLength` = the period, `automateTransport` True. One `ParameterLinkTarget` (empty label)
  under the cue.
- **`FunctionCue(<T>)` / `ParametricScalarFunction(Seconds, <T>)`** exist for `Angle`, `Real`, `Percentage`, `SignedPercentage`,
  `UnboundedPercentage`, `Meters`, `PositiveMeters`, `PositiveReal`, `StrictlyPositiveReal`, `Integer`, `PositiveInteger`, `Seconds`, `Boolean`
  (not for `Density`, `Opacity`, `AlphaComponent`: "unknown Oil type name"). Use the class of the target variable (`var.getOilClassName()`).
- **`function.parameters.wrapMode`** (`FunctionWrapMode`, SMODE's three): 0 clamp (once, held at the end), 1 repeat, 2 mirroredRepeat (back and
  forth). The function only sees time beyond one period if the cue lasts longer: for back and forth, `targetLength` = 2 periods.
  **`cue.parameters.playMode`** (`CuePlayMode`): 0 forward, 1 backward, 2 pingPong, 3 reversePingPong (`toString()` gives the names; it does
  not for `launchMode`).
  **What the cue's UI shows is `playMode` (+ `looping`)** (23/11/2026): a back-and-forth made by the function (`wrapMode` 2 over a
  2-period cue) does move, but the cue's control still shows a forward play, looping. For a back-and-forth that reads right in SMODE:
  `playMode` 2 (pingPong), `looping` True, `wrapMode` 1 (repeat), `targetLength` = 1 period; once: `playMode` 0, `looping` False,
  `wrapMode` 0 (clamp).
  **Changing `playMode` / `looping` / `targetLength` while it plays only applies at its next start**: `transport.reset.trig()` then
  `transport.play.trig()` in the same call restart the cue from its beginning (as cutting it and switching it on again in the UI). **Do not
  start a cue that does not play by default**: a non-looping cue that reached its end has `transport.playing` False; a `play.trig()` starts
  it again from the beginning (its timeline goes blue, then starts over); only start looping cues by default.
- **Shapes** (`Oil.createObject("<Name>FunctionShape")`): `LinearRamp`, `Sinus` (0 -> 1 -> 0), `Triangle`, `Square`, `Noise` (`frequency`,
  `contrast`, `type`, `seed`), `WhiteNoise` (`seed`), `Sigmoid` (`smoothing`), the easings `Sine`, `Quad`, `Cubic`, `Quart`, `Quint`, `Expo`,
  `Circ`, `Back`, `Elastic`, `Bounce` (each with `easeIn` / `easeOut`, both True), `SuperFormula` (`a`, `b`, `n1`..`n3`), `MidiKeyboard`.
- **Finding what animates a setting**: `linkTarget.target.get()` returns the SAME Python object as the variable read on the element
  (`t.target.get() is layer.placement.orientation.x` is True, another axis False): walk the `targets` of the cues of every `AnimationBank`
  and of the parameters of every `ParameterBank` (Show's tools, the containers' tools) and compare with `is`.


## Multiplying particle systems: shared element, Instantiate, point renderers (R15, 03/11/2026)

- **Shared element**: the particles generator can live in a `SharedElement(GeometryV9Generator)` (in `compo.tools`, `.content` = the
  generator) and the layer uses a `ReferenceGeometryV9Generator` (`.referencer`: `address`, `shared` True, `localElementSpace`,
  `reloadInstance`; its own `modifiers`). The simulation is computed once; cloning a reference works (status success; `directPointer`
  stays `None`, the location is `internalIndirect`).
- **Connect Points on a particle system kept in its own layer (R15, 22/11/2026)**: a second `GeometryLayer` whose generator is a
  `ReferenceGeometryV9Generator` aimed at the particle layer's generator slot (`location` 0, `elementPointer` =
  `layer.getVariableByName("generator")`, no shared element), with a `ConnectPointsGeometryModifier` (`operatorMode` 0 replace) in the
  reference's `modifiers` and a `ThickLinesGeometryRenderer`, draws the plexus over the particles **only with `referencer.shared` True**.
  With `shared` False the reference makes its own copy of the particle system and nothing is drawn, every status in success.
  The lines take the colours of the particles (vertex colours; the renderer's `map` colour multiplies them). The same plexus also works
  in a single layer: `EmitParticlesGeometryModifier` then `ConnectPointsGeometryModifier` (replace) in a generator's `modifiers`, the
  renderer a `GroupGeometryLayerUser` whose `renderers` hold a `ThickLinesGeometryRenderer` and a `SimplePointsGeometryRenderer`.
  `ConnectPointsGeometryModifier`: `distance` (`Interval(PositiveMeters)`, default 0..0.1), `segments`, `maximumLinesCount` (1e6),
  `generateTriangles`, `maximumTrianglesCount`, `operatorMode`, `intensity`, `masks`.
- **`InstantiateGeometryModifier`** (Operators): `generators` (OwnedVector, references allowed), `referential`, `selector` (a
  `RandomGeometryMask` picking which generator goes to which vertex), `masks`, `intensity`. **One copy per vertex of the incoming geometry**:
  `SegmentGeometryGenerator.precision` n gives n+1 vertices (precision 3 = 4 particle systems, confirmed), a `PlaneGeometryGenerator`
  `precision` (`Precision2d`, `uniform` False before `x`/`y`) gives (x+1)(y+1). `referential` (`ReferentialChoice`: 0 vertex, 1 world,
  2 camera, 3 sphericalCamera) is the ORIENTATION frame of each copy, not its position: with `vertex`, moving the last point of a segment
  rotates the frame. A new Instantiate already holds a default `BoxGeometryGenerator` in `generators`: `removeAt(0)`.
- **"No Lines Adjacency information in geometry"** (red cross on the layer): a `ThickLinesGeometryRenderer` on point geometry (particles). Use a
  `SimplePointsGeometryRenderer` (`size` in px, the lightest) or add a `MotionLinesGeometryModifier` after the Instantiate (status turned to
  success; not judged on screen). The error hid the fact that the per-vertex instancing worked.
- `DemultiplyGeometryModifier` (`instances`, `strength` in m, `differentiation`, `interval`, `noise`, own `transport`) duplicates the geometry N times,
  offset by noise: 100 copies of 10 000 points in point rendering stayed light.
- **Emission direction**: `TargetDirectionSampler` (`target`, `spread`) shoots every particle toward a point (default 0,0,0): a stream of particles
  from the layer's position toward the target. The emitter position = the layer placement (+ the sampler placement). A `TurbulenceField` has NO
  position: it fills the space (curl noise, `noise.scale` = feature size). `positionStrength` moves the particles directly (visible);
  `forceStrength` 356 with speed 10 showed nothing because the particles leave a 4 m frame in a fraction of a second. Whether
  `AttractorField.position` is local or world is not tested.
- Validated look (user: "very beautiful"): plane 4.46 x 2.4 m, precision 50 x 50 (2601 vertices), 3 references to 3 colour variants picked by
  the random selector, shared system rate 1000 / lifeTime 2 / speed 0.2 / turbulence (force 100, position 1, velocity 1) / colour and opacity by age
  / 4 rules, about 5 million points in `SimplePointsGeometryRenderer`, feedback + blur on the compo (not measured in fps).

- **Filling a shape (text) with instances: mask BEFORE the Instantiate** (validated by the user, who rebuilt it by hand). On the plane, put a
  `RandomPointsGeometryModifier` (`count`, `seed`, `masks`, `operatorMode`; the official example is "Random Points Modifier (on a Plane)") with a
  `TextureLayerGeometryMask` in ITS `masks` (`generator` = a copy of a sub-Compo holding a text layer; it accepts a `Compo`), then the
  `InstantiateGeometryModifier` after it (`modifiers.insert(0, randomPoints)`). The points land only inside the letters and each gets one
  system. Putting the same mask on the Instantiate's own `masks`, or a 2D `MaskTextureModifier` (`TextureLayerTextureMask`, `ChannelColorSelector`
  channel 1 luminance + `multiplyByAlpha`) on the compo, works but only crops the picture: long strands drown the letters. No "delete points by
  mask" modifier exists in the examples; Random Points + mask plays that role.
- Keep the strands shorter than a letter stroke (`lifeTime` ~0.5, lower turbulence `positionStrength`); a plane stood up facing the camera
  is rotated 90 deg around x. **Animating the `seed`** with a `FunctionCue(PositiveInteger)` (ramp 0..205 over 3 s, speed 0.08, looping, target =
  `randomPoints.seed.value`) re-sows the points inside the letters: the strands "grow back" (not seen by Claude, reported by the user).
- Geometry modifiers found in the official examples: Repeat, Transform3d, Displace, Colorize, ColorizeFunction, Instantiate, Scale, ScaleFunction,
  UVTransform, UVCameraMapping, Rotate, ExtrudeShape, Mirror, Opacity, SolidifyPath, EmitParticles, PositionNoise, PointAttributes, RandomPoints,
  Quantize, ColorizeTextureLayer, TransformTriangles, ConnectPoints, Group, Compute, MotionLines, Demultiply, Spherify.

## Particles: text of sand, bank links, reading errors (R15, 05/11/2026)

- **Reading a full error message**: `obj.liveStatus.toString()` is truncated (`error: Ran...`); `obj.liveStatus.success.toString()` returns the whole
  text. This is how the next point was found.
- **`TextGeometryGenerator` is an outline (spline), not a surface**: an `EmitParticlesGeometryModifier` on it fails with "Random emission is not
  implemented in geometries of type Text Spline Geometry". To emit from a word: `PlaneGeometryGenerator` -> `RandomPointsGeometryModifier` with a
  `TextureLayerGeometryMask` (`generator` = a `Compo` holding a `TextLayer`) -> `EmitParticlesGeometryModifier` (`operatorMode` replace) ->
  `PointAttributesGeometryModifier` (opacity by age). All statuses success, grains produced.
- **A `CircleGeometryGenerator` is an outline too** (22/12/2026): a `ReferenceGeometryV9Generator` on it with Scale and Placement
  modifiers then `EmitParticlesGeometryModifier` (`operatorMode` replace) gives the status `error: Random emission is not implemented
  in geometries of type Vertex Modified Geometry` (read with `liveStatus.success.toString()`): no particle is born. Same for the
  other curves (Segment, Rectangle, Star, Helix). Emission needs a surface (or a points cloud made by `RandomPoints` on one).
  Tried on a circle (22/12/2026): a `SolidifyPathGeometryModifier` before the emission succeeds but gives an `Operator Geometry`, for
  which random emission is not implemented either (same error), and a `RandomPointsGeometryModifier` after it fails with the same
  message: no chain of modifiers makes a path emit. The position samplers SMODE has are Point, Line, Plane, Sphere, Box and Cylinder
  (the examples of `packs/Features/Particles` use no other): a ring is a `CylinderPositionSampler`, not a geometry.
- A `Compo` made with `Oil.createObject("Compo")` has a **0 x 0 resolution**: set `processor.resolution.linked` False, then `width` / `height`
  (1920 x 1080) before using it as a mask source. `LocalTextGenerator`: `text` (default "SMODE"), `style.size` (px), `style.bold`,
  `style.foreground` (`HsvColor`, `red`/`green`/`blue`).
- **Sand blown away** (checked on screen): grains emitted in a burst (`rate` 50000 then 0 by a Step key at 0.6 s), `speed` 0, `lifeTime` 9 +- 1.5,
  `SimplePointsGeometryRenderer`. **A `GravityField` used as wind is a UNIFORM force: every grain leaves as one block.** The gradual break-up comes from
  a `TurbulenceField` with a small-scale noise (`noise.scale` 0.25 m, `octaves` 2, `forceStrength` 24, `positionStrength` 1.0) plus a weak wind and a
  `FrictionField`: the word crumbles from the top, then spreads into a cloud. Fields' `intensity` is keyable (Linear ramp 3 -> 5 s).
- Timeline of such a system: `createKeyframe` on `emissionParameters.rate` (Step holds the value), on each field's `intensity`; a layer block of 12 s in
  a loop restarts the emitter (`restartWithActivation`) at every turn. To replace tracks: `elementTracks.clear()` and `parameterTracks.clear()`
  FIRST, then remove the layer. Jumping inside the loop after the emission window shows an empty screen (the grains are only emitted in the first 0.6 s).
- **Bank links**: `Parameter(Trigger)` -> `manualEmit.emitNow` works (a Kick emitted 1601 particles); a reversed `RemapLinkModifier` range (begin > end)
  collapses to a single value, use begin < end with `inverse` True; the links of a new bank only apply after `parameter.applyNow.trig()`;
  a stepped palette = `FunctionLinkModifier(Percentage, Angle)` whose `KeyframeFunction(Percentage, Angle)` starts with 0 keys (create
  `Keyframe(Percentage, Angle)` objects by hand, Step by default) driving a `HueSaturationLuminanceTextureModifier.hue` placed FIRST in the compo effects.
- **Seeing the render**: the viewport can be captured (see "Checking visually"): two PowerShell scripts (window rectangle + `CopyFromScreen`: one single capture, and a
  contact sheet of the viewport at a fixed interval, refusing to capture if Smode is not on top); the Smode window can sit at negative coordinates (-8,-8).
- A 4-system VJ set (MotionLines + feedback + blur at 1080p, four systems running at opacity 0) ran at about 10 fps on the author's machine (reported, not
  measured by script): check the ms / fps in the status bar before keeping such a set.

### Lines layer on a shared reference: two errors and their cause (R15, 23/11/2026)

- **"Could not find target element"** on the `liveStatus` of a `ReferenceGeometryV9Generator` (here under a
  `ConnectPointsGeometryModifier`): the element it points at was deleted. SMODE does not re-target the reference to another
  element of the same name (a copy left in the project): set the target (`elementPointer`) again or rebuild the layer. Seen
  when duplicate copies of a particle layer were removed and the reference pointed at one of them.
- **"No Triangles information in geometry"** on the **renderer**'s `liveStatus`: a surface renderer (triangle rendering) on a
  geometry that only has points or segments (particles, Connect Points lines). Put back a points / lines renderer
  (`ThickLinesGeometryRenderer`, `SimplePointsGeometryRenderer`). The same text can come from an emitter's position sampler
  (see above): read which object is at fault from the status path.

### Emitting particles from a 3D object that moves and changes (R15, 23/11/2026)

Setup: a `GeometryLayer` whose generator is a `ReferenceGeometryV9Generator` aimed at another layer's generator slot
(`location` 0, `elementPointer` = `layer.getVariableByName("generator")`), with an `EmitParticlesGeometryModifier`
(`operatorMode` 0 replace) in the reference's `modifiers`: the particles are born on the object's surface, the object keeps
its own layer.

- **`referencer.shared` must be True.** With `shared` False the reference makes its own copy of the generator, frozen as it
  was: settings changed afterwards on the original (a torus's `ringRadius`, `precision`, the size of any mesh generator) are
  not seen by the particles. With `shared` True they are followed at once, and the modifiers on the reference do not
  touch the original layer (same as Connect Points above).
- **The scale of a 3D layer is `layer.placement.size`** (`PositionOrientationSize3dPlacement`: `position`, `orientation`,
  `size`, a `Size3d(Real)` with `linked`). There is no `placement.scale` on a 3D layer: `getattr` fails, untie `linked`
  before writing one axis.
- **Keep the emitting object's scale at 1; size it with its own settings** (seen on a torus, 24/11/2026). With the
  layer's scale below 1, the particles stop following the changes of the mesh: they no longer adapt to it. Leave the
  scale at 1 and size the shape with its generator's settings (`TorusGeometryGenerator.ringRadius` and `.thickness`).
- **Do not follow the object by moving the particle layer.** Copying the object's placement onto the particle layer moves
  the whole cloud, particles already born included: no trail, the cloud jumps with the object. Move the emitting geometry
  instead, with modifiers before the `EmitParticlesGeometryModifier`, and leave the particle layer at the origin:
  - `ScaleGeometryModifier`: `.scale` is a `Size3d(Real)` (`x`, `y`, `z`, `linked` True by default);
  - `PlacementGeometryModifier`: `.placement` is a `PositionOrientation3dPlacement` (`position`, `orientation`, no size;
    `operatorMode` 0).
  Order in `modifiers`: Scale, Placement, Emit Particles. Written at every frame from the object's placement, new particles
  are born where the object is and the old ones live on where they were born (a natural trail). Forces and collisions then
  work in the Compo's space, not the object's.

### Several renderers on one 3D layer: GroupGeometryLayerUser (R15, 23/11/2026)

SMODE draws one 3D layer with several renderers when its `renderer` is a `GroupGeometryLayerUser`: its `renderers`
vector (shown in SMODE's tree as children of the layer, e.g. "Diffuse" then "Simple Points" on a torus: the surface plus its
vertices as points).

- `renderers` accepts any geometry renderer: `SurfaceGeometryRenderer`, `PBRSurfaceGeometryRenderer`, the point / line
  renderers, a `ReferenceGeometryLayerUser` (a material of a Material Bank), even another group.
- The group has its own `opacity`, `activation` and `label`, no `blendingMode` (each renderer inside keeps its own).
  Wrapping an existing renderer: put a `clone()` of it in the group (an object is never owned twice), move its opacity /
  activation to the group and set the clone's to 1 / on, or they multiply.
- Each renderer inside has a `label` of its own (empty by default): a script can tag its renderers there to find them again.
- Their settings, reached through the vector (`layer.renderer.renderers[i]`): `ThickLinesGeometryRenderer.thickness`
  (`PositivePixels`), `SimplePointsGeometryRenderer.size` (`PositiveReal`), `TubeLinesGeometryRenderer.radius` and
  `BallPointsGeometryRenderer.ballsRadius` (`PositiveMeters`), `opacity` / `autoIlluminate` (`Percentage`): a link or a
  Function Cue can target them like any variable.
- Checked by script on a layer kept out of the project (wrap, add, change the kind of one, remove, unwrap): the vector
  behaves like any other (`append`, `insert`, `removeAt`).

### Draw order of 3D layers: particles above the meshes (R15, 23/11/2026)

In a 3D Compo the layers are drawn from the bottom of the list to the top: the layer at the top of the list is drawn last.
The depth test applies between layers, but the particles do not write depth. A mesh placed above the particle layer in the
list is therefore drawn after it and covers it everywhere, even where the particles are in front of the mesh (an emitter torus
above its particles: the particles always behind it). With the particle layer above the mesh, the depth is right (the
particles in front of the mesh show, those behind are hidden).

- Rule: a particle layer (and its Connect Points lines layer) goes **above every opaque 3D layer of its Compo**. A layer made
  by script: `c.layers.insert(i, layer)` at the place of the first 3D layer, not `append` (which puts it at the bottom).
- **Do not remove and remake a particle layer to move it.** A layer born on a 3D object (shared reference +
  `EmitParticlesGeometryModifier`), removed by script 4 frames after it was rebuilt and made again 2 frames later, crashed
  SMODE (`ACCESS_VIOLATION`, `rip=0`, on a render thread, right after its shaders were compiled). Put the layers in the right
  place when they are made (`insert`) and make new meshes under the particles; a layer already in the wrong place is moved
  up by hand in SMODE's tree.

## Multi-video ISF shaders, bank states, data textures (R15, 05/11/2026)

Verified while building a real-time datamosh: one `IsfFileTextureModifier` receives two clips and their vector videos, at 60 FPS.

**Variables of an ISF modifier**
- **Name of an input with a camelCase `LABEL` (R15, 01/12/2026)**: only a capital first letter is added (`sizeMin` reads `SizeMin`,
  `fullChance` reads `FullChance`). Code that looks an input up by the shader's own name finds nothing and fails silently: compare with
  the first letter lowered.
- **A trigger sent from outside as a `bool` (R15, 01/12/2026)**: an `event` input is not needed. A program flips a `bool` input (by an OSC
  link) at each hit; the shader keeps the previous value in a small `PERSISTENT` `FLOAT` buffer and acts when it differs.
- **Pieces piling up that stay alive on a video (R15, 01/12/2026)**: a full-size `PERSISTENT` `FLOAT` buffer keeps, for each pixel, the
  source coordinates it shows (not its colour); new rectangles write over it, and the last pass samples `inputImage` there.
- `mod.dynamicVariables` gives the inputs; the useful name is `d.getFriendlyName()`, the shader's `LABEL` with capitalised words (`Pulses Per Measure`).
  `{d.getFriendlyName(): d for d in mod.dynamicVariables}` gives access by name.
- **An image input is an `OwnedPointer(TextureGenerator)`**: `dv["Clip B"].set(video)` accepts a `VideoFileTextureGenerator` created by script.
- **Plugging a video adds a `Transport` dynamic variable** (`StandalonePlayableCueTransport`) to the list. To save and restore settings, filter on `getOilClassName()`,
  otherwise `float(d.toString())` raises `ValueError`.
- Classes observed: `float` from 0 to 1 = `Percentage`, `float` with minimum 0 = `PositiveReal`, other `float` = `Real`, `bool` = `Boolean`, `long` with `LABELS` =
  `CustomEnumeration`, `event` = `IsfEvent` (`.trig()`).
- `Percentage`: `set(0.35)` but `toString()` returns `35.000` (divide by 100 when reading). `CustomEnumeration`: `set("Motion First")` by menu text, `toString()` returns that text,
  `.enumerators` lists the `CustomEnumerator` objects (`label`, `value`).
- **Driving a shader `Percentage` from an exposed `Parameter(Percentage)` (24/11/2026)**: a `ParameterLinkTarget` on the shader variable
  with a `FunctionLinkModifier(Percentage, Percentage)` whose two keys (position 0 and 1) hold the values **as `set()` takes them**
  (0..1, not the x100 of `toString()`): an OSC value 0.8 on the Parameter (keys 0 → 0, 1 → 1) read back 0.8 on the shader at once.
  Removing the Parameter's targets leaves the shader at the last value the link wrote.
- Reinstalling the modifier (`removeAt` + new object) destroys its links: rebuild them a few frames later, once the variables exist.
- **Reference size of the project (R15, 19/11/2026)**: a `Scene` (the Show included) has no `rasterizer` (`AttributeError`). Read the size
  on the Content Map: `project.pipeline.contentMaps[0].rasterizer.resolution` (or `.rootArea.resolution`), `width` / `height` (1920 x 1080).
  A `Compo` with an inherited resolution (`preset` "inheritedResolution", read 0 x 0) put into a `SharedElement(TextureGenerator)` has nothing
  left to inherit from: "Empty resolution". Give it a size: `res.preset.set(40)` (custom), `res.linked.set(False)`, `width` / `height`.
- **Shader written into a folder just made (R15, 19/11/2026)**: the modifier may stay several seconds in `liveStatus` "Could not find file
  ...fs" with no variables, although the file is on disk; it loads by itself in the end. 5 frames are not enough: wait for the
  `dynamicVariables` to appear (try again every frame), trigger `mod.file.reload.trig()` once after ~30 frames, give up after a few seconds.
- **Input added to a shader in place (R15, 19/11/2026)**: rewrite the `.fs` with one more input, then `mod.file.reload.trig()`: the
  new input shows up in `dynamicVariables` (at its `DEFAULT` value) and the others keep their values.
- `TIMEDELTA`, `FRAMEINDEX`, `IMG_SIZE`, multiple passes and `PERSISTENT` work. The engine runs faster than the clip (60 Hz against 25 fps): to process each clip frame once,
  detect the change in a pass rather than rely on `FRAMEINDEX`.
- **A GLSL `struct` in an ISF shader does not work (R15, 2026-12-04)**: the shader compiles outside SMODE, but SMODE shows a still picture of nested light
  rectangles instead, whatever the input, while `liveStatus` stays `success`. Replace the struct with global variables. So read that picture as a compile
  error. `file.path.set(...)` to a file with another name reloads at once, handy to isolate the faulty line.
- Intermediate passes without `PERSISTENT`, `FLOAT`, of a fixed size (922 x 576): work. The same ones with `PERSISTENT`, in a chain that must be read within
  the same frame (phase tied to `FRAMEINDEX`), gave wrong colours: use `PERSISTENT` only for memory from one frame to the next.
- A large `PERSISTENT` buffer of 3840 x 2160 used as an atlas (36 pictures of 640 x 360 written in turn, kept by copying the buffer onto itself) works:
  three in a row plus a four-pass shader, the project stayed at 60 FPS (RTX 4090 laptop).
- **ISF shader as a generator (R15, 2026-12-04)**: `Oil.createObject("IsfFileTextureGenerator")`, `gen.file.path.set(...)`, put in `TextureLayer.generator`.
  Its inherited resolution takes the compo's; its inputs are in `gen.dynamicVariables`, as for the modifier (they appear a few frames later), and can be
  driven by an OSC link. No `inputImage` input; `TIMEDELTA` and a 1 x 1 `PERSISTENT` `FLOAT` buffer give a scroll that does not jump when the speed changes.
- **A deferred write on a generator that was cloned can crash SMODE (R15, 2026-12-04)**: a script kept a new `IsfFileTextureGenerator` in a closure, to set its
  inputs a few frames later; meanwhile its content was cloned into a `SharedElement` and the original replaced. Access violation in `Python.dll`
  (cause inferred from the timing, not isolated; no crash after the fix). Keep no Oil object between frames: find it again from its element each time.

**ISF modifier: time, state, compile traps (R15, 12-13/11/2026, TV glitch shader)**
- **`TIME` stays at 0 in an `IsfFileTextureModifier`**: anything driven by `TIME` (rolling bar, wobble, glitch rhythm) stays frozen, with no error.
  Keep your own clock: a `PERSISTENT` `FLOAT` pass (`"WIDTH": "4", "HEIGHT": "1"`) whose first pass adds `TIMEDELTA` to a pixel; the main
  pass reads it with `IMG_NORM_PIXEL(state, vec2(0.125, 0.5))`. Four pixels (centres 0.125 / 0.375 / 0.625 / 0.875) gave 16 floats of state
  (clock, decaying hit level, random event timers) at no visible cost.
- A `float` input with `MIN` -1 and `MAX` 1 becomes a `SignedPercentage`: like `Percentage`, `toString()` is x100 (`-35.000`), `set()` takes -0.35.
- `mod.file.reload.trig()` recompiles the shader after the `.fs` file changed and **keeps every input value** (no need to recreate the modifier,
  which would also kill its links).
- `fwidth()` works: anti-aliased stripes (`smoothstep` over `fwidth`) removed the moire of a fine phosphor mask, and lines can fade out where
  they get thinner than a pixel.
- A local variable named like an input shadows the uniform: `float curvature = curvature * 0.5;` does not compile. Use another name.
- Make the shader `DEFAULT`s the "clean" values (every effect at 0): the reset buttons of a window and the "modified" markers can then compare
  to the JSON header alone. A build step that refuses a mismatch with the preset list kept the two in step.

**A data texture must have a gamma of 1**
- A video holding data (vectors, coded masks) is decoded as a picture: neutral 128 becomes about 0.22 and the shader sees a parasitic shift (37 px per frame on a +-64 px range),
  with no error. Set `video.gammaValue.enabled.set(True)` then `video.gammaValue.value.set(1.0)`.
- To store this data losslessly, `qtrle` (`.mov`, lossless, one pixel per 16 px block) worked.

**SMODE video warnings**: it warns on an MP4 source, on HAP with fewer chunks than threads / 4 (`-chunks 8` in ffmpeg for 32 threads), and on a codec outside its list (HAP, HAP Alpha,
Hap Q, HapR, ProRes, NotchLC). `qtrle` triggers this last warning, with no problem observed.

**Synchronised videos**: `reset.trig()` on every `video.transport` then `play.trig()` on every one, in the same execution: 4 streams with 0 frame of gap on each pair. A video created by script
needs `video.transport.player = Oil.createObject("StandalonePlayer")` then `player.parameters.looping.set(True)`.
A `StandalonePlayer` made by script has `parameters.launchMode` **manual** (shown blue in SMODE): the video may sit
still (`ready`) and whatever reads it stutters until it is restarted by hand. Set
`player.parameters.launchMode.set(1)` (`restartWithActivation`, as a player made in the interface): it starts by itself.

**`ParameterBank` states** (`ParametersState`, tested on `Boolean`, `Percentage`, `Real`, `PositiveReal`, `CustomEnumeration`)
- `state.apply.trig()`, `bank.applyNext.trig()` and `bank.currentStateIndex.set(i)` apply a state and drive the linked targets. The official sample is
  `packs/Features/Misc/Parameters States.compo`.
- `bank.saveAsNew.trig()` captures every value of the bank, but leave frames before reading the new state in `bank.states`: 2 frames were enough.
- **Build the states before adding the links**: the capture then leaves the targets alone. Adding a link afterwards sends nothing until the `Parameter` value changes.
- **A link only sends changes**: writing directly to the target is not overwritten (seen over 1 s, and different from the script variable case, see the Scripts section), but re-applying a state whose value already
  equals the `Parameter` restores nothing. Also write to `p.value`, or fire `p.applyNow.trig()` (tested: the value goes back to the target).
- **Trap: never link a `Parameter` to a shader menu (`CustomEnumeration`) (corrected 12/11/2026).** A `Parameter(CustomEnumeration)` with no choices empties its
  target's menu. Filling `p.value.enumerators` (`c = Oil.createObject("CustomEnumerator")`, `c.label.set(...)`, `c.value.set(...)`, no `clone`) does not hold:
  **SMODE does not save these choices in the compo, only the text value.** On reopening, the bank has an empty menu and its link empties the shader's.
  A linked `Parameter(Integer)` or `(Real)` also empties the menu on its first value change. Once the menu is empty, the input still shows its text
  (`toString()` returns "Tempo") but the shader receives 0, with no error at all. Only recreating the modifier brings the menu back. Validated workaround: an
  unlinked `Parameter(Integer)` whose position a Script copies into the menu by its text (`d.set("Tempo")`), reading the bank only once a second.
- A bank survives the recreation of the target modifier, states included: clear `p.targets` and rebuild the links.
- Firing a state from a timeline was not tested.
- **Menus recalled by a state without linking them**: unlinked `Parameter(Integer)` holding the menu position (Image Clip, Motion Clip...)
  and unlinked `Parameter(CustomEnumeration)` selectors (clip, vectors) that a Script applies when they change. When two selectors depend
  on each other (loading a clip writes its own vectors into the vectors selector), read every selector value first, then apply: otherwise
  the state's own value is overwritten before it is read. Write back into the bank whatever the user changes elsewhere (window, cut
  shortcut), or re-applying a state holding the old position does nothing.

**Tempo, audio, measurements**
- `TempoTool` (in `compo.tools`): `tempo`, `tap`, `resync`, `positionInMeasure`. A `Link` (`ParameterLinkSource.target` = `positionInMeasure`) to a `Percentage` input gives the shader
  its position in the measure.
- Other `TempoTool` properties: `beatsPerMeasure` (length of the measure, hence of `positionInMeasure`), `speedMultiplier`, `beatDuration` (ms), `positionInBeat`,
  `beatCount`, `tapCount`, `timeValue`. `positionInMeasure.toString()` returns a percentage (`34.667`).
- **One tempo for several effects (verified)**: a `TempoTool` created by script in the tools of the Show
  (`masterScene.tools`, reached from a Script by walking up to the highest `Scene`), found again by its label by each
  Script, its `positionInMeasure` linked to the shader of every effect: a `tap`, a `tempo` or a `resync` from any of them
  moves them all, in phase. Rebuild an effect's `Link` when it switches to another `TempoTool`.
- `TempoTool.tempo.get()` is the BPM as a float, `tempo.set(128.0)` sets it, `resync.trig()` puts the first beat now
  (verified R15, 28/11/2026: a Script writes the BPM measured outside SMODE every 10 frames, other Scripts read it).
- From a Script in the **Project's** tools (not inside a Scene): walking `parentElement` up reaches `Project`, and
  `project.masterScene` is the Show (`Scene`); its `.tools` are the Show's tools (verified R15, 28/11/2026). A walk looking
  for the highest `Scene` finds nothing from there.
- `AudioSpectrumLinkSource`: `extractor.audioChannel`, `extractor.frequencyInterval`, `extractor.amplitudeInterval`, `method`, to send a band (kick) to a parameter. Wiring verified, not the result on real sound.
- `engine.status.gpuConsumption`, `.cpuConsumption`, `.frame.rate.toString()` (`16.67 ms / 60`) read the load by script. The GPU reading is noisy, with isolated spikes.
- `engine.status.frame` (`FrameInformation`, no `get()` on it: read its fields): `rate.get()` = images per second, `rate.toString()` = `"28.95 ms / 34.55"`
  (measured frame time / rate), `deltaTime` (s of one frame), `number`, `time`, `synchronous`. `engine.status.systemRamUsage` (bytes),
  `.currentProjectPath`, `.onAir`, `.powerSaveMode`. `engine.status.graphicsProperties` (`GraphicsContextProperties`, no `get()`):
  `cardName.get()` (`"NVIDIA GeForce RTX 4090 Laptop GPU (1)"`), `renderName`, `vendorName`, `videoRamUsage` (bytes; `.toString()` =
  `"2.6 / 16.0 GB"` used / total), `sharedRamUsage`, `vramSwapCount`, `vramErrorCount`, `graphicsCards` (vector). Used by the Node
  Editor's footer (16/11/2026).

**Web interface of a Script** (adds to the dedicated section)
- Changing `sourceCode` or the version restarts the server: an open page misses a request. Do not leave a network error on screen forever: clear it after a few seconds, and reload the page
  when the version returned by the API changes.
- `ThreadingHTTPServer` with its default queue: 0 failures at 6 and 20 parallel requests, 49 refused out of 600 at 60 in parallel.
- A `data:image/svg+xml` favicon in the `<head>` works with no extra route; check it at 16 px.
- **Sliders**: a drag sends about 60 values a second, and a round trip to the Script takes about 90 ms. Sending them all left SMODE 0.33 s behind the hand.
  One request in flight per parameter, with the latest value waiting behind it, brings this down to 0.08-0.20 s. Sending every 50 ms without waiting for the
  answer was worse (up to 0.44 s). Update the field's display locally, not at the next poll.
- Defaults of an ISF shader for an interface: read the JSON header (`/* ... */`). The name SMODE shows is the `LABEL` with each word capitalised
  ("Pulses per Measure" becomes "Pulses Per Measure", "(s)" stays as it is).

**Standard Pack**: `packs/Standard Pack/ISF/Stylize/Glitch/` holds `FastMosh` and `Feedback Mosh`; `ISF/Color/Masking/Optical Flow Generator` and `ISF/Distort/Distortion/Optical Flow Distort` also exist.

## A "plugin" Script: shared globals, document, shared videos (R15, 12/11/2026)

Verified while turning a Script into a plugin dragged alone into any compo (real-time datamosh).

**Scripts and documents**
- **All Scripts share the same Python globals, even across documents** (verified: a variable set by one Script is read by another). Two copies
  of the same Script, or two versions, overwrite each other's functions and state. Remedy: run the code in a dictionary of its own per version
  (`exec(compile(code, ...), space)`, passing `Oil` and `engine` in) and keep one state per tool.
- Oil wrappers are stable: `script` is the same Python object from frame to frame, so `id(tool)` and `is` identify a Script.
  **But only while it runs (17/11/2026)**: once the Script restarts (same code set again, Script reloaded), `script` can be a new Python
  object: a state kept per `id(tool)` is then made a second time and the old one stays in memory, no longer called. Seen with an HTTP
  server started by the Script: the old state still held its port, the new one got `WinError 10048` (port busy). Remedy: free the port of
  a state that has stopped ticking, and **try the bind again** every second instead of once (a state that stopped less than a few
  seconds ago cannot be told from a live one).
  **It also happens with no change of code (22/11/2026)**: a Script running for hours got a new `script` object while the project was
  being edited; the old wrapper, kept in the stale state, then reported another class (`EnumerationDefaultWidget`): it no longer
  points to the Script at all. A bind tried only once left the page talking to the stopped state (frozen values, requests queued and
  never applied). Never use the `tool` of a state that has stopped ticking.
  `tool.getUniqueIdentifier()` on a `PythonScriptTool` raises `TypeError` (`juce::Uuid` cannot be converted).
- **Identifying an element across sessions (17/11/2026)**: `getUniqueIdentifier()` raises the same `TypeError` (`juce::Uuid`) on
  every Element tried (`Scene`, `TextureLayer`, `SharedElement(TextureGenerator)`, `PythonScriptTool`), and an element has no free
  text field to write a tag into (variables of a `TextureLayer`: `label`, `colorLabel`, `liveStatus`, `loading`, `activation`, `solo`,
  `editable`, `preset`, `frameProfile*`, `tools`, `worldMatrix`, `generator`, `renderer`; a `SharedElement` has `runOnServer`, `expose`,
  `content` instead of the last ones). What works in memory: `Oil.createObject("OwnedVector(WeakPointer(Element))")`,
  `append(Oil.createObject("WeakPointer(Element)"))`, `v[k].set(obj)`: accepts layers, Shared Elements, Script tools and texture modifiers
  (`IsfFileTextureModifier`, `BlurV8TextureModifier`), `v[k].get() is obj` is true. Declared as a parameter of a Script, such a list is
  saved with the project: **verified across a save + reopen** (17/11/2026) for a `SharedElement`, a `TextureLayer` and a
  `BlurV8TextureModifier` nested 9 levels down (each pointer resolves to the live element of the reopened project, its parents up to
  the Show). The way to find the same elements again after a restart, even renamed or moved (the list lives only once the project
  is saved). Remove the Script of such a test with `project.tools.removeAt(i)`.
- **An object's address, readable through a pointer (17/11/2026)**: `str()` of a `WeakPointer` / `directPointer` gives the target's
  address `@space/<uuid>` (e.g. `str(ref.referencer.address.directPointer)` on a `ReferenceGeometryLayerUser`): stable and unique,
  the key to know a referenced object again. Only on an object in the document: a pointer of a detached object prints `""`
  (and `WeakPointer.set(None)` is refused).
- **`is` can lie about an object made again (17/11/2026)**: the Python wrapper of a destroyed Oil object kept in a dict may be handed
  back for a new object made at the same place (layers removed then rebuilt in the same group): `new is old` is then true. A
  registry of `{id: object}` compared with `is` gave the new pieces the ids of the old ones. Forget the entries of what you
  destroy, or compare addresses (previous point).
- **SMODE only runs the Scripts of the document in front**: a bridge left in a compo in the background stops answering (504).
- A Script dragged into the tools starts with `launchMode` `manual`. After `sourceCode.set`, its `dynamicVariables` are filled only once the call
  has returned (a `KeyError` on their names in the same call).
- **A Script's code is stored in the compo**, not read from the `.py`: update it by dragging the file again or with
  `tool.script.sourceCode.set(text)` (the running Script restarts on the new code). Until the document is saved, the update
  only lives in memory: after a crash, the reopened compo has the old code.
- **Path of the document**: walk up from the Script (`tool.parentElement`, then `.parent` for a Compo or a pointer) to the object of class
  `Document(TextureGenerator)`. `doc.nativeFile.toString()` gives the absolute path (`...\test datamosh2\test datamosh2.compo`), an empty string
  while it has never been saved; `doc.hasUnsavedChanges`; its parent is the `Unsaved Documents` or `Files` vector.
  In a project, the walk is Script → `Compo` → `TextureLayer` → `Scene` → `Project` → `OwnedPointer(Project)` →
  `ProjectDocument`, whose `nativeFile.toString()` is the `.project` path (`Project` itself has no `nativeFile`).
- **A deleted object, or one from a closed document**: touching it sometimes raises `RuntimeError('Access violation - no RTTI data!')`, but reading
  on every frame a `Parameter` just removed from its bank crashed SMODE (no Python exception). Never keep an Oil object cached without checking
  it still exists (here: read the bank again as soon as its parameter count changes).
- **Objects another Script keeps (R15, 23/11/2026)**: SMODE shares the globals of every Script, so one Script can reach the Oil objects
  another keeps in its own tables (a cache of elements by id...). Reading them from there crashed SMODE: such a table holds objects whose
  element was removed or moved since. To look at the project from outside, walk it again from `script.project` (variables, vectors,
  owned pointers: about 17 000 visited in one call without trouble), never another Script's cache.
- Autosaves `<doc>.versions\<doc>.compo.AutoSave<date>` are complete compos: copied as a `.compo` next to the original, they open again. A bank's
  states can be read in them (`values`: key = uuid of the `Parameter`, typed value `'Real @... 2.`).

**Shared videos by script**
- Shared element: `se = Oil.createObject("SharedElement(TextureGenerator)")`, `se.content = video`, then `subcompo.tools.append(se)`. Its displayed
  name is the file's. Reference: `Oil.createObject("ReferenceTextureGenerator")`, `referencer.address.location.set(0)` (`internalIndirect`),
  `referencer.address.elementPointer.set(se.getVariableByName("content"))`, `referencer.shared.set(True)`.
- The video behind a reference: `ref.referencer.address.target.get()`. Point a reference at another element: `elementPointer.set(...)` again.
- **Replacing a `SharedElement`'s content (R15, 19/11/2026)**: `se.content = other` (e.g. a `Compo` holding a copy of the old video:
  `layer.generator = se.content.clone()` first, the original being owned by the `SharedElement`). Every reference whose
  `elementPointer` is `se.getVariableByName("content")` shows the new content at once, nothing to re-point. The copied video starts
  still: trigger `transport.reset` / `transport.play` again.
  `ref.clone()` gives a copy whose target is empty until it is pointed again.
- **A shared video that nothing references does not play** (its position stays at 0, no load measured): a library of shared clips only costs the
  clips in use. Two references to the same element share one decode and one transport.
  Nuance (R15, 20/11/2026): a shared video with a `StandalonePlayer` told to `play` advances even when nothing references it:
  its position is no proof that something shows it (check on screen).
- **What a Shared Element of a Compo's `tools` holds is out of the layer tree (R15, 23/11/2026)**: a walk of the project through
  `layers` and each layer's `generator` (a `Compo`) never reaches the Scripts and layers inside `tools[i].content` of a
  `SharedElement(...)`. A Compo kept as a Shared Element in another Compo's tools (a clip library, a compo plugged into a plugin's input)
  takes its Scripts out of such a walk: also descend into the `content` of every tool whose class starts with `SharedElement`.
- **A video made by script has no player (R15, 20/11/2026)**: `VideoFileTextureGenerator.transport.player` is `None`,
  `transport.play.trig()` puts `state` at `playing` yet the position stays `0:00:00:00`. Give it one:
  `video.transport.player = Oil.createObject("StandalonePlayer")` (`parameters.looping`, `parameters.launchMode`); after that
  the state is `ready` until `transport.play.trig()` again.
- **A shared element can hold a reference to another one: a stable "output" (R15, 20/11/2026)**. `out =
  SharedElement(TextureGenerator)` whose `content` is a `ReferenceTextureGenerator` to a library element `src`; a layer
  elsewhere references `out`: it shows `src` (verified on screen). Re-pointing only the inner reference
  (`out.content.referencer.address.elementPointer.set(other.getVariableByName("content"))`) switches, on the next frame,
  every layer that references `out`, without touching them. A fixed element that follows whatever a script chooses (the
  slot of a player, a deck), usable by hand from anywhere in the project.
- An image input of an ISF modifier accepts a reference; code that read `input.file` or `input.transport` must go through `target`.
- `ref.referencer.address.target.get()` returns the same Python object as `sharedElement.content` (`is` works): it tells which
  library element a reference shows, whatever its class (video, `Compo`, `VideoInputTextureGenerator`).
- **An image input with no picture blacks out the whole ISF modifier (R15, 13/11/2026).** A `VideoInputTextureGenerator` without
  signal (`sourceResolution` `0x0`: capture card unplugged, NDI source unreachable), or an empty video, plugged into ANY image input,
  even one the shader never samples: the output is entirely black, debug views included (a constant `vec4(..., 0.5, 1)` came out
  black), with `liveStatus` success. Neither an event nor recreating the modifier helps while that input stays empty. Check: give the
  layer's `UniformTextureGenerator` a red colour; red with the modifier on means it is skipped, black means it runs and outputs black
  (the case here). Fix: never plug a source that can lose its picture straight in; check `sourceResolution` of every input's target.
- **Wiring right after `mod.file.reload.trig()` is lost (R15, 30/12/2026).** The reload is not immediate: inputs written a few frames
  after it ended up back on the shader's default (a plain `UniformTextureGenerator` in each image input, no error). Reload first, wait
  (20 frames worked), then look up the `dynamicVariables` again and write them. An image input nothing was written into holds that
  `UniformTextureGenerator`: it has no `file` attribute, and it does give a picture (unlike an empty video). So leave an input
  without a source on its default instead of putting an empty video into it.
- A webcam only appears in `engine.devices.devices` (class containing `VideoInput`) once it has been declared as a video input in
  SMODE, even when Windows sees it.
- **A `Compo` created by script and plugged straight into an ISF image input (`OwnedPointer`) drew nothing** (black, while the same
  compo structure worked elsewhere). Through a `SharedElement(TextureGenerator)` holding the compo and a `ReferenceTextureGenerator`,
  it plays. A compo always has a picture (transparent without content): wrapping a video input in a shared compo keeps the shader
  alive when the signal drops.
- An element dropped by hand into a library compo is a `SharedElement(TextureGenerator)` whose `content` can be any texture generator
  (`Compo`, `VideoInputTextureGenerator`...). An unnamed `Compo` shows as `Compo Compo` (`getFriendlyName()`), its label is empty.
- **The file of a shared video (R15, 19/11/2026)**: `str(se.content.file.path.get())` when the `content` is a
  `VideoFileTextureGenerator` (a `Compo` has no `file`: `AttributeError`, wrap it in a try). The `SharedElement`'s label is
  often empty (displayed name = the file's). The path comes back in its stored form, e.g. relative to the project's folder
  (`"Media/clip.mov"`): see "A path can also come back WITHOUT the Media Directory name".
- **Three labels for one shared texture (R15, 20/11/2026)**: the `SharedElement`, its `content` (e.g. a `Compo`) and each layer
  whose `ReferenceTextureGenerator` points at it each have their own `label`. Renaming one never renames the others: a tool
  that renames the referencing layer and the `Compo` leaves the `SharedElement` with the name it was created with. To show the
  name of a shared clip, read `se.content.label` first and fall back on `se.label`, or rename the `SharedElement` too.
- **Modifiers of a shared texture (R15, 19/11/2026)**: a modifier added in Smode's UI on a `SharedElement(TextureGenerator)` goes to
  `se.content.modifiers` (the modifier vector of the generator it holds: video, image, `Compo`). It acts on every
  `ReferenceTextureGenerator` that points at it, at once. A modifier on a reference (`layer.generator.modifiers` of the referencing
  layer) acts on that place only. Read / `append` / `removeAt` on `se.content.modifiers` work like on a layer's generator.
- **A `SharedElement` can live in the `tools` of any Compo, nested anywhere (R15, 19/11/2026)**, not only in the Show's: a
  `ReferenceTextureGenerator` elsewhere in the project (another Compo, an ISF image input) still plays its content. The layers that
  reference it inside that Compo can be switched off (`activation` inactive): the shared content keeps playing for the other
  references. A layer whose Compo holds only `tools` (no layers) draws nothing (transparent): a library Compo can stay active.
- The `Project` object (`script.project`) has no `filePath`, `path` or `file`: its path on disk cannot be read there.

**Video inputs (R15, 12-13/11/2026)**
- `VideoInputTextureGenerator`: `device` (`VideoInputDeviceSelector`: `deviceName`, a `String` such as `Video Input 1`; `address`,
  `factory`), `sourceResolution` (`PixelSize`, `0x0` without signal), `keepLastImage`, `resolution`, `extractor` (`Parametric2dPlacement`).
  Choosing the device by script: `gen.device.deviceName.set("Video Input %d" % channel)`.
- Devices: `engine.devices.devices`, classes `DirectShowVideoInputDevice` (capture card, webcam) and `NdiVideoInputDevice` (NDI source,
  `status` "error: The NDI Source ... is not reachable" when the sender stops). Each has `ioChannel` (the N of `Video Input N`),
  `identifier`, `size` (`1280x720`), `status`, `initialized`. A capture card plugged again can come back under another name
  (`MiraBox Video Capture 6` then `7`).
- A video input saved with the NDI factory reads `device = {factory = "Remote Video Input"}` in the `.compo`.
- **`deviceName` alone is enough, NDI included (R15, 19/11/2026)**: a new `VideoInputTextureGenerator` given
  `device.deviceName.set("Video Input 1")` and put in the tree finds the device whose `ioChannel` is 1 and sets `factory` itself
  (`"Remote Video Input"` for an NDI source); `sourceResolution` gives the source's size on the next frame. A fresh generator
  starts with `deviceName` `Video Input 1` and an empty `factory`.
- **Reading a device (R15, 19/11/2026)**: `ioChannel.get()` works (an int), but `identifier` is a `StringDeviceIdentifier`,
  `size` a `PixelSize` and `status` a `SuccessStatus`, none with `get()` (`AttributeError`): read them with `toString()`
  (`getFriendlyName()` also gives the identifier). `engine.devices.devices` lists every device (video outputs, disks, audio):
  keep the classes whose name contains `VideoInputDevice`.

**Video player and generators**
- `video.transport.player.parameters`: `in` and `out` (optional: `.enabled`, `.value`), `looping`, `speed`, `playMode`, `targetLength`;
  `in` is a Python keyword: `getattr(params, "in")`. **Changing `file.path` keeps the previous clip's `out` point**: a shorter clip holds its last
  image instead of looping. Set `out.enabled` to False on load. Times read `h:mm:ss:frames`.
- **Play position (R15, 19/11/2026)**: `video.transport.position` is a `Seconds`; `toString()` gives a timecode (`0:00:12:05`), `get()` gives
  seconds as a `float`. So `float(position.toString())` raises `ValueError`. `player.parameters.speed`: `toString()` = `1`, `set(0.5)` works
  (playback speed, settable by script even on a detached player).
- `TempoTool.positionInBeat.toString()` is a percentage like `positionInMeasure` (`57.847`): divide by 100.
- `UniformTextureGenerator`: plain colour generator, almost free, for a layer whose picture comes from a modifier. Size:
  `resolution.preset.set(40)` (Custom) then `resolution.width.set(w)` / `height.set(h)`. In the shader, read the output size from a persistent
  buffer (`IMG_SIZE(myBuffer)`), the layer's own image no longer being the source.
- Warning on a qtrle video: "The codecs that are supported officially by smode are: HAP, HAP Alpha, Hap Q, HapR, ProRes, NotchLC and NotchLC
  Alpha." (`liveStatus.success`), with no effect on playback.

**Parameter banks (additions)**
- Adding a `Parameter` to an existing bank leaves its states alone: a state saved before does not touch that parameter.
- An **unlinked** `Parameter(CustomEnumeration)` works as a selector (a list of clips for instance): a Script fills its choices on load (they are
  not saved) and reacts when its value changes; a state saved with it recalls the choice.

**Testing without disturbing the user**
- Background capture of the SMODE window with `PrintWindow(hwnd, hdc, 2)` (see "Checking visually"): bursts of captures with the tempo position
  proved that a freeze engaged (strictly identical images with the speed at 0).
- Web interface: headless Edge with `--remote-debugging-port` and `websocket-client` (`Runtime.evaluate`, `Input.dispatchMouseEvent`,
  `Page.captureScreenshot`, and `Runtime.exceptionThrown` to catch the page's JavaScript errors).
- `EnumWindows` + `PrintWindow(hwnd, dc, 2)` on every visible window of the Smode process captures the editor (viewport) and the output
  window together, in the background. `msedge --headless=new --dump-dom --virtual-time-budget=3000 <url>` gives the page after its
  scripts ran (filled menus), without CDP.
- The user may be playing live while a test runs: read the state just before restoring it, and do not put back values the user changed.

**Data that outlives the compo (R15, 13/11/2026)**
- A plugin's user presets that must survive an unsaved compo and be shared by every document: a JSON file per Windows user
  (`os.path.join(os.environ["APPDATA"], "<Plugin>", "presets.json")`), written atomically (`.tmp` then `os.replace`), its list read again
  only when `os.path.getmtime` changes (two documents may write it). Do the file work in the task run on the SMODE thread with the
  values read from the modifier, not in the HTTP thread.
- Store presets by input name (`getFriendlyName()`) and, on load, start from the clean defaults: inputs added by a later version then take
  their default instead of keeping the previous look's value.
- Web window: a `position:sticky` header stops after one screen if `body` has `height:100%`; use `min-height:100%`.

**Script cost (R15, 13/11/2026)**
- Reading `{d.getFriendlyName(): d for d in mod.dynamicVariables}` costs about 0.3 ms (about 35 variables); scanning 15 shared elements
  of a library (`tool.content`, `file.path.get()`) 0.5 ms. A web window that asks for its state 8 times a second, each request
  repeating these lookups, cost 5.7 ms per request (Script average 1.2-1.5 ms per frame). Remedy: memo per frame, dropped at the end of
  every frame and right after any structural change (modifier recreated, element added), so that no Oil object is kept from one frame to
  the next; and refresh the slow part of the state twice a second or after a command: back to 0.4-0.6 ms.

**Removing a shared element from a library, sending its files to the recycle bin (R15, 19/11/2026)**
- A Script can remove a `SharedElement(TextureGenerator)` (shared video) from the Compo used as a library with `sub.tools.removeAt(i)`,
  walking the indices backwards, without a crash. Conditions kept: no shader input references it any more (otherwise the input ends up
  empty, and an empty image input turns the whole ISF shader black), and no Oil object kept from one frame to the next (per-frame memo
  dropped right after the removal). To find the element, `sub.tools[i] == tool` works.
- The video's player lets go of its file once the element is removed: about 10 frames later, `SHFileOperationW` (`FO_DELETE`,
  `FOF_ALLOWUNDO | FOF_NOCONFIRMATION | FOF_SILENT | FOF_NOERRORUI | FOF_WANTNUKEWARNING`, through `ctypes`, in a separate thread) sends the
  files to the recycle bin with no file-in-use error. `FOF_WANTNUKEWARNING` makes Windows ask when a file is too big for the bin;
  without it the file would be deleted for good, silently.
- Size of the Compo holding a Script: `int(float(compo.rasterizer.resolution.width.toString()))` (same for `height`).
- An ISF shader reads its image inputs in normalised coordinates (`IMG_NORM_PIXEL`): a video of another shape than the output (portrait in
  1920 x 1080) is stretched. The simplest fix is to fit it beforehand, at encoding time
  (`scale=W:H:force_original_aspect_ratio=decrease,pad=W:H:(ow-iw)/2:(oh-ih)/2:black,setsar=1` in ffmpeg).

## Audio reactive

`AudioSpectrumLinkSource` — native class to continuously inject the intensity of a frequency band
into any parameter through a Link.
- `.extractor` (`AudioSpectrumExtractor`): `.audioChannel` (`WeakPointer(AudioDeviceChannel)`,
  `.set(channelObj)`), `.frequencyInterval`/`.amplitudeInterval` (`Interval` with
  `.begin`/`.end`/`.center`/`.size`).
- **Units changed in R15 (30/10/2026)**: `frequencyInterval` is `Interval(Frequency)` in **Hz** and
  `amplitudeInterval` is `Interval(Decibel)` in **dB** (both were `Percentage` in R13). Old percentage
  values are silently clamped (22.05 Hz minimum, 0 dB) -> zero-width intervals, the output stays at 0
  and the UI shows the Links as "Disconnected" although they are healthy. Fresh extractor defaults:
  330-550 Hz, -40-0 dB. Frequency: min 22.05 Hz, no hard max. Amplitude: clamped to [-50, 0] dB.
  `end >= begin` is enforced: set `begin` to its floor, then `end`, then `begin`.
- R15 `AudioSpectrumLinkSource` attributes: `method` (`AudioSpectrumExtractorMethod`: 0 mean, 1 max,
  2 smoothMax — `mean` flattens wide bands), `exponent`, `channel`, `outputChannel`, `outputValue`
  (readable output, handy to debug). Exposed parameters in natural units:
  `Parameter(Frequency)`, `Parameter(Decibel)` (no `Oil.Frequency`/`Oil.Decibel` declaration types:
  use `Oil.PositiveReal`/`Oil.Real` in a Script header).
- Channel spectrum: `inputChannels[i].spectrum` (`AffineTransformedSampledRealFunction`,
  `inputScaling` = Hz per bin, e.g. 43.15 = 44100/1024; `outputScaling` 50 / `outputOffset` -50 = 0..1
  -> -50..0 dB). Level: `channel.vuMeter.intensity.get()` (`PPMVuMeter`). The device must have
  `computeWaveformAndSpectrum` = True.
- Audio devices: `engine.devices.devices`, each `JuceAudioDevice` has `.inputChannels`
  (e.g. "Left"/"Right" in DirectSound, 8 named channels in ASIO Voicemeeter).
  Examples: [smode-vizualiser](https://github.com/gyomh/smode-vizualiser),
  [smode-oscilloscope](https://github.com/gyomh/smode-oscilloscope).

## Scripts created programmatically (PythonScriptTool)

**Script engine.** Embedded Python = full CPython 3.12 (`python312.dll` + `python\` folder, whole
stdlib: `http.server`, `socketserver`, `threading`, `json`), in R13 as in R15, a single
interpreter. It is the **only family of script** (no Lua nor JavaScript: the analysis of
`Plugins/*.dll` only shows `Python.dll`, `PythonScriptTool`, `PythonEngineComponent`,
`PythonFileScriptToolConverter`; the other "code" plugins are third-party integrations like
Notch, Substance, TouchDesigner). Consequence: an external syntax checker in Python 3.11 rejects
nested f-strings that Smode accepts (3.12). `Oil` is already injected in a Script's context:
`import Oil` is useless. `site-packages/Smode/` (`Oil.py`, `SmodeSDK.py`, `Sys.py`) wraps
extensions compiled into `Smode.exe`: no `import Smode` from an external interpreter. The
official docs (doc.smode.io, Python scripting section) state that the API is not published.
Python 3.12.3 in R15 15.9; `sys.path` = `''`, `python\Lib`, `python\Lib\site-packages`, `python\DLLs`, the Smode
folder: no user site-packages, so packages installed for another Python are not visible. The working directory was
`C:\WINDOWS\system32` (30/10/2026): use absolute paths.

Confirmed reliable:
```python
tool = Oil.createObject("PythonScriptTool")
tool.script.sourceCode.set(codeString)
tool.launchMode.set(4)   # atEveryUpdate
```
Debug: `.script.numExecutions.get()` (counter, running or not), `.script.lastExecuteResult.
status.state/.message` (error), `.script.lastExecuteResult.printed` (stdout of the last run).
`tool.script.parentElement` points to its DIRECT container, not the root scene — a trap if you
assume the same structure as the MCP bridge script itself.

**Declared parameters (`name: Oil.Type(...)`) — CORRECTED R15 (06/10/2026)**: the previous
version of this reference claimed they could not be introspected from the outside
(`.dynamicVariables` empty). That is false **once the script is compiled** (`tool.execute.trig()`
after `sourceCode.set`): `tool.dynamicVariables` lists the parameters **in declaration order**
and each one is readable AND modifiable: `dv[i].get()`, `dv[i].set(v)`, `dv[i].getFriendlyName()`
(displayed label), `WeakPointer` slots (`dv[i].set(layer)`), vectors (`dv[0][k].set(layer)`),
Boolean buttons (`.set(True)`). Wiring slots by script is therefore possible. Values and links
(Parameter bank → parameter) **survive a recompilation** as long as the variable name does not
change; renaming a variable destroys the old parameter (new object, default value).
- **Seen otherwise after a code replacement (R15, 30/10/2026)**: `tool.script.sourceCode.set(newSource)` on a Script whose
  options the user had changed (N Bands = 10) put them back to the defaults written in the new source (64). After replacing
  the code of a Script that has settings, read them back and set them again through `dynamicVariables`, then `execute.trig()`.
  **Seen again (R15, 24/11/2026)**: a loader whose declared settings were cut from 59 to 9 (same names kept for the 9),
  its text replaced through `sourceCode.set`: every value went back to its default, the kept ones included (a JSON graph
  and its bindings, both `Oil.String`): lost. Before changing the declared settings of a Script in use, copy its values
  out (or keep them elsewhere) and write them back after.
- Displayed label = variable name: camelCase split into words, **space inserted before a digit**
  (`bone3Rotation` → "Bone 3Rotation", `boneRotation3` → "Bone Rotation 3", `BONE3Rotation` →
  unchanged). Impossible to get "Bone3 Rotation" or a dynamic number on the Script side; the
  label of a bank `Parameter`, on the other hand, is free (`p.label = ...`).
- Types seen: `Oil.Boolean`, `Oil.Meters`, `Oil.PositiveMeters`, `Oil.PositiveInteger`,
  `Oil.String`, `Oil.createObject("Angle")`, `Oil.createObject("WeakPointer(Layer)")`,
  `Oil.createObject("OwnedVector(WeakPointer(Layer))")` (list of slots whose size the script sets
  itself with `append` / `removeAt`, e.g. from an integer "number of bones").
- **ALL-CAPS names are kept as is** (`RELOCATE` → "RELOCATE", `SECTION_RELOCATE` unchanged, `x_RELOCATE` →
  "X_RELOCATE"). Trick to structure the panel: dummy parameters `RELOCATE: Oil.String("--------")` act as section
  titles (reset the value on each run in case the user edits it: `setattr(script, "RELOCATE", "-" * 40)`).
- **Parameter declarations must precede any other statement, `import` included**
  (`ScriptStatementOrderException: Parameter declarations should be placed before any other
  statement`): put `import math` etc. after the declaration block.
- **Reserved names**: any script variable that carries the name of a native element attribute
  (e.g. `preset`, `label`, `tools`, `activation`) conflicts: `script.preset` returns the native
  `ElementPresetSelector`, not your variable (`'ElementPresetSelector' object has no attribute
  'enumerators'`). Prefix it (`lightPreset`).
- Verified declaration types: `Oil.HsvColor()`, `Oil.Percentage(x)`, `Oil.PositiveMeters(x)`,
  `Oil.Boolean(x)`, `Oil.PositiveInteger(x)`, `Oil.createObject("Angle")`; `Oil.Angle` and
  `Oil.Color` do not exist. Angles in radians (`.set(math.radians(d))`).
- **Installing and running a Script from the bridge**: `sourceCode.set(src)` +
  `parent.tools.append(t)` does compile (`dynamicVariables` filled) but does not execute; do
  `t.execute.trig()` in one call, then read `script.lastExecuteResult` / `numExecutions` in the
  **next** call (the execution happens after the bridge returns). To change a parameter:
  `t.dynamicVariables[i].set(v)` then `execute.trig()`. A `print` from the Script appears in the
  output of the call that triggered the execution.
- A `Real` refuses a Python `int` (`TypeError ... expected Real or float`): always `float(...)`.
- A Script can also wire itself / recolour itself (`script.colorLabel`, `script.x.set(...)`).
- **Scripts share the same global namespace (R15, 06/10/2026).** Two copies of the same script
  in a project (e.g. an arm rig and a leg rig) read and write the **same** `globals()`: an
  "import initialisation done" flag set by the first prevents the second from creating its
  objects (parameter banks never created), a shared label cache blocks the second one's `label`
  update, and any state remembered from one frame to the next (previous pose, etc.) is mixed
  between the two. **Never store per-script state in `globals()` directly**: keep the state in a
  registry indexed by the object that distinguishes the script, for example its compo:
  ```python
  def S():
      reg = globals().setdefault('_REGISTRY', [])
      comp = script.parentElement
      for c, d in reg:
          if c is comp: return d          # the same Smode element always gives the same Python object
      d = {}; reg.append((comp, d)); return d
  ```
- **Shared globals also include the MCP bridge (09/10/2026)**: a Manual Script triggered from the
  bridge (`tool.execute.trig()`) ran synchronously inside the bridge call, and its module-level loop
  variable `t` overwrote the bridge's own `t` (-> `'WidgetTool' object has no attribute 'launchMode'`).
  Put the whole body of a script in one function (`def _myscript_main(): ...`, then call it): nothing
  leaks except that function name.
- **A `CustomEnumeration` parameter loses its `enumerators` when the script recompiles**
  (`sourceCode.set(...)`), unlike the other parameter values: repopulate it on the next run, and do not
  treat an empty list as "first install" only.
- **An `HsvColor` set on a freshly created `Parameter` before its append into the bank does not stick**
  (back to `00000000`), whereas a `Percentage` does: copy colours (`red/green/blue/alpha`) after the append.
- **A Script can live in a `Group3dLayer`** (`group.tools.append(tool)`): `script.parentElement`
  is then the group (`.layers`, `.tools`, `.placement`, `.worldMatrix`), not the Compo. Parent
  chain verified: script → `Group3dLayer` → (nested groups…) → `Compo` → `TextureLayer` → `Scene` →
  `Project` (`element.parentElement`, `AttributeError` at the top). `rasterizer`, `currentCamera`
  and `defaultCamera` only exist on the **Compo**: find it by walking up the parents until
  `getOilClassName() == 'Compo'`. `Group3dLayer.tools` accepts `PythonScriptTool`,
  `ParameterBank` and `MaterialBank`. The `worldMatrix` of a group **inherits from the parent
  groups** (rotation / position accumulated): a rig in a group itself inside a rotated group
  works if you work in the group's local coordinates and read the group's `worldMatrix` for any
  world orientation (e.g. a handle facing the camera). It allows nested rigs (body > arms, legs)
  with one script per group (see per-script state above). Verified: `comp_a is comp_b` is true
  for two reads of the same element, even after `gc.collect()`. (`getUniqueIdentifier()` raises
  an exception, `WeakPointer.toString()` returns an empty string: not usable as identifiers.) A
  script pasted from a Windows file can have `\r\n` line endings: no effect on execution, but
  `sourceCode.get() == file` is then false.

**Activation cascade**: a root layer with `activation="inactive"` freezes everything below it
(including nested "At Every Update" Scripts), without any error or message. Debug reflex if a
script "no longer runs": check `layer.activation.get()` going up the whole hierarchy, not just the
script itself.

### Triggering a Script from another Script (slots) — confirmed R15 (30/09/2026)

- Declaring a slot where the user drops a Script: `slot1: Oil.createObject("WeakPointer(PythonScriptTool)")`.
  `script.slot1.get()` returns the `PythonScriptTool` (or `None`).
- Executing that Script: `tool.execute.trig()` (`execute` is a `Trigger` object, not a function:
  `tool.execute()` raises `'Trigger' object is not callable`). Synchronous, increments
  `numExecutions`.
- `Oil.createObject("Trigger")` can be declared as a Script parameter, but has no read method (only
  `.trig()`): no way found to detect a click from the Script. An `Oil.Boolean(False)` that the
  script resets to `False` acts as a button.
- `tool.getUniqueIdentifier()` **crashes**: `TypeError: Unable to convert function return value
  ... juce::Uuid`. Do not use it. An uncaught exception in an "At Every Update" Script stops it
  completely (the MCP bridge then answers 504).
- A Script's `globals()` namespace **survives re-pasting the code**: a function removed from the
  source stays callable until Smode restarts. An HTTP server created with
  `if "x" not in globals()` also keeps the old handler class. The bridge's solution: a
  `restartServer` checkbox (purges functions absent from the source through `ast` +
  `script.script.sourceCode.get()`, then restarts the server in a thread — `shutdown()` would
  block the main thread).

### Moving a Script into the tools of another Compo — confirmed R15 (19/11/2026)

- `copy = tool.clone()` on a `PythonScriptTool`, then `otherCompo.tools.append(copy)` and `tools.removeAt(i)` of the original
  (from another Script, never from itself): the copy keeps its code and **all its parameters**, an
  `OwnedVector(WeakPointer(Element))` list declared as a parameter included (its pointers stay valid). It starts as a new
  Script: `parentElement` is the new Compo, the Python state kept by the original is not carried over.
- A Script serving a web page keeps its port while its state is not stopped: have the original's server closed
  (`shutdown()` + `server_close()`) **before** removing it, otherwise the copy takes the next port.
- A Compo made by script (`TextureLayer` + `Compo`, resolution set to Custom) can get layers and tools in the same run; read
  the object back from its vector after `append` (`compo.layers[len(compo.layers) - 1].generator`).
- An `OwnedVector(WeakPointer(Element))` list of a Script can be filled by another Script (empty it with `removeAt`, then
  `append(Oil.createObject("WeakPointer(Element)"))` and `.set(SharedElement)`): the owning Script reads `vec[k].get()`.
  A `ReferenceTextureGenerator` (image input of an ISF modifier) can point to a `SharedElement` of the Show's tools from a
  nested Compo: `elementPointer.set(se.getVariableByName("content"))`.

### Reloading a script / clearing the Python cache — confirmed R15 (06/10/2026)

- Smode R15 has **a single embedded Python interpreter** (`sys.prefix` = the `python` folder of
  Smode Compose), ~170 modules loaded at startup (stdlib, `Smode`, `Smode.Oil`, `_cppSmode*`). A
  user module imported by a Script stays in `sys.modules`: modifying it on disk is not enough, it
  has to be purged (user modules only, sparing `__main__`, `Smode*`, `_cpp*`, stdlib and
  site-packages) then `importlib.invalidate_caches()`, and the `__pycache__` deleted if needed.
  The Oil API exposes no script cache (`PythonScript`: `sourceCode`, `lastCompileResult`,
  `lastExecuteResult`, `numExecutions`, `verboseDebug`).
- **Smode does not keep the source file path of a Script**, only the pasted text
  (`sourceCode`). To reload a Script's code from a `.py`, you have to match them yourself, for
  example by the title of the file's header box or by `label` == file name (a Script that renames
  its label breaks this matching), then `tool.script.sourceCode.set(src)` (recompiles). Ready-made
  Script: [smode-clear-script-cache](https://github.com/gyomh/smode-clear-script-cache).
- Scripts are found in the **`.tools`** of the Scene, of the Compo (the `generator` of a
  `TextureLayer`) and of the groups, **not in `.layers`**. In a Script, `script` is the
  `PythonScriptTool` and `script.script` the internal object that carries `sourceCode`. To
  recognise yourself among the tools: `tool is script` (`getUniqueIdentifier()` is not
  convertible).
- Do not reload the bridge Script (`smode_bridge`, "At Every Update") from another Script: skip
  it explicitly.

- **File-writing trap on Windows**: `open(path, "w")` converts `\n` into `\r\n`; to write a `.py`
  without altering the line endings, open in binary or with `newline="\n"` (otherwise
  `sourceCode.get() == file` is false, see above).
- Complete example: the [smode-clear-script-cache](https://github.com/gyomh/smode-clear-script-cache)
  repository (options `NAME_FILTER`, `CLEAR_PYCACHE`, `RELOAD`, `RELOAD_SCRIPTS`).

### Subprocesses and threads from a Script — confirmed R15 (01/10/2026)

- **A file dialog started by a Script's subprocess opens behind every window** (R15, 01/01/2027): the buttons seem to do nothing, and
  each click adds a hidden dialog. Give the dialog an invisible `TopMost` owner form and bring that form to the foreground by
  attaching to the foreground window's thread (`AttachThreadInput`, then `SetForegroundWindow`); allow one dialog at a time.

- **Never make the main thread wait** for a subprocess that queries the Smode interface (UI
  Automation): while waiting, Smode no longer answers UIA (`0 elements`, or `FindAll`
  "Unrecognized error"). Direct `subprocess.run` and a separate thread + `join()` both fail; a
  non-blocking `Popen` works. Seen in a script launched by Execute and through the bridge;
  another script using the same reading with `join` nevertheless worked for the author: the
  cause of the difference is not elucidated, so the non-blocking pattern below is the safest.
- **Pattern that works**: the Script launches a `daemon` thread and returns immediately; the
  thread does its work (subprocess, network), then has the Oil code executed on the main thread
  by posting `{"code": ...}` to a local HTTP bridge running in an "At Every Update" Script (see
  "The MCP bridge"). The thread itself never touches Oil.
- **Feedback**: a Script's parameters are set from the outside through `tool.dynamicVariables`
  (see "Declared parameters", corrected R15); `tool.label = "..."` remains the simplest way to
  make a state visible in the tree (find the `PythonScriptTool` by walking
  `layer.generator.tools`, by label prefix; `getUniqueIdentifier()` is unusable). A Script that
  resets its own `script.label` on every execution keeps the prefix stable.
- `tool.script.numExecutions.get()` = 0: the clicked Execute did not reach this Script (wrong row,
  old homonymous script, or script absent from the project reloaded without saving).
- Creating a Script in a project: `t = Oil.createObject("PythonScriptTool")`,
  `t.script.sourceCode.set(src)`, `t.launchMode.set(0)`, `t.label = "Name"`,
  `layer.generator.tools.append(t)` — confirmed.
- **"At Every Update" runs the whole source again on every frame, in the same globals** (R15, 18/10/2026): every
  `class` is created again each frame. An exception class raised by a thread and caught a few frames later is no
  longer the same object, so `except MyError:` misses it. Keep such classes (anything compared by identity) in a
  persistent dict: `MyError = _STATE.setdefault("MyError", MyError)`.
- **Smode builds the Script again from its text on every run** (R15 15.9, 30/10/2026). Each run goes through
  `SmodeSDK.PythonScriptInstance` (`site-packages/Smode/SmodeSDK.py`): `ast.parse` of the whole source, the parameter
  declarations executed (the parameters are created again), `ast.unparse` of the other statements, `compile`, then
  `exec`. In "At Every Update" that happens on every frame, whatever the code does. The cost follows the number of
  syntax nodes and of parameters (~0.05 ms each); comments and a string literal cost little while they stay short, **but the
  cost also follows their length** (measured 23/11/2026, parse + unparse + compile in SMODE's Python): 300 KB of code kept
  in a string = **10.5 ms per frame** (about 4 fps on a 15-20 fps project); 33 KB of comments ≈ 0.2 ms; a 2 KB decorative
  header ≈ 0.01 ms. A string is only fine for modest code: beyond that, the file read once (below); a loader of a few
  lines with 6 parameters ≈ 0.4 ms. **Plain code (outside a string) costs far more per KB**: 72 KB of functions = 82 to 99
  ms per frame, 123 KB = 62 ms, 17 KB = 13 ms (against ≈ 0.035 ms per KB in a string); each declared parameter ≈ 0.015 to
  0.05 ms (a loader with 70 parameters ≈ 1.4 ms).
  Measured: empty Script 0.1 ms; a 250-line HTTP bridge with 10 parameters 9.4 ms per frame (about 2 fps on a
  project running at 12 fps); a 4000-line Script took a project from 11.8 to 6.6 fps (7.2 fps with its body not
  executed).
  - Keep the code in a string run once, and only call one function on each frame (0.6 ms for the same bridge
    with 2 parameters):
    ```python
    port: Oil.PositiveInteger(8891)

    _MY_CODE = r'''
    def my_frame():
        ...
    '''
    if globals().get("_MY_CODE_RUN") != _MY_CODE:     # first run, or new code pasted
        exec(compile(_MY_CODE, "my_script", "exec"), globals())
        _MY_CODE_RUN = _MY_CODE
    my_frame()
    ```
  - Or keep the code in a file, read once: `try: my_frame()` / `except NameError: exec(open(path).read(),
    globals())`. To reload it when the file changes, the code checks `os.path.getmtime` every few seconds and removes
    `my_frame` from `globals()`: the next frame reads the file again.
  - Everything outside the string is unparsed and compiled again on every frame: keep that part and the number of
    parameters as small as possible.
  - Functions created by `exec(compile(src, "my_script", "exec"))` have `__code__.co_filename == "my_script"`: a
    purge of stale functions can leave alone the functions of the other Scripts in the shared globals.
- **Threads and the Python lock (GIL)** (R15, 18/10/2026, measured from a Script thread while Smode runs): Smode
  holds the lock most of the time. Every `ctypes` call through `WinDLL` releases it and then waits ~30-250 ms to get
  it back: `time.sleep(0.02)` lasts 49 ms (median), a 40x40 screen capture (10 GDI calls) 149 ms, `EnumWindows` +
  `GetWindowText` over 430 windows 619 ms, one log line (open / write / close) ~100 ms. A busy wait is not better.
  - Quick calls that never wait for Smode's main thread can keep the lock: load the DLL with `ctypes.PyDLL`
    (64-bit Windows has one calling convention). Capture 149 -> 41 ms, window search 619 ms -> 1 ms.
  - Not through `PyDLL`: anything that sends a message to Smode's own windows (`GetWindowText` sends `WM_GETTEXT`
    to the main thread: use `InternalGetWindowText`, same result without a message), blocking calls (`MessageBox`),
    input (`SendInput`, `SetCursorPos`), activation, clipboard.
  - Write files from one dedicated thread fed by a `queue.SimpleQueue` (the working thread no longer waits).
  - No low-level hook (`WH_KEYBOARD_LL` / `WH_MOUSE_LL`) in Python inside Smode: every input event of the system
    waits for the Python callback (keys sent with `SendInput` took ~50 ms each). Put the hook in a separate process
    (e.g. PowerShell with `Add-Type` C#) and send its events back through stdout.
  - A thread started from the MCP bridge only runs while the main thread executes Python, and the bridge globals
    are reassigned between calls: import inside the thread function.
- A Windows command line is limited to 32767 characters: a long PowerShell script passed with `-EncodedCommand`
  fails with *The filename or extension is too long*. Write it to a `.ps1` file, start it with `-File`, and read
  commands with `[Console]::In.ReadLine()`.

### Reading the UI selection (UI Automation, outside Oil)

Oil exposes no selection (nothing in `engine`, `project`, scenes, timelines). See the
[smode-selection-reader](https://github.com/gyomh/smode-selection-reader) project: reading the
title of the Parameters panel. Limits: a single non-locked Parameters panel; the UIA tree is flat
(≈780 children under the window, ≈1500 unnamed `Custom` elements) so **the name of a selected
timeline is always "Main Timeline"**, impossible to know which scene/compo it comes from — select
the scene/compo layer instead. `FindAll` costs ≈5 ms per element even filtered by type: cache the
position of the title, `AutomationElement.FromPoint` (returns an empty `Custom` on the title) then
the neighbours with `TreeWalker.RawViewWalker` (`GetNextSibling`/`GetPreviousSibling`) to find the
`Text` (≈1 s instead of 4 s). `Add-Type -AssemblyName WindowsBase` is required for
`System.Windows.Point`.

Other findings (R15, 30/09/2026):
- **The locked (pinned) panel does not show the selected element**: reading a locked tab gives a
  misleading success. All non-locked panels show the same selection; only one tab is read at a time
  (the content of inactive tabs is absent from the UIA tree).
- Detecting the lock through the pixels of the icon: abandoned. It worked on the main screen but,
  on a secondary screen (1920x1080, 100 %, non-fullscreen window, negative coordinates), the
  `BoundingRectangle`s of the children are shifted by about 950 px in X (Y and left edge correct);
  even with `PerMonitorV2` the shift remains (probable JUCE multi-screen / DPI defect). Do not
  trust UIA coordinates to capture the screen.
- The title of the Parameters panel is a `Text` with a width/height ratio ≈ 6.82 (300x44 or
  150x22), with no trailing `:` and no `ComboBox` on the same line: this filter rules out numeric
  values, the Viewport title and the "Remaining:" panel.
- **Execute button of a Script's ROW in the Elements tree: does not change the selection**; only
  the Execute button of the Script's Parameters panel forces the selection onto the Script (the
  selection then becomes the Script itself).
- Launched from Smode (GUI process without a console), a `subprocess` must receive
  `stdin=subprocess.DEVNULL` (with `stdout=PIPE`, `stderr=PIPE`, `creationflags=0x08000000` to
  hide the window), otherwise `OSError(9, 'The handle is invalid')` after a Smode restart (not
  reproducible through the bridge, whose handles are valid). UTF-8 output on the PowerShell side
  (`[Console]::OutputEncoding`) and `utf-8-sig` decoding on the Python side for accented names.

### Deforming a geometry with a rig (Transform3d + masks) — confirmed R15 (07/10/2026)

- `GeometryLayer.generator.modifiers` (`OwnedVector`) receives `…GeometryModifier`s: found by
  trying `Oil.createObject`: `Transform3dGeometryModifier`, `ScaleGeometryModifier`,
  `DisplaceGeometryModifier` (no native Bend / Twist / Skin). Masks (`modifier.masks`):
  `LinearGeometryMask`, `SphereGeometryMask`, `BoxGeometryMask`, `CylinderGeometryMask`,
  `NoiseGeometryMask`, `RandomGeometryMask`, `FunctionGeometryMask`.
- `Transform3dGeometryModifier`: `anchor` (x/y/z in metres, local frame of the geometry),
  `rotation` (`EulerAngles`, order 0 = Rz·Ry·Rx, radians), `translation`, `scale`, `intensity`,
  `masks`. Without a mask: weight 1 everywhere.
- `LinearGeometryMask.segment.begin / end` (`Segment3d`): weight 0 at the start, 1 at the end and
  beyond (clamped ramp) → transition zone of a bend. Several chained modifiers (pivot = current
  joint, rotation relative to the previous bone, mask on the deformed bone) give linear skinning
  in an FK chain. Complete example: [smode-ik-rig](https://github.com/gyomh/smode-ik-rig)
  (IK Deform).
- **Subdivide the axis** or there is nothing to bend: `CapsuleGeometryGenerator.heightPrecision`
  (1 by default); `Precision2d` / `Precision3d` (`x`, `y`, `z`, `uniform` checkbox to untick first,
  otherwise everything changes together); scalar `precision` for Rectangle / Circle / Star.
- Existing geometry generators (`createObject`): Capsule, Box, Plane, Sphere, Cylinder, Torus,
  Circle, Helix, Star, Text, Particles, Rectangle. Capsule: the layer origin is the lower end.
  Vertex positions cannot be read from Python (`generator.positions` is opaque): verify by
  capturing the Smode window.

### Self-installing Scripts (IK rig) — confirmed R15 (07/10/2026)

- **Moving yourself**: `copy = script.clone()` (copies source + variables),
  `group.tools.append(copy)`, then remove the original from `parent.tools` by finding it with
  **`is`** (`parent.tools[i] is script`). `getUniqueIdentifier()` is not convertible in Python
  (`Unable to convert ... juce::Uuid`).
- **Writing into a script from other code**: `tool.script.sourceCode.set(src)` recompiles and
  executes once; `tool.execute.trig()` = one execution (useful to test frame by frame;
  `script.numExecutions` stays fixed if the script does not run by itself).
- **A linked ParameterBank `Parameter` (`ParameterLinkTarget`) pushes its own value back onto the
  target on every update**: writing only the script variable is cancelled (e.g. a `Create Rig`
  button reset to False). Also write into the Parameters whose
  `p.targets[k].target.get() is var`. Conversely, a bank field is not filled when you fill the
  variable on the script side: also write `p.value.set(...)`.
- **`WeakPointer(Layer).set(None)` is refused** (TypeError): to empty slots, empty the
  `OwnedVector` (`removeAt`) and add new `Oil.createObject('WeakPointer(Layer)')`s to it.
- **Vector script variables**: `Oil.createObject("OwnedVector(Boolean)")`
  (+ `append(Oil.createObject('Boolean'))`) works; an element can be the target of a
  `ParameterLinkTarget` (`lt.target.set(vec[i])`).
- Parameter value writes made through the API only propagate to the script at the next Smode
  update (not within the same call): to test, write the script variable directly.

## Imported 3D files, image textures and material compos (R15, 08/10/2026)

Verified while building a Blender -> Krita -> Smode texturing workflow (FBX pieces, one image texture per piece).

- **Importing an FBX by script** (the UI importer does the same): a `Group3dLayer` whose `.tools` holds a
  `MaterialBank`; one `GeometryLayer` per piece with `generator = Oil.createObject("Scene3dFileGeometryGenerator")`
  (`gen.file.path.set(r"C:\...\model.fbx")`, `gen.subGeometryToUse.set("NodeName")` - the node name in the file) and
  `renderer = ReferenceGeometryLayerUser` pointing at a material of the bank (see *Shared materials*). Build everything
  detached, append the group to the Compo last.
- **`useLocalPlacement`** (default **False** on a script-created generator; the UI importer sets **True**):
  - `True`: the geometry is in the node's local space (pivot = node origin, e.g. a joint). The layer's
    `placement.position` must carry the node position - set it yourself. This is what you want for rigging.
  - `False`: the geometry arrives already offset by the file's node transform. Adding the position on the layer
    **double counts** it (pieces separated by gaps).
  - A layer's `worldMatrix` only reflects the layer's own placement and is **stale for one evaluation** after you
    change it: read it in a later call.
- **Re-exported file**: setting the same `file.path` again does **not** reload it; call `gen.file.reload.trig()`.
- **Blender FBX export** (Y up for Smode): *Apply Transform* (`bake_space_transform=True`) with
  `apply_scale_options='FBX_SCALE_ALL'` gives vertices in metres, node scale 1 and **no -90 deg X rotation**. With
  `FBX_SCALE_NONE` / `FBX_SCALE_CUSTOM` the baked file stores centimetres + a node scale of 0.01, which Smode does not
  apply in local-placement mode (pieces 100x too big, stacked). Without baking, every node carries a 90 deg X rotation.
- **Image texture**: `Oil.createObject("ImageFileTextureGenerator")`, `gen.file.path.set(str)`. `sourceResolution` is
  0x0 and `liveStatus` is `uninitialized` until the next evaluation (read it in a later call).
- **Material map as a Compo** (to keep FX / scale reachable): `mat.components[0].map = compo`, with `compo =
  Oil.createObject("Compo")` - set `rasterizer.resolution.preset.set(40)` before width/height - and its layer's
  `generator` set to the generator (`ImageFileTextureGenerator`, `CheckerBoardTextureGenerator`, `UniformTextureGenerator`).
  `obj.clone()` deep-copies a material or a Compo: the copies are independent (checked by changing a checker size on one).
- **Reference cache**: after replacing a material's maps by script, layers that reference it keep the old content until
  `layer.renderer.referencer.reloadInstance.trig()`.
- `CheckerBoardTextureGenerator.size` is read in percent: `size.width.set(4.0)` shows `Canvas2dSize(400, 400)`.
- **Driving a Script's parameters from outside**: `tool.script.<name>` does **not** exist (only inside the Script);
  use `tool.dynamicVariables[i]`, looking the index up by `getFriendlyName()` (e.g. "Reset Rig").

## File references, Media Directories and relink (R15, 08/10/2026)

Verified by relinking a project with 136 media files (ProRes videos + PNGs) after reorganising the folders on disk.

- **No relink feature** in the UI or the docs. The DLLs contain a "Relocate media directory" command (right-click on a
  Media Directory, untested) which only helps if the inner folder structure is unchanged.
- **Stored path**: each file is a `FileReference(VideoFileContent)` (video) or `FileReference(Color2dMipmaps)` (image),
  usually `layer.generator.file`. Its variables: `path` (String), `reload` (Trigger), `file` (`WeakPointer(File)`).
  `path` is `MediaDirectoryName/subfolder/file`: the first segment is the Media Directory **name**, not a disk path.
- **Missing file**: `ref.file.get().getOilClassName()` is `MissingFile` (shown as `<Missing File>`). Found:
  `VideoFile` / `ImageFile`, with `.nativeFile` (absolute disk path via `str(fo.nativeFile.get())`).
- **Relink**: `ref.path.set("NewMediaDirectory/subfolder/file")` is enough: the file resolves immediately (no
  `reload` needed). Check the file exists on disk first (`os.path.exists`), then read the class of `ref.file.get()` again.
- **Finding every reference**: generic tree walk from `script.project` with `getNumVariables()` / `getVariable(i)` /
  `getVariableName(i)`, plus `len(o)` / `o[i]` for vectors and `.get()` on `OwnedPointer`s (Compo generators sit behind
  them). Deduplicate by `getUniqueIdentifier()` **only when it is non-zero** (otherwise the walk stops after a few
  objects) and skip primitive types (`String`, `Boolean`, `Real`...). ~62,000 objects walked in a few seconds on a
  show project.
- Setting an attribute on `script` from the bridge is refused (`AttributeError` on `_cppSmodeSDK.Element`): to keep
  objects between calls, use `builtins`.
- **Media Directories list**: `%APPDATA%\Smode Compose\configurations\Data_<version>.configuration`
  (e.g. `Data_15_8`), blocks `{name = "...", directory = "C:\\...", readOnly = true}` (`\\` escapes). Smode
  writes it **a few seconds late** after adding one in the UI: a script reading it right away may miss the new
  folder. No direct `Oil` access found (only `Oil.getObject(space, uuid)`).
- **Absolute path accepted**: `ref.path.set(r"G:\folder\file.wav")` resolves a file outside any Media Directory;
  Smode rewrites it with `/` and **keeps it after closing / reopening** (not portable).
- **Other `FileReference` types**: `FileReference(AudioFileContent)` (→ `AudioFile`),
  `FileReference(Group3dLayer)` (imported FBX, one per layer of the group → `Scene3dFile`),
  `FileReference(GeometryLayerUser)` (empty path, ignore).
- **Freshly copied file on disk**: right after `shutil.copy2` + `ref.path.set(...)`, the reference often stays
  `MissingFile` (deferred indexing). Call `ref.reload.trig()` and check again in a **later** call / run; 2-3 passes
  may be needed.
- **Scene of a reference**: top-level Scenes are the `Scene`-class layers in `masterScene.layers` (the
  `masterScene` has no label); track them during the tree walk.
- `getUniqueIdentifier()` on a `PythonScriptTool` raises `TypeError ... juce::Uuid`: wrap it in a try (the generic
  walk already does); to find a tool, compare `script.sourceCode` instead.

## Web interface served by a Script (R15, 08/10/2026)

Pattern validated with [smode-filemanager](https://github.com/gyomh/smode-filemanager) (`Smode_Filemanager_GUI.py`):
a real graphical interface for a Script, with nothing to install.

**Trap: a stale server keeps the port (R15, 17/11/2026).** SMODE may give a running Script **fresh globals** (its state
dict starts again) while the server thread of the old state lives on. `ThreadingHTTPServer` sets `SO_REUSEADDR`, and on
Windows that lets a **second server bind the same port**: the old one, whose state no longer ticks, kept answering
"the Script does not process requests" while the Script ran fine (found: 3 copies of the state in memory, the oldest
3 h stale, holding the port). Fix: keep the servers in a registry that no globals reset touches (`sys.modules`, e.g.
`sys.modules["_my_registry"] = types.ModuleType(...)`), stop whatever serves the port before starting, and set
`allow_reuse_address = False` on the server class so a port still held fails loudly. To find the copies:
`gc.get_objects()` filtered on the keys of the state dict.
**Seen again (R15, 24/11/2026)**: a Script whose new code starts no server at all still had two servers of its former
code answering (two ports), started before that code kept them in a registry: nothing the new code holds reaches them.
Found by the name of their class (`type(o).__name__` over `gc.get_objects()`), closed with `shutdown()` +
`server_close()`; otherwise they live until SMODE restarts.

- **Script in Launch Mode "At Every Update"**: it starts a `ThreadingHTTPServer` on `127.0.0.1` once (state kept in a
  global, e.g. `_FMG`) then, on every frame, processes a `queue.Queue` of Oil tasks.
- **Pausing such a tool**: `launchMode.set(0)` (Manual) stops the run on every frame, which is what costs frame time,
  but the server thread lives on and the page still gets answers (measured: same replies, about 0.5 s instead of
  0.3 s). `launchMode.set(4)` (At Every Update) brings it back at once, without restarting the server. So a host
  can leave only the tool whose interface is shown in At Every Update and the others in Manual. Values of
  `PythonScriptTool.launchMode`: 0 manual, 3 atParameterChange, 4 atEveryUpdate.
- **Oil only on the main thread**: the HTTP thread posts a task (`{"task", "arg", "done": Event}`) and waits for the
  `Event`; the next frame runs it. Heavy work **without Oil** (`os.walk`, chunked file copy with progress) stays in a
  thread: Smode does not freeze.
- **Globals are shared between Scripts**: prefix everything (`fmg_...`, `_FMG`) so you do not overwrite another
  Script's functions.
- **Code updates**: the module is re-run on every frame with the new `sourceCode`, so the functions the server calls
  are always the latest; restart the server only when a version constant or the port changes. With the code kept in
  a string run once (see "Smode builds the Script again from its text on every run"), run the string again when it
  changes.
- **One server per port on Windows**: `HTTPServer` sets `allow_reuse_address = True`, and on Windows `SO_REUSEADDR`
  lets a second server bind a port already in use without any error (e.g. a second Smode with the same
  project open): the connections then go to either one. Set `allow_reuse_address = False` in the server class to get the
  `OSError` instead.
- **Large tools: the interface outside Smode**. The threads of a Script run under Smode's Python lock and the source
  is rebuilt on every frame: for a large tool, put the interface and the long work in a separate program (its own
  Python), and keep in Smode a short "At Every Update" agent that runs a fixed list of named Oil tasks asked over
  `127.0.0.1` (never code received over HTTP). The Script can start the program with `os.startfile` (from a thread).
  A `.pyw` is run by the `py` launcher, which takes the newest Python installed (possibly 32-bit): a first line
  `#!python3.11` chooses the version.
- **App window**: `msedge.exe --app=http://127.0.0.1:<port> --window-size=1400,900` opens a window without an
  address bar (Edge ships with Windows 10/11).
- **Security**: listen on `127.0.0.1` only, reject a `Host` header other than `127.0.0.1` / `localhost` (DNS
  rebinding) and a foreign `Origin`; do not expose arbitrary code execution.
- **Native folder picker** from the page: run PowerShell with `-STA` and `System.Windows.Forms.FolderBrowserDialog`
  (`TopMost` owner form) via `subprocess` from the HTTP thread; reveal in Explorer: `explorer /select,<file>`.
  `file:///` links are blocked by browsers (download or open in the browser).
- **Drop-down lists**: the highlight of an open native `<select>` is forced by Windows (grey) and ignores the page
  colours; for a consistent interface, draw your own list (button + panel) and keep the hidden `<select>` as the
  model (value + `change` event).
- **The server survives closing the project**: threads, sockets and Python globals stay in memory for the whole
  Smode session; when the project is reopened, the Script finds its server already running (so an "on first server
  start" never fires again). To react to a Script restart (project reopened, Script added, set back to At Every
  Update), store the time on each run: a gap of more than a few seconds = restart. At that point, forget cached Oil
  references (they belong to the old project).
- **Rebuilt Script (checked R15, 22/11/2026)**: when a tool sends a Script's code again (new `PythonScriptTool`
  object, other `id()`), the Python state kept for the old one stays alive: its threads go on and its UDP socket stays
  bound. An exclusive `bind` (`SO_EXCLUSIVEADDRUSE`) by the new one then fails silently (message in the console only)
  and it receives nothing. Fix: each state notes the time of its last frame; the new one takes over the socket object
  of a state that stopped running (no frame for 1 s) as it is, and tries the `bind` again every frame. A
  `Parameter(Trigger)` with a `SetConstantLinkModifier` (True) towards an `Oil.Boolean` of another Script, which that
  Script sets back to False after reading it, does give one event per hit (in real use).
- **Execution counter**: `tool.script.numExecutions.get()` counts the runs of this Script instance (one per frame in
  At Every Update, ~47/s measured).
- **POST-only API**: a foreign web page can trigger a GET without an `Origin` header (`<img src="http://127.0.0.1:...">`);
  a POST from it always carries its `Origin`, which is refused.
- **ASCII .py file**: how Smode decodes a .py dropped into the project is not verified; to be safe, write accented
  characters as `\uXXXX` escapes (Python strings, and the JS of the HTML).
- **Check the interface without touching the user's window**: `msedge --headless=new
  --user-data-dir=<temporary folder> --lang=en --window-size=1400,900 --virtual-time-budget=8000
  --screenshot=capture.png http://127.0.0.1:<port>/` (`--lang` sets `navigator.language`).

## Widget Tool (R15, 09/10/2026)

Custom control surface (Tool element, SMODE 10+), built in the **Widget Editor** (EDIT mode,
drag & drop). Public docs are 5 lines long; everything below was found live.

**Structure (only 2 concrete widget classes exist, confirmed in `api-Smode.dll`):**
```
WidgetTool (in scene/compo .tools; also has runOnServer)
└─ groupDefinition : GroupWidgetDefinition   target (= the WidgetTool itself), bounds, caption
   └─ definitions : OwnedVector(WidgetDefinition)   # WidgetDefinition = abstract
        ParameterWidgetDefinition   target  : ObjectWeakPointer (element OR variable)
                                    bounds  : PixelRectangle (position.x/y, size.width/height), absolute pixels
                                    caption : String  -> stored but NOT displayed (see below)
```
- **Point at the VALUE, not the element.** `d.target.set(param.value)` / `state.apply` /
  `bank.applyNext` / `layer.opacity`. Dropping an element (a `ParametersState`, a `ParameterBank`)
  gives an empty box with an icon. Dropping a `Parameter` element works (shows its label as title)
  but does not show the "driven" state.
- `str(d.target)` prints `''` while the definition is not in the document — not an error:
  `d.target.get()` returns the variable; after the append it prints `@space/<uuid>/value`.
- **Title displayed = name of the target**: element label (`Opacity (reel)`) or variable name
  (`Value`, `Apply`, `Apply Next`). `caption` is ignored for parameter widgets, and there is **no
  rename** in the UI (right click in EDIT mode = Delete only; "Change Caption" exists in
  `Designer.dll` but is not reachable). Workaround: a widget pointing at the `Parameter` element,
  24 px high, placed over the value widget's title bar, as a label.
- **Widget look = type + box shape**, no style choice: Percentage in a tall box = vertical fader,
  in a square box = knob; HsvColor = colour wheel; Trigger = button. A Percentage driven by a Link
  gets a **green frame** and is read-only. `UnboundedPercentage` (e.g. `scaleFactor.width`) has no
  max → numeric field, never a fader (go through a bounded bank `Parameter(Percentage)`).
- **Z order = order of `definitions`: the last one is drawn on top.** Reorder by rebuilding: create
  copies (target, bounds, caption) with `defs.append` / `defs.insert(i, obj)`, then
  `defs.removeAt(old)`. Ready-made script: `Widget_ZOrder_GYOMH.py` (front/back/up/down + auto sort
  by area).
- **A nested `GroupWidgetDefinition` is not rendered** (empty frame, no caption, children hidden).
- Limits: no scrolling/zoom in the canvas (anything out of the window is unreachable), absolute
  layout, no remote/web access (the HTTP API of `NetworkPlugin.dll`, `/api/live/...`, does not
  serve widgets). Strength: the panel is saved in the project/compo and survives renames.
- Official example: `packs/Features/Misc/WidgetTool.compo` = a WidgetTool showing the macros of a
  `ParameterBank` (FADER 01...), each driving several targets through `ParameterLinkTarget` +
  `FunctionLinkModifier`/`KeyframeFunction` curves. The widget is only a view of the bank.

- **Building panels by script** (ready-made: `Widget_Builder_GYOMH.py`, one panel per `ParameterBank`):
  - A script can target **variables the UI cannot drag**: `bank.applyPrevious` / `applyNext` /
    `applyRandom` / `saveAsNew`, `currentStateIndex`, or a `Parameter(UnboundedPercentage)` value
    (the UI refuses to drop it). Any `Parameter(<Type>)` can be created (`Parameter(UnboundedPercentage)`,
    `Parameter(PositivePixels)`...): give a monitor the type of the property it watches.
  - Widget sizes found: button reduced to 104x56 (title bar + button, 112 for "Apply Previous");
    a value field fits in 104x56 (Percentage included: no knob at that height); fader 104x272; colour
    wheel 272 wide. The editor works on an 8 px grid: 8 px = minimum spacing.
  - **Rebuild by replacing the WidgetTool, not by `definitions.clear()` + refill**: when the panel is open
    in the Widget Editor, the editor writes its cached copy (old positions) back over a cleared and
    refilled list. A brand-new WidgetTool (old one removed) displays correctly, editor open or not.
  - Removing `WidgetTool`, `ParameterBank` and `LinkBank` from `container.tools` with `removeAt(k)`
    (index found with `container.tools[k] is obj`) works without crash (Links first, then banks, then
    panel). Hidden tag to find a panel again after a rename: `groupDefinition.caption` (stored, never shown).
  - A bank `Parameter` **with targets** gets an automatic name from its target and **cannot be renamed
    in the UI** (`p.label.set()` works by script); a Parameter **without targets** (e.g. a monitor) can be
    renamed in the tree. Matching a monitor to its property across rebuilds: `str(link.source.target)`
    (`@space/<uuid>/scaleFactor/width`) is stable.

**Transitions between bank states**: no duration on the State — add a **Dynamic** modifier to the
bank parameter's `ParameterLinkTarget.modifiers` (or `Parameter.modifiers`): `SmoothLinkModifier`
(`positiveSpeed`/`negativeSpeed`), `InertiaLinkModifier` (`maxSpeed`, `acceleration`),
`BounceLinkModifier` (`speed`, `adaptationSpeed`), also `Extrapolate`, `Derivative`,
`InterpretSpeed`; common: `bypassModifierAboveDelta`. `DynamicLinkModifier` itself is abstract.
The bank fader jumps; only the target glides.

**"Monitor" fader of the real (smoothed) value**: a `Parameter(Percentage)` in a separate bank
(states do not capture it) + a `Link` in a `LinkBank`: `source = ParameterLinkSource`
(`target.set(realVar)`), `targets.append(ParameterLinkTarget)` with `target.set(monitor.value)`.
Works by script. A Link only transmits **changes** of its source (`numChanges`): the monitor keeps
its old value until the source moves once. Trap: a layer has its own `opacity` AND its generator
has another `opacity` (same name in the tree).
- `ParametersState`: `apply` (Trigger), `values` = `Map(WeakPointer(Parameter), Object)`.
  `ParameterBank`: `states`, `currentStateIndex`, `currentState`, `applyPrevious`, `applyNext`,
  `applyRandom`, `saveAsNew`, `recording`, `loop`.
- Owner of a variable: `var.isChildOf(element)` works (an element is a child of itself) — used to
  name widgets "Parameter > Value".

## Video export from a script (R15, 11/10/2026)

The API exists (`SmodeSDK.SceneVideoExportTask()` is an official helper in `site-packages/Smode/SmodeSDK.py`),
but **launching the export from Python depends on the licence**.

- Classes (`Plugins/VideoExport.dll`): `SceneVideoExportTask` / `CompoVideoExportTask` +
  `SceneVideoExportUserSettings` / `CompoVideoExportUserSettings`: `begin` / `end` (`Seconds`), `timeBase`
  (`VideoTimeBase`), `speed`, `fileName`, `outputDirectory` (`NativeDirectory`), `startImmediately`,
  `soundAlert`, `fileExporter`, `targets` (`VideoExportTargetSelection`: `selectedScopes` / `selectedLeaves`,
  `ObjectSelection` with `insert()`); the Compo version also has `resolution`. `task.parameters`
  (`VideoExportParameters`): `documentToClone` (the project), `rootExportedElement` (the element whose main
  timeline is exported, e.g. a Scene), `settings` (`OwnedPointer`, direct assignment).
- Exporters (`Plugins/AVStreaming.dll`), set on `settings.fileExporter` / `.videoExporter` / `.audioExporter`
  (`None` = no audio): containers `FFMPEGQuicktimeAVFileExporter` (default), `FFMPEGMPEG4AVFileExporter`,
  `FFMPEGMatroskaAVFileExporter`, `FFMPEGAVIAVFileExporter`, `FFMPEGWAVAVFileExporter`,
  `ImageSequenceAVFileExporter`; video `FFMPEGProResVideoExporter` (`profile`, `colorSpace`),
  `FFMPEGHapVideoExporter` (default), `FFMPEGH264NvencVideoExporter` / `FFMPEGH264AmfVideoExporter` /
  `FFMPEGH264AutoVideoExporter` / `FFMPEGOpenH264VideoExporter` (`bitrate`, `profile`...),
  `FFMPEGQuicktimeMJPEGVideoExporter`, `FFMPEGQuicktimeAnimationVideoExporter` (`exportAlpha`),
  `ImageSequenceVideoExporter` (+ `Png` / `Jpeg` / `Targa` `FreeImageFileExporter`); audio `FFMPEGAACAudioExporter`,
  `FFMPEGAC3AudioExporter`, `FFMPEGFLACAudioExporter`, `FFMPEGPCMAudioExporter` (`numChannels`, `timeBase`).
- Task queue: `engine.tasks.group` (`RootGroupTask`: `tasks`, `paused`, `sequential = False` by default). Even
  so, queued video exports are rendered **one after the other**, not in parallel (observed, R15, 14/10/2026).
- **Licence gate**: everything above can be built, but `engine.tasks.group.tasks.append(task)` raises
  `ValueError('your license does not allow to export using python')` (check inside `Plugins/Python.dll`)
  with a Smode Compose edition + "4K Video Export (Pro Codec | No Watermark)" licence. Which licence allows
  it was not verified. The current licence can be read: `engine.licensing.features` (`videoFileExport`,
  `videoFileExportPro`, `videoFileExportUnwatermaked`, `videoFileExportMultiTarget` = several targets in
  one export, `maxVideoFileExportWidth/Height/Pixels`...) and `engine.licensing.licenses`
  (`editionProduct`, `videoExportProduct`).
- The settings of the **File > Export Video** dialog are a GUI-side object (saved in
  `AppData\Roaming\Smode Compose\configurations\Kiwi_<version>.configuration`, key
  `sceneVideoExportUserSettings`: last file name, output directory, end...), not reachable from Oil.
- **Export tasks created by the UI** (R15, 14/10/2026), readable from a script in `engine.tasks.group.tasks`:
  - each Ok of the dialog adds a `SceneVideoExportTask` named `Video Export of <project file> > <fileName>`
    (a Cancel adds nothing: comparing the task names before / after tells the two apart);
  - `state` (`TaskState`): `uninitialized` (waiting, e.g. Start Immediately unticked: `paused = true`), `running`,
    `terminated`; `status.state` = `success` (else `status.message`); `progressionString` e.g.
    `679/1001 Frames 13.58s /20.02s (Remaining time: 16 secs)` then `Done: 1001 Frames exported`;
    `startTimeSinceEpochMs` (0 until it starts); **no end time** (note it yourself when `terminated` shows up);
  - finished tasks **stay in the list** until removed in the Tasks menu;
  - `progression` is a `Percentage`: **`.get()` returns a fraction 0..1** while `toString()` shows 0..100
    (`0.678` / `67.832`);
  - `parameters.documentToClone` is the live `ProjectDocument` (`script.project.isChildOf(doc)` is true) and a
    paused task stays `uninitialized`, yet **the render is the state of the project at the Ok click**: a project
    changed afterwards (other Scene activated, main timeline rebuilt) does not change an export started later
    from the Tasks menu (checked on the rendered file). Preparing the next export right after an Ok is safe.
- On disk the spaces of the file name become `_` (`TEST_Scene 1_v1` -> `TEST_Scene_1_v1.mov`).
- `PythonScript.executeDuringExports` (on `tool.script`, `False` by default): the Scripts of the exported copy of
  the project do not run during the render.
- **Export targets** = Content Maps and Processors only: a zone of a ContentMap cannot be exported on its own. To
  export a zone, or an assembly of zones / Content Maps, build a Processor for it (see *Zones, layer targets and
  Processors* above), e.g. one Processor per screen.
- **After the Ok, an export loading its media blocks Smode's main thread** (17 s seen on a show project with long
  video clips): the "At Every Update" Scripts do not run during that time. A Script that detects a reopened project
  through a gap between two frames must not take this pause for one (compare the project name instead).
- **Exporters described by Oil** (R15, 18/10/2026): `Oil.createObject(className)` builds one (nothing exported);
  `getFriendlyName()` gives the name shown in the Export Video window, and its variables
  (`getNumVariables` / `getVariable(i)` / `getVariableName(i)` / `getFriendlyName()`) give its options in order:
  - containers (`...AVFileExporter`): Apple QuickTime, Audio Video Interleaved, MPEG-2, MPEG-4, Matroska,
    Windows Media (`audioExporter`, `videoExporter`), Image Sequence (`audioExporter`, `videoExporter`,
    `audioFileExporter`), audio only: Waveform Audio, Audio IFF, Free Lossless Audio Codec;
  - video: Apple ProRes (`cpuUsage`, `profile`, `colorSpace`), Hap (`cpuUsage`, `profile`, `numChunks`), Hap (GPU or
    Squish encoder) (`profile`, `numChunks`, `encoderQuality`), Nvenc H.264 (`bitrate` "40000k", `preset`,
    `profile`), AMF H.264 (`qualityPreset`), H.264 (best available) (`encodingQuality`), Open H.264, QuickTime
    MJPEG, QuickTime Animation (`exportAlpha`), Windows Media Video, Image Sequence (`imageFileExporter`); all have
    `timeBase` and `resolution` (set by the export);
  - audio: AAC and AC-3 (`numChannels`, `cpuUsage`, `bitrate`), FLAC, PCM (`componentType`); `timeBase` 48000/1.
  - The window does not show every variable (ProRes: Cpu Usage and Profile only; `colorSpace` hidden).
  - An exporter **owned** by a task (`task.parameters.settings.fileExporter`, its `videoExporter`...) returns the
    friendly name of its *variable* ("File Exporter", "Video Exporter"): to get the format name, use
    `Oil.createObject(obj.getOilClassName()).getFriendlyName()`.
- **An export cancelled in Smode** (Tasks menu): its `state` becomes `canceled`, then the task disappears from
  `engine.tasks.group.tasks`. A task has no cancel method (`RootGroupTask` has `cancelable` / `pausable`, both
  `false`, and `sequential` = `false`).
- **Defaults of a freshly created exporter** (R15, 18/10/2026): codec of each container — Apple QuickTime and AVI:
  Hap; MPEG-4: H.264 (best available); MPEG-2 and Matroska: Open H.264; Windows Media: Windows Media Video; Image
  Sequence: `ImageSequenceVideoExporter` with `TargaFreeImageFileExporter`; Waveform Audio and Audio IFF: PCM audio;
  Free Lossless Audio Codec: FLAC audio; `audioExporter` = `null` (no audio) in the video containers. Options:
  `cpuUsage` 75 %, H.264 / WMV / MJPEG `bitrate` "40000k", AAC / AC-3 `bitrate` "300k", audio `numChannels` 2 and
  `timeBase` 48000/1, Hap `numChunks` 16, QuickTime Animation `exportAlpha` true; enum defaults in the table of
  *Enums: never guess the index*.
- **Variables of a `SceneVideoExportTask`**: `name`, `paused`, `progression`, `progressionString`, `status`
  (`SuccessStatus`), `state` (`TaskState`), `relatedFile`, `startTimeSinceEpochMs`, `image` (`OwnedColor2dBuffer`),
  `parameters` (`VideoExportParameters`: `documentToClone`, `rootExportedElement`, `settings`), `renderingContext`
  (`OfflineRenderingContext`), `previousOnAir`. **The settings of an export started from the window are readable on
  its task** after the Ok: `task.parameters.settings` (`SceneVideoExportUserSettings`) -> `fileExporter` -> its
  `audioExporter` / `videoExporter` and their option values (e.g. ProRes `profile`, `colorSpace`, `cpuUsage`).

## Findings of a full mirror of the tree (Node Editor agent, R15, 13-16/11/2026)

Verified while writing an agent that mirrors the whole project tree (every layer, modifier and mask, hand-made ones too)
and writes it back from an external node editor.

**Modifiers, masks, presets**
- **`Transform2dTextureModifier`** is the "Transform 2D" of the modifier menus, applied on top of the layer's own placement:
  `frame.position.x/.y` (canvas fractions, 0.5 = centre), `frame.rotation` (radians), `frame.scale.scaleFactor.width/height`,
  `frame.horizontalFlip`, `frame.verticalFlip`; its eye is `activation`.
- **`DepthOfFieldV8TextureModifier`** is the Depth of Field of the menus; `DepthOfFieldTextureModifier` is the legacy one (kept for
  its presets). Same pattern as `BlurV8TextureModifier`: when a class exists in `V8` and without, the `V8` one is the current menu entry.
- **Modifiers have no `clone()`** (elements do): to move a modifier to another layer, build a new one with the settings read
  from the old. Its eye (`activation`) and its `masks` do not follow by themselves: read them before, write them after.
- **Layer mask image** (`TextureLayerTextureMask.generator`): `ParentInputTextureGenerator` = the "Parent Input" of the UI (the
  layer's own picture), or an `ImageFileTextureGenerator`, a texture generator, a `ReferenceTextureGenerator` to a shared
  element; `generator.modifiers` holds the modifiers between that image and the mask. Write a mask that is already there **in
  place** (same class: its settings; another shape or image: only its `shape` / `generator`): a mask shown in SMODE's mask viewer
  stays shown, while replacing the object sends the viewer back to the Show.
- **SMODE's presets are text files**: `<Smode>\packs\Standard Pack\Presets\<Library>.presets\<Class>.preset` (libraries
  `Default`, `Advanced Presets`), Oil text with a root `presets` = list of `{name, state}`. A modifier's `preset` selector
  (`libraryName`, `presetName`) only records the choice: **setting `presetName` does not apply the preset**. Apply it yourself:
  the values of a fresh `Oil.createObject(cls)` first (SMODE's defaults), then the state's values (skip `label`, `activation`,
  `masks`, `intensity`, `preset`), then write the selector so the UI shows the name.
- A shape of a `GroupShapeGenerator` (its `generators`): `merger` (enum, how it merges with the shapes under it) and
  `mergeOpacity`; a shape's own `FillColor` / `EdgeColor` modifiers override the group's colours.

**Renderers, solo, hidden helpers**
- **SMODE switches a renderer back on a few frames after its layer enters the tree** (insertion, or a clone put in another
  place): a `renderer.activation.set(False)` written in the same call is undone. Write it again 2 and 8 frames later.
- **Hidden helper object**: a 3D object kept only to serve another layer (a collider, an emitter) is hidden with its
  `renderer.activation` off and its own `activation` on. A layer switched off by its eye does not collide with particles; a
  reference to it emits from it either way. The renderer comes back after a setting rebuilds it: write the state again.
- **Solo** (the green arrow of the UI): `element.solo` (`get()` / `set(True)`), on the element and on each parent up to the
  Show; put every previous value back to leave solo. `particlesCount` of a particle layer left out of the render (solo
  elsewhere, eye closed) stays frozen.
- **"No Triangles information in geometry" on a particle layer** after a solo elsewhere: the emitter's position sampler
  (`generator.positions`) stays in error even when the layer is rendered again. Fix: a new sampler of the same class
  (`gen.positions = Oil.createObject(gen.positions.getOilClassName())`) and its settings again (what a change of shape does by
  hand). `liveStatus.toString()` is truncated, `liveStatus.success.get()` holds the whole message.
- `PythonScriptTool` goes in the `tools` of a Scene, of a Compo (`compo.tools`), of a `GroupLayer` or a `Group3dLayer`: a
  Script can live at every level of the tree; `project.tools` holds the project-level ones.

**Particles: rules in full (R15, 15-16/11/2026)**
- Conditions: `AgeParticleCondition` (`threshold` 0..1 of the life), `ColorParticleCondition` (`color`, `tolerance`),
  `CollisionParticleCondition` (`collidables.insert(layer)`, a 3D layer), `RandomParticleCondition` (`eventsPerParticle`),
  `CompositeParticleCondition` (`conditionA`, `conditionB`, `operation`), `NullParticleCondition` (always true). There is no
  group or mask condition: the group is the rule's `groupFilter` (`enabled`, `value`).
- Actions: `AgeParticleAction` (`value`, `incremental`: False sets the age, True moves it on or back), `BounceParticleAction`
  (`restitution`, `restitutionRandom`, `friction`, `traversalChance`, `spread` in radians), `ChangeGroupParticleAction` (`value`,
  `incremental`), `ColorizeParticleAction` (`color`), `EmitParticleAction` (`numParticles`, `lifetime`, `lifetimeRandom`, `speed`,
  `speedRandom`, `inheritParticleSpeed`, `directions`, sub-`actions`), `KillParticleAction`.
- **"Increase Group by 1" inside an `EmitParticleAction` sent the new particles two groups up** (tested 15/11/2026: a rule
  filtered on group 3 caught them, not one on group 2). Give them an absolute group instead (`incremental` False, `value` n).
- Moving an emitter means moving its sampler, not the layer: `PointPositionSampler.placement.position`,
  `PlanePositionSampler.placement.position`, `LinePositionSampler.segment.begin` / `.end`, `SpherePositionSampler.sphere.center`;
  a `BoxPositionSampler` has no position of its own (move the layer).

## Blending modes, video layers, image sequences, shared elements in a Compo (R15, 17/11/2026)

- **Blending modes**: `layer.renderer.blendingMode` on `TextureLayer`, `TextLayer`, `ShapeLayer`; on the element itself for
  a `Group3dLayer` (`passThrough` by default) and a `Scene`. `GroupLayer` (2D group) and `GeometryLayer` have none on the layer, but
  the geometry renderers do (`renderer.blendingMode` of `SimplePoints`, `BoxPoints`, `ThickLines`..., `normal` by default; additive = 12
  `linearDodge`; a script that passed a name there changed nothing, silently, behind its `try`) (R15, 22/11/2026).
  `toString()` gives the name, `get()` the index, **`set()` takes the index only** (`set("multiply")` raises
  `TypeError`). Order (index 0 to 29): `passThrough`, `replace`, `normal`, `dissolve`, `darken`, `multiply`, `colorBurn`,
  `linearBurn`, `darkerColor`, `lighten`, `screen`, `colorDodge`, `linearDodge`, `lighterColor`, `overlay`, `softLight`,
  `hardLight`, `vividLight`, `linearLight`, `pinLight`, `hardMix`, `difference`, `exclusion`, `subtract`, `divide`, `hue`,
  `saturation`, `color`, `luminosity`, `alpha` (checked: 0 passThrough, 2 normal, 5 multiply, 10 screen, 29 alpha).
- **A `Scene` in `passThrough` does not apply its own modifiers** (`scene.modifiers`): they stay in the tree with no
  effect on the picture. The Show (`project.masterScene`) may be `passThrough` (seen so on a project): a tool that puts a modifier on
  the whole Scene first sets it to `normal` (`blendingMode.set(2)`) (R15, 21/11/2026). A Compo layer (`TextureLayer` +
  `Compo`) was `normal` on the same project.
- **Video layer by script**: `TextureLayer` + `VideoFileTextureGenerator` (`file.path`), `transport.player =
  StandalonePlayer()` with `parameters.looping`; `transport.play.trig()` a few frames after the layer is in the tree
  (state then `playing`, `transport.position` in seconds).
- **Image sequences**: SMODE reads a **folder named `<name>@<fps>.imagesequence`** as a video (its own export names it
  so: `ExplosionCartoon@50.imagesequence`). By script: `VideoFileTextureGenerator.file.path` = the folder. The frames
  inside may have any name (checked: `x_00001.png`, `00001.png`, `shot_v2.0001.png`, all read at 256 x 256, playing).
  A plain folder of frames is not read: a tool can rename it to that name (only when it holds the sequence alone:
  every image of the folder becomes a frame) or make a sibling folder of hard links (`os.link`, instant, no space on
  the same drive); renaming changes the fps. A layer reading the folder did not keep it open (renamed while playing,
  R15, 17/11/2026); a layer then given the new path reads it at once.
- **HAP for SMODE (checked, R15, 17/11/2026)**: `ffmpeg -c:v hap -format hap_q|hap|hap_alpha -chunks 8` in a `.mov`,
  width / height padded to multiples of 4 (`pad=ceil(iw/4)*4:ceil(ih/4)*4:0:0:color=black@0`, `format=rgba` first for
  HAP Alpha), sound `-c:a pcm_s16le`: SMODE reads it with `liveStatus` "success" (a 1918 x 1078 H.264 became 1920 x 1080
  HAP Q). An image sequence goes through an `ffconcat` list (`duration 1/fps` per frame). The same media as `.mp4` gets
  the warning "Video (with or without Audio) mp4 support is experimental"; a PNG sequence "The codecs that are supported
  officially by smode are...". SMODE's own exporter defaults to QuickTime + Hap with 16 chunks.
- **Shared elements in a Compo's tools**: not only Show's tools hold `SharedElement(...)` (a plugin may keep its media
  in a sub-Compo's tools). A layer showing one has a `ReferenceTextureGenerator` (named `[[<name>]]` by SMODE);
  `generator.referencer.address.target.get()` is the shared content (compare with `is`). The image inputs of an ISF
  modifier are `OwnedPointer(TextureGenerator)` in its `dynamicVariables`: the same reference test tells which shared
  element each one shows.
- **Walking**: a Compo layer is a `TextureLayer` whose `generator` is the `Compo` (`layers`, `tools`); a
  `SharedElement`'s content is `.content`. `element.sourceElements` is a method (`sourceElements()`).

## OSC input: links driven by OSC messages (R15, 23/11/2026)

- **Device**: an OSC device made in SMODE (Devices, « Create new OSC »: Receive on a local port, Send to a remote one)
  is a `JuceOscControlDevice` in `engine.devices.devices` (`engine` is a global of a Script). `identifier` prints
  `127.0.0.1:6000<->127.0.0.1:5000`; `lastReceivedMessage` (`String`) gives the last message received, e.g.
  `oscReal /a/b/c [0] = 1`: handy to check from a script that a message arrived. `logMessages`, `mute` are `Boolean`s.
- **A link driven by OSC** (made by hand, read by script): a `Link` of a `LinkBank` (Show's tools; the bank's label
  is empty, SMODE shows "Links"). `link.source` is a `SinglePrecisionDeviceLinkSource` (`Single Precision` in the UI):
  - `source.device` is a `ControlDeviceSelector`: `deviceName` (`String`, the device's name in SMODE), `factory`
    (`"Remote Control"`), `address` (`FriendlyNetworkAddress`, `port` 1 by default);
  - `source.controllerIdentifier` is an `OwnedPointer` to an `OscControllerIdentifier`: `path` (`String`, the OSC
    address, chosen freely), `type` (`OscValueType`, `oscReal` for a float), `argumentIndex` (`PositiveInteger`, which
    argument of the message);
  - `OscValueType` choices (index for `set()`): `oscVoid` 0 (a message without argument), `oscInteger` 1, `oscString` 2,
    `oscReal` 3, `oscBlob` 4, `oscColor` 5 (the OSC `r` tag, RGBA). `set(6)` is accepted without error and prints `6`:
    check the index before setting it;
  - `source.lastSetValue`: the last value received (a float for `oscReal`); `source.modifiers`: link modifiers on the
    source side.
  - `link.targets[0]` is a plain `ParameterLinkTarget` (`target` = the variable, `modifiers`), as for every link.
- **Measured**: a UDP message sent from outside SMODE (plain socket, no library) to the device's Receive port reaches
  the target at once; `lastReceivedMessage` and `lastSetValue` show it.
- **A cue's play head**: a link onto `cue.transport.position` (`Seconds`) takes **seconds**, not 0..1 of the cue: a
  4 s cue wants 0..4. Normalising (0..1 → 0..length) needs a modifier on the link, kept in step with the cue's length.
- **Fragile**: deleting the element a link targets deletes the link too; making the element again does not bring it
  back. A script that relies on OSC links has to own them: check them at each pass and make again the missing ones.
- **The device's own settings**: `device.identifier` is a `SocketDeviceIdentifier`: `factory` (`"OSC"`), `receive`,
  `localInput` (`"127.0.0.1:6000"`), `reuseLocalPort`, `send`, `remoteOutput`, `broadcast`. The name given to the device in
  SMODE (the one a link's `device.deviceName` holds) is not a variable of the device; `getFriendlyName()` gives its
  addresses (`127.0.0.1:6000<->127.0.0.1:5000`).
- **Making an OSC link by script** (works, 23/11/2026): `Oil.createObject("Link")`, its `source` an
  `Oil.createObject("SinglePrecisionDeviceLinkSource")` with `device.factory.set("Remote Control")`,
  `device.deviceName.set(<the device's name>)` and `source.controllerIdentifier = Oil.createObject("OscControllerIdentifier")`
  (`path`, `type.set(3)`, `argumentIndex.set(0)`); then its `ParameterLinkTarget`s (modifiers first, `target` last) and
  `linkBank.links.append(link)`. Python wrappers of a variable keep their identity (`lt.target.get() is cue.transport.position`
  is `True` on the next pass), so a sync can compare and leave in place what is right.
- `RemapLinkModifier` is not templated (`RemapLinkModifier(Real)` does not exist): `inputRange` / `outputRange`
  (`Interval`: `begin`, `end`), `inverse`. On a link target it turns an OSC 0..1 into 0..length in seconds for a cue's play head.
- **A cue's transport** (`cue.transport`, `CueTransport`): triggers `reset`, `play`, `pause`, `finalize`, `previous`,
  `next`; `playing` (`Boolean`), `state` (`AnimationState`), `position` (`Seconds`), `length`, `remainingTime`,
  `timeBeforePlay`, `timeBase`. Its play settings (`cue.parameters`, `CuePlayParameters`): `launchMode`
  (`AnimationLaunchMode`: 0 Manual, 1 Restart With Activation, 2 Restart With Intensity, 3 Play With Intensity),
  `resetEvent`, `automateTransport`, `in`, `out`, `targetLength`, `speed` (`SpeedFactor`, 0 accepted), `reverseSpeed`,
  `playMode`, `looping`, `offset`, `syncToTempo`.
- **An outside clock for a cue** (measured, 23/11/2026): a cue left **playing at speed 0** follows the position a link
  writes into `transport.position`, and its function is evaluated there every frame (FunctionCue 4 s, LinearRamp: OSC
  0.25 -> 1 s -> value 0.25; 0.75 -> 3 s -> 0.75). Forward, looping (never stopped by reaching its end), Launch Mode
  Manual (an activation does not restart it): another program can be the clock (pause, restart, back and forth are its own).
- Git Bash trap when testing from a shell: an argument starting with `/` (`/a/b/c`) is turned into a Windows path
  (`C:/Program Files/Git/a/b/c`) before reaching Python: `MSYS_NO_PATHCONV=1`.
- **Value types onto settings** (measured R15, 24/11/2026, messages sent from outside): `oscReal` -> `Percentage` and
  `oscInteger` 1 / 0 -> `Boolean` work as they are.
- **An OSC link onto a `Trigger` fires nothing by itself**: neither a message without value (`oscVoid`) nor an `oscInteger`
  1 held 300 ms then 0 (the `Trigger` of a `Parameter(Trigger)`, whose own `SetConstantLinkModifier` chain works when
  fired by `value.trig()`). Put a **`TrigLinkModifier`** on the link target (no setting of its own): then every
  `oscVoid` message fires it (again and again, not only the first), and an `oscInteger` 1 / 0 pulse fires it too.
- **An OSC link writes only when a message arrives** (measured R15, 24/11/2026): a value set by script after a message
  (a `Boolean` set back to `False`, a `Percentage` changed) is still there a second later; the same message sent again
  writes again (an `oscInteger` 1 puts the `Boolean` back to `True`). So a script may set back a `Boolean` an OSC link
  ticked (a trigger slot). An `oscVoid` message through `TrigLinkModifier` + `SetConstantLinkModifier` (`True`) on a
  `Boolean` target ticks it at every message too.
- **Device link sources that exist** (strings of `api-Oil.dll` / `api-Smode.dll`): `SinglePrecisionDeviceLinkSource`,
  `ValueAndSpeedDeviceLinkSource`, `AVDeviceLinkSource`; no source made for events.
- **Link modifiers that exist** (same strings): `Absolute`, `Clamp`, `Derivative` (`gain`, `bypassModifierAboveDelta`),
  `Disable`, `Divide`, `Dynamic`, `Enable`, `Floor`, `Function`, `Inertia`, `Invert`, `Maximum`, `Minimum`, `Modulo`,
  `Multiply`, `NumberBased`, `Offset`, `Power`, `Remap`, `SetConstant`, `Smooth`, `ToPercentage`, `ToString`, `Toggle`,
  `Trig` (+ `LinkModifier`). List an object's variables with `getNumVariables()` / `getVariableName(i)` / `getVariable(i)`.
- **Cost of receiving** (measured R15, 24/11/2026, a project already at ~50 fps and 145 % load): about 1000 OSC messages
  a second that no link listens to (bundles of ~45 messages, ~90 a second) took it from ~50.4-51.3 to ~47 fps; half the
  bundles, ~48.3 fps. SMODE parses every message it receives: send it only what it uses.
- **Reading the frame rate by script**: `engine.status.frame` (`FrameInformation`): `number` (frame counter), `time`,
  `deltaTime`, `rate` (`FramePerSecond`); two reads of `number` a few seconds apart give the real fps.
  `engine.status`: `cpuConsumption`, `gpuConsumption`, `consumption` (`UnboundedPercentage`, 1.0 = the frame's budget),
  `systemRamUsage`, `currentProjectPath`. `lastReceivedMessage` of the OSC device did not show messages that no link
  listens to (it kept showing the last linked one).

**A new link passes only a change** (observed 01/01/2027). A `Parameter(Percentage)` created by script with a value, linked to a target variable, does not write that value into the target; and an OSC message carrying the same value then changes nothing either. To have a single message arrive, create the Parameter slightly off the value to come (0.002 is enough).

## OSC output: SMODE sends values by itself (R15, 24/11/2026)

- **`OscPacketSender`** (a tool, SMODE's « Osc Packet Sender », read on one made by hand in a Compo's tools): sends one
  OSC message to an OSC device's remote address, with no script. Its variables: `device` (`OscDeviceSelector`:
  `deviceName` = the device's name in SMODE, `factory` `"Remote Osc Control"`, `address`), `address` (`String`, the OSC
  path), `type` (`OscValueType`: 0 void, 1 integer, 2 string, 3 real, 4 blob, 5 color), the values `integerValue`,
  `realValue`, `stringValue`, `colorValue` (`HsvColor`), `blobContent`, `additionalValues`
  (`OwnedVector(OscMessageValue)`: more arguments), `send` (`ConditionalTrigger`: `trig`, `condition`
  (`TriggerCondition`, 1 = « On Change »: sent whenever the value changes), `sendAtActivation`), `runOnServer`.
- The device's remote address is where it goes: a device shown `127.0.0.1:6000<->127.0.0.1:5000` receives on 6000
  and sends to 5000. Link a value of SMODE to the sender's value (a link, no script) and it is sent at each change:
  a program outside SMODE learns it without asking (the number of particles of an emitter, `particlesCount`).
  **Measured, built by script (R15, 24/11/2026)**: `OscPacketSender` appended to a Compo's `tools` (`device.deviceName`,
  `address`, `type` 1, `send.condition` 1), and in a `LinkBank` of the same tools a `Link` whose `source` is a
  `ParameterLinkSource` (`target.set(sim.emissionParameters.particlesCount)`) and whose target is a `ParameterLinkTarget`
  on the sender's `integerValue`: the count arrives as `/address <int>` at the device's remote port, about one message
  per frame while it changes (600 in 10 s at 60 fps), nothing while it does not. No script runs for it.
- **The same `Link` (`ParameterLinkSource` -> `ParameterLinkTarget`) makes one value follow another, no script**
  (measured R15, 24/11/2026): an animated object's `placement.orientation.x` linked to a `PlacementGeometryModifier`'s
  `placement.orientation.x`: equal at every read while it turns. Nine such links (size, position, orientation x y z)
  replace a Python copy at every frame. A link writes when its source changes: copy the value of now once when made.
- `SinglePrecisionDeviceLinkTarget` (a link target with `device`, `controllerIdentifier`, `lastSetValue`) also exists:
  a link writing to a device controller. Not tried yet.

## A setting exposed as a percentage, animated by a cue (R15, 24/11/2026)

Read by script on a setting exposed by hand in the SMODE UI (an object's rotation X, from 0 % = 0° to 100 % = 360°, a
timeline making it turn):

- **The exposed Parameter**: a `Parameter(Percentage)` (`expose` = `True`, empty label) that SMODE put in the **first
  `ParameterBank` of Show's tools** (it may be a bank another tool made: look for it by what it drives, not by its bank).
  Its variables: `activation`, `applyNow`, `editable`, `expose`, `label`, `liveStatus`, `loading`, `modifiers`, `preset`,
  `solo`, `targets`, `value`.
- **Its link to the setting**: one `ParameterLinkTarget` (`target` = the setting, e.g. an `Angle`) whose `modifiers[0]` is a
  `FunctionLinkModifier(Percentage, Angle)`; its `function` a `KeyframeFunction(Percentage, Angle)` with two `keyframes`
  (`Keyframe(Percentage, Angle)`: `position` 0 → `key` 0, `position` 1 → `key` 6.2832, radians). A keyframe has `position`,
  `key`, `inputInterpolator`, `outputInterpolator`, `linkInterpolators`, `priority`. Made by script, set the interpolators
  (`LinearKeyframeInterpolator`) after `linkInterpolators.set(False)`, as for colour gradients.
- **The animation**: a `FunctionCue(Percentage)` (empty label) of an `AnimationBank` whose target is the Parameter's
  `value`, its `ParametricScalarFunction(Seconds, Percentage)` going 0..1 (`LinearRamp`, phase 0.5, period 3 s here). The
  values of the setting stay in the link (0 % / 100 %), the shape and the time in the cue: the project reads well without
  any script.
- **Who owns a variable**: a variable has no owner method. `v.getFriendlyName()` gives its own name (`"Value"` for a
  Parameter's value, `"X"` for a rotation axis), `v.sourceElements()` the elements pointing at it (here the cue's
  `ParameterLinkTarget`), `v.sourcePointers()` their `WeakPointer`s. To find the Parameter, walk the `ParameterBank`s and
  compare `p.value is v` (wrappers keep their identity). `getVariableName` takes an index (`getVariableName(i)`), not
  the variable.

## Known UI bugs

- **Maximised window with the Windows taskbar at the top (R15, 18/10/2026)**: SMODE (a frameless JUCE window) computes its
  client area as if the taskbar did not exist (client at (0,0), 3200x2080 on a 3200x2000 screen whose work area starts at
  y = 80): every click lands 65-80 px away from what is drawn, and UI Automation reports the top bar at y = 2 while the
  window starts at y = 67. A window restored and placed on the work area by hand is fine. Fix outside SMODE: a watcher that
  restores and resizes the maximised window to the work area
  ([smode-maximize-fix](https://github.com/gyomh/smode-maximize-fix)). Cause: Windows 11 with the taskbar moved away from
  the bottom (StartAllBack, ExplorerPatcher) and JUCE, which does not tolerate a taskbar anywhere but at the bottom of the
  screen; not a SMODE bug as such, any JUCE application maximised on such a desktop is affected.
- **Links shown as "Disconnected"** after creation through the API although they really work
  (checked visually, the data flows). Not solved by the creation order. Fix observed: closing and
  reopening the project forces a full reload that fixes the display — a display cache that is not
  recomputed dynamically in a live session.
- **Scale that resets after insertion in the scene**: `ShapeTextureMask.shape.placement.
  scale.size` (circular "Stretch to..." masks) gets recomputed automatically once the document is
  fully installed in the live scene (seen twice, always towards the equivalent of
  500px/resolution). Systematic fix: re-apply these values in a "POST-INSERTION FIXES" block
  executed AFTER `parentElement.layers.append(...)`.
  **Same bug on `ShapeLayer` generators** (`RectangleShapeGenerator` / `CircleShapeGenerator`, R15, 30/10/2026): every
  new shape is back to 500 px a frame or two after insertion, so a fix in the same bridge call is overwritten — re-apply
  the sizes (keep them in a dict keyed by label) in a **later** bridge call.
- **No way to override the displayed label** of a Script parameter — the label is auto-derived
  from the Python variable name (camelCase → Title Case). No `.label`/`setFriendlyName()` in the
  Python SDK for that; the only lever is renaming the variable.
- **`CustomEnumeration` stays empty in the panel** until the script has been RUN (Ctrl+Enter) at
  least once after the first Compile — the population happens in the body of the script
  (statements), not at the declaration.
- **`TimelineCue` (mainAnimation) built off-tree then inserted all at once: layers missing from
  the Timeline panel**, although playback really works (correct data, only the UI does not sync).
  Same family as the `ContentMap.target` bug (see above): Smode does not always notify the UI for
  an object built while its container is still outside the open document's tree. Confirmed fix:
  insert the `Compo` into the scene (`parentElement.layers.append(compoLayer)`) **before**
  creating the `TimelineCue`/calling `.createBlock()`, not after — reproduces the behaviour of
  step-by-step driving in a live session, where the Compo is already in the tree when the
  timeline is built.

## Observed instabilities

Two complete Smode crashes met while building this reference:
1. `Oil.docMe()` called right after handling an object freshly extracted from a vector
   post-append → correlated with a crash, not confirmed as the sole cause.
2. Re-fetching an object right after `append()` then accessing a sub-property (`.placement`) →
   `Access violation - no RTTI data!`, then a complete crash on the next request.

Neither happened when following the [golden rule](#golden-rule-configure-before-adding-never-after)
(configure everything before, never touch afterwards). At this stage, it is the best protection
known.

Two other complete crashes (R15, 06/10/2026), both due to **probing internal enumerations**:
3. `Oil.createObject('ActivationState')` followed by a `dir()` on an `ActivationState` variable.
4. A `.set(0..4)` loop on `ReferenceGeometryLayerUser().referencer.address.location` (freshly
   created).
Rule: never test values of an unknown enumeration. Read the value of an existing object
(`.get()`), then put **that** value back or a known value (e.g. `location.set(1)`).

A fifth crash (R15, 08/10/2026), triggered through the MCP bridge:
5. A `PythonScriptTool` in Launch Mode "At Every Update" added to `masterScene.tools`, then removed with
   `tools.removeAt(i)` in the next call → `ACCESS_VIOLATION` in `juce.dll`. The bridge itself runs in
   `masterScene.tools`, during the Scripts' execution loop.
Rule: set the Script to Manual (`launchMode.set(0)`) in one call, and remove it only in a later call (removing
Manual Scripts never caused trouble).
Same crash, indirect (R15, 19/11/2026): a Script removing a `TextureLayer` whose `Compo` holds, in its `tools`, a Script
At Every Update (a plugin living in its own Compo) crashed SMODE the same way. Before removing any element, look for the
Scripts inside it (its `tools`, its `Compo`'s `tools`, its layers, recursively), set them to Manual, and remove the
element a few frames later (verified: no crash).
Another variant (R15, 21/11/2026): a Script set to Manual and, **in the same frame**, the objects it had built removed
from its Compo (an `IsfFileTextureModifier` from `modifiers`, then a `LinkBank` holding an `AudioSpectrumLinkSource`, a
`ParameterBank` and a `TempoTool` from `tools`) → `ACCESS_VIOLATION` in `api-Oil.dll` ~230 ms later, on a thread of
Oil's worker pool (no Python on its stack), on the 3rd removal (the first two went through). Exact cause not proven.
Measure taken: read at once, remove those objects a few frames AFTER the Script's removal (to be checked).

A sixth crash (R15, 11/10/2026), through the MCP bridge:
6. A loop over the bridge's `globals()` calling `getOilClassName()` on every value → `ACCESS_VIOLATION` in
   `api-Oil.dll`. Among the variables left by earlier calls were wrappers of `ElementTrack` /
   `ElementTrackBlock` destroyed in the meantime by `timeline.elementTracks.clear()`: a Python wrapper does
   not keep its Oil object alive, it dangles.
Rule: never touch a wrapper whose object may have been destroyed (cleared vector/map, removed element); in
the bridge, work inside functions (local variables) and `del` the module-level ones, never scan `globals()`.

A seventh crash (R15, 30/10/2026), through the MCP bridge, no log nor dump:
7. Rebuilding a whole 3D compo in one call (`layers.clear()` of ~40 layers incl. lights whose `target.targetObject`
   pointed at a group of the same tree, `modifiers.clear()`, `cameras.clear()` of the **current** camera, then
   re-creation) worked three times, then killed Smode the fourth time. SmodeLauncher restarted Smode, which
   reopened **another project** (the last one of the previous session), not the document being edited.
Rule (to confirm): for a 3D rebuild, reset the lights' targets and make another camera current in a first call,
clear in a second call, rebuild in a third; or update the existing objects instead of rebuilding.
Note: changes made by script do not mark the document as modified (no `*`, `hasUnsavedChanges` False), so a Ctrl+S
saves them without warning.

An eighth crash (R15, 13/11/2026), through the MCP bridge:
8. `dv["Video Input"].set(Oil.createObject("VideoFileTextureGenerator"))` on an ISF image input that held a
   `VideoInputTextureGenerator` bound to an unreachable NDI source. The same call had worked once a few minutes earlier;
   the second time (after the modifier had been recreated) Smode stopped answering, then closed. 14 minutes of work lost
   (last save). Rule: do not swap the object of an image input of a live shader by script to test something; change
   values, or go through the planned reinstall.

A ninth crash (R15, 20/11/2026), through the MCP bridge:
9. Reading, from the bridge, the Oil wrappers another Script keeps in its own state (a module-level dict of
   `{"obj": layer, ...}` entries, shared through a global): `el["obj"]`, then its `Compo`, `.layers` and `is` comparisons.
   The call failed and Smode restarted a few seconds later. A Script's cache can hold wrappers of objects removed
   since (see crash 6), and the bridge runs during that Script's own updates. Rule: never walk another Script's cached
   Oil objects from the bridge; ask that Script (its own endpoint, its own log), or read the project tree directly.
   A Script whose `sourceCode` was replaced but whose document was not saved comes back with its old code after the crash.

A tenth crash (R15, 22/11/2026), through the MCP bridge:
10. Removing at once (`compo.tools.removeAt(i)`) a `ParameterBank` of 36 Parameters, 4 of them still with
   `targets` towards the variables of a Script deleted a minute before ("Target <Disconnected> has no value" in the
   log) → `ACCESS_VIOLATION` (`rip` = 0) ~0.5 s later in the **interface thread** (stack: `gui-Oil.dll`,
   `gui-Smode.dll`, `api-Oil.dll`, `juce.dll`, no Python). The log and the crash dump are in
   `%APPDATA%\Smode Compose\logs` and `\dumps` (Python's `minidump` module reads the stack at the log's `rsp`).
   Rule: do not remove objects of the open project through the bridge; a plugin that removes its bank empties the
   `targets` first, then removes the bank a few frames later (TV Glitch's order: links first).

An eleventh crash (R15, 22/11/2026), in a plugin Script:
11. A rebuilt Script took back (by its name) a `ParameterBank` that other code removed a few frames later, and kept
   writing `p.value.set(...)` into its Parameters → `ACCESS_VIOLATION` in `juce.dll` (stack: `python312.dll`,
   `Python.dll`, `api-Oil.dll`). Same family as crash 6: a wrapper does not keep its object alive. Rule for a Script
   that keeps wrappers from one frame to the next: check every frame, BEFORE using them, that they are still there (by
   identity: `any(tools[i] is bank ...)`, ids of `bank.parameters`); otherwise forget them without touching them. Never
   take back an object that other code is removing (rename it when it leaves).

A twelfth crash (R15, 01/12/2026), twice, in a plugin Script:
12. A particle Script kept its `ParticlesGeometryGenerator` (and a field's transport) in a `lambda` run a few frames
    later (to start the player). SMODE had destroyed them meanwhile (a Compo plugged again into a plugin's input, rebuilt
    twice in a row) → `ACCESS_VIOLATION` in `Python.dll` ~0.2 s after the build. Rule, deferred calls included: keep
    names, ids or frame numbers, never an Oil object; find it again from the tree when the call runs.

**Find the Python line of a crash.** SMODE's log only says `ACCESS_VIOLATION` in `Python.dll`. Arm Python's
`faulthandler` once per SMODE session (here through the MCP bridge), then reproduce:
```python
import faulthandler, sys
sys._fault_file = open(r"C:/temp/smode_fault.txt", "w")   # must stay open
faulthandler.enable(file=sys._fault_file, all_threads=True)
```
At the crash the file gets every thread's Python stack: the block `Current thread` gives the file and line (checked
on the crash above).

**A player started while nothing shows its Compo** (R15, 01/12/2026): a particle system inside a `SharedElement` that
nothing references yet (an empty deck of a video mixer) can keep its player `ready` after `play.trig()`. Trigger again
until `transport.playing` is seen true, and give the player `parameters.launchMode.set(1)`.

After a crash, Smode may **reopen an old save**: the automatic saves are in
`Documents\Smode Files\<project>.project\.versions` (every 5 min); a text search in the file
(`IconFleche`, the name of an object) tells which one holds the wanted work.

## A masked Uniform built by script: frame and disc (01/12/2026)

- **Size of a generator**: `gen.resolution` is an `InheritableImageResolution`. A new one has `preset` 41 (inherited).
  For a size of its own: `res.preset.set(40)`, `res.linked.set(False)`, then `res.width` / `res.height`. A
  `UniformTextureGenerator` of 351 x 351 in a TextureLayer (scale factor 1) is drawn 351 x 351 pixels in its Compo.
- **Frame (outline of a square)**: `MaskTextureModifier` in `gen.modifiers`, holding a `PlacementTextureMask` with
  `inverse` True. Its `placement.scale` is already a `ScaleFactorPlacement2dScale`: a factor f leaves an edge of
  (1 - f) / 2 of the side on each side. `masks` of a new `MaskTextureModifier` is empty.
- **Disc**: a `ShapeTextureMask`; its `shape` is already a `CircleShapeGenerator` with a `SizePlacement2dScale`
  (`shape.placement.scale.size`, 1.0 x 1.0 = the whole generator). At 1.0 the disc is cut by the sides and does not
  look like a true circle: use 0.95. SMODE resets that new shape to 500 px a frame or two after it enters the project
  (10.0 = 1000 % in a Solid of 50 px): write the size again 2 and 8 frames later. Once written there, changing the
  Solid's resolution keeps the percentage.
- A new Compo's rasterizer resolution is inherited too (`preset` 41).
- All of this can be built and read back on a detached TextureLayer (never added to the project).
- **A layer's opacity in a see-through Compo changes only its alpha** (the colours stay at full strength, straight
  alpha). An ISF shader reading that Compo and keeping `.rgb` only shows no fade until the opacity reaches 0: multiply
  by the alpha (`c.rgb * c.a`) to lay it over black.

## A camera following an object by Links (R15, 01/12/2026)

- Three `Link`s (`ParameterLinkSource` -> `ParameterLinkTarget`) from an object's `placement.position.x / y / z` to
  `camera.placement.target.x / y / z` (`TargetOrientationDistance3dPlacement`): the camera looks at the object however
  it moves, no script. Copy the value once when the link is made. An object inside moved 3D groups has no variable
  giving its place in the Compo (link the group itself instead).
- The camera's `placement.orientation.z` (`Angle`) is its roll.
- A frame with the same edge in pixels on its four sides, from an inverted `PlacementTextureMask`: set the mask's
  `scaleFactor` unlinked, width = 1 - 2e / W and height = 1 - 2e / H.

## Transform 2D modifier, and paths inside a material (R15, 01/12/2026)

- A new `Transform2dTextureModifier` has `wrapModes` on `repeat` (`wrapModes.link` = all, `top` / `bottom` / `left` /
  `right`, `FrameWrapMode`: 0 transparent, 1 black, 2 white, 3 repeat, 4 mirroredRepeat, 5 edge, 6 blurredEdge). On a
  uniform texture, moving, shrinking or turning it then changes nothing that can be seen: set transparent.
- Its `frame.scale.scaleFactor` at exactly 0 shows the image at full size: write 0.0001 instead.
- Values inside a material renderer, reachable by a link (OSC or other): PBR channel colour `<channel>.color`
  (`Uniform3dColorizer`), a generator by UV `<channel>.layer.<setting>`, by triplanar
  `<channel>.texture.textures.texture.<setting>`, its modifiers `...modifiers.<i>.<setting>`, `autoIlluminate`,
  `normalLevel`; Surface renderer `components.0.map.color`, `components.<i>.level`. An object showing a bank material
  has a `ReferenceGeometryLayerUser`: go through `referencer.address.target`.
- A shape mask: `masks.<i>.shape.placement.position.x`, `...scale.size.width`, `...rotation`.

## Image inputs of an ISF shader: what renders and what does not (R15, 05/12/2026)

Measured on an `IsfFileTextureGenerator` with one `image` input, writing its `dynamicVariables` pointer by script, then reading
the log and capturing the Spout output after each change.

| Written in the image input | Result |
|---|---|
| `ImageFileTextureGenerator`, `UniformTextureGenerator` | renders |
| a `Compo` holding **its own** layer with an ISF generator | renders and animates |
| `ReferenceTextureGenerator` to a shared ISF generator | black, `Error: Class without shader source: UniformTextureGenerator` on every frame |
| a bare `IsfFileTextureGenerator` | no error, but the output shows the input generator: the outer shader's settings do nothing |
| a `Compo` holding a `ReferenceTextureGenerator` to that shared generator | no error, the input reads black |
| nothing (`pointer.reset()`) | `Missing type inline for variable ...` once, the shader draws nothing |

- **`liveStatus` stays `success` in all these cases**: only the log (`%APPDATA%\Smode Compose\logs`) says what is wrong.
- **No error is not a success**: check the picture, and that changing a setting changes it.
- To feed a shader with a picture made by other layers, an **ISF modifier** (`inputImage`) placed on that layer is the usual way.
- `generator.file.reload` is a `Trigger`: call `.trig()` (it is not callable).
- `dynamicVariables` may hold a transport entry (`StandalonePlayableCueTransport`) without `friendlyName` nor `get()`: use
  `getFriendlyName()` and guard `get()`.
- On a `TextureLayer`, `layer.modifiers` and `layer.generator.modifiers` are **the same vector**: walking both lists
  every modifier twice.
- `getUniqueIdentifier()` raises a `TypeError` from Python (no conversion for `juce::Uuid`): compare objects with `is`.

## Geometry modifiers and masks on a generator, standalone players of the noises (R15, 12/12/2026)

Checked on throwaway objects (create, set, append), then on a live composition (all statuses in success, 60 FPS held).

- **Where they live.** A `GeometryLayer`'s `generator.modifiers` (OwnedVector of geometry modifiers) holds them, on any generator
  (`GridPointsGeometryGenerator`, `HelixGeometryGenerator`, a primitive...). Each has `activation`, `label`, `intensity` and `masks`
  (`OwnedVector(GeometryMask)`). `ActivationState.set(False)` reads back as `2`. Putting an id in the label (`"Displace [abc123]"`)
  is a cheap way to find a modifier again.
- **Classes.** Oil lists no classes: the names below were found with `Oil.createObject(name)` in a `try/except`. The 33
  `*GeometryModifier` found: Transform3d, Boxify, Demultiply, Displace, PositionNoise, Quantize, SetPosition, Spherify,
  TransformTriangles (the "Distort" menu), Colorize, ColorizeFunction, ColorizeTextureLayer, Opacity, PointAttributes, Scale,
  ScaleFunction, Rotate, Placement, UVTransform, UVCameraMapping, UVMapping, Repeat, Instantiate, Mirror, Group, RandomPoints,
  EmitParticles, Compute, MotionLines, ExtrudeShape, SolidifyPath, Triangulate, ConnectPoints. Their plain settings come out of a
  walk of `getVariableName` on a fresh object (a Displace: `intensity`, `normalsSmoothing`, `distance`; its map is a nested object).
- **Connect Points on a points generator, in one layer.** A `ConnectPointsGeometryModifier` in a grid's `modifiers` (defaults:
  `operatorMode` 0 = replace, `distance` 0..0.1, `maximumLinesCount` 1e6, `segments` 1) and, as the layer's renderer, a
  `GroupGeometryLayerUser` holding a `SimplePointsGeometryRenderer` and a `ThickLinesGeometryRenderer`: the points and the lattice
  show together. A grid's default is size 1, precision 10 (spacing 0.1, 11 points a side): a max distance of 0.12 joins the axis
  neighbours, 0.15 the face diagonals (0.1414) too. `distance` is an `Interval(PositiveMeters)`: begin <= end, each bound clamped by
  the other, so set the end first when raising both.
- **Geometry masks.** 16 classes `*GeometryMask`: Random, Linear, Sphere, Cylinder, Box, Depth, Normal, Fresnel, Noise, Color,
  TextureCoordinate (its `coordinate` choice makes the four menu entries Horizontal / Vertical / Angle / Radius Texture Coordinate),
  Age, Group, Velocity, Function, TextureLayer. The menu's "Noise 2d" is not a class: it is a `TextureLayerGeometryMask` (`generator`: a
  texture generator, `horizontal` / `vertical`: geometry masks) with a noise texture. All have `blendingMode`, `opacity`, `inverse`.
  Append with `modifier.masks.append(mask)`.
- **`NoiseGeometryMask`.** `noise` (a `ProcessedNoiseFunction`): `scale.x/y/z/linked` (1, 1, 1, True), `anchor.x/y/z` (0.5),
  `seed.value` and `seed.incrementAtActivation`, `fractalize` 1, `octaves` 1, `frequencyMultiplier` 0.5, `absolute` False,
  `brightness`, `contrast`, `gamma` 0. `noise.function` is a `PerlinNoiseFunction` object; assigning
  `Oil.createObject("SimplexNoiseFunction")` swaps it (only these two classes found).
- **The standalone player of a noise.** `NoiseGeometryMask`, `NoiseTextureGenerator`, `NoiseTextureMask` and
  `WhiteNoiseTextureGenerator` have a `transport` (`StandalonePlayableCueTransport`: triggers `reset`, `play`, `pause`,
  `finalize`, `previous`, `next`; `playing`, `state`, `position`, `length`; `player`, an `OwnedPointer(StandalonePlayer)`).
  **Made by script, `player` is None and the noise stays still.** A hand-made one has a `StandalonePlayer` with
  `parameters.launchMode` 1 (restart with activation), `speed` (`SpeedFactor`) 1.0, `looping` True, `playMode` 0. Give it one
  (`pl = Oil.createObject("StandalonePlayer")`, `pl.parameters.launchMode.set(1)`, `transport.player = pl`) and trig `play` a few
  frames later (a trig in the same frame is lost); `pause.trig()` pauses. The speed is a plain variable, so an OSC link can
  drive it: from a modifier, `masks.<i>.transport.player.parameters.speed`.

## A curve's points, and the rectangle of a Placement mask (R15, 12/12/2026)

- **The points of a curve generator cannot be read back.** `generator.positions` is a `Vector3Buffer`: no size, no indexing,
  no method that returns its values, and it is `None` on a detached generator. A program that needs the path of a curve has to
  compute it again from the generator's settings.
- **`PlacementTextureMask`.** Its `placement` is a `Parametric2dPlacement`: `position.x` / `.y`, and a `scale` of class
  `ScaleFactorPlacement2dScale` with `scaleFactor.width` / `.height`. `scaleFactor` is `linked` by default, so the two follow
  each other: set `scaleFactor.linked` to False before writing a width and a height of their own.

## Hiding a 3D layer, and a Link that follows a point moved by OSC (R15, 16/12/2026)

Observed on a live composition, the output checked picture by picture.

- **A switched-off renderer of a `GeometryLayer` is still drawn.** Seen with a `SurfaceGeometryRenderer`:
  `layer.renderer.activation.set(False)` reads back inactive (`get()` is 2) and the object stays in the output. What hides it
  is `layer.renderer.opacity.set(0.0)`; particles born on a Reference to its generator go on being emitted.
- **A `NullLayer` has a place and no geometry**, so it cannot be a surface to emit from. Its position can still drive
  something: an OSC link writes `null.placement.position.x|y|z`, and a `Link` whose `ParameterLinkSource` reads those same
  variables copies them to a particle simulation's `PointPositionSampler.placement.position`. The second link follows the
  first: the particles are born at the Null as it moves.
- **A 2D placement scale has no uniform factor.** `ScaleFactorPlacement2dScale` holds `scaleFactor.width`, `.height` and
  `.linked` only: a single "scale" has to multiply width and height.

## Curves in the XY plane, an age step on a particle force, what a bridge keeps (R15, 16/12/2026)

- **Curve generators are drawn in the XY plane.** `RectangleGeometryGenerator` and `CircleGeometryGenerator` face the
  camera with no rotation; 90° about X lays them flat (XZ). The mesh `PlaneGeometryGenerator` is the other way round (born
  in XZ). A program that computes a curve's path itself has to use the same plane.
- **A particle force has no particle-group filter, it has `masks`.** `GravityField`, `TurbulenceField`, `VortexField`,
  `AttractorField` and `FrictionField` take geometry masks (`GroupGeometryMask` is a group of masks, not a group of
  particles). To make a force act from a given age: a `FunctionGeometryMask` whose `mask` (a
  `TextureCoordinateGeometryMask` by default) is replaced with an `AgeGeometryMask`, `function.shape` a
  `SquareFunctionShape`, and in `function.parameters`: minimum 0, maximum 1, **period = 2 x age** (a `Percentage` that
  takes more than 1), phase 0.5, wrapMode 0 (clamp). For an upper limit, a second one with `inverse` True and
  `blendingMode` 2 (multiply). SMODE compiles it into the particle update shader.
- **The MCP bridge keeps what you read.** Its code runs in one persistent namespace: a variable holding an element still
  references it after the call. Removing such an element later crashed SMODE (access violation in its interface; the
  likely cause, not proven). Read inside a function that returns text only.
- **Removing an element from a script may crash SMODE's interface** (seen twice, 16/12 and 18/12/2026, same stack: a call
  to a null address in `gui-Oil.dll` / `gui-Smode.dll`, no Python on the faulting thread): once after deleting a Null, once
  right after moving texture modifiers (a copy at the new place, then `removeAt` of the original). Cause not established.
  Save before reordering or deleting from a script.

## A curve written by script, an ISF generator with many inputs and colours, what an OSC link costs (R15, 23/12/2026)

Observed on a live composition, the output and the frame rate checked.

- **A `FunctionSplineGeometryGenerator` takes its points from a function of keys.** `generator.function` is a
  `KeyframeFunction(Percentage, Position3d)`: each key is a `Keyframe(Percentage, Position3d)` with `position` (0..1), `key.x` /
  `.y` / `.z`, `linkInterpolators` False and a `LinearKeyframeInterpolator` as `inputInterpolator` and `outputInterpolator`.
  Create the function with `Oil.createObject`, append the keys, then `gen.function = fn`: the new function replaces the old one,
  nothing has to be removed. 512 keys take about 45 ms to build. For a closed curve write one key more than points (the last
  equal to the first, positions i / n), `closed` True and `precision` the number of points. Setting a key's `key.x` on a live
  function updates the curve at once.
- **Writing the keys 30 times a second is far too much.** One OSC link per key variable (32 keys x 2 axes at 30 Hz) took the
  output from 60 to 33 frames per second; 128 keys at 60 Hz made SMODE unresponsive for tens of minutes (about 2.6 cores busy,
  the MCP bridge and the Script's port not answering), even after the sender had stopped. Do not move a curve's keys per frame.
- **What an OSC message costs grows with the number of OSC links in the project.** Measured with 48 links on one ISF
  generator: 1440 messages a second cost 3 % of the frames; 2900 a second left 19 frames per second; 144 links with about 1700
  messages a second froze SMODE for minutes (back in about three minutes once the sender was stopped). Rule of thumb that held:
  messages per second x number of links, under about 50 000. An OSC bundle (several messages in one datagram) is accepted.
- **`DisplaceGeometryModifier` does not move a curve.** With a `FunctionGeometryMask` (any coordinate) on it, a
  `CircleGeometryGenerator` stayed as it was: a curve gives it no usable normals. A `Transform3dGeometryModifier` (`translation.z`)
  with a `FunctionGeometryMask` does move the points of a function spline, per point, and the mask's
  `function.parameters.phase` changes the pattern: modifiers and masks are compiled into the vertex shader (the log shows
  `ApplyTextureMaskVertexModifier<modifier = ..., mask = CompositeGeometryMask<...>>`), so animating them costs nothing.
  `FunctionGeometryMask.mask.coordinate` is an enumeration: 0 horizontal, 1 vertical, 2 angle, 3 radius, 4 x, 5 y, 6 z.
- **Linked sides (`FrameSidesLink`): a write on one side goes to the sides it is linked to.** The `RadialTextureMask`'s `feather` has `top`,
  `bottom`, `left`, `right` and `link` (0 none, 1 leftRight, 2 topBottom, 3 leftRightAndTopBottom, 4 all, the default). Measured on a throwaway
  object: with `all`, `feather.top.set(0.6)` gave 0.6 on the four; then `left.set(0.3)` gave 0.3 on the four; with `leftRightAndTopBottom` the pairs
  follow each other; `none` writes one side only. Changing `link` itself does not change the values. So writing the four sides one after the other
  with old values (0.61, 0, 0, 0) ends with 0 everywhere in `all`: the last write wins. `ellipse.size.linked` does the same for `width` / `height`
  (width = 500 gives height = 500). Tools that store each side apart must keep them as SMODE links them. (24/12/2026)
- **No `%` on a negative integer in an ISF shader.** GLSL leaves `int % int` undefined when an operand is negative: `((i % n) + n) % n` to wrap an
  index (`i = -1`) gave a wrong value on the GPU, and the points around the start of a closed curve (neighbour = index -1) got a wrong tangent,
  so a spike at the seam (the normals of the first samples turned by 30 to 60 degrees; reproduced offline with moderngl, gone with
  `i - n * int(floor(float(i) / float(n)))`). A generator whose layer is not active (not shown in the Show) keeps its old `fragmentShader` after
  `file.reload.trig()`; it is read again when it becomes active. (24/12/2026)
- **An ISF generator keeps the source it has read, even when its file changes, and even for a NEW generator on the same path.** Measured: the
  file rewritten, then a new `IsfFileTextureGenerator` on the same path: its `fragmentShader` still held the OLD source (compared by length and
  by a marker in the text). `generator.file.reload.trig()` (the `Reload` trigger of the `FileReference`) read the file again, and every
  generator of that file got the new source at once (the reference is shared). Read the source back with
  `str(gen.fragmentShader.get())`. In an ISF, `isf_FragNormCoord` has its y UP in SMODE: a `1.0 - y` made a curve come out upside down
  (checked with an asymmetric letter F drawn in 3D and in the shader on the same Compo, the 2D one upside down). (24/12/2026)
- **A `FunctionGeometryMask` on a curve: do not use its default inner mask's Angle.** `FunctionGeometryMask.mask` is an
  `OwnedPointer(GeometryMask)`, a `TextureCoordinateGeometryMask` by default (`coordinate`, `wrapMode.negative/positive`), and the
  texture coordinates of a curve are not usable: with `coordinate` = angle on a circle moved sideways by `Transform3d`, one half of
  the circle moved more than the other, with a tear at the seam, whatever `repetitions` / `phase` (measured on the Spout output, red
  circle, 14 px lines). Horizontal and vertical gave the same weights as each other. **Replace the inner mask**:
  `mk.mask = Oil.createObject("LinearGeometryMask")` (`segment.begin` / `segment.end`, `Position3d`, default (0,0,0) -> (0,1,0): the
  value goes from 0 at A to 1 at B, in space, projected on the segment) gives a clean wave along an axis (A = (-1,0,0), B = (1,0,0),
  `function.parameters.repetitions` = 3, animated `function.parameters.phase`: the displaced curve showed the same teeth on its top and
  bottom arcs, travelling). The shape of the function is replaceable too: `mk.function.shape = Oil.createObject("TriangleFunctionShape")`
  (classes found: `LinearRampFunctionShape` (default: a sawtooth, a tear at each tooth), `SineFunctionShape` (an eased ramp: `easeIn` /
  `easeOut`, still a sawtooth), `TriangleFunctionShape` (continuous: the right one for a wave), `SquareFunctionShape`,
  `NoiseFunctionShape`). `function.parameters.wrapMode` (`FunctionWrapMode`): 0 clamp (default), 1 repeat, 2 mirroredRepeat; clamp or repeat
  changed nothing with a fixed phase. (24/12/2026)
- **`ComputeGeometryModifier` has no code variable**: its variables are the usual ones plus `tools` (an empty
  `OwnedVector(Tool)`) and `masks`. `Oil.docMe(object)` prints the methods and the variables tree of an object's class (it
  wants an object, not a class name).
- **The inputs of an `IsfFileTextureGenerator` are its `dynamicVariables`.** They are empty for a moment after the generator is
  made (the shader is read later), and `getFriendlyName()` gives the input's name with a capital first letter (`x0` is `X0`).
  249 inputs worked. Writing one from a script costs about a microsecond. SMODE reloads an ISF file that changes on disk, but a
  changed list of inputs needs a new generator. Compile errors are in the SMODE log (`error C...` lines) and in
  `LastFailedShader.sglsl`.
- **A `"TYPE": "color"` input is an `HsvColor`** with `red`, `green`, `blue` and `alpha` (straight, 0..1): set the four, and a
  Parameter / ColorRamp link can drive it like any other colour. A shader whose second pass reads the first one: a `FLOAT`
  target with `WIDTH` and `HEIGHT` and no `PERSISTENT` works (read it with `IMG_NORM_PIXEL` in the next pass); a `PERSISTENT`
  float target keeps its values from one frame to the next (`TIMEDELTA`, `FRAMEINDEX`).
- **The Spout output can stay black while SMODE runs at 60 frames per second.** Seen after the unresponsive episode above: the
  frame rate was normal, a white solid layer changed nothing, and a second Spout receiver also read black. Cause not found.
  Seen again on 24-28/12/2026, with no unresponsive episode before it: the sender listed as `SPOUT` reported 384 x 216 and no
  pixel, whatever the layers. The way around it is the window capture (`PrintWindow(hwnd, hdc, 2)` on the "Smode" window,
  see "Checking visually"): a white solid in the viewer gives the area to crop, which stays the same from one capture to the next.

## Gaussian splats, TempoTool phase, shader inputs right after opening (R15, 01/01/2027)

**Gaussian splats** (plugin `GaussianSplat`): a `.ply` or `.splat` file goes in a `Scene3dFileGeometryGenerator`, drawn by a `GaussianSplatGeometryRenderer`.

- Renderer properties: `displaySplats`, `useHarmonics`, `harmonicsIntensity`, `useLowPass`, `lowPassIntensity`, `autoIlluminate` (0..1), `opacity`, `blendingMode`, `linesScale`, `backToFront`, `isSorted`, `useWindowSpace`.
- The example shipped with SMODE sets `depthBuffer.write` to `False`.
- SMODE warns that splats need blending in sRGB space to be correct: set the Compo's gamma to linear.
- Geometry modifiers work on the splats. `.spz` files are not listed by the file picker.

**`TempoTool.positionInMeasure.get()`** is a value from 0 to 1 (`toString()` shows it as a percentage). Multiply by `beatsPerMeasure` and take the integer part for the current beat.

**Right after a project opens**, the `dynamicVariables` of an ISF modifier may not exist yet: looking one up by name raises `KeyError`. A Script that links to shader inputs has to check that they are all there and try again later.

## A video's player, and a loop made with a timeline (R15, 02/01/2027)

**A video file's player** (`VideoFileTextureGenerator.transport.player = Oil.createObject("StandalonePlayer")`), settings in `player.parameters`:

- `speed` (`SpeedFactor`, 1.0) and the in / out points take effect **while it plays**.
- `in` and `out` are `Option(Seconds)`: they have no `set()`. Write `.value.set(seconds)` then `.enabled.set(True)`. `in` is a Python keyword: `getattr(parameters, "in")`.
- SMODE keeps `in` <= `out`: writing an `in` past the `out` point clamps it.
- `generator.transport.position` can be read and written (seconds) and `transport.length` is the media's length. Both are 0 until the file is read, a moment after its path is set.
- `generator.frameBlending` is a plain `Boolean`.

**A seamless loop with a crossfade, nothing computed while it plays** (the method of Vincent Le Moigne's "Auto Video Loop"): a Compo with two layers of the same video, their players set to `None` so that the timeline drives them, and a looping `TimelineCue` as `compo.mainAnimation`.

- `_, block = timeline.createBlock(layer)`, then `block.footage.position.automateTransport.set(True)`, its `in` / `out` (media seconds), `block.position.set(t)` and `block.length.set(d)`.
- Fade: `block.footage.intensity.fadeOut.enabled.set(True)`, `.value.length.set(seconds)`.
- `timeline.parameters.speed` changes the speed of the whole loop.
- Once the blocks are made, replace the timeline by its clone (see the fragile tracks above), and `transport.play.trig()` in a later call.
- `timeline.elementTracks` is a map: `for key in tracks: tracks[key].blocks`.

## The MCP bridge (reminder)

Smode offers no official API for external control. The only path is a home-made bridge
([smode-mcp](https://github.com/gyomh/smode-mcp)): a Smode Script in Launch Mode **"At Every
Update"** (not Manual) starts a local HTTP server, which drops the requests into a
`queue.Queue()` + `threading.Event()` — the Oil code must run on Smode's main thread (running it
directly in the HTTP thread causes a total deadlock, confirmed through `netstat -ano`,
connections stuck in `CLOSE_WAIT`). `_EXEC_NAMESPACE = globals()` shared between all the calls →
persistent REPL-like behaviour, variables stay available from one call to the next.

**Bridge in a Compo document** (R15, 30/10/2026): when the open document is a `.compo` (not a project), `script.project`
raises `AttributeError`; `script.parentElement` is the Compo and `script.document` a `Document(TextureGenerator)`. A Compo
document is evaluated on its own (no Content Map target needed for its timeline and shapes to play). To run a long build
script kept on disk without filling the shared namespace: `ns = {"Oil": Oil, "script": script};
exec(open(path, encoding="utf-8").read(), ns)`.

**Reading values every frame from the bridge** (R15, 30/10/2026): replacing `_processQueue` in the namespace had no
effect (never called), but the request queue object persists and its `empty()` is called every frame: swap
`_SMODE_MCP_REQUEST_QUEUE` for a proxy whose `empty()` first runs a sampler (try/except) then delegates
(`__getattr__` -> the real queue). Samples (e.g. timeline position + parameters) are taken on the main thread at the
render rate, in sync with the timeline (no frame offset). Put the real queue back afterwards and drop the wrappers of
sampled objects before deleting them. Same trick for an automatic benchmark (toggle a layer, wait ~25 frames, average
`frame.rate` over ~40 frames).

**Security of an HTTP server launched from a Script** (found while writing
[smode-server-http](https://github.com/gyomh/smode-server-http)): listening on `127.0.0.1` is not
enough. A browser adds the `Origin` header to any cross-site request, **even towards 127.0.0.1**:
a visited site can send a `POST` `application/x-www-form-urlencoded` (the format of Chataigne's
HTTP module) that executes code in Smode (CSRF). For any endpoint that executes code: refuse the
requests carrying an `Origin` or a `Host` outside the list (DNS rebinding), unless a valid token is
given; only enable CORS on the endpoints without execution. Use a `ThreadingHTTPServer` so that a
slow request does not block the others. **Do not read Oil parameters (`script.host`,
`script.port`) from a secondary thread**: read them in the main thread and pass them as arguments
to the thread.

### Monitor 70 / LED / screen compo lessons (R15, 31/10/2026)

- **Black solid behind the screen compo**: a Compo shown on a 3D screen has a transparent background; the FBX body shows through. Put an opaque black Solid layer at the bottom of the compo.
- **Cameras live in `comp.cameras`** (not layers/tools): `comp.cameras.append(cam)`, then in a later call `cam.makeCurrent.trig()`.
- **A material reached through a MaterialBank + `ReferenceGeometryLayerUser` may not be applied** to a given layer (the colour never changed). For something that must visibly react, put a direct `SurfaceGeometryRenderer` on the GeometryLayer.
- **Animating `autoIlluminate`/diffuse level of a lit material is not visible** when the colour stays lit by ambient/other lights: key the **colour** of the texture instead. `UniformTextureGenerator.color` (HsvColor) is keyable: `tr, kf = tc.createKeyframe(u.color, t, False)`. `createKeyframe` returns `(track, key)`.
- **Deleting a parameter's owner (e.g. a material) deletes its parameter tracks automatically.** There is no API to delete a single track, and `parameterTracks.clear()` crashes Smode.
- `transport.play` / `transport.pause` are Triggers: `.trig()`. After a crash the saved document may be an old version: save often.
- `AmbientLight` (intensity, `diffuse.color`), `PlaneGeometryGenerator` (size.width/height; rotate x by -pi/2 for a floor).

---

## Class catalogue

[CLASSES.md](CLASSES.md) lists 94 classes with their 1079 plain settings as read on fresh objects in SMODE R15 (path,
Oil class, default, enumeration choices, presets available): the texture modifiers of the menus (`...TextureModifier`),
the texture masks, the texture generators, the 3D colour sources of a PBR channel, the geometry generators, `NullLayer`
and `GroupShapeGenerator`. Generated by the Node Editor's agent (`catalog` task: `Oil.createObject` on a throwaway
object, variables walked two levels deep); to extend it, add a class there and run the generator again.

## Related projects

Smode Scripts and tools built with this reference (all under
[github.com/gyomh](https://github.com/gyomh)):
[smode-mcp](https://github.com/gyomh/smode-mcp) (MCP bridge), [smode-server-http](https://github.com/gyomh/smode-server-http),
[smode-selection-reader](https://github.com/gyomh/smode-selection-reader), [smode-ik-rig](https://github.com/gyomh/smode-ik-rig)
(IK Rig + IK Deform), [smode-clear-script-cache](https://github.com/gyomh/smode-clear-script-cache),
[smode-vizualiser](https://github.com/gyomh/smode-vizualiser), [smode-oscilloscope](https://github.com/gyomh/smode-oscilloscope),
[smode-trace-writer](https://github.com/gyomh/smode-trace-writer), [smode-light-setup](https://github.com/gyomh/smode-light-setup),
[smode-orbit-camera](https://github.com/gyomh/smode-orbit-camera), [smode-new-scene](https://github.com/gyomh/smode-new-scene),
[smode-streamdiff-ctrl](https://github.com/gyomh/smode-streamdiff-ctrl).

## What a lookup made at each frame costs (R15, 01/01/2027)

Measured in one Script: finding a modifier, listing its 45 or so `dynamicVariables` by `getFriendlyName()` and scanning the tools of a Compo cost about **0.7 ms** when done at every frame. Reading 8 bank parameters and looking for their bank costs about 0.2 ms. None of these objects can safely be kept between frames, so the way to pay less is to look less often (one frame in 3 is invisible for a value that only follows).

## Contributing

This reference is built from real use, not from reading official docs (which do not exist at this
level of detail). If you find a different behaviour, an extra trap, or a better method: open an
issue or a PR with the Smode Compose version you tested. Please mention if a point of this
reference has become obsolete after a Smode Tech update.
