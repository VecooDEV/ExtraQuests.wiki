### ExtraQuests command

Manages key-value task progress, shared goals and mod configuration.

Permission: `minecraft.command.extraquests`

Commands:

* `/extraquests key_value add <player> <key> <amount> <ignore>` — Adds progress to matching key-value tasks for the player’s FTB team. Set `ignore` to `true` to bypass quest prerequisites and task order, or `false` to respect them. Repeat cooldowns still apply.
* `/extraquests shared reset <task>` — Resets the shared task’s progress, personal contributions and challenge timer. Also resets its quest progress and reward claims for all teams. Requires operator level 2 or the equivalent game-master permission.
* `/extraquests reload` — Reloads the mod configuration and messages.

`<task>` is the hexadecimal task ID. Tab completion suggests tasks with shared progress enabled.

Alias: `/equests` — supports the same subcommands.