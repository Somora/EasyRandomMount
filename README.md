# EasyRandomMount

EasyRandomMount is a World of Warcraft addon that gives you one smart random mount keybind.

It can prefer flying mounts, use water mounts underwater, trigger falling rescue spells/items, respect Blizzard Mount Journal favorites, and exclude mounts you never want through a blacklist.

## Features

- Random mount keybind with automatic dismount.
- Extra keybinds for repair mounts and auction house mounts.
- Secure combat fallback for class movement/falling tools where Blizzard allows them.
- Flying, water, skyriding, and water-surface mount preferences.
- Falling rescue list for spells and items such as Slow Fall, Levitate, Glide, gliders, and kites.
- Blizzard favorite support: use all mounts, prefer favorites, or only favorites.
- Mount blacklist with options UI, slash commands, and Mount Journal right-click support.
- Scrollable blacklist for larger mount collections.
- Optional debug commands for support/testing.
- Per-character shuffle option and named mount groups, with map-specific overrides.

## Setup

1. Put the `EasyRandomMount` folder in your WoW addons directory.
2. Enable `EasyRandomMount` in the addon list.
3. Bind it under `Key Bindings > AddOns > EasyRandomMount`.
4. Use `/erm options` to configure it.

## Options

The settings are split into four pages:

- `EasyRandomMount`: general mount behavior.
- `EasyRandomMount > Falling`: falling rescue spell/item priority.
- `EasyRandomMount > Blacklist`: mounts that should never be randomly selected.
- `EasyRandomMount > Mount Groups`: shuffle, groups and character/zone preferences.

## Slash Commands

- `/erm` uses the random mount keybind behavior.
- `/erm repair` summons a repair mount.
- `/erm ah` summons an auction house mount.
- `/erm options` opens the options panel.
- `/erm version` shows the installed addon version.
- `/erm falling` toggles falling rescue.
- `/erm flying` toggles flying mount preference.
- `/erm water` toggles underwater mount preference.
- `/erm surface` toggles flying mounts at the water surface.
- `/erm favorites` cycles favorite mode.
- `/erm skyriding` toggles skyriding mounts.
- `/erm flyable` toggles flying preference only in flyable areas.
- `/erm blacklist <mountID>` blacklists a mount.
- `/erm blacklistcurrent` blacklists your active mount.
- `/erm blacklistlast` blacklists the last random mount.
- `/erm unblacklist <mountID>` removes a mount from the blacklist.
- `/erm debug` toggles support/debug commands.
- `/erm shuffle` toggles shuffle for this character.
- `/erm group create NAME`, `delete NAME`, `list`, `show NAME`, `add NAME ID`, `remove NAME ID`.
- `/erm group use NAME` chooses a group for the character; `use clear` restores all mounts.
- `/erm group zone NAME` chooses a group for the current map; `zone all` uses normal mounts here, and `zone clear` inherits the character preference.

## Mount groups and shuffle

Create a group in Mount Groups using a short name (letters, numbers, hyphens or underscores), then add mount IDs, or add your last-used mount. Choose **Prefer on character** to make it your character's default. Once a group is effective, the Mount Journal right-click menu can add/remove members directly. **Prefer in this zone** saves a map-specific override affecting this character alone. **Use all in this zone** overrides the character setting; **Clear zone** restores the inherited preference. Groups are account-wide; assignments and shuffle are per-character. An unavailable map falls back to the character preference. An empty, deleted or context-ineligible group falls back to normal eligible mounts. A group never overrides blacklist, usable mount checks, favorite mode or flight/water preferences.

Shuffle chooses without replacement among the currently eligible mount IDs, tracking them until exhausted and avoiding consecutive repeats where possible. If eligibility changes, overlapping candidates preserve history; newly eligible candidates may enter the current cycle. History is session-local and tracks attempted random summons, not server-confirmed mount casts. The service mount bindings and secure combat fallback are unchanged. Shuffle is off by default.

## Known Limitations

- Falling rescue depends on WoW allowing the action at that moment. Spell casts such as Levitate use EasyRandomMount's secure keybind button and only apply when using the actual keybind, not slash commands.
- In combat, EasyRandomMount uses a pre-built secure fallback macro. This is intentionally simpler than the normal out-of-combat random mount logic because addons cannot dynamically change protected actions after combat lockdown starts.
- Repair and auction house mount keybinds detect known service mounts by their Mount Journal names.
- Water-surface detection depends on WoW state such as swimming, flyable area, and the breath timer. Some edge cases may vary by zone.
- The Mount Journal right-click menu includes an EasyRandomMount blacklist checkbox through Blizzard's menu extension API.
- Combat fallback spells are prepared before combat. Slow Fall and Levitate are only selected while falling outside combat; automatic falling-only selection is unavailable during combat because WoW has no falling macro condition. Use a separate spell binding for falling rescue in combat. Combat option changes made during combat apply after combat ends.
- If WoW marks the addon as out of date, run `/dump select(4, GetBuildInfo())` in chat and update `## Interface` in `EasyRandomMount.toc`.

The zone preference uses the client’s Blizzard-authored [C_Map.GetBestMapForUnit contract](https://github.com/Gethe/wow-ui-source/blob/1b7e7107d1f403ecbffa334516e711861f8eb15e/Interface/AddOns/Blizzard_APIDocumentationGenerated/MapDocumentation.lua). Lua 5.1 mocks verify group settings, eligibility, keybind behavior and shuffle; live client layout, secure calls and actual map availability are not verified.
