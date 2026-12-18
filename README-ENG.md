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
 - OAuth login on a custom endpoint: qg login --oauth <profile> --base-url <url> [--model <model>] [--no-browser] (PKCE, callback at 127.0.0.1). The client is derived from QG_OAUTH_<PROFILE>_CLIENT_ID, _AUTHORIZE_URL, and _TOKEN_URL (or _ISSUER_URL), only during login. The token is retrieved from <url>/models, stored in encrypted form by default, and is valid only for that URL: if the profile begins to point to a different address (for example, via a project’s .qg/config.json file), QG refuses to use it and requests a new login. It renews automatically when it expires, with every request (including in the middle of a long session), without environment variables; if the provider rejects the token, qg renews it once and repeats the request. `qg logout` only affects the Quebra Galho profile; `qg auth logout <profile>` removes the OAuth login. `qg providers remove <profile>` also deletes the login, and `qg providers rename <old> <new>` moves the login to the new name (if a login with that name already exists, it is maintained and qg issues a warning).

### Connecting Other Providers

In addition to Quebra Galho, qg connects multiple providers at the same time using an API key.
They all appear together in `/model`, and you can switch between models and providers whenever you want.
In TUI, use `/connect`; in the terminal, use `qg providers connect <catalog>` (the IDs are listed in
`qg providers catalog`). The connected provider becomes active. 

- API key: `qg providers connect openai` (or `anthropic`, `google`, `openrouter`,
  `xai`, `groq`, `deepseek`, `mistral`) prompts for the key without displaying it; in scripts, use
  `--api-key-stdin`. The key is validated by the provider and stored only in the
  credential vault, never in `config.json`: if the vault is unavailable (or is in
  plain text, `QG_CRED_STORAGE=file`), nothing is saved. For another OpenAI-compatible
  endpoint: `qg providers connect custom --base-url <url> --name <profile> [--model <model>]`
  (https, or http only for localhost and private networks).
- Log in with your account (subscription): qg does not log you in or present itself as
  another company's app. It communicates with the **official client you installed**, which
  logs in and makes calls on its own, using the ACP (Agent Client Protocol):
  `qg providers connect claude-agent`, `codex-agent`, `grok-agent`,
  `antigravity-agent`, or `devin-agent`. First, install the
  client and log in to your account within it: `claude-agent-acp` (`npm i -g
  @agentclientprotocol/claude-agent-acp`, log in with your Claude Code), `codex-acp` (`npm i -g
  @agentclientprotocol/codex-acp`, `codex login`), the Gemini CLI (`npm i -g
  @google/gemini-cli`, which qg starts with `gemini --acp`), the Grok CLI (`grok login`),
  Antigravity (`agy login`), or the Devin CLI (`devin auth login`). The command is hardcoded in the catalog
  and comes from your `PATH`; a project’s `.qg/config.json` cannot define this type of
  provider. qg does not store any credentials from this login; it only verifies that the client
  is running and logged in (if the client offers more than one login method, choose
  one with `--auth-method <id>`). The client runs its own tools in the project folder,
  outside of qg’s isolation (reading files, searching, and whatever else it does without asking for
  approval). Whatever it asks qg to approve, qg denies, and qg’s tools are not
  offered to it. The tools it advertises appear as reasoning on the screen. The model is whatever
  is configured within the client. Each company defines the usage rules for its own
  subscription; check the rules for your plan.

  - Multiple accounts per official client (`claude-agent`, `codex-agent`, and `antigravity-agent`):
  `qg providers accounts add claude-agent Work` creates a named account and logs into it with
  the official client pointing to its folder (`--no-login` only creates the folder);
  `qg providers accounts list` displays the `system` account (default login) and the saved accounts,
  along with their status and email address when known; `qg providers accounts use claude-agent-work`
  switches the profile to use that account (`use ... system` reverts to the default);
  `qg providers accounts login claude-agent-work` logs into the account again,
  `qg providers accounts rename claude-agent-work Personal` changes only the
  display name of the account, and
  `qg providers accounts remove claude-agent-work --yes` deletes the account folder
  (without `--yes`, it shows what would be removed). The user preference
  `accountAutoSwitch` (in your `config.json`, never in the project config; select it in
  `/config` → “Automatic account switching”: off; when reaching 98% or
  100%), causes qg to automatically switch to the next connected account for the same client when
  the quota for the current account reaches the selected limit, without logging out of the session. On macOS, logging into Claude also leaves
  an entry in the Keychain, which removal does not delete. Multiple accounts are not yet
  supported for Devin.

 - Multiple accounts per official client (`claude-agent`, `codex-agent`, and `antigravity-agent`):
  `qg providers accounts add claude-agent Work` creates a named account and logs into it with
  the official client pointing to its folder (`--no-login` only creates the folder);
  `qg providers accounts list` displays the `sistema` account (default login) and the saved accounts,
  along with their status and email address when known; `qg providers accounts use claude-agent-work`
  switches the profile to use that account (`use ... sistema` reverts to the default);
  `qg providers accounts login claude-agent work` logs into the account again,
  `qg providers accounts rename claude-agent work Personal` changes only the
  display name of the account, and
  `qg providers accounts remove claude-agent work --yes` deletes the account folder
  (without `--yes`, it shows what would be removed). The user preference
  `accountAutoSwitch` (in your `config.json`, never in the project config; select it in
  `/config` → “Automatic account switching”: off; when reaching 98% or
  100%), causes qg to automatically switch to the next connected account for the same client when
  the quota for the current account reaches the selected limit, without logging out of the session. On macOS, logging into Claude also leaves
  an entry in the Keychain, which removal does not delete. Multiple accounts are not yet
  supported for Devin.
 - `qg providers accounts remove claude-agent work --yes` deletes the account folder
  (without `--yes`, it shows what would be removed). The user preference
  `accountAutoSwitch` (in your `config.json`, never in the project config; select it in
  `/config` → “Automatic account switching”: off; when it reaches 98% or
  100%), qg automatically switches to the next connected account for the same client when
  the quota for the current account reaches the chosen limit, without logging out of the session. On macOS, logging into Claude also leaves
  an entry in the Keychain, which removal does not delete. Multiple accounts are not yet
  supported for Devin.
