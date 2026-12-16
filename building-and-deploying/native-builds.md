---
title: Native Builds
description: Package a BoxLang application as a standalone executable for a desktop or server.
icon: phosphor-duotone:cpu
---

Build a standalone executable with the MatchBox runner and your compiled BoxLang code. The destination does not need a separate MatchBox installation or Java for ordinary BoxLang execution.

## Build for the current host

```sh
matchbox --target native my_app.bxs
./my_app
```

On Windows, run `my_app.exe`. Use `--output <path>` before the source file to choose a different output name.

Package from `.bxs` or `.bxm` source. A `.bxb` file is already compiled bytecode and is run directly, not repackaged by `--target native`.

## What is in the executable

MatchBox combines a prebuilt runner, called a stub, with the application's bytecode, called the payload. BoxLang still runs on the VM; it is not translated into machine code by this packaging step.

Where the payload sits depends on the operating system, so that code signing keeps it: a section named `.mbpay` in a Windows executable, a segment named `__MATCHBOX` in a macOS one, and the end of the file on Linux. See [Sign a native executable](#sign-a-native-executable).

Binary size depends on the runner, enabled features and application. Host integrations and native modules can add dependencies of their own.

## Running a native executable

Pass script arguments directly to the executable:

```sh
./my_app first second --name=bob
```

Read them with `cliGetArgs()`. Use `cliExit(n)` to set an exit code; an unhandled runtime error exits with a failure status.

The executable reads `~/.matchbox.env` and the `.env` in the directory where it runs, every time it starts. Nothing from your `.env` files is built in. On first run it creates its [MatchBox home](../reference/configuration.md#runtime-home) (`~/.matchbox`) on the machine it runs on; set `MATCHBOX_HOME` to put it elsewhere.

## Build for another platform

One `matchbox` builds for five platforms:

| Platform | Runner file |
| --- | --- |
| `linux-x86_64` | `runner-linux-x86_64` |
| `linux-aarch64` | `runner-linux-aarch64` |
| `macos-x86_64` | `runner-macos-x86_64` |
| `macos-aarch64` | `runner-macos-aarch64` |
| `windows-x86_64` | `runner-windows-x86_64.exe` |

```sh
matchbox --list-platforms
matchbox --target native --platform linux-aarch64 my_app.bxs --output my_app
```

`--list-platforms` shows where each runner comes from:

```text
PLATFORM        RUNNER
linux-x86_64    embedded (host)
linux-aarch64   cached (1.0.0+123)
macos-x86_64    downloads on first use
...
```

Every `matchbox` includes the runner for its own platform. The first build for another platform downloads that runner from the MatchBox [downloads](https://downloads.ortussolutions.com/ortussolutions/matchbox/) site, checks it against the sha256 in the release's `version.json`, and keeps it in the [MatchBox home](../reference/configuration.md#runtime-home) under `runners/`. The runner must come from the same release as `matchbox`, so a `matchbox` built from source cannot download one.

Without network access, download the runner file from the release and name it:

```sh
matchbox --target native --runner ./runner-linux-aarch64 my_app.bxs --output my_app
```

`--runner` reads the platform from the runner's header. Adding `--platform` is optional, and an error when it names another platform. Without `--output`, a Windows build is named `my_app.exe`.

`--target` takes `native`, `wasi`, `wasi-http`, `wasm`, `js` and `esp32`. A Rust target triple is not a target for a program build; `--build-module` still takes one.

A build for another platform cannot use [Native Fusion](native-fusion.md) or native modules built from source, because they compile Rust for the machine that builds them. Modules that ship prebuilt libraries for the destination platform work.

Test the artifact on its destination operating system and architecture. Native libraries must match that platform too.

## Sign a native executable

Sign the executable that `matchbox` produces, not the runner.

- **Windows:** `signtool sign` signs the headers and every section, so the payload in `.mbpay` is covered and stays in place.
- **macOS:** `codesign` signs every segment and rewrites only the end of the file, so the payload in `__MATCHBOX` stays in place. Adding the payload removes the runner's own signature, so the result is unsigned, and Apple silicon will not run an unsigned executable. On a Mac, `matchbox` signs it ad hoc. Elsewhere, run `codesign --force --sign - my_app` or sign it with your certificate.
- **Linux:** nothing signs an ELF executable.

After signing, check that the payload survived without running the program:

```sh
matchbox --verify-payload ./my_app
```

```text
platform: windows-x86_64
payload:  36 KB in PE section .mbpay
status:   ok
```

`--verify-payload` exits with status 1 and says why when the payload is missing or damaged. It does not check the signature; use `signtool verify` or `codesign --verify` for that.

## Rust interoperability

[Native Fusion](native-fusion.md) compiles Rust code into the application alongside BoxLang. It needs Rust, the MatchBox source checkout and the toolchain for the destination target.
