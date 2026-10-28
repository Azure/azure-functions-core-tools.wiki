Quick Reference:

- CLI docs: https://aka.ms/func-cli
- File an issue: https://aka.ms/func-cli/file-an-issue

### 🚨 YOU NEED TO SET THE FOLLOWING ENVIRONMENT VARIABLES FOR THE BUG BASH 🚨

The install script should do this for you with the `-BugBash | BUGBASH=true` flag being passed, but this is just FYI

```bash
# bash / zsh
export FUNC_CLI_WORKLOADS_SOURCE="https://pkgs.dev.azure.com/azfunc/public/_packaging/pre-release/nuget/v3/index.json"
export FUNC_CLI_QUICKSTART_MANIFEST_URL="https://raw.githubusercontent.com/Azure/azure-functions-templates/dev/Functions.Templates/Template-Manifest/manifest.json"
export FUNC_CLI_WORKLOADS_PRERELEASE="true"

# PowerShell
$env:FUNC_CLI_WORKLOADS_SOURCE = "https://pkgs.dev.azure.com/azfunc/public/_packaging/pre-release/nuget/v3/index.json"
$env:FUNC_CLI_QUICKSTART_MANIFEST_URL = "https://raw.githubusercontent.com/Azure/azure-functions-templates/dev/Functions.Templates/Template-Manifest/manifest.json"
$env:FUNC_CLI_WORKLOADS_PRERELEASE = "true"
```

---

Welcome! This page is the source of truth for current bug-bash prerequisites,
setup, CLI installation, reporting, cleanup, and troubleshooting.

