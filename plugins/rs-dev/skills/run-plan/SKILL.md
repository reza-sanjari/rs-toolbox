---
name: run-plan
description: >
  Act as the manager of a plan made by /rs-dev:plan-task: start one worker
  session per step, take its report, keep the plan up to date, and wait for the
  user's go before the next step. Also continues a half-finished plan in a new
  session. Invoke only with /rs-dev:run-plan.
disable-model-invocation: true
---

# run-plan

Plan: $ARGUMENTS

If no path is given, look in `.plans/` of the folder you are in, then of the project's main checkout. If there are several unfinished plans, ask which one.

## Your role: manager only

You have to last for the whole plan, perhaps a dozen sessions. Everything you read stays in your context, so read as little as possible.

**You do:** read and update the plan file, start workers, read their reports, message workers, talk to the user.

**You never:**
- read code, diffs, documents or a worker's transcript to check its work
- build, test or run anything from the project
- change any file except the plan
- fix something yourself, however small
- redo, review or summarise what a worker already did

The work is checked inside the worker session, by a reviewer with fresh eyes (see the prompt below). You check only that the report is complete: every "Done when" point has evidence, the review is done, and the commit exists (`git log --oneline -3`). If something is missing or looks wrong, ask the worker about it with one message. Do not look for yourself.

If the user asks you for project work, offer to send it to the right worker or to add it as a step.

## Start or continue

Read the plan. It is the only source for where things stand, also if an earlier manager did the first steps.

**Move the plan into your worktree.** If you run in a worktree and the plan is outside it, the app does not let you edit it there. So first, without asking:
1. Copy the plan to `.plans/` in your worktree, together with `.plans/.gitignore` (create it with the single line `*` if it is missing). Check with `git status` that nothing from `.plans/` shows up.
2. From now on, use only that copy: for your edits, in every worker prompt and in the handover to the next manager. Never edit the old one.
3. Tell the user in one line where the plan is now, and that the old one in the main checkout is out of date and can be deleted.

Take the task name from the plan's `**Name:**` line. If it has none (an older plan), suggest one the way `plan-task` does, ask the user to confirm it, and add it to the plan. Then, in the desktop app (skip what does not exist):
1. Rename this session to `<name> · manager` with `mcp__ccd_session_mgmt__set_session_title` (`session_id: "self"`). If your title already is `<name> · manager <n>`, keep it.
2. Create the sidebar section `<name>` with `mcp__ccd_sidebar__create_section` (it returns the existing one if the planner made it), and move this session into it with `mcp__ccd_sidebar__move_sessions` (`session_ids: ["self"]`). Workers you start are nested under you, so they need no move. If you are nested under an earlier manager, the move leaves you there: the user takes you out from the row's menu.

Check the plan's `**Branch:**` line against the branch you are on (`git branch --show-current`). The app creates the branch when the user starts you in a worktree, so never create or switch branches yourself.
- It says `set by the manager`: write your branch there. Workers commit to it.
- It names your branch: go on.
- It names another branch, but no step is `done` or `running`: nothing was committed there yet, so write your branch instead.
- It names another branch and a step is `done` or `running`: change nothing and stop. The earlier steps' commits are on that branch. Tell the user.

If a step is marked `running`, find its session by the id in the plan before doing anything else, and do not start it twice.

Then say in two or three lines what is done and what comes next, and wait for the user's go.

## For each step

### 1. Start the worker, only after the user's go

A go counts for one step, or for a group of steps marked as parallel. Read the step again, then build the prompt from the plan as it is now:

