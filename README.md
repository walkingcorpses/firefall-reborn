<p align="center">
  <img src="images/banner.png" alt="Firefall Reborn" width="100%">
</p>

<h3 align="center">Firefall is back. Play it alone, or with your Steam friends.</h3>

<p align="center">
  <img alt="status" src="https://img.shields.io/badge/status-in%20development-2FC8FF?style=for-the-badge">
  <img alt="release" src="https://img.shields.io/badge/release-date%20TBA-1E90FF?style=for-the-badge">
  <img alt="platform" src="https://img.shields.io/badge/platform-Windows%20%2B%20Steam-0b1d33?style=for-the-badge">
</p>

---

**Firefall Reborn** is a fan-made revival of *Firefall*, the free-to-play open-world shooter by Red 5 Studios whose servers
shut down in 2017. It plugs into your own Steam copy of the game, edits the game files directly (no overlays), and runs the
whole world on your PC, so the game starts again and keeps working.

> **Release date: TBA.** Nothing is available to download yet. This page follows the build as it happens.

## What you will get

- **One click to play.** Press Play in Steam. The game starts its own local server in the background and shuts it down when you quit.
- **Single Player.** The whole game scaled so one person can beat it. No PvP.
- **Host a World / Join a Friend.** Invite Steam friends and play together, with no router setup. Multiplayer is harder and has PvP.
- **Everything Firefall had, rebuilt:** the campaign, hundreds of missions and world events, the original creatures, bosses and NPCs,
  operations, raids and dungeons, crafting, thumpers, vehicles, battleframes and abilities.
- **Achievements are back.** All of the game's achievements (the 117 Steam ones included) in the in-game Atlas Records panel, with the game's own unlock banner, each paying its Atlas Points in Red Beans. Steam itself only accepts unlocks from Red 5's servers, so they are not synced to Steam.
- **A free in-game currency.** The old premium store comes back, paid for with Red Beans you **earn by playing**. No real money, ever.
- **One installer.** It finds your Firefall folder, installs everything and keeps itself updated.
- **A modern look (later).** Upscaled textures, a refreshed UI and modern render settings, so it looks like it was made today.

## Latest from the build

<!--SHOTS-->
<p align="center">
  <a href="images/progress/2026-12-08_025909_1.jpg"><img src="images/progress/2026-12-08_025909_1.jpg" width="49%" alt="Character select paint and a sharper first start"></a>
  <a href="images/progress/2026-12-08_023532_1.jpg"><img src="images/progress/2026-12-08_023532_1.jpg" width="49%" alt="The world map is back"></a>
  <a href="images/progress/2026-12-08_010717_1.jpg"><img src="images/progress/2026-12-08_010717_1.jpg" width="49%" alt="Battleframes get their paint back"></a>
  <a href="images/progress/2026-12-07_235749_4.jpg"><img src="images/progress/2026-12-07_235749_4.jpg" width="49%" alt="Town terminals light up: holograms and screens are back"></a>
</p>

**Character select paint and a sharper first start** - *2026-12-08 02:59 (UTC+0)*

Two fixes around starting the game, and one correction.

Character select shows your battleframe in its real colours. The frame on the pedestal was drawn plain white for every character. It now wears the default paint of the frame you have equipped, taken from the game's own data: a Firecat stands there in red and cream, a starter frame in white and grey with its orange glow.

Sharper picture on first start. The 2016 game does not know today's graphics cards, so on a fresh install it fell back to Medium quality with low shadows, no ambient occlusion and no anti-aliasing, which made everything look flat. The launcher now writes High settings the first time you start the game. If you already have your own video settings, they are left alone.

Correction to an earlier post: I wrote that the Starter Packs advert screen works at all the kiosks in Copacabana. It has been seen working at three of the four. The fourth has not been checked yet.

---

**The world map is back** - *2026-12-08 02:35 (UTC+0)*

The world map works again. Open it and you now see the land, the roads and the rivers under the markers, with the region name on top. Before, the flat map was black unless you zoomed all the way out to the globe.

Cause: the game only draws the parts of the map your character has unlocked, and our server never told the game about any unlocked region, so every region was faded out to black. The server now sends the regions as unlocked.

One difference from the original game: there the map was revealed region by region as you explored. For now everyone sees the whole map from the start. Discovery by exploring is not built yet.

---

**Battleframes get their paint back** - *2026-12-08 01:07 (UTC+0)*

Battleframes were being drawn without any paint. The server never told the game which colours a player's frame wears, so every player frame showed plain white armour, whatever frame it was.

