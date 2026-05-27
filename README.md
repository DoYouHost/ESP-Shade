# ESP-Shade

ESP32-C3 based window shade / blind controller firmware built with
[ESPHome](https://esphome.io/). Part of the DoYouHost project family —
shares its CI pipeline (build → pre-release → R2 → beta → production)
with [`DoYouHost/workflows`](https://github.com/DoYouHost/workflows).

## Hardware

- **Target board:** ESP32-C3 (`esp32-c3-devkitm-1`)
- **Framework:** ESP-IDF

## Project layout

| File | Purpose |
| --- | --- |
| [`project.yaml`](./project.yaml) | Project metadata read by CI workflows |
| [`esp32-shade.yml`](./esp32-shade.yml) | ESPHome entry-point YAML |
| [`version.txt`](./version.txt) | Current firmware version |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release notes |
| [`static/`](./static/) | GitHub Pages landing site |

## Building

A commit whose message starts with `BUILD:` (or a manual run of the
**Build and Pre-release** workflow) compiles the firmware, uploads it
to Cloudflare R2 under the `beta` channel and creates a GitHub
pre-release.

## Installation

Pre-built firmware can be flashed directly from the browser via the
[GitHub Pages landing site](https://doyouhost.github.io/ESP-Shade/)
using ESP Web Tools.

## Configuration

The ESPHome YAML pulls shared building blocks from
[`DoYouHost/ESPHomeTemplates`](https://github.com/DoYouHost/ESPHomeTemplates)
(basic, debug, beta/prod update channel, wifi info). Project-specific
substitutions (API key, OTA password, manifest URLs, AP fallback
credentials) live in [`esp32-shade.yml`](./esp32-shade.yml).
