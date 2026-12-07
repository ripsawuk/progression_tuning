# `data\challenges.tsv` - the challenge table

This is the Kronos challenge table with the rows this mod needs rewritten or added. Every row not listed below is
the client's own, byte for byte.

The table is not optional. The client counts the thresholds in it, pays the award it names, and only tracks the
challenges it lists, so with the stock table a weapon levels on the stock curve, the armory and augment unlocks
have nothing to earn against, and the mod's display disagrees with the game.

| | |
|---|---|
| this file (rc1.6) | 580,608 bytes, 4,620 rows, SHA256 `6647BA2D8404B4F6899ECD31354CEE44E709FC8FBB45F1251E94DFC5CD91CC98` |
| the stock table it replaces | 566,694 bytes, 4,508 rows, SHA256 `6952F51928A4DF44C4B15B4BDBC3E6372664E9BC9EF187D0BB722DB166057959` |

## What differs from stock

91 rows changed, 112 added, none removed:

| | rows | what |
|---|---|---|
| changed | 64 | the weapon level ladder: the `sat_*_progression` rows, one per weapon - level thresholds and award rule |
| changed | 27 | camo rows (`*_camo_unique*`, `*_camo_base`) - the requirement filled in so they track |
| added | 76 | armory unlocks (`sat_*_armory_unlock`) |
| added | 32 | Zombies augment research (`sat_augments_supers_*`) |
| added | 4 | Super Easter Egg skins (`sat_zm_questline_super_ee_skins_1`-`4`) |

The calling card category (`@cat_cards`) gains 53 ids; every other category line is unchanged.

## Install and rollback

It replaces `cod25\kronos\challenges.tsv` in your install. Back that file up first - copy it to
`challenges.tsv.bak` - then copy this one over it. To roll back, put the backup back.

The Kronos launcher's "verify" step, or a client update, may put the stock table back. If weapons stop levelling
or cards read unlocked again, copy this file over `cod25\kronos\challenges.tsv` again.