> **Validation procedures:** The [V5 validation scenario catalog](#validation-scenario-catalog)
> contains reusable test procedures and pass criteria. Scenario issues describe
> what to validate; they are not execution results. Report actual build/environment
> details and outcomes in issue comments, following the reporting guidance below.
---

## 1. Prerequisites

Install whichever of these you need for the flows you plan to test:

| Tool | Why | Notes |
|---|---|---|
| **.NET 10 SDK** | dotnet stack | See `global.json` for the exact pinned version. |
| **Node.js 20+** | node stack | LTS is fine. |
| **Python 3.11+** | python stack | A venv-capable install. |
| **Go 1.22+** | go stack | Only needed if you're testing the Go flow. |
| **PowerShell 7+** *or* **bash/zsh** | Install scripts | One of them; the installer supports both. |

You'll also want a clean working directory you don't mind throwing away.
Suggested:

```bash
mkdir -p ~/func-bug-bash && cd ~/func-bug-bash
```

---

## 2. Install the v5 CLI

The installer auto-detects OS / arch, downloads the latest **5.x** release from
GitHub, drops it in `~/.azure-functions`, and adds that to `PATH`. It will also set the
required environment variables for you.

### PowerShell (Windows, macOS, Linux)

```powershell
& ([scriptblock]::Create((irm https://aka.ms/func-cli/install.ps1))) -Source jviau/azure-functions-core-tools -Prerelease -BugBash
```

### Bash (macOS, Linux)

```bash
curl -sSL https://aka.ms/func-cli/install.sh | PRERELEASE=true SOURCE=jviau/azure-functions-core-tools BUGBASH=true bash
source ~/.bashrc # or ~/.zshrc, depending on your shell
```

### Verify

```bash
func --version            # prints just the version
func --verbose            # prints version + runtime + install details
func help                 # full command tree
```

### REQUIRED VARIABLES

The install script should do this for you with the `-BugBash | BUGBASH=true` flag being passed, but this is just FYI

```bash
# bash / zsh
export FUNC_CLI_WORKLOADS_SOURCE="https://pkgs.dev.azure.com/azfunc/public/_packaging/pre-release/nuget/v3/index.json"
export FUNC_CLI_QUICKSTART_MANIFEST_URL="https://raw.githubusercontent.com/Azure/azure-functions-templates/dev/Functions.Templates/Template-Manifest/manifest.json"
export FUNC_CLI_WORKLOADS_PRERELEASE="true"

# PowerShell
$env:FUNC_CLI_WORKLOADS_SOURCE = "https://pkgs.dev.azure.com/azfunc/public/_packaging/pre-release/nuget/v3/index.json"
$env:FUNC_CLI_QUICKSTART_MANIFEST_URL = "https://raw.githubusercontent.com/Azure/azure-functions-templates/dev/Functions.Templates/Template-Manifest/manifest.json"
$env:FUNC_CLI_WORKLOADS_PRERELEASE = "true"
```

## Validation scenario catalog

The catalog below contains the maintained V5 validation procedures and
observable pass criteria. Record actual runs and outcomes in comments on the
relevant scenario issue; use the reporting guidance below for bug reports.

### CLI behavior and cross-cutting checks

- [Top-level help and version discovery](https://github.com/Azure/azure-functions-core-tools/issues/5782)
- [Terminal output, non-interactive prompts, help, and actionable errors](https://github.com/Azure/azure-functions-core-tools/issues/5783)
- [Cancellation and interrupted-operation recovery](https://github.com/Azure/azure-functions-core-tools/issues/5784)
- [Telemetry opt-out](https://github.com/Azure/azure-functions-core-tools/issues/5785)

### Setup, profiles, and workloads

- [Setup detection and feature selection](https://github.com/Azure/azure-functions-core-tools/issues/5786)
- [Profile listing, inspection, and selection](https://github.com/Azure/azure-functions-core-tools/issues/5790)
- [Workload discovery, installation, and resolution failures](https://github.com/Azure/azure-functions-core-tools/issues/5787)
- [Workload update, uninstall, and pruning](https://github.com/Azure/azure-functions-core-tools/issues/5788)

### Project paths and template initialization

- [Project command paths and working-directory equivalence](https://github.com/Azure/azure-functions-core-tools/issues/5789)
- [Init template discovery, metadata, filters, and unavailable choices](https://github.com/Azure/azure-functions-core-tools/issues/5793)
- [Init template scaffolding and runnable solutions](https://github.com/Azure/azure-functions-core-tools/issues/5791)

### Run behavior and stack end-to-end journeys

- [Run output modes, HTTP service, ports, and shutdown](https://github.com/Azure/azure-functions-core-tools/issues/5792)
- [Node JavaScript and TypeScript](https://github.com/Azure/azure-functions-core-tools/issues/5795)
- [Python and virtual environment](https://github.com/Azure/azure-functions-core-tools/issues/5796)
- [.NET C# and F#](https://github.com/Azure/azure-functions-core-tools/issues/5797)
- [Go](https://github.com/Azure/azure-functions-core-tools/issues/5798)
- [V5-generated projects and the v4 packaging compatibility bridge](https://github.com/Azure/azure-functions-core-tools/issues/5794)

---

## 7. Reporting bugs, issues, and suggestions

**Please file everything as a GitHub issue.** Bugs, papercuts, confusing
output, missing features, doc gaps, naming nits, all of it. We'll triage
incoming issues throughout the bug bash and fix as many as we can before
the next drop, so the faster you file, the better the chance it lands.

File at <https://github.com/Azure/azure-functions-core-tools/issues> with
the **`v5`** label (and `bug` / `enhancement` / `documentation` as
appropriate).

For each report, include:

- `func --verbose` output (version + RID).
- Exact command line and full output. For colored output, copy with `NO_COLOR=1`.
- OS, shell, and (for stack-specific bugs) the runtime version of the stack.
- Repro steps minimised to the smallest sequence that triggers the issue.
- For crashes, attach the stack trace and, if possible, re-run with
  `--verbose` and include that output.

Don't sit on a "maybe it's just me" issue, file it. Duplicates are easy to
close; missing reports are not.

---

## 8. Cleanup

When you're done:

```bash
# Uninstall installed workloads
func workload list                # see what's there
func workload uninstall dotnet
func workload uninstall node
func workload uninstall python
func workload uninstall go
func workload prune

# Remove the v5 install entirely
rm -rf ~/.azure-functions

# Clean up the bug-bash sandbox
rm -rf ~/func-bug-bash

If you edited your shell profile via the installer, also remove the
`export PATH="$HOME/.azure-functions:$PATH"` line it appended to
`~/.bashrc` / `~/.zshrc`.

---

Thanks for bug-bashing! 🐛🔨

# Troubleshooting

## Error: Package 'foo' is not a func CLI workload (missing package type 'FuncCliWorkload' in its .nuspec)

The workload source isn't set, so the CLI is resolving from nuget.org instead of the bug bash feed. Set it for your shell:

```Bash
# bash / zsh
export FUNC_CLI_WORKLOADS_SOURCE="https://pkgs.dev.azure.com/azfunc/public/_packaging/pre-release/nuget/v3/index.json"
export FUNC_CLI_WORKLOADS_PRERELEASE = "true"

# PowerShell
$env:FUNC_CLI_WORKLOADS_SOURCE = "https://pkgs.dev.azure.com/azfunc/public/_packaging/pre-release/nuget/v3/index.json"
$env:FUNC_CLI_WORKLOADS_PRERELEASE = "true"
```

Re-run the command. To make this stick across sessions, add the line to your shell profile (~/.zshrc, ~/.bashrc, or $PROFILE).

## No quickstart templates found for the 'foo' stack

The quickstart manifest CDN isn't updated yet, point the CLI at the dev manifest:

```Bash
# bash / zsh
export FUNC_CLI_QUICKSTART_MANIFEST_URL="https://raw.githubusercontent.com/Azure/azure-functions-templates/dev/Functions.Templates/Template-Manifest/manifest.json"

# PowerShell
$env:FUNC_CLI_QUICKSTART_MANIFEST_URL = "https://raw.githubusercontent.com/Azure/azure-functions-templates/dev/Functions.Templates/Template-Manifest/manifest.json"
```

Clear the cached manifest so the new URL is picked up:

```Bash
# macOS / Linux
rm -rf ~/.azure-functions/quickstart

# Windows (PowerShell)
Remove-Item -Recurse -Force "$env:USERPROFILE\.azure-functions\quickstart"
```

Then re-run func quickstart.
