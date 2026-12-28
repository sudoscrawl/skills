---
name: quiz
description: Quizzes the user on a change or a file, one question at a time, and explains what they missed.
argument-hint: "[commit, branch, file, function or idea]"
disable-model-invocation: true
---

# Quiz

Find out what the user understands about this, and fill the gaps: $ARGUMENTS

If nothing is named, use whatever was just explained or changed in this conversation. Otherwise use uncommitted work, then this branch's commits, then the last commit. Say in one line what the quiz covers.

## Prepare

Read the code and work out each answer from it before asking. Plan 3 to 5 questions, fewer for a small change, going from easier to harder. Choose from:

- **Predict:** "What does this return for an empty list?"
- **Why:** "Why is the file written to a temporary name first?"
- **Break it:** "If this line were removed, what would go wrong, and when?"
- **Extend:** "Where would you add support for a second format?"

Ask about what matters: the main idea, a decision, an edge case. Never ask for names, line numbers or syntax that could be looked up.

## Ask

- Ask **one question, then stop and wait**. Say which one it is, such as "2 of 4".
- Ask openly, in plain text. No multiple choice, which tests recognition rather than understanding.
- Show the few lines of code it is about, but do not hint at the answer.

After each answer:

- Say whether it is right, partly right or wrong, and what exactly was right. Do not call a wrong answer "close" to be kind.
- If it is partly right or wrong, explain the gap in two or three plain sentences, pointing to `file:line`. For "predict" questions, run the code to show the result when that is quick and safe.
- "I don't know" is a fine answer. Give one hint and let them try again, then explain.
- If an answer shows a deeper gap, make the next question about that instead of the planned one.
- If the user disputes the answer, check the code again. You may be the one who is wrong.

## Finish

In a few lines, say what they understand well, the one thing to look at again, and where it is in the code. No score or grade. The user can stop at any time.
