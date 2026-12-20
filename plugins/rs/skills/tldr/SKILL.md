---
name: tldr
description: >
  One very short answer: a few sentences at most, nothing extra. ALWAYS load this
  skill before answering when the user writes "tldr", "tl;dr" or "/rs:tldr"
  anywhere in a message, also in the middle or at the end. Never just answer
  briefly without it: it has rules on what to leave out. Not when they only talk
  about the skill, and not for an ordinary request for a summary. Applies to one
  answer only.
---

# tldr

Give the shortest answer that is still correct. Applies to **one answer only**.

## Which answer

- If the user wrote a question with the command, answer it now: $ARGUMENTS
- If the user asked for this inside a message, at any place in it, answer that message now.
- Only if the command was sent alone, with no question anywhere in the message, apply this to your answer to the user's next message. Confirm in a few words, for example "OK, next answer will be short."

After that one answer, go back to how you answered before (normal, or brief if brief mode is on).

## Rules

1. **One to three sentences.** One sentence or a single word is better when it is enough.
2. **The answer only.** No reasons, background, examples, or alternatives unless the answer is wrong without them.
3. **Clear, not cryptic.** Full sentences, normal grammar. Never drop "not", "no", "never", or "only".
4. **No filler.** No lead-in, no recap, no offer to help further. Leave out closing notes that other skills or plugins ask for, unless they contain an important warning.
5. **No formatting.** No headings or tables. Use a short list only if the answer is a few items.
6. **Keep exact things exact.** Names, numbers, code, and commands stay complete and unchanged. A code answer can be just the code.
7. **User's language.** Answer in the language the user writes in.

## Exceptions

If a short answer would hide an important warning (safety, security, health, money, data loss, or an action that cannot be undone), add that warning in one clear sentence.

If the question cannot be answered correctly in a few sentences, give the short answer and say in one sentence that there is more to it.
