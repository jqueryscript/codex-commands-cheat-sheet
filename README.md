# Codex Commands Cheat Sheet

OpenAI Codex CLI reference for commands, slash commands, flags, config, environment variables, MCP, and app-server APIs.

Last audited: **October 30, 2026** · Codex CLI **0.166.0**

## CLI Commands

Use these from a terminal prompt before opening the interactive TUI.

| Command | Use |
|---|---|
| `npm install -g @openai/codex` | Install Codex CLI with npm. |
| `npm install -g @openai/codex@0.166.0` | Install version 0.166.0. |
| `brew install --cask codex` | Install with Homebrew on macOS. |

| Command | Use |
|---|---|
| `codex [PROMPT]` | Open the terminal UI, optionally with an initial prompt. |
| `codex app [PATH]` | Launch the ChatGPT desktop app on macOS or Windows. On macOS, Codex can open a workspace path; on Windows, it prints the path to open. |
| `codex apply <TASK_ID>` | Apply the latest diff from a Codex cloud chat to the local working tree. Alias: `codex a`. |
| `codex archive <SESSION>` | Archive a saved interactive session by ID or name. |
| `codex remote-control pair` | Print a short-lived manual pairing code for a running remote-control daemon. |
| `codex completion <shell>` | Generate completion scripts for Bash, Zsh, Fish, PowerShell, or Elvish. |
| `codex delete <SESSION>` | Permanently delete a saved interactive session by ID or name. |
| `codex doctor --network-only` | Run focused configuration, connectivity, and WebSocket diagnostics. |
| `codex doctor` | Generate a diagnostic report for installation, config, auth, runtime, Git, terminal, and session issues. |
| `codex exec "TASK"` | Run Codex non-interactively. Alias: `codex e`. |
| `codex exec fork` | Fork a saved non-interactive session into a new session while preserving the original. |
| `codex exec resume --last "TASK"` | Resume the latest non-interactive session and add a follow-up task. |
| `codex features list` | List feature flags and their effective states. |
| `codex features enable <FEATURE>` | Persistently enable a feature in `config.toml`. |
| `codex features disable <FEATURE>` | Persistently disable a feature in `config.toml`. |
| `codex fork <SESSION>` | Fork a saved interactive session into a new chat. |
| `codex login` | Authenticate through the default ChatGPT login flow. |
| `codex login --device-auth` | Use device-code authentication for remote or headless environments. |
| `printenv OPENAI_API_KEY \| codex login --with-api-key` | Read an API key from stdin and persist the login. |
| `printenv CODEX_ACCESS_TOKEN \| codex login --with-access-token` | Read an access token from stdin for trusted automation. |
| `codex login status` | Print the active authentication mode and return success when logged in. |
| `codex logout` | Remove stored authentication credentials. |
| `codex mcp ...` | List, add, inspect, authenticate, and remove MCP servers. |
| `codex mcp-server` | Deprecated. Older command for exposing Codex over MCP. |
| `codex plugin ...` | Install, list, or remove plugins. |
| `codex plugin marketplace ...` | Manage plugin marketplace sources. |
| `codex queue --thread <THREAD> --message "TEXT" [--resume]` | Queue a message for a session UUID or exact name. Add `--resume` to try to load the thread on the local daemon or selected remote server. If resumption fails, the message stays queued and Codex prints a warning. Queued messages use the existing thread model; image attachments and `--model` are unsupported. |
| `codex resume [SESSION]` | Resume a saved interactive session. Add `--last` for the latest session. |
| `codex review` | Run a non-interactive review of uncommitted changes, a branch diff, a commit, or custom instructions. |
| `codex sandbox <platform> -- <COMMAND>` | Run a command under a Codex-provided macOS, Linux, or Windows sandbox helper. |
| `codex unarchive <SESSION>` | Restore an archived interactive session by ID or name. |
| `codex update` | Install the latest available Codex CLI update. |

## Cloud, MCP, and Plugin CLI Commands

