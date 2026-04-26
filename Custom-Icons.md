# Custom Icons & Resource Pack

StreamerUtils comes with a set of built‑in icons (Twitch, YouTube, Kick, etc.).  
Server owners and artists can add **new icons** by creating and distributing a custom resource pack.

---

## How Icons Work

* Icons are **font glyphs** inside a resource pack.
* The mod displays them using a special font (`streamerutils:icons`).
* Players can select an icon with `/su icon set <id>`.

---

## Adding Your Own Icons

1. **Create a resource pack** (a zip file with `pack.mcmeta`).
2. Inside `assets/streamerutils/textures/font/`, place your PNG icon file (e.g. `discord.png`).
3. Edit `assets/streamerutils/font/default.json` to map the character code to your image.  
   Example:
   ```json
   {
     "providers": [
       {
         "type": "bitmap",
         "file": "streamerutils:font/discord.png",
         "ascent": 8,
         "height": 8,
         "chars": ["\uE010"]
       }
     ]
   }
   ```
4. Choose a **unique Unicode private‑use character** (\uE000–\uF8FF).
5. In your mod config (server‑side), add the icon ID and its glyph character.
(This is currently done via code; a future update may allow JSON‑based custom icons.)
6. Distribute the resource pack to players, and tell them the new icon ID (e.g., discord).

---

## Built-in Icons reference

| ID | Glyph | Label |
| -- | ----- | ----- |
| `none` | (empty) | No Icon |
| `live` | "\uE000\uE001" | Live Icon, automatically assigned when using the `/su stream start` command. |
| `youtube` | "\uE008" | YouTube |
| `twitch` | "\uE009" | Twitch |
| `kick` | "\uE00A" | Kick |
| `heart` | "\uE002" | Heart |
| `crown` | "\uE003" | Crown |

---

# For more Detailed Pack Creation

Check the [official Minecraft wiki on resource packs](https://minecraft.wiki/w/Resource_pack) and the StreamerUtils source code for the exact font definition.