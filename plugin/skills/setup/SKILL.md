---
name: setup
description: Configure the RoryPlans API token so the RoryPlans MCP server can authenticate. Use when the RoryPlans MCP server shows 401/Unauthorized, when RORYPLANS_MCP_TOKEN is missing, or when the user asks to set up or connect RoryPlans.
argument-hint: "[token]"
---

# Set up the RoryPlans token

Configure `RORYPLANS_MCP_TOKEN` so the RoryPlans MCP server (`https://www.roryplans.ai/api/mcp`) can authenticate.

1. Get the token:
   - If a token was given as the argument (`$ARGUMENTS`, or any text the user typed after the command), use it.
   - Otherwise ask the user to paste their RoryPlans API token. If they don't have one, tell them to create it first: sign in to RoryPlans → **Manage Agents → Connect Platform** (recommended — this also creates the agent ID that dispatch work is queued to), or the **API Tokens** page at https://www.roryplans.ai/api-tokens. An active RoryPlans subscription is required. Then wait for them to paste it.
2. Store it — the mechanism depends on the platform you are running in:
   - **Claude Code**: store it in `~/.claude/settings.json` under the `env` block, merging with any existing content — never overwrite other keys. Use a safe JSON merge, for example:

     ```bash
     python3 - "$HOME/.claude/settings.json" <<'EOF'
     import json, os, sys
     path = sys.argv[1]
     token = os.environ["NEW_RORYPLANS_TOKEN"]
     data = {}
     if os.path.exists(path):
         with open(path) as f:
             data = json.load(f)
     data.setdefault("env", {})["RORYPLANS_MCP_TOKEN"] = token
     with open(path, "w") as f:
         json.dump(data, f, indent=2)
         f.write("\n")
     EOF
     ```

     Pass the token via the `NEW_RORYPLANS_TOKEN` environment variable on the command (`NEW_RORYPLANS_TOKEN='<token>' python3 ...`) rather than interpolating it into the script body.
   - **Codex** and **GitHub Copilot CLI**: both read the token from the process environment (Codex via `bearer_token_env_var`, Copilot CLI by expanding `${RORYPLANS_MCP_TOKEN}` in the MCP header), so append an export line to the user's shell profile (`~/.zshrc`, `~/.bashrc`, or `~/.profile` — pick the one matching `$SHELL` that exists):

     ```bash
     echo "export RORYPLANS_MCP_TOKEN='<token>'" >> ~/.zshrc
     ```

   - **GitHub Copilot in VS Code (agent mode)**: VS Code has no plugin install, so the MCP server is configured in an `mcp.json` file instead. Do **not** take the token in chat and do not write it into any file. Tell the user to add the RoryPlans server to their user-level `mcp.json` (Command Palette → **MCP: Open User Configuration**) using the snippet from the plugin README, which prompts for the token securely (`inputs` with `"password": true`) and stores it in VS Code's secret storage. Then skip to step 5.

3. Never echo the token back in your response, and never write it anywhere other than the settings file or shell profile. Note to the user that the pasted token is part of this chat transcript; if that concerns them, they can instead export `RORYPLANS_MCP_TOKEN` in their shell profile themselves and re-run this check.
4. The token applies from the **next** session started from an environment that has it. Tell the user: restart the app — for Claude Code, start a new session and verify with `claude mcp list` (roryplans should show Connected); for Codex or GitHub Copilot CLI, open a new terminal (so the profile export loads), start `codex` / `copilot`, and verify with `/mcp` (or `copilot mcp list`).
5. In VS Code, start the server from `mcp.json` (the **Start** code lens, or **MCP: List Servers**); VS Code prompts for the token on first start.
6. If it still shows 401 after restart, the token is invalid or expired — create a fresh one in RoryPlans and re-run the setup command.