| Command | Use |
|---|---|
| `codex cloud` or `codex cloud-tasks` | Open the interactive cloud task picker. |
| `codex cloud exec --env <ENV_ID> [--attempts <1-4>] "TASK"` | Submit a cloud task directly with an optional retry limit. |
| `codex cloud list [--limit <N>] [--cursor <CURSOR>] [--env <ENV_ID>] --json` | List recent cloud chats with JSON output and optional pagination or environment filtering. |
| `codex plugin list [--available] --json` | List installed plugins or include available plugin metadata from configured or remote marketplaces. |
| `codex plugin add <PLUGIN[@MARKETPLACE]> --json` | Install a plugin from a configured or remote marketplace. |
| `codex plugin remove <PLUGIN[@MARKETPLACE]> --json` | Remove an installed plugin. |
| `codex plugin marketplace list --json` | List marketplace sources. |
| `codex plugin marketplace add <SOURCE> [--ref <REF>] [--sparse] --json` | Add a Git or local marketplace source and optionally return JSON. |
| `codex plugin marketplace upgrade [NAME] --json` | Refresh one Git marketplace or all configured Git marketplaces. |
| `codex plugin marketplace remove <NAME> --json` | Remove a configured marketplace. |

| Command | Use |
|---|---|
| `codex mcp list` | List configured MCP servers. Add `--json` for machine-readable output. |
| `codex mcp get <NAME>` | Show one server definition. Add `--json` for raw config output. |
| `codex mcp add <NAME> -- <COMMAND...>` | Register a stdio MCP server. |
| `codex mcp add <NAME> --env KEY=VALUE -- <COMMAND...>` | Pass environment variables to a stdio server. |
| `codex mcp add <NAME> --url https://example.com/mcp` | Register a streamable HTTP MCP server. |
| `codex mcp add <NAME> --url https://example.com/mcp --bearer-token-env-var MCP_TOKEN` | Read an HTTP bearer token from an environment variable. |
| `codex mcp add <NAME> --url ... --oauth-client-id <ID> --oauth-resource <RESOURCE>` | Register OAuth client metadata for an HTTP server. |
| `codex mcp login <NAME> --scopes scope1,scope2` | Start OAuth login with optional scopes. |
| `codex mcp logout <NAME>` | Remove stored OAuth credentials. |
| `codex mcp remove <NAME>` | Delete a server definition. |
| `codex mcp-server` | Deprecated. Older command for exposing Codex over MCP. |
| `/mcp` or `/mcp verbose` | Inspect connected MCP servers and tools inside the TUI. |
| `/mcp login <NAME>` | Authenticate an MCP server inside an active terminal session. |

## TUI Shortcuts

Use these inside the interactive terminal UI.

| Shortcut | Use |
|---|---|
| `@` | Open the mentions menu for files, plugins, skills, and other Codex tasks. |
| `Tab` while Codex is working | Queue a prompt, slash command, or shell command for the next turn. |
| `Enter` while Codex is working | Send a new instruction to steer the active turn. Instant steering interrupts the active response and stops active Code Mode cells and their nested tool calls. |
| `Esc` twice with an empty composer | Edit the previous user message and fork from that point. |
| `.` in Vim mode | Repeat the last edit. |
| `u` in Vim mode | Undo the last edit. |
| `/` or `?` in Vim mode | Search within the current draft; use `n` or `N` to move between matches. |
| `Ctrl+C` | Stop or exit according to the current TUI state. |
| `Ctrl+R` | Search prompt history; in Vim mode, redo the last change. |
| `Ctrl+O` | Copy the latest completed output. |
| `Ctrl+X, then [` | Enter keyboard transcript selection. Move by word, line, or page and use integrated search. Customize the binding in `/keymap`. |
| `F3` | Search the transcript, including within keyboard selection mode. |
| `F9` | Mute or unmute voice input. |
| `Ctrl+V or Shift+Insert on Windows` | Paste text or images from the clipboard. |
| `Ctrl+Insert` | Copy the selected transcript text. |
| `p` in the agent Command Center | Pin a task in the shared Pinned group when the connected server supports pinning. |
| **Show more** in the agent Command Center | Load older tasks through the keyboard-accessible history action. |
| Middle-click in fullscreen mode on supported local Linux X11 terminals | Paste the primary selection. |

