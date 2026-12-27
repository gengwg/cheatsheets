## Usage

- new line: ctrl + J
- plan/build mode: shift + tab

Resume the last session (run from the same project directory — sessions are project-scoped):
```
opencode -c          # short for --continue
```

Pick a specific session:
```
opencode session list          # shows all sessions + IDs for this project
opencode -s <sessionID>        # resume it
```

The right-hand panel shows session/context info. Toggle it with <leader>b = ctrl+x b (leader key defaults to ctrl+x, then press b).                                                     

Inside the TUI itself you can also switch between sessions from the session list dialog, without exiting.      


Use /undo (or ctrl+x u) — it reverts the last message and restores the original text into the input area so you can edit and re-send it.


### OpenCode 2 session and tab navigation

These notes use OpenCode 2.2.5. The leader key is `Ctrl+X`: press and release it, then promptly press the next key.

- Switch sessions: `Ctrl+X`, then `l`; use `Up`/`Down` and `Enter`.
- Close the current session tab without quitting OpenCode: `Ctrl+X`, then `w`. The session remains available in the session list.
- Next/previous session tab: `Ctrl+X`, then `]`/`[`. These are custom bindings; merge the following into your existing `~/.config/opencode/cli.json` rather than replacing the file:

```json
{
  "$schema": "https://opencode.ai/v2/cli.json",
  "keybinds": {
    "session.tab.next": ["ctrl+tab", "alt+down", "<leader>]"],
    "session.tab.previous": ["ctrl+shift+tab", "alt+up", "<leader>["]
  }
}
```

The arrays retain OpenCode's default shortcuts and add the leader alternatives. The leader-based bindings avoid relying on `Ctrl+Tab` or `Alt+Up`/`Alt+Down` in Terminator.


## Remote Control

In OpenCode V2, `opencode pair` is the closest equivalent to Claude Code’s Remote Control. It connects a browser or the OpenCode app to the server running on your machine, so your files, sessions, and tool execution stay there.

Run this on the machine hosting your project:

```
cd /path/to/project
opencode pair --remote
```

Then:

- Confirm the prompt about exposing the server through OpenTunnel (first time only).
- Open the printed link in your browser, or scan the QR code with the OpenCode app.
- Control your OpenCode sessions through the web interface.

The remote connection is end-to-end encrypted and password-protected. Pairing links are single-use and expire after five minutes.

Paired devices stay signed in until you change the server password, which signs every session out (browser cookies expire after 400 days). Remote access also stays on after pairing. To undo either:

```
opencode service set password <new-password>  # signs out every paired device
opencode service set remote false             # turns remote access off
```

