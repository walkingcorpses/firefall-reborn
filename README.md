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
  <a href="images/progress/2026-12-05_071306_1.jpg"><img src="images/progress/2026-12-05_071306_1.jpg" width="49%" alt="New wandering encounters: Super Bugs (Kalidor the Giant, Akreatrix the Untame)"></a>
  <a href="images/progress/2026-12-05_065412_1.jpg"><img src="images/progress/2026-12-05_065412_1.jpg" width="49%" alt="New world event: the Bandit Cache"></a>
  <a href="images/progress/2026-12-05_062931_1.jpg"><img src="images/progress/2026-12-05_062931_1.jpg" width="49%" alt="Enemy AI: real combat movement, no more endless side-stepping"></a>
  <a href="images/progress/2026-12-05_054312_1.jpg"><img src="images/progress/2026-12-05_054312_1.jpg" width="49%" alt="Fixes: enemy turrets shoot back, and the Chosen Juggernaut no longer one-shots you Two follow-ups to the Chosen Thumper event: 1."></a>
</p>

**New wandering encounters: Super Bugs (Kalidor the Giant, Akreatrix the Untame)** - *2026-12-05 07:13 (UTC+0)*

New wandering encounters from the original game: Super Bugs. In the original, a player out in Coral Forest would hear a loud rumbling and get a map marker to something that looked normal - until it was not. Two of the three kinds are back:
- Every 25-40 minutes while you are out in the open, a "Seismic Activity Detected" marker appears 40-60 m away (the game's own marker for it).
- Aranha nest: shoot the nest open and Kalidor the Giant comes out, a named Giant Aranha who keeps calling small Aranha to help him.
- Culex hive: walk up to it and three waves of Culex pour out; kill them all and Akreatrix the Untame, a huge Culex with a ranged stinger, comes for you.
- Kill the boss: everyone within 150 m gets 2,500 XP and 60-100 Crystite, plus the boss's own loot. Wandering encounters paid less than world events in the original, so these do too.
- The third kind (a resource deposit hiding Vomica the Noxious, a Sandshark) works, but it stays out of the rotation for now: every Sandshark model in the game renders untextured grey (spotted while testing). That is on the roadmap to fix.
Tested in the live client: all three kinds, from the marker to the boss kill and the payout.

---

**New world event: the Bandit Cache** - *2026-12-05 06:54 (UTC+0)*

New world event from the original game: the Bandit Cache. In the original game (patch 0.7.1725) a small bandit encampment could appear near you out in New Eden: a fire, awnings, supply crates and a few watchmen. Now it is back:
- Every 20-35 minutes, while you are out in the open, a bandit camp sets up 40-60 m away and shows on your map as "Bandit Cache".
- The camp is the real one: its layout is copied piece by piece from a camp seen in a 2016 recording of the live game - seven bandit caches, two shelters, torches, a campfire, barricades and the automated callbox, each at its recorded spot and facing.
- The bandits are the gang seen around that camp: Black Hills Bandits, Shotgunners and Hounds.
- Walk within 30 m and the watchmen set off the callbox: three waves of bandits come in, 20 seconds apart, then the Black Hills Leader arrives.
- Kill the leader: everyone within 150 m gets 3,500 XP, and his datapad unlocks the caches.
- Open each cache with E: 15-30 Crystite each, and a 1 in 4 chance of an Explosive Device.
- The camp packs up 5 minutes after the leader falls, or after 15 minutes if nobody comes.
Tested in the live client: camp placed, callbox triggered, all three waves and the leader arrived, the leader's death paid out and the caches opened.
Not yet: the bandits do not teleport in with an effect, and the datapad is not a pickup (killing the leader unlocks the caches).

---

**Enemy AI: real combat movement, no more endless side-stepping** - *2026-12-05 06:29 (UTC+0)*

Enemy AI no longer just side-steps left and right while shooting you. Reported by a player: in a fight, enemies ran to about 12 m and then strafed side to side forever. Every enemy type was checked against what survives of the game's own behaviour data (archetype names and tuning: combat distance, distance jitter, walk-in-combat, strafe chance, leash distance, wander distance), and movement is now per type:
- Soldiers (Chosen troopers, bandits, Accord, Ophanim...): pick a firing spot at their own combat distance (20-30 m by their data) on a flank of you, with a clear line of fire, run there (walk the last few metres), hold it for 3-6 seconds firing bursts, then move to a new spot. Get too close and they back off.
- Move-then-fire enemies (e.g. Vile Carcass): advance, stop, and only shoot while standing; they hold a spot 2.5-4.5 s.
- Snipers: stay back at range, hold a spot 8-14 s, and only fire standing still.
- Stationary types stay put; only the monsters whose data says they strafe still side-step.
- Melee creatures: run in and bite; fixed one that kept running on the spot when it reached you.
- Leash: enemies give up the chase when you are too far from where they spawned (their data, else 60 m plus their sight range) and walk back home.
- Out of combat, creatures and enemies now wander a little around their spawn instead of standing frozen.
Tested in the live client with troopers, a sniper, a Juggernaut, a bandit, a Vile Carcass and an Aranha, measuring each one's distance and movement every second.
Not yet: cover, dive rolls/jukes and squad tactics (the game's behaviour trees were server-side and are lost; these come with the Phase 3 AI behaviours item).

---

**Fixes: enemy turrets shoot back, and the Chosen Juggernaut no longer one-shots you Two follow-ups to the Chosen Thumper event: 1.** - *2026-12-05 05:43 (UTC+0)*

Fixes: enemy turrets shoot back, and the Chosen Juggernaut no longer one-shots you

Two follow-ups to the Chosen Thumper event:

1. The Chosen Heavy Thumper Turret now fires at players. It aims at the nearest player in sight within 60 m and hits for 1,375 every 0.9 seconds (a quarter of its weapon's 5,500 damage, which is our tuning). Seizing the thumper still means taking the turret out first, and now it fights back. This works for any enemy turret we place from now on.

2. Bug fix: the Chosen Juggernaut (Strike Teams, outpost sieges, Chosen Thumpers) could kill a full-health level-40 battleframe in one hit: 480,392 damage. Its gatling's 110-round burst was counted as 110 shotgun pellets landing at once. It is the only weapon in the game data built that way. It now hits for one round at a time: about 4,400 per shot at level 40.

Screenshot: my test frame, downed in the open in front of the Chosen Thumper by its guards and turret. Fighting it standing still without cover is not recommended.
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
**Overall: `████████░░░░░░░░░░░░` 42%** (47 of 144 roadmap items done) - last update 2026-12-05 07:13 (UTC+0)

| Phase | Progress | Done |
|---|---|---|
| Phase 0 - Make it run (DONE) | `████████████` 100% | 7/7 |
| Phase 1 - Launcher and install (DONE) | `████████████` 100% | 10/10 |
| Phase 2 - Steam: achievements, friends, invites | `███████████░` 92% | 10/12 |
| Phase 3 - The game itself (server side, from the game's own data) | `██████░░░░░░` 48% | 9/41 |
| Phase 4 - Single player vs multiplayer | `█░░░░░░░░░░░` 7% | 0/7 |
| Phase 5 - Polish and what the deep search found missing | `██░░░░░░░░░░` 17% | 1/12 |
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
