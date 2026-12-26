# save-progress-skill

An AI skill that writes short notes about your project to `AI-NOTES.md`, so a new session can carry on where this one stopped.

It is half of a pair: [next-skill](https://github.com/ikeawesom/next-skill) reads the `AI-NOTES.md` that this skill writes.

## Example

An illustration, not a recorded session.

```text
You: /save-progress

AI: Saved AI-NOTES.md: the goal (dinners for Monday to Friday),
what we decided (cheap, 20 minutes, no peanuts) and the next step
(pick Thursday). Next time, open a new session in this folder and run the next skill, for example /next.
```

## What it does

- Writes one file, `AI-NOTES.md`, in your project folder: what you are doing, what you decided, where you stopped, what is next and what to check.
- Reads the old notes first and keeps what is still true.
- Keeps passwords, keys and other private details out.
- Changes no other file, and does not commit, push or send anything.

## Install

### Option 1: ask your AI

Paste this into your AI tool:

```text
Install the save-progress skill for me.

1. Download https://raw.githubusercontent.com/ikeawesom/save-progress-skill/main/skills/save-progress/SKILL.md exactly as it is, and show me what it says.
2. Pick the skills folder for the tool you are: Claude Code uses ~/.claude/skills/. Codex, Cursor, Antigravity and Gemini CLI use ~/.agents/skills/. If you are something else, stop and ask me.
3. If that folder already has a skill called save-progress, stop and tell me. Don't overwrite it.
4. Wait for my OK, then save it as save-progress/SKILL.md inside that folder.
5. Check that it worked, and tell me how to run it and if I need to restart.
```

### Option 2: by hand

| Tool | Skills folder |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Codex, Cursor, Antigravity CLI, Gemini CLI | `~/.agents/skills/` |

macOS or Linux:

```bash
# Claude Code. For Codex, Cursor, Antigravity CLI or Gemini CLI use: skills="$HOME/.agents/skills"
skills="$HOME/.claude/skills"
git clone https://github.com/ikeawesom/save-progress-skill.git
mkdir -p "$skills"
if [ -e "$skills/save-progress" ]; then echo "save-progress already exists - nothing copied"; else cp -R save-progress-skill/skills/save-progress "$skills/save-progress"; fi
```

Windows PowerShell:

```powershell
# Claude Code. For Codex, Cursor, Antigravity CLI or Gemini CLI use: $skills = "$HOME\.agents\skills"
$skills = "$HOME\.claude\skills"
git clone https://github.com/ikeawesom/save-progress-skill.git
New-Item -ItemType Directory -Force $skills | Out-Null
if (Test-Path "$skills\save-progress") { "save-progress already exists - nothing copied" } else { Copy-Item -Recurse save-progress-skill\skills\save-progress "$skills\save-progress" }
```

Then start a new session. If the skill does not show up, restart the tool.

### Option 3: any chatbot

Open [SKILL.md](skills/save-progress/SKILL.md), copy everything below the second `---` line, and paste it into ChatGPT, Gemini, Claude.ai or another AI chatbot. It cannot read or write files in a chat window. You can still paste your old notes in, then copy the new notes out and save them yourself.

The [Core pack](https://github.com/ikeawesom/core-pack) has a skill with the same name, so install either this single skill or Core, not both. This save-progress and next pair uses `AI-NOTES.md`; the Core versions use `PROMPT.md` and other files.

## Use

Run it before you stop, or say "save my progress".

| Tool | How to run it |
|---|---|
| Claude Code | `/save-progress` |
| Codex | `$save-progress`, or pick it from `/skills` |
| Cursor | type `/`, then pick `save-progress` |
| Antigravity CLI | `/save-progress` |
| Gemini CLI | ask for the save-progress skill by name |

In the next session, run the next skill from [next-skill](https://github.com/ikeawesom/next-skill).

## Update

Paste this into your AI tool:

```text
Download https://raw.githubusercontent.com/ikeawesom/save-progress-skill/main/skills/save-progress/SKILL.md and show me how it differs from my installed save-progress skill (Claude Code: ~/.claude/skills/save-progress/SKILL.md. Codex, Cursor, Antigravity and Gemini CLI: ~/.agents/skills/save-progress/SKILL.md). Wait for my OK before you replace it.
```

Or by hand: run `git pull` in your `save-progress-skill` folder, move your old `save-progress` folder out of your skills folder to somewhere safe as a backup, then run the copy command again.

## Uninstall

Delete the folder `save-progress` from your skills folder (`~/.claude/skills/save-progress` or `~/.agents/skills/save-progress`). Your `AI-NOTES.md` files stay where they are.

## Works with

| Tool | Status |
|---|---|
| Claude Code | Tested - see CHANGELOG |
| Codex | Should work - follows its published skills format, not tested yet |
| Cursor | Should work - follows its published skills format, not tested yet |
| Antigravity CLI | Should work - follows its published skills format, not tested yet |
| Gemini CLI | Should work - follows its published skills format, not tested yet |
| Any chatbot (pasted text) | Partly - cannot read or write files, so you paste the old notes in and copy the new ones out. Not tested yet |

Pairs with [next-skill](https://github.com/ikeawesom/next-skill).

## Limits

- The notes are kept under one page, so small details are left out.
- The AI can write down something you never agreed to. Read the notes.
- If you share your project folder, `AI-NOTES.md` goes with it.

## Licence

Free to use for your own projects, including paid client work, but not to resell or share again - see [LICENSE](LICENSE).

Made by Ike Lim - ikelim.dev
