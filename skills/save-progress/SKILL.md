---
name: save-progress
description: Writes short notes about this project to AI-NOTES.md, so a new session can carry on where this one stopped. Use when the user runs save-progress by name (such as /save-progress or $save-progress), or says "save my progress" or "write notes for next time".
---

# save-progress

Write down what the next session needs to know, in one file: `AI-NOTES.md` in the project folder.

If you can't read or write files, as in a chat window, say so. Ask the user to paste their old notes if they have any, then show the new notes for them to copy and keep.

## 1. Read what's there

If `AI-NOTES.md` exists, read it first. Keep everything that is still true. If it doesn't look like notes made by this skill, stop and ask the user before you change it.

## 2. Write the notes

Use these headings, in this order:

```
# AI notes

Last saved: <date>

## What we're doing
<the goal, in one or two sentences>

## What we decided
- <decision> - <why, in a few words>

## Where we stopped
<what is finished, and what is half done>

## What's next
1. <the first thing to do>

## To check
- <anything the user should test or look at>
```

- Write only what happened or what the user said. If you're not sure about something, put it under "To check" as a question.
- Put exact names, numbers and file paths in the notes. "Changed the prices in menu.html" is useful. "Made some updates" is not.
- Update old lines instead of adding a second version. Remove steps that are done.
- If the user changed a decision, keep only the new one.
- Leave a heading's list as "Nothing yet" when there is nothing to say.
- Keep the whole file under one page.

## 3. Keep private things out

Never write passwords, keys, tokens, ID numbers or other people's private details. If the next session needs one, write where the user keeps it, not what it is.

## 4. Finish

Change no other file. Don't commit, push or send anything.

Tell the user what you saved in two or three lines. Then say: "Next time, open a new session in this folder and run the next skill, for example /next, or $next in Codex."
