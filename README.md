# rs-toolbox

Personal Claude plugin marketplace with reusable skills (and later hooks and sub-agents). It works in **Claude Code** and in **claude.ai** (web and Desktop Chat tab).

| Plugin   | Contents           | When to install        |
|----------|--------------------|------------------------|
| `rs`     | Everyday skills    | Always                 |
| `rs-dev` | Development skills | Only for development   |

> In claude.ai web chat and the Desktop Chat tab, only **skills** are supported. Hooks and sub-agents run only in Claude Code and Cowork.

## Skills

### `rs`

| Skill            | Starts                        | Lasts        | What it does                                                   |
|------------------|-------------------------------|--------------|----------------------------------------------------------------|
| `/rs:brief`      | Automatically or by command   | Whole session | Short, focused answers in simple sentences. Say "stop brief" or "normal mode" to turn it off. |
| `/rs:tldr`       | Automatically or by command   | One answer   | A few sentences at most, nothing extra.                        |
| `/rs:detailed`   | By command only               | One answer   | A complete explanation in simple sentences, without repetition. |
| `/rs:visualize`  | Automatically or by command   | One answer (plus follow-ups on it) | Answers with a single self-contained HTML file: a modern dark neon page whose layout (cards, tables, charts, menus, checklists, diagrams) fits the content, with light animations. Where files can be written it is a local file, shown in the side panel when possible, with its path and an open command. Where they cannot, such as claude.ai web, it is a private artifact. Follow-ups about the visual update the same file. |
| `/rs:grill`      | Automatically or by command   | Whole session | Asks clarifying questions in small batches, flags contradictions, skips trivial points, and confirms a summary before starting. Say "stop grill" or "normal mode" to turn it off. |
| `/rs:grill-full` | By command only               | Whole session | Like `grill`, but asks about every open point and picks no defaults. |

`/rs:tldr`, `/rs:detailed` and `/rs:visualize` accept a question after the command. Without one, they apply to the next message.

`tldr` and `visualize` also work anywhere in a message, for example "why does this fail? tldr" or "compare these options and visualize it". Claude then starts the skill itself. `detailed` still has to be the command at the start.

### `rs-dev`

| Skill               | Starts          | What it does |
|---------------------|-----------------|--------------|
| `/rs-dev:plan-task` | By command only | Sizes up a task and recommends a setup: one session, one session with subagents, or a manager with worker sessions. For the last one it writes a plan to `.plans/`, which is never committed. |
| `/rs-dev:run-plan`  | By the planner or by command | Manages that plan: one worker session per step, short reports, and your go before each step. It runs in its own worktree and keeps its copy of the plan up to date there. To start it by hand, or to take over a half-finished plan, run it in a new session. Starting sessions by itself needs the Claude desktop app. |
| `/rs-dev:walkthrough` | Automatically or by command | Explains the work as it happens: what each step does and why, what was rejected, and how that part of the project works. Stops at real decisions and keeps a decision log in `.plans/`. A manager passes it to its worker sessions, so you talk to the workers. Say "stop walkthrough" or "normal mode" to turn it off. |

**Typical use:** `/rs-dev:plan-task <task or ticket>`. After you approve the plan, the planner starts the manager in a new worktree, and the manager starts the workers. In a terminal, run `/rs-dev:run-plan <plan file>` yourself in a new session. Run the planner on a model at least as strong as the manager's, because a session cannot start a stronger one.

**Session names:** the planner suggests a task name (a ticket ID if there is one, plus a few words) and asks you to confirm it. It goes into the plan, and every session uses it: `<name> · plan`, `<name> · manager`, `<name> · A – <step title>`. In the desktop app each session is linked to the one that started it: the manager to the planner, the workers to the manager.

## Modes

A "mode" is just the set of plugins you install:

- **Everyday mode:** install `rs` only.
- **Full mode:** install `rs` **and** `rs-dev`.

There is no separate "full" plugin, so no skill ever shows up twice.

## Install: Claude Code

```
/plugin marketplace add reza-sanjari/rs-toolbox
/plugin install rs@rs-toolbox
/plugin install rs-dev@rs-toolbox     # optional, for development
```

### Switching modes in Claude Code

Set the mode in `~/.claude/settings.json`. To set it for one project only, use that project's `.claude/settings.json`:

