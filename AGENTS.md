# Obsidian vault — rules for agents

This is the owner's second brain: projects, servers, deployed services, dev notes.
Path: `C:\Users\shayan\Documents\projects\obsidian`. Plain Markdown, opened in Obsidian.

## When to update the vault

Update it, without being asked, when you:
- deploy, move, restart-with-changes, or remove a service
- add, change or retire a server (IP, provider, OS, cost)
- change a domain, port or URL
- finish a milestone, release a version, or change a project's status/next step
- fix a non-trivial bug worth remembering (more than ~15 min, or a confusing error)

Also when the user says "update the vault", "log this", "add to obsidian", or similar.
Don't update it for routine edits, refactors, or work in progress.

## Layout

| Folder       | One note per                        | Key properties                                                                                                            |
| ------------ | ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `Projects/`  | project                             | `type: project`, `status` (idea / active / waiting / done / dropped), `next`, `due`, `repo`, `local`                      |
| `Servers/`   | server/VPS                          | `type: server`, `provider`, `ip`, `os`, `cost`, `renews`, `access`                                                        |
| `Services/`  | deployed thing (app, bot, DB, VPN…) | `type: service`, `server: "[[<Server note>]]"`, `status` (running / stopped / retired), `url`, `port`, `deployed`, `repo` |
| `Notes/`     | fix, how-to, command reference      | `type: note`, `tags`                                                                                                      |
| `Daily/`     | day (`YYYY-MM-DD.md`)               | todos for that day                                                                                                        |
| `Templates/` | —                                   | copy these when creating notes; replace `{{title}}` and `{{date}}`                                                        |

`Home.md` shows live tables built from these properties, so **properties must be correct**. A service only shows under a server if its `server` property links to that server's note by exact name.

Existing servers: Crawler VPS, Insight VPS, VPN VPS, Portal VPS, Roco VPS, Host1 (check `Servers/` for the current list).

## How to edit

- Read the note before changing it. Keep its existing structure.
- New service/server/project → copy the matching file from `Templates/`.
- Record changes as one line in the note's `## Log`: `- YYYY-MM-DD: <what changed>` (newest at the bottom).
- Update properties to the current truth (e.g. new `port`), and log the old value in the Log line.
- New fix → `Notes/<short problem name>.md` from `Templates/Fix.md`, with the exact error text.
- Link related notes with `[[Note name]]`. Service ↔ project links go in the body.
- Unknown values: leave the property empty. Never guess IPs, ports, costs or dates.

## Never

- Store secrets: passwords, API keys, tokens, private keys, `.env` contents, connection strings with credentials. Write *where* the secret lives (e.g. `access: password manager → Host1 root`).
- Delete or rename notes or folders. To retire something, set `status: retired` / `done` and log it.
- Edit `.obsidian/` (Obsidian's settings).
- Restructure the vault or add new folders/categories.

## Finish with a commit

The vault is a git repo. Commit only the files you changed:

```sh
git -C "C:/Users/shayan/Documents/projects/obsidian" add -- <files you changed>
git -C "C:/Users/shayan/Documents/projects/obsidian" commit -m "vault: <short summary>"
```

Don't push. Then tell the user in one line which vault notes you updated.
