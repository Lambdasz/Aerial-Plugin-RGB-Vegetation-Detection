# RGB Vegetation Detection

RGB vegetation detection plugin (Module 4) for the Aerial Analytics Platform. It extracts vegetation masks and computes coverage from standard drone RGB imagery, with no NIR or multispectral sensor. Detection uses the Excess Green (ExG), Excess Red (ExR) and VARI indices. Written in Rust in a functional style: pure calculation functions, `Result`-based errors, and side effects only at the I/O edges.

- **Plugin ID:** `rgb-vegetation-detection`
- **Category:** `vegetation`
- **Runtime:** Rust binary (`bin/main`)
- **Platform module:** Module 4

[![Rust](https://img.shields.io/badge/Rust-2021-8B0000?style=for-the-badge&logo=rust&logoColor=white)](https://rust-lang.org/)
[![Cargo](https://img.shields.io/badge/Cargo-build-D2691E?style=for-the-badge&logo=rust&logoColor=white)](https://doc.rust-lang.org/cargo/)
[![Rayon](https://img.shields.io/badge/Rayon-parallel-8B0000?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/rayon-rs/rayon)
[![Module 4](https://img.shields.io/badge/Module-4-D2691E?style=for-the-badge&logo=leaflet&logoColor=white)](https://github.com/Lambdasz/Aerial-Analytics-Platform)
[![Release](https://img.shields.io/github/v/release/Lambdasz/Aerial-Plugin-RGB-Vegetation-Detection?style=for-the-badge&color=8B0000&label=release)](https://github.com/Lambdasz/Aerial-Plugin-RGB-Vegetation-Detection/releases)
[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-D2691E?style=for-the-badge&logo=opensourceinitiative&logoColor=white)](LICENSE.md)

## Table of Contents

<!-- prettier-ignore-start -->
<!-- TOC -->
* [RGB Vegetation Detection](#rgb-vegetation-detection)
  * [Table of Contents](#table-of-contents)
  * [Overview](#overview)
  * [Supported Indices](#supported-indices)
  * [Project Structure](#project-structure)
  * [Build](#build)
  * [Run](#run)
  * [Tests](#tests)
  * [Contract and Validation](#contract-and-validation)
  * [Sibling Plugins](#sibling-plugins)
  * [Copyright & License](#copyright--license)
  * [Contributors](#contributors)
<!-- TOC -->
<!-- prettier-ignore-end -->

## Overview

The plugin reads a YAML payload, opens the photograph, computes the selected index for each pixel, thresholds it into a binary mask, and writes a YAML result with metrics and artifacts.

```text
--input payload.yaml → run_analysis → AnalysisRequest → load_image
  → detect_vegetation → count_green_pixels / analyze_green_pixels
  → generate_mask_artifact / visualize_detection / save_rgb_artifact
  → bounds → result.yaml
```

- **Input and output.** `run_analysis` takes the payload path and the result path. `detect_vegetation` takes `&RgbArray`, a method name and a threshold, then returns `Result<Vec<u8>>`. The mask holds `0/1` during the analysis and is written as a PNG with `0/255`.
- **Mask and artifacts.** The run writes the vegetation mask, a colour overlay and a bounds file so the Map Explorer can place the layer. The full metric and artifact list is declared in [`plugin.yaml`](plugin.yaml).
- **Borrowing and lifetime.** `AnalysisRequest<'a>` borrows data from the `serde_json::Value` owned by the controller. Analysis reads the image and the mask through `&RgbArray` and `&[u8]`.
- **Pure functions and effects.** Calculations use `map`, `fold` and `collect`, with no shared mutable state. File I/O lives in the controller, `image_io` and the manifest reader.
- **Rayon.** Index calculation, thresholding, mask, overlay, pixel counting and green-channel statistics use parallel iterators. Statistics are computed per block and merged in image order, so the result stays the same when the thread count changes.

## Supported Indices

| Method | Formula            | Notes                                              |
| :----- | :----------------- | :------------------------------------------------- |
| `ExG`  | `2G - R - B`       | Default. Strong on green canopies.                 |
| `ExR`  | `1.4R - G`         | Highlights red and senescent material.            |
| `VARI` | `(G - R)/(G + R - B)` | Less sensitive to illumination changes.        |

Threshold defaults come from the method. A `null` threshold uses the method default.

## Project Structure

| File                                    | Purpose                                                                                                                                                                  |
| :-------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `plugin.yaml`                           | Plugin contract with Module 2, plus sample payload and result fixtures                                                                                                   |
| `src/main.rs`, `src/cli.rs`             | Read CLI flags and pass `--input` and `--output` to the controller                                                                                                       |
| `src/controller.rs`                     | Read the payload, call the calculation and I/O steps, write the YAML result                                                                                              |
| `src/payload.rs`                        | Read parameters and metadata. Bounds order: `image_bounds`, AOI, then GPS and GSD                                                                                        |
| `src/domain/analysis.rs`                | Compute ExG, ExR or VARI, threshold into a mask, compute statistics, build the overlay                                                                                   |
| `src/domain/geometry.rs`                | Compute polygon bounds or photo bounds from GPS and GSD                                                                                                                  |
| `src/io/image_io.rs`                    | Open JPEG, PNG or TIFF and save the mask and overlay as PNG                                                                                                              |
| `src/contract_check.rs`                 | Pure input checks copied identically into each RGB plugin: payload parameters against the embedded `plugin.yaml`, and rejection of JPEGs with an incomplete picture      |
| `src/domain/models.rs`, `src/lib.rs`    | Image, statistics and error types, plus the functions used by both binaries                                                                                              |
| `src/io/health.rs`                      | Read the plugin identity and build the `--healthcheck` response                                                                                                          |
| `src/bin/experiment.rs`                 | Test masks from a folder of images with `detect_vegetation`, the same function the controller uses                                                                       |
| `testdata/`                             | JPEG fixtures with complete and incomplete pictures                                                                                                                      |
| `tests/`                                | Integration tests for the CLI contract                                                                                                                                    |

## Build

This repository is the plugin root. Build it here, then copy the binary to `bin/`, the path `plugin.yaml` points to (`bin/` is gitignored).

### Linux / macOS

```bash
cargo build --release
mkdir -p bin
cp target/release/main bin/
```

### Windows (PowerShell)

```powershell
cargo build --release
if (!(Test-Path bin)) { New-Item -ItemType Directory -Path bin }
Copy-Item target\release\main.exe bin\
```

## Run

```bash
# Healthcheck: prints a healthy/unhealthy JSON and exits 0/1
./bin/main --healthcheck

# Analysis: YAML payload in, YAML result out
./bin/main --input <payload.yaml> --output <result.yaml>
```

On a failure the plugin writes `status: "failure"` with the reason in `error`, then exits 1. A failing plugin must never crash the host.

## Tests

```bash
cargo test
cargo fmt --check
cargo clippy --all-targets -- -D warnings
```

## Contract and Validation

`plugin.yaml` follows the Aerial Analytics Platform schema. The `--input` and `--output` files follow the platform payload and result schemas:

```bash
check-jsonschema --schemafile schemas/plugin.schema.yaml plugin.yaml
```

The schemas live in the [platform repository](https://github.com/Lambdasz/Aerial-Analytics-Platform/tree/main/schemas).

## Sibling Plugins

- [RGB Land-Cover Classification](https://github.com/Lambdasz/Aerial-Plugin-RGB-Landcover-Classification)
- [Vegetation Coverage Analytics](https://github.com/Lambdasz/Aerial-Plugin-Vegetation-Coverage-Analytics)
- [Vegetation Condition Analysis](https://github.com/Lambdasz/Aerial-Plugin-Vegetation-Condition-Analysis)
- [Tree Detection](https://github.com/Lambdasz/Aerial-Plugin-Tree-Detection)
- [Plugin Template](https://github.com/Lambdasz/Aerial-Plugin-Template)

## Copyright & License

Copyright © 2026 Lambdaz.

This plugin is licensed under the GNU General Public License v3.0 or later. See [LICENSE.md](LICENSE.md).

## Contributors

<p>
  <a href="https://github.com/muhammadzaini213" title="muhammadzaini213"><img src="https://avatars.githubusercontent.com/u/163093916?s=64&v=4" width="48" height="48" alt="muhammadzaini213"></a>
</p>

Everyone who contributed to this plugin is listed in its [contributors graph](https://github.com/Lambdasz/Aerial-Plugin-RGB-Vegetation-Detection/graphs/contributors). Platform-wide credits are in the [organization profile](https://github.com/Lambdasz) and the [platform repository](https://github.com/Lambdasz/Aerial-Analytics-Platform/graphs/contributors).