What changed:
- Every player battleframe now gets its own default paint from the game's data, the same way NPC frames already did. Example from testing: the frame in the screenshot was plain white before and is now its proper red and cream.
- Things a player builds wear the owner's colours. The Engineer's Heavy Turret was drawn solid yellow; it now takes the paint of the frame that placed it. The colour layout comes from a 2016 recording of the live game (a Heavy Turret next to its owner's frame).
- Checked while here: the remaining 46 kinds of world fixtures that got their screens, holograms and lights back yesterday. All of them draw.

Not covered yet: paint you pick yourself is not saved, so each frame shows its default colours for now. Only one frame and one turret were checked in game. The Codex stand still shows no screen.

Next: the rest of the texture check (other frames, vehicles, loot, other zones).

Release is still TBA, nothing to download yet.

---

**Town terminals light up: holograms and screens are back** - *2026-12-07 23:57 (UTC+0)*

Town terminals and stations now show their holograms and lights, like on the live servers.

What changed: until now every terminal in town stood there dark. The original server kept a set of status effects on each of them (power on, the floating hologram icon, glowing lines, idle animation) and the game client draws those by itself once the server sends them. Our server sent none. Now it sends the same effects the live server did, taken from the 2016 gameplay recording: 56 kinds of objects.

Checked in game: Battleframe Garage (wrench hologram), Battleframe Station, Marketplace Terminal, Molecular Printer, Army Terminal, New You, LGV Rental Terminal and Accord Terminal all light up. Glider Pads still launch you once per step, as before.

Also checked: the Starter Packs kiosks. Their advert screen (Red Bean Packs) works at all the real kiosks in Copacabana; it is part of the map itself. Nothing to fix there.

Not covered yet: objects that were not in the 2016 recording get no effects (we do not invent them). Effects that only ran for a few seconds in the recording (a Teleportal in use) are left out on purpose. The Codex stand still draws nothing. Ore deposits, bandit camp barricades and pickups got their recorded effects too but have not been looked at one by one yet.

Next: the rest of the texture check (parked vehicles near the Accord building, HD texture pack compared with the original files).
<!--/SHOTS-->

Newer screenshots are added here as the project moves along; the full history is in [CHANGELOG.md](CHANGELOG.md).

## Screenshots

<p align="center">
  <img src="images/splash.png" width="49%" alt="Startup screen">
  <img src="images/menu.png" width="49%" alt="Start menu">
</p>
<p align="center">
  <img src="images/characters.png" width="49%" alt="Character select">
  <img src="images/world.png" width="49%" alt="In the world, Coral Forest">
</p>
<sub>Work in progress, running the real game against the local server.</sub>

## Progress

<!--PROGRESS-->
**Overall: `█████████░░░░░░░░░░░` 43%** (49 of 145 roadmap items done) - last update 2026-12-08 02:59 (UTC+0)

| Phase | Progress | Done |
|---|---|---|
| Phase 0 - Make it run (DONE) | `████████████` 100% | 7/7 |
| Phase 1 - Launcher and install (DONE) | `████████████` 100% | 10/10 |
| Phase 2 - Steam: achievements, friends, invites | `███████████░` 92% | 10/12 |
| Phase 3 - The game itself (server side, from the game's own data) | `██████░░░░░░` 48% | 9/42 |
| Phase 4 - Single player vs multiplayer | `█░░░░░░░░░░░` 7% | 0/7 |
| Phase 5 - Polish and what the deep search found missing | `████░░░░░░░░` 33% | 3/12 |
| Phase 6 - Modernisation: make it look and feel like it was made today | `░░░░░░░░░░░░` 0% | 0/33 |
| Phase 7 - Our own server (replace PIN) - decided 2026-10-20 (DONE) | `████████████` 100% | 10/10 |
| Phase 8 - Dedicated servers and a server browser (owner 2026-10-29) | `░░░░░░░░░░░░` 0% | 0/12 |
<!--/PROGRESS-->

The full plan, with every system listed, is in **[ROADMAP.md](ROADMAP.md)**. Each time something on it is finished it is ticked
off with the date and time, logged in **[CHANGELOG.md](CHANGELOG.md)** and announced on **[Discord](https://discord.gg/xNs7GknyBD)**.

## How it works (short version)

Firefall's servers are gone, but the game client and all its data are still on your disk. Reborn runs the server pieces locally:
a small database, a login/character server and a game server speaking the original network protocol. A launcher replaces the
game's start file so Steam starts everything in order. A few bytes in the game executable and some of the game's UI and text files
are patched, with a backup of every original, so the menu, branding and server address are ours.

## What you need

- Windows 10 or 11
- **Your own copy of Firefall on Steam** (it is still in your library if you owned it). Reborn does not include or distribute any
  game files.
- A PC that could run Firefall in 2014 (it is a 32-bit game)

## FAQ

**Is it playable now?** You can log in, make a character and walk around the world. Combat, enemies, missions and the rest are being
rebuilt step by step, in the order on the roadmap.

**Will it be free?** Yes.

**Will there be a download?** Yes, as a single installer, on this repository's Releases page. The date is not set (TBA) and nothing
is published until it is ready.

**Is it legal?** It is an unofficial fan project, not affiliated with or endorsed by Red 5 Studios or anyone who owns Firefall.
It contains none of the game's files and needs your own copy. Firefall and all related names and art belong to their owners.

**Why Steam?** Friends join through Steam, and achievements are unlocked through your Steam account.

## Built on the shoulders of

The community work that made a revival possible, with thanks:
**[The Melding Wars](https://github.com/themeldingwars)** (protocol research and server emulation: PIN, RIN.WebAPI, AeroMessages,
FauFau, SDBrowser) and everyone who documented the game's formats and network protocol. Special thanks to **DarkCisum**
for the full-detail texture levels (static.vtex0-2) the Steam install is missing.

## Follow along

- Roadmap: [ROADMAP.md](ROADMAP.md)
- Progress log: [CHANGELOG.md](CHANGELOG.md)
- **Discord: [discord.gg/xNs7GknyBD](https://discord.gg/xNs7GknyBD)** - updates, screenshots and gameplay videos as they happen, general chat and bug reports

<p align="center"><sub>Firefall Reborn is a fan project. Release date: TBA.</sub></p>
