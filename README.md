# NationCore

NationCore is a Paper plugin prototype (development version 0.3.5) for nation gameplay, chunk claims, build protection, jobs, upkeep, and an economy. Target: Paper 1.21.8+, Java 25.

## Included in this development build

- Nations: create, invite/join, leave, deposit, balance, members, info, claims, officer management, kick, transfer leadership, and disband.
- A Claim Bell on first join; place it to claim your nation's first chunk. Expansion uses `/lands edit` and must touch existing nation territory by default.
- `/lands unclaim`, `/lands settings` (rename, pay upkeep, trusted-player view, claim details, land-admin management, ownership transfer), `/lands admin add|remove|list`, and `/lands transfer <player>.
- Claim entry title and exit message.
- Block protection, explosion block protection, fire spread/ignition protection, liquid-flow and bucket protections, piston source/destination protections, and hanging entity protections. PvP and ordinary chest access remain enabled.
- `/trust`, `/untrust`, `/trustlist`; trust is per claim. Trusted players can build and use protected chests.
- `/protect chest` and `/unprotect chest` click-selection; protected chests are accessible to claim managers and trusted players only. Hopper transfer into/out of protected inventories is blocked.
- Wallet, personal bank, `/deposit`, `/withdraw`, `/balance`, `/bank`, and 75% wallet loss on death. Balances are guarded against non-finite values and capped at $1 quadrillion to avoid numeric overflow.
- Death loss appears as a tagged gold-nugget item; vanilla pickup is disabled. `/collect` collects tagged money within configured radius into the collector's wallet and removes drops. Collection checks balance limits before removing items, and bounty payouts remain escrowed if the recipient is at the balance cap. Money drops expire according to config and are persisted as world items.
- Jobs: hunter, assassin, miner, woodcutter, builder. Nation leaders/officers can assign a job and task. Progress tracks entity kills, ore/log breaks, and builder block placement. Completion rewards are server-created and capped by config, with a $20 minimum.
- Weekly nation upkeep. Missed payments default the nation and make claims vulnerable. When the nation pays its current upkeep plus arrears, protection is restored and up to three outer/frontier claims are forfeited.
- Nation-funded bounty escrow: `/bounty set <player> <amount>`, `/bounty list`, `/bounty cancel <player>`; eligible Assassins from another nation claim rewards on player death.
- Nation prefix and wallet display below player names.
- Admin tools: `/nationcore status`, `save`, `reload`, `money set/add`, `treasury set/add`, and `upkeep run` (permission `nationcore.admin`, default operator).
- Persistent YAML data for nations, claims, player balances, jobs/tasks, and bounties.

## Commands

- `/nationcore status`, `/nationcore save`, `/nationcore reload`
- `/nationcore money set|add <player> <amount>`
- `/nationcore treasury set|add <nation> <amount>`
- `/nationcore upkeep run` (force test)

- `/nation create <name>`
- `/nation invite <player>` / invited player: `/nation join <name>`
- `/nation deposit <amount>` / `/nation balance`
- `/nation members`, `/nation info [name]`, `/nation claims`
- `/nation officer add|remove|list [player]`
- `/nation kick <player>`, `/nation transfer <player>`, `/nation disband`, `/nation leave`
- `/lands edit`, `/lands unclaim`, `/lands map`, `/lands info`, `/lands settings` (interactive menu), `/lands settings rename <name>`, `/lands settings upkeep pay`
- `/trust <player>`, `/untrust <player>`, `/trustlist`
- `/protect chest`, `/protect list`, `/unprotect chest`
- `/deposit <amount>`, `/withdraw <amount>`, `/balance`, `/bank`, `/collect`
- `/job assign <player> <hunter|assassin|miner|woodcutter|builder>`
- `/job task <player> <target> <amount> [reward]`, `/job progress`
- `/bounty set <player> <amount>`, `/bounty list`, `/bounty cancel <player>`

## Task targets

Use Bukkit material names for miner, woodcutter, and builder objectives (e.g. `IRON_ORE`, `OAK_LOG`, `STONE`); entity type names or common singular/plural names for hunter tasks (e.g. `COW`, `cows`, `SKELETON`); and the target player's name for assassin objectives. `any` is supported for hunter tasks.

## Build

Push the project to GitHub and open **Actions**. The included workflow uses Temurin Java 25 and Maven, then uploads the compiled plugin JAR as a `NationCore` artifact.

## Build status / caution

NationCore is still a development build. This source ZIP was checked for archive integrity, YAML syntax, and balanced Java delimiters. A full Java 25 compilation against Paper API and a live server test have not been run in this environment. Use the included GitHub Actions workflow to build it; test on a disposable server and back up your world before installing on a live server. The workflow now uploads the plugin JAR and a SHA-256 checksum together.


## Claim ownership and land admins (0.2.2)
- `/lands settings` now includes Rename, Land Administrators, Pay Upkeep, Trusted Players, and Transfer Ownership.
- `/lands admin add <player>` promotes an already-trusted player to claim admin; `/lands admin remove <player>` revokes it; `/lands admin list` displays admins.
- Land admins can manage trust, rename claims, and protected chests, but cannot transfer ownership or unclaim.
- `/lands transfer <player>` transfers a claim to a member of the same nation. Menu transfer uses a recipient prompt followed by CONFIRM.
- Claim admins are persisted in `claims.yml`.


## Claim interaction policy (0.2.7)
- Outsiders can use doors, fence gates, trapdoors, buttons, levers and pressure plates.
- Ordinary chests are intentionally unprotected and lootable by anyone; `/protect chest` protects selected chests.
- Utility blocks (inventory utility blocks, crafting/enchanting/anvil/brewing stations and similar) are protected from untrusted players.
- Untrusted players may place and break cobwebs only; all other block placement/breaking and terrain edits remain blocked.
- PvP remains enabled inside claims; claim protection does not cancel player-vs-player damage.

- Piston movement and liquid flow are blocked when they would affect protected claims.
- Outsiders cannot damage protected hanging decorations or manipulate/damage armor stands.


## Player tags and alliances (0.2.7)

Player name tags show their nation in the prefix and wallet amount in the suffix (shortened with K/M/B for large balances). `/ally <nation>` sends a request to that nation; `/ally accept <nation>` accepts; `/ally deny <nation>` declines; `/ally remove <nation>` ends an alliance; `/ally list` lists allies and incoming requests. Only nation leaders manage alliances. Alliances are saved in `nations.yml`. This currently establishes diplomatic alliances only; it does not grant claim access or change PvP/land permissions.


## Cobweb PvP placement and breaking (0.2.7)
Untrusted players may place AND break cobwebs inside claimed land for PvP traps. All other block placement and breaking remains blocked for untrusted players; trusted players and claim managers retain normal building access.


## Claim map and information improvements (0.2.7)
`/lands map` marks your nation with `N`, allied nations with `A`, other nations with `#`, unclaimed chunks with `.`, and your current chunk with `@`. `/lands info` also displays the claim owner and number of protected chests.

