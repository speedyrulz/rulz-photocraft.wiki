# Features

Every screenshot here is the real app working on public-domain art. Exact coverage against Photoshop is tracked in the [parity assessment](https://github.com/speedyrulz/rulz-photocraft/blob/main/docs/target-app-parity.md).

## Adjustment layers

![Monet's Impression, Sunrise with Levels and Vibrance adjustment layers and the Histogram panel](https://raw.githubusercontent.com/speedyrulz/rulz-photocraft/main/docs/images/photocraft-adjustments.jpg)

*Impression, Sunrise*, Claude Monet, 1872

Adjustment layers keep every edit live, so your original pixels never change. Stack them, mask them to an area, reorder them or turn them off.

There are 16 adjustments, which also apply directly to pixels. They include Curves with per-channel editing, Levels with a live histogram, Black & White, Channel Mixer, Gradient Map, Photo Filter, Selective Color and Color Lookup (`.cube`, `.3dl`, `.look`).

You also get Shadows/Highlights, Replace Color, Match Color, HDR Toning, Desaturate, Equalize, and Auto Tone, Contrast and Color.

## Layers

- Groups, clipping masks, and pixel and vector masks
- Solid, gradient and pattern fill layers
- Live smart objects, with smart filters and lossless transforms and warps
- Multi-layer selection with align, distribute and link
- Alpha channels and Quick Mask
- 27 Photoshop blend modes plus six Paint.NET variants
- Opacity and fill, locks, color labels and a layer kind filter
- Merge, flatten, rasterize, Layer via Copy/Cut and Paste Into

## Layer styles

![The Layer Style dialog editing an Outer Glow on a type layer over the Earthrise photograph](https://raw.githubusercontent.com/speedyrulz/rulz-photocraft/main/docs/images/photocraft-layer-styles.jpg)

*Earthrise*, William Anders / NASA, 1968

Drop Shadow, Inner Shadow, Outer and Inner Glow, Bevel & Emboss, Satin, Stroke, and Color, Gradient and Pattern Overlay all stay live on any layer, including type. You can copy styles between layers, hide all effects at once, and open styles straight from your PSDs.

Patterns come from a library: the built-ins, **Edit › Define Pattern**, and `.pat` import and export.

## Selections

![An elliptical selection on Vermeer's Girl with a Pearl Earring, used as a mask so only the face keeps its color](https://raw.githubusercontent.com/speedyrulz/rulz-photocraft/main/docs/images/photocraft-masks.jpg)

*Girl with a Pearl Earring*, Johannes Vermeer, c. 1665

Use marquees, lassos and the Magic Wand for precision, or Quick Selection, Object Selection and Select Subject to let the computer do the tracing. Select and Mask refines fine edges like hair.

You can feather, expand, contract, smooth, grow and reselect, and turn any selection into a layer mask, a vector path or a shape. Smart selection runs on your own machine, with no cloud or account.

## Type

![A headline being edited on the canvas over Bierstadt's Among the Sierra Nevada, with the Character and Paragraph controls open](https://raw.githubusercontent.com/speedyrulz/rulz-photocraft/main/docs/images/photocraft-type.jpg)

*Among the Sierra Nevada, California*, Albert Bierstadt, 1868

Point and paragraph text are edited right on the canvas, with Character and Paragraph controls for font, weight, size, leading, tracking, alignment and color. Type layers stay editable, take layer styles, and round-trip through PSD.

## Vectors

![A lotus badge built from shape layers over Monet's Water Lilies, with the path's anchor points selected](https://raw.githubusercontent.com/speedyrulz/rulz-photocraft/main/docs/images/photocraft-vector.jpg)

*Water Lilies*, Claude Monet, 1906

Rectangle, Ellipse, Triangle, Polygon, Line and the Pen, Freeform Pen and Curvature Pen tools make resolution-independent shape layers, with gradient fills and dashed, aligned strokes.

Combine shapes by unite, subtract, intersect or exclude. Keep paths in the Paths panel, use them as vector masks, or stroke and fill them.

## Filters

![The Twirl filter previewing live inside an elliptical selection on Van Gogh's The Starry Night](https://raw.githubusercontent.com/speedyrulz/rulz-photocraft/main/docs/images/photocraft-filters.jpg)

*The Starry Night*, Vincent van Gogh, 1889

Filter dialogs preview live on the canvas, through your selection. Run a filter on a smart object and it stays editable: change, hide, reorder or mask it at any time.

| Group | Examples |
|---|---|
| Blur | Gaussian, Box, Motion, Radial, Surface, Smart, Lens, Shape |
| Blur Gallery | Tilt-Shift, Iris, Field, Spin, Path |
| Distort | Twirl, Wave, Ripple, Displace, Shear, Zig Zag |
| Stylize | Oil Paint, Wind, Extrude |
| Render | Clouds, Fibers, Lens Flare, Lighting Effects |
| Other | Sharpening, Reduce Noise, Pixelate |

For more, install some [plug-ins](Plug-ins).

## Transform

![Free Transform handles around a rotated print of Ansel Adams' The Tetons and the Snake River, with the History panel beside it](https://raw.githubusercontent.com/speedyrulz/rulz-photocraft/main/docs/images/photocraft-transform.jpg)

*The Tetons and the Snake River*, Ansel Adams, 1942

Free Transform handles scale, rotate, skew, distort and perspective, plus exact rotations, flips and Transform Again. Full history, Toggle Last State and the History Brush let you step back through your work.

## Brushes and tools

The brush engine covers Shape Dynamics, Scattering, Texture, Dual Brush, Color Dynamics, Transfer, Brush Pose, Wet Edges, Build-up and Smoothing, driven by pen pressure, tilt, rotation and direction. You can save brush presets and use Define Brush from Selection.

There are 68 tools, listed in the [README](https://github.com/speedyrulz/rulz-photocraft#what-it-does).

## Color

RGB, Grayscale, CMYK and Lab documents work at 8, 16 and 32 bits per channel. Color management is real ICC, including:

- Embedded profiles
- Assign and Convert to Profile, with all four rendering intents and black point compensation
- Soft proofing (⌘Y) and Gamut Warning (⇧⌘Y)

## Export

![The Export As dialog over Klimt's The Kiss, with a preview and an estimated file size](https://raw.githubusercontent.com/speedyrulz/rulz-photocraft/main/docs/images/photocraft-export-light.jpg)

*The Kiss*, Gustav Klimt, 1907–1908

Export As sets format, quality, transparency and scale, with a preview and a file-size estimate. Quick Export saves a PNG in one click. See [File Formats](File-Formats) for everything else.

## Everyday essentials

Image and Canvas Size, Crop and Trim, Reveal All, **Edit › Fill** and Stroke, Copy Merged, Paste in Place, guides, rulers, grid and snapping, Actions that record and replay, and a command palette.

## Biggest gaps

The largest missing areas are AI and generative features, some tools, depth in typography and pro workflows, and compatibility with Photoshop's own plug-ins. See [known gaps](https://github.com/speedyrulz/rulz-photocraft/blob/main/docs/gaps.md) for the full list.
