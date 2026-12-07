<p align="center">
  <img src="images/icon.png" width="128" alt="ResPlus icon">
</p>

<h1 align="center">ResPlus</h1>

<p align="center">
  Land protection for Paper: claim with a wooden shovel, manage everything in a GUI, set flags and expand with in-game money.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Paper-1.21.11%2B-blue" alt="Paper 1.21.11+">
  <img src="https://img.shields.io/badge/Java-21%2B-orange" alt="Java 21+">
  <img src="https://img.shields.io/badge/license-All%20Rights%20Reserved-lightgrey" alt="License">
</p>

---

ResPlus gives your players simple, safe land claims. They select two corners with a **wooden shovel**, create a residence and manage it from a GUI: toggle protection flags, invite friends, expand or shrink the area and teleport home. Every residence protects the **full height** of the world.

## Download

- PaperMC: https://hangar.papermc.io/Cisso/ResPlus
- Discord: https://discord.com/invite/WMAPkNd6tk

## Features

**Claiming**
- Wooden shovel selection: right-click = corner 1, left-click = corner 2
- `/res create [name]` and `/res auto` (claim around you)
- Full-height protection, overlap detection, minimum size and maximum area
- `/res show` draws the borders with particles
- Optional enter and leave messages

**GUI**
- One menu for flags, trusted players, teleport, teleport point, expand, delete and extra residence slots
- Flags are clickable switches
- Players are added from a list of online players and removed with one click

**Flags**

| Flag | What it controls for guests | Default |
|---|---|---|
| `build` | Placing and breaking blocks, buckets, armor stands, item frames, vehicles | off |
| `interact` | Doors, buttons, levers, pressure plates | off |
| `container` | Chests, barrels, furnaces and other containers | off |
| `pvp` | Players fighting each other | off |
| `explosions` | Explosions damaging blocks | off |
| `fire_spread` | Fire spreading and burning blocks | off |
| `mob_spawn` | Natural spawning of hostile mobs | on |
| `entry` | Guests walking into the residence | on |
| `tp` | Guests teleporting in with `/res visit` | off |
| `mob_grief` | Hostile mobs changing blocks | off |

The owner and trusted players can always do everything.

**Economy (optional, through Vault)**
- Expand for a price per block, shrink and get part of the money back
- Buy extra residence slots with increasing prices
- Everything is free if you disable the economy or have no Vault

**Extra protection**
- Pistons, water, lava, hoppers and tree growth cannot cross into foreign residences
- Item frames, armor stands, boats and minecarts are protected

**Admin**
- Limits through permissions: number of residences and maximum area
- Storage: SQLite or MySQL, `/res migrate` copies SQLite data into MySQL
- Every message and GUI text is editable in `config.yml`

## Commands

Main command `/res`, aliases `/rez` and `/rplus`.

| Command | Description |
|---|---|
| `/res` or `/res menu` | Open the GUI |
| `/res wand` | Get the selection shovel |
| `/res create [name]` | Create from the selection |
| `/res auto [name]` | Create around you |
| `/res remove [name]` | Delete a residence |
| `/res info [name]` | Show details |
| `/res list` | List your residences |
| `/res tp [name]` | Teleport to your residence |
| `/res settp` | Set the teleport point |
| `/res trust [player]` | Allow a player to build |
| `/res untrust [player]` | Remove a player |
| `/res flag [flag] [true/false]` | Change a flag |
| `/res visit [player] [name]` | Visit an open residence |
| `/res show` | Show borders with particles |
| `/res reload` | Reload the configuration (admin) |
| `/res migrate` | Copy SQLite data to MySQL (admin) |

## Permissions

| Permission | Description | Default |
|---|---|---|
| `res.use` | Use `/res` commands | true |
| `res.create` | Create residences with the shovel | true |
| `res.limit.<number>` | Number of residences, for example `res.limit.3` | 1 from config |
| `res.maxarea.<number>` | Maximum area in blocks, for example `res.maxarea.10000` | 2500 from config |
| `res.bypass` | Ignore limits and protection | op |
| `res.admin` | Reload and migrate | op |

## Configuration

```yaml
limits:
  default-max-residences: 1
  default-max-area: 2500
  min-size: 3

economy:
  enabled: true
  price-per-block: 10.0
  slot-price: 5000.0
  slot-price-increase: 2500.0
  max-extra-slots: 5
  refund-percent: 50.0

storage:
  type: SQLITE   # SQLITE or MYSQL
```

## Requirements

- Paper **1.21.11** or newer (Spigot and Bukkit are not supported)
- Java 21 or newer
- Vault and an economy plugin are optional and only needed for the economy features

## Good to know

- Residences are rectangular and cover the full height. Sub-zones, renting and a market are not included.
- Do not run it together with another plugin that uses `/res`. Use the `/rplus` alias instead.

## Installation

1. Put the jar into your `plugins` folder (and Vault if you want the economy)
2. Restart the server
3. Edit `plugins/ResPlus/config.yml` and run `/res reload`

## Screenshots
<img width="340" height="145" alt="Snímka obrazovky 2026-12-03 231335" src="https://github.com/user-attachments/assets/fbfc6513-2c39-49dc-98d8-ce65cd13752a" />
<img width="661" height="242" alt="Snímka obrazovky 2026-12-03 231157" src="https://github.com/user-attachments/assets/31c4f47a-2c02-43aa-87a6-865c553eeb93" />
<!-- Upload your screenshots to the images folder and uncomment these lines:
![Residence GUI](images/gui.png)
![Flags](images/flags.png)
![Commands](images/commands.png)
-->

## Reporting bugs

Open an [issue](../../issues/new/choose) and fill in the template. Include your plugin version, Paper version and a console log (use https://mclo.gs).

## License

All rights reserved. This repository contains documentation and issue tracking only. See [LICENSE](LICENSE).