## Zoomable claim map (0.2.8)
- `/lands map` displays a 5x5 chunk view (radius 2) with chunk coordinate labels.
- `/lands map <radius>` supports radius 1 through 5 (up to an 11x11 view).
- `@` marks the player's current chunk; `N`, `A`, `#`, and `.` retain nation/alliance/other/unclaimed meanings.
- Coordinate labels use full chunk X/Z values, including for distant claims.


## Nearby claims listing (0.2.9)
- `/lands nearby` lists claimed chunks within a 2-chunk radius, including claim name, nation, exact chunk coordinates, distance, and whether the claim belongs to your nation, an ally, or another nation.
- `/lands nearby <radius>` accepts 1 through 5 chunks.


## Exact map coordinates (0.2.9)
- The zoom map now prints full chunk X/Z coordinates instead of wrapping labels modulo 100, preventing ambiguity when navigating large distances.


## 0.3.1 finalization fixes

- Untrusted players remain limited to placing and breaking cobwebs in claims, including claims whose nation is in upkeep default. Default status still disables claim protection from fire/explosions and can trigger claim forfeiture as configured.
- Job progress now requires the player to still belong to the nation that assigned the job. Cancelled block actions do not count.
- Task rewards are checked against wallet limits before the final progress step; completion does not silently truncate a reward.

## 0.3.5 finalization fixes
- `/nation join <nation name>` and `/nation info <nation name>` now accept multi-word nation names.
- When a member leaves or is kicked, claims they owned in that nation are reassigned to the nation leader and their claim trust/admin status is removed.
- Loaded wallet, bank, treasury, and arrears values are sanitized to finite nonnegative values within the plugin's supported balance cap.
- `/nationcore treasury set|add <nation name> <amount>` accepts nation names with spaces.
- Bounty cancellation checks treasury capacity before returning escrow, preventing overflow if an administrator changed the treasury while a bounty was active.

## Data-safety improvements (0.3.5)
- YAML data files are written to temporary files and replaced atomically when the filesystem supports it, reducing the chance of partial writes during a save.
- Initial wallet and bank values are sanitized before use.
- Loaded task progress is clamped to the task amount; malformed task amounts and invalid bounty amounts are ignored.
- Task progress arithmetic uses long intermediates to avoid integer overflow.


## 0.3.5 review hardening
- Invalid UUIDs and malformed persisted nation/claim/player/job/task/bounty entries are skipped with warnings instead of crashing plugin startup.
- Loaded claim owners are normalized to the nation leader if the owner UUID is no longer a nation member; saved land-admin entries are retained only for trusted players.
- Saved job/task data is checked for valid job types, amounts, reward values, and nation/job consistency.
- Alliance references are cleaned up when stale or not reciprocal.
- Existing data files are copied to `.bak` before replacement when possible; a backup failure logs a warning but does not prevent the main save.
- Menu-based claim ownership transfers require a typed `CONFIRM` step after the recipient is validated; `CANCEL` aborts.
- Job progress listeners now run at monitor priority and ignore cancelled block actions and cancelled entity deaths.
- Bounty payout eligibility uses the target's current nation at death, not only their nation when the bounty was posted.
- Upkeep period and configured rates, death-loss percentage, collection radius, and money-drop lifetime are bounded to safe values.

- Upkeep bills and arrears are saturated at the money cap so extremely large claim counts or invalid config values cannot overflow balances.
- Untrusted players cannot fill or empty buckets inside claims; bucket source and target chunks are both checked.
