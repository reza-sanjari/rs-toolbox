---
name: plan-task
description: >
  Size up a task, recommend how to run it (one session, one session with
  subagents, or a manager with worker sessions), and for big tasks write a plan
  file that /rs-dev:run-plan carries out. Invoke only with /rs-dev:plan-task.
disable-model-invocation: true
---

# plan-task

Task: $ARGUMENTS

If no task is given, use the one from the conversation, or ask for it. This skill only plans. Do not start the work itself.

## 1. Look at the task

- Read what the user gave you: text, files, links. For a ticket or document link, use a connected tool if there is one. If there is none, ask the user to paste the content.
- Look at the parts of the project the task touches, just enough to size it.
- Ask only what you cannot find out yourself and what would change the result. Use the interactive question UI (`AskUserQuestion`), up to 4 questions per round, recommended option first. Raise contradictions first.

## 2. Recommend a setup

Pick the smallest setup that works:

| Setup | When |
|---|---|
| **One session** | The work fits comfortably in one context, and one approval at the end is enough. |
| **One session + subagents** | It still fits in one session, but needs wide reading or an independent review that would fill it up. |
| **Manager + worker sessions** | Several steps that each need the user's approval, need different models, or together do not fit in one context. |

Running steps in parallel is not a separate setup. It is a choice per step in the third one.

Tell the user, in a few lines: the setup, the two or three reasons that decided it, and what would change your mind. No scores. Then ask them to confirm the setup through the question UI.

### Name the task

In the same question round, suggest a name for the task and let the user confirm or change it:
- A ticket or other ID if there is one, then 2 to 4 words about the task, for example `PROJ-123 login timeout`. Without an ID, just the words, for example `invoice export`.
- Lower case except the ID. Something unique about this task, so it can be told apart from others later.

Once it is confirmed, rename this session to `<name> · plan` with `mcp__ccd_session_mgmt__set_session_title` (`session_id: "self"`; load it with `ToolSearch` if needed). Skip this where the tool does not exist, for example in a terminal.

If the user wants another name before the manager starts, rename this session again and update the plan.

**One session, with or without subagents:** give a short outline in chat, with the model to use, and stop. Write no plan file. If subagents are used, say which jobs they get, and follow "Models and limits" below.

**Manager + worker sessions:** continue with step 3.

## 3. Ask the detailed questions

Settle what the early steps depend on. For later steps, settle only what would change the order or the goal. The rest is decided when the step comes up.

## 4. Split into steps

- One step is one worker session with one clear result that can be checked.
- Every session costs a lot just to start. Join tiny steps (change a setting, add a dependency) to a neighbour.
- A step that has to read widely and also build a lot is too big for one context. Split it.
- Put the riskiest unknown first, so that a surprise changes the plan early.
- Mark steps as parallel only if they touch different files and neither needs the other's result. Each parallel step gets its own worktree, and a later step merges them.

### Models and limits

- **Sonnet:** the default, for every step with clear criteria.
- **Opus:** only where a mistake would spread to later steps and be hard to notice. Give the reason in the step. If more than about a third of the steps need it, look again.
- **Haiku:** only for subagents that gather or check something simple, never for a worker session.
- The manager runs on the strongest model in the plan, because it cannot start a worker on a stronger model than its own. The same goes for you: you can only start a manager on your own model or a weaker one.
- Skills and project agents can pin their own model or a turn limit (`model:` and `maxTurns:` at the top of their file). Check the ones the plan relies on, and write down what matters in the step.

## 5. Write the plan file

Write it to `.plans/<name>.md` (the task name in lower case, with hyphens) in the project's main checkout. Never commit it. In a git repository, first create `.plans/.gitignore` with the single line `*`, so that the folder ignores itself. Leave the project's own `.gitignore` alone. Check with `git status` that nothing from `.plans/` shows up.

Use this format:

```markdown
# <Task>

**Name:** <the confirmed task name>
**Goal:** <one or two sentences: what is true when this is finished>
**Not included:** <what is deliberately left out>
**Links:** <ticket, documents>
**Branch:** set by the manager · **Manager model:** <model>
**Commits:** <each worker commits its own finished step, no push | other>

## Decisions
- <only decisions that a step relies on, one line each, with the reason>

## Changes
<empty at the start; run-plan keeps this up to date>

## Steps

### A. <title> · todo
- **Goal:** <result, not the method>
- **Done when:** <criteria that can be checked>
- **Read:** <files, sections, links>
- **Depends on:** <steps, or nothing> · **Model:** <model> · **Parallel with:** <steps, or leave out>
- **Watch out:** <only if there is something>
```

Write no full prompts. `run-plan` builds each one when the step starts, from the plan as it is then.

## 6. Hand over

Show the user the steps as a short table (step, result, model). Then ask through the question UI: approve and start the manager, or change the plan.

After approval, start the manager as its own session, so that nothing from planning fills its context. Use `mcp__ccd_session__start_session` (load it with `ToolSearch` if needed):
- `initiation: "user_asked"`, `context: "fresh"`, `use_worktree: true`, `source_branch`: the branch you are on, `model`: the manager model from the plan, `title`: `<name> · manager`
- `prompt`: `You are the manager of this plan. Use the rs-dev:run-plan skill with <absolute path to the plan>.` If walkthrough mode is on here, add `Walkthrough mode: use the rs-dev:walkthrough skill as a manager.`
- `background`: the task name, the goal in one sentence, and that the plan file is the only source for where things stand

Then tell the user in one or two lines that the manager has started, with its link, that it waits for their go there, and that it works on its own copy of the plan, so the one here goes out of date.

If the tool does not exist, or the manager needs a stronger model than yours, tell the user to open a new session on the manager model, with the worktree option on, and run `/rs-dev:run-plan <absolute path to the plan>`.

**After that you are finished.** Do not message the manager, read its session or the plan, or report on its progress. If the app wakes you with a note about it, answer with one short line and use no tools. If the user wants something about the running plan, point them to the manager.
