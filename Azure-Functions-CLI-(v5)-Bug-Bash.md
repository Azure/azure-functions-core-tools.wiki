**Build:** the RC2 nightly (`5.0.0-rc.2.x`), installed with one script. See [Install](#install).  
**[File a CLI v5 bug](https://github.com/Azure/azure-functions-core-tools/issues/new?template=03-v5-bug-report.yml)** · [CLI documentation](https://aka.ms/func-cli)

**Start with one local test, then explore.** This is a bug bash, not a certification checklist. Report confusing behavior and missing prerequisites as well as failures. Do not deploy to Azure, use customer data, or change authentication to unblock a test.

Some published docs are behind RC2. Where they disagree with this page, follow this page and file the difference as a documentation bug.

## What changed since Preview 5

- Installing is one command: a script installs the nightly CLI as a .NET tool. No downloads and no environment variables.
- `func init` and `func new` take a **template name** as the positional argument, not a folder. Use `--output` (`-o`) for the folder: `func init --stack node --language javascript --output node-app`, then `func new httptrigger --output node-app --name hello`.
- `func quickstart` is gone. Quickstart sample apps are template packages: `func templates search`, `func templates install`, then `func init <short-name>`.
- New `func templates` commands: `list`, `details`, `search`, `install`, `uninstall` and `update`. Templates ship inside each stack workload.
- `workload list`, `workload search` and `profile list` take `--format json` instead of `--json`.
- `func init` and `func new` ask before running template scripts: `--allow-scripts yes|no|prompt`.
- Python projects use uv and pin Python 3.15 by default. `--package-manager pip` uses the Python on your PATH (3.11 or later).

## What can I test?

| Category | Areas to explore |
| --- | --- |
| Recommended | Installation and version checks, setup, workloads, and local execution (`init`, `new`, `run`) |
| Templates | `func templates list`, `details`, `search` and `install`, and quickstart sample apps |
| Stack-specific | Node.js (JavaScript and TypeScript), Python, and .NET isolated (C#), with the prerequisites below |
| Exploratory | Go (Flex only), F#, PowerShell and Java; profiles; CLI update |
| Assigned prerequisites | Installer recovery, publisher trust, specific workload versions, and incompatible-bundle checks |

Use the prerequisites and limits in the detailed sections below.

## 1. Get ready

Choose a language stack to test. Use a disposable directory and keep your existing v4 installation unchanged.

| Stack | Local prerequisite |
| --- | --- |
| Node.js | Supported Node.js LTS and npm |
| Python | uv (the default), or Python 3.11 or later with `venv` and pip |
| .NET isolated | .NET 10 SDK (`net10.0` is the default target) |
| Go (exploratory, Flex) | Go 1.24+ and assigned compatible worker/packages |
| Every stack | .NET 10 SDK or later (the CLI installs as a .NET tool) |
| Every stack | Azurite (`npm install -g azurite`) or Docker. `func run` starts it when `AzureWebJobsStorage` points to local storage, which new projects do. |

Use PowerShell on Windows, or bash on Linux/macOS.

### Install

One script installs the nightly CLI as a .NET global tool, so you test the same `func` command users get. It writes nothing to your profile or PATH, and your v4 install isn't changed. Open a new terminal, run the script there, and use that terminal for CLI commands.

#### Windows (PowerShell)

```powershell
irm https://aka.ms/func-cli/nightly/install.ps1 | iex
```

#### Linux / macOS (bash or zsh)

```bash
eval "$(curl -fsSL https://aka.ms/func-cli/nightly/install.sh | bash)"
```

#### Testing Python?
Use `iex "& { $(irm https://aka.ms/func-cli/nightly/install.ps1) } -Python"` in PowerShell, or `eval "$(curl -fsSL https://aka.ms/func-cli/nightly/install.sh | bash -s -- --python)"` in bash or zsh.

The script:
- Installs or updates `Azure.Functions.Cli` to the newest nightly. It needs the .NET 10 SDK or later.
- Replaces an RC2 you installed from nuget.org, because nightly versions sort above `5.0.0-rc.2`. When the version changes, workloads and templates reset, so run `func setup` again.
- Sets no `FUNC_CLI_*` variables. The nightly gets its workloads from the nightly feed, built with the same nightly, and allows prerelease workloads by default. If `FUNC_CLI_WORKLOADS_SOURCE` is already set, the script warns you: remove it as the warning says, so workloads come from the nightly feed.
- With `-Python` / `--python`, also sets `UV_DEFAULT_INDEX` and `PIP_INDEX_URL` for this terminal.

Check the version:

```text
func --version
```

**It must start with `5.0.0-rc`** (today's nightly is `5.0.0-rc.2.ci.26612.0`). If it shows `4.…` or `func` isn't found, Core Tools v4 comes first on your PATH, or the .NET tools folder isn't on it. Put the nightly first for this terminal only, then check again:

```powershell
$env:PATH = "$HOME\.dotnet\tools;$env:PATH"
```

```bash
export PATH="$HOME/.dotnet/tools:$PATH"
```

#### Want v4 and v5 side by side in one terminal? 
Install with `iex "& { $(irm https://aka.ms/func-cli/nightly/install.ps1) } -AddAlias"` (PowerShell) or `eval "$(curl -fsSL https://aka.ms/func-cli/nightly/install.sh | bash -s -- --add-alias)"` (bash or zsh). `func` stays as it is, and `func5` runs the nightly in this terminal only; type `func5` wherever the steps say `func`. `func5` points to one installed version, so after an update, rerun the install line, or the `Set-Alias` / `alias` line it prints, in your other terminals.

**In each new terminal,** rerun the PATH line if you needed it, and the install line with `-Python` / `--python` if you test Python. Then make a new, empty folder for your test projects and work from it.

**Used -AddAlias before December 12? Remove the old alias**

The older install script added a `func` alias to your PowerShell profile or shell startup file, so every new terminal runs the nightly v5 CLI as `func` and hides Core Tools v4. The current script adds `func5` for the current terminal only and never edits these files.
- PowerShell: run `notepad $PROFILE.CurrentUserAllHosts`, delete the line `# Azure Functions CLI nightly` and the line under it, save, and open a new terminal. PowerShell 7 and Windows PowerShell 5.1 use different profile files; check both if you used both.
- bash or zsh: delete the same two lines from `~/.bashrc`, `~/.zshrc` or `~/.bash_profile`, then open a new terminal.
- Check: in a new terminal, `Get-Command func` (PowerShell) or `type func` (bash/zsh) no longer points to the `.dotnet/tools` folder.

Check the version:

```text
func --version
```

**Stop if the version doesn't start with `5.0.0-rc.2`.** If it shows `5.0.0-rc.1…`, the RC2 build isn't on the feed yet: wait for the go in the bug bash chat, then run the install command again.

**Run the install command in every terminal you use for CLI commands.** If it updates the CLI to a newer nightly, workloads and templates reset, so run `func setup` again. Then make a new, empty folder for your test projects and work from it.

## 2. Run one local end-to-end test

Start with one of these examples. Use a fresh project name for each test, and run them from your test folder. Local runs don't check function keys, so you can call the HTTP function without a key.

> If function generation fails, report it. Node.js, .NET and Go projects also get a sample HTTP function from `init`, so you can still test host startup. `func templates list` shows the installed templates, but listing doesn't prove generation works.

**Test both output modes.** The examples use plain output. Then repeat them in a new project with `--format json` added to `func setup`, `func new` and `func run`. `func new` prints one JSON result (check `success`, `files` and `post_action_status`); `setup` and `run` print one JSON event per line. `func init` has no `--format` option.

### Node.js — JavaScript

```text
func setup --features node --non-interactive
func init --stack node --language javascript --output node-app
func new httptrigger --output node-app --name hello
func run node-app --format plain
```

Call the URL it prints (typically `http://localhost:7071/api/hello`). On Windows use `curl.exe`; elsewhere use `curl`. Stop the host with Ctrl+C. Check npm dependencies and generated files. **Optional:** repeat with `--language typescript`, checking compilation and shutdown. TypeScript `init` prints `Error: npm warn deprecated glob@10.5.0…` and still succeeds (known issue).

### Python

```text
func setup --features python --non-interactive
func init --stack python --output python-app
func new httptrigger --output python-app --name hello
func run python-app --format plain
```

The default project uses uv and pins Python 3.15; uv downloads that Python if needed. To use pip and the Python on your PATH (3.11 or later), add `--package-manager pip` to `init`. Start without an unrelated virtual environment active. Check `.venv` creation and dependency installation, invoke the endpoint, and stop with Ctrl+C. For Windows ARM64 or target-profile scenarios, use only supported prerequisites assigned by the coordinator.

### .NET isolated

```text
func setup --features dotnet --non-interactive
func init --stack dotnet --language csharp --output dotnet-app
func new httptrigger --output dotnet-app --name Hello
func run dotnet-app --format plain
```

The default target is `net10.0`. Check restore/build and the isolated-worker project, invoke the endpoint, and stop with Ctrl+C. **Optional:** `--target-framework net11.0` on `init` (needs the .NET 11 SDK), or F# with `--language fsharp`. The stack ID is `dotnet`; `dotnet-isolated` isn't accepted. Do not treat .NET in-process as a supported flow.

### Go — exploratory, Flex only

Only use assigned compatible worker/packages. Go projects include a sample HTTP function; no `func new` step is required.

```text
func setup --features go --profile flex --non-interactive
func init --stack go --output go-app
func profile set flex go-app
func run go-app --profile flex --format plain
```

Invoke the printed HTTP endpoint. Check `go mod tidy`, build errors, response, and clean child-process shutdown. Skip if prerequisites are unavailable.

**Second terminal:** Use it to call the endpoint. To run CLI commands there, run the install command there first. Keep logs outside any directory you might force-clean.

## 3. Choose another area to explore

You do **not** need to complete every example. Try `--help`, invalid input, non-interactive input, and Ctrl+C where relevant. Report unclear errors, hangs, unexpected changes, and missing options.

### Setup and profiles

```text
func
func help
func help workload
func --version
func --verbose
func setup
func setup --features node --non-interactive
func setup --yes --non-interactive
func setup --features node --non-interactive --check --format json
func profile list
func profile show flex
func profile set flex "PROJECT_DIRECTORY"
```

- `--yes` skips the stack picker. In a project it sets up the project's stack; outside one, only the host and extension bundle. Test unknown features/profiles and missing dependencies.
- In JSON check mode, expect newline-delimited JSON events rather than one final JSON document.
- Test profile changes only on disposable projects. An unsupported stack/profile combination should fail before worker acquisition.

### Templates and quickstart samples

```text
func templates list
func templates list --ignore-constraints
func templates details httptrigger
func templates details javascript
func templates search http
func templates install Azure.Functions.Templates.HttpTypeScript
func init functions-quickstart-typescript-http --output quickstart-app
func templates uninstall Azure.Functions.Templates.HttpTypeScript
```

- `templates list` hides templates whose stack isn't installed and says how many it hid.
- `templates search` uses a temporary index of quickstart sample packages. It doesn't list the item templates that ship with each stack.
- `func new <template> --help` doesn't show template options; `templates details` does.
- For a sample app, follow its README to prepare local dependencies. Do not run cloud deployment steps such as `azd up`.

### Workloads

```text
func workload search node --prerelease --format json
func workload list --all-versions --format json
func workload update node --prerelease
func workload prune node
```

**Optional, destructive (affects only this nightly's workloads):** install, repeat, force, and uninstall an assigned workload. Record inventory before and after; unrelated packages must remain intact.

```text
func workload install node --version ASSIGNED_VERSION --prerelease
func workload uninstall node --all-versions
```

Use a pinned Host package only for an assigned acquisition test:

```text
func workload install Azure.Functions.Cli.Workloads.Host --exact --version ASSIGNED_VERSION --prerelease
```

`--version` on workload update identifies the installed version to replace, not the target. By default update stays within the installed major version (`--major` allows more). Prune keeps the highest installed version; it is not profile-aware. `--exact` requires a full package ID. Use an assigned local `.nupkg` as the positional install argument, not `--source` (folders are rejected), and add `--allow-untrusted` only for assigned development packages. Do not silently fall back to nuget.org.

### CLI update

```text
func update
func update --prerelease
```

The nightly is a .NET tool, not an installer-managed install, so `func update` must not replace it; externally managed installs should give package-manager guidance instead. Report what it does. To move to a newer nightly, run the install command again. Installer-managed update tests (accept, decline, cancellation, recovery) are assigned separately. Never edit a working install's `func.installation.json` to authorize an update.

### Init, New and Run

```text
func init --help
func new --help
func run --help
func new --list
```

`start` is an alias for `run`. Test paths with spaces and an explicit directory versus running inside it. Pass the project directory, not `host.json`. `func new --list` still says listing is temporarily unavailable; use `func templates list` instead. To load several functions, repeat the option: `--functions A --functions B`.

**Template scripts:** templates that run a script ask first. On `func init` and `func new`, try `--allow-scripts no`, `yes` and `prompt`. A declined script shows manual instructions, and the command still succeeds.

**Output guard:** `func new` must refuse a `--name` that would write outside the project or under `.func/`.

**Optional automation test:** In a disposable project, replace `TEMPLATE` with a short name from `templates list` and supply any required template options.

```text
func new TEMPLATE --output PROJECT_DIRECTORY --name hello --non-interactive
```

Missing required input must fail without prompting.

### Terminal and output behavior

- **Ctrl+C:** prompts, downloads, local runs, and dashboard exit without leaked processes.
- **Non-TTY:** redirected stdin/stdout should not hang or accidentally prompt.
- **Output:** try `func run "PROJECT_DIRECTORY" --format compact`, `plain`, and `json`; JSON output should be one event per line.
- **Color:** try `NO_COLOR=1 func help | cat` (Bash), or set `$env:NO_COLOR = '1'` before `func help` (PowerShell).
- **Telemetry opt-out:** `FUNC_CLI_TELEMETRY_OPTOUT=1` and legacy `FUNCTIONS_CORE_TOOLS_TELEMETRY_OPTOUT=1` should not change normal command output.

## 4. RC2 focus areas and known issues

If you have an assigned focus area, prioritize: Python (uv and pip, on Windows and macOS), Node.js TypeScript, .NET 10 and 11, templates and quickstart samples, template script consent, workload install and update, Host/worker acquisition, and Ctrl+C cleanup. Ask the coordinator if a required stack/platform combination is unclear.

Useful optional checks:

- **Profiles/bundles:** unsupported target-profile combinations should fail before worker acquisition. With assigned incompatible-bundle fixtures, listing may remain available while generation is rejected without writing files.
- **Init safety:** test `--force` with sentinel files in disposable destinations only; `init --force` clears the folder except `.git`. Decline or cancellation must preserve files. Never test destructive behavior in an existing project.
- **Failure/recovery:** use only supplied failure fixtures; report whether the previous installation survived or where recovery data was retained.

**Known issues.** Search the issues before filing, and add your details to an existing one.

| Issue | Workaround |
| --- | --- |
| TypeScript `init` prints `Error: npm warn deprecated glob@10.5.0…` but succeeds ([#6204](https://github.com/Azure/azure-functions-core-tools/issues/6204)) | None needed; the project is fine. |
| `func new --list` says template listing is temporarily unavailable | Use `func templates list`. |
| `func templates search` lists only quickstart sample packages (temporary index) | Use `func templates list` for installed templates. |
| Ctrl+C before the functions load can exit 130 and leave Azurite running | Stop the leftover `node … azurite` process. |
| On Windows, Ctrl+C also asks `Terminate batch job (Y/N)?` | Answer `Y`. The nightly .NET tool starts through a batch file (`func.cmd`), so this isn't a CLI bug; don't file it. |
| `func run --functions A B` doesn't load both | Repeat the option: `--functions A --functions B`. |
| Python defaults to uv and Python 3.15; behind a PyPI mirror, uv can fail | Add `--package-manager pip` to `func init`. |
| On Linux, .NET restore can fail to find `dotnet` even when it's on PATH | Set `DOTNET_ROOT` to your .NET install folder. |

**Known limits:** RC2 is a release candidate, not a production release. Java and PowerShell are exploratory unless assigned; Go is exploratory and Flex-only. General prerelease selection does not enable every preview bundle/template channel. Update replacement/recovery is under test, not a proven guarantee.

## 5. Report bugs

**[File a CLI v5 bug](https://github.com/Azure/azure-functions-core-tools/issues/new?template=03-v5-bug-report.yml)** for failures, confusing behavior, poor errors, missing documentation, or naming issues. If unsure, file it. Titles start with `[v5-rc2]`.

The form asks for:

1. `func --verbose` output.
2. OS and shell, and the stack with its runtime version.
3. A description, the exact commands, the expected behavior, and the actual behavior with the full output. Set `NO_COLOR=1` before copying colored output.
4. For a crash, the stack trace or `--verbose` output.

Remove secrets and customer information. Tell the coordinator about unavailable prerequisites or builds.

## 6. Cleanup and troubleshooting

Stop only your test processes (Ctrl+C). Save issue links and useful logs. Close the terminal to discard the script's settings and the `func` alias. Inspect your test folder before removing it; **do not delete v4, shared caches, your normal `.azure-functions` directory, or unrelated projects**. To remove the nightly CLI, run `dotnet tool uninstall -g Azure.Functions.Cli`.

If an earlier nightly script added a `func` alias to your profile, delete the `# Azure Functions CLI nightly` line and the line under it.

**Workload not found or wrong version:** the nightly takes workloads from its own feed. Make sure `FUNC_CLI_WORKLOADS_SOURCE` isn't set (`Remove-Item Env:FUNC_CLI_WORKLOADS_SOURCE` in PowerShell, `unset FUNC_CLI_WORKLOADS_SOURCE` in bash), don't pass `--source`, and don't use nuget.org.

**Python worker never connects** (`Starting worker process failed`): report it with your Python version and the `func workload list` output.

**Template search results look stale:** run `func templates search http --force-refresh`.

**Missing build or fixture:** Skip that subcase, record what was unavailable, and continue unrelated tests. Do not substitute a different CLI build or change authentication.

More test ideas: [validation-scenario issue catalog](https://github.com/Azure/azure-functions-core-tools/issues?q=is%3Aissue%20label%3Avalidation-scenario).
