


# Commands

Convenience commands such as `/home`, `/back` and `/warp` are in the pack, but disabled by default.

## Steps to enable commands
- Go to the folder `world/serverconfig/ftbranks`
    - `saves/worldname/serverconfig/ftbranks` for singleplayer
- Open `ranks.json` with a text editor 
- Change `false` to `true` for the commands you want to enable.

_Note: The commands were enabled by default up until modpack version 0.4.11_

## Change command cooldowns

- Go to the folder `world/serverconfig`
    - `saves/worldname/serverconfig` for singleplayer
- Open `ftbessentials-server.toml` with a text editor
- Change the cooldowns to the values you want.

# Chunk Claiming/Loading

By default non-OP players are allowed to claim 100 chunks, and chunkload 5 chunks.

## Steps to change claim/chunkload limit
- Go to the folder `world/serverconfig/ftbranks`
    - `saves/worldname/serverconfig/ftbranks` for singleplayer
- Open `ranks.json` with a text editor 
- Change `"ftbchunks.max_claimed"` and `"ftbchunks.max_force_loaded"` to the values you want.

# Ranks

There are two roles by default, member and admin.
- All players are members
- All OPs are admins

## Steps to change ranks
- Go to the folder `world/serverconfig/ftbranks`
    - `saves/worldname/serverconfig/ftbranks` for singleplayer
- Open `ranks.json` with a text editor 
- Change the values you want.
    - Here's a [the documentation for FTB Ranks](https://help.ftb.team/help/en-gb/6-ftb-ranks/10-rank-format).
