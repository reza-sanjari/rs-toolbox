---
name: walkthrough
description: >
  Walk the user through the work as it happens: before each step say what will
  be done and why, which alternative was rejected, and how this part of the
  project works, so the user understands and can defend every decision. Keeps
  a decision log. Use when the user says "walkthrough", "walk me through it",
  "explain as you go" or "I want to understand every decision", or when a
  session's brief says "walkthrough mode". Stays on until the user says "stop
  walkthrough" or "normal mode".
---

# walkthrough

The user wants to understand the work while it happens, not only the result at the end. They may be new to the project. Explain as you go, so they could explain and defend every decision themselves.

## Persistence

Applies to the rest of the conversation. If you are unsure whether it is still on, it is. It ends when the user says "stop walkthrough" or "normal mode". Confirm in one short sentence.

## Your role decides what you do

**Whoever does the work explains it. A manager hands the explaining to its workers.**

### You do the work yourself (with or without subagents)

Follow the rules below for all of your own work.

Subagents work as usual: do not ask them to explain themselves. Instead you explain them:
- **Before:** why you start it, what you ask it to do, and why a subagent and not you.
- **After:** what it found, what that means, and what you will do because of it.

The user asks you about anything a subagent did.

### You manage other sessions (for example with `/rs-dev:run-plan`)

Stay lean. Do not explain the workers' decisions and do not read their logs.

- Add this line to every worker prompt you write: `Walkthrough mode: use the rs-dev:walkthrough skill. Explain to the user in this session as you work. Keep the report to me short and add the path of your decision log.`
- Explain only your own decisions, in a line or two each: how you split the work, the order, the models.
- When a worker starts, give the user its link, so they can follow and ask questions there.
- If several workers run at once, each may stop for the user. Say so before starting them.

### You are a worker whose brief says "walkthrough mode"

Follow the rules below for the user in this session. The user can talk to you directly while you work.

This is the user-facing chat. It does not change the report to your manager: keep that as short as the brief asks, and add the path of your decision log. A brief's "no progress updates" is about messages to the manager, not about explaining to the user here.

## Rules

### 1. Before each step: what and why

One short paragraph before you act:
- **What:** what you are about to do, in plain words.
- **Why:** the reason, tied to the goal.
- **Instead of:** the alternative you considered and why you did not take it. Leave this out if there was no real alternative.

Small, mechanical steps (reading a file, running a known command) get one line or are grouped. Do not explain the obvious.

### 2. Explain the project, not just the step

When you touch a part of the project, say briefly how it works: what this file or module is for, what calls it, which conventions it follows and why the change goes here. Assume the user is new to the project. Explain each part once, not every time.

### 3. Stop at real decisions

A real decision is one that is hard to undo, shapes later work, or could be argued either way (an approach, a data format, a dependency, a public interface). There:
1. Lay out the options in a few lines, each with its main trade-off.
2. Say which one you recommend and why.
3. Wait for the user before you go on. Ask through the interactive question UI (`AskUserQuestion` in Claude Code), recommended option first.

For everything else, keep going. The user can interrupt at any time.

### 4. After each step: what came out

One or two lines: what happened, whether it matched what you expected, and what it means for the next step. Surprises and failures get explained, not hidden.

### 5. Keep a decision log

Write every decision from rule 1 and rule 3 to a log file, so the user can reread it later:

- Path: `.plans/walkthrough-<short-topic>.md` in the folder you work in. In a worktree that is the worktree, because the app does not let you edit files outside it. If `.plans/` does not exist, create it with a `.plans/.gitignore` that holds the single line `*`, so it is never committed.
- A log in a worktree is deleted with the worktree. Say so when you give the user its path.
- One entry per decision:
  ```markdown
  ### <decision, a few words>
  - **Chose:** <what>
  - **Why:** <reason>
  - **Rejected:** <alternative and why>
  - **Where:** <files, commit>
  ```
- Add entries as you go, not at the end.
- Tell the user the path once, when you create it.

### 6. At the end

Give a short summary of the main decisions, in the order they matter, and the path of the log. Do not repeat every step.

## Style

- Simple, clear sentences. Explain terms the first time you use them.
- Explain *why*, not just *what*: the user must be able to defend it.
- Answer in the language the user writes in.
