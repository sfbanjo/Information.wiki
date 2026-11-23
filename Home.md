# Welcome to the Information Wiki!

**Information** is a lightweight **Paper / Purpur 26.3** plugin (Java 25) that displays comprehensive player statistics and account details for both **online** and **offline** players.

---

## Key Features

- **Online & Offline Lookup:** Inspect any player who has ever joined the server (cached in RAM for instant lookups and safely persisted in `plugins/Information/userdata/`).
- **Privacy & Granular Permissions:** Regular players with `information.self` can view their own stats while sensitive fields (`ip`, `previous-ip`, `status`, `op-status`, `banned-status`, `world`, `last-death`, `spawn-location`) stay hidden.
- **Previous IP Tracking:** Automatically records a player's previous IP address whenever they connect from a different IP (visible only to staff).
- **Optional PlaceholderAPI Integration:** Exposes 26 placeholders for scoreboards, TAB lists, chat, and holograms — and works seamlessly even without PlaceholderAPI installed.
- **Auto-Updating Config:** Automatically adds new keys from plugin updates to your `config.yml` without overwriting your custom messages or permissions.

---

## Documentation Pages

- **[[Commands and Permissions]]** — How `/playerinfo` and `/information reload` work, plus permission levels.
- **[[Configuration]]** — Customizing messages, color codes (`&`), permissions, and `self-hidden-fields`.
- **[[Placeholders]]** — Complete PlaceholderAPI reference and usage examples.

---

## Requirements

| Component | Requirement |
| :--- | :--- |
| Server Software | Paper or Purpur `26.3` |
| Java Version | Java `25` |
| Optional Dependency | PlaceholderAPI |