# petawork

petawork is a coding agent for the terminal that you run on your own machine. It reads and edits your
code, runs commands and works through tasks with you, against whichever model you point it at: a
local server, [Petawork Cloud](https://cloud.petawork.ai), or any OpenAI-compatible endpoint.

- **Permissions you can read.** Four modes, from plan (read-only) to yolo, and shell commands are
  parsed and checked against allow, ask and deny rules before they run.
- **An OS sandbox.** On macOS and Linux, the agent's shell commands in yolo run inside
  `sandbox-exec` or bubblewrap, with writes kept to the workspace and network through an allowlist.
- **Subagents, plan mode, `/undo`.** Delegate to built-in explorer, worker and verifier agents, plan
  before editing, and roll back a turn's file changes.
- **Plugins and hooks.** pi packages and Claude Code plugins load as they are; projects set up for
  Claude Code (CLAUDE.md, skills, agents, commands, hooks, MCP servers) work unchanged.
- **No telemetry.** No analytics and no update checks. With a local model it works offline.

This repository holds the release downloads, their checksums and the install scripts. More at
**https://cloud.petawork.ai/cli**.

## Install

macOS and Linux:

```sh
curl -fsSL https://raw.githubusercontent.com/elishahbiz/venom-releases/main/install.sh | sh
```

Windows (beta), in PowerShell:

```powershell
irm https://raw.githubusercontent.com/elishahbiz/venom-releases/main/install.ps1 | iex
```

The scripts download from this repository's [releases](https://github.com/elishahbiz/venom-releases/releases)
only, check the archive's SHA256 against the release's `SHA256SUMS` before unpacking it, and need no
root or administrator rights. petawork goes to `~/.venom/releases/`, with `petawork` linked from
`~/.venom/bin` (Windows: `%USERPROFILE%\.venom\bin\petawork.cmd`, added to your user PATH). Set
`PETAWORK_VERSION=0.1.0` to install a given version, `PETAWORK_INSTALL_DIR` to install somewhere else,
and on macOS or Linux `PETAWORK_BIN_DIR=/usr/local/bin` to put the link there.

Each archive carries its own Node.js runtime, so there is nothing else to install.

| Platform | Download |
|---|---|
| macOS, Apple silicon | `venom-<version>-darwin-arm64.tar.gz` |
| macOS, Intel | `venom-<version>-darwin-x64.tar.gz` |
| Linux x64 (glibc) | `venom-<version>-linux-x64.tar.gz` |
| Linux arm64 (glibc) | `venom-<version>-linux-arm64.tar.gz` |
| Windows x64 (beta) | `venom-<version>-windows-x64.zip` |

### By hand

Download the archive for your platform and `SHA256SUMS` from the
[latest release](https://github.com/elishahbiz/venom-releases/releases/latest), then check it:

```sh
shasum -a 256 -c SHA256SUMS --ignore-missing     # Linux: sha256sum -c SHA256SUMS --ignore-missing
```

```powershell
Get-FileHash .\venom-<version>-windows-x64.zip -Algorithm SHA256   # compare with its line in SHA256SUMS
```

Unpack it anywhere and run `bin/petawork` (Windows: `bin\petawork.cmd`, or `bin\petawork.ps1` from
PowerShell). Put `bin/` on your PATH to run `petawork` from anywhere.

## First run

petawork talks to an OpenAI-compatible endpoint, set with two variables.

With [Petawork Cloud](https://cloud.petawork.ai), which routes to your own GPUs, trusted nodes and
your provider keys (create a `vck_` key in the console under Keys):

```sh
export PETAWORK_BASE_URL=https://cloud.petawork.ai/v1
export PETAWORK_API_KEY=vck_...
petawork
```

Offline, with a local model server such as [Ollama](https://ollama.com):

```sh
export PETAWORK_BASE_URL=http://localhost:11434/v1
export PETAWORK_MODEL=qwen3:8b
petawork
```

`petawork doctor` checks the setup and says what to fix. `petawork -p "explain this repo"` runs one prompt
and exits.

## The Petawork daemon

The daemon runs the Petawork orchestrator, an OpenAI-compatible gateway in front of Ollama, vLLM,
llama.cpp or SGLang on your machine, together with a local dashboard on `127.0.0.1`. It needs no
Docker. From the dashboard you can install Ollama (a link to its download page; you run the
installer yourself), pull the models that fit your hardware, and connect the machine to
[Petawork Cloud](https://cloud.petawork.ai) by pasting a join token. It only dials out, and only after
you connect. Provider keys stay on the machine. More at **https://cloud.petawork.ai/daemon**.

macOS and Linux (installs, adds a desktop launch entry, turns on start at login, starts the daemon
and opens its dashboard). Run the same command again to update; your data and settings stay:

```sh
curl -fsSL https://raw.githubusercontent.com/elishahbiz/venom-releases/main/install-daemon.sh | sh
```

On Linux, start at login is a systemd user service that also starts the daemon at boot, before
anyone logs in. If the system asks for it, the installer prints the one `sudo loginctl enable-linger`
line to run. Where Docker runs and your user can use it, the installer also turns on
[Petawork Computers](https://cloud.petawork.ai/docs/computers/enable): persistent browsers your agents
own. The first time builds the computer image on the machine, which takes a few minutes. Without
Docker it prints how to set Docker up; then run `petawork-daemon computers on`. Skip steps with
`PETAWORK_DAEMON_NO_AUTOSTART=1` or `PETAWORK_DAEMON_NO_COMPUTERS=1` on `sh`
(`curl -fsSL … | PETAWORK_DAEMON_NO_COMPUTERS=1 sh`).

Windows (beta), in PowerShell:

```powershell
irm https://raw.githubusercontent.com/elishahbiz/venom-releases/main/install-daemon.ps1 | iex
```

Petawork Cloud on your own Linux server (checks the machine, generates the secrets, starts the stack with HTTPS,
leaves a `petawork-cloud` command; <https://cloud.petawork.ai/docs/deploy/install-server>):

```sh
curl -fsSL https://raw.githubusercontent.com/elishahbiz/venom-releases/main/install-cloud.sh | sh
```

The daemon goes to `~/.venom/releases/` with `petawork-daemon` linked from `~/.venom/bin`, and keeps
its data in `~/.venom/daemon` (Windows: `%LOCALAPPDATA%\Venom`). The launch entry is
`~/Applications/Petawork Daemon.app` on macOS, an app launcher entry on Linux, and a Start Menu
shortcut on Windows. Then use `petawork-daemon start`, `stop`, `status`, `open`, `logs`, `join`
(connect to Petawork Cloud with a join token), `autostart on|off`, `computers on|off|status` (Linux) or
`uninstall`. Computers does not run on macOS or Windows yet.

| Platform | Download |
|---|---|
| macOS, Apple silicon | `Petawork-Daemon-<version>-macos-arm64.zip` (the app) or `petawork-daemon-<version>-darwin-arm64.tar.gz` |
| macOS, Intel | `Petawork-Daemon-<version>-macos-x64.zip` (the app) or `petawork-daemon-<version>-darwin-x64.tar.gz` |
| Linux x64 (glibc) | `petawork-daemon-<version>-linux-x64.tar.gz` |
| Linux arm64 (glibc) | `petawork-daemon-<version>-linux-arm64.tar.gz` |
| Windows x64 (beta) | `petawork-daemon-<version>-windows-x64.zip` |

The macOS app is ad-hoc signed, not notarized. After unzipping it, the first open needs
right-click, Open (or System Settings, Privacy & Security, Open Anyway). The install script avoids
this step. On Windows, stopping the daemon ends it at once, and any mesh jobs it was running are
cut.

## Windows (beta)

There is no OS sandbox on Windows. petawork says so when it starts, asks before shell commands that
would run sandboxed on macOS or Linux (yolo keeps asking like accept-edits) and does not offer auto
mode. It gets less testing than macOS and Linux; if something breaks, tell us at
joshua@petawork.ai.

## License

petawork is MIT licensed; see [LICENSE](LICENSE). Each archive also carries the Node.js licence
(`runtime/LICENSE`) and the licences of the packages it bundles (`THIRD_PARTY_NOTICES`). This
repository holds release artifacts only; it contains no source code.
