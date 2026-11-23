# Commands and Permissions

## Commands

| Command | Aliases | Description | Permission |
| :--- | :--- | :--- | :--- |
| `/playerinfo` | `/pinfo` | Displays your own player profile | `information.self` (or `information.playerinfo`) |
| `/playerinfo <player>` | `/pinfo <player>` | Displays another online or offline player's profile | `information.playerinfo` |
| `/information reload` | `/info reload` | Reloads `config.yml` without restarting the server | `information.admin` |

> **Note:** From the server console, `/playerinfo <player>` requires the `<player>` argument.

---

## Permissions

| Permission | Description | Who Sees What |
| :--- | :--- | :--- |
| `information.self` | Allows running `/playerinfo` on yourself only | Hides sensitive fields listed in `settings.self-hidden-fields` (e.g. IP, Previous IP, OP/Ban status, World, Last Death, Spawn) |
| `information.playerinfo` | Allows running `/playerinfo` on any online or offline player | Sees **all** fields, including IP, Previous IP, and your own full profile |
| `information.admin` | Allows running `/information reload` | Admin / staff |

---

## Smart Tab-Completion

- Players with **only** `information.self` only see their own username in `/playerinfo` tab-completion.
- Staff with `information.playerinfo` (or OP) get tab-completion for **all online players and previously recorded offline players**.

> All three permission nodes can be customized in `config.yml` under `settings`.