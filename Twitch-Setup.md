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

## Alternatively...

* You can actually just go to [Twitch](https://www.twitch.tv/) directly
* Create a normal account like you'd do any other day
* And use that account's credentials to login at the next step

**Do note** that with this setup, *from my experience*:

* You have to do `/mod {bot_account_name}` in your Twitch chat
* And in the next step, when generating the token, you'll have to enable the following permissions:

| Permission | Description |
|------------|-------------|
| chat:read | View live Stream Chat and Rooms messages |
| chat:edit | Send live Stream Chat and Rooms messages |
| moderator:read:followers | Read the list of followers in channels where you are a moderator. |

### 2. Generate an OAuth Token

Use this token generator made by [swiftypiffy](https://x.com/swiftyspiffy):  
[https://twitchtokengenerator.com/](https://twitchtokengenerator.com/) - it's what I used as well.

* Log in with your **bot** account (not your main streamer account unless they are the same)
* Authorise
* Copy the token (it starts with `oauth:` – **keep it secret!**)
* And if you didn't use the [developer portal](https://dev.twitch.tv/console/apps) in the previous step, [the site](https://twitchtokengenerator.com/) helpfully shows it to you, so just copy the `Client ID` from there.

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