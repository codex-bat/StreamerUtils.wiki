# Sound Alert Modes

When a streamer gets a new follower, StreamerUtils can play a sound.  
You decide **whose followers** trigger a sound for you.

## Available Modes

| Mode | Effect |
|------|--------|
| **None** | No follow sounds will play for you. |
| **Personal** | A sound plays **only when you** get a new follower. |
| **Global** | A sound plays for **any streamer’s** new followers (on the server). |
| **Both** | Sounds play for your **own** followers **and** for others’. |

---

## Commands

- `/su soundalert mode <mode>` – set your alert mode (use `none`, `personal`, `global`, or `both`)
- `/su soundalert status` – check your current mode
- `/su soundalert` (without arguments) – opens an interactive selection screen (in‑game)

---

## How It Works

* The mod connects to Twitch and listens for “follow” events.
* When your mode is `Personal` or `Both`, you hear a sound if **you** are the target streamer.
* When your mode is `Global` or `Both`, you hear a sound for **every** streamer’s follower notification.
* Sounds play only if you are online on the server and have the companion resource pack installed (or custom sound files defined by the server).

---

## Customising the Sound

Server owners can replace the follow alert sound files.  
See [[Custom-Icons]] for resource pack structure – the same pack can contain custom sounds under `assets/streamerutils/sounds/`.