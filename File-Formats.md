# File Formats

## Layered formats

| Format | Support | Notes |
|---|---|---|
| **PSD, PSB** | Read and write | Layers, masks, styles, type and more, including 16 and 32-bit, CMYK and Lab |
| **`.pcraft`** | Read and write | The app's own format, which keeps everything |
| **Layered TIFF** | Read and write | Photoshop's layer data in the TIFF, in either byte order |
| **[OpenRaster](https://github.com/speedyrulz/rulz-photocraft/blob/main/docs/ora.md) (`.ora`)** | Read and write | Layers, groups and blend modes, for Krita, MyPaint and GIMP |
| **[Paint.NET](https://github.com/speedyrulz/rulz-photocraft/blob/main/docs/pdn.md) (PDN3)** | Read only | Editable layers and all 14 blend modes |
| **[GIMP](https://github.com/speedyrulz/rulz-photocraft/blob/main/docs/xcf.md) (`.xcf`)** | Read only | Layers, groups, masks, blend modes, channels and the selection |
| **[Krita](https://github.com/speedyrulz/rulz-photocraft/blob/main/docs/kra.md) (`.kra`)** | Read only | Paint layers, groups, blend modes and transparency masks |
| **Affinity** (`.af`, `.afdesign`, `.afphoto`, `.afpub`) | Read only | Artboards, layers, vectors, text, images and masks. Unsupported parts, such as effects and adjustments, are listed in a warning |
| **SVG** | Read | Opens as shape layers, or places as a vector Smart Object |

## Flat image formats

PNG, JPEG, TIFF, WebP (lossy and lossless), GIF, BMP, TGA, ICO, QOI, PNM, OpenEXR, Radiance HDR and FITS (astronomy images).

Each format keeps the bit depths it supports:

| Format | Depths kept |
|---|---|
| PNG | 8 and 16-bit |
| TIFF | 8 and 16-bit, 32-bit float |
| OpenEXR | Half and full float |
| FITS | 8 and 16-bit, 32-bit float |
| JPEG, WebP and other 8-bit formats | 8-bit. Deeper images are reduced, with an export warning |

The [codec capability matrix](https://github.com/speedyrulz/rulz-photocraft/blob/main/crates/codecs/README.md#capability-matrix-default-build) has the details for each format.

## Formats that need a build option

| Format | Support | How to get it |
|---|---|---|
| **HEIC** | Read only | Build with `--features heif` |
| **AVIF** | Write only | Build with the `avif` feature |

JPEG XL and reading AVIF aren't available.

## How safe are my PSDs?

The PSD code is written from Adobe's public specification and tested against real files.

- **Round trips:** opening and re-saving keeps the render of 307 of the 309 files in the psd-tools test set, and 169 of 170 in a mixed ag-psd and psd-tools set.
- **Unknown data:** anything the app doesn't model yet is carried over instead of dropped.
- **Not byte-identical:** a re-saved file renders the same but isn't an exact copy, because the app rewrites parts of it.

Those test counts come from the original project's README and weren't remeasured for this wiki.

> [!NOTE]
> Treat files from strangers with care, as you would with any app. See [secure file handling](https://github.com/speedyrulz/rulz-photocraft/tree/main/book/src/security).