## Slash Commands

Type `/` in an active terminal session to see available commands.

| Slash command | Use |
|---|---|
| `/status` | Show model, permissions, writable roots, token use, cost estimate, selected ChatGPT workspace, and session details. |
| `/usage` | View token activity, rate limits, and available usage-reset credits. |
| `/new [NAME]` | Start a new chat inside the same CLI session; an optional name helps find it later. |
| `/resume` | Resume a saved chat from the session list. Use the repository filter to find sessions across linked worktrees. Saved thread settings are restored subject to explicit overrides and current managed policy. |
| `/fork` | Fork the current chat into a new chat. |
| `/side` or `/btw` | Start a temporary side chat and return to the parent without closing it. Use `/side` again to return to an existing side conversation after switching threads. |
| `/clear [NAME]` | Clear the terminal and start a fresh, optionally named chat. |
| `/rename` | Rename the current saved chat; recent versions can suggest an editable title. |
| `/compact` | Summarize the visible chat to free context tokens. |
| `/recap` | Show a manual recap of the current chat. |
| `/copy` | Navigate transcript blocks and copy a complete response, code block, or blockquote. Copied selections preserve Markdown tables and significant whitespace. |
| `/export` | Export the complete TUI conversation to Markdown, copy it, or save it to a file. |
| `/archive` | Archive the current session and exit Codex. |
| `/delete` | Permanently delete the current session and exit Codex. |
| `/memories` | Configure memory use and generation. Memory v2 is enabled by default for fresh profiles; supported external-agent memories can be imported. |
| `/logout` | Sign out from inside the TUI. |
| `/exit` or `/quit` | Exit the terminal UI. |

| Slash command | Use |
|---|---|
| `/init` | Create an `AGENTS.md` scaffold. |
| `/ide` | Attach IDE files, selections, and editor context to the current chat. |
| `/mention <PATH>` | Attach a file or folder to the chat. |
| `/cd <PATH>` | Change the current working directory. |
| `/pwd` or `/cwd` | Show the current working directory. |
| `/diff` | Show the current Git diff, including untracked files. |
| `/review` | Review the working tree or compare against a base branch. |
| `/plan` | Toggle plan mode and optionally send a planning prompt. |
| `/goal` | Set, edit, pause, resume, view, or clear a task goal. |
| `/worktree` | Start or continue a conversation in a new Git worktree when worktree support is enabled. |
| `/ps` | Show background terminals and recent output. |
| `/stop` | Stop background terminal work. |

| Slash command | Use |
|---|---|
| `/config` | Search preferences by category, change supported settings immediately, and check which changes require a restart. |
| `/model` | Choose an available model and reasoning effort, or pass inline arguments to set model, effort, and speed directly. Supported models allow reasoning-effort changes during a conversation. GPT-6.1 Terra is included in the bundled, Vertex AI, and Amazon Bedrock catalogs. Available choices depend on your account, workspace, provider, and saved-session settings. |
| `/fast` | Toggle the current model’s Fast service tier when advertised by its catalog. The command is hidden when that model has no eligible Fast tier. Fast mode consumes usage at a higher rate. |
| `/permissions` | Choose permissions and approval behavior, or select a permission profile with inline arguments. Select **Approve for me** for automatic review of eligible approval requests. |
| `/approve` | Retry one action denied by automatic review. |
| `/experimental` | View and toggle experimental features. |
| `/presets` | Save and run reusable prompts or slash commands in ten numbered slots. Open the keyboard menu with `Ctrl+X`, then `p` by default. |
| `/keymap` | Inspect, remap, and persist TUI keyboard shortcuts, including the leader key. The default leader is `Ctrl+X`; chord hints stay open until you choose or cancel. |
| `/vim` | Toggle Vim editing mode for the composer, including draft search, undo, and redo. |
| `/setup-default-sandbox` | Set up the Windows agent sandbox. |
| `/debug-config` | Print config layering and requirements diagnostics. |
| `/statusline` | Choose and order TUI footer fields. |
| `/title` | Configure terminal title fields. |
| `/theme` | Choose a syntax-highlighting theme. |
| `/tui` | Choose the terminal UI mode for the next launch. |
| `/daybreak` | Turn Daybreak on or off when available. Daybreak is enabled by default for eligible accounts; access depends on the provider, model, and program. |

