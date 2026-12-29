---
title: Running a Module
description: Run a module's main() from the command line, install modules with mx-module, and ship a module as a native command.
icon: phosphor-duotone:terminal-window
---

A module can be a program. When its `ModuleConfig.bx` has a `main( args )` method, [MatchBox](https://matchbox.boxlang.io) (RUST) runs it the way BoxLang runs `boxlang module:<name>` on the JVM. `bx-sites` and `bx-agents` use this pattern: one `main()` and a dispatch inside `ModuleConfig.bx`.

## Run it

```sh
matchbox --module ./sampleapp module:sampleapp add --verbose
matchbox --module ./sampleapp sampleapp add --verbose   # the bare name works too
```

```boxlang
// sampleapp/ModuleConfig.bx
class {
    this.mapping = "sampleapp";

    function configure() { }
    function onLoad() { }

    function main( args ) {
        println( "arguments: " & args.toList() );
        return 0;
    }
}
```

- `configure()` and `onLoad()` run first, then `main( args )`.
- `args` is an array of the words after the module name. `-h`, `--help`, `-v` and `--version` reach `main` unchanged: the runtime does not handle them once a module is named.
- The integer `main` returns is the exit code. Any other result exits 0. A throw, a module without `main` and an unknown module exit 1.
- The module name is `box.json` `boxlang.moduleName`, else the folder name, and it is matched ignoring case. `this.mapping` only sets the class path (`bxModules.<mapping>`), so it never names the module for `module:<name>`.
- A bare name that matches a loaded module wins over a file or folder of the same name.
- Options such as `--module` and `--target` go **before** the module name. Everything after it belongs to `main`.
- `new bxModules.<mapping>.ModuleConfig()` works like any module class.

Modules are found as described in [Using Modules](using-modules.md). A module installed with `mx-module install` is found with no `--module` flag.

## Install modules with mx-module

`mx-module` is the module manager of MatchBox, the counterpart of BoxLang's `bx-module`. [install-matchbox](../getting-started/installation.md) installs it next to MatchBox.

```sh
mx-module install bx-markdown            # the latest, into ~/.matchbox/modules
mx-module install bx-markdown@1.0.0 bx-ai
mx-module install --local                # the dependencies in ./box.json, into ./boxlang_modules
mx-module list
mx-module outdated
mx-module update [module ...]
mx-module remove bx-markdown --force
```

| | |
| --- | --- |
| Versions | An exact version, `be` (the newest of any kind), `snapshot`, or none for the latest. |
| `--local` | Use `./boxlang_modules` instead of `MATCHBOX_HOME/modules`. |
| Dependencies | A module's `box.json` `dependencies` install as nested modules inside the module's own `modules/` folder. |
| Source | [ForgeBox](https://forgebox.io). `MX_FORGEBOX_API` points mx-module at another API. |
| Names | Module names, versions and launcher names must be plain names. A path such as `../bin` is refused, and a launcher name that is a path is ignored. |
| Updates | `update` downloads and unpacks the new version first and replaces the installed one only when that worked. It only offers newer versions, so a newer snapshot is not downgraded. |

### Launchers

When a module's `box.json` declares `boxlang.executable`, `mx-module install` writes a launcher with that name in `~/.matchbox/bin` (`./boxlang_modules/.bin` with `--local`). The launcher runs `matchbox module:<moduleName> "$@"`:

Launchers need a MatchBox build with module entry points, which MatchBox 0.13.0 does not have. `install-matchbox` tells you when the runtime it installed cannot run them and offers `install-matchbox snapshot`.

```json
{
    "slug": "sampleapp",
    "boxlang": { "moduleName": "sampleapp", "executable": "sampleapp" }
}
```

```sh
sampleapp add --verbose     # runs ModuleConfig.main( [ "add", "--verbose" ] )
```

`boxlang.executables` maps launcher names to script text that is written as is. `MATCHBOX_BINARY` chooses which `matchbox` a launcher calls. `mx-module remove` deletes the launchers again.

## Ship it as a native command

Build the module into a standalone binary. Put the options before `module:<name>`:

```sh
matchbox --target native --module ./sampleapp --output sampleapp module:sampleapp
./sampleapp add --verbose     # configure(), onLoad(), then main( [ "add", "--verbose" ] )
```

The module is built into the binary, which needs no MatchBox on the machine. The build fails when a source module has no `main`. See [Native Builds](../building-and-deploying/native-builds.md).

## Not the same as the JVM

`box.json` `boxlang.executable` is not read by the MatchBox runtime itself. The launchers come from `mx-module`, and a native binary comes from `--target native`.