Run both from a normal terminal, not inside OpenCode: `service set` stops the background service before it saves, so from inside a session the setting can be lost ([#58220](https://github.com/anomalyco/opencode/issues/58220), seen in the 2.6.7 source). Start the service again with `opencode service start`.

## Authenticate MCPs using interactive OAuth

```
opencode mcp auth notion
opencode mcp auth granola
opencode mcp auth grafana
```

Each one opens your browser for the OAuth consent flow — approve access, and opencode stores the tokens for future sessions.

Handy related commands:

```
opencode mcp list           # shows all servers + connection/auth status
opencode mcp debug notion   # troubleshooting if the flow misbehaves
opencode mcp logout notion  # revoke stored credentials
```

`.config/opencode/opencode.jsonc`

```
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "slack": {
      "type": "local",
      "command": [
        "zsh",
        "-c",
        "set -a; source ~/.config/slack-mcp/token.env; set +a; exec npx -y slack-mcp-server@1.3.0 --transport stdio"
      ],
      "enabled": true
    },
    "gitlab": {
      "type": "remote",
      "url": "https://gitlab.com/api/v4/mcp",
      "enabled": true
    },
    "context7": {
      "type": "local",
      "command": ["npx", "-y", "@upstash/context7-mcp"],
      "enabled": true
    },
    "filesystem": {
      "type": "local",
      "command": ["npx", "-y", "@modelcontextprotocol/server-filesystem", "/home/gengwg/myfiles"],
      "enabled": true
    },
    "pdf": {
      "type": "local",
      "command": ["npx", "-y", "@modelcontextprotocol/server-pdf", "--stdio"],
      "enabled": true
    },
    "blender": {
      "type": "local",
      "command": ["uvx", "blender-mcp"],
      "enabled": true
    },
    "kubernetes": {
      "type": "local",
      "command": ["npx", "-y", "mcp-server-kubernetes"],
      "environment": {
        "KUBECONFIG": "/home/gengwg/.kube/mcp-merged.yaml"
      },
      "enabled": true
    },
    "grafana": {
      "type": "remote",
      "url": "https://mcp.grafana.com/mcp",
      "enabled": true
    },
    "desktop-commander": {
      "type": "local",
      "command": ["npx", "-y", "@wonderwhy-er/desktop-commander@latest"],
      "enabled": true
    },
    "notion": {
      "type": "remote",
      "url": "https://mcp.notion.com/mcp",
      "enabled": true
    },
    "granola": {
      "type": "remote",
      "url": "https://mcp.granola.ai/mcp",
      "enabled": true
    }
  }
}
```

Verify all connected:

```
❯ kubectl config view --flatten > ~/.kube/mcp-merged.yaml
❯ oc mcp list

┌  MCP Servers
│
●  ✓ slack connected
│      zsh -c set -a; source ~/.config/slack-mcp/token.env; set +a; exec npx -y slack-mcp-server@1.3.0 --transport stdio
│
●  ✓ gitlab connected
│      https://gitlab.com/api/v4/mcp
│
●  ✓ context7 connected
│      npx -y @upstash/context7-mcp
│
●  ✓ filesystem connected
│      npx -y @modelcontextprotocol/server-filesystem /home/gengwg/myfiles
│
●  ✓ pdf connected
│      npx -y @modelcontextprotocol/server-pdf --stdio
│
●  ✓ blender connected
│      uvx blender-mcp
│
●  ✓ kubernetes connected
│      npx -y mcp-server-kubernetes
│
●  ✓ grafana connected
│      zsh -c set -a; source ~/.config/grafana-mcp/token.env; set +a; exec $HOME/.local/bin/mcp-grafana
│
●  ✓ desktop-commander connected
│      npx -y @wonderwhy-er/desktop-commander@latest
│
●  ✓ notion connected
│      https://mcp.notion.com/mcp
│
●  ✓ granola connected
│      https://mcp.granola.ai/mcp
│
└  11 server(s)
```

## Useful plugins

Browse the full ecosystem: <https://opencode.ai/docs/ecosystem/>

Add to `~/.config/opencode/opencode.jsonc` under `"plugin"`, then restart opencode (bun auto-installs them on startup):

```
{
  "plugin": [
    "opencode-gitlab-plugin",
    "opencode-scheduler",
    "opencode-notify",
    "opencode-dynamic-context-pruning",
    "opencode-supermemory",
    "opencode-tavily",
    "opencode-worktree",
    "opencode-pty"
  ]
}
```

- `opencode-gitlab-plugin` — MR review, issues, pipelines, CI/CD tools
- `opencode-scheduler` — recurring jobs via systemd/launchd with cron syntax
- `opencode-notify` — desktop notification when a task finishes/needs you
- `opencode-dynamic-context-pruning` — prunes stale tool output, saves tokens (big win with many MCP servers)
- `opencode-supermemory` — persistent memory across sessions (needs API key)
- `opencode-tavily` — web search/extraction/crawling (needs API key, free tier)
- `opencode-worktree` — zero-friction git worktrees for parallel work
- `opencode-pty` — run/interact with background processes in a PTY

Auth-subscription plugins (use a plan instead of API billing):

- `opencode-gemini-auth` — existing Gemini plan
- `opencode-google-antigravity-auth` — Google Antigravity free models (OAuth)

NOTE: ChatGPT Plus / GitHub Copilot / GitLab Duo subscriptions are supported natively via `/connect` with zero setup.
