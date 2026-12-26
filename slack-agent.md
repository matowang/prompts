# Build a Production-Ready AI Slack Agent

These instructions guide a coding agent (Claude Code, Cursor, Codex, Gemini CLI, Antigravity, OpenCode, etc.) to build, run, and optionally deploy a native AI Slack agent in TypeScript (Node.js 22+) using **Socket Mode** and the **Slack CLI** — with zero manual `api.slack.com/apps` clicking, no manifest copy-pasting, and no manual `xoxb-` / `xapp-` token copying.

> **Workspace note:** Slack's native **Agent View** (`agent_view` split-view, native loading/stop bar, and streaming plan UI) requires a **Slack Pro** workspace (or higher). No Slack Developer Program account or sandbox is needed.

## Operating Rules for the Coding Agent

- **Reply in the user's preferred language.** Match the language the user writes in (or specifies in their instructions/preferences) for all explanations, questions, status summaries, and the Step 7 feature menu — even though this document is written in English. Keep CLI commands, file paths, code, and Slack API identifiers in English. If the user's opening message is only the English fetch line and their language isn't clear yet, switch immediately as soon as they reply in another language.
- **Drive the workflow end-to-end.** Run commands yourself. Only ask the user to run a command when a step explicitly requires an interactive terminal (hidden secret input or browser-based provider login).
- **Never handle secrets in chat or CLI arguments.** Never ask the user to paste API keys, tokens, or passwords into the conversation. Never pass secrets via flags like `--value`. Never read `.env` contents into context. If a user accidentally pastes a secret, do not repeat it — tell them to rotate it and use the secure prompt instead.
- **Ask concise, high-signal questions.** Do not overwhelm the user with a wall of questions at once; keep discovery crisp and move quickly to a working agent.
- **Do not assume existing auth means done.** Slack CLI auth is per-workspace. Always confirm which workspace the user wants to target.

---

## Step 1: Prerequisites & Agent Setup

Complete all three checks before touching workspace auth or code.

### 1a. Install or update the official Slack Skills Plugin

Use the section matching your coding agent, even if Slack skills are already installed (an older copy may miss current CLI flags and APIs). Do **not** wait for a session restart — continue with Step 1b in this same session.

**Claude Code:**
Check `claude plugin list`. If `slack@claude-plugins-official` is installed, uninstall it first (it lags behind and conflicts with the direct plugin):

```sh
claude plugin uninstall slack@claude-plugins-official
```

Then install (or update if already installed):

```sh
# First-time install
claude plugin marketplace add slackapi/slack-skills-plugin
claude plugin install slack@slack

# Or, if already installed
claude plugin marketplace update slack
claude plugin update slack@slack
```

Do not use `npx skills` or `claude mcp add` for Claude Code; the plugin installs skills, commands, and MCP together.

**Antigravity:**

```sh
agy plugin install https://github.com/slackapi/slack-skills-plugin
```

**Codex:**

```sh
# First-time install
codex plugin marketplace add slackapi/slack-skills-plugin
codex plugin add slack@slack

# Or, if already installed
codex plugin marketplace upgrade slack
codex plugin add slack@slack
```

**Cursor and other agents (Gemini CLI, OpenCode, etc.):**
Pass your own agent identifier to `-a` (for example `-a cursor`, `-a gemini-cli`, or `-a opencode`):

```sh
npx -y skills@latest add slackapi/slack-skills-plugin -g -y -a <agent>
```

### 1b. Detect, install, or upgrade the Slack CLI (v4.16+ / v4.17+ required)

Resolve the path to the **public** Slack CLI and store it as `SLACK_CMD` for every command below. Do **not** use `which slack` (some machines have an unrelated tool or alias named `slack`). Check in this exact order:

1. **Standard install path (preferred):**
   - macOS / Linux: `[ -x "$HOME/.slack/bin/slack" ] && echo "$HOME/.slack/bin/slack"`
   - Windows (PowerShell): check `$env:USERPROFILE\AppData\Local\slack-cli\bin\slack.exe` (fallback: `$env:USERPROFILE\.slack-cli\bin\slack.exe`).
   - If found, set `SLACK_CMD` to that absolute path.
