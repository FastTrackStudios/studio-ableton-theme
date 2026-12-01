# studio-ableton-theme

A flat, low-contrast look for every view of [Studio](https://github.com/FastTrackStudios/studio), in the style of Ableton Live: the track panel, the arrangement (items, automation and comping lanes), the mixer, the MIDI editor, and the transport and progress bars. It is [Frame](https://github.com/FastTrackStudios/frame) documents implementing Studio's theme spec (spec 2: every token set), with a dark and a light theme. It stands on its own: a folder of readable files, no code, nothing that points back into Studio.

It's a look-alike in style only. Nothing in it is taken from Ableton or from the theme it was measured against: no logos, icons, fonts, images or other files. Its type is Inter, which every Frame renderer bundles. Ableton and Ableton Live are trademarks of Ableton AG; this pack is not affiliated with or endorsed by them.

<!-- gallery -->
## Gallery

Every picture is drawn by Studio's own views (the showcase: `just theme-gallery <this folder>` in a Studio checkout); regenerate rather than edit.

<p align="center"><img src="gallery/ableton/arrangement.png" width="960" alt="The arrangement, Dark"></p>

### Track panel (TCP)

| Dark | Light |
|---|---|
| <a href="gallery/ableton/tcp.png"><img src="gallery/ableton/tcp.png" width="480" alt="Track panel, Dark"></a> | <a href="gallery/ableton-light/tcp.png"><img src="gallery/ableton-light/tcp.png" width="480" alt="Track panel, Light"></a> |

### Arrangement

**Arrangement**

| Dark | Light |
|---|---|
| <a href="gallery/ableton/arrangement.png"><img src="gallery/ableton/arrangement.png" width="480" alt="Arrangement, Dark"></a> | <a href="gallery/ableton-light/arrangement.png"><img src="gallery/ableton-light/arrangement.png" width="480" alt="Arrangement, Light"></a> |

**Arrangement with automation**

| Dark | Light |
|---|---|
| <a href="gallery/ableton/arrangement-with-automation.png"><img src="gallery/ableton/arrangement-with-automation.png" width="480" alt="Arrangement with automation, Dark"></a> | <a href="gallery/ableton-light/arrangement-with-automation.png"><img src="gallery/ableton-light/arrangement-with-automation.png" width="480" alt="Arrangement with automation, Light"></a> |

**Arrangement with comping lanes**

| Dark | Light |
|---|---|
| <a href="gallery/ableton/arrangement-with-comping-lanes.png"><img src="gallery/ableton/arrangement-with-comping-lanes.png" width="480" alt="Arrangement with comping lanes, Dark"></a> | <a href="gallery/ableton-light/arrangement-with-comping-lanes.png"><img src="gallery/ableton-light/arrangement-with-comping-lanes.png" width="480" alt="Arrangement with comping lanes, Light"></a> |

**Arrangement with tempo and time signature changes**

| Dark | Light |
|---|---|
| <a href="gallery/ableton/arrangement-with-tempo-and-time-signature-changes.png"><img src="gallery/ableton/arrangement-with-tempo-and-time-signature-changes.png" width="480" alt="Arrangement with tempo and time signature changes, Dark"></a> | <a href="gallery/ableton-light/arrangement-with-tempo-and-time-signature-changes.png"><img src="gallery/ableton-light/arrangement-with-tempo-and-time-signature-changes.png" width="480" alt="Arrangement with tempo and time signature changes, Light"></a> |

### Mixer

| Dark | Light |
|---|---|
| <a href="gallery/ableton/mixer.png"><img src="gallery/ableton/mixer.png" width="480" alt="Mixer, Dark"></a> | <a href="gallery/ableton-light/mixer.png"><img src="gallery/ableton-light/mixer.png" width="480" alt="Mixer, Light"></a> |

### MIDI editor

| Dark | Light |
|---|---|
| <a href="gallery/ableton/midi-editor.png"><img src="gallery/ableton/midi-editor.png" width="480" alt="Midi editor, Dark"></a> | <a href="gallery/ableton-light/midi-editor.png"><img src="gallery/ableton-light/midi-editor.png" width="480" alt="Midi editor, Light"></a> |

### Transport and progress bar

| Dark | Light |
|---|---|
| <a href="gallery/ableton/transport-and-progress.png"><img src="gallery/ableton/transport-and-progress.png" width="480" alt="Transport and progress, Dark"></a> | <a href="gallery/ableton-light/transport-and-progress.png"><img src="gallery/ableton-light/transport-and-progress.png" width="480" alt="Transport and progress, Light"></a> |

### Arrangement, gesture by gesture

*Not yet:* the showcase's clip of each gesture, in this pack's themes.

**Sizes.** Each still is drawn at the size below and shown at 480 px wide (click for full size):

- `tcp.png`: 343×644, at most 35 KiB
- `arrangement.png`: 1280×800, at most 91 KiB
- `arrangement-with-automation.png`: 1280×800, at most 83 KiB
- `arrangement-with-comping-lanes.png`: 937×51, at most 3 KiB
- `arrangement-with-tempo-and-time-signature-changes.png`: 1280×800, at most 92 KiB
- `mixer.png`: 1280×800, at most 24 KiB
- `midi-editor.png`: 1280×800, at most 28 KiB
- `transport-and-progress.png`: 1280×360, at most 11 KiB

<!-- /gallery -->

## Themes

| Theme | Mode |
|---|---|
| `ableton-light` | the mid-grey look: arrange `#a8a8a8`, rows `#b6b6b6` / `#adadad`, strips `#8d8d8d`, black type |
| `ableton-dark` | the same hues and controls on dark greys |

Both are the same documents in two modes (`pack.styx`).

## How it was measured

The visual reference is MyDaw, a third-party REAPER theme styled after Live. Its palette and layout were read for colours and proportions only; every part here is drawn again as vector Frame parts, and none of its images or files are in this repository.

- **Colours** from its palette: the rows, the arrange ground, black text and waveforms, the red edit cursor and black play cursor, the teal selection, the meter (green, yellow at the top, red over).
- **Proportions** from its layout: 15 px tall buttons and fields, 25 px wide buttons, an 80 px mixer strip, a 12 px meter down the track header's right edge, the fader's pointer at the meter, the name at the strip's foot.
- **Controls** from its art: the amber activator bar (grey when muted), heavy black **S**, record dot and **Fx** glyphs on flat grey faces with a one-pixel dark outline, blue solo `#3873ff`, red-orange arm `#ff563f`, cyan input monitoring, cyan-filled volume and pan fields, and the pan knob's cyan arc from the top over a thick dark track, with a pointer and a mark above it.

## What it looks like

- **Flat greys, one step apart**, every edge a one-pixel outline. No gradients, glows or shadows.
- **A fixed clip palette** of sixteen hues (`clip.0`…`clip.15`). A track's own colour snaps to the nearest, on its clips, its name box and its strip's name.
- **Compact, bold type**: Inter at 10 px for names, 8–11 px for glyphs and readouts.
- **The track header**: row one is the name in a box of the track's colour, then the activator (carrying the track's number), solo and arm. Row two, on a tall enough track, is the output field, **Fx**, and the volume and pan fields. A meter runs down the right edge.
- **The mixer strip**, top to foot: **Fx**, the output field, input monitoring, the gain, the fader pointer beside a two-bar meter in a dark well, the pan knob, the activator with solo and arm stacked beside it, and the name on the track's colour.
- **The activator is lit while the track plays** and goes grey when it's muted, so `$mute` is the grey. The views' own painters use the same token, so every mute in Studio reads the same way.

