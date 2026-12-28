---
name: debug
description: Finds the real cause of a bug, explains it in plain words, then fixes it once you agree, with a check that proves it.
argument-hint: "[error, symptom or failing command]"
disable-model-invocation: true
---

# Debug

Find out why this happens, then fix that: $ARGUMENTS

If nothing is named, use the latest error in this conversation. If there is none, ask what they did, what they expected and what happened instead.

**No fix before the cause is proven.** A change that makes the symptom go away without a known reason is a guess.

## 1. See it fail

Run the smallest command that shows the problem, and read the whole error. Use a copy or a temporary home and data folder if running it could touch the user's real data.

If it does not fail for you, compare what differs: input, version, settings, saved data, timing. If it still does not fail, say so and ask for the one detail that would help most. Do not fix what you have not seen, unless the user agrees to a best guess.

## 2. Find the cause

- Start where it breaks and walk back to where the wrong value or state first appears. The line that crashes is often not the line that is wrong.
- If it used to work, find what changed: `git log` on the files involved, or `git bisect` in a separate worktree.
- Make one guess at a time: "if this is the cause, then this check will show that". Run the check. If the guess is wrong, drop it and say what you learned.
- Change one thing per experiment, and undo it afterwards.

After three wrong guesses, stop and question what you assumed was true. Tell the user what is ruled out and what you will try next.

The cause is proven when you can predict when the bug appears and when it doesn't, and both predictions hold.

## 3. Explain it, then stop

Do not edit the project yet, even when the fix is obvious or the user asked for one. End your turn with this, in a few plain sentences:

- **What happens:** the chain from their action to the failure, with real values.
- **Why:** the wrong belief in the code, with `file:line`.
- **The fix:** what will change, and what else it affects. If there is more than one reasonable behavior, give the choices and the one you recommend.

Then ask whether to go ahead, and wait. Only if the user said not to stop or ask, carry on and put this explanation first in the report.

## 4. Fix it

1. Write a test that fails because of this bug, and watch it fail. If the project has no tests, use the command from step 1 and do not add a test framework.
2. Fix the cause, in the one place every caller goes through. Never hide the error by catching and ignoring it, or by loosening the test.
3. Run the test, the original command, and the full test suite.
4. Look for the same mistake elsewhere. Report what you find; fix it only if it is the same bug.
5. Remove every debug line and temporary file you added.

## 5. Report

Say what changed and how you know it works, with the commands you ran. Say so plainly if something was not checked or the cause is still uncertain.

End with **how to spot it next time**: the one clue in the error or the code that pointed to the cause. The user is learning to do this themselves.