- `qg providers list` (or just `qg providers`) displays each profile along with its status: connected,
  expired, disconnected, or link error. `qg providers disconnect <profile>` deletes the
  saved credentials; the
  profile remains saved and can be reconnected (in an official client, this removes the profile
  but does not affect the client’s login). In the TUI, `/providers` displays the
  same panel.

## Day-to-Day Use

| Command | What it does |
| --- | --- |
| `/model` | Choose a different model. |
| `/account` | Switch the official client account (Claude, Codex, Antigravity) without logging out. |
| `/mega-brain` | Enable experimental mode, which runs the project suite after each edit; the result is additional evidence, and the final checking continues. Use `/mega-brain off` to disable. |
| `/effort` | Adjust the model’s effort preference. |
| `/usage` | View tokens, context, cost, and account data. |
| `/plan` | Plan a change before executing it. |
| `/resume` | Resume a saved conversation. |
| `/new` | Start a new conversation while keeping the previous one saved. |
| `/permissions` | Check session permissions. |
| `/help` | View other commands. |  

You can also attach images and documents using `/image <file>` or by dragging
the file into the terminal: PDF, DOCX, and XLSX files have their text extracted and appear as
`[Doc #N]` in the next message.

To return to a conversation after closing the terminal, note the ID shown
in the output (`To continue: qg --continue <id>`):

```bash
qg --continue            # most recent session in this folder
qg --continue <id>       # that specific session (-c is the shortcut)
qg --resume              # choose from a list (same as /resume without an id)
qg --resume <id>         # that specific session
```

You’ll return exactly where you left off: the conversation, the template, and the effort
are restored, and the next turn continues from the actual history, without a summary.

To resume in a different template, add `-m` (`qg -m <template> --continue <id>`):
the requested template overrides the one saved in the session, and qg notifies you of the change upon opening.

In the model and effort panels, Enter saves the selection as the default, `s` applies it
only to the current session, and Esc cancels. Use Shift+Tab to toggle permission mode

and Shift+↑/Shift+↓ to move up or down one level of reasoning in the session,
without losing what you’re typing.

You can also make a request without opening the interface:

```bash
qg exec “Explain the tests of this project”
```

`qg models` lists the available models. `qg --help` displays the terminal commands,
including options for using QG in scripts.

