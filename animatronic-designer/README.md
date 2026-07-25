# The Prop Shop — Animatronic Build Order

A single-file web page for designing a homemade Halloween animatronic and getting
a real, buildable plan out the other end.

Open `index.html` in any browser. No server, no build step, no internet needed.

## What it does

Pick a theme, a scale, which axes move, which effects fire, and what triggers it.
Everything below rebuilds from those choices:

| Section | What you get |
| --- | --- |
| Rig schematic | Live armature diagram — joints light up per axis, with a "preview the scare" playback |
| The spec | Cost, build hours, height, difficulty, scare rating |
| Bill of materials | Every part, quantity, and ballpark price, grouped by frame / motion / electronics / finish |
| Show sequence | A beat-by-beat cue sheet with real timings |
| Wiring & pin map | Arduino pin assignments for the exact build you configured |
| Starter code | A complete Arduino sketch that runs the sequence above |
| Build directions | Seven phases, ~40 steps, conditional on your choices |
| Shop safety | Adult-supervision items, scaled to what you selected |

Choices persist in `localStorage`. "Print the build order" produces a clean
bench copy (controls and rig are dropped from print). "Copy as text" puts the
whole order on the clipboard.

## Design notes

- Self-contained: no external fonts, scripts, or images. Paper grain is an inline
  SVG data URI.
- Light and dark themes, driven by `prefers-color-scheme` and overridable by a
  `data-theme` attribute on the root element.
- Honors `prefers-reduced-motion` — the scare preview and idle pulse both stop.
- Wide tables scroll inside their own containers; the page body never scrolls
  sideways.

## Safety

The generated plan keeps everything the builder wires at low voltage. Mains-powered
devices (fog machine, strobe, power supplies) stay sealed and plug into an outlet
as manufactured. Cutting, soldering, and power-tool steps are marked `ADULT` and
the safety section grows to match the selected options.
