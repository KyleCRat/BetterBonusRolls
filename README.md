# BetterBonusRolls

BetterBonusRolls only shows you bonus rolls for the content and loot specializations you care about. Configure each character separately; matching offers stay visible and everything else is hidden without being declined.

The addon is disabled by default. This release supports Retail WoW 12.1.7 only.

## Getting Started

1. Open the settings with `/bbr`, the minimap button, or the AddOn Compartment.
2. Enable **BetterBonusRolls** for your character.
3. Open a content page and enable the bosses, dungeons, or outdoor content where you want to bonus roll.
4. Choose **Current Spec** or a specific loot specialization for each enabled rule.
5. Use the cog on a supported row to review its bonus-rollable items and manually mark anything you have already obtained.

Unchecked rows are treated as content you do not want to bonus roll and their offers are hidden while the addon is enabled.

## What Happens When a Roll Appears

While BetterBonusRolls is enabled:

- Clicking Blizzard's **Roll** button always opens a confirmation. The roll is not used until you accept it.
- If the configured loot specialization is not active, a **Change Loot Spec** button appears beside the roll. It changes only your loot specialization and never uses the roll.
- If you remain in the wrong loot specialization, the confirmation warns you before offering **Roll Anyway**.
- A checklist beside the offer shows its bonus-rollable items and which ones you have obtained.
- Clicking Blizzard's **No** button hides the offer without declining it. It stays hidden through Blizzard's periodic refreshes and zone redisplays.
- Each bonus roll's first hide prints a reminder immediately, then repeats after about 10 and 20 seconds while the offer remains active and hidden. The `/bbr show` command is highlighted in yellow; use it to restore the offer and stop the remaining reminders. Hiding the same roll again prints only the immediate message.
- When a bonus roll awards a tracked item, its matching entry is automatically marked **Obtained** for that source, difficulty, and loot specialization.
- Once the server offer expires, it can no longer be restored.

BetterBonusRolls never automatically spends or permanently declines a bonus roll.

## Tracking Your Loot

Open **Enabled Bonus Roll Loot Tracker** in settings to see items from all your enabled rules, with a total remaining count. This page manages your checklist; use the content pages to change which bosses or dungeons are enabled and which loot specialization to use.

Progress is saved per character, source, difficulty, and loot specialization. Each selectable Mythic+ key level has its own checklist. BetterBonusRolls records awarded items for the loot specialization used for the roll.

Tooltip-based checklist updates are currently disabled: Blizzard's cache tooltips can include already-obtained items or incomplete lists. Only actual bonus-roll rewards update your checklist automatically; tooltips do not change saved progress.

You can also mark items manually. **Confirmed Obtained** tooltips identify items the addon has verified, and unchecking one asks for confirmation. Later confirmed information takes precedence over manual changes. If loot information cannot finish loading, use **Retry**; loading may change the page shown in the Adventure Guide.

## Supported Content

| Content | Available rules |
| --- | --- |
| Raids and Lairs | Choose each boss, difficulty, and loot specialization independently. |
| Current Season Dungeons | Choose each dungeon, its minimum Mythic+ key level from `+2` through `+10`, and loot specialization. New rules default to `+10`, which also includes higher keys. Normal, Heroic, and Mythic 0 are not selectable. |
| Bountiful Delves | Use one rule for all Bountiful Delves with a minimum Tier 1-11 and loot specialization. |
| Outdoor Content | Configure current-season World Bosses individually and Nightmare Prey separately. |

Raid and Lair settings pages open every difficulty with an enabled boss. If none are enabled, only the top difficulty opens. You can still expand or collapse difficulties manually.

Bonus-rollable item lists are available for raids, Lairs, current-season dungeons, and individual World Bosses. These include equipment and specialization-specific tier tokens. Item tracking is not currently available for Bountiful Delves or Nightmare Prey.

## Commands

Open **Changelog** in settings to read update highlights and full notes. Use
`/changelog` to browse updates from all addons using the shared changelog window.
On the Changelog page, turn off **Show changelog for BetterBonusRolls on login**
to disable automatic new-release notices; manual browsing remains available.
The preference and read status are shared across your account, independently of
whether bonus-roll filtering is enabled. Acknowledging a release on one character
clears its **NEW** tag and login notice for your other characters. Unreleased
previews are available manually and never trigger automatic notices.

| Command | Aliases | Action |
| --- | --- | --- |
| `/bbr` or `/bbr settings` | `s`, `config`, `c` | Open settings. |
| `/bbr show` | `sh` | Restore a hidden offer while it is active. |
| `/bbr hide` | `h` | Hide the visible offer without declining it. |
| `/bbr enable` | `e` | Enable BetterBonusRolls for this character. |
| `/bbr disable` | `d` | Disable BetterBonusRolls and restore Blizzard's normal behavior. |
| `/bbr status` | `st` | Show addon and active-offer status. |
| `/bbr help` | `?` | Show command help. |
| `/changelog` | — | Browse the latest notes from all participating addons. |

`/betterbonusrolls` can be used in place of `/bbr`.

## License

BetterBonusRolls is available under the [MIT License](LICENSE). Embedded libraries retain their own licenses.
