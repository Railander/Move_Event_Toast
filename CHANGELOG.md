# Move Event Toast Changelog

## v2.1.8

- Fixed: `/moveet reset` now stops any active configuration-window drag before re-centering.
- Fixed: invalid coordinate input (such as NaN or infinite values) is rejected consistently across both coordinate boxes.

## v2.1.7

- Fixed: dragging the toast box when the UI scale or screen size is temporarily unreadable can no longer push the toast off screen or outside the allowed coordinate range.
- Fixed: using `/moveet` or `/moveet reset` very early during login now stays synced once saved settings finish loading.
- Fixed: an interrupted configuration window build can no longer leave a broken half-built window open.

## v2.1.6

- Updated for World of Warcraft: Midnight (12.1.7).
- Fixed: a rare objective tracker error (most often around Maw buffs) caused by the addon's handling of the toast window.

## v2.1.5
- Fixed: turning toasts off while a toast that waits for you to close it was showing could leave the toast system stuck until `/reload` — no more toasts and no zone text. Disabling now dismisses the current toast the same way the game's own right-click does.
- Fixed: with clickthrough on, Great Vault / weekly reward toasts no longer keep intercepting mouse clicks.
- Fixed: closing the configuration window now releases keyboard focus from the X/Y boxes.
- Fixed: hand-edited or corrupt saved coordinates and window positions (NaN or infinite values) heal to the defaults instead of poisoning the layout.

## v2.1.4
- The toast spot (in move mode) and the configuration window now move the moment you press the mouse button, with no dead zone before they start following the cursor.

## v2.1.3
- Fixed: the toast now always lands exactly on your saved spot, even for the rare toast types the game places with an extra side offset.
- Fixed: typing an invalid coordinate (or clicking away mid-edit) no longer leaves the wrong number showing in the box — it shows the saved value again.
- New: Tab jumps between the X and Y boxes.

## v2.1.2
- Fixed: with clickthrough on, every toast now lets clicks through — previously only the first toast of a series did.
- Fixed: with clickthrough off, toasts react to the mouse exactly like the game's own again (right-clicking a toast dismisses it).
- Fixed: dragging the toast spot in move mode now follows the mouse exactly at every UI scale.

## v2.1.1
- Event toasts now work in World of Warcraft: Midnight (12.1.5). Nothing changes in game.

## v2.1.0
- Everything now works while fighting: moving the toast spot, typing coordinates, toggling clickthrough and disable, and dragging in move mode all apply instantly mid-combat and in Mythic+ / rated PvP, with no errors.

## v2.0.0
- New: `/moveet` now opens a configuration window with X/Y boxes, a clickthrough checkbox and a disable checkbox, plus a move mode with a green drag box. `/moveet reset` restores every setting to the game's defaults; any other input opens the window. The old slash subcommands (coordinates, `preview`, `clickthrough yes/no`, `disable yes/no`, `print`) are gone.
- Fixed: the saved position is now applied at login — previously the first toast of a session always used the game's placement until something re-triggered the move.
- Fixed: moving the toast can no longer disturb the toast itself (sticky score popups work normally again).
- Changing settings while fighting (or in Mythic+ / rated PvP) no longer risks errors — changes are remembered quietly and applied when the fight ends. The addon also keeps working after a UI reload mid-fight.
- New toasts arriving while clickthrough is on are clickthrough too, including their title areas.
- Disabling now hides toasts immediately, and toasts arriving while disabled stay hidden until re-enabled.
- Existing settings carry over automatically: your saved position, clickthrough and disable choices keep working exactly as before.