| Slash command | Use |
|---|---|
| `/agents` | Open the agent Command Center to browse tasks and older history. Use `/subagents` to switch between delegated-agent threads. |
| `/apps` | Browse apps and insert a connector into the prompt. |
| `/plugins` | Browse categorized plugins, recommendations, and installed plugin state. |
| `/skills` | Browse and attach local skills. |
| `/hooks` | Inspect, trust, or disable lifecycle hooks. |
| `/mcp` | View connected MCP servers and tools. Add `verbose` for details. |
| `/mcp login <NAME>` | Start authentication for an MCP server from the active TUI session. |
| `/app` | Continue the current session in the desktop app on macOS or Windows. |
| `/import` | Import supported setup, project files, recent chats, and other supported artifacts from Claude Code or Cursor. |
| `/daemon` | Manage or restart the local background server. Codex warns about work a restart could interrupt and reconnects automatically. |

| Slash command | Use |
|---|---|
| `/feedback` | Open the feedback flow and optionally include logs. |
| `/raw` | Toggle copy-friendly raw scrollback mode. |
| `/pets` or `/pet` | Choose or hide a terminal pet. |
| `/voice` or `/voice settings` | Start or stop voice, or open voice settings. Choose microphone, speaker, and input channels where supported; device preferences are saved locally. |
| `/warnings` | Review retained warnings and diagnostic details. Closing the viewer dismisses reviewed warnings; press `k` to keep one for later. |

## CLI Flags

Global flags apply to supported runtime commands. Check `codex <subcommand> --help` for availability.

| Flag | Use |
|---|---|
| `--add-dir <PATH>` | Grant write access to another directory. Repeat for multiple paths. |
| `--ask-for-approval, -a <POLICY>` | Set approval behavior: `untrusted`, `on-request`, or `never`. |
| `--cd, -C <PATH>` | Set the working directory before Codex starts. |
| `--config, -c key=value` | Override one config value for the current invocation. |
| `--dangerously-bypass-approvals-and-sandbox` or `--yolo` | Disable approvals and sandboxing. Use only inside an externally isolated environment. |
| `--dangerously-bypass-hook-trust` | Run enabled hooks without persisted hook trust for the current invocation. |
| `--disable <FEATURE>` | Disable a feature flag for one run. |
| `--enable <FEATURE>` | Enable a feature flag for one run. |
| `--image, -i <PATH[,PATH...]>` | Attach one or more images to the initial prompt. |
| `--local-provider <lmstudio\|ollama>` | Choose the local provider used with `--oss`. |
| `--model, -m <MODEL_ID>` | Override the configured model for one run, for example `codex -m gpt-6.1-sol`. |
| `--no-alt-screen` | Disable alternate-screen TUI mode. |
| `--oss` | Use a configured local open-source model provider. |
| `--profile, -p <NAME>` | Layer `$CODEX_HOME/NAME.config.toml` over the base user config. |
| `--remote <ENDPOINT>` | Connect the CLI to a remote app-server endpoint. |
| `--remote-auth-token-env <ENV_VAR>` | Read the bearer token used for a secure remote app-server connection. |
| `--sandbox, -s <MODE>` | Select `read-only`, `workspace-write`, or `danger-full-access`. |
| `--search` | Enable live web search for the run. |
| `--strict-config` | Fail when the installed version does not recognize fields in `config.toml`. |
| `PROMPT` | Optional initial instruction for the TUI. |

