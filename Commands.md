# Commands

All commands start with `/su`.  
Click any command to suggest it in chat (when viewing in‑game help).

---

## Player Commands (everyone)

| Command | Description |
|---------|-------------|
| `/su` | Show your current settings (icon, color, stream status, alert mode, prefix) |
| `/su icon list` | List all available icons with a preview |
| `/su icon set <icon>` | Set your chat icon (`none`, `youtube`, `twitch`, `kick`, `heart`, `crown`) |
| `/su icon tinytakeover` | Toggle between separate and shared chat icons |
| `/su icon chaticons <true/false>` | Enable/disable chat icon font mode directly |
| `/su color list` | List all available colour names |
| `/su color <color>` | Set your name colour (Minecraft colour name or hex `#RRGGBB`) |
| `/su emoji list` | List all available emojis |
| `/su stream start/stop` | Toggle your “Live” status (changes nameplate & enables Twitch alerts) |
| `/su stream info` | Show stream statistics (your own or the active streamer) |
| `/su soundalert mode <mode>` | Choose who triggers follow sounds (see [[Sound-Alerts]]) |
| `/su soundalert status` | Show your current sound alert mode |
| `/su prefix` | Toggle between short (`[SU]`) and full (`[StreamerUtils]`) prefix |
| `/su welcome on/off` | Enable/disable the welcome message |
| `/su reset [icon\|color\|stream\|follow\|all]` | Reset a specific cosmetic setting or all of them |
| `/su twitch setup ...` | Full Twitch setup (see [[Twitch-Setup]]) |
| `/su twitch help` | Show all Twitch subcommands |
| `/su help` | Show the main help page |

---

## Twitch Subcommands (`/su twitch ...`)

| Command | Description |
|---------|-------------|
| `/su twitch setup <channel> <bot> <oauth> <client_id>` | Complete initial Twitch configuration |
| `/su twitch set channel <value>` | Change the channel name |
| `/su twitch set bot_username <value>` | Change the bot account username |
| `/su twitch set oauth <value>` | Set the OAuth token (paste from Twitch) |
| `/su twitch set client_id <value>` | Set the Twitch client ID |
| `/su twitch status` | View your current Twitch configuration |
| `/su twitch reset` | Remove your personal Twitch config |

---

## Operator‑Only Commands

| Command | Description |
|---------|-------------|
| `/su bracket set <left> [right]` | Change the global chat brackets (e.g. `[Player]` → `{Player}`) |
| `/su bracket reset` | Reset global brackets to default `[` and `]` |

---

## Sound Alert Modes (when you run `/su soundalert`)

| Mode | Description |
|------|-------------|
| **None** | No follow sounds at all |
| **Personal** | Only play sounds when **you** get a follower |
| **Global** | Play sounds for **any** streamer’s followers |
| **Both** | Play sounds for your own and others’ followers |