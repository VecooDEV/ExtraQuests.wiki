## ExtraQuests features

ExtraQuests extends FTB Quests with custom progression, player NBT checks, server-wide objectives, timed challenges, calendar schedules and additional rewards. These features can be combined to create community events, recurring activities and long-term progression.

### Tasks

#### Key-value task

Key-value tasks track custom progress using a key and a required amount. Progress can be added through commands or key-value rewards from other quests.

For example, create a task with:

- Key: `reputation`
- Value: `100`

Then run:

```mcfunction
/extraquests key_value add Steve reputation 25 false
```

This adds 25 progress to eligible tasks with the `reputation` key for Steve’s FTB team.

The `ignore` argument controls requirement checks:

- `false` — respects quest prerequisites and task order.
- `true` — bypasses quest prerequisites and task order.

Repeat cooldowns still apply. Progress is added to matching eligible tasks when the command or reward runs.

#### Player NBT task

Player NBT tasks complete when the player’s saved server NBT matches a configured filter. Checks run automatically every 60 ticks—approximately three seconds at normal server speed.

The editor provides a searchable list of common fields, including health, food, experience and dimension. Configured fields display a checkmark and their required value.

##### Basic examples

```snbt
{XpLevel:10,foodLevel:20}
```

This requires the player to have **exactly experience level 10 and food level 20** when checked. All configured conditions must match together.

```snbt
{Health:20.0f}
```

This requires a current health value of 20.

Fields are compared for equality. An experience requirement of `10` does not mean “10 or higher.”

##### Manual input and mod data

Manual SNBT input supports additional fields and nested mod data:

```snbt
{MyModData:{rank:3,unlocked:1b}}
```

This works when those fields exist in the player’s saved server NBT. Mod-added fields can be entered manually; the searchable list contains predefined common fields.

Numeric types matter: `20`, `20.0f` and `20s` represent different NBT types. The field picker preserves the expected type automatically.

##### Matching options

By default, additional NBT fields are allowed. Enabling **Exact full NBT match** requires the filter to equal the entire saved player NBT.

An empty filter never completes the task. Save the task settings after editing the filter to apply your changes.

### Task settings

#### Server-wide objectives

Enable **Server-wide objective** in an existing task’s settings to share its progress across all FTB teams.

For example, create a standard Kill task requiring 100 zombie kills:

- Steve contributes 30 kills.
- Alex contributes 40 kills.
- Other players contribute 30 kills.
- The shared objective reaches 100.

Players from different teams work toward the same community goal.

##### Progress aggregation

**Auto**

Adds action increments and statistics together. For inventory or state checks, it uses the best personal sample.

For example, zombie kills combine across players, while repeated checks of unchanged inventory do not repeatedly add progress.

**Sum personal contributions**

Adds contributions from different players. For sampled values, each player’s highest observed value is recorded.

For example, personal inventory samples of 40 and 60 produce 100 shared progress.

**Best personal result**

Uses the highest individual result.

For example, personal results of 40 and 60 produce 60 shared progress.

For resource donations, use a standard Item task with item consumption enabled. Non-consuming inventory checks record observed holdings, so passing the same items between players can raise multiple personal samples in Sum mode.

##### Minimum personal contribution

A shared task can require each player to contribute a minimum amount before receiving rewards from its quest.

For example:

- Shared objective: kill 100 zombies.
- Minimum personal contribution: 5.

Players complete the objective together, but each player needs at least five recorded kills to qualify for the quest’s rewards.

A minimum of `0` allows everyone to qualify once the objective is complete. If the quest contains several shared tasks, a player must meet the minimum for each one.

This restriction applies to every reward in that quest. Disable FTB Quests’ **Per-Team Reward** option when each qualified player should claim a separate reward.

Completed shared tasks stop accepting further contributions, so players need to meet their minimum before the objective finishes.

#### Timed challenges

Enable **Timed challenge** in a task’s settings to require completion within a time limit.

##### Example setup

To create a challenge requiring 20 zombie kills within five minutes:

- Create a standard Kill task targeting zombies.
- Set the required amount to `20`.
- Enable Timed challenge.
- Set the time limit to `300` seconds.

##### Starting the countdown

**On first progress**

The countdown starts when the first positive progress is recorded. In the example above, the first zombie kill starts the timer and counts toward the target.

**When task becomes available**

The countdown starts when an online team meets the requirements to attempt the task.

This is useful for single-step objectives that would otherwise finish as soon as their countdown starts.

##### Failure and resets

If the deadline passes before completion, the attempt resets and can be retried.

You can also enable resets on participant death, damage or logout.

The reset scope depends on the task settings:

- **Server-wide objective disabled:** an event from any member of the FTB team resets that team’s attempt.
- **Server-wide objective enabled:** an event from a player who started or contributed to the attempt resets it for all teams sharing the objective.

These conditions apply while the timer is running and the task is unfinished. Completed challenges are unaffected.

A failed attempt clears its progress, countdown and recorded contributions. Consumed resources are not refunded.

Timed statistic tasks count gains from the attempt’s baseline rather than immediately crediting previously accumulated statistics.

##### Offline time and restarts

Deadlines follow real time, including time spent offline or with the server stopped.

If a deadline passes while the server is stopped, the unfinished attempt resets when checked after startup.

Timed challenges can be combined with shared objectives for community events and calendar schedules for recurring daily or weekly challenges.

### Quest settings

#### Daily and weekly schedules

Calendar scheduling is configured in the **quest settings** and applies to the entire quest.

Enable **Calendar schedule**, then configure:

- Daily or weekly resets.
- Reset time in `HH:mm` format.
- An IANA time zone, such as `UTC` or `Europe/Berlin`.
- A reset weekday for weekly schedules.

