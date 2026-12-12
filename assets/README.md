![Atlas](public-png/atlas-banner.png)

# Atlas brand assets

The original globe, latitude ellipse, meridian, stem and base retain their geometry and stroke widths. The original Arial wordmark `ATLAS` and `Personal Life Assistant` subtitle are preserved. Only the artwork colors change.

## Palette

Software orange `#FF7037`; gradient `#FFC17E` → `#FF7037` → `#EF5429`; dark ink `#111820`; white `#FFFFFF`.

## Variants

| Asset | Appearance |
| --- | --- |
| `atlas-banner.svg` | Approved 1600 × 400 orange banner |
| `lockup/lockup-horizontal.svg` | Original logo on orange |
| `lockup/lockup-vertical.svg` | Stacked logo on orange |
| `*-transparent.svg` | Dark artwork, transparent background |
| `*-dark.svg` | White artwork on dark ink |
| `*-light.svg` | White artwork, transparent background |
| `*-monochrome.svg` | Black artwork, transparent background |
| `symbol/symbol.svg` | Dark original globe |
| `symbol/symbol-color.svg` | Orange globe for neutral backgrounds |
| `avatar/profile.svg` | Dark globe on orange |
| `favicon/` | Orange favicon, ICO and black Safari mask |
| `social/` | Open Graph 1200 × 630, Apple 180, Android 192/512 |
| `atlas-master.svg` | Overview of logo and symbol sizes |

SVG files live in `public-svg/`; PNG exports live in `public-png/`. Horizontal PNGs: 2000 × 480; vertical: 1200 × 1200; symbols/avatar: 1024 × 1024; wordmarks: 1600 × 400; favicon: 256 × 256; master: 2000 × 2000. All 24 SVG variants have PNG exports. Transparent variants preserve alpha.

## Regeneration and validation

From the canonical assets repository, with Python and `rsvg-convert` on PATH:

```sh
python scripts/build-atlas.py
python scripts/build-atlas.py --sync
python scripts/build-atlas.py --check --sync
```

The dedicated generator only updates Atlas. `--sync` copies artwork into `atlas-system/atlas/assets` and the organization profile. Original artwork and the approved banner are preserved in `sources/`. Do not rebuild this package with the older shared `normalize-assets.py` generator.

Validation checks the original globe geometry, SVG syntax, PNG dimensions, ICO payload and byte-identical copies. Illustrations and sample dashboard values in the banner are conceptual.
