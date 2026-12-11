---
title: Shipping a Module
description: Compile a module to a single sourceless .bxb bundle that an app loads after it was built.
icon: phosphor-duotone:package
---

A module can ship as a folder of source, or as one compiled file: a `.bxb` **module bundle**. A bundle holds compiled code only, so an app that is already built can load it from disk, and the small native runner needs no compiler to do it. Use a bundle when you want users to install plugins into a finished app, or when you do not want to ship source.

!!! info "Added in 0.14.0"
    Module bundles, `--build-module`, `--modules-home` and module resources are new in MatchBox 0.14.0. See the [0.14.0 release page](../reference/release-history/v0-14-0.md).

## The three forms of a module

| Form | What it is | When the app gets it |
| --- | --- | --- |
| Source folder | `ModuleConfig.bx`, `bifs/`, and so on | Compiled into the app when you build it (`--module DIR`) |
| Built-in | A source module embedded in the app | Part of the app, always |
| `.bxb` bundle | One compiled file | Loaded from a folder at startup, after the app was built |

A bundle is the same module, compiled ahead of time. It behaves like the source folder it came from.

## Build a bundle

```sh
matchbox --build-module ./greeter --output greeter.bxb
```

`--build-module` compiles the module in the folder and everything nested in its `modules/` folder, and writes one file. Without `--output` the file is `<module name>.bxb` in the current folder.

| Option | Effect |
| --- | --- |
| `--output <file>` (or `-o`) | Where to write the bundle |
| `--target <triple>` | The platform whose native library goes in (default: this machine). Only matters for modules with a native plugin |
| `--keep-source` | Keep the source text in the bundle. By default it is stripped |
| `--no-resources` | Leave the module's `resources/` folder out |

### What a bundle holds

- The compiled `ModuleConfig.bx`, BIFs, classes and components.
- The module's `resources/` folder, so `resourceRead( "templates/hello.html@greeter" )` works. Pass `--no-resources` to leave it out and keep the file small.
- For a module with a native plugin: the prebuilt library for one target, with its SHA-256, checked when the bundle is built and again when it is loaded.
- Its nested modules, to any depth.

### What a bundle leaves out

- **Source text and build paths.** Error messages still report the file and line, but without the source line. Use `--keep-source` while you debug.
- **Files outside `resources/`.** A bundle has no folder on disk. `--build-module` lists the files it left out, so you can move the ones your code reads at run time into `resources/`.
- **Rust source.** Only the prebuilt library of the chosen target goes in.

### Compatibility

A bundle loads only in the MatchBox version that built it, because compiled code changes between releases. A different version fails with `built with MatchBox 0.14.0, but this is MatchBox 0.15.0; rebuild the module with this version`. Rebuild and republish the bundle for each MatchBox release you support.

## Where an app finds installed modules

Tell the app where to look when you **build** it:

```sh
matchbox --target native --modules-home bxrig/modules --output bxrig app.bxs
```

At startup the app loads every `*.bxb` file in that folder. A relative path is taken from the user's configuration folder, so `bxrig/modules` means:

| System | Folder |
| --- | --- |
| Linux | `$XDG_CONFIG_HOME/bxrig/modules`, or `~/.config/bxrig/modules` |
| macOS | `~/Library/Application Support/bxrig/modules` |
| Windows | `%APPDATA%\bxrig\modules` |

An absolute path is used as given. The environment variable `MATCHBOX_MODULES_HOME` replaces the path at run time, which is handy for tests and for installs in a non-standard place.

Installing a plugin is then copying one file into that folder. The app does not download anything, and it does not need to be rebuilt.

!!! tip "Compile the app for runtime modules"
    `--modules-home` also tells the compiler that classes and functions may come from modules it cannot see yet, so calls such as `greet( "world" )` are not rejected at build time.

### Rules the app follows

- **Built-in wins.** If the app was built with a module of the same name (`--module`), that module is used and the installed bundle is skipped with a notice on `stderr`.
- **Names are unique.** Module names are one flat, case-insensitive registry, as in BoxLang. Two installed bundles with the same module name stop the app with a message that names both files.
- **Damaged files stop the app.** A corrupt bundle, one built by another MatchBox version, one built for another platform, or a program `.bxb` in the folder fails with the file name and the reason.
- **Source folders are skipped.** A module folder with `ModuleConfig.bx` in the modules home cannot be compiled by the app, so it is skipped with a notice that says to build it with `--build-module`. The app still starts.
- **Order.** Nested modules and dependencies load first, across all bundles.

