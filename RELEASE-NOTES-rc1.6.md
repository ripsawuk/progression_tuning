# Progression Tuning for Kronos client - rc1.6

## What's new

- **Prestige titles lock until earned.** All 109 challenge-backed titles now answer locked until their own
  objectives are complete, and the page draws its own LOCKED state with the objectives unticked. Nothing is
  fabricated to make a title look done: the titles whose objectives the game can never read offline stay locked
  (`docs\DECISIONS.md` D170).
- **Level icons follow your level.** The icon set the page has on screen is the one its threshold is read from, so
  at Prestige Master display level 100 the LEVEL 100 set unlocks and equips, LEVEL 200 and above stay padlocked,
  and an icon keeps the level the page showed for it when your display level moves.
- **A Multiplayer double kill now credits the challenges that count one.** The game's own multikill logger is
  wrapped before it runs, so the double kill arrives at the game's own emitter with the mode, the kill count and
  the weapon; the sticker challenges credit on the spot (two credits in the confirming match) and the diamond rows
  still come through their own chain - gold camo first, then ten multikills.

## Under the hood

- The hook DLL is build 44, unchanged from rc1.5.
- The diagnostics are stripped. The temporary xp gate helper and its arm line are gone, and so is the spawn-time
  kill probe with its two callbacks; what is left is the wrap that does the work. A launch log is shorter and no
  line in it is one that only ever printed once.
- The mod is v1.6, the table is the one this build was proven against (580,608 bytes,
  `6647BA2D8404B4F6899ECD31354CEE44E709FC8FBB45F1251E94DFC5CD91CC98`), and every file in the package is listed
  in its `SHA256SUMS.txt`.

## Upgrading from rc1.5

1. Close the game and the Kronos launcher.
2. Replace the whole mod folder: delete `cod25\kronos\mods\progression_tuning\` and copy rc1.6's in. Copying over
   the top works too.
3. Replace `cod25\version.dll` with rc1.6's, a full file swap - it is hook build 44.
4. Copy rc1.6's `kronos\challenges.tsv` over the existing one; the new rows live there.
5. Your profile is untouched: `players\challenges.dat`, `progression.txt` and the `.csf` files carry over. No wipe,
   reset or re-seed.

What you will notice: challenge-backed prestige titles read LOCKED until earned, so an equipped title may need
re-equipping or become unavailable until its objective is done; level icons respect their set level, with Level 100
open at display 100 and Level 200 and above padlocked; a Multiplayer double kill now raises the game's own event, so
the multikill sticker challenges credit, while a diamond camo still needs its native chain - gold first.

Two caveats. The launcher's "verify" step restores the stock table; re-copy rc1.6's `challenges.tsv` if earning
stops. And the Debug Options "Unlock Titles" switch does not stick on this build (a known gap, the fix is held), so
titles cannot be opened by hand.

## Known gaps

- The Unlock Titles switch does not stick. `kronos_unlock_titles` is a dvar nothing registers, so the value is
  silently dropped (`docs\DECISIONS.md` D172). The fix is held until the tracing runs finish.
- The in-match HUD bar in `xp_hud_overlay` - the published operator mod, frozen and not part of this package - reads
  the Zombies dvars first in every mode, so in Multiplayer it can read zero.
- The diamond camo rows stay absent until their parent chain is earned. That is the game's own gate, not a bug.
- With Kronos carry-forward enabled, splash popups play no sound. Disable carry-forward to restore it.
- The Kronos launcher's "verify" step puts the stock `challenges.tsv` back. If weapons stop levelling or cards read
  unlocked again, copy this package's table over it again.
- The known gaps rc1.5 listed and this build does not touch still stand; they are in that release's notes.

## Install

Same three pieces as rc1.5 - the mod folder, the hook at build 44 and the table. Copy them over your install, then
enable "Progression Tuning" in the mod list; `INSTALL.txt` in the zip has the steps and the rollback.
