# PlaceholderAPI Reference

**Information** automatically registers its PlaceholderAPI expansion when **PlaceholderAPI** is installed and enabled on the server.
All placeholders read directly from the live player / RAM cache (zero disk lag).

> If a player has no recorded data yet, placeholders return `N/A`.

---

## Player & Account Placeholders

| Placeholder | Description | Example Output |
| :--- | :--- | :--- |
| `%information_status%` | Online status | `ONLINE` / `OFFLINE` |
| `%information_uuid%` | Player UUID | `550e8400-e29b-...` |
| `%information_ip%` | Current or last IP address | `192.168.1.10` |
| `%information_previous_ip%` | Previous IP address (`None` if unchanged) | `10.0.0.5` / `None` |
| `%information_op%` | Operator status | `Yes` / `No` |
| `%information_banned%` | Ban status | `Yes` / `No` |
| `%information_first_join%` | First join date (`dd/MM/yyyy HH:mm`) | `14/03/2026 18:45` |
| `%information_last_seen%` | `Now` if online, or last seen date | `Now` / `15/03/2026 21:10` |
| `%information_playtime%` | Total playtime | `2d 5h 18m` |

---

## World & Position Placeholders

| Placeholder | Description | Example Output |
| :--- | :--- | :--- |
| `%information_world%` | World name | `world` |
| `%information_dimension%` | World environment | `NORMAL`, `NETHER`, `THE_END` |
| `%information_x%` | X coordinate | `124` |
| `%information_y%` | Y coordinate | `64` |
| `%information_z%` | Z coordinate | `-310` |
| `%information_last_death%` | Last death coordinates | `world (X=10 Y=64 Z=-50)` / `None` |
| `%information_spawn%` | Respawn / bed / anchor location | `world (X=0 Y=70 Z=0)` / `Not set` |

---

## Gameplay & Combat Placeholders

| Placeholder | Description | Example Output |
| :--- | :--- | :--- |
| `%information_health%` | Current or last health (`0–20`) | `20` |
| `%information_food%` | Current or last hunger (`0–20`) | `18` |
| `%information_level%` | XP level | `12` |
| `%information_ping%` | Latency in ms (`N/A` if offline) | `24` |
| `%information_gamemode%` | Current or last gamemode | `SURVIVAL` |
| `%information_mob_kills%` | Total mob kills | `145` |
| `%information_deaths%` | Total deaths | `7` |
| `%information_pvp_wins%` | PvP kills against players | `12` |
| `%information_pvp_losses%` | PvP deaths caused by players | `3` |
| `%information_effects%` | Active potion effects | `speed 1, regeneration 2` / `None` |

---

## Testing Placeholders In-Game

With PlaceholderAPI installed, you can test any placeholder directly from chat or console:

```text
/papi parse me %information_playtime%
/papi parse me %information_pvp_wins%
```