```json
{
  "enabledPlugins": {
    "rs@rs-toolbox": true,
    "rs-dev@rs-toolbox": true
  }
}
```

- Full mode: both `true`.
- Everyday mode: set `rs-dev@rs-toolbox` to `false`.

### Updates in Claude Code

- **Auto-update** is off by default for third-party marketplaces. To turn it on, open `/plugin`, go to the **Marketplaces** tab, and enable auto-update for `rs-toolbox`. Updates are then pulled at startup.
- **Manual update:**
  ```
  /plugin marketplace update rs-toolbox
  /plugin update rs@rs-toolbox
  /plugin update rs-dev@rs-toolbox
  ```
- **Test locally without installing:**
  ```
  claude --plugin-dir ./plugins/rs
  ```

## Install: claude.ai (web / Desktop chat)

1. Go to **Customize → Plugins → Personal plugins → "+" → "Add marketplace" → "Add from a repository"** and enter `reza-sanjari/rs-toolbox`.
2. Install `rs` (and `rs-dev` if needed).
3. For automatic updates, open the marketplace's menu in the **Personal** tab and turn on **"Sync automatically"**. Each user has to do this in their own account.
4. Each user needs a paid plan (Pro, Max, Team or Enterprise).

To switch modes in claude.ai, install, uninstall or disable plugins under **Customize → Plugins**. There is no text toggle.

## Repository layout

```
rs-toolbox/
├── .claude-plugin/
│   └── marketplace.json
├── plugins/
│   ├── rs/
│   │   ├── .claude-plugin/plugin.json
│   │   ├── skills/
│   │   ├── hooks/      (reserved)
│   │   └── agents/     (reserved)
│   └── rs-dev/
│       ├── .claude-plugin/plugin.json
│       ├── skills/
│       ├── hooks/      (reserved)
│       └── agents/     (reserved)
└── README.md
```

Rules:

- Only `plugin.json` goes inside `.claude-plugin/`. `skills/`, `hooks/` and `agents/` sit at the plugin root.
- Don't add hook config files (such as `hooks/hooks.json`) until hooks are actually needed.
- No top-level `bin/` directory in any plugin, because claude.ai rejects plugins that have one.
- Set `version` in each `plugin.json` only, never in `marketplace.json`, so the two can't drift apart. See [Versioning](#versioning).
- No `CLAUDE.md` anywhere. Plugins install at user level and work in every project.
- Use `skills/` only, with no `commands/` folder.

## Versioning

Each plugin has its own [semantic version](https://semver.org) (`MAJOR.MINOR.PATCH`) in its `plugin.json`. Current versions: `rs` `0.2.0`, `rs-dev` `0.4.4`.

**Always bump the version of a plugin when you push a change to it.** Once `version` is set, users only receive an update when the number changes.

| Bump                       | When                                                       | Example         |
|----------------------------|------------------------------------------------------------|-----------------|
| **PATCH**                  | Wording fixes or small tweaks to a skill                   | 0.1.0 → 0.1.1   |
| **MINOR**                  | A new skill, or a noticeable change in a skill's behavior  | 0.1.0 → 0.2.0   |
| **MAJOR**                  | A skill is renamed or removed, or a change breaks usage    | 0.x → 1.0.0     |

- `rs` and `rs-dev` are versioned separately. Only bump the plugin that changed.
- Stay on `0.x` while the skills are still changing. Move to `1.0.0` when they are stable.
- Optional: tag releases in git, e.g. `rs--v0.1.0` and `rs-dev--v0.1.0`.
- To check what is installed, run `/plugin` and look at the version of each plugin.

## Adding a skill

Each skill is a folder: `plugins/<plugin>/skills/<skill-name>/SKILL.md`. Supporting files (reference docs, templates, scripts) go in the same folder.

```markdown
---
name: example-skill
description: Do X. Use whenever the user asks for X, mentions Y, or wants Z.
---
# Instructions
...
```

- Skills are namespaced by plugin. A skill `review` in `rs-dev` is invoked as `/rs-dev:review`.
- Claude decides whether to invoke a skill automatically based on its **`description`**. Write it as "when to use this", with concrete triggers, phrasings and situations.
- Several narrow skills trigger more reliably than one broad skill.
- For skills that should only run when called by hand (deploy, release, and similar), add `disable-model-invocation: true` to the frontmatter.
- `$ARGUMENTS` captures the text typed after the slash command.