##### Examples

A daily quest set to `06:00` in `UTC` resets every day at 06:00 UTC.

A weekly quest set to Monday at `09:00` resets at that time each Monday.

##### What resets?

At each period boundary, the quest’s task progress and reward claims reset.

Previously received items remain with players. Unclaimed rewards from the previous period expire.

Scheduling follows calendar time. Restarting the server does not begin a fresh full-day or full-week countdown.

#### Quest rotation pools

Rotation pools select a limited number of scheduled quests for each team during each calendar period.

##### Example setup

Create ten daily quests with matching settings:

- Rotation pool: `daily_jobs`
- Active quests in the pool: `3`
- Reset time: `06:00`
- Time zone: `UTC`

Each team receives three selected quests from that pool for the current day. Different teams can receive different selections.

##### Selection rules

The selection stays stable throughout the period, including server restarts, and is recalculated for the next period.

Quests rotate together when their pool names and schedules match.

Use the same active quest count throughout a pool. If values differ, the smallest configured value is used.

Leave the pool name empty to make a scheduled quest available every period without rotation.

### Rewards

#### Key-value reward

Key-value rewards add progress to eligible tasks with a matching key when claimed.

For example:

- A larger task requires `100` progress with the key `reputation`.
- A smaller quest grants a Key-value reward with the key `reputation` and value `10`.
- Claiming that reward adds 10 progress to matching eligible tasks.

This can be used to create category milestones or progression based on completing smaller quests.

The reward’s **Ignore?** option bypasses quest prerequisites and task order when enabled. Repeat cooldowns still apply.

#### Calendar streak reward

Calendar streak rewards provide regular items when claimed and bonus items at configured streak milestones.

The quest must have calendar scheduling enabled.

##### Example setup

- Regular reward: 5 iron ingots.
- Streak bonus: 1 diamond.
- Bonus every: 7 consecutive periods.

Completing the daily quest across seven consecutive periods produces a streak of seven. Claiming its reward then gives five iron ingots plus the diamond bonus.

Further bonuses occur at streaks 14, 21 and so on.

##### Streak rules

Weekly quests count consecutive weeks instead of days.

Missing a period breaks the streak. The next completed period starts a new streak at one.

Streaks are tracked per FTB team and advance when the quest is completed.

For rotation pools, completing any selected quest advances the pool’s streak once during that period. Completing additional selected quests does not advance the streak again.

#### Attribute bonus reward

Attribute rewards modify a selected player attribute, such as maximum health, movement speed or attack damage.

Registered mod attributes are also available when they exist on the player.

##### Operations

- **Add value:** adds a flat amount. For example, `2` maximum health equals one heart.
- **Add fraction of base:** adds a fraction of the base value. An amount of `0.1` gives a 10% base-value bonus.
- **Multiply total:** multiplies the resulting value by `1 + amount`. An amount of `0.1` multiplies it by `1.1`.

##### Stacking policies

Repeated claims follow the selected stacking policy:

- **Replace** — replaces this reward’s previous bonus.
- **Add up to maximum** — adds to its existing bonus until the configured cap is reached.
- **Keep strongest** — retains the stronger bonus by magnitude.

For example, a health reward granting `2` per claim with additive stacking and a maximum bonus of `10` produces bonuses of `2`, `4`, `6`, `8` and `10`.

The cap applies to that particular reward.

##### Duration and persistence

Set the duration to `0` for a permanent bonus, or specify a duration in seconds for a temporary bonus.

Claiming again refreshes the duration of the reward’s entire accumulated bonus.

Bonuses survive death and server restarts. Temporary bonuses use real time, including time spent offline.

#### Console command reward

ExtraQuests adds a **Console** option to the existing FTB Quests Command reward.

For example:

```mcfunction
give @p minecraft:diamond 1
```

With Console enabled, the command executes from the server console. ExtraQuests replaces `@p` with the claiming player’s name when the player context is available.

This also supports commands provided by installed mods or plugins.

##### Command blacklist

An optional blacklist in `config/extraquests/config.yml` restricts console commands executed through these rewards.

Reload configuration changes with:

```mcfunction
/extraquests reload
```

### Progress display and persistence

#### Tooltips and controls

Task and quest tooltips show relevant information, including:

- Personal contribution requirements and current contribution.
- Challenge countdown and completion status.
- Calendar availability and the next reset.
- Current calendar streak.

Enable switches allow you to turn features off while preserving their configured settings.

English and Russian translations are included.

#### Saved state

Shared progress, contributions, challenge deadlines, calendar streaks and attribute bonuses are saved across server restarts.

ExtraQuests does not exclude task actions based on the player’s game mode.

### Combined example: daily community challenge

#### Configuration

Combine several features to create a recurring server event:

- Create a Kill task requiring 100 zombie kills.
- Enable server-wide progress with Auto aggregation.
- Require a minimum personal contribution of five kills.
- Enable a ten-minute challenge starting on the first kill.
- Enable a daily calendar reset at 06:00 UTC.
- Add a calendar streak reward with bonus items every seven consecutive completed periods.
- Disable Per-Team Reward if each qualified player should claim separately.

#### How it works

The first kill starts the shared countdown. Players from different teams cooperate toward the same 100-kill objective.

Players who contribute at least five kills qualify for the quest’s rewards. If the deadline passes before completion, the attempt resets.

The quest resets for the next calendar period. Consecutive successful periods build the team’s calendar streak.

#### Manual reset

Administrators can reset a shared task with:

```mcfunction
/extraquests shared reset <task>
```

This resets the selected shared task’s progress, contributions and timer, along with its quest progress and reward claims for all teams.

Tab completion suggests shared task IDs. All ExtraQuests subcommands also support the `/equests` alias.