### codex exec Flags

| Option | Use |
|---|---|
| `--cd, -C <PATH>` | Set the workspace root. |
| `--color <always\|never\|auto>` | Control ANSI color in output. |
| `--ephemeral` | Run without saving session rollout files. |
| `--ignore-rules` | Skip user and project execpolicy rule files. |
| `--ignore-user-config` | Ignore `$CODEX_HOME/config.toml` while retaining authentication state. |
| `--image, -i <PATH[,PATH...]>` | Attach one or more images to the first message. |
| `--json` | Emit newline-delimited JSON events. |
| `--model, -m <MODEL_ID>` | Override the model for the run. |
| `--output-last-message, -o <PATH>` | Write the final assistant message to a file. |
| `--output-schema <PATH>` | Validate the final response against a JSON Schema. |
| `--profile, -p <NAME>` | Load a named profile file. |
| `--sandbox, -s <MODE>` | Set the sandbox for generated commands. |
| `--skip-git-repo-check` | Allow a run outside a Git repository. |
| `codex exec resume [SESSION_ID] --last --all` | Resume a previous exec session by ID or choose the latest eligible session. |
| `PROMPT` or `-` | Pass the task as text or read it from stdin. |
| `--full-auto` | Deprecated compatibility flag. Prefer explicit sandbox and approval settings. |
| `--cyber-access-program <PROGRAM>` | Select `standard`, `daybreak-blue`, or `daybreak-red` for the run. The override does not change your saved choice and works independently of the `cli_daybreak` feature flag. Daybreak programs require approved access; eligible OpenAI API-key exec runs can also select a program when the server offers access. This option is not supported with review. |

## Config Keys

Persistent settings belong in `$CODEX_HOME/config.toml`, normally `~/.codex/config.toml`.

