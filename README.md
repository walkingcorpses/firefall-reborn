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
  <a href="images/progress/2026-12-18_162725_1.jpg"><img src="images/progress/2026-12-18_162725_1.jpg" width="49%" alt="SIN uplink towers stand at their outposts again"></a>
  <a href="images/progress/2026-12-18_155139_1.jpg"><img src="images/progress/2026-12-18_155139_1.jpg" width="49%" alt="Launcher port fix, frame levels at login, Codex check"></a>
  <a href="images/progress/2026-12-08_095559_1.jpg"><img src="images/progress/2026-12-08_095559_1.jpg" width="49%" alt="All 158 weapon models checked, fast travel follow-up"></a>
  <a href="images/progress/2026-12-08_080205_1.jpg"><img src="images/progress/2026-12-08_080205_1.jpg" width="49%" alt="World map fast travel to outposts"></a>
</p>

**SIN uplink towers stand at their outposts again** - *2026-12-18 16:27 (UTC+0)*

The SIN uplink towers now stand at their outposts all the time, as in the original.

Before, the uplink tower of Broken Shores, Northern Shores and Nutretic Processing only appeared when the Chosen attacked, so those outposts stood empty the rest of the time. Now each tower stands there from the start, facing the way it did in the 2016 recording and with its original lights and screens (the siege towers had neither).

How it plays: when the Chosen attack, they go for the tower that is already there. Hold it and it stays. If it falls it is gone; use the homing beacon and defend it to reclaim the outpost, and a new tower stands there again. If nobody reclaims it, the outpost has no tower until the next attack.

Tested in game at Broken Shores: two attacks held (the same tower both times), one where the tower fell and the outpost was reclaimed (new tower, used again by the next attack), and a picture with and without the tower (left: standing, right: destroyed). An attack at Northern Shores also used its standing tower. Nutretic Processing was not looked at in game.

Also checked: the Codex datapads from the last update. The only achievement that counts codices is 'Codex Collector: Homecoming' (4 codices inside the Homecoming mission), and the 2016 game has no codex screen, so the open-world datapads did nothing you could see back then either.

Release date still TBA; nothing to download yet.

---

**Launcher port fix, frame levels at login, Codex check** - *2026-12-18 15:51 (UTC+0)*

Three fixes and one check.

1. The launcher no longer gets stuck when another program uses port 5000. Some programs (on this PC it was Salad) answer on port 5000, the port Firefall Reborn's local web server uses. The launcher took that program for its own server and stopped with 'could not create your account (404)'. Now it checks who answers; if it is not ours, it moves its web server to the next free port (5001 in the test) and tells the game to use that. Tested with the real game: account ready, world entered. Not covered yet: playing with a friend over Steam when host and guest end up on different ports.

2. Every battleframe's level and XP now reach the game at login. Before, the game only learned them after the first kill, so the Dashboard's battleframe list was empty and a script error showed on every start. Now all five starter frames (and the frame you wear) are sent at login and after every XP award, the same way the original 2016 server did (it always sent the full list). In 4 test starts the old error showed once: a timing issue inside the game client remains. A second line, 'elitelevels cache', still shows in the log; it only matters at max level and the original server never listed starter frames there either.

3. Codex datapads: an earlier check said Codex objects (13 of them around New Eden) draw nothing. That was wrong: they are small datapads lying flat on the ground and draw fine, with their yellow/blue glow (picture). What reading one does is not checked yet.

4. Two other log errors looked at: one is in Red 5's own PvP end-of-match screen (not used here), and six missing particle textures are missing from Red 5's own game files too. Nothing of ours.

Release date still TBA; nothing to download yet.

---

**All 158 weapon models checked, fast travel follow-up** - *2026-12-08 09:55 (UTC+0)*

Two checks and one small fix. First, weapons: every distinct weapon model in the game data, 158 of them (player weapons, NPC weapons and carried objects such as bomb parts and crates), was put in the hands of an Accord Soldier and photographed in daylight. All 158 draw a textured model; none is white or missing. The screenshot is one sheet of 20 from that run. This is a rough check: the weapon is small in the picture, it is held by an NPC and seen in third person only, so a fine paint error would not show. Second, fast travel follow-up: the arrival spot was looked at for all 12 outposts that have a price, and each one puts you in the open at the outpost. The map menu's own rules were run too: it offers Teleport for Copacabana and Broken Shores, not for a watchtower, and after Broken Shores fell to the Chosen it hid the option and the server did not move the player. The map's resource scan mode also works: each outpost shows 'Resources Detected' with Crystite. The fix: the world map was only revealed on foot; driving into an area now reveals it as well. That fix is one line that calls the tested walking code, but it has not been driven yet: the test rig cannot hold a key down. Still to do by hand: that drive, clicking Teleport on the map with the mouse, and a second player at someone else's thumper.

---

**World map fast travel to outposts** - *2026-12-08 08:02 (UTC+0)*

Fast travel from the world map works again, as in the original. Open the map, right-click an outpost, pick Teleport and confirm: the outpost's price is taken from your Credits and you arrive there. The menu and the confirm step are the game's own; what was missing was the server's answer, so until now the choice did nothing. Prices are the ones recorded from the live game in November 2016: 50 Credits for Copacabana, up to 75 for the far outposts. Watchtowers have no price and cannot be travelled to, as before. An outpost held by the Chosen refuses. Tested: the client's own teleport request to Broken Shores, then Trans-Hub and Copacabana; 70, 65 and 50 Credits taken and the arrival on open ground each time (screenshot: arrival at Trans-Hub). With too few Credits nothing happens and chat says the price. Not known from the recordings: the exact spot the original put you on; ours is beside the outpost's centre. Not checked yet: the arrival spot at the other nine outposts, and clicking through the map menu by hand (the same request was sent by script).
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
**Overall: `█████████░░░░░░░░░░░` 43%** (49 of 145 roadmap items done) - last update 2026-12-18 16:27 (UTC+0)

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
