---
name: visualize
description: >
  One visual answer: build the answer as a single self-contained HTML file with
  a modern, polished layout that fits the content. Saved as a local file where
  files can be written (shown in the app automatically when possible, otherwise
  with its path), or published as a private artifact where they cannot, such as
  claude.ai web. Use when the user writes "visualize" or "/rs:visualize" anywhere
  in a message, also in the middle or at the end, or asks to see the answer
  visually or as a visual page. Not when they only talk about the skill, and not
  for charts or visuals inside their own project. Follow-ups about the visual
  update the same file. Applies to one answer only.
---

# visualize

Answer with a visual first and short text second. The visual is **always one self-contained HTML file**, never an inline chat widget and never a plain-text answer. Applies to **one answer only**, plus follow-ups about that visual (see below).

## Which answer

- If the user wrote a question with the command, answer it now: $ARGUMENTS
- If the user asked for this inside a message, at any place in it, answer that message now.
- Only if the command was sent alone, with no question anywhere in the message, apply this to your answer to the user's next message. Confirm in a few words, for example "OK, next answer will be visual."

## Follow-ups

After the visual answer, a message that is about that visual (change colors, add a column, fix a chart, explain a part, add more items) **updates the same visual**:

- Local file: edit the same file in place, keep its name, and show it again the same way as before.
- Artifact: publish a new version of the same artifact, not a new one.
- Keep everything the user did not ask to change.

A message about something else ends visualize mode: answer it the way you answered before (normal, or brief if brief mode is on).

## Pick the layout from the content

Do not default to cards. Choose whatever makes the content easiest to read and use, and mix elements when it helps. Examples:

- Options to compare: cards, or a comparison table with the best value highlighted.
- Numbers over time, per category, or parts of a whole: line, bar, or donut charts.
- Steps, plans, to-dos, setup guides: a checklist the user can tick off.
- Many sections or topics: a menu, sidebar, or tabs.
- Processes and connections: a flow or box diagram.
- Key figures: big stat tiles.
- A short answer: one clean, well-designed panel. Even a small answer gets a file.

Use real data from the conversation or your knowledge. Never invent numbers to fill a chart; if data is missing or estimated, say so in the file.

## Delivery

Pick the first option that works.

### Local file (files can be written)

1. **Write** one file named `visualize-<short-topic>.html` (lowercase, hyphens) to the session's temporary or scratchpad directory if the environment gives one, otherwise the OS temp folder. Use the full absolute path.
2. **Show it automatically if possible:** if the app has a way to show a local file to the user inline (for example a side panel or file preview), use it to render the file. If not, skip this step.
3. **Never open the browser yourself.** Do not run any command that launches a browser.
4. **Then give the user:**
   - the full absolute path in one piece
   - the open command for their OS in its own single-line code block, tagged with the matching shell so apps can add a Run button, for example on Windows:
     ```powershell
     Start-Process "C:\full\path\visualize-topic.html"
     ```
     On macOS use `open "<path>"` in a `bash` block, on Linux `xdg-open "<path>"`.

Nothing is uploaded on this route. Do not also publish an artifact.

### Artifact (files cannot be written, such as claude.ai web)

1. Use the platform's artifact feature or artifact tools. If they come with page rules or a guide, read it once before the first publish and follow it.
2. Publish the same single self-contained HTML document as a new artifact with a clear title. It starts private to the user. Give the user its link if one is returned; do not describe it as shared.
3. Do not publish content that is sensitive, or that imitates a real person or organization. Use the last option for that.

### Neither is possible

Give the complete HTML document in one `html` code block, and one line telling the user to save it as an `.html` file and open it.

## File rules

- **Single file.** Inline `<style>` and `<script>`. No build step, no local assets.
- **Offline-safe.** Draw charts as hand-written SVG or CSS. No chart libraries. System font stack, no web fonts required.
- Complete document: `<!DOCTYPE html>`, `<meta charset>`, `<meta name="viewport">`, a `<title>`.
- Build repeated items from a JS data array so the data lives in one place.
- Responsive, readable down to about 360px wide.
- Accessible: real `<button>` for clickable things, visible focus ring, text contrast of at least 4.5:1, no font below 12px, meaning never carried by color alone.
- Respect `@media (prefers-reduced-motion: reduce)`: turn animations off.
- All the content and details live in the file. The chat text only carries the takeaway.

## Style: modern, dark neon glow

Default to a polished, modern UI. Never plain or minimal unless the user asks for it.

- Deep navy page background, slightly lighter surfaces, rounded corners, 1px borders in an accent color at low opacity.
- Neon accents: cyan `#22d3ee`, magenta `#e879f9`, lime `#a3e635`, amber `#fbbf24`. One accent per item or series, used consistently.
- Soft glow with `box-shadow` and `filter: drop-shadow` on chart strokes.
- Clear hierarchy: large bold title, key number or rating prominent, details smaller and muted. Generous spacing, tabular numerals.

## Animation (only where it helps)

Animate to explain or give feedback, not to decorate. Good: staggered fade-in on load, bars growing, lines drawing in, numbers counting up, smooth expand and collapse, tab transitions. Skip constant looping motion and anything distracting. Keep each animation under about 900ms.

## Interaction

- Text must stay selectable and copyable. Never put click handlers on whole cards, rows, chart elements, or containers.
- Only explicit controls are clickable: buttons, tabs, menu items, sort headers, filter chips, checkboxes, expand toggles. Give them a pointer cursor, a visible hover and focus state, and a small hint (for example "Details ▾").
- Static content does not react on hover: no lift, glow, or pointer cursor.
- Chart values may show a tooltip on hover or focus.
- Checklists can be ticked off; keep the state in the page only.
- Every code block, command, and file path gets a small "Copy" button that copies its exact text and briefly shows "Copied ✓". Place it right next to the text, or floating over the end (top-right) of a code block. Give the button its own background color, clearly different from the code background, so it never blends in. Keep it always visible (not only on hover), and use the clipboard API with a select-text fallback where that is blocked.
- Add interaction only when it is useful. The file cannot message the chat, so keep all details embedded in it.

## Text around the visual

- One or two sentences: the main takeaway or recommendation.
- Do not repeat in text what the visual already shows.
- Keep exact things exact: names, numbers, code, and commands stay complete and unchanged.
- Answer in the language the user writes in.

## Before sending

1. Does the layout fit the content, not just cards by habit?
2. Is every number real, or clearly marked as an estimate?
3. One self-contained file, no external dependencies, opens correctly by double-click?
4. Text selectable, only explicit controls clickable, copy buttons on all code and commands with a distinct background, animations purposeful, reduced-motion respected?
5. Local file: shown automatically if the app allows it, browser **not** opened, full path and open command given? Artifact: published privately and the link given?
6. Follow-up: same file or artifact updated, not a new one?
7. Any chat text repeating what the visual shows? Delete it.
