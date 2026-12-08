# Foundation Setup

One-time steps. Tick them off in [[START HERE]] as you go.

## 1. Fence n8n into the quarantine (do this first)
n8n should only be able to see `00 Quarantine`, nothing else in the vault. With Docker installed, run this in **Terminal** (set your own timezone and vault path):

```bash
docker rm -f n8n 2>/dev/null; docker run -d --name n8n --restart unless-stopped -p 5678:5678 \
  -e GENERIC_TIMEZONE="<Your/Timezone>" -e TZ="<Your/Timezone>" \
  -e N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true \
  -e N8N_RESTRICT_FILE_ACCESS_TO=/quarantine \
  -v n8n_data:/home/node/.n8n \
  -v "<PATH TO YOUR VAULT>/00 Quarantine":/quarantine \
  n8nio/n8n
```

Inside n8n, the quarantine folder is called `/quarantine`, and it's the only folder n8n can reach.

## 2. Import the workflows
1. Open `localhost:5678` in your browser.
2. **Create workflow** → **⋯** menu → **Import from File…**
3. Pick a file from `Setup/`:
   - `n8n - Substack to Quarantine.json`: every morning, reads the Substack feeds in the **Feeds** node, keeps posts from the last 10 days, skips anything already saved, and writes one note per post into `00 Quarantine/Articles/`.
   - `n8n - LinkedIn watchlist to Quarantine.json` (optional, **use at your own risk**: automated collection of LinkedIn posts may breach LinkedIn's User Agreement even for public posts. Saving posts by hand works fine and is the default): every two weeks, pulls recent **public** posts from the creators in the **Creators and dates** node through an Apify actor, and writes one note per post into `00 Quarantine/Saved Posts/`. Needs your own Apify token, added in n8n under *Credentials* as a Header Auth credential (`Authorization: Bearer <token>`). Never paste the token into the workflow itself.
4. **Save**, click **Execute workflow** to test, then flip **Active**.

**Add a Substack feed:** any Substack's feed is its address plus `/feed`.

## 3. Obsidian settings
- Templates plugin → point it at `Templates/`. Insert one with Cmd+P → "Templates: Insert template".
- New notes → `00 Inbox/Voice Notes/`, so Cmd+N is your capture button.
- Attachments → `Attachments/`.
- Keep **Restricted mode on** (Settings → Community plugins). Outside plugins are outside code.

## 4. Voice capture
1. In Obsidian, Cmd+N.
2. Title it with the date and a few words, e.g. `YYYY-MM-DD first user feedback`.
3. Dictate (any speech-to-text tool works) and ramble. The Interviewer tidies it up.

## 5. Backup with version history
- Put the vault in a **private** GitHub repo. Use a fine-grained token scoped to that one repo (Contents: read and write).
- Obsidian's built-in *File Recovery* is the short-term safety net: Cmd+P → "File recovery: Open local history".
- Commit weekly (see [[Weekly Rhythm]]). Keep `00 Quarantine/` out of the backup (it's in `.gitignore`).
- Claude never runs git in the vault. Only you do.