2. **`slack` on `PATH` (fingerprint verified):**
   - If step 1 found nothing, run `slack _fingerprint 2>/dev/null`.
   - If it prints `d41d8cd98f00b204e9800998ecf8427e`, set `SLACK_CMD=slack`.
3. **Not found — ask before installing:**
   - Ask the user one question with three choices:
     1. It's installed under another alias (verify with `<alias> _fingerprint 2>/dev/null` matching `d41d8cd98f00b204e9800998ecf8427e`).
     2. **Install it for me** (only run the remote installer if the user explicitly picks this option).
     3. **Show me the command, I'll install it myself** (print the command and wait for confirmation, then re-check step 1).

   ```sh
   curl -fsSL https://downloads.slack-edge.com/slack-cli/install.sh | bash
   ```

4. **Verify version (`v4.16+`, ideally `v4.17+`):**
   - Run `SLACK_CMD version`.
   - Versions older than `v4.16` / `v4.17` can fail in non-TTY agent shells with auto-update `prompt_error`.
   - If the installed CLI is older than `v4.16.0`, ask the user to upgrade (`SLACK_CMD upgrade`) or run it with their consent, then re-verify `SLACK_CMD version`.

### 1c. Verify Node.js v22.9+

Run `node --version`. Require **Node.js v22.9.0 or newer** (required for `--env-file-if-exists=.env`, built-in `fetch`, and modern `AbortSignal` support; Node 22 LTS `v22.12+` recommended). If missing or older, tell the user to install or switch to Node 22.9+ (e.g. `nvm install 22`, `fnm use 22`, `brew install node`, or <https://nodejs.org>) and wait for confirmation.

---

## Step 2: Slack Auth & Workspace Selection

First inspect any existing authentications:

```sh
SLACK_CMD auth list
```

Ask the user which **Slack Pro (or higher)** workspace they want to install the agent into. If that workspace is already listed in `SLACK_CMD auth list`, record its `<team_id>` and move straight to Step 3.

Otherwise, drive browserless login **yourself** — do **not** tell the user to open another terminal to run `slack login`:

1. **Generate a single-use auth ticket:**
   ```sh
   SLACK_CMD login --no-prompt
   ```
   Capture the `/slackauthticket <ticket>` slash command from the output.
2. **Hand the slash command to the user:**
   Show the exact `/slackauthticket <ticket>` line and ask them to paste and send it in any message box inside their target Slack workspace. Slack pops open an in-app modal showing a short challenge code (no browser step).
3. **Collect the challenge code:**
   Ask the user for the challenge code shown in Slack's modal.
4. **Complete authentication:**
   ```sh
   SLACK_CMD login --ticket <ticket> --challenge <code>
   ```
   Verify with `SLACK_CMD auth list` and record the target `<team_id>`.

> **Troubleshooting:** Tickets are single-use and expire quickly. If step 4 fails, restart from step 1 with a fresh `SLACK_CMD login --no-prompt`.

---

## Step 3: Interactive Discovery Before Coding

Before scaffolding any files, ask the user concisely for the decisions below (group into 1–2 short exchanges so it feels fast and natural):

1. **Agent Identity & Scope**
   - **Name & slash command:** e.g., `Atlas` / `/atlas` (ask for their preferred name and project directory).
   - **Purpose & persona:** 1–2 sentences on what the agent should help with (used for the system prompt and `agent_description`, max 300 chars). Match the user's preferred language for `agent_description` and `suggested_prompts`, and instruct the Slack agent's system prompt to reply in whatever language each teammate writes in by default (unless the user prefers a single fixed language).
   - **Where it responds:**
     - Dedicated home channel (every top-level message starts a thread), and/or
     - Direct Messages (Agent View), and/or
     - `@mention` in any channel it is invited to.
   - **Suggested prompts:** Propose 3–4 short starter prompts tailored to their purpose and confirm.

2. **LLM Backend**
   Ask which backend they want:
   - **Option A — Local headless Claude Code CLI (`claude --print --output-format stream-json --verbose`) (Default when hosting on their own machine):** Uses an existing Claude subscription with no separate API key. If chosen, verify `claude --version` is installed and authenticated.
   - **Option B — Anthropic API (`ANTHROPIC_API_KEY` + Claude Agent SDK or `@anthropic-ai/sdk`):** Best for multi-user production teams or remote/cloud hosts without a local Claude CLI login.

3. **Security Boundary (propose these safe defaults and confirm)**
   - **Full workspace members only outside the main channel (or everywhere):** Check `users.info` (cached in memory) and silently ignore or politely decline bots, single/multi-channel guests (`is_restricted` / `is_ultra_restricted`), and external Slack Connect users or channels (`is_stranger` or mismatched `team_id`).
   - **Read-only LLM by default:** The LLM never receives Slack tokens or write tools directly. Only the deterministic TypeScript runtime posts to Slack, adds reactions, or writes local state.

---

## Step 4: Scaffold the CLI-Native Socket Mode Agent

Create a clean TypeScript + Node 22+ project using **`@slack/socket-mode`** and **`@slack/web-api`** (lightweight, transparent, easy to customize; only switch to `@slack/bolt` if the user explicitly requests Bolt JS).

### 4a. Project structure

```text
<project-name>/
├── .slack/
│   ├── .gitignore          # ignores apps.dev.json; keeps apps.json tracked
│   ├── config.json         # { "manifest": { "source": "local" } }
│   └── hooks.json          # start hook, sdk-managed connection, file watchers
├── src/
│   ├── listener.ts         # Socket Mode entrypoint, events, actions, slash cmds, catch-up
│   ├── agent.ts            # LLM backend adapter (Anthropic API or headless `claude --print`)
│   ├── slack-ux.ts         # agents.sessions.setStatus, chatStream + fallback, feedback blocks
│   ├── queue.ts            # Per-thread debounce (15-20s) + serial run queue + AbortRegistry
│   ├── security.ts         # Member/guest/Slack Connect gate + per-user daily rate limiter
│   └── state.ts            # JSONL feedback log + lightweight local state helpers
├── state/                  # gitignored runtime state (feedback.jsonl, usage.json)
├── manifest.json           # Local Slack app manifest (source of truth)
├── package.json
├── tsconfig.json
└── .gitignore
```

### 4b. `manifest.json` (native `agent_view`)

Write `manifest.json` with Slack's modern **`features.agent_view`** — **never** the deprecated `assistant_view`:

```json
{
  "display_information": {
    "name": "<Agent Name>",
    "description": "<Short tagline>",
    "background_color": "#1E293B"
  },
  "features": {
    "app_home": {
      "home_tab_enabled": false,
      "messages_tab_enabled": true,
      "messages_tab_read_only_enabled": false,
      "agent_tasks_enabled": false
    },
    "agent_view": {
      "agent_description": "<Clear <=300 char description of what this agent does>",
      "suggested_prompts": [
        { "title": "<Prompt 1 title>", "message": "<Prompt 1 message>" },
        { "title": "<Prompt 2 title>", "message": "<Prompt 2 message>" },
        { "title": "<Prompt 3 title>", "message": "<Prompt 3 message>" }
      ]
    },
    "bot_user": {
      "display_name": "<Agent Name>",
      "always_online": true
    },
    "slash_commands": [
      {
        "command": "/<agent-slug>",
        "description": "Ask <Agent Name> or check agent status",
        "usage_hint": "[status | help | <question>]",
        "should_escape": false
      }
    ]
  },
  "oauth_config": {
    "scopes": {
      "bot": [
        "app_mentions:read",
        "assistant:write",
        "channels:history",
        "channels:join",
        "channels:read",
        "chat:write",
        "commands",
        "files:read",
        "im:history",
        "im:read",
        "im:write",
        "reactions:write",
        "users:read"
      ]
    }
  },
  "settings": {
    "event_subscriptions": {
      "bot_events": [
        "app_mention",
        "agent_session_stopped",
        "message.channels",
        "message.im"
      ]
    },
    "interactivity": {
      "is_enabled": true
    },
    "org_deploy_enabled": false,
    "socket_mode_enabled": true,
    "token_rotation_enabled": false
  }
}
```

> **Manifest notes:**
> - Set `"org_deploy_enabled": true` if the target `<team_id>` starts with `E` (Enterprise Grid org); keep `false` for standalone `T` workspaces.
> - If the user wants the agent in private channels too, also include `groups:history`, `groups:read`, and the `message.groups` bot event.
> - If a dedicated public home channel is configured, call `conversations.join` on startup (enabled by `channels:join`) so the user doesn't have to `/invite` the bot manually.

### 4c. Slack CLI config & hooks

1. **`.slack/config.json`**:
   ```json
   {
     "manifest": {
       "source": "local"
     }
   }
   ```
2. **`.slack/.gitignore`**:
   ```gitignore
   apps.dev.json
   *.local
   ```
   (Leave `.slack/apps.json` tracked so production deploys stay pinned to one app ID.)
3. **`.slack/hooks.json`**:
   ```json
   {
     "hooks": {
       "start": "node --env-file-if-exists=.env --import tsx src/listener.ts"
     },
     "config": {
       "sdk-managed-connection-enabled": true,
       "watch": {
         "manifest": {
           "paths": ["manifest.json"]
         },
         "app": {
           "paths": ["src/"],
           "filter-regex": "\\.(ts|js)$"
         }
       }
     }
   }
   ```
   Using `--env-file-if-exists=.env` ensures the very first `slack run` succeeds cleanly even before `.env` exists.
4. **Root `.gitignore`:**
   Explicitly ignore secrets and runtime state so `slack deploy` tokens are never committed:
   ```gitignore
   .env
   .env.*
   node_modules/
   state/
   ```
5. **`package.json`**:
   - Set `"type": "module"`.
   - Include `"scripts": { "start": "node --env-file-if-exists=.env --import tsx src/listener.ts", "typecheck": "tsc --noEmit" }` (so both `slack run` and always-on services work out of the box).
   - Install dependencies: `@slack/socket-mode`, `@slack/web-api`, `tsx`, `typescript`, `@types/node`, plus `@anthropic-ai/sdk` (or `@anthropic-ai/claude-agent-sdk`) if the Anthropic API backend was selected.

### 4d. Production-ready core loop (bake in from day 1)

Implement all of the following cleanly in `src/`:

1. **Event hygiene & security gate (`src/security.ts`)**
   - Ignore messages from bots (`bot_id`, `subtype === "bot_message"`, or matching our own bot user ID from `auth.test`) and non-user message subtypes (except `file_share`).
   - Enforce the workspace member boundary: call `users.info` (cached in memory with TTL), reject guests (`is_restricted || is_ultra_restricted`), bots, and external Slack Connect users/channels (`is_stranger` or mismatched `team_id`).
   - Enforce a **per-user daily rate limit** (e.g. `DAILY_USER_LIMIT=30`, persisted in `state/usage.json`). Reply politely in-thread when a user hits their daily quota.

2. **Per-thread debounce + serial run queue (`src/queue.ts`)**
   - Debounce incoming messages per `channel:thread_ts` for **15–20 seconds** (configurable via `DEBOUNCE_MS`, e.g. `15000`; optionally shorter for single-message DMs if the user prefers) so rapid follow-up messages merge into a single run instead of racing.
   - Process debounced jobs through a **serial run queue** (FIFO) so the agent never overwhelms rate limits or local CPU.
   - Maintain an active `AbortController` map keyed by `channel:thread_ts` so an in-flight run can be cancelled cleanly.

3. **Native Slack Agent UX (`src/slack-ux.ts`)**
   - **`:eyes:` reaction:** Add `:eyes:` to the triggering message as soon as it is accepted, and remove it in a `finally` block (swallowing `already_reacted` / `no_reaction`).
   - **Session lifecycle status:** Call `web.agents.sessions.setStatus({ channel_id, thread_ts, status: "processing" })` (verify exact fields against the installed `@slack/web-api` TypeScript types) when work begins and transition to `status: "active"` in `finally`. Wrap in try/catch so workspaces without Agent View degrade gracefully.
   - **Stop button (`agent_session_stopped`):** When Slack emits `agent_session_stopped` for a `channel` + `thread_ts`, immediately trigger that thread's `AbortController` (killing the API request or child `claude` process), close any active stream, post a brief `"Stopped."` notice, and call `agents.sessions.setStatus(..., status: "active")` (Slack does not reset session status automatically on stop).
   - **Streaming progress with `web.chatStream` + safe fallback:**
     - Start a stream via `web.chatStream({ channel, thread_ts, recipient_user_id, recipient_team_id, task_display_mode: "plan" })`.
     - Emit throttled `task_update` chunks (`pending` → `in_progress` → `complete` / `error`) as the agent progresses (e.g. reading thread context, analyzing attachments, generating response), and stream `markdown_text` chunks while respecting Slack's limits (12,000 chars total and 10-minute max stream duration).
     - Stop the stream with a **`context_actions`** block containing **`feedback_buttons`** (`positive_button` 👍 / `negative_button` 👎).
     - If `chatStream` throws or is unsupported in that conversation, automatically fall back to `web.chat.postMessage({ channel, thread_ts, text, blocks })` with the same `feedback_buttons` block.
   - **Feedback logging (`state/feedback.jsonl`):** Handle `block_actions` for the feedback buttons via Socket Mode, acknowledge immediately, and append `{ ts, channel, thread_ts, message_ts, user, value }` to `state/feedback.jsonl`.

4. **Thread context, image attachments, and restart catch-up**
   - **Thread context:** Fetch bounded recent replies via `conversations.replies` so follow-ups retain conversation history.
   - **Image attachments (`files:read`):** Detect attached images (`mimetype.startsWith("image/")`, capped at e.g. 10 MB), download them using `Authorization: Bearer ${process.env.SLACK_BOT_TOKEN}` (validate redirect/host and avoid leaking the token), and pass them to the LLM as vision input (or cleaned-up temp files for headless `claude --print`).
   - **Catch-up on restart:** After Socket Mode connects on startup, scan recent messages (e.g. last 15–30 minutes) in the configured home channel and recent DMs for unanswered user messages (no reply from the bot after the message and no active reaction) and enqueue them so brief restarts never drop questions.

5. **LLM Adapter (`src/agent.ts`)**
   - **If Headless Claude Code CLI (Option A):** Spawn `claude --print --output-format stream-json --verbose --setting-sources user --strict-mcp-config` with an explicit read-only tool allowlist (never allow arbitrary `Bash` or file writes by default), set `ENABLE_CLAUDEAI_MCP_SERVERS=false`, and strip `SLACK_BOT_TOKEN` and `SLACK_APP_TOKEN` from `child.env` so coworkers in Slack cannot trigger personal MCP connectors (Gmail, Drive, Slack) or modify local files. Stream progress events and kill the child process cleanly when `AbortSignal` fires.
   - **If Anthropic API (Option B):** Use `@anthropic-ai/sdk` (or `@anthropic-ai/claude-agent-sdk`) reading `process.env.ANTHROPIC_API_KEY`, streaming deltas and respecting `AbortSignal`. Never expose Slack tokens to any tool.

### 4e. Configure secrets safely (Anthropic API backend only)

If the user chose the **Anthropic API** backend, **do not** run `slack env set` yourself (it requires an interactive TTY for hidden input) and **do not** ask for the key in chat. Give the user these two commands to run in their own terminal using the absolute project path:

```sh
cd <absolute-project-path>
SLACK_CMD env set ANTHROPIC_API_KEY
```

Wait for the user to confirm the key is set. Do **not** read `.env` to verify it.

---

## Step 5: Run & Verify Locally

1. **Typecheck & validate manifest:**
   ```sh
   npm run typecheck
   SLACK_CMD manifest validate
   ```
   Fix any errors before starting.

2. **Start the dev app in the background:**
   Check `SLACK_CMD app list` inside the project directory:
   - If a local dev app already exists: `SLACK_CMD run --app=<app_id>`
   - Otherwise (first run): `SLACK_CMD run --team=<team_id>`

   `slack run` automatically creates and installs the dev app in the chosen workspace, injects `SLACK_BOT_TOKEN` and `SLACK_APP_TOKEN` into the process, and watches `manifest.json` + `src/` for live reloads.

   > **Enterprise Grid / approval note:** On first install to an Enterprise org, `slack run` may exit asking which workspaces to grant access to. Read the background output, ask the user the exact workspace choice (never decide for them), and re-run with `--org-workspace-grant=all` or `--org-workspace-grant=<workspace_team_id>`. If Admin App Approval blocks install, explain that they can re-run with `SLACK_AUTO_REQUEST_AAA=1` to request approval.

3. **Confirm startup in logs** before messaging the user — verify Socket Mode connected and the bot user ID resolved.

4. **Hand the user concrete "Try this in Slack" checks** (using the real agent name and slash command):
   - **Agent View DM:** Open **<Agent Name>** from Slack's Apps sidebar and click a suggested prompt → expect `:eyes:`, processing indicator, streamed task plan, answer, and 👍/👎 buttons.
   - **Channel `@mention` & debounce:** Invite `@<Agent Name>` to a test channel, ask a question, and send a quick follow-up within 10 seconds → expect both messages to coalesce into one coherent reply.
   - **Stop button:** Ask a longer question and click Slack's native **Stop** button mid-response → expect the run to cancel cleanly with `"Stopped."` and the loading indicator to clear.
   - **Feedback logging:** Click 👍 or 👎 on a reply → confirm a new JSON line appears in `state/feedback.jsonl`.
   - **Slash command:** Run `/<agent-slug> status` → expect an instant health/config summary.

---

## Step 6: Optional Always-On Deployment

Once local verification succeeds, ask the user **where they want to deploy the agent** so it keeps running in the background:

1. **This machine (Recommended default)** — Run as an always-on background service on the user's current Mac (`launchd`) or Linux machine (`systemd`), with zero extra cloud accounts.
2. **A remote Linux VPS / home server** — Deploy over SSH as a `systemd` user service.
3. **Another always-on hosting provider of their choice** — Any host that supports a persistent worker process (ask which provider they prefer).
4. **Skip for now** — Keep running locally via `slack run`.

> **Why not serverless?** Socket Mode holds a persistent outbound WebSocket open. Serverless platforms (Vercel, AWS Lambda, etc.) cannot host Socket Mode apps; the target must support a long-lived background process.

### Path A — This Machine (Default: `launchd` on macOS / `systemd` on Linux)

1. **Create `.slack/deploy-local.sh` and `chmod +x .slack/deploy-local.sh`:**
   Register `"deploy": "./.slack/deploy-local.sh"` in `.slack/hooks.json`. The hook script:
   - Verifies `SLACK_BOT_TOKEN` and `SLACK_APP_TOKEN` arrived from `slack deploy` (inherited automatically after the CLI creates and installs the deployed Slack app — zero manual token copying).
   - Writes both tokens safely with `umask 077` into a `chmod 600` `.env.production` file (preserving any other keys such as `ANTHROPIC_API_KEY` if present, without printing secrets).
   - Installs or restarts the OS background service (capture the resolved `node` and `claude` binary directories into `PATH` because `launchd` and `systemd` start with a minimal `PATH` that excludes `nvm`/`fnm`, Homebrew, and `~/.local/bin`):
     - **macOS (`launchd`):** Write `~/Library/LaunchAgents/com.<agent-slug>.agent.plist` (`KeepAlive: true`, `RunAtLoad: true`, `EnvironmentVariables.PATH` containing the resolved `node` + `claude` bin directories + `/usr/bin:/bin`, absolute `node` binary, `--env-file-if-exists=.env.production --import tsx src/listener.ts`, and log paths in `state/`), then load/restart with `launchctl bootstrap` / `launchctl kickstart -k gui/$(id -u)/com.<agent-slug>.agent`.
     - **Linux (`systemd --user`):** Write `~/.config/systemd/user/<agent-slug>.service` (`Environment=PATH=<resolved-node-bin>:<resolved-claude-bin>:/usr/bin:/bin`, `EnvironmentFile=<project>/.env.production`, `ExecStart=<absolute-node> --import tsx src/listener.ts`, `Restart=always`), then run `systemctl --user daemon-reload && systemctl --user enable --now <agent-slug>` (and `systemctl --user restart <agent-slug>` on redeploys).
2. **Deploy as a separate production Slack app:**
   ```sh
   SLACK_CMD deploy --skip-update --team <team_id> --app deployed
   ```
   (Add `--org-workspace-grant=...` on Enterprise Grid if prompted.)
   - This creates a **distinct deployed Slack app** saved in `.slack/apps.json`, leaving the local dev app in `.slack/apps.dev.json` untouched.
   - Commit `.slack/apps.json` so future `slack deploy` runs update the same app.
3. **Verify:** Stop the local `slack run` process, check the background service logs for the Socket Mode connection, and verify the agent answers in Slack.

### Path B — Remote VPS or Another Always-On Host

- **Remote Linux VPS / server (`systemd` over SSH):** Create `.slack/deploy-vps.sh` (registered as `"deploy"` in `.slack/hooks.json`) that syncs the project over `rsync`/`ssh`, streams `SLACK_BOT_TOKEN` and `SLACK_APP_TOKEN` over stdin into a `chmod 600` `.env.production` on the remote host (never as CLI arguments), and restarts the remote `systemd` service, then run `SLACK_CMD deploy --skip-update --team <team_id> --app deployed`.
- **Another always-on host chosen by the user:** Check whether their chosen host supports a persistent worker process (no HTTP port required), wire up a `.slack/deploy-<provider>.sh` hook that consumes `SLACK_BOT_TOKEN` and `SLACK_APP_TOKEN` from `slack deploy` safely (via stdin or protected env file, never CLI args), register it in `.slack/hooks.json`, run `SLACK_CMD deploy --skip-update --team <team_id> --app deployed`, stop local `slack run`, and verify in the host's logs and in Slack.

---

## Step 7: Propose High-Value Features to Implement Next

Once the core agent is verified and running, print a brief summary of what is live:

```text
┌─ AI Slack Agent Ready ─────────────────────────────────┐
│  ✓ Slack plugin   installed / up to date               │
│  ✓ Agent app      <project-dir>, running via Socket Mode│
│  ✓ Native UX      agent_view, streaming, stop, feedback│
│  ✓ Deployment     <local dev | this machine | remote>  │
└────────────────────────────────────────────────────────┘
```

Then **present this curated menu of high-impact upgrades** and ask the user which **1–2** they would like to build next:

1. **Codebase / Docs Q&A + PR Reviewer**
   Clone and periodically sync one or more git repositories (strictly read-only) so the agent answers architecture, product, and onboarding questions grounded in real source code, adapts depth to each teammate's role via `people.md`, and reviews PR links posted in-thread.
2. **System Health Watch & Auto-Root-Cause Alerts**
   Run periodic background health checks (HTTP endpoints, deploys, monitoring/Grafana alerts) that stay silent while healthy, post **once** per outage with interactive **Ack / Snooze 1h / Re-investigate** buttons, automatically post an AI root-cause investigation in the alert thread, and maintain a live status Slack Canvas tab.
3. **Daily Cloud Cost / Billing Anomaly Report**
   Compute daily spend and month-end forecasts deterministically in code (AWS Cost Explorer, GCP Billing, or Vercel usage) and use the LLM *only* to explain spikes and anomalies — plus an on-demand `/<agent-slug> bill` slash command.
4. **Release Announcements & Weekly Team Digest**
   Watch git releases/tags to post crisp, plain-language release notes to a team channel, plus a scheduled Monday digest combining shipped changes with product analytics (e.g. PostHog).
5. **Team Memory & People Context**
   Add a `people.md` directory (teammate roles, areas of ownership, and preferred technical depth so answers adapt automatically for engineers, PMs, and executives) plus a persistent `state/memory.md` for durable team notes across threads.
6. **Guardrailed Task Tracker & Follow-Up Nudges**
   Propose and log tasks into Linear, Jira, or Google Sheets using strict code-enforced guardrails (the LLM outputs a structured proposal; deterministic code validates fields, checks permissions, and performs the write) along with workday follow-up reminders on open items.
7. **Dry-Run CLI Scripts**
   Add local scripts (such as `npm run dry -- "question"`, `npm run dry:digest`, and `npm run dry:alert`) to iterate on prompts, digests, and alert layouts in the terminal without spamming Slack channels.

Wait for the user to pick their next 1–2 features, then design and implement them cleanly on top of the running agent.