## Nested modules

A module can carry other modules in its `modules/` folder, to any depth. `--build-module` compiles the whole tree into the one bundle:

```text
reports/
  ModuleConfig.bx
  modules/
    charts/
      ModuleConfig.bx
      modules/
        palette/
          ModuleConfig.bx
```

```sh
matchbox --build-module ./reports --output reports.bxb   # reports, charts and palette
```

Children load before their parent and unload after it, as for source modules.

A module's `modules/` folder may also hold ready-made `.bxb` bundles next to source folders, as BoxLang allows JAR modules there. `--build-module` merges each bundle into the parent's bundle as a nested module:

```text
reports/
  ModuleConfig.bx
  modules/
    charts/            source folder
    palette.bxb        bundle built earlier
```

!!! note "Overrides for bundled children"
    `this.modules` overrides in a parent descriptor (`enabled`, `settings`) are applied when the parent is compiled from source. A prebuilt child bundle keeps the settings it was built with; override its settings in `boxlang.json` instead.

## Modules with a native plugin

A dual module (a JVM jar plus a Rust plugin, see [dual modules](dual-modules.md)) and a Rust-backed module ship the same way. The bundle carries the library for the target you build for, so a native bundle is per platform:

```sh
matchbox --build-module ./bx-image --target x86_64-unknown-linux-gnu --output bx-image-1.2.0-x86_64-unknown-linux-gnu.bxb
matchbox --build-module ./bx-image --target aarch64-apple-darwin    --output bx-image-1.2.0-aarch64-apple-darwin.bxb
```

`--build-module` reads the artifact for `--target` from `matchbox.artifacts` in `box.json`, as for an app build, and checks its SHA-256. It needs a prebuilt library: a module that only has Rust source (`matchbox/Cargo.toml`) is refused, because there is nothing to put in the bundle. See [native artifacts](native/artifacts.md) for how to produce the libraries.

A bundle for another platform fails at load with `built for x86_64-unknown-linux-gnu, but this runs on aarch64-apple-darwin`.

## Publish a bundle

1. Build the bundle for each MatchBox version and platform you support.
2. Name the files so users pick the right one: `<module>-<version>.bxb` for a pure BoxLang module, `<module>-<version>-<target>.bxb` for one with a native library.
3. Attach them to a GitHub release, or put them on any download location. Publish the SHA-256 of each file next to it.

Users install a plugin by saving the file into the app's modules home.

## Modules in the browser and WASI

The browser runtime loads bundles that the host page fetches and hands over before it loads the program:

```js
const vm = new BoxLangVM();
vm.add_module( new Uint8Array( await ( await fetch( "greeter.bxb" ) ).arrayBuffer() ) );
vm.load_bytecode( programBytes );
// when the page is done:
vm.unload_modules();
```

Call `add_module` once per bundle, before `load_bytecode`. Pure BoxLang bundles are the same file on every platform. A bundle that carries a native library cannot load in WebAssembly and is refused.

The WASI runner loads the bundles in the folder named by the `MATCHBOX_MODULES_HOME` environment variable, so the host must preopen that folder. `--modules-home` is for native builds only.

## Module resources

Files in a module's `resources/` folder are read with the module name, the way a class is named with `@`:

```boxlang
html = resourceRead( "templates/hello.html@greeter" );
resourceExists( "templates/hello.html@greeter" );
resourceList( "@greeter" );              // every resource of the module
resourceList( "templates@greeter" );     // one folder
```

The program's own resources keep their plain paths (`resourceRead( "data.json" )`), and a module's files never mix with them, so two modules can use the same file name. A file name that contains `@`, such as `icon@2x.png`, still works: the part after the last `@` counts as a module only when that module has resources. The same code works from a source folder and from a bundle.

## Checklist

- [ ] `matchbox --build-module` succeeds and lists no files you need outside `resources/`.
- [ ] You tested the `.bxb` in an app built with `--modules-home`, not only the source folder.
- [ ] Native modules: one bundle per target, with the platform in the file name.
- [ ] The bundle is rebuilt for each MatchBox release.
- [ ] SHA-256 sums are published next to the files.
