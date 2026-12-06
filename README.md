# RoryPlans agent plugins

Connect your coding agent — **Claude Code**, **Codex**, or **GitHub Copilot** — to [RoryPlans](https://www.roryplans.ai): plan management tools and the coding-agent dispatch queue, delivered over the RoryPlans remote MCP server. One repo, one plugin, one manifest per platform.

Installing the plugin gives you:

- **The RoryPlans MCP server**, auto-configured (`https://www.roryplans.ai/api/mcp`) — plan tools (`create_plan`, `modify_plan`, `duplicate_plan`, `list_plans`, `list_tasks`) and dispatch-queue tools (`get_next_task`, `list_pending_tasks`, `complete_task`, `fail_task`).
- **`setup`** — guided token setup (`/roryplans:setup` in Claude Code, `/roryplans/setup` in Copilot CLI).
- **`next`** — pull and execute the next queued dispatch task, then report back. One task per cycle. (`/roryplans:next` in Claude Code, `/roryplans/next` in Copilot CLI.)
- **`tasks`** — list pending dispatch tasks for your agent. (`/roryplans:tasks` in Claude Code, `/roryplans/tasks` in Copilot CLI.)
- **A task-loop skill** the agent uses automatically whenever you talk about RoryPlans plans or queued agent work.

| Platform | Manifest | MCP config | Hook |
| --- | --- | --- | --- |
| Claude Code | `plugin/.claude-plugin/plugin.json` | `plugin/.mcp.json` | `plugin/hooks/hooks.json` |
| Codex | `plugin/.codex-plugin/plugin.json` | `plugin/.mcp.codex.json` | `plugin/hooks/hooks.json` |
| GitHub Copilot CLI | `plugin/.github/plugin/plugin.json` | `plugin/.mcp.copilot.json` | `plugin/hooks/hooks.copilot.json` |

All three share `plugin/skills/`. The marketplace (`.claude-plugin/marketplace.json`) is read by both Claude Code and Copilot CLI.

> This repo was previously named `roryplans/claude-plugin`; GitHub redirects keep existing installs working.

## Install — Claude Code

```bash
claude plugin marketplace add roryplans/agent-plugins
claude plugin install roryplans@roryplans
```

## Install — Codex

```bash
codex plugin marketplace add roryplans/agent-plugins
codex plugin add roryplans
```

The plugin ships a `SessionStart` hook that adds a short reminder to the session context when `RORYPLANS_MCP_TOKEN` is not set (context only — it runs no side effects). Codex's hook trust model marks newly installed or changed plugin hooks for review and skips them until you trust them: run `/hooks` inside a Codex session to review and trust the hook.

If you'd rather skip the plugin and only connect the MCP server:

```bash
codex mcp add roryplans --url https://www.roryplans.ai/api/mcp --bearer-token-env-var RORYPLANS_MCP_TOKEN
```

## Install — GitHub Copilot CLI

```bash
copilot plugin marketplace add roryplans/agent-plugins
copilot plugin install roryplans@roryplans
```

If you installed an earlier version and it shows as disabled, enable it:

```bash
copilot plugin enable roryplans@roryplans
```

Copilot CLI uses its own `sessionStart` hook (`hooks.copilot.json`). It emits JSON `additionalContext` (Copilot ignores plain-text hook output) that tells the agent it is running in Copilot — so the dispatch skills default to agent ID `github_copilot` even when Copilot is backed by a Claude or GPT model — plus the missing-token reminder when `RORYPLANS_MCP_TOKEN` is unset.

Invoke the skills with the plugin-qualified form: `/roryplans/next`, `/roryplans/tasks`, `/roryplans/setup`. Bare `/tasks` is a built-in Copilot CLI command (subagents and background shells), and other bare names can clash with other plugins' skills.

If you'd rather skip the plugin and only connect the MCP server, add this to `~/.copilot/mcp-config.json`:

```json
{
  "mcpServers": {
    "roryplans": {
      "type": "http",
      "url": "https://www.roryplans.ai/api/mcp",
      "headers": { "Authorization": "Bearer ${RORYPLANS_MCP_TOKEN}" },
      "tools": ["*"]
    }
  }
}
```

## GitHub Copilot in VS Code (agent mode)

VS Code picks up plugins installed with the Copilot CLI automatically, so the [Copilot CLI install](#install--github-copilot-cli) above also sets up VS Code. Without the Copilot CLI, install from Copilot Chat instead, sending one command at a time:

```text
/plugin marketplace add roryplans/agent-plugins
/plugin install roryplans@roryplans
```

The plugin adds the RoryPlans MCP server. To skip the plugin and only connect the server, add it to the Copilot Global config at `~/.copilot/mcp-config.json`, the same file Copilot CLI uses:

```json
{
  "mcpServers": {
    "roryplans": {
      "type": "http",
      "url": "https://www.roryplans.ai/api/mcp",
      "headers": { "Authorization": "Bearer ${RORYPLANS_MCP_TOKEN}" }
    }
  }
}
```

Use this format, not the older `.vscode/mcp.json` `servers`/`inputs` setup: VS Code's agent doesn't read `.vscode/mcp.json` directly. Never put the literal token in either file.

Then:

1. Set `RORYPLANS_MCP_TOKEN` in your shell profile (see [Token setup](#token-setup-required)), and fully quit and reopen VS Code so it inherits the variable. If it still can't authenticate, start VS Code from a terminal that has the variable, with `code .`.
2. Open **Chat: Open Customizations → MCP Servers** and start or enable **roryplans**. Approve the trust prompt if one appears.
3. On **Copilot Business or Enterprise**, your organization's Copilot policy must allow MCP servers.

To run assigned work, open Copilot Chat in **Agent** mode. RoryPlans **Manage Agents → Connect Platform → GitHub Copilot** gives you a `.github/prompts/roryplans-next.prompt.md` prompt file, so you can type `/roryplans-next` to pull and run one task. You can also just ask: *"pull the next RoryPlans task for agent github-copilot"* or *"list my RoryPlans plans"*. RoryPlans accepts both `github-copilot` and `github_copilot` as the GitHub Copilot agent ID.

## Token setup (required)

The MCP server authenticates with a RoryPlans API token read from the `RORYPLANS_MCP_TOKEN` environment variable, in Claude Code, Codex, Copilot CLI and VS Code alike.

**Easiest path:** start a session and run the setup command — `/roryplans:setup` in Claude Code, `/roryplans/setup` in Copilot CLI, or ask Codex to run the plugin's `setup` skill. It walks you through creating a token, stores it (Claude Code: `~/.claude/settings.json` `env` block; Codex and Copilot CLI: your shell profile), and tells you how to verify. Then restart. (Note: a token pasted into chat becomes part of that conversation's transcript — use the manual path below if you'd rather keep it out.)

**Manual path:**

1. Sign in to RoryPlans and create a token:
   - **Manage Agents → Connect Platform** (recommended for the dispatch queue — this also creates the agent ID work is dispatched to), or
   - the **[API Tokens](https://www.roryplans.ai/api-tokens)** page.

   An active RoryPlans subscription is required to create tokens.
2. Export it in your shell profile (`~/.zshrc`, `~/.bashrc`, …):

   ```bash
   export RORYPLANS_MCP_TOKEN=rp_your_token_here
   ```

3. Restart your shell (or `source` the profile) and start a new `claude` / `codex` / `copilot` session.
4. Verify: `claude mcp list` should show **roryplans** as connected; in Codex or Copilot CLI, run `/mcp` (or `copilot mcp list`).

> **Important (Claude Code and Copilot CLI):** both expand the `${RORYPLANS_MCP_TOKEN}` placeholder in the plugin's MCP header. If the variable is not set, the bearer token is empty or literal, every call fails with 401, `claude mcp list` shows a warning about the unset variable, and Copilot CLI reports roryplans as needing sign-in. Export the variable in the environment the app starts from, then start a new session. Codex reads the variable by name (`bearer_token_env_var`) and simply fails auth until it's set.

## Usage

Pull and run the next queued task (defaults to agent ID `claude-code` on Claude Code, `codex` on Codex, `github_copilot` on GitHub Copilot):

```
/roryplans:next
```

With a custom agent ID (from Manage Agents — a Custom Platform id or bridge config UUID):

```
/roryplans:next my-custom-agent-id
```

List pending tasks without claiming anything:

```
/roryplans:tasks
```

In Copilot CLI, the same commands are `/roryplans/next`, `/roryplans/next my-custom-agent-id`, and `/roryplans/tasks`. In Codex, invoke the same skills from the `$`/`/skills` menu (`next`, `tasks`, `setup`), or just ask for them by name.

Plan tools work through normal conversation, e.g. *"Create a RoryPlans plan for launching our customer onboarding campaign next month"* or *"List my RoryPlans plans."*

## Troubleshooting

**MCP server shows failed / every call returns 401 Unauthorized**
`RORYPLANS_MCP_TOKEN` is missing, empty, or expired in the environment the app was started from. Re-check the token setup steps above, then start a new session. If the token was revoked, create a new one in RoryPlans. In VS Code, fully quit and reopen it after changing `RORYPLANS_MCP_TOKEN` (or start it with `code .` from a terminal that has the variable), then restart **roryplans** under **Chat: Open Customizations → MCP Servers**.

**No plans found**
Confirm the token belongs to the RoryPlans user you expect, and that the plan is owned by that user or shared with their team.

**`next` / `tasks` returns "Agent not found or not owned by you"**
No agent with that ID exists for your account. For GitHub Copilot, create or connect the `github_copilot` platform in RoryPlans **Manage Agents**, or pass a Custom Platform agent id explicitly.

**`next` / `tasks` reports no pending tasks**
Dispatch tools only return work queued for the matching agent ID. Check the agent ID in RoryPlans **Manage Agents** and make sure work has actually been dispatched to it. If you connected via a Custom Platform or extra bridge, pass its id explicitly, e.g. `/roryplans:next <agentId>` (Copilot CLI: `/roryplans/next <agentId>`).

**Copilot CLI doesn't show the skills**
Run `copilot plugin list` to confirm `roryplans` is installed and enabled, and check `~/.copilot/logs` for skill load errors. Versions before 0.4.0 had unquoted `argument-hint` values that Copilot rejected — update with `copilot plugin update roryplans@roryplans`.

**Token creation blocked**
Creating API tokens or OAuth clients requires an active RoryPlans subscription.

## More

Full connector documentation (including OAuth setup for the Claude apps): https://www.roryplans.ai/documentation/claude-connector
