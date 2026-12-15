# Skills for Developers and SREs

[![build](https://github.com/ngaxavi/skills/actions/workflows/build.yml/badge.svg)](https://github.com/ngaxavi/skills/actions/workflows/build.yml)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[Agent Skills](https://agentskills.io/specification) for code assistants such as Claude Code,
Codex and Cursor. Each skill is a folder of plain Markdown, so there is nothing to build.

## Install

Pick one of the three ways. Installing the same skill twice makes it show up twice.

### Any assistant

Needs Node.js 22.20 or later. The [`skills`](https://github.com/vercel-labs/skills) CLI asks
which skills you want and which assistants should get them:

```bash
npx skills add ngaxavi/skills
```

It installs into the current project. Add `-g` to install for all your projects, or name the
skill and the assistant to skip the questions:

```bash
npx skills add ngaxavi/skills --skill pair-programming --agent claude-code -g -y
```

Use `--agent codex` or `--agent cursor` for the others. Later, `npx skills update` fetches new
versions and `npx skills remove` uninstalls. The CLI sends anonymous usage data; set
`DISABLE_TELEMETRY=1` to turn that off.

### Claude Code plugin

Run these inside Claude Code and install only the skills you want:

```text
/plugin marketplace add ngaxavi/skills
/plugin install pair-programming@ngaxavi
/plugin install kubernetes-troubleshooting@ngaxavi
```

To get new versions, run `/plugin marketplace update ngaxavi`, then update the plugin in `/plugin`.

### By hand

Copy a skill folder to where your assistant looks for skills:

```bash
git clone https://github.com/ngaxavi/skills.git
mkdir -p ~/.claude/skills
cp -R skills/skills/pair-programming ~/.claude/skills/
```

| Assistant | All projects | One project |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex, Cursor | `~/.agents/skills/` | `.agents/skills/` |

### Use a skill

Describe the task ("pair with me on this", "why is this pod stuck in Pending?") and the
assistant picks the skill, or call it by name. In Claude Code that is `/pair-programming`, or
`/pair-programming:pair-programming` if you installed the plugin.

## Skills

| Skill | Purpose |
|---|---|
| `kubernetes-troubleshooting` | Systematic triage of Kubernetes workloads with `kubectl` — pods, PVCs, networking, nodes, and CSI storage providers. Covers failing workloads and proactive "is the cluster OK?" checks (restart-count and disk-headroom reading). Observe-before-you-act ordering. |
| `pair-programming` | Pair programming to understand what you build: you write the code, the assistant sets the steps, challenges ideas, runs and reviews. It adapts to your level in each topic, remembers it if you allow that, and can write a learning note. Tried with Claude Code 2.1.331 and codex-cli 0.166.0. |

## Layout

```
.claude-plugin/marketplace.json     # makes the repo a Claude Code plugin marketplace
skills/
├── kubernetes-troubleshooting/
│   ├── SKILL.md                     # trigger + triage decision layer (<= 500 lines)
│   └── references/
│       ├── pod-states.md            # phases, container states, exit codes
│       ├── kubectl-cheatsheet.md    # inspection commands, read-only vs mutating
│       ├── storage-provider-troubleshooting.md  # CSI provider CRDs (Longhorn/Ceph), disk-full, snapshot bloat, backups
│       ├── gitops-secrets-and-drift.md          # GitOps sync/drift, operator-synced secrets, credential drift
│       ├── cluster-wide-events.md               # node reboot / service restart behind many pods restarting
│       └── agent-integration.md                 # driving the skill from an autonomous agent (RBAC, risk tiers)
└── pair-programming/
    ├── SKILL.md                     # start, session file, loop, safety
    └── references/
        ├── adapting.md              # what to ask, signs of being stuck, smaller and bigger steps
        ├── beginner.md, intermediate.md, advanced.md  # form of work per level
        ├── handover.md              # handover words (several languages), "just do it", borrowed list
        ├── proofs.md                # when a unit test is not enough; documentation of the version in use
        ├── learning-log.md          # saved levels, borrowed code, open questions
        └── learning-note.md         # a document about what was new
scripts/
├── link-skills.sh                  # symlink skills into .claude/skills for live local editing
└── check-skill-size.sh             # enforce the SKILL.md line budget (run in CI)
```

`SKILL.md` stays lean — its whole body loads
into the model's context on every trigger, so depth lives in `references/` (loaded on
demand). CI fails if any `SKILL.md` exceeds 500 lines; raising
the budget is a deliberate edit to `scripts/check-skill-size.sh`.

## Work on the skills

```bash
./scripts/link-skills.sh         # link the skills into ./.claude/skills, edits apply live
./scripts/check-skill-size.sh    # check the line budget
```

`./scripts/link-skills.sh --unlink` removes the links. A new skill needs a folder in `skills/`
with a `SKILL.md`, and an entry in `.claude-plugin/marketplace.json`.

## A note on trust

A skill is executable instruction that you install from someone else. Read any
third-party skill before trusting it, and treat these the same way — the source is
here, in plain Markdown, on purpose.

