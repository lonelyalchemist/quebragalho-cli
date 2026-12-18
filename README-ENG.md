<p align="center">
  <img src="docs/assets/quebragalho-git.png" alt="Quebra-Galho" width="900">
</p>

**Languages:** [Português](README.md) | [Español](README-ES.md) | [English](README-ENG.md)

# Quebra-Galho

**Democratizing Access to AI.**

QG is a tool that helps you code directly in the terminal. You tell it what you need,
it reads your project, suggests changes, edits files, and runs commands. You choose
the model and monitor what’s happening.

You can start with a simple question:

```text
Explain to me how this project works.
```

Or ask for a specific task:

```text
Find the reason why the test failed and fix the problem.
```

## Installation

Via npm (Linux, macOS, and Windows with Node 18+):

```bash
npm install -g @quebragalho/cli
qg
```

On Linux or macOS, you can also use the following script:

```bash
curl -fsSL https://raw.githubusercontent.com/quebragalho-dev/quebragalho-cli/main/scripts/install.sh | bash
qg
```

On Windows, use PowerShell:

```powershell
irm https://raw.githubusercontent.com/quebragalho-dev/quebragalho-cli/main/scripts/install.ps1 | iex
qg
```

If PowerShell says that `qg.ps1` "cannot be loaded because
script execution has been disabled," use `qg.cmd` instead of `qg`
(or run it via `cmd`), or enable local scripts with
`Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

There is a native binary for ARM64, including Windows. To choose a version
on Linux or macOS, replace `vX.Y.Z` with the desired version:

```bash
curl -fsSL https://raw.githubusercontent.com/quebragalho-dev/quebragalho-cli/main/scripts/install.sh | bash -s -- --version vX.Y.Z
```

See more options in the [installation guide](docs/INSTALL.md).

## Update

Qg notifies you upon opening when a new version is available. You can install it right away,
skip it, read the changelog, or exit.

```bash
qg upgrade
```

`qg update --check` only checks for updates without installing them. To disable the
automatic notification, use `QG_NO_UPDATE_CHECK=1`. Details in the
[update guide](docs/UPDATE.md).

## Getting Started

1. Open a terminal in your project folder and run `qg`.
2. The first time you open it, log in via your browser or paste your Quebra Galho key and choose a template.
3. Type your request and press Enter.

To change or register your key later, use `qg login` (or `qg login --device`
to authorize access in your browser instead of pasting the key). If something doesn’t work,
`qg doctor` helps you check your configuration and connection.

### Login and Key

If no login is saved, `qg` (or `quebragalho`) opens a login screen that uses the
browser: the CLI opens the authorization page, displays the link and a short code, and
after authorization, goes directly to the template selection and the chat. To paste an
API key, press Tab on this screen. On subsequent runs, `qg` opens directly to the chat.

- `/logout` (within the TUI) or `qg logout` removes the saved key, any inline keys,
  and old OAuth tokens. The profile is maintained. If `QG_API_KEY` or `QUEBRAGALHO_API_KEY`
  are set, you must remove them yourself for the logout to take effect.
- `--no-browser` (in `qg`, in `qg login --device`, and in `qg login --oauth`) disables
  automatic browser opening, which is useful when using SSH or without a graphical interface. The link and the
  code are still displayed. During interactive login, `QG_NO_BROWSER=1` has the same effect.
 - For automation, do not pass the key as an argument (`--api-key`): it would appear in the shell history and the process list. For a single execution, use `QG_API_KEY`
  or `QUEBRAGALHO_API_KEY` in the environment. To validate and save the key, use standard input,
  for example, `printenv QG_API_KEY | qg login --api-key-stdin` on Linux/macOS
  or `$env:QG_API_KEY | qg login --api-key-stdin` in PowerShell (or pipe it from your
  password manager). `--api-key` still works for backward compatibility, but displays
  a warning.
- Key precedence: inline key from the profile (and a key passed only to that
  specific `qg exec` run, for example with `--api-key-stdin`) > `QG_API_KEY` /
  `QUEBRAGALHO_API_KEY` > saved key.
- Another OpenAI-compatible endpoint (proxy, OpenRouter, LiteLLM, Ollama):
  `qg login --base-url <url> --name <profile> [--model <model>]`. The key is verified
  at this address and stored in the credential vault (not in `config.json`) under the name
  of the profile. The URL must be https (http is only allowed for localhost and private networks) and must not
  include a username:password. The key for this profile is never sent to the Quebra
  Galho gateway, and `qg logout` does not remove it. 
