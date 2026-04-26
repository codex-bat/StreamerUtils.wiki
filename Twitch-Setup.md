# Twitch Integration Setup

Connecting StreamerUtils to your Twitch account requires four pieces of information:

1. **Channel name** – your Twitch username (e.g. `codex_bat`)
2. **Bot username** – a separate Twitch account that reads chat (can be the same as your channel, but a dedicated bot is safer)
3. **OAuth token** – an access token for the bot account
4. **Client ID** – a Twitch application Client ID

---

## Step‑by‑Step

### 1. Create a Twitch Application (Client ID)

* Go to [Twitch Developer Console](https://dev.twitch.tv/console/apps)
* Click **Register Your Application**
* Name it anything (e.g. “StreamerUtils”)
* Set **OAuth Redirect URL** to `http://localhost` (just a placeholder)
* Choose a Category (e.g. “Chat Bot”)
* Click **Create**
* Copy the **Client ID** – you will need it later

### 2. Generate an OAuth Token

Use the official Twitch Chat OAuth Password Generator:  
[https://twitchapps.com/tmi/](https://twitchapps.com/tmi/)

* Log in with your **bot** account (not your main streamer account unless they are the same)
* Authorise
* Copy the token (it starts with `oauth:` – **keep it secret!**)

### 3. Set Up In‑Game

Run **one** command to store all credentials:

`/su twitch setup <channel> <bot_username> <oauth_token> <client_id>`

Example:

`/su twitch setup codex_bat codexbot oauth:abcdef123456 1234567890abcdef`

If you ever need to update a single value, use:

```
/su twitch set channel ...
/su twitch set bot_username ...
/su twitch set oauth ...
/su twitch set client_id ...
```

Check your current config with `/su twitch status`.

---

## ⚠️ Important

* Never share your OAuth token. Treat it like a password.
* If you reset your config with `/su twitch reset`, the credentials are deleted from the server.
* The bot account must have a **verified email** and be able to join chat (often requires to be a moderator too).
* The mod only listens for `!highlight` and `!firework` (and similar) commands in your chat – no other messages are processed.

---

## Need Help?

Join our [Discord](https://codexbat.dev/discord) or open a [GitHub issue](https://github.com/codex-bat/StreamerUtils/issues).