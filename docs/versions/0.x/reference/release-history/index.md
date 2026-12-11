---
title: Release History
description: Every MatchBox release with its date and changelog.
icon: phosphor-duotone:clock-counter-clockwise
order: 3
---

Every stable MatchBox release, newest first. Each version links to its changelog. The source of truth is [CHANGELOG.md](https://github.com/ortus-boxlang/matchbox/blob/main/CHANGELOG.md) in the repository and the [GitHub releases](https://github.com/ortus-boxlang/matchbox/releases) page.

For install commands and download locations, see [releases and downloads](../releases.md). To move between versions, use `mvm install <version>` and `mvm use <version>`.

| Version | Date | Highlights |
| --- | --- | --- |
| [0.14.0](v0-14-0.md) | Unreleased | Module bundles (`.bxb`): install compiled modules into a finished native app, module resources, and modules in WebAssembly. |
| [0.13.0](v0-13-0.md) | 2026-11-10 | `Application.bx` around scripts and classes, mappings, a class as the program, classes in other files, and Native Fusion with a prebuilt MatchBox. |
| [0.12.0](v0-12-0.md) | 2026-10-22 | BoxLang CLI argument parity (breaking: options go before the script), `DateTimeFormat` parity, `--eval`, SQLite datasources, and a large batch of language fixes. |
| [0.11.0](v0-11-0.md) | 2026-10-02 | Hundreds of new BIFs, async APIs, watcher lifecycle, ESP32 HID, non-blocking HTTP, and one full CLI per platform. |
| [0.10.2](v0-10-2.md) | 2026-09-24 | Patch release: default IO, HTTP, crypto and CLI BIFs in standalone runner stubs. |
| [0.10.1](v0-10-1.md) | 2026-08-31 | Patch release: `getTempDirectory()` separators and BoxLang string parsing. |
| [0.10.0](v0-10-0.md) | 2026-08-25 | Expanded BoxLang compatibility, async runtime APIs, watchers and ESP32 HID. |
| [0.8.0](v0-8-0.md) | 2026-06-09 | No changelog published. |
| [0.7.0](v0-7-0.md) | 2026-06-09 | No changelog published. |
| [0.6.3](v0-6-3.md) | 2026-04-18 | No changelog published. |
| [0.6.1](v0-6-1.md) | 2026-04-18 | No changelog published. |
| [0.6.0](v0-6-0.md) | 2026-04-17 | No changelog published. |
| [0.5.0](v0-5-0.md) | 2026-03-18 | Built-in web server, `.bxm` templates, module system, Cranelift JIT and ESP32 firmware. |
| [0.4.0](v0-4-0.md) | 2026-03-18 | No changelog published. |
| [0.3.0](v0-3-0.md) | 2026-03-10 | System and CLI BIFs. |
| [0.2.0](v0-2-0.md) | 2026-03-07 | BoxLang prelude, tree-shaking, cross-compilation, Java interop and `runAsync`. |
| [0.1.0](v0-1-0.md) | 2026-03-04 | First release: runner stubs, classes and interfaces, Native Fusion, garbage collector. |

There is no 0.9 release. Releases 0.4.0, 0.6.0, 0.6.1, 0.6.3, 0.7.0 and 0.8.0 shipped without a changelog.
