---
name: mert-setup-workflow
description: "Write the work-flow rules into this machine's user-level CLAUDE.md. Run once per machine, and again after the rules change."
disable-model-invocation: true
---

Install the rules in [rules.md](rules.md) into the user-level instructions file, `~/.claude/CLAUDE.md` (`%USERPROFILE%\.claude\CLAUDE.md` on Windows). That file applies to every project.

The rules form one **managed block**: everything from `<!-- mert-skills:workflow:start -->` to `<!-- mert-skills:workflow:end -->`, both markers included. `rules.md` holds exactly that block.

1. Read `rules.md` and the target file.
2. Change only the managed block:
   - no target file: create it with the block as its content;
   - file without the markers: append the block after the existing content;
   - file with the markers: replace the old block with the new one.
   If only one marker is there, or either appears twice, show the user what you found and ask.
3. Read the file back. Done when it holds exactly one block that matches `rules.md`, and the content outside the block is unchanged.
4. Check that the `superpowers` skills are in your skill list. The rules rely on them, so tell the user if they are missing.

Tell the user which file you wrote, and that new sessions pick it up.
