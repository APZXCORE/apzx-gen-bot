# APZX GEN Bot

<div align="center">

![GitHub](https://img.shields.io/github/license/apzxcore/apzx-gen-bot?style=for-the-badge)
![GitHub repo size](https://img.shields.io/github/repo-size/apzxcore/apzx-gen-bot?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge)
![discord.py](https://img.shields.io/badge/discord.py-2.4%2B-7289DA?style=for-the-badge)

**Premium Discord Generator Bot — Developed by 4iuc**

[GitHub](https://github.com/apzxcore) · [Features](#features) · [Installation](#installation) · [Emoji Setup](#emoji-setup) · [Dashboard](#dashboard)

</div>

---

## Overview

APZX GEN Bot is a high-performance Discord generator bot with a sleek web dashboard, advanced stock management, automated vouching, and requirement-based role assignment. Built for production use with a modern, dark-themed UI.

## Features

| Feature | Description |
|---|---|
| **Multi-Tier Generation** | Free, Premium, and Booster tiers with separate cooldowns |
| **Service Management** | Create, delete, and add stock via Discord commands or web dashboard |
| **Automated Vouching** | Auto-bans users who fail to vouch within 5 minutes |
| **Requirement System** | Status text + invite count verification for free gen access |
| **Booster Detection** | Auto-assigns Booster Gen role on server boost |
| **Web Dashboard** | Full-featured admin panel with OAuth2 login, stock management, user management, and settings |
| **Logging System** | Professional in-channel logs for generations, stock updates, and role changes |
| **RESTOCK Pings** | Notify roles when new stock arrives |
| **Cooldown System** | Configurable per-tier generation cooldowns |
| **Ban Management** | Permanent and temporary bans with automatic expiration |
| **Vouch Tracking** | /vouch command to check your vouch status and remaining time |
| **Uptime Monitor** | /uptime command to see how long the bot has been running |

## Installation

### Prerequisites

- **Python 3.10+**
- A Discord Bot with the following intents enabled:
  - `Members`
  - `Message Content`
  - `Server Members`
  - `Presence`

### Step 1: Clone the Repository

```bash
git clone https://github.com/apzxcore/apzx-gen-bot.git
cd apzx-gen-bot
```

### Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 3: Configure Environment

Edit `.env`:

```
DISCORD_TOKEN=  # Your Bot Token Here
HOST_NAME=      # Optional: Custom host name shown in /stats
```

### Step 4: Configure config.py

Edit [config.py](config.py) with your server details:

```python
PREFIX = "-"                            # Bot command prefix
GUILD_ID = 123456789012345678           # Your Discord server ID
OWNER_IDS = [123456789012345678]        # Your Discord user ID
RESTOCK_ROLE_ID = 123456789012345678    # Role to ping on restock (optional)

# Dashboard OAuth2 (required for web panel)
DISCORD_CLIENT_ID = ""                  # Bot client ID
DISCORD_CLIENT_SECRET = ""              # Bot client secret
DASHBOARD_URL = "http://localhost:8080" # Dashboard URL
DASHBOARD_PORT = 8080                   # Dashboard port

# JWT Secret (generate a random one)
JWT_SECRET = "your_random_secret_here"

# Vouch System
VOUCH_BAN_DURATION = 172800             # 2 days in seconds
VOUCH_CHANNEL_ID = 123456789012345678   # Channel for vouch commands
```

### Step 5: Run the Bot

```bash
python main.py
```

---

## Emoji Setup

### Current Emoji Configuration

The bot uses custom animated/static emojis for its UI. These are defined in [utils/emojis.py](utils/emojis.py).

### How to Get Emoji IDs

1. Enable **Developer Mode**: Discord Settings → Advanced → Developer Mode
2. Right-click any emoji in Discord → **Copy ID**
3. Paste the ID into [utils/emojis.py](utils/emojis.py)

### How to Update Emojis

Edit [utils/emojis.py](utils/emojis.py) and replace the placeholder IDs:

```python
class emoji:
    success  = "<a:your_tickbox:123456789012345678>"   # Animated tick
    error    = "<:your_cross:123456789012345678>"       # Static cross
    warning  = "<:your_warning:123456789012345678>"     # Warning icon
    info     = "<:your_info:123456789012345678>"        # Info icon
    loading  = "<a:your_loading:123456789012345678>"   # Animated spinner

    back     = "<:your_back:123456789012345678>"
    next     = "<:your_next:123456789012345678>"
    plus     = "<:your_plus:123456789012345678>"
    trash    = "<:your_trash:123456789012345678>"
    gear     = "<a:your_settings:123456789012345678>"

    shield   = "<:your_shield:123456789012345678>"
    crown    = "<:your_crown:123456789012345678>"
    lock     = "<:your_lock:123456789012345678>"
    stats    = "<a:your_stats:123456789012345678>"
    refresh  = "<:your_refresh:123456789012345678>"

    free     = "<a:your_disk:123456789012345678>"
    booster  = "<:your_booster:123456789012345678>"
    premium  = "<a:your_diamond:123456789012345678>"
    gold     = "<a:your_gold:123456789012345678>"
    stock    = "<:your_stock:123456789012345678>"

    sparkle  = "<a:your_sparkles:123456789012345678>"
    dot      = "<a:your_dot:123456789012345678>"
    arrow    = "<:your_controller:123456789012345678>"
    link     = "<:your_links:123456789012345678>"
    online   = "<a:your_online:123456789012345678>"
    offline  = "<a:your_offline:123456789012345678>"

    apzx_icon  = "<a:apzx_icon:YOUR_APZX_ICON_EMOJI_ID>"  # APZX branding
    blue_crown = "<a:bluecrown:YOUR_BLUECROWN_EMOJI_ID>"
```

### Emoji Format Reference

| Format | Type | Example |
|---|---|---|
| `<:name:id>` | Static emoji | `<:myemoji:123456789>` |
| `<a:name:id>` | Animated emoji | `<a:myanim:123456789>` |

### Emoji Quick Reference

| Emoji Key | Usage | Visual |
|---|---|---|
| `success` | Confirmed actions | ✅ Green check |
| `error` | Errors & denials | ❌ Red cross |
| `warning` | Warnings | ⚠️ Yellow warning |
| `info` | Informational | ℹ️ Blue info |
| `loading` | Processing states | 🔄 Animated spinner |
| `crown` | Developer credits | 👑 Gold crown |
| `sparkle` | Highlights & headers | ✨ Animated sparkles |
| `stats` | Statistics & diagnostics | 📊 Animated chart |
| `stock` | Inventory management | 📦 Stock box |
| `shield` | Security & protection | 🛡️ Shield |
| `lock` | Bans & access denied | 🔒 Lock |
| `refresh` | Refresh actions | 🔄 Refresh icon |
| `gear` | Settings & config | ⚙️ Settings gear |
| `online` / `offline` | Status indicators | 🟢 / 🔴 |
| `free` / `premium` / `booster` | Tier indicators | 💾 / 💎 / 🚀 |
| `apzx_icon` | APZX branding | 🔵 APZX logo |

---

## Dashboard

### Setting Up the Dashboard

1. **Enable OAuth2 in Discord Developer Portal:**
   - Go to [Discord Developer Portal](https://discord.com/developers/applications)
   - Select your application → OAuth2
   - Add redirect URL: `http://localhost:8080/api/auth/callback`
   - Copy **Client ID** and **Client Secret** to [config.py](config.py)

2. **Start the Bot** — The dashboard starts automatically on the configured port

3. **Access the Dashboard:**
   - Open `http://localhost:8080` in your browser
   - Click **Login** and authenticate with Discord
   - Only `OWNER_IDS` can access the panel

### Dashboard Features

- **Dashboard Overview** — Live stock counts, user statistics
- **Inventory Management** — Create services, add stock, view raw credentials
- **User Management** — View and paginate Free Gen users
- **System Settings** — Configure bot status, activity, requirements, cooldowns, channel/role mappings

---

## Project Structure

```
APZX-GEN-Bot/
├── main.py                    # Bot entry point
├── config.py                  # Configuration
├── .env                       # Environment variables
├── requirements.txt           # Python dependencies
├── database/
│   └── db.py                  # SQLite database layer
├── utils/
│   ├── emojis.py              # Custom emoji definitions
│   ├── logger.py              # Event logging system
│   └── ui.py                  # Discord UI components
├── cogs/
│   ├── commands/
│   │   ├── general.py         # /ping, /stock, /stats, /uptime, /vouch, /cstatus
│   │   ├── generate.py        # /fgen, /pgen, /bgen
│   │   ├── create.py          # /createfgen/pgen/bgen
│   │   ├── delete.py          # /deletefgen/pgen/bgen
│   │   ├── admin_util.py      # /uploadstock, /addstock, /restock, /setcooldown
│   │   ├── mod.py             # /ban, /tempban, /unban
│   │   └── help.py            # /help
│   └── events/
│       ├── on_message.py      # Vouch system, mention responses
│       ├── requirements.py    # Status/invite requirement checks
│       └── on_member_update.py # Booster role assignment
├── api/
│   └── dashboard_server.py    # FastAPI web dashboard
├── dashboard/
│   ├── index.html             # Main dashboard UI
│   ├── login.html             # OAuth login page
│   ├── app.js                 # Dashboard JavaScript
│   └── style.css              # Dashboard styling
└── emojis/                    # Local emoji image assets
```

---

## Commands

### User Commands

| Command | Description |
|---|---|
| `/fgen <service>` | Generate from Free tier |
| `/bgen <service>` | Generate from Booster tier |
| `/pgen <service>` | Generate from Premium tier |
| `/stock` | View live stock inventory |
| `/stats` | View system statistics |
| `/ping` | Check bot latency |
| `/uptime` | Check bot uptime |
| `/vouch` | Check your vouch status & remaining time |
| `/cstatus` | Toggle Free Gen monitor (status/invite check) |
| `/help` | View command guide |

### Admin Commands (Requires Administrator)

| Command | Description |
|---|---|
| `/createfgen <name> <type>` | Create a Free tier service |
| `/createpgen <name> <type>` | Create a Premium tier service |
| `/createbgen <name> <type>` | Create a Booster tier service |
| `/deletefgen` | Delete a Free tier service |
| `/deletepgen` | Delete a Premium tier service |
| `/deletebgen` | Delete a Booster tier service |
| `/uploadstock <tier> <service> <file>` | Bulk upload accounts from .txt file |
| `/addstock <tier> <service> <items>` | Add stock directly via inline text |
| `/restock <tier> <service>` | Announce restock with role ping |
| `/setcooldown <tier> <seconds>` | Set generation cooldown |
| `/ban <user> <reason>` | Permanently ban a user |
| `/tempban <user> <seconds> <reason>` | Temporarily ban a user |
| `/unban <user>` | Unban a user (Owner only) |

---

## Configuration Reference

### Discord Server Setup

After launching the bot for the first time, configure channels and roles through the **Web Dashboard** or set them via the database:

| Setting Key | Description |
|---|---|
| `fgen_channel_id` | Channel for `/fgen` commands |
| `fgen_role_id` | Role for Free Gen access |
| `pgen_channel_id` | Channel for `/pgen` commands |
| `pgen_role_id` | Role for Premium Gen access |
| `bgen_channel_id` | Channel for `/bgen` commands |
| `bgen_role_id` | Role for Booster Gen access |
| `vouch_channel_id` | Channel for vouch commands |
| `logs_channel_id` | Channel for bot logs |
| `restock_channel_id` | Channel for restock announcements |
| `restock_role_id` | Role to ping on restock |

### Tier Cooldowns (in minutes)

| Tier | Default Cooldown |
|---|---|
| Free | 60 minutes |
| Premium | 30 minutes |
| Booster | 30 minutes |

### Bot Activity Settings

| Setting Key | Values |
|---|---|
| `bot_status` | `online`, `idle`, `dnd` |
| `bot_activity_type` | `watching`, `playing`, `listening`, `competing` |
| `bot_activity_text` | Any text string |

---

## License

This project is developed by **4iuc** and hosted at [github.com/apzxcore](https://github.com/apzxcore).

---

<div align="center">

**APZX GEN Bot** — Developed by **4iuc** · [github.com/apzxcore](https://github.com/apzxcore)

</div>
