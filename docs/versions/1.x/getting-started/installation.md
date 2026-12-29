---
title: Installation
description: Install the MatchBox CLI on Linux, macOS, or Windows and verify your environment.
order: 3
icon: phosphor-duotone:download-simple
---

MatchBox publishes one full CLI per supported operating system and architecture, with the VM, compiler, REPL, built-in webroot server, and embedded cross-platform runners. Running ordinary BoxLang code does not require a JVM.

## Install with install-matchbox

`install-matchbox` is the quick installer for [MatchBox](https://matchbox.boxlang.io) (RUST), the counterpart of BoxLang's `install-boxlang`. It installs the MatchBox runtime, the MatchBox Version Manager (`mvm`) and the module manager (`mx-module`), for your user or system wide.

### Linux and macOS

```sh
curl -fsSL https://raw.githubusercontent.com/ortus-boxlang/matchbox-quick-installer/main/install/install.sh | bash
```

### Windows PowerShell

```powershell
irm https://raw.githubusercontent.com/ortus-boxlang/matchbox-quick-installer/main/install/install.ps1 | iex
```

Review the installer before executing it, then follow its shell/PATH instructions and open a new terminal if needed. On a terminal it asks where to install and which version. The installer is saved next to MVM, so you can run it again later as `install-matchbox`:

```sh
install-matchbox                 # the latest stable release, for your user
install-matchbox snapshot        # the rolling development build
install-matchbox 1.2.3           # an exact version
sudo install-matchbox --system   # system wide, for every user
install-matchbox --force         # reinstall
install-matchbox --check-update  # is a newer release out?
install-matchbox --uninstall     # remove MVM, mx-module and the installed versions
```

To pass options through `curl`, use `bash -s --`, for example `curl -fsSL <installer URL> | sudo bash -s -- --system snapshot`.

| Option | Meaning |
| --- | --- |
| `[version]` | `latest` (default), `snapshot`, or an exact version |
| `--system` | Install for every user. Needs `sudo` on Linux and macOS and an administrator PowerShell on Windows. Running as root picks it by default. |
| `--user` | Install for the current user, even as root |
| `--force` | Reinstall an installed version |
| `--keep-existing` | Exit cleanly when MatchBox is already installed |
| `--without-runtime` | Install MVM and mx-module only |
| `--uninstall`, `--check-update` | Remove the installation, or compare it with the newest release |
| `--yes`, `-y`, `--non-interactive` | No prompts: use the recommended answers and install missing requirements |
| `--verbose` | Show the output of every step |

### Where things are installed

| | User install | System install |
| --- | --- | --- |
| MVM, mx-module and MatchBox versions | `~/.mvm` (`MVM_HOME`) | `/usr/local/mvm` (`MVM_INSTALL_HOME`); `C:\MatchBox` on Windows |
| Commands | `~/.mvm/bin`, added to `PATH` by the shell initialization | Wrappers in `/usr/local/bin`; the Machine `PATH` on Windows |
| Runtime home (modules and settings) | `~/.matchbox` (`MATCHBOX_HOME`) | `~/.matchbox` for each user |

A system install also writes `/etc/profile.d/matchbox.sh`, which puts each user's module launcher folder on their `PATH`.

### Shell completions

`install-matchbox` installs tab completion for `mx-module` and `install-matchbox` in Bash, Zsh, Fish (and PowerShell on Windows), next to the ones for `mvm`. They complete commands, flags, the version channels, and your installed modules (`mx-module remove` and `update`, aware of `--local`). `mvm update` refreshes them.

### What the installer shows

On a terminal the installer shows the plan, asks where to install and which version, and runs each step with a spinner and a real download percentage. If MatchBox is already installed it offers to install over it, keep it, or uninstall. Each step is logged to a file that is deleted on success and kept, with its path, when something fails; `--verbose` prints every step's output.

### Verified downloads

The installer checks every file it downloads, the way `bvm` does for BoxLang. Each release publishes an `<asset>.sha-256` file next to `mvm`, `mx-module` and the completion files. The installer, and `mvm update`, compare the SHA-256 of the download with it. A mismatch deletes the file and stops the install. If a release has no `.sha-256` file for an asset (a 404), you get a note and the install continues. Any other failure to fetch it, such as a timeout or a server error, stops the install, so a checksum that is temporarily unavailable never turns the check off. The check uses `sha256sum` or `shasum` on Linux and macOS, and `Get-FileHash` on Windows.

### Requirements

MatchBox needs no Java and no other runtime. The Linux and macOS installer needs `curl` or `wget`; with `--yes`, or after you agree at the prompt, it installs a missing `curl` through `apt`, `dnf`, `yum`, `pacman`, `zypper` or `brew`. Linux binaries are linked against glibc, so Alpine and other musl systems are not supported. The Windows installer needs only PowerShell.

## MatchBox Version Manager (MVM)

[MVM](https://github.com/ortus-boxlang/matchbox-quick-installer) installs stable versions side by side and manages a rolling snapshot installation. `install-matchbox` installs it for you.

### Select a MatchBox version

```sh
mvm install latest
mvm use latest
matchbox --version
```

For development builds:

```sh
mvm install snapshot
mvm use snapshot
mvm current
```

Running `mvm install snapshot` again refreshes the installation when its build ID or revision changes. Unchanged builds are skipped unless you pass `--force`. MVM keeps the `snapshot` slot, saves `version.json`, and displays the actual version, build ID, and source revision in version listings and `current`.

MVM verifies the binary's SHA-256 checksum before replacing an installation. A failed verification leaves the existing installation intact. Verification uses Linux `sha256sum`, macOS `shasum`, or Windows PowerShell `Get-FileHash`. Historical releases without `version.json` cannot be newly installed with verified-download MVM.

Use `latest` for the latest stable release, `snapshot` for the rolling development build, or a specific stable version number. Versioned snapshot names are not MVM install selectors. See [releases and downloads](../reference/releases.md) for channels and build identity.

## Direct CLI installation

The direct MatchBox installer prompts for stable or snapshot and installs a single CLI to `/usr/local/bin` (it needs `sudo`), outside MVM's version management. Prefer `install-matchbox`, which also offers user installs. Unlike MVM, these scripts do not currently verify published checksums.

### Linux and macOS

```sh
curl -sSL https://raw.githubusercontent.com/ortus-boxlang/matchbox/main/install/install.sh | bash
```

### Windows PowerShell

```powershell
iex (Invoke-RestMethod -Uri https://raw.githubusercontent.com/ortus-boxlang/matchbox/main/install/install.ps1)
```

These commands download and execute an installer. Review the [shell installer](https://github.com/ortus-boxlang/matchbox/blob/main/install/install.sh) or [PowerShell installer](https://github.com/ortus-boxlang/matchbox/blob/main/install/install.ps1) before running it if you prefer. Follow its PATH instructions and open a new terminal if needed.

## Verify the installation

```sh
matchbox --version
matchbox --help
matchbox
```

`--version` shows the installed version, source commit and build date (`-v` does the same).

The last command starts the REPL. Try `println("Hello from MatchBox!");`, then type `exit` or press `Ctrl+D` to leave. See the [CLI reference](../reference/cli.md) for every command and option.

## Published distributions

| Distribution | Intended use |
| --- | --- |
| Full CLI (`matchbox`) | Development, compilation, REPL, built-in webroot serving, and bundled target runners. |
| Docker | The same released CLI packaged for Linux `amd64` and `arm64`. |

Slim and standalone server binaries are no longer published. Custom build options and the server crate remain available [from source](building-matchbox.md).

| Platform | CLI architectures |
| --- | --- |
| Linux | `x64`, `x86`, `arm64`, `armv7` |
| macOS | `x64`, `arm64` |
| Windows | `x64`, `arm64` |

Manual downloads are individual executables named `matchbox-<os>-<arch>` (`.exe` on Windows), not release archives. Download the appropriate binary from [GitHub Releases](https://github.com/ortus-boxlang/matchbox/releases) or [S3](../reference/releases.md#download-locations), rename it to `matchbox` or `matchbox.exe`, and add its directory to PATH. On Linux/macOS, make it executable with `chmod +x matchbox`. Verify its checksum against the same release's `SHA256SUMS` before running it.

For Docker, see [the Docker guide](../building-and-deploying/docker-image.md). For repeatable builds, pin a stable version or image digest rather than a moving snapshot or `latest` tag.

## Do I need Rust?

Not to run the prebuilt CLI or ordinary standalone applications. Rust is required to [build MatchBox from source](building-matchbox.md) or compile [Native Fusion](../building-and-deploying/native-fusion.md) code. Browser packaging without Fusion needs `wasm-bindgen` 0.2.114, not Rust; see [JavaScript and WebAssembly](../building-and-deploying/javascript-and-wasm.md). ESP32 builds have their own toolchain requirements; see the [ESP32 guide](../building-and-deploying/esp32.md).
