---
name: explain
description: Explains a change, a file or an idea from first principles, in plain Feynman-style language, then checks understanding.
argument-hint: "[commit, branch, file, function or idea]"
disable-model-invocation: true
---

# Explain

Help the user really understand this, well enough to explain it to someone else: $ARGUMENTS

If nothing is named, explain the most recent change: uncommitted work if there is any, otherwise this branch's commits, otherwise the last commit. Say in one line what you picked.

## Before writing

Read the real code, not only the diff: what calls it, what it calls, its tests, and the commit message. Run it if that settles a doubt. Never guess at a reason. If the code does not show why something was done, say so.

Then find the **one idea** that makes the rest obvious. Build the explanation around it. If the change is large, explain that idea and offer the other parts by name instead of covering everything thinly.

## Build it up

Write it as a short, connected explanation in this order. Use headings only if it is long.

1. **The problem.** What someone needed, and what went wrong or was impossible without this. No code yet.
2. **The basic facts.** The few things that are simply true here, such as "a file can be half-written if the program crashes". Start from what the user surely knows.
3. **The reasoning.** From those facts, work towards the solution one step at a time, so each step feels forced by the last. Try the obvious simple approach first and show where it breaks. The user should nearly be able to guess the real design before seeing it.
4. **A concrete example.** Follow one small, real input through, with actual values at each step.
5. **The code.** Show the few lines that matter, with `file:line`, and tie each to a step above. Skip the routine parts.
6. **The limits.** What could break, what it assumes, and what was given up by choosing this.

## Explain like Feynman

- Use plain words. If a sentence only works because of a technical term, you have named the thing, not explained it.
- Technical terms are still worth learning. Describe the thing first, then give its name.
- Use at most one analogy, from everyday life, and only if it makes the idea clearer. Say where it stops being true.
- Say "because" often. Every "what" needs a "why".
- Never write "simply", "just" or "obviously". They hide the step the reader is missing.
- Keep it short. One idea understood is worth more than five mentioned.

## Hand it back

End by asking the user to explain one specific part in their own words, the part most often misunderstood. Ask a real question, not "does that make sense?". Then stop and wait.

When they answer:

- Say plainly what they have right.
- Find the first point where the explanation goes wrong or turns vague. Explain only that again, a **different** way, with a new example.
- If they have it, say so and stop. Mention `/scrawl:quiz` if they want to test themselves further.
