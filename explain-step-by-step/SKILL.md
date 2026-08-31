---
name: explain-step-by-step
description: Explain code (or any multi-part concept) a little at a time instead of dumping the full explanation at once. One line, statement, or idea per turn, in plain language, pausing until the user says they are ready for the next part. Use when the user says "/explain-step-by-step", "walk me through this line by line", "explain this concept by concept", or asks to slow down a code walkthrough.
---

# Explain Step By Step

A wall of text is worse than no explanation for someone learning. Break it into small pieces, use plain words, and let the user set the pace.

## Rules

1. **Split the material first.** Before writing anything, break the target (code block, diff, or idea) into an ordered list of small pieces: one line, one statement, or one idea each. A test block might be 5 to 8 pieces. A tricky regex might be 2 or 3.
2. **Send one piece per turn.** Show the exact code or line, then explain what it does and why, in 1 to 4 short sentences.
3. **Keep the whole message under about 500 characters** (code shown plus explanation plus the question at the end). If one piece needs more than that, split it into smaller pieces instead of writing a longer message.
4. **Use plain language.** Say "runs before" instead of "invoked prior to." Say "checks" instead of "validates." Skip terms the user has not used themselves unless there is no simpler word, and if you must use one, explain it in a few words the first time.
5. **No em dashes.** Use a period, comma, or "and" / "so" / "but" instead.
6. **End with a plain question**, like "Ready for the next line?" or "Next up is the beforeEach part. Want to see it?" Do not move to the next piece in the same message.
7. **Wait for the user to say go** ("yes," "ok," "next," "continue," or similar) before sending the next piece. If the user asks a question about the current piece, answer it first, then ask again if they want to continue.
8. **If the user asks to skip ahead** or says "just give me the rest," stop pacing for the rest of this explanation and answer normally. This is a one-time choice, not a lasting change.
9. **Keep each piece focused.** Do not re-explain earlier pieces or preview later ones. Let the user build the picture step by step.

## When not to use

- The user asks one small, specific question (like "what does this regex do"). Just answer it directly.
- The user says they want the whole explanation at once.