| Config key | Use |
|---|---|
| `model = "<MODEL_ID>"` | Set the default model. |
| `model_reasoning_effort = "medium"` | Set the default reasoning effort. |
| `model_reasoning_summary = "auto"` | Control reasoning-summary behavior. |
| `model_verbosity = "medium"` | Set response verbosity. |
| `model_provider = "gcp"` | Use the built-in Google Cloud Vertex AI provider after configuring Google Cloud authentication and project settings. |
| `model_provider = "openai"` | Select the configured model provider. |
| `oss_provider = "ollama"` | Choose the provider used by `--oss`. |
| `sandbox_mode = "workspace-write"` | Persist the default sandbox mode. |
| `sandbox_workspace_write.writable_roots = ["/path"]` | Add writable roots in workspace-write mode. |
| `sandbox_workspace_write.network_access = true` | Allow outbound network access in workspace-write mode. |
| `approval_policy = "on-request"` | Persist approval behavior with `untrusted`, `on-request`, or `never`. |
| `approvals_reviewer = "auto_review"` | Route eligible approval requests to automatic review. Use `"user"` for manual approval. |
| `web_search = "live"` | Use live web search instead of the default cached mode. |
| `history.persistence = "none"` | Disable transcript persistence in `history.jsonl`. |
| `history.max_bytes = 10485760` | Cap saved history size and discard the oldest entries when the cap is exceeded. |
| `hide_agent_reasoning = true` | Suppress reasoning events in TUI and exec output. |
| `check_for_update_on_startup = false` | Disable startup update checks when updates are centrally managed. |
| `cli_auth_credentials_store = "auto"` | Choose file, OS keyring, or automatic credential storage. |
| `tui.alternate_screen = "auto"` | Control alternate-screen mode. |
| `tui.status_line = ["model", "context"]` | Choose and order footer fields. |
| `tui.keymap.<context>.<action> = "ctrl-a"` | Bind a TUI action in a specific keymap context. |
| `tui.auto_recap = false` | Disable automatic recaps while keeping manual `/recap`. |
| `tui.disable_paste_burst = true` | Disable burst-paste detection in the TUI; the top-level key remains a fallback. |
| `tools.update_plan.enabled = true` | Enable the planning tool when it is disabled by default. |
| `features.context_management.experimental_mode = true` | Enable experimental token-budget context management and history notes for eligible ChatGPT sessions. |
| `mcp_servers.<id>.command = "node"` | Define a stdio MCP launcher command. |
| `mcp_servers.<id>.args = ["server.js"]` | Define arguments for a stdio MCP server. |
| `mcp_servers.<id>.url = "https://example.com/mcp"` | Define a streamable HTTP MCP endpoint. |
| `mcp_servers.<id>.bearer_token_env_var = "MCP_TOKEN"` | Read an HTTP bearer token from an environment variable. |
| `mcp_servers.<id>.enabled = false` | Disable an MCP server without deleting its config. |
| `mcp_servers.<id>.tools.<tool>.output_token_limit = <N>` | Set an output-token budget for one MCP tool. |
| `hooks` and `hooks.<Event>` | Configure lifecycle hooks, including the `Interrupt` event. |
| `model_context_window = <TOKENS>` | Set the context budget for the active model. Stay within the model’s supported window; provider and server defaults can differ from the bundled catalog. |
| `model_auto_compact_token_limit = <TOKENS>` | Set the token threshold that triggers automatic context compaction. |
| `service_tier = "fast"` | Request Fast mode for a model that supports it. Available speed tiers depend on the model catalog, account, workspace, and feature settings. |
| `tui.mouse_scroll_speed = 1.0` | Set the transcript mouse-wheel multiplier. Positive values below `1.0` slow scrolling; values above `1.0` speed it up. |
| `features.cli_daybreak = true` | Control Daybreak controls and eligible automatic Cyber routing. The feature is enabled by default for eligible accounts; program access is still required. |
| `features.instant_interrupt = true` | Control immediate steering during model responses and long Code Mode calls. It is enabled by default; set `false` to disable it explicitly. |
| `model_providers.<id>.capabilities.external_web_access = true` | Declare live hosted web-search support for a custom Responses-compatible provider. The provider must implement that capability. |
| `model_providers.<id>.capabilities.remote_compaction = "v2"` | Use the provider’s Responses-based remote compaction protocol. Use `"unsupported"` for local compaction; omission keeps provider defaults. |

### Sandbox Modes and Approval Policies

| Sandbox mode | Access and typical use |
|---|---|
| `read-only` | Read project files. File writes are blocked. Network access is restricted by policy. Use for repository explanations, audits, and reviews that should not edit files. |
| `workspace-write` | Write within the workspace and configured writable roots. Network access is off unless enabled in config. Use for normal coding, fixes, refactoring, and test-driven edits. |
| `danger-full-access` | No Codex filesystem sandbox. Network access follows host environment controls. Reserve for externally isolated containers or runners. |

| Approval policy | Behavior and typical use |
|---|---|
| `untrusted` | Prompts for commands that do not match trusted rules. Use for high-control interactive work. |
| `on-request` | Codex can request approval for broader access. Use for normal interactive coding. |
| `never` | Codex does not open approval prompts. Blocked actions fail. Use for non-interactive automation with an appropriate sandbox. |
| Granular approval table | Controls sandbox escalation, rules, MCP elicitations, permission requests, and skill approvals. Intended for managed or advanced environments. |

## Environment Variables

