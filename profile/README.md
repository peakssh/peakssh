# PeakPlayCore

**PeakPlayCore** is a comprehensive, self-sufficient Minecraft server core designed to serve as the solid foundation for any modern survival, hardcore, or guild-based server.

Unlike traditional setups that require dozens of disparate plugins to function, **PeakPlayCore** integrates essential gameplay systems—guilds, combat, economy, administration, and teleportation—into a single, optimized package. This ensures better performance, tighter integration between features, and a cohesive player experience.

## 🚀 Key Features

### ⚔️ Advanced Guild System
A fully custom-built guild engine designed for competitive play.
- **Management:** Create, disband, invite, kick, and manage permissions. (`/gildia`)
- **Territory:** Claim land, set guild homes, and enlarge territory size.
- **Warfare:** TnT explosion tracking and regeneration.
- **Repair System:** Repair guild damage using emeralds with a visual regeneration animation (`/gildia napraw`).
- **Dynmap/Web Integration:** APIs for displaying guild lands (depends on configuration).

### 💀 Combat & Lives
Hardcore and fair-play mechanics built-in.
- **Anti-Log:** Combat tagging system that penalizes players for logging out during fights.
- **Knockout System:** Players can be "knocked out" before death, adding a strategic layer to team fights.
- **Ranked Duels:** 1v1 capability (`/duel`).
- **Lives System:** Hardcore mode support where players consume lives on death (`/zycia`, `/setlives`).
- **Restrictions:** Configurable nerfs for Elytra and Netherite armor.

### 💰 Economy & Trading
- **Secure Trading:** GUI-based safe trading system (`/wymiana`).
- **Player Shops:** Players can create their own chest shops (`/stworzsklep`).
- **Drop System:** Custom block drops with a configuration GUI (`/drop`).
- **Case Opening:** CS:GO-style case opening system (`/case`).

### 🌍 Teleportation & World
- **RTP:** Random Teleport for solo players and groups (`/rtp`, `/grouprtp`).
- **TPA:** Request-based teleportation system.
- **Essential Warps:** `/spawn`, `/ustawwarp`, `/warp`.
- **Vehicles:** Custom vehicle management (`/pojazdy`).

### 🛡️ Administration & Moderation
Robust tools to keep your server safe and clean.
- **Punishments:** Native Ban, Mute, and Unban systems.
- **Player Checking:** Tools for verifying suspicious players (`/sprawdz`).
- **Chat Control:** Clear, lock, and manage chat delay (`/chat`).
- **Vanish:** Silent administrative mode (`/v`).
- **Backups:** Critical data backup manager.
- **Reports:** Player reporting system (`/report`, `/zgloszenia`).
- **Custom Whitelist:** SQL-based whitelist synchronization.

### 🔧 Utilities & Integration
- **Holograms:** "Flying Text" support (`/flyingtext`).
- **Discord:** Integration commands for linking accounts.
- **API:** HTTP API for external websites and services (e.g., leaderboards).
- **TAB List:** Custom, conflict-free TAB formatting.

## 📥 Installation

1.  Stop your Minecraft server.
2.  Place `peakplaycore.jar` into your server's `plugins` folder.
3.  Start the server to generate default configuration files.
4.  Configure `config.yml` and `database.yml` (if applicable) to match your environment.
5.  Restart the server.

> **Note:** PeakPlayCore is designed to run on Paper/Purpur implementations of Minecraft 1.16+.

## 📖 Commands

### Player Commands
| Command | Description |
| :--- | :--- |
| `/gildia` | Main command for guild management. |
| `/spawn` | Teleport to spawn. |
| `/tpa <player>` | Request teleport to a player. |
| `/rtp` | Random teleport. |
| `/drop` | Open drop menu. |
| `/case` | Open case menu. |
| `/wymiana <player>` | Start a trade. |
| `/helpop <message>` | Message online staff. |
| `/report <player> <reason>` | Report a player. |

### Guild Subcommands
| Subcommand | Description |
| :--- | :--- |
| `stworz <tag> <name>` | Create a new guild. |
| `dom` | Teleport to guild home. |
| `info [tag]` | View guild information. |
| `napraw` | Repair guild territory damage. |
| `powieksz` | Enlarge guild territory. |
| `zapros <player>` | Invite a player. |
| `wyrzuc <player>` | Kick a player. |

### Staff Commands
| Command | Description |
| :--- | :--- |
| `/gm <mode>` | Change gamemode. |
| `/v` | Toggle vanish. |
| `/sprawdz <player>` | Start a cheater check. |
| `/ban <player> [reason]` | Ban a player. |
| `/mute <player> [time]` | Mute a player. |
| `/chat <clear/lock/on>` | Manage chat status. |
| `/flyingtext` | Manage holograms. |
| `/whitelist` | Manage custom whitelist. |

## ⚙️ Configuration

The plugin generates a `config.yml` file where you can customize:
*   Database connections (MySQL/SQLite).
*   Gameplay options (e.g., enable/disable hardcore lives).
*   Chat messaging and formatting.
*   Guild settings (costs, sizes, limits).
*   API endpoints.

## 🤖 Development

This plugin has been 70% **vibe coded** using **Google Antigravity**. Nevertheless, it took over **60 hours** to complete due to the complexity and extensive feature set.

---

<div align="center">

**Made with ❤️**

</div>