## Files

| File | What it draws | Used by |
|---|---|---|
| `themes/ableton/tokens.frame` | every token of spec 2 (colours, type, spacing, radii, track colour rules, each area's colours), in `dark` and `light` | every view |
| `themes/ableton/controls.frame` | the shared controls: `mute` (the activator), `solo`, `arm`, `monitor`, `phase`, `pan` (the knob), `pan.field`, `volume`, `fx`, `routing` | every view |
| `themes/ableton/tcp.frame` | `tcp.row`, the track header | arrangement |
| `themes/ableton/strip.frame` | `mcp.strip`, `mcp.rackback`, `mcp.step` | mixer |

The rails, the FX rack and the MIDI editor have no page here yet, so the views draw them natively in this pack's colours.

Studio's views draw every area natively from this pack's tokens. Its pages (`tcp.row`, `mcp.strip`, …) are kept for the views that draw a pack's own pages, which Studio's rewritten views don't yet.

## Use

Put this folder in Studio's themes directory (`<data dir>/studio/Themes`, or the config's `themes`, or `STUDIO_THEMES`) as `ableton` or `studio-ableton-theme`; Studio's `just themes` fetches it there at the commit Studio pins. Then choose a theme while Studio runs:

```text
workspace.set_theme {"theme": {"pack": "ableton", "theme": "ableton-light"}}
```

Check it with the theme kit's command, from a Studio checkout:

```sh
cargo run -p theme --bin daw-theme -- check <this folder>   # against the spec
cargo run -p theme --bin daw-theme -- audit <this folder>   # every token set, text readable, track colours told apart, meters in order
```

The gallery is drawn by Studio's own views (`just theme-gallery <this folder>` in a Studio checkout).

## Licence

GPL-3.0-or-later.