| Variable | Use |
|---|---|
| `CODEX_HOME` | Set the root directory for config, auth, logs, sessions, skills, and package metadata. |
| `CODEX_SQLITE_HOME` | Set the location for SQLite-backed state. The `sqlite_home` config key takes precedence. |
| `CODEX_NON_INTERACTIVE` | Skip prompts in the standalone installer when set to `1`, `true`, or `yes`. |
| `CODEX_INSTALL_DIR` | Change where the standalone installer places the visible `codex` command. |
| `CODEX_API_KEY` | Provide an API key for a single `codex exec` run. |
| `CODEX_ACCESS_TOKEN` | Provide an access token for trusted automation or pipe it to `codex login --with-access-token`. |
| `CODEX_CA_CERTIFICATE` | Point HTTPS, login, and WebSocket clients at a custom PEM CA bundle. |
| `SSL_CERT_FILE` | Fallback custom CA bundle when `CODEX_CA_CERTIFICATE` is unset. |
| `RUST_LOG` | Control Rust log filtering and verbosity for CLI and app-server diagnostics. |
| Provider-specific `env_key` | Name the environment variable that stores a custom provider API key. |

## Experimental CLI Commands

| Command or syntax | Notes |
|---|---|
| `codex app-server [--stdio\|--listen <URL>]` | Start the experimental app-server. Stdio JSONL is the default; use `--listen ws://...` or `--listen unix://...` for other transports. |
| `codex cloud` | Experimental cloud interface with picker, `cloud exec`, and `cloud list` commands. |
| `codex debug ...` | Experimental commands for model catalog, prompt input, and app-server debugging. |
| `codex execpolicy` | Experimental command for testing execpolicy rules. |
| `codex sandbox ... --permission-profile <NAME>` | Run sandbox commands with a named permissions profile on supported platforms. |
| `codex remote-control` | Experimental app-server remote control. Use `codex remote-control pair` for a short-lived manual pairing code or add `--json` for machine-readable output. |
| `--full-auto` | Deprecated compatibility flag. Use explicit `--sandbox` and approval settings. |
| `--experimental-json` | Legacy alias. Use `--json`. |
| `codex --upgrade` | Outdated syntax. Use `codex update`. |
| `codex cloud status`, `cloud diff`, `cloud apply` | Outdated cloud syntax. Use `codex cloud`, `codex cloud exec`, `codex cloud list`, and `codex apply <TASK_ID>`. |
| `/approvals` and `/clean` | Older aliases. Use `/permissions` and `/stop`. |
| `codex --enable cli_daybreak` | Explicitly enable Daybreak controls when supported. Eligible accounts have Daybreak enabled by default; this flag does not grant program access. |
| `codex --enable instant_interrupt` | Explicitly enable immediate steering for this launch. It is enabled by default; use `--disable instant_interrupt` to turn it off. |
| `/personality` | Removed from the current stable TUI. Put communication preferences in your instructions. |
| `/agent` | Use `/agents` for the task Command Center or `/subagents` for delegated-agent threads. |
| `/sandbox-add-read-dir` | Absent from the current stable command list. Configure additional read access through your environment’s permission settings. |
| `tui.prompt_suggestions` | Removed with automatic follow-up suggestions in the TUI. Desktop composer predictions are a separate feature. |

## App Server Integration APIs

| Integration API | Use |
|---|---|
| `app-server thread/delete` | Delete a thread through app-server integration. |

## Common Examples

```bash
codex --sandbox read-only "Explain the architecture and identify the main entry points"
codex exec --sandbox workspace-write --ask-for-approval never "Run the tests and fix the failure"
codex review --base main
codex resume --last
codex exec --json --output-last-message codex-result.md "Audit this package and report actionable issues"
```

## Related Resources

- [Codex CLI reference](https://developers.openai.com/codex/cli/reference)
- [Codex CLI releases](https://github.com/openai/codex/releases)
- [Codex slash commands](https://developers.openai.com/codex/cli/slash-commands)
- [Codex configuration reference](https://developers.openai.com/codex/config-reference)
- [Codex authentication](https://developers.openai.com/codex/auth)
- [OpenAI Codex GitHub repository](https://github.com/openai/codex)
- [Model Context Protocol documentation](https://modelcontextprotocol.io/)
