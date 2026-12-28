---
name: spec
description: Turns an idea or feature into a one-page spec by asking the few questions that matter, before any code is written.
argument-hint: "[feature or idea]"
disable-model-invocation: true
---

# Spec

Agree on exactly what to build, before building it: $ARGUMENTS

If nothing is named, use what this conversation has been about, or the latest verdict in `IDEA.md`. If there is neither, ask what to build.

A spec says **what** the thing does and how we will know it works. How the code does it comes later, unless a technical choice changes what the user gets or is hard to undo.

## Look first

Read `IDEA.md` if it exists: what it says no to stays out, unless the user reopens it. Then read the README and the code this would touch. Never ask what the project can answer.

If the request is really several features, say so, suggest which to do first, and spec only that one. If it is so small that the spec would be longer than the change, say that and stop.

## Ask

Ask **one question, then stop and wait**. Ask only when different answers would lead to a different result. Start with the one that changes the most:

- **Outcome:** what can someone do afterwards that they can't do now?
- **Edges:** what happens with nothing, too much, wrong input, or a second run?
- **Existing behavior:** what must keep working exactly as it does today?
- **Data:** what is saved, where, and what happens to data that already exists?
- **Limits:** what is out, even though someone might expect it?

With each question, give two or three concrete answers, the one you recommend, and why. Use plain words: the user may not know the technical terms. Show an example of the result when that is clearer than describing it.

Decide small things yourself and list them as assumptions. Stop when nothing left would change the result, usually after 3 to 6 questions, or as soon as the user asks for the spec.

## Write it

One page: at most about 50 lines, with only the sections that apply. If it needs more, the feature is too big: cut it or split it.

```markdown
# <Feature>

What it is and who it helps, in one or two sentences.

## Behavior
What the user does and what they get, with a real example of input and output.

## Edge cases
Each case and what happens, including the exact error message.

## Not included
What was left out, and why.

## Done when
- [ ] A check anyone can run, with the result to expect.

## Assumptions
What you decided without asking.
```

Every "done when" line must be able to fail. "Works well" can't; "`app export` with no data prints `Nothing to export` and exits with 1" can. Aim for 3 to 7 checks that cover what matters most, one short action each. Skip edge cases almost nobody will meet.

Read it once as someone who missed this conversation. If they could build two different things from a line, fix the line.

## Hand it over

Show the spec and point out the assumption most worth checking. Offer to save it where the repo already keeps specs, otherwise as `specs/<feature>.md`. If that file exists, show what would change before replacing anything.

Do not start building until the user says so.
