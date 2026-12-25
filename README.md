# what-if-stickman: a free skill

Teaches your coding agent to make "What If You…" films: a 3D stickman with a blank round face, standing in a deadly
serious world, drawn like anime and rendered entirely from code. No video generator.

It is a rulebook with numbers and a few short shader recipes. There is no engine, no model and no sound in it: your
agent writes the renderer in your project, and your hero is your own.

## Install

Copy the `what-if-stickman` folder into your agent's skills folder (for Claude Code: `~/.claude/skills/`), then ask:

> Make me a 15-second test: what if you <one impossible thing with a number>?

Start with the test. Go to a full film when you like the hero and the hit.

## Prompts to copy

**A fight between two people**

> Make a 10-second fight: <who> against <who>, in <place>. One of them loses because of <something small>. Show me
> one finished punch first.

**When something looks wrong**

> Stop. Show me the frames from 6 before the hit to 12 after it, full size. Name the three weakest things, change one
> number for each, and render only this shot again.

**When it looks cheap**

> Hide the hero. Is this still a serious film? Fix the poorest thing in the background and the opponent, then show me
> before and after side by side.

## You need

Node, ffmpeg and a headless Chrome (three.js), or Blender. A free voice is enough for drafts.

The format was made popular by Miko on YouTube. This skill is not affiliated with that channel: learn from the
structure, do not copy the character, the stories or the footage.
