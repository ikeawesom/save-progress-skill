# save-progress-skill

A Claude Code skill that writes short notes about your project to `AI-NOTES.md`, so a new session can carry on where this one stopped.

It is half of a pair: [next-skill](https://github.com/ikeawesom/next-skill) reads the `AI-NOTES.md` that this skill writes.

## Example

An illustration, not a recorded session.

```text
You: /save-progress

Claude: Saved AI-NOTES.md: the goal (dinners for Monday to Friday),
what we decided (cheap, 20 minutes, no peanuts) and the next step
(pick Thursday). Next time, open a new session in this folder and type /next.
```

## What it does

- Writes one file, `AI-NOTES.md`, in your project folder: what you are doing, what you decided, where you stopped, what is next and what to check.
- Reads the old notes first and keeps what is still true.
- Keeps passwords, keys and other private details out.
- Changes no other file, and does not commit, push or send anything.

## Install

### Option 1: ask Claude Code

Paste this into Claude Code:

```text
Install the save-progress skill for me.

1. Fetch https://raw.githubusercontent.com/ikeawesom/save-progress-skill/main/skills/save-progress/SKILL.md exactly as it is, and show me what it says.
2. If I already have a skill called save-progress, stop and tell me. Don't overwrite it.
3. Wait for my OK, then save it as ~/.claude/skills/save-progress/SKILL.md
```

### Option 2: by hand

macOS or Linux:

```bash
git clone https://github.com/ikeawesom/save-progress-skill.git
mkdir -p ~/.claude/skills
if [ -e ~/.claude/skills/save-progress ]; then echo "save-progress already exists - nothing copied"; else cp -R save-progress-skill/skills/save-progress ~/.claude/skills/save-progress; fi
```

Windows PowerShell:

```powershell
git clone https://github.com/ikeawesom/save-progress-skill.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
if (Test-Path "$HOME\.claude\skills\save-progress") { "save-progress already exists - nothing copied" } else { Copy-Item -Recurse save-progress-skill\skills\save-progress "$HOME\.claude\skills\save-progress" }
```

Then start a new Claude Code session.

The [Core pack](https://github.com/ikeawesom/core-pack) has a skill with the same name, so install either this single skill or Core, not both. This save-progress and next pair uses `AI-NOTES.md`; the Core versions use `PROMPT.md` and other files.

## Use

Type `/save-progress` before you stop, or say "save my progress". In the next session, type `/next` (from [next-skill](https://github.com/ikeawesom/next-skill)).

## Update

Paste this into Claude Code:

```text
Fetch https://raw.githubusercontent.com/ikeawesom/save-progress-skill/main/skills/save-progress/SKILL.md and show me how it differs from my ~/.claude/skills/save-progress/SKILL.md. Wait for my OK before you replace it.
```

Or by hand: run `git pull` in your `save-progress-skill` folder, move your old `~/.claude/skills/save-progress` folder somewhere outside `~/.claude/skills` as a backup, then run the copy command again.

## Uninstall

Delete the folder `~/.claude/skills/save-progress`. Your `AI-NOTES.md` files stay where they are.

## Works with

Claude Code. Pairs with [next-skill](https://github.com/ikeawesom/next-skill).

## Limits

- The notes are kept under one page, so small details are left out.
- The AI can write down something you never agreed to. Read the notes.
- If you share your project folder, `AI-NOTES.md` goes with it.

## Licence

Free to use for your own projects, including paid client work, but not to resell or share again - see [LICENSE](LICENSE).

Made by Ike Lim - ikelim.dev
