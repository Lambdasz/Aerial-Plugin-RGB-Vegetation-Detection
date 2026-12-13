# RGB Vegetation Detection

An Aerial Analytics Platform plugin that extracts a vegetation mask from RGB drone imagery and
reports green coverage. It supports the ExG, ExR and VARI indices and runs as a Rust binary.

- **Plugin ID:** `rgb-vegetation-detection`
- **Version:** 1.2.1
- **Runtime:** Rust binary (`bin/main`), no Python

## Install

1. Download `rgb-vegetation-detection-1.2.1-<os>-<arch>.zip` from the
   [release page](https://github.com/Lambdasz/Aerial-Plugin-RGB-Vegetation-Detection/releases/tag/v1.2.1).
2. In the app, open **Plugin Manager**, choose **Install plugin**, and pick the ZIP.
3. Run the health check; the plugin should report *healthy*.

## What it does

The plugin computes a per-pixel vegetation index (ExG by default, or ExR / VARI), thresholds it into
a binary mask, and writes the mask, a tinted overlay and coverage statistics. Parameters:

| Parameter        | Meaning                                              |
| :--------------- | :--------------------------------------------------- |
| `method`         | `exg`, `exr` or `vari`                               |
| `threshold_value`| Index threshold; empty uses the method default       |

Image bounds follow the platform order: `image_bounds`, the AOI, the app footprint
(`metadata.bounds`), then GPS plus GSD. Geometry comes from the shared `aap-geo` crate.

Outputs are `result.yaml`, `mask.png` and the detection overlay, plus metrics such as green
coverage and the mean green value.

## Command line

```bash
./bin/main --healthcheck
./bin/main --input payload.yaml --output result.yaml
```

The health check prints JSON and exits 0 or 1. A run prints `PROGRESS:{json}` lines, writes
`result.yaml`, and exits 1 with `status: failure` on error.

## Build from source

This repository contains the plugin source used for the release. Build it from an
[Aerial Analytics Platform](https://github.com/Lambdasz/Aerial-Analytics-Platform) checkout: the
crate uses the shared `crates/aap-geo` path dependency and the `plugins:build` script, so a clone of
this repository alone cannot build.

```bash
git clone https://github.com/Lambdasz/Aerial-Analytics-Platform.git
cd Aerial-Analytics-Platform
npm run plugins:build
```

## License

GNU General Public License v3.0 or later. See [LICENSE.md](LICENSE.md).