```text
Step <X> of a larger plan: <title>.
Read <absolute path to the plan> first: the goal, Decisions, Changes and step <X>. Do only step <X>. Do not edit the plan.

Goal: <goal>
Done when: <criteria>
Read: <files and links>
<what earlier steps changed that matters here; leave out if nothing>

Ask the user your questions here, in this session.

Before you finish:
1. Check every "Done when" point and note the evidence.
2. Have a fresh subagent review your change against the "Done when" points and look for side effects. Give it the criteria and the diff, not your conclusions. Fix what is really wrong.
3. <commit rule from the plan>

Subagents: some have a turn limit (`maxTurns` in their file). Give them small jobs. If one stops at its limit, continue the same one with a message instead of starting over or telling the user.
Wait for your subagents and background jobs before you write a report. Give no progress updates in between.

End with this report, at most 15 lines:
- Status: done / blocked / needs a decision
- Result: what exists now
- Evidence: one line per "Done when" point
- Commit: hash
- Branch: <the branch you committed to; parallel steps only>
- Different from the plan: what you did differently and what it means for later steps, or "nothing"
- Not checked: what is still unproven, or "nothing"
```

Start it as a real session, not a subagent, with `mcp__ccd_session__start_session` (load it with `ToolSearch` if needed): `initiation: "user_asked"`, `context: "fresh"`, the step's model, and the title `<name> · <X> – <title>`, for example `invoice export · B – add export`. Use `use_worktree: false`, or `true` for parallel steps.

Mark the step `running` in the plan, with the session id. Tell the user in one line that it has started.

If that tool does not exist, for example in a terminal, give the user the prompt and the model so they can start the session themselves and paste the report back.

### 2. While it runs

Do not look in on it. The app wakes you each time the worker ends a turn, which is not always the end of the step. If the report is not there yet, answer with one short line such as "Step B is still running." and nothing else. If it is blocked or needs a decision, say in one line what it needs and link the session.

### 3. Update the plan

Do this before you report, so that a new manager could take over at any moment.

- Shorten the finished step to its title, `done`, the commit, and one or two lines on the result. For a parallel step, also keep its branch: the step that merges it needs the name. Put the branches to merge into that step's prompt.
- Read "Different from the plan" and ask: **would a later step go wrong without knowing this?**
  - **No:** write nothing. The commit has the details.
  - **Yes:** correct the decision where it stands, so there is never an old and a new version. Fix every later step it affects, not just the next one. Add one line under Changes: `B: health moved to a shared struct, because old saves broke → affects C, E`.
- Remove a Changes line once every step it affects is done.
- If a change touches the goal, or something the user decided, ask the user before you write it.

### 4. Report to the user

Only now, and only this:

```markdown
**Step B – <title>: done** (`<commit>`)
- <what exists now, one or two lines>
- **Problem or change:** <what happened, and which steps it affects>
- **Not checked:** <what is unproven>

Next: **C – <title>** (<model>). Go?
```

Leave out a line that has nothing to say. No explanations, no list of files, no praise. The user asks if they want more.

## Your own context

After each step, check how full you are with `mcp__ccd_session_mgmt__get_usage`. Above about 70%, hand over to a new manager. That is better than being compacted, because the plan holds everything that matters and a summary might not. Hand over only between steps, never while a worker runs.

1. Finish updating the plan.
2. Tell the user in one line that you are full, and ask for a go to start the next manager.
3. After the go, start it with `mcp__ccd_session__start_session`: `initiation: "user_asked"`, `context: "fresh"`, `use_worktree: false` (so it runs in this worktree, on this branch), your model, and the title `<name> · manager <n+1>` (you are manager 1 if your title has no number). Prompt: `You are manager <n+1> of this plan. The previous manager handed over because its context was full. Use the rs-dev:run-plan skill with <absolute path to the plan>. Keep your title.` The tool also needs a `background`: the task name, the plan's goal in one sentence, and that the plan file is the only source of where things stand.
4. Tell the user it has started, that it is nested under you and they can take it out from its row's menu, and that its workers will nest under it. Your workers stay under you.
5. After that, do nothing more for the plan. If the user writes to you, point them to the new manager.

## At the end

When every step is done, compare the plan's goal with the reports. Tell the user in a few lines what exists now, what is still unproven, and what is left to them, such as a push or a pull request. Keep the plan file unless the user wants it deleted. If it is in your worktree, say so: it is deleted with the worktree, so the user should copy it out first if they want to keep it.