## Subagents on Other Providers

The main model can delegate a task to a subagent running on another
provider or model configured in qg. Just ask, for example: "Use a
subagent from the Codex account to review this“ or ”Use subagents from qg in
the `glm-5.2` model."

Under the hood, the `Task` tool accepts the optional `model` parameter in the format
`<provider>/<model>` (e.g., `codex-agent/gpt-6.3-astra`, `qg/glm-5.2`,
`claude-agent/haiku`). If `model` is omitted, the model from the expert’s manifest takes precedence,
followed by the `task` role in the configuration, and then the model from the main session.
Outside of qg, the same subagent is available to official clients via the
MCP server `qg serve --mcp --subagents`, which exposes only the
`subagent` tool. The `--permission-mode` option for this server defines the subagent’s permissions:
`plan` and `spec-draft` are read-only; `ask`, `auto`, and `member-auto` run in
automatic mode—the subagent edits files in the folder and runs commands under
sandbox rules, and approval occurs when the client approves the
`subagent` tool call; `unsafe` runs in bypass mode, with the same permissions
as the parent.

Recommendation: keep the sandbox enabled (`sandbox.enabled` in the configuration)
when using subagents. With it enabled, the subagent’s write access and commands
are confined to the working directory. With the sandbox disabled, an automatic approver
allows writing within the folder and standard commands, and denies
`sudo`/`su`/`doas`, nested shells (`bash -c`, `eval`), writing or copying
outside the directory, network access, and destructive commands; but any program
(for example, `python3 -c ...`) can still access files outside the
directory, because nothing isolates the process.

## See working

Screenshots of qg 0.0.14 in a standard terminal. Tokens and costs vary depending on
the model and the order.

**Terminal Help**

qg commands without leaving the shell.

![QG commands in the terminal](docs/assets/demo-help.png)

**Start Screen**

The QG entry in the project folder.

![Quebra-Galho start screen](docs/assets/demo-inicio.png)

**Model Selection**

The models panel in Portuguese.

![QG models panel](docs/assets/demo-model.png)

**Effort preferences**

The effort panel in Portuguese.

![QG effort panel](docs/assets/demo-effort.png)

**Session Usage**

Tokens, context, and session cost.

![Tokens and cost in the usage panel](docs/assets/demo-usage.png)

**A Short Conversation**

A response from QG with the call receipt.

![QG response with tokens and cost per call](docs/assets/demo-session.png)

**Permission Request**

The QG asks for permission before modifying files or running commands.

![Permission request in Portuguese](docs/assets/demo-permission.png)

The speed is displayed in `tk/s` when an actual measurement is available. The total number of tokens appears
on the receipt, next to the cost. In the status bar, when the context uses a local reference,
the message `fallback/docs` appears. Details can be found in the
[interface telemetry guide](docs/TUI_TELEMETRY.md).

## Security

The QG can modify files and execute commands. Review permission requests
and verify the changes before incorporating them into your project.

- Each system isolates agent commands: Seatbelt on macOS, bwrap on Linux,
  and the Windows isolated environment. `qg doctor` checks whether isolation is active.
- Use `/permissions` to understand what the session can do.
- To allow writing to another folder, use `--add-dir <folder>` or `/add-dir <folder>`.
- `--yolo` is a shortcut for `--dangerously-skip-permissions` in the TUI and in `qg exec`.
  Unsafe mode bypasses approvals and may disable environment protections.
  The old name, `--skip-permissions-unsafe`, still works.
- Do not include API keys in messages, screenshots, or project files.

Conversations are saved locally. The content needed to respond to the
request is sent to the model you selected. To report a security
issue, follow [SECURITY.md](SECURITY.md).

## Want to go further?

- [Install and update](docs/INSTALL.md)
- [What’s new in each version](CHANGELOG.md)
- [Change the theme](docs/THEMES.md)
- [Add skills, tools, and integrations](docs/EXTENDING.md)
- [Use QG in your code (TypeScript and Python SDKs)](sdk/README.md)
- [Get help](SUPPORT.md)
- [Contribute to the project](CONTRIBUTING.md)

<p align="center">
  <img src="docs/assets/mascote_qg.png" alt="Mascote do Quebra-Galho" width="130">
</p>

Distributed under the [MIT license](LICENSE).


