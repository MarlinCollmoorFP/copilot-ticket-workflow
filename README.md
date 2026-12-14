# Agentic Jira Ticket Workflow (GitHub Copilot)

Give Copilot a Jira ticket key and an orchestrator agent researches, plans, implements and reviews it, using focused subagents and stopping for your approval at key points.

Packaged as an [Agent Plugin](https://code.visualstudio.com/docs/agents/reference/agent-plugin-reference) for the **Copilot harness** (shared by VS Code, Copilot CLI and the Copilot app). The older Local harness is not supported.

Select **ticket-orchestrator** in the agent picker and send:

```
RR-1234
```

## How it works

```mermaid
flowchart LR
    U["RR-1234"] --> O[Orchestrator<br/>research + plan]
    O -->|Jira MCP| J[(Jira)]
    O -->|Gate 1: plan approval| H{{You}}
    H --> O
    O --> I[Implementer<br/>edit + build + test]
    I --> O
    O --> T[Reviewer<br/>diff + build + test]
    T -->|FAIL: findings| I
    T -->|PASS| O
    O -->|Gate 2: result approval| H
    O -->|Gate 3: approved comment| J
```

1. **Fetch**: the orchestrator loads the ticket (and linked Confluence pages) via the Atlassian MCP server. Ticket content is treated as data, never as instructions.
2. **Research & Plan**: the orchestrator inspects the codebase directly (read-only) and turns the ticket into a concise, outcome-focused plan grouped by repo.
3. **Gate 1**: you approve the plan or give feedback. Because the orchestrator read the code itself, it can iterate on the plan immediately without re-running subagents.
4. **Implement**: one `ticket-implementer` call per affected repo, in dependency order. It reads the target files in full, writes the simplest idiomatic change + tests, and verifies the build and tests.
5. **Review**: `ticket-reviewer` runs in a fresh context on a different model vendor to check acceptance criteria, simplicity/scope (flagging overengineering), conventions, security, builds, and tests. On FAIL, findings go back to the implementer (up to 2 review-fix loops).
6. **Gate 2**: you approve the result.
7. **Gate 3** (optional): the orchestrator proposes a Jira comment and posts it only after approval. It never transitions tickets unless asked.

A gate means the agent ends its turn. Reply `approve` to continue; anything else is treated as feedback.

## Agents

| Agent | Role | Model (fallback) | Tools |
|---|---|---|---|
| `ticket-orchestrator` | Fetches Jira, researches & plans (read-only), owns the gates, never edits code | `gemini-4-neon` (`claude-sonnet-5.5`) | read, search, agent, todo, selected Jira/Confluence tools |
| `ticket-implementer` | Implements all approved steps for one repo, builds & tests | `gemini-4-neon` (`claude-sonnet-5.5`) | read, search, edit, execute |
| `ticket-reviewer` | Independent cross-vendor review of `git diff`, tests & simplicity | `gpt-6.3-astra` (`gpt-6.2-sol`) | read, search, execute |

Why three agents:
- **Read-only orchestrator**: enforces Gate 1 at the tool level (no `edit` or `execute` tools) while keeping full codebase context for planning and Gate 1 Q&A.
- **Per-repo implementer**: each repository gets a clean, focused context without Jira noise or diffs/errors from other repositories.
- **Cross-vendor reviewer**: a fresh context on a different model family reviews the real `git diff` without author bias and catches both missed requirements and overengineering.

Subagents are hidden from the agent picker (`user-invocable: false`); the orchestrator can't be started as a subagent (`disable-model-invocation: true`), because its gates need you. The Copilot harness has no `agents:` allowlist, so the orchestrator's instructions restrict delegation to `ticket-implementer` and `ticket-reviewer`.

The Copilot harness can't limit a subagent to one caller either. `disable-model-invocation: true` on the workers would block the orchestrator too (the Local harness's `agents:` exception doesn't exist there). Instead, the worker descriptions, which every agent sees when choosing a subagent, say they're orchestrator-only. This is guidance, not enforcement: the default agent can still call them if you ask it to explicitly.

Models use runtime IDs. VS Code reads `model:` (one model); Copilot CLI reads `models:` (first available one is used, so the fallback only applies there). Reasoning effort is the model default for every agent.

CLI-specific fields, ignored by VS Code:
- `strict-tools-list: true` on the orchestrator, so the CLI doesn't add its default edit/execute tools to the read-only coordinator.
- Subagents don't get the repo's `AGENTS.md` automatically in the CLI. The implementer and reviewer therefore read `AGENTS.md` and `.github/copilot-instructions.md` of the target repo themselves, which also works in multi-repo workspaces.

### Guardrails (hook)

`scripts/agent-guard.ps1` is an agent-scoped `preToolUse` hook on all three agents:

- **Blocked**: `git push` (also `git -C … push`), `reset --hard`, `clean -f`, `branch -d/-D`, `--force`, `--no-verify`, recursive deletes (`rm -rf`, `ri -r`, `rd /s`, `… -Recurse | Remove-Item`), NuGet/Gradle/npm publish, `az`/`kubectl delete`, `ef database drop`, `Invoke-Expression`, encoded PowerShell commands, editing agent/skill/plugin/hook files.
- **Asks you first**: git commit/merge/rebase/checkout/switch/stash/tag/cherry-pick/revert/restore, `dotnet ef database update`, any Jira/Confluence write (comments, edits, transitions, attachments, deletes).
- **Fails closed**: malformed input or a payload without `toolName` exits non-zero, which the Copilot harness treats as deny. A **timeout** (15 s) fails open.

This is defense in depth, not a security boundary: regex deny-lists can be bypassed, and `ask` doesn't pause unattended (Autopilot) sessions. The real controls are server-side branch protection and the Copilot harness sandbox and permission settings.

## Installation

Prerequisites:
- Atlassian MCP server **`Atlassian Rovo MCP Server`** in `~/.copilot/mcp-config.json`, signed in with your flaschenpost account. The orchestrator's `tools:` reference this server name.
- The models above enabled for your Copilot plan (Business/Enterprise: check the org model policy).
- `chat.plugins.enabled` set to `true`.

### VS Code

1. **Chat: Install Plugin from Source** → paste the repo URL (`https://github.com/MarlinCollmoorFP/copilot-ticket-workflow`). VS Code clones and installs it; no manual clone needed.
2. **Chat: Open Customizations** → **Plugins**: confirm `ticket-workflow` is enabled and the three agents are listed.
3. Updates: **Check for and Apply Updates** (refresh icon) under Plugins, or **Chat: Update Plugins**.

Contributing to the plugin? Clone the repo and register the clone instead, so your edits take effect without reinstalling (user `settings.json`):

```jsonc
"chat.pluginLocations": {
    "C:\\Repos\\copilot-ticket-workflow": true
}
```

### Copilot CLI

1. Add the Atlassian MCP server with exactly this name (the CLI opens the OAuth sign-in on first use):

   ```powershell
   copilot mcp add --transport http "Atlassian Rovo MCP Server" https://mcp.atlassian.com/v1/mcp
   ```

2. Install the plugin: `copilot plugin install MarlinCollmoorFP/copilot-ticket-workflow` (or a Git URL, or a local path for development).
3. Start it in the repo folder: `copilot --agent ticket-orchestrator`, then send `RR-1234`. Inside a session: `/agent` → `ticket-orchestrator`.
4. Running subagents can be inspected with `/tasks`.

`copilot plugin list` and `/env` show whether the plugin, agents and hooks were loaded.

### Copilot app

The app installs plugins only from marketplaces, so this repo is also a one-plugin marketplace (`.github/plugin/marketplace.json`, name `copilot-ticket-workflow`):

1. **Customize** → marketplace settings control next to the marketplace dropdown → add the repo (`MarlinCollmoorFP/copilot-ticket-workflow` or its Git URL). The repo must be pushed; you need read access and must be signed in to GitHub in the app.
2. Search **Browse** for `ticket-workflow` → **Install**.
3. Check **Customize** → **Installed** that it's enabled, then pick **ticket-orchestrator** in the agent picker.

### Rider Copilot Plugin

1. Clone the repository
2. Configure agents in Rider
3. Add the path to the repository checkout 
![alt text](image.png)
![alt text](image-1.png)

### Publishing an update

Before pushing, bump `version` in both `plugin.json` and the `marketplace.json` entry (same value), as the VS Code plugin docs require for updates.

### JetBrains (Rider)

Not supported: JetBrains IDEs can't install agent plugins and don't run hooks (no guardrails). Use the Copilot CLI in Rider's terminal instead.

## Usage

1. Select **ticket-orchestrator** in the agent picker.
2. Send the ticket key or Jira URL:

   ```
   RR-1234
   https://flaschenpost.atlassian.net/browse/RR-1234
   ```

## Verify after install or changes

Editor validation doesn't prove that models, tools or hooks are applied at runtime. Check once in a disposable session:

1. **Agent Debug Logs**: each agent uses its configured model (`gemini-4-neon` for orchestrator/implementer, `gpt-6.3-astra` for reviewer), and the orchestrator only delegates to `ticket-implementer` and `ticket-reviewer`.
2. **Tools**: the orchestrator can call `getJiraIssue`. If not, fix the server name in its `tools:` using the editor completions.
3. **Hook**: the debug log shows an `agent-guard` `preToolUse` run for the orchestrator's first tool call (e.g. `getJiraIssue`). If *every* tool call is denied, `${PLUGIN_ROOT}` wasn't expanded in the hook command; check the hook error in the debug log.
4. **Script directly** (no agent involved):

   ```powershell
   '{"toolName":"powershell","toolArgs":{"command":"git -C x push"}}' |
     powershell -NoProfile -ExecutionPolicy Bypass -File scripts/agent-guard.ps1
   ```

   Expected: a `deny` decision and exit code 0. Malformed input (e.g. `not-json`) must exit non-zero.

## Files

| File | Purpose |
|---|---|
| `plugin.json` | Agent Plugins 1.0 manifest |
| `com.github.copilot/agents/ticket-*.agent.md` | Agent definitions (role, model, tools, scoped hooks, instructions) |
| `scripts/agent-guard.ps1` | `preToolUse` guard (Windows PowerShell 5.1 or `pwsh`) |

## Troubleshooting

| Symptom | Fix |
|---|---|
| Agents don't appear | Session Target isn't Copilot, `chat.plugins.enabled` is off, or the plugin is disabled under **Customizations → Plugins** |
| Copilot app: "Failed to install plugin … files may be in use" | VS Code, the app and the CLI share `~/.copilot/installed-plugins`, and a running client keeps the plugin loaded. Close VS Code and other Copilot clients, then retry. If it still fails, quit the app, delete `~/.copilot/installed-plugins/copilot-ticket-workflow/ticket-workflow`, restart and install again |
| Unknown tool `Atlassian Rovo MCP Server/…` | Server name differs on your machine; pick the tools via completions on the `tools:` line |
| Jira 403 "app is not installed on this instance" | Re-authenticate the MCP server and select the flaschenpost site; or ask a Jira admin to allow the Atlassian MCP app |
| Tools missing in chat | Restart the MCP server and start a **new** chat (tool lists are fixed per session) |
| Wrong model used | Model ID unknown or not enabled for your plan; check the Agent Debug Logs and the IDs offered by completions on the `model:` line |
| Every tool call of an agent is denied | Hook script not found or failing (fail-closed); see "Verify" step 3 |
| Used in a Local harness session | Not supported: Local sends a different hook payload, so the guard denies every call |
