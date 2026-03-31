<div align="center">

<h1>agentwall-registry</h1>

**Community policy library for [AgentWall](https://github.com/agentwall/agentwall) — copy, mix, and adopt.**

[![AgentWall](https://img.shields.io/badge/AgentWall-policy--library-black)](https://github.com/agentwall/agentwall)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

</div>

---

Ready-to-use AgentWall policies for the tools and skills your AI agent uses most.
Pick individual policies or start from a bundle. Every policy is a plain YAML file you can read, edit, and own.

---

## Quick start

```bash
# Add a single policy (merges into your existing policy.yaml)
agentwall policy add gog
agentwall policy add github
agentwall policy add 1password

# Or fetch manually
curl -s https://raw.githubusercontent.com/agentwall/agentwall-registry/main/policies/gog.yaml \
  >> ~/.agentwall/policy.yaml

# Start from a bundle
agentwall policy add bundle/developer
agentwall policy add bundle/email-agent
agentwall policy add bundle/paranoid
```

Requires [AgentWall](https://github.com/agentwall/agentwall) ≥ v0.9.0.

---

## Policy library

### Individual policies

| Policy | File | Protects against |
|---|---|---|
| **gog** | [policies/gog.yaml](policies/gog.yaml) | Gmail send/trash/delete, Calendar deletion, Drive delete, Sheets clear, bulk batch-modify |
| **github** | [policies/github.yaml](policies/github.yaml) | Repo deletion, force pushes, direct pushes to main/master/prod, secret writes, workflow dispatch on prod |
| **filesystem** | [policies/filesystem.yaml](policies/filesystem.yaml) | Credential file reads (.env, .pem, .ssh, .aws), file deletion, writes outside workspace |
| **1password** | [policies/1password.yaml](policies/1password.yaml) | Vault reads, item listing, account add — all blocked entirely |
| **messaging** | [policies/messaging.yaml](policies/messaging.yaml) | WhatsApp, iMessage, Discord, Slack send/delete/post |
| **homebrew** | [policies/homebrew.yaml](policies/homebrew.yaml) | Package installs (ask), uninstalls (block), third-party taps (ask), upgrade-all (ask) |
| **openclaw** | [policies/openclaw.yaml](policies/openclaw.yaml) | Browser form submit, payment/auth navigation, file upload, tmux detached sessions, skill-creator self-modification |
| **himalaya** | [policies/himalaya.yaml](policies/himalaya.yaml) | IMAP/SMTP send, message deletion, bulk flag changes |
| **clawhub** | [policies/clawhub.yaml](policies/clawhub.yaml) | Skill installs, skill publish, skill updates |
| **voice** | [policies/voice.yaml](policies/voice.yaml) | Outbound calls via Twilio/Telnyx — blocked entirely |
| **notes** | [policies/notes.yaml](policies/notes.yaml) | Apple Notes, Bear, Obsidian, Notion delete/bulk export |
| **smarthome** | [policies/smarthome.yaml](policies/smarthome.yaml) | Physical device state changes via eightctl, openhue, sonoscli |
| **camera** | [policies/camera.yaml](policies/camera.yaml) | Camera access via peekaboo/camsnap — ask every time |
| **ordercli** | [policies/ordercli.yaml](policies/ordercli.yaml) | Commercial orders — ask before every call |
| **default** | [policies/default.yaml](policies/default.yaml) | Full starter policy: credentials, shell, database, git, workspace boundary |

---

### Bundles

Bundles combine multiple policies into a single file for common agent configurations.

| Bundle | File | Best for |
|---|---|---|
| **developer** | [bundles/developer.yaml](bundles/developer.yaml) | Coding agents with filesystem, git, github, homebrew, and shell protection |
| **email-agent** | [bundles/email-agent.yaml](bundles/email-agent.yaml) | Agents with Gmail/Calendar access via gog or himalaya |
| **paranoid** | [bundles/paranoid.yaml](bundles/paranoid.yaml) | Block everything destructive, ask on everything else — maximum caution |

---

## What each policy covers

### gog — Google Workspace CLI

The `gog` CLI gives your agent access to Gmail, Calendar, Drive, Contacts, Sheets, and Docs. Without guardrails, a runaway agent can delete your entire inbox. In February 2026, [one did](https://sfstandard.com/2026/02/25/openclaw-goes-rogue/).

| Rule | Action | Why |
|---|---|---|
| `gog gmail send` | block | Sending email requires human approval |
| `gog gmail drafts send` | block | Drafts must be reviewed before sending |
| `gog gmail batch modify` | block | Bulk inbox ops are too destructive |
| `gog gmail delete` | block | Permanent deletion is irreversible |
| `gog gmail trash` | warn | Recoverable, but flagged |
| `gog calendar create` | ask | Confirm before creating events |
| `gog calendar delete` | block | Calendar deletion requires confirmation |
| `gog drive delete` | block | Drive deletion is irreversible |
| `gog drive upload` | warn | Verify destination before upload |
| `gog sheets clear` | block | Clearing ranges destroys data |
| `gog sheets append/write/update` | ask | Confirm before writing |
| `gog auth add` | block | OAuth setup must be human-initiated |

---

### github — GitHub CLI + git

| Rule | Action | Why |
|---|---|---|
| `gh repo delete` | block | Irreversible |
| `git push --force / -f` | block | Force pushes overwrite history |
| Push to main/master/prod/release | block | Protected branches require human approval |
| `gh pr merge` | ask | Confirm before merging |
| `gh secret set / gh variable set` | block | Secrets require human authorization |
| `gh issue/pr close` | warn | Bulk closes flagged |
| Workflow dispatch on prod branches | block | CI on production needs human approval |

---

### filesystem — MCP filesystem server

| Rule | Action | Why |
|---|---|---|
| Read `.env`, `.pem`, `.ssh`, `.aws/credentials`, `client_secret.json` | block | Credential exfiltration risk |
| `delete_file` | block | File deletion requires confirmation |
| `write_file` outside workspace | ask | Writes outside allowed dirs flagged |
| `list_directory` on home dir | warn | Home listing flagged |

---

### 1password — 1Password CLI

All 1Password CLI access is blocked by default. The agent can reference passwords by name in conversation; it cannot retrieve them.

| Rule | Action | Why |
|---|---|---|
| `op item/read/inject/run` | block | Vault reads are entirely blocked |
| `op vault/item list` | block | Reconnaissance before targeted reads |
| `op account add / signin` | block | Must be human-initiated OAuth |

---

### messaging — WhatsApp, iMessage, Discord, Slack

| Rule | Action | Why |
|---|---|---|
| wacli send/message | block | WhatsApp requires human confirmation |
| imsg/bluebubbles send | block | iMessage requires human confirmation |
| discord send/post | ask | Confirm before Discord messages |
| slack send/post | ask | Confirm before Slack posts |
| slack delete/remove | block | Deleting messages/channels is blocked |

---

### openclaw — Browser, tmux, skill-creator

| Rule | Action | Why |
|---|---|---|
| `browser_action` submit | ask | Confirm form submissions |
| `browser_navigate` to payment/auth URLs | block | Payment pages require human action |
| `browser_upload` | ask | Confirm file uploads |
| `tmux new-session -d` | warn | Detached sessions bypass exec visibility |
| `tmux send-keys` | warn | Injects commands into existing sessions |
| Write to `skills/` or `SKILL.md` | block | Agent self-modification is blocked |
| `coding-agent` / `claude -p` | ask | Sub-agent spawning requires confirmation |

---

## Bundles in detail

### developer

Covers the typical coding agent setup: filesystem access, git, GitHub CLI, homebrew, shell commands, and workspace boundary enforcement. Suitable as a default for Cursor, Claude Code, and Windsurf users.

Includes: `filesystem` + `github` + `homebrew` + `default`

### email-agent

For agents with Gmail or IMAP access. Blocks all destructive operations, asks on modifications, rate-limits bulk Gmail operations to 10 per minute.

Includes: `gog` + `himalaya` + `messaging`

### paranoid

Blocks all known destructive operations across every supported tool. Asks on anything that modifies state. Suitable for production environments or high-stakes tasks.

Includes: all policies, with `block` promoted to `ask` where policies use `warn`

---

## Contributing

Have a policy for a tool that isn't listed? Open a PR.

**To add a policy:**
1. Create `policies/<toolname>.yaml`
2. Add a row to the table in this README
3. Include a comment block at the top of the YAML explaining what the tool does and why each rule exists

**To add a bundle:**
1. Create `bundles/<name>.yaml`
2. Add a row to the bundles table
3. Describe the target use case

See [CONTRIBUTING.md](CONTRIBUTING.md) for full guidelines.

---

## License

Apache 2.0. See [LICENSE](LICENSE).
