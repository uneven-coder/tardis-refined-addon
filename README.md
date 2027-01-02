# Pack Sync

Keeps a shared modpack the same for everyone, on players' games and on the server. I made it for a pack I play with
friends. Minecraft 1.20.1, Forge 47.

Get it from the [pack release](https://github.com/uneven-coder/tardis-refined-addon/releases/tag/pack): the newest
`packsync` jar goes in the `mods` folder. The [TARDIS addon](https://github.com/uneven-coder/tardis-refined-addon) from
0.8.0 on already brings it.

## What it does

- **Updates and adds mods.** It looks when the game starts and every ten minutes. The title screen shows the download and
  asks for a restart. A server does it in the background and uses the new mods from its next start.
- **Follows the server.** A Forge mod added to the pack's server reaches every player by itself, from the server, and goes
  again when the server drops it. Server tools such as LuckPerms, Chunky and TAB stay there: it finds out by itself which
  those are. `/packsync mods` shows it, and `/packsync players <mod> give`, `keep` or `auto` changes it.
- **Reloads on command.** An operator types `/packsync reload` on the server. Recipes, loot and quests reload live, and so
  do new mods that only add commands or react to events, like Chunky and TAB. For all others, a second server loads the
  new mods in the background while everyone keeps playing, and so does a second, hidden game for each player. Then they
  take over, and players are back on the server after a short break. If the new server fails to load, nothing changes.
  - This needs free memory for two: about 4.5 GB for a game, and for a server as much as it may use. Without it, the
    server restarts after a countdown, or the player's game reopens, which needs the Modrinth app; elsewhere they press
    Play. A server that restarts has to be started again by whatever runs it after an unexpected stop, as AMP can.
  - `/packsync restart` swaps or restarts in any case, and `/packsync cancel` calls it off.
- **Fixes two faults at the start.** Forge now and then forgets to tell a mod something while the game loads, which crashed
  ExtendedAE, and joining a server could hang at "Logging in".
- **Undoes bad updates.** If the game fails to start twice after an update, the new mods are switched off and the old ones
  come back.
- **Adds the server** to the multiplayer list.

## Good to know

- Installing this means trusting the pack and its server: both can put mods, which are programs, on your computer.
- Mods are downloaded from where their authors publish them (Modrinth or FTB) or from the pack's server, and are always
  checked. No one else's mod is uploaded here.
- To keep one of the pack's mods off, rename its jar so that it ends in `.jar.disabled`.
- It is set to one pack. It won't manage yours.

## Homeward

The pack's own mod for homes and teleports, in the same release. It runs on the server.

| Command | Does |
|---|---|
| `/sethome`, `/home`, `/delhome`, `/homes` | Homes, as many as the server allows |
| `/maphome`, `/sharehome` | Offers a home as a Xaero's Minimap waypoint, to you or to everyone |
| `/tardishome`, `/tardisstops` | Sends your TARDIS to a home, or adds your homes to its stops |
| `/teamhome`, `/setteamhome` | One home for your FTB team |
| `/tpa`, `/tpahere`, `/tpaccept`, `/tpdeny`, `/tpcancel`, `/tpauto` | Teleport requests |
| `/back`, `/spawn`, `/rtp` | Where you last were, the spawn, or somewhere random outside others' claims |
| `/warp`, `/warps` | Places set by the operators with `/setwarp` |

Permissions for LuckPerms are `homeward.home`, `homeward.teamhome`, `homeward.tpa`, `homeward.back`, `homeward.rtp`,
`homeward.spawn`, `homeward.warp`, `homeward.tardis`, `homeward.setwarp`, `homeward.bypass`, and `homeward.homes.max`
for how many homes someone may have.
