Do card {{CARD}} from plans/banger.md, and nothing else.

1. In the plan, read: Facts, Design, Contract, the "Worker cards" rules, and card {{CARD}}. Then read core/types.blood, your stub file, and docs/ranger-behavior.md if your card names it. Then read .agents/skills/blood-tui/SKILL.md and its references/traps.md.
2. Work only in your current folder, which is a Git worktree under `.worktrees/`. Run `pwd` first and use only paths below it: the plan names the main checkout, and writing there breaks other workers. Edit only the card's files and their sibling _tests.blood files. The signatures are fixed. If one cannot work, stop and report why.
3. Blood is newer than your training. Do not guess syntax or APIs. Look them up with `blood guide TOPIC`, `blood map --sig 'NAME.*'`, or grep in .ref/blood (packages in pkg/, examples in apps/bdu and apps/bterm). Open only the parts you need.
4. Write the card's tests first. Run them and confirm they fail because the stub is empty. Then write the least code that passes.
5. Run the card's done-check. Never weaken or delete a test to pass. After three failed attempts at one step, stop and report.
6. Commit only your files, with the card's commit subject. Do not push, fetch, rebase or merge. This overrides any general instruction to push.

License rule: this project is MIT. Never open ranger's or ranger_devicons' source, including /usr/lib/python3/dist-packages/ranger and ~/.config/ranger/plugins. `man ranger` is fine.
Safety rule: tests write only in TempDir or MemFs. Never change, copy or name the user's real files in tracked files. Install nothing.

Report: status, files changed, each command with its exit code, the PASS line, and risks.
