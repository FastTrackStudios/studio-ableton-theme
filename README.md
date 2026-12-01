# studio-ableton-theme

A flat, low-contrast look for every view of [Studio](https://github.com/FastTrackStudios/studio), in the style of Ableton Live: the track panel, the arrangement (items, automation and comping lanes), the mixer, the MIDI editor, and the transport and progress bars. It is [Frame](https://github.com/FastTrackStudios/frame) documents implementing Studio's theme spec (spec 2: every token set), with a dark and a light theme. It stands on its own: a folder of readable files, no code, nothing that points back into Studio.

It's a look-alike in style only. Nothing in it is taken from Ableton or from the theme it was measured against: no logos, icons, fonts, images or other files. Its type is Inter, which every Frame renderer bundles. Ableton and Ableton Live are trademarks of Ableton AG; this pack is not affiliated with or endorsed by them.

<!-- gallery -->
## Gallery

Drawn by the views themselves on the view bench's song (`just gallery`); regenerate it rather than editing it.

<img src="gallery/ableton-dark/playing.png" width="480" alt="Dark: the song playing"> <img src="gallery/ableton-light/playing.png" width="480" alt="Light: the song playing">

| | Dark (`ableton-dark`) | Light (`ableton-light`) |
|---|---|---|
| **Track panel**<br>Folders, track numbers and names, mute, solo, arm, the input and FX fields, a selected track | <a href="gallery/ableton-dark/tcp.png"><img src="gallery/ableton-dark/tcp.png" width="172" alt="Track panel, ableton-dark"></a> | <a href="gallery/ableton-light/tcp.png"><img src="gallery/ableton-light/tcp.png" width="172" alt="Track panel, ableton-light"></a> |
| **Arrangement**<br>The whole song: ruler, regions and markers, items, the edit cursor, a selected item | <a href="gallery/ableton-dark/arrangement.png"><img src="gallery/ableton-dark/arrangement.png" width="480" alt="Arrangement, ableton-dark"></a> | <a href="gallery/ableton-light/arrangement.png"><img src="gallery/ableton-light/arrangement.png" width="480" alt="Arrangement, ableton-light"></a> |
| **Arrangement, automation**<br>The bass's volume and pan envelopes, each in its own lane under the track | <a href="gallery/ableton-dark/arrangement-automation.png"><img src="gallery/ableton-dark/arrangement-automation.png" width="480" alt="Arrangement, automation, ableton-dark"></a> | <a href="gallery/ableton-light/arrangement-automation.png"><img src="gallery/ableton-light/arrangement-automation.png" width="480" alt="Arrangement, automation, ableton-light"></a> |
| **Arrangement, comping lanes**<br>The vocal's two takes on its lanes and the comp's areas outlined across them (the view draws the lanes in the track's row for now) | <a href="gallery/ableton-dark/arrangement-comping.png"><img src="gallery/ableton-dark/arrangement-comping.png" width="480" alt="Arrangement, comping lanes, ableton-dark"></a> | <a href="gallery/ableton-light/arrangement-comping.png"><img src="gallery/ableton-light/arrangement-comping.png" width="480" alt="Arrangement, comping lanes, ableton-light"></a> |
| **Mixer**<br>Every strip: folders, faders, pans, meters, the FX slots, names and numbers | <a href="gallery/ableton-dark/mixer.png"><img src="gallery/ableton-dark/mixer.png" width="480" alt="Mixer, ableton-dark"></a> | <a href="gallery/ableton-light/mixer.png"><img src="gallery/ableton-light/mixer.png" width="480" alt="Mixer, ableton-light"></a> |
| **Transport and progress**<br>The transport bar over the song's progress bar: sections, what has played, tempo and meter | <a href="gallery/ableton-dark/transport.png"><img src="gallery/ableton-dark/transport.png" width="480" alt="Transport and progress, ableton-dark"></a> | <a href="gallery/ableton-light/transport.png"><img src="gallery/ableton-light/transport.png" width="480" alt="Transport and progress, ableton-light"></a> |
| **Arrangement, phone**<br>The arrangement at a phone's width | <a href="gallery/ableton-dark/arrangement-phone.png"><img src="gallery/ableton-dark/arrangement-phone.png" width="195" alt="Arrangement, phone, ableton-dark"></a> | <a href="gallery/ableton-light/arrangement-phone.png"><img src="gallery/ableton-light/arrangement-phone.png" width="195" alt="Arrangement, phone, ableton-light"></a> |

**Sizes.** Each still is drawn at its window's size and shown at half that side by side (whole when a pack has one theme); click one for full size:

- `tcp.png`: 344×480, at most 35 KiB
- `arrangement.png`: 960×540, at most 62 KiB
- `arrangement-automation.png`: 960×540, at most 58 KiB
- `arrangement-comping.png`: 960×440, at most 51 KiB
- `mixer.png`: 960×540, at most 28 KiB
- `transport.png`: 960×380, at most 20 KiB
- `arrangement-phone.png`: 390×844, at most 65 KiB
- `playing.png`: 480×270, 16 frames at 4 a second (an animated PNG), at most 317 KiB

**Not drawn yet** (the old gallery had them):

- The MIDI editor (drum lanes, piano roll, controller lanes, a sung take, stacked lanes, its menu): the rewrite has its view model (whose hues are this pack's tokens) and no editor view yet.
- The FX view's mix phases and macros: no FX view yet.
- The mixer's inserts and Signal rack units, live (performance) strips, meters frozen at chosen levels: the mixer draws its own strip; a pack's Frame pages (`mcp.strip`, `rack.unit`) aren't drawn by the views yet, nor a meter held at a level.
- Track states one by one (solo-safe, polarity, FX bypassed or missing, several selected): the bench's song has no such tracks yet.
- The ruler across tempo and meter changes: the ruler is spaced by the first tempo.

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

The gallery is drawn by Studio's own views (`just gallery <this folder>` in a Studio checkout).

## Licence

GPL-3.0-or-later.
