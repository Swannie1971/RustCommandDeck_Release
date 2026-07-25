# Rust Command Deck

A desktop control panel for self-hosted **Rust** dedicated servers, for Windows.

Install and update your servers, watch the console live, manage players and plugins,
schedule restarts, run wipes with backups, and post server events to Discord — from one
window, without touching a command line.

> This repository hosts the **downloads only**. It is where the app checks for updates.

---

## Download

Grab **`RustCommandDeck.exe`** from the [latest release](../../releases/latest).

That single file is the whole application — there is no installer and nothing to unpack.
Put it wherever you like (`C:\Tools\RustCommandDeck\` is a reasonable home) and run it.

**Requirements**

- Windows 10 or 11, 64-bit
- No .NET install needed — the runtime is inside the exe
- Around 10 GB free per Rust server you plan to install (the app downloads the game
  server files for you)

### First run

Windows SmartScreen will likely warn you, because the exe is not code-signed. Choose
**More info → Run anyway**. If you would rather not, you can build it yourself from
source instead.

---

## Updating

The app checks this repository on launch. When a newer release exists it offers to
update, downloads it, replaces itself and restarts — no manual download, no reinstall.

Choose **Later** and it will simply ask again next time.

Your servers, settings, Discord configuration and backups are stored separately from the
exe, so updating never touches them.

---

## What it does

**Servers** — install and update Rust dedicated server files via SteamCMD, start and stop
with player warnings, and run several servers side by side.

**Console** — live server output with filtering, plus RCON commands and broadcasts.

**Players** — who is online, with country flags, health, ping and playtime. Kick, ban
(permanently or for a set time), mute, teleport and grant moderator, all from a
right-click. Keeps its own history of everyone it has seen, which Rust itself does not.

**Maps** — procedural worlds or custom `.map` files, with the RustEdit extension
installed for you so editor-placed monuments and loot actually appear.

**Plugins** — install and manage Oxide/uMod or Carbon plugins.

**Wipes** — preview exactly what will be deleted, take a backup first, then confirm.
Always manual, never scheduled.

**Schedules** — automatic restarts per server, with in-game countdown warnings.

**Discord** — post startup, online, stop, restart and wipe events to Discord channels via
webhooks, with your own message templates, colours and role pings.

Every screen has an in-app **Help** page covering setup, port conflicts, port forwarding
and troubleshooting.

---

## Where your data lives

```
%LOCALAPPDATA%\RustCommandDeck\
```

Server definitions, settings and Discord configuration live there — not beside the exe —
so updates and moves leave them intact. Your Rust server files stay wherever you chose to
install them and are never touched by an update.

To move to another PC, copy that folder across.

To remove the app completely, delete the exe and that folder. Deleting them does **not**
remove your Rust server installs; those are yours to delete separately.

---

## Ports

Each Rust server needs four ports, and two servers cannot share any of them:

| Port | Purpose |
|---|---|
| 28015 | Game — what players connect to |
| 28016 | RCON — how the app sends commands |
| 28017 | Query — server browser listings |
| 28018 | App — Rust+ companion app |

For a second server, add 100 to each (28115–28118) and so on. The app warns you before
you create a server whose ports clash with an existing one.

**Forward only what you need.** Players outside your network need the game and query
ports (and the app port for Rust+). **Do not forward the RCON port** — it is remote
control of your server, and exposing it to the internet is a genuine risk. The app talks
to RCON locally and does not need it forwarded.

---

## Reporting a problem

Open an issue with:

- the app version, from the pill in the top-left of the sidebar
- what you were doing
- anything relevant from the **Console** or **Logs** tab

The in-app Help page covers the common ones first — a server that will not start is
usually a stale server IP or a port already in use.

---

## Licence and status

Early software under active development. Expect rough edges, and take backups before a
wipe.

Not affiliated with Facepunch Studios. Rust is a trademark of Facepunch Studios.
