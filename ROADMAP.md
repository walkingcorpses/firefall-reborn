# Firefall Reborn - Roadmap

The working plan. Tick items off as they ship; add anything we find. Each phase should end with something the
owner can play and see. Companion docs: [`CONTENT.md`](CONTENT.md) (everything the original game shipped, mined from its
own database), [`RESEARCH.md`](RESEARCH.md) (how the game and its protocol work), [`achievements.json`](achievements.json)
(the 117 Steam achievements).

**Goal:** play Firefall again, as close to the original as we can get it, alone or with Steam friends.
**Two ways to play**
- **Single player** - scaled so one person can beat everything, **no PvP**.
- **Multiplayer (host a world / join a friend)** - original difficulty, **PvP and everything**.

Legend: `[x]` done, `[~]` partly, `[ ]` not started.

---

## Phase 0 - Make it run (DONE)
- [x] Game starts and reaches a menu against a local server (patched `FirefallClient.exe`, `firefall.ini`) _(done 2026-10-20)_
- [x] Local server stack runs on the PC: Postgres, RIN (login/characters), PIN (UDP matrix + game server) _(done 2026-10-20)_
- [x] Menu replaces the login screen: **Single Player / Host a World / Join a Friend**; no password, no character screens _(done 2026-10-20)_
- [x] One click on Single Player drops the player into Coral Forest with a character _(done 2026-10-20)_
- [x] "FIREFALL REBORN" everywhere: startup splash, login logo, loading-screen logo, window title, in-game text, version line _(done 2026-10-20)_
- [x] Mod version shown bottom-right; Forgot Password / phone authenticator / login banner removed _(done 2026-10-20)_
- [x] Plain-http server (no certificate to install); exe patches are reproducible from `mod/patches/*.json` _(done 2026-10-20)_

## Phase 1 - Launcher and install (DONE)
- [x] **Launcher exe** (`src/Reborn.Launcher`) is the file Steam runs (`system/bin/FirefallClient.exe --steam`, the real client is _(done 2026-10-20 15:32 (UTC+1))_
      `FirefallClient.game.exe`): starts Postgres + RIN + PIN hidden, first-run database setup (`src/Reborn.DbSetup`), makes sure
      the account exists (the player makes their own character on the game's screens), writes `firefall.ini`, runs the game,
      stops everything when the game closes; a job object kills the servers if the launcher dies. Verified from Steam on a clean
      profile with the installed layout
- [x] Account identity from the Steam ID (one account per Steam user; first user inherits the existing account), saved per player _(done 2026-10-20 18:35 (UTC+1))_
- [x] Quiet logging (previous session kept as .prev.log), health checks (incl. a warning if a server dies mid-game), TCP ports configurable in reborn.json, clear error naming the log if something fails to start _(done 2026-10-20 18:41 (UTC+1))_
- [x] **Installer exe** (`src/Reborn.Setup` + `src/Reborn.Patcher`, no Python/.NET needed by the player): finds the Steam library, _(started 2026-10-20 15:32 (UTC+1))_ _(done 2026-10-20 18:31 (UTC+1))_
      backs up originals, applies exe + GUI + image + text patches, installs the server bundle, puts the launcher where Steam
      starts it, repairs after Steam "verify files". Silent mode and a dark installer window. ONE single `dist/FirefallRebornSetup.exe`
      (`scripts/build-setup.ps1`: payload zipped and packed inside the exe, 255 MB, silent install into the Steam copy takes ~12 s).
      STILL TO DO: shrink the payload further, test the window on a clean PC
- [x] **Uninstaller / restore**: put every `*.reborn.bak` back (built into the installer; tested end to end on the Steam copy: originals back, saves kept, reinstall works) _(done 2026-10-20 18:53 (UTC+1))_
- [x] **Replace Red 5's licence agreement screen** (first-run EULA mentions their servers and the RedHanded anti-cheat) with a short _(done 2026-10-20 18:50 (UTC+1))_
      Reborn notice: fan project, no warranty, nothing collected
- [x] **Auto-updater**: on launch check the public releases repo for a newer mod version, download (sha256 checked), apply, restart. _(done 2026-10-20 19:03 (UTC+1))_
      Built and tested end to end against a local fake release; goes live when the first real release is published
- [x] **Two repos**: private source repo + public releases repo (README, screenshots, `Setup.exe` asset, version tags) _(done 2026-10-20 19:05 (UTC+1))_
      Private source repo is up (`walkingcorpses/firefall-reborn-source`); the public repo has no release assets yet (release hold)
- [x] Self-contained server bundle (bundled .NET runtime, published RIN/PIN, portable Postgres) so nothing else is installed _(done 2026-10-20 15:32 (UTC+1))_
- [x] **PIN licence**: no longer needed: PIN was replaced by our own server and is not in the installer any more (2026-11-17). Old text: PIN has no licence file; ask the maintainers (themeldingwars) for permission before any public build _(done 2026-11-17 14:11 (UTC+0))_
      ships their code, otherwise rebuild that part ourselves. RIN, AeroMessages, FauFau, SDBrowser are MIT.

## Phase 2 - Steam: achievements, friends, invites
- [x] **Achievements must work.** The client never calls Steam stats (Red 5's servers unlocked them), so our own process _(done 2026-11-26 03:00 (UTC+0))_
      calls `SteamUserStats` for app 227700. 117 achievements, API ids in `achievements.json`
  - [x] Unlock plumbing + persistence: in-game unlocks, saved per character, no double unlock (Steam sync dropped: owner chose (a)). _(done 2026-11-25 16:09 (UTC+0))_
        Built `SteamStats` in the launcher (loads the game's `steam_api64.dll`, reads all 117 achievements from the owner's account: works).
        **BLOCKER (2026-10-20): Steam refuses to unlock them from our side.** `SetAchievement`/`SetStat` do nothing: every one of the
        117 achievements in Steam's schema has `permission 2` and the stat type is ACHIEVEMENTS (bit fields 1-4), i.e. set only by
        Red 5's official game server through the Web API with their publisher key. Options: (a) track achievements ourselves in game
        (own unlock popups + per-account list, no Steam sync); (b) ask the rights holder for a way to unlock; (c) local-only emulation
        of Steam stats. **Owner decided 2026-11-25: (a)** - tracked by our server in the game's own Atlas Records panel
        (the game's 285 achievements, the 117 Steam ones among them with the same ids), the game's own "Achievement unlocked"
        pop-up, each unlock pays its Atlas points in Red Beans; no Steam sync.
        Re-tested with the real SDK 1.30 headers (slots confirmed): client `SetAchievement` false; also tried the Steam GAME SERVER route
        (`SteamGsStats.cs`: anonymous game server logs on fine, loads the user's stats, `SetUserAchievement` false). So it is not a wrong
        vtable slot: Steam refuses both. Not attempted on purpose: editing Steam's cached schema (appcache/stats) to flip `permission`,
        because that bypasses the publisher's access control and Steam validates server-side anyway
  - [x] Exploration ones first (vistas, hidden landmarks, SIN imprints, "stand in the palm of the hand"): the 9 vistas, 9 hidden zones (Mushroom Rock, Colossal Remains = the palm of the hand...) and Bird's Eye View unlock where you stand (spots from the archived wiki); SIN imprints still open (their spots are not in the game data) _(started 2026-11-26 02:47 (UTC+0))_ Done 2026-11-26 for everything that exists; SIN imprints moved to Phase 3 "Content achievements" _(done 2026-11-26 03:00 (UTC+0))_
  - [x] Progress counters for "do X n times" achievements (kill counts, thumper returns, 25 races, distances) _(started 2026-11-25 16:40 (UTC+0))_ Done 2026-11-26: counter system + kills, races, events, revives, glide/drive metres, stock thumper returns, Crystite _(done 2026-11-26 03:00 (UTC+0))_
  - [x] Progression ones (frame levels 10/20/30..., join a squad, vehicle summons, thumper returns): frame levels 10-45 and join a squad unlock, LGV call-down (Test Drive), the 5 class Specialists (both advanced frames at 40, tested 2026-11-26), first stock thumper return; elite ranks, MGV and permanent LGV moved to Phase 3 _(done 2026-11-26 03:00 (UTC+0))_
  - [x] Kill-count ones (Chosen, Aranha, Gaea, Melding, Threshers, Hissers, Claws...) once combat exists: every kill counts toward Chosen, Gaea, Melding, Aranha, Thresher, Hisser, Claw, Baneclaw, Kanaloa _(done 2026-11-26 03:00 (UTC+0))_
  - [x] Mission/arc ones (campaign missions, world events): won thumpers/repulsors count toward Legend of the Accord (100 world events), races toward Tire Kicking (25); the rest (campaign/operation/raid ones) moved to Phase 3 "Content achievements" _(done 2026-11-26 03:00 (UTC+0))_
  - [x] PvP ones (executions, duels) - multiplayer only: moved to Phase 3 "Content achievements" (duels are not built yet) _(done 2026-11-26 03:00 (UTC+0))_
- [~] **Friends and invites**: host publishes "joinable" through Steam rich presence; friends click Join in Steam.
      Built (2026-10-20): `SteamFriends` (friend list, who plays Firefall, rich presence; vtable slots from the real SDK 1.30 header,
      saved in research/steam-headers/), `Session` (modes single/host/join + loopback menu API with a per-run token), menu Lua:
      Single / Host / Join with a friend list (hosting friends, max 2 shown). Host click = presence "Hosting a Firefall Reborn
      world" + relay on. Needs a real two-account test (a friend on another PC); everything except that was tested on one PC.
      Done 2026-11-17: a host also publishes Steam's `connect` presence ("+reborn_join <steam id>"), so "Join Game" in Steam's
      friends list and the overlay's "Invite to game" start the friend's game with it; the launcher keeps it and the start menu
      joins that friend at once (tested with the launch argument on one PC). Join requests while the game already
      runs (callback 337) are handled too: the start menu checks every 3 s. Host privacy done 2026-11-17: HOST A WORLD opens a
      window with FRIENDS CAN JOIN / INVITE ONLY and START HOSTING; inviting happens in the world (owner: you cannot invite before
      hosting): !friends lists online Steam friends, !invite <name> sends a Steam invite through the launcher (host only; in
      invite-only it also lets them in), or the Steam overlay. Left: the real two-PC test
- [~] **Connection without router setup**: relay game traffic over Steam's networking (a small local tunnel per player),
      fallback UPnP; each friend keeps their own character, the host owns the world.
      Built: `Relay.cs` (RelayHost + RelayGuest over Steam P2P: web TCP 5000, matrix UDP 25000, game UDP 25001), session-request
      callback so friends can connect. Verified through real Steam P2P loopback: 300 KB TCP byte-exact, UDP both services.
      2026-11-18: the real game runs through it on one PC (scripts/relay-loop-test.ps1: login, world, play, qos 100).
      Not yet verified: the actual cross-PC path (NAT punch/relay)
- [x] Join a Friend menu lists friends hosting right now (2026-11-17: JOIN window lists friends playing Firefall, hosting ones first, a JOIN button each; the host-mode toggle is tracked under Friends and invites) _(done 2026-11-17 20:30 (UTC+0))_
- [x] Squad/party mapped to Steam friends; in-game chat works between players (2026-11-18: squads by invitation - the game's own
      invite popup or !squad invite/accept/leave/kick/lead; squad chat only reaches the squad) _(done 2026-11-18 01:23 (UTC+0))_

## Phase 3 - The game itself (server side, from the game's own data)
The client already ships all assets, maps, abilities and AI definitions; only the server brain is missing.
Order = what makes the game feel alive soonest. See `CONTENT.md` for the full lists.

### 3A - Combat core
- [x] Weapon fire, projectiles, hit detection, headshots, damage numbers, ammo/reload (`dbitems::Weapons`, 318 templates) _(done 2026-11-18 02:09 (UTC+0))_
- [x] Health, shields, death and respawn, resurrect by other players _(done 2026-11-18 02:17 (UTC+0))_
- [~] Battleframe abilities: all 5 frames (Assault, Biotech, Dreadnaught, Engineer, Recon) incl. cooldowns/energy (`apt::*` defs)
- [x] Status effects, buffs/debuffs, damage types, resistances _(done 2026-11-18 05:48 (UTC+0))_
- [x] Gliding and jetpack rules (energy, fall damage) _(done 2026-11-18 05:58 (UTC+0))_
- [~] Turrets and deployables (engineer), player-built objects

### 3B - Enemies (AI)
_Status 2026-10-20: PIN already has more than its README says (weapon sim, projectiles, damage, spawn-by-type via `LoadMonster`, respawn, NPC death). What was
missing was the brain: `AIEngine` was an empty stub. First version written (private patch `mod/server-patches/pin-gameserver.patch`):
creatures spawned with `
pc <typeId>` or `\horde <typeId> [count [radius]]` (type 528 = Melded Aranha) wander near home, notice a hostile player within
35 m, run at them and melee on a cooldown. Untested in game: needs the owner to watch it (pose orientation/animation values are guesses)._
- [~] Creature spawning and despawning per zone/sub-zone (`dbzonemetadata`, 565 sub-zone records) _(started 2026-11-18 13:18 (UTC+0))_
- [~] AI behaviours: wander, aggro, chase, ranged, flee, group tactics (behaviour strings in `dbcharacter::Monster`) _(started 2026-11-18 13:56 (UTC+0))_
- [~] The original roster: **968 named enemy types** (Aranha family, Chosen, Gaea creatures, Melding creatures, bandits,
      raiders, robots...) with health/damage scaling by level (`MonsterScaling`)
- [~] Elites, **bosses** (e.g. Baneclaw) with phases and mechanics; mini-bosses in encounters _(started 2026-11-18 13:32 (UTC+0))_
- [~] Drops: loot tables, crystite/resources, salvage _(started 2026-11-18 13:51 (UTC+0))_

### 3C - Quests and story
- [~] **All original missions: 563** (285 achievement-type, 43 secret) with their **1715 objectives** and **442 rewards** _(started 2026-12-04 17:09 (UTC+0))_
      2026-11-26: real missions started - objective waypoints in the data are chunk-local; tools/mission_waypoints.py turns
      them into world positions (checked against the wiki's Copacabana SIN Tower).
      2026-12-04: ALL invented missions removed (14 stand-ins + Liu's 4 bounties) and the 9 hand-placed camps with them.
      Coral Forest now has 27 real missions from clientmissions (each with its "source" in missions/448.json):
      - tutorial chain 23 in the real order (clientmissions::MissionChains): 469 > 475 > 470 > 471 > 472 > 633 > 508 > 851 >
        636 > 849, plus 448 Scan Hammer and Thumper (after 851)
      - Copacabana area: 505 Job Board intro > 399 ARES Team in Action, 163 Down the Squid Hole, 473 Assist the Accord
        Thumper, 474 Melding Signature, 867 > 869 Gearing Up (Ratchet placed beside Crank), 1025 The Red Bean Store
      - further out: 492 > 496 Oilspill (Thump Dump), 167 Cargo Hunt, 166 The Bridge, 161 The Handoff
      - location dailies (once per day): 7 Chemical Analysis, 426 Leader of the Pack (White Wargrim), 429 Delving Deep
      - counting dailies (MatrixSession.Dailies.cs): 3 a day at random out of 10 (Wall Trophies, Roving Poacher, Stem the
        Tide, Grounded, Gone Fishing, Bandit Bashing, Itchy Trigger Finger, Pretty Baubles, Thumper Lover, Waste Not), counts
        from the wiki's "Daily Mission" page
      New step types: anyOf/pair (any one of several spots), event (talk, terminal, buy, use, salvage, any counter), defend
      (waves at a spot), give (items handed over).
      LEFT (no data survives or a system is missing): 866 perks + the augment/repair objectives (no perk/augment/repair
      system), 493/504 parasite sample (no position for the Nautilus facility), 868 ARES Response Requested (no thumper
      position), 472's Strifebringers + Cpl Platt and 474's signature source (no positions), 639/635/671/377/479 (client UI
      or no position), Chosen dailies 662/664/665/667/668/672 (no blockades/harvesters/watchtowers/convoys/elite or headshot counts; 239/434/663/669 are in since 2026-12-18), resonator donations 437/440/441 (no
      donation system), Accord (instanced) missions = "Campaign" below, other zones (Sertao 536/539/588).
- [~] **Campaign (golden path)**: Accord missions 1-22 in order (Everything is Shadow ... Homecoming), level gates 9-18+. Mission 01 so far: Draper's briefing (2026-11-18), glide = objective 1, the "Enter Mission" prop at the WARCOM door takes you into the mission map (zone 1100) (2026-12-18); WARCOM's inside (Fuller and the fights) not yet
- [ ] **Arcs and job boards**: 233 named open-world story/job lines (Indexing the Shipments, Chain Reaction, ...). Checked 2026-12-18: the 2016 client has the Job Board screen (terminal ARC_JOB_BOARD, Game.GetArcJobs, Game.RequestStartArc/RequestCancelArc), but the server message that fills it (the job list for a board) is unknown - PIN's own RequestArcJobs command has `var message = ?` - and none of our recordings opens a job board; many named arcs are pre-2014 PvP-map content (Wetlands, Harbor Side...).
- [~] **Daily and repeatable** missions, **bounties**, **challenges**, mission ledger UI _(started 2026-12-04)_: counting dailies (3 a day at random, MatrixSession.Dailies.cs) and the location dailies are in (see "All original missions"); since 2026-12-18 the pool also has the Chosen dailies the world now supports: 434 The Unstoppable Force (3 Juggernauts), 239 Chosen Hunter, 663 Follow the Smoke Trail (drop pods), 669 Circle the Wagons (an outpost siege held or reclaimed). Not yet: 662/664/665/667/668/672 (blockades, harvesters, watchtowers, elites, convoys, headshot kills), bounties, challenges, ledger.
- [~] Mission waypoints, map markers (398), UI hints, tutorials (410 tutorial cards) _(started 2026-11-18 15:02 (UTC+0))_
- [~] XP, levels, **elite ranks**, battleframe levels, certification points, perks

### 3D - NPCs and the world
- [~] **All NPCs: 453 town/story characters** (vendors, quest givers, ambient wanderers, guards) with interactions _(started 2026-11-18 23:57 (UTC+0))_
- [~] Dialogue and voice: **39,261 dialogue script lines** wired to NPCs and missions; battle chatter _(started 2026-11-25 09:18 (UTC+0))_
- [~] Vendors, quartermasters, the Red Bean Store and other shops (RB is earned in game, see "Store and premium currency") _(started 2026-12-04 17:43 (UTC+0))_
      2026-11-26: Crusaders started - Campaign Tokens are earned (1 per mission per day) and Corporal Belle (Copacabana) sells
      Power Matrix for them; vendors can price in any item. Left: Liu's level-40 weapons (need gear grants), Bloom's modules
      (Module Parts have no source yet), shops in other zones
- [ ] The 5 open-world zones: New Eden/Coral Forest, Sertao, Devil's Tusk (Diamond Head), plus hub/lab zones
- [~] Day/night and weather if the data supports it; ambient life. Checked 2026-12-18: day/night runs at the live speed (UpdateZoneTimeSync DayLengthFactor 12, as the 2016 recording); the protocol has no weather message and the client UI none either (weather is the map's own scenery), so nothing to send; ambient life = the creature spawning item above.

### 3E - Dungeons, instances, raids (31 instance zones, all maps are in the install)
- [~] **Campaign instances 1-22**: Everything Is Shadow, Bathsheba, Crash Down, Razorwind, No Exit, Safe House, Trespass,
      Catch of the Day, Taken, Off the Grid, Consequence, Prison Break, Accelerate, Icebreaker, Agrievan, Unearthed,
      S.O.S., Vagrant Dawn, Gatecrasher, Razor's Edge, Homecoming ...
- [ ] **Operations**: Miru (OP01), High Tide (OP02), The ARES-Team (OP03)
- [ ] **Raid**: Defense of Dredge. **Holdout**: Jericho. **Lair**: Baneclaw Lair. **Cinerarium**
- [ ] **Melding tornado pockets** (Epicenter, Abyss) and the "Melding Wars" events
- [ ] **BattleLabs** (Accord BattleLab, The Danger Room) and the Omnidyne-M prototype stadium
- [ ] Instance lifecycle: enter, checkpoint, wipe/retry, rewards, leave; difficulty Normal/Hard (the achievements mention both)

### 3F - Economy, crafting, gear
- [x] **Resource gathering**: thumpers (personal/squad/stock tiers, call down, defend waves, return/salvage crashed ones), _(done 2026-11-26 03:53 (UTC+0))_
      surface deposits, crystite and the rest
      Done 2026-11-26: thumper tiers - each shop thumper is its own kind (Stock, I, II, III; Personal or Squad, names from the
      game's beacon data): higher grades dig 30 s longer, bring bigger waves and pay 75 % more, squad ones pay 50 % more;
      thumpers have health (4000 from the data, grown with the creatures' level) and creatures attack them; all 18 thumper
      return achievements hooked (first of each kind, 100 per grade, 10 under 10 % health, 50 above 90 %).
      Done 2026-11-26: surface deposits - the 13 Metallics Surface Deposits recorded in New Eden stand in the world; a Sonic
      Detonator landing within 6 m breaks one for 30-50 Iron Ore + 100 Crystite, it grows back after 10 min; Explosive
      Inclinations (5) and Demolitions Expert (50) count them.
      Done 2026-11-26: Crashed Thumper events - the 21 recorded wrecks stand in New Eden; E on one throws out 5 parts to carry
      back in 75 s (+15 s per part) while creatures attack it; 1500 XP per part, 3500 XP + 100 Crystite on repair (wiki
      rewards), Reuse and Recycle (25) counts; the wreck comes back after 15 min. Tested end to end in the real client.
      Moved on: deposits and wrecks in the other zones go with "The 5 open-world zones" (none recorded outside New Eden)
- [ ] **Fabrication/crafting**: 284 recipes, quality, tinkering, salvage. Checked 2026-12-18: BLOCKED in the 2016 client - its Workbench terminal opens only Red 5's own "Crafting - Coming soon" teaser (gui Panels/Teaser), the FabTest panel is empty, and the client sends no Fabrication command; the protocol (8 Fabrication commands + responses) is there, so this needs a new crafting screen first (Phase 6 UI work).
- [~] Inventory, stash, equipment, **weapon and gear stats**, perks/certs, loadouts, battleframe swap station
- [~] **Vehicles**: 173 vehicle records - light ground vehicles (Mount up!), gliders, call-down, driving physics, weapons
- [x] **Vehicle and glider-pad rentals**: the shops' "Activate Rental" items (Cobra K-12, Cheetah, Locust; Crystalwing and _(done 2026-11-26 04:00 (UTC+0))_
      Angel Wings glider pads) run server-only steps (Subtype343) whose data is lost; need a garage/unlock list and a calldown
      Done 2026-11-26: Subtype343 gives the rented item (Rental Cheetah Model S, Rental Locust LGV, Cobra K-12 LGV, Crystalwing /
      Angel Wings Glider Pad) for the days in the activator's name (renting again adds time); those are the game's own reusable
      call-downs, so they work as they are; once the time is up, using it takes it away. Reusable items (permanent and rental
      LGVs, glider pads, Reusable Sonic Detonator) are no longer used up. Mount up! unlocks. The 8 items are back in the shops.
- [x] **Pets**: pet items (Boon Boon Tiki, Baby Red Panda, Ankylot, 9 Tailed Fox) run server-only steps (Subtype127/89): spawn a pet that follows you _(done 2026-11-26 06:14 (UTC+0))_
      Done 2026-11-26: the item calls its creature from the game data (Boon Boon, Baby Red Panda, Pet Ankylot, 9 Tailed Fox) on
      your side; it runs after you and catches up; using it again sends it home, another pet item swaps it; the item is kept.
      The 4 pet items are back in the shops. Pets do not fight yet
- [ ] **New You** appearance, **warpaints** (811 palettes), cosmetics
- [~] Mail, gifts, daily login rewards, market, store and vendor token machines (loot boxes) paid in earned RB
- [~] **SIN**: SIN uplink towers, SIN imprints (collectibles), SIN cards (604 templates) Started 2026-12-05: outpost sieges at Broken Shores, Northern Shores and Nutretic Processing (the outposts' own SIN uplinks 408/406/407 at their 2016 spots, 3 shield generators 571, homing beacon 775/776, Accord Command's voiced lines 12150-12264): hold the uplink 4 minutes = 3,500 XP + 105 Crystite; if it falls, use the homing beacon and defend it 60 s = 3,500 XP + 56 Crystite (wiki rewards). Since 2026-12-18 the uplinks stand at their outposts all the time (recorded heading + effects; a destroyed one is gone until reclaimed). Not yet: SIN coverage for the map, imprints, cards. _(started 2026-12-05 05:22 (UTC+0))_

### 3G - Dynamic world
- [x] World events: thumper attacks, **Chosen drop pods**, crashed thumpers, **Melding tornadoes**, faction skirmishes Done 2026-12-04: Chosen Drop Pods (deployable 404 + 3 Chosen Shock Troopers 326 land 30-60 m from a player every 12-20 min outside hubs; players can now shoot enemy objects; the pod's killshot pays 150 XP + Crystite as the wiki says; `!droppod`). Done 2026-12-05: Chosen Strike Teams (wiki mix: 3 Shock Troopers 326, Juggernaut 2066, Sniper 281, Engineer 2157 turn up 60-80 m from a player every 25-40 min outside hubs; beating the whole team pays everyone within 150 m 3,500 XP + ~200 Crystite, the wiki's stage-2 reward; unbeaten teams withdraw after 10 min; `!striketeam`). Done 2026-12-05: Crashed LGVs (wreck 738 lands 25-45 m from a player every 15-25 min; E = wiki's two outcomes: self-destruct in 3 s with Crystite + Damaged Courier Cycle loot, or Aero's Data-Worm 744 defended 90 s against Aranha near Copacabana / Bandit gunmen elsewhere for 3,500 XP + 160 Crystite, Aero's original voice lines 11048-11055; `!crashedlgv [blow|worm]`). Done 2026-12-05: Melding Tornadoes (the game's own tornado: monster 68 wearing its funnel effect 2590, found by reverse-engineering why it rendered invisible; forms 150-250 m from a player every 45-75 min outside hubs and drifts; 4 orbiting Melding Shards with only one unshielded at a time (swaps every 6 s), 2 optional upper shards; each shard scatters Melding Core Resources (Crystite), calls a Melding horde and adds a minute; all four down exposes the Melding Tornado Core 663; wiki rewards 3,500 / 15,000 XP per shard, 15,000 XP + ~400 Crystite for the core; Aero's voiced lines; `!tornado`). Done 2026-12-05: faction skirmishes = the wiki's Crossfire event (every 20-35 min 50-70 m from a player outside hubs: either the Chosen fighting Bandits/Ophanim - kill everyone - or an Accord squad (soldiers 1436/1462-1464) under attack by Bandits near Copacabana / Chosen elsewhere - help them; NPCs of different factions now fight each other (capped so the players decide it); won = 3,500 XP + 100-150 Crystite for everyone within 150 m, the voiced 'Accord patrol under attack' line, achievement 'Complete 3 Crossfire Events'; `!crossfire [accord|fight]`). Done 2026-12-05: Chosen thumper attacks (half of all thumpers: Chosen drop pod 1904 - the pod whose landing ability is 'Chosen Thumper Attack Drop Pod Launch' - lands 12-18 m from the thumper 25-60% into the dig with 3 Shock Troopers, +1 Sniper from grade II; Aero's 'Chosen incoming!'; troopers go for the thumper; the pod's killshot pays 150 XP + Crystite; `!chosenattack`). _(done 2026-12-05 05:30 (UTC+0))_
 Added 2026-12-05: the Chosen Thumper event (deployable 1674 + its Heavy Thumper Turret 2345, guards, Battleframe OS lines 34690-34706): destroy it (3,500 XP + 80-120 Crystite), or kill the turret and seize it with E (3,500 XP + 180-220 Crystite); it flies off after 5 minutes (shortcut: the turret does not fire yet).
- [x] Event director that spawns encounters on a timer and by player count ("Legend of the Accord" - 100 events) Built 2026-12-05: every world event runs on its own per-player timer (more players out in the open = more events; tornado/shard health and rewards scale with the players around), finished events count for "Legend of the Accord", and running events now show on the map and minimap with the game's own marker types (Chosen Drop Pod, Strike Team, Crashed LGV, Melding Tornado, Crossfire, Crashed Thumper) within 600 m (shortcut: not tied to SIN tower coverage yet). _(done 2026-12-05 05:05 (UTC+0))_
- [~] **Wandering encounters** (wiki "Wandering Encounter") _(started 2026-12-05)_: done Bandit Cache, Super Bugs (Aranha, Culex, Sandshark), Distress Beacon, Wounded Bandit, The Birds (2026-12-18: 3 Storm Kestrel Nests 3697, territorial Storm Kestrels 2412, marker 216 "Storm Kestrel Nesting Area"; destroy all 3 = 2,000 XP + 40-70 Crystite)., Distress Call / Captive Civilians (2026-12-18: bandit camp with 3 Civilian Cages 1576 + Cage Doors 1678 and Captive Civilians 3067/3068 near Broken Shores or Nutretic Processing, marker 208; clear the gang, open the cages, each civilian walks to the middle and drops 15-25 Crystite, all 3 = 1,500 XP; no pirate/VIP variant, no cage opening animation), LGV Ambush (2026-12-18: for drivers; 3 Wrecked LGVs 1637, Anti-LGV Mine 1532 that destroys an LGV within 3 m (E disarms: 1584), Civilian Hostage 2075/2076, 6 Black Hills bandits, two of them shooting the hostage; all dead = crate with marker 27; 1,500 XP + 30-50 Crystite, double with the hostage alive; mine-vs-LGV not tested in play). Blocked (checked 2026-12-18): Pinata Frenzy (the 2016 client data has no Loot Pinata creature record, only its ability names; Crashed MGV 2505 exists) and Crystite Meteorite (the wiki itself has no description of the encounter). Not yet: Wounded Bandit crouch pose + Big Brother/medicine models seen on video; stun after the Distress Beacon launch
- [~] Reputation with the 50 factions; faction relations drive who attacks whom Started 2026-12-05: reputation per character with every faction that has tiers (start/min/max and tier names from dbcharacter::Faction/FactionReputations), kills cost 25 with the victim's faction, won world events give the Accord 250, changes spread by the FactionRelations alliance factor, tier changes announced, `!rep` in chat; a faction whose tier stance for you is Neutral or better leaves you alone until hurt (Tanken at Neutral stop shooting; Rebels are capped at -1 by the data so they never do); Crossfire foes follow FactionRelations. Not yet: the client's reputation window, job-board/vendor tier gates, NPC-vs-NPC fights outside Crossfires. _(started 2026-12-05 06:06 (UTC+0))_
- [~] **Content achievements** (moved here from Phase 2 on 2026-11-26: the achievement system is done, these unlock once the _(started 2026-11-26 06:25 (UTC+0))_
      thing they are about exists; add each hook with the item that builds it): SIN Imprints 232/259-265/445/627/628 (their
      positions are in no data or recording - asked players) and SIN towers 457/543-545 (SIN item); Big Game Hunts
      682-686, 692-696, 823 (Sertao/Devil's Tusk zones; Coral Forest 616-621 done 2026-11-26: Danko, Kojo, Nymero, Kruger
      placed as one-creature camps, back 10 min after a kill) and Lost Lore 644-647/746 (named creatures/props not placed); glider challenges 648-651, 673-681
      (no courses); (thumper and Sonic Detonator ones hooked 2026-11-26); supply
      canisters/chests 634/691-708; world-event kinds 268/278/381-385/670/689 (tornadoes, drop pods, watchtowers,
      crashed LGVs); elite ranks 906-916; MGV 541/1016 (no MGV item sold yet; Mount up! 538 hooked 2026-11-26); dance with Ratchet/Cognac 185/516
      (NPCs not placed); dungeons/operations/raid 449-451/509-514/558-565/717-724/841-848/917/1011-1019/1193-1205; holiday
      events 520/592-615/624/626/630/653/660/726-733/745/752/771-808/816; PvP duels 225/226; one-offs 302/304/343/589/605/852/811

## Phase 4 - Single player vs multiplayer
- [~] **Mode flag** (`single` / `host`) read by the server at world start
- [ ] **Single player scaling**: group content tuned for one (raids, operations, bosses, group missions), enemy health/damage
      curves, revive/checkpoint help, higher drops, XP so one player can finish the campaign and the achievements
- [ ] **No PvP in single player** (no duels, no arenas, no open-world flagging); PvP-only achievements stay multiplayer
- [ ] **Multiplayer difficulty**: original numbers, group-sized content, scaling with player count
- [ ] **PvP (multiplayer only)**: Team Deathmatch, Sabotage, Harvester, Jetball, duels 1v1/5v5, executions, PvP ranks/rewards
- [ ] Per-world save data for host and guests; guest characters travel with them
- [ ] **Join by address (owner 2026-10-29):** the Join menu also takes a typed server address (`host:port`, IP or name), not
      only Steam friends; remember recent/favourite servers; clear errors (unreachable, wrong version, server full). Works
      without Steam networking (direct connect); the Steam relay stays as the no-router-setup option for friends. Needs a
      decision on identity for direct joins (Steam ID where the player has Steam, otherwise a per-server account)

## Phase 5 - Polish and what the deep search found missing
**Design freedom:** armies (guilds), mail, daily login rewards, replays, the Reborn settings screen and the performance pass
are recreated **however we see fit**. They do not have to match the original; the original is a reference, not a spec.
- [x] **Finest virtual-texture levels static.vtex0-2** (23 GB, streamed by the dead servers): the real files, shared by _(done 2026-11-16 12:14 (UTC+0))_
      DarkCisum of The Melding Wars, checked tile by tile against the 1962 index and installed
- [ ] **Missing streamed assets** (the old servers streamed these and they are gone): finest texture levels (about 25 GB) and
      about two thirds of the dialogue/voice banks. **Decision: recreate them by a free route** (no paid services), e.g.
      upscaling/regenerating textures from the coarser levels we have, and free/local text-to-speech for the missing voice
      lines. Research the free options when we reach this; see also Phase 6
- [~] **In-game web panels** (the client loads panels such as map, market, store and news from a web host Red 5 ran, which
      served HTML plus `/ingame/api/...` data). Owner is not sure what these cover: **investigate later** - find which panels
      the client opens, what each shows, and what is missing without the host, then decide what to rebuild
- [x] **World map black unless zoomed out to the globe** (fixed 2026-12-08): the map only draws the sub-zone regions a
      character has unlocked (BaseController ZoneUnlocks / RegionUnlocks bits) and the server sent none. Now all are
      sent as unlocked. Since 2026-12-08 the map is revealed as you explore, as in the original: walking into a sub-zone
      unlocks it for that character for good (MatrixSession.Discovery.cs, bits from the game's own data)
- [~] Chat, squads, **armies (guilds)**, friends list, emotes, social
- [x] **Sandsharks render untextured grey** (owner screenshot 2026-12-05, Vomica the Noxious): every sandshark model (chassis _(done 2026-12-07 05:59 (UTC+0))_
      81337 Toxic Sandshark / Vomica, 96477 Nightmare Toxic Sandshark); same warpaint palettes as creatures that render fine,
      so the textures themselves look missing. Owner: the real ones "had see-through bits" - so suspect a transparent /
      refractive material or shader that does not draw (look at the chassis material/shader, not only the texture files).
      2026-12-07 findings: textures ARE present (vtex atlas entry 2221, `Reborn.VTex find 207399`), shader 221641 =
      the normal character shader (same as player gear, material 263550). Fixed NPC paint: split palettes now fill slots
      like the live server (CaptureDecode `npcvis` + SelfTest `--warpaint`: 50/53 recorded NPCs match). Shark still pale
      in game after the fix. Capture check: Kalidor/Culex/Skiver/Akreatrix use the same palettes and the live server sent them
      exactly the 7 colours we now send (+ the same 5 body colours); vtex tiles fine. So the shark now gets the original data
      through the original shader. NOT FIXED: the shark still looks the same pale shell, and the owner remembers
      see-through bits that we do not draw. Super Bugs (Sandshark) is back in the rotation meanwhile (2026-12-07).
      ROOT CAUSE (2026-12-07): the shark's textures are creature-style (grey base + mask for the monster's four
      extra_color values) but visual record 16724 points at the player-gear material 201218 with no colour-zone map,
      so nothing coloured it. `Reborn.Patcher/VisualPatcher.cs` now points it at the creature material 163798 when the
      installer patches clientdb.sd2: dark green shell, bright green fins in game (data/shots/sandshark_green_*.png).
      Owner approved the look 2026-12-07 (seen at night only). Maybe-same pattern, not checked: visual records 19840, 21454
      (Nian Meldling), 21600 (Baneclaw).
- [ ] Spectator/replay (the client supports NSR replays), screenshots/photo mode
- [ ] Settings UI for Reborn (difficulty, mode, world name, invite policy)
- [ ] Controller support check, key rebinding, accessibility
- [ ] Crash handling and a "report a problem" log bundle
- [ ] Localisation: the text database holds German/French/Russian/Korean/Chinese; keep them consistent with the Reborn rename
- [ ] Performance pass on modern hardware (the original shipped for 2014 PCs)

## Phase 6 - Modernisation: make it look and feel like it was made today
**Goal (owner):** update all graphics, images, UI and everything so the game reads as a current-day release. Done after the
game itself works (Phases 1-4), but planned now so earlier work does not block it. Everything here is optional per player:
a quality tier setting (Original / Enhanced / Ultra) so lower-end PCs keep playing. **The original graphics always stay
available:** players choose Original or Revamped (see 6G); nothing here replaces the originals for good.

**Free route only:** local, free tools and the image model we already use for art; no paid services. Every replaced file keeps
a `.reborn.bak` original and is applied by the installer/updater like the other patches.

### 6A - Understand and measure first
- [ ] Inventory every visual asset: textures (`assetdb` ~28,000 files, 10 GB), virtual textures (`vt`), UI images (~860 PNG +
      ~460 DDS), icons, fonts, videos, loading/splash art, particle/FX sheets, lightmaps; record formats and sizes per category
- [ ] Find out what the engine can take back: texture formats and sizes it accepts, mip rules, what the 32-bit process can
      hold in memory (check the large-address-aware flag; patch it if bigger textures need more than 2 GB)
- [ ] Baseline screenshots and frame times for fixed scenes so every change can be compared before/after
- [ ] Decide what stays untouched (anything the engine hard-codes) and what is swappable data

### 6B - Textures and materials
- [ ] **AI upscaling of all world, prop, character and weapon textures** with a free local upscaler (Real-ESRGAN class),
      batch pipeline with caching, per-category settings, seam/alpha/normal-map aware (normals and masks need their own handling)
- [ ] Regenerate the **missing finest virtual-texture levels** this way (also fixes the Phase 5 missing-asset gap)
- [ ] Better compression (BC7 where the engine allows) and corrected mip chains; remove blur and artefacts
- [ ] Sharper decals, foliage cards and sky/cloud textures; fix visibly low-detail hero surfaces first (battleframes, weapons, hubs)

### 6C - Rendering and engine settings
- [ ] Modern resolutions and **ultrawide/16:10/4K/8K**: correct FOV, aspect handling, HUD anchoring, no stretched UI
- [ ] Uncapped/high **frame rates** (the client is frame-limited and old code assumes slow machines); fix timing bugs at high FPS
- [ ] Higher shadow, vegetation, draw-distance and LOD settings than the original maximums where the engine allows
- [ ] Better anti-aliasing options, ambient occlusion, bloom and exposure tuning, sharper/less muddy post-processing
- [ ] Investigate a modern graphics-API wrapper for the old Direct3D path (faster, more stable, modern features); only as a
      real game-file change, not an overlay
- [ ] V-sync/borderless/windowed-fullscreen/multi-monitor handling that works on today's Windows
- [ ] Optional HDR output and wide-colour tone mapping

### 6D - UI, HUD and menus (Lua/XML are plain files we can rewrite)
- [ ] **Full UI visual refresh**: new HUD, minimap, inventory, map, mission ledger, chat, character screens and menus with a
      consistent modern style (flat/crisp, scalable, readable) while keeping the Firefall identity
- [ ] **Resolution-independent UI**: vector-style icons, scaling slider, safe areas, large-text option
- [ ] Re-create or upscale the ~1,300 UI images and icons; new fonts with full character coverage
- [ ] Modern interaction: tooltips, hover states, animations, controller-friendly layouts, keybinding screen
- [ ] Modern camera feel (owner 2026-10-21: works but slower/heavier than today's games): higher default aim sensitivity, smoothing, FOV slider
- [ ] The Reborn menu, logos, loading and splash screens, credits and news pages in the new style (some already done)
- [ ] The in-game web panels (store, market, map, news) designed fresh in the same style (see Phase 5)

### 6E - Models, animation, effects
- [ ] Particle/FX refresh: cleaner explosions, thumper effects, jetpack/glide trails, Melding effects, impact decals
- [ ] Lighting passes on key zones (sun, sky, fog, water, foliage wind) where data-only changes can do it
- [ ] Hero asset remaster (battleframes, weapons, vehicles, key creatures) only if the model formats can be written back;
      otherwise higher-resolution textures and normal maps on the existing meshes
- [ ] Animation polish where the animation data allows (blending, transitions)
- [ ] Cinematics and videos: upscale or re-encode the in-game videos and the intro movie

### 6F - Audio and feel (touches "looks and feels modern")
- [ ] Re-mix/normalise audio levels, fix missing voice lines (Phase 5), modern audio output options
- [ ] Hit feedback, damage numbers, screen shake and UI sounds polished to current expectations

### 6G - Delivery
- [ ] **Graphics style choice: Original or Revamped (owner 2026-10-29).** The original graphics are kept for good, not replaced.
      Players pick the style they want to play: **Original** (Red 5's textures, UI and effects exactly as shipped) or
      **Revamped** (the Phase 6 work). Requirements: the choice is a setting in the Reborn menu and can be switched later without
      reinstalling; revamped assets live in their own pack beside the originals (the `.reborn.bak` originals stay, nothing is
      overwritten for good) and the launcher swaps or layers the right set at start; the UI refresh (6D) is switchable the same
      way as textures, ideally each part separately (textures / UI / effects) with "Original" and "Revamped" as the two presets;
      a player who never downloads the revamped pack still plays Original; multiplayer players can mix styles because it is
      client-side only (the style never changes gameplay or what the server sends)
- [ ] Quality tiers selectable in the Reborn settings screen; texture pack downloaded separately (large) by the updater
- [ ] Before/after gallery for the public releases page; per-pack version numbers so packs update independently
- [ ] Credit and licence notes: upscaled assets are derived from Red 5's originals, ship only as patches/packs the player applies
      to their own install, never as a re-upload of the original game files

## Phase 7 - Our own server (replace PIN) - decided 2026-10-20 (DONE)
PIN has no licence, so every PIN part is replaced by our own code, one by one (plan and clean-room rules: [`OWN_SERVER.md`](OWN_SERVER.md)).
**Finish line (owner 2026-11-17: "replace PIN fully"):** everything PIN did is ours, plus the frameworks later phases fill with content.
Still open, in build order:
  1. World: range-based scoping (far players/NPCs leave view), zone transfer, logout/leave-zone messages
  2. Player: battleframe switching (all 5 frames), gear/visual slot requests, consumables, scope, revive by other players, jetpack energy + fall damage
  3. Admin commands at PIN's level (give item, spawn vehicle/deployable/carryable, effects, revive, zone)
  4. Entities: deployables/turrets, vehicles (calldown, seats), thumpers + resource nodes, carryables
  5. Encounters + missions frameworks with working examples (thumper encounter, melding repulsor, LGV race; mission steps/markers/rewards)
  6. Animations part 2: hit reactions/stumbles, reloads, idle/turn, ability animations on NPCs
Full content (968 creatures, 563 missions, all vehicles) stays in Phases 3 and 4.
- [x] **Transport** `src/Reborn.Net`: handshake (POKE/HEHE/KISS/HUGG), 4 channels, acks, resend XOR, splitting, time sync, close; self-test passes
- [x] **Matrix front + login**: Login/WelcomeToTheMatrix/EnterZone/EnterZoneAck/KeyframeRequest; the real client logs in and enters the zone _(done 2026-10-20 21:10 (UTC+1))_
- [x] **World**: entities, scoping, views/keyframes/updates (GSS), zone load from game data. Real client now shows terrain + HUD + own character from our server; still to do: scoping of other entities, updates, zone entities _(done 2026-11-17 14:25 (UTC+0))_
- [x] **Shared world**: players in a zone see each other (character, movement, shots, health, downed/death, respawn, level-up, chat) and fight the same enemies (shared camps; each enemy attacks the nearest living player; the world keeps running when the first player leaves). Tested with two clients on one PC (`scripts/second-client.ps1`) _(done 2026-11-16 20:00 (UTC+0))_
- [x] **Player character**: loadout/stats/appearance from RIN data, spawn pose, movement relay. Character appears with head, hair, Assault armour, starting loadout and item stats; walk/sprint/jump and camera work (2026-10-21). Weapons in hand with clip/reserve from the weapon templates; select/fire/reload handled; inventory + loadout sent at login; ability bar works (abilities ride on the backpack item) (2026-10-21) _(done 2026-11-17 15:01 (UTC+0))_
- [x] **Gameplay systems**: chat + `!` commands (`!level`, `!pos`, `!tp`), emotes, logout, ability activation + recharge + self status effects (Afterburner dash works) done 2026-10-21. _(done 2026-11-17 15:09 (UTC+0))_
  **Ability system (2026-11-15):** the server runs the game's own aptitude chains (`World/Aptitude.cs`): registers, targets
  (self, area, hostiles), requirements, branches/logic/calls, durations, heals, damage, status effects; health and ammo
  packs work, Meteor Strike's impact damages enemies in its radius. Still to do: effect update/remove chains, energy/supercharge, NPC abilities.
  **FIXED 2026-11-14 (owner confirmed in game 2026-11-15: launch, impact, movement after, no shake):** `ForcedMovement` times must be on the client clock (`GameClock.ClientMs`), not `SessionMs`; with that, type 5 (set velocity) lifts the player and the landing trigger fires the impact. Meteor Strike now launches at 35 m/s for 250 ms (peak ~8 m; tune height/duration, real values are in effect 10488 loft/speed stats). Old notes below kept for history.
  **Old bug text:** Meteor Strike barely lifts the player and the character stays stuck in the leap pose; server-side landing trigger (leap effect 14647 -> impact 14648, hand-made table `LandingTriggers` in MatrixSession) not right yet. Leads: ApplyImpulse speed 5 looks too small (stat modifiers 4/10/27/31 in effect 14647 not decoded), 3 server-only agsModifyPermission commands (maybe permission bit 19 "floating").
  **2026-10-21 findings (hands-free test: env `REBORN_AUTO_ABILITY=<slot>` uses the ability 6 s after landing and logs every pose for 5 s; `REBORN_AUTO_FM`, `REBORN_LEAP_VZ`, `REBORN_FM_TYPE/DUR/UNK2` are ForcedMovement experiments):**
  (1) Applying effects 10488/14647 from the server moves the client NOT AT ALL (pose z constant, vel 0): the impulse (effect 10488: loft 90, speed 5, along_velocity 1, allow_prediction 0) is not run by the client from a status effect. Afterburner has no impulse (stat modifiers only), so impulses were never exercised before.
  (2) Leap-mode effect 14647 sets combat flags restrict_movement/weapon/abilities/sprint/melee/interaction + immune_falldamage + move_through_objects, forced weapon switch, custom camera, stat mods (4 = x0.25, 10 AirControl, 27 TurnSpeed 0, 31 0) and 3 server-only permission edits. The ability chain also holds server-only `aptgss::ActivateAbilityTrigger` (no params in clientdb) = the real launch/landing logic.
  (3) ForcedMovement type 5 (velocity 25 up; unk2 0/1; window 100/500/5000 ms) and type 1 at current pos + velocity 25: client ignores all of them, pose unchanged. Type 1 with a new position (teleport) works. Next ideas: ForcedMovement type 3 (arc: start/end pos, vertical velocity, gravity) for the leap; or type 1 with a raised POSITION per tick; check whether restrict_movement/permission bits block the launch (send the launch before the leap-mode effect).
  Dev note: do NOT start the dev Postgres (data/pg, port 55432) by hand while testing: the launcher then reuses it and sees an empty account.
  **Health / death / respawn (DONE 2026-10-29, owner confirmed in game):** health 1000 + `!hurt <n>`, `!heal`, `!kill` chat commands. At 0 the server sets state
  Incapacitated (4) on Base + Observer, sends `Killed` (CombatController, wire id 108) and `RespawnTimes` on the BaseController. The client's Bleedout HUD shows the downed bar,
  the countdown and the "tap out" prompt on the Reload key (R) after `TapOutMs` (1 s); R sends `RequestRespawn` (BaseController, wire id 198) and the server respawns at the spawn point;
  with no key press the server respawns after `ForcedRespawnMs` (20 s, like the original HUD). Respawn = `Respawned` event + state Living, then health 1000 in a SEPARATE update.
  Three protocol findings (all found by logging the client's Bleedout Lua, `Player.GetLifeInfo()` and the HUD timer values):
  (1) **The client's absolute clock is Unix time in ms wrapped to 32 bits** (`GameClock.ClientMs`), NOT ms since EnterZone, whatever `SimulationSeedMs` says. `RespawnTimes`, `CharacterState.Time`
  and `Killed.ShortTime` must use it; with the old clocks the HUD thought tap-out was 23 days away and R never unlocked. As a signed 32-bit value it is negative (the client's ping field shows -2035193555).
  **Open lead:** `ForcedMovement` times (Meteor Strike, Phase 7 bug above) still use `SessionMs`; they are probably on the wrong clock too, which would explain why the client ignored them. Try `ClientMs` there first.
  (2) `Respawned.Unk2` is the PREVIOUS character state (we send the real one, 4 after Incapacitated).
  (3) Health sent in the same update as state Living is discarded (client kept Health 0); send the state first and the health in a second update.
  Dev knob `REBORN_AUTO_KILL=<ms>` kills the player that long after the first landing.
  Still to do: projectiles/damage, full aptitude chain runner, keyframe checksum reply (client answers status 1 after our id-2 reply). Gap list vs PIN: `docs/OWN_SERVER.md`.
- [x] **AI and encounters** (rewrite of the first creature AI), NPCs, missions _(started 2026-11-17 15:24 (UTC+0))_ _(done 2026-11-17 19:05 (UTC+0))_
- [x] **Animations for everything** (owner 2026-11-15: "make sure you add the animations for everything later"): NPC melee/attack _(started 2026-11-16 19:19 (UTC+0))_ _(done 2026-11-17 19:12 (UTC+0))_
      swings, hit reactions/stumbles, death and ragdoll, reload, idle/turn-in-place, creature-specific moves (Aranha leap,
      Brontodon charge), ability animations on NPCs; check each against the original client (CombatView/Observer events, PIN as
      behaviour reference)
- [x] **Collision/physics** from game data; static-DB layer: our own Havok collision reader (terrain, floors, rocks; shots and line of sight blocked by walls), A* path finding for creatures, game data read from the imported static DB _(done 2026-11-17 14:11 (UTC+0))_
- [x] **Switch the launcher** from pin-matrix + pin-game to one `reborn-server` process; remove PIN from the installer payload _(done 2026-11-17 14:11 (UTC+0))_

## Phase 8 - Dedicated servers and a server browser (owner 2026-10-29)
**Goal:** anyone can download the server files, run them anywhere (home PC, VPS, rented box) and let anyone join; a website
lists public servers so players can find them. Builds on Phase 4 (modes, join by address) and Phase 7 (our own server).
- [ ] **Dedicated server package**: a separate download with no game client, no Steam and no launcher needed, runs on Windows
      and Linux; one config file (world name, mode single/host rules, difficulty, max players, port, password, public/private,
      message of the day, admin list); headless console with logs, save data folder, safe stop, start script. Ships as a
      versioned zip in the public releases repo
- [ ] **No PIN code in it**: PIN has no licence, so the public dedicated server must be our own `reborn-server` (Phase 7);
      do not publish a dedicated build until PIN is replaced or the maintainers give permission
- [ ] **Version handshake**: server and client check the mod version on join; clear message when they differ; server can
      require a minimum client version
- [ ] **Accounts on a dedicated server**: players join with a name and a per-server character (Steam ID used when present);
      server owner can ban/kick/whitelist; admin commands in chat and on the console
- [ ] **Connect by address in the JOIN window** (owner 2026-11-17): a box where players type a dedicated server's address with a
      CONNECT button next to it, under the friends list; needs safe network login on the server first (today the account
      door only accepts the local PC and Steam-relay friends); remember recent addresses
- [ ] **Dedicated servers provide the full-detail textures** (owner 2026-11-17): the server serves `static.vtex0`/`vtex1`/`vtex2`
      (23 GB, the three sharpest texture levels) to players who connect, the way Red 5's servers streamed them, so a player
      without them gets them from the server instead of the separate download; resumable, checksummed, shared between players
- [ ] **Host-your-own guide**: README for opening ports / hosting on a VPS, firewall notes, update steps
- [ ] **Server browser website**: players see a list of public servers (name, address, players online / max, mode, version,
      ping, description, tags) with search and filters, and a one-click copy of the address (or a Join link the game opens)
- [ ] **Listing / advertising**: a server opts in with a setting in its config and sends a periodic heartbeat to the listing
      API; the entry disappears when the heartbeats stop; the site checks the server is really reachable and runs the same
      version before showing it; private servers are never listed
- [ ] **In-game server browser**: the same list inside the Join menu, so players do not need the website (website stays for
      browsing and for server owners)
- [ ] **Safety and moderation**: rate limits on the listing API, report/removal of bad listings, no personal data stored
      beyond what a listing needs (a home host's IP is shown only if they chose to list), listing owners prove ownership of an
      entry with a server key
- [ ] Hosting for the site and API: free or low-cost, no paid services where avoidable (decide when we get here)

## Store and premium currency (recreated, earned not bought)
The original store sold things for Red Beans (RB, the premium currency). We rebuild the whole store, but **there is no real
money anywhere**: RB is a special currency **earned in game for free**.
- [~] Keep the original store, **Red Bean Store**, vendor token machines (loot boxes), cosmetics, New You items, warpaints,
      boosts, extra character slots, name changes, VIP-style perks - all priced in RB _(started 2026-11-25 09:45 (UTC+0))_
- [~] **Earning RB**: missions and campaign chapters, daily login rewards, dailies/bounties/challenges, achievements,
      boss and raid first-clears, exploration finds (vistas, SIN imprints), event participation, level milestones _(started 2026-11-25 09:45 (UTC+0))_
- [ ] Earn rates tuned so everything is reachable by playing (no grind walls); single player and multiplayer both earn
- [x] Server-side RB ledger per character (balance, history, anti-duplicate), shown in the existing wallet UI (`rb_balance`) _(done 2026-11-25 09:40 (UTC+0))_
- [x] HUD store button (red bean icon) opens the Red Bean Store in the game's own shop panel, anywhere (replaces the old web store pages) _(done 2026-11-25 15:13 (UTC+0))_
- [ ] "VIP" becomes a free earned perk track instead of a subscription
- [x] No payment code, no purchase flows, no account data collection

## Dropped on purpose
- Real-money purchases, subscriptions, phone authenticator, account recovery and email flows

## Work log (newest first)
- 2026-12-18 17:33 (UTC+0): Campaign, Mission 01 "Everything is Shadow" - the road to WARCOM. After Lieutenant Draper's briefing in Copacabana, your first glide ticks off "Use Glider to Travel to WARCOM". At the WARCOM door stands the original "Enter Mission" device, placed where the 2016 live-server recording saw it. Press E there and "Travel to WARCOM" is done: you load into the mission's own map (Everything is Shadow), at the way in its zone file marks. Inside, the tracker goes quiet on purpose: the game data hides the "Follow Fuller through WARCOM" step from the tracker, as the original did. WARCOM's inside (Fuller, the Aranha, the stealth Chosen fight) is the next part; until then a second device just inside takes you back out to the door. Also fixed: story missions now come back in the tracker after any zone change.
- 2026-12-18 17:15 (UTC+0): Four Chosen dailies join the daily missions.

Each day you get 3 daily missions at random from a pool (as the wiki's 'Daily Mission' page describes). Until now the Chosen dailies were left out because the world had no Chosen in it. Now that Chosen drop pods, strike teams, Chosen thumpers and outpost sieges happen, four of them are in the pool:
- DAILY: The Unstoppable Force: kill 3 Chosen Juggernauts (the count from the wiki)
- DAILY: Chosen Hunter: defeat 15 Chosen (the data has no count; 15 is ours)
- DAILY: Follow the Smoke Trail: destroy a Chosen drop pod
- DAILY: Circle the Wagons: hold an outpost against a siege, or reclaim one
The pool is now 14 missions. Rewards are the same as the other dailies (1,000 XP and 50 Crystite, ours).

Still left out: the Chosen dailies about blockades, harvesters, watchtowers, convoys, elite Chosen and headshot kills, because those systems do not exist yet.

Checked: the server self-test (14 in the pool, 3 a day, a new pick each day) and a siege run in game without errors. Because the day's 3 are random, none of the four new ones came up in my test runs, so I have not seen one complete in play yet; they count the same way as the other dailies.

Also checked weather: the 2016 game has no weather message and no weather screen (rain and fog are the map's own scenery), so there is nothing for the server to send; day and night already run at the original speed.

Release date still TBA; nothing to download yet.
- 2026-12-18 17:08 (UTC+0): New wandering encounter: LGV Ambush.

While you are driving an LGV, every 20-35 minutes an ambush site can turn up 70-100 m from you: three Wrecked LGVs, a Civilian Hostage calling for help, and an Anti-LGV mine nearby. Drive within 3 m of the mine and your LGV is destroyed and you are thrown out, so watch for it, or disarm it on foot with E. Come within 30 m and six Black Hills bandits attack you; two of them shoot the hostage. With every bandit down a reward crate appears with the map marker 'Bandit Ambush Reward': opening it gives everyone within 150 m 1,500 XP and 30-50 Crystite, twice that if the hostage is still alive.

The wrecks, mine, hostage, bandits and marker are the game's own; the timing and reward amounts are ours, because those were server data and are lost.

Tested in game: wrecks, hostage and bandits draw (picture); with two bandits shooting it the hostage lasted about a minute; both payouts (hostage alive = double, hostage dead) worked. Not tested in play: the mine blowing up a driven LGV (the code is in, but a test run cannot drive). No explosion or teleport-in effects yet.

Release date still TBA; nothing to download yet.
- 2026-12-18 16:57 (UTC+0): New wandering encounter: Captive Civilians (the wiki's 'Distress Call').

When you are near Broken Shores or Nutretic Processing (the two places the original had it), every 25-40 minutes a bandit camp can turn up 120-220 m from the outpost, with the map marker 'Captive Civilians' and a chat line pointing the way. Three Civilian Cages stand there, each with a Captive Civilian inside, guarded by Black Hills bandits and two Bandit Hounds. Come within 35 m and they attack (with the camp's own lines, like 'Huh? Aw man! How'd you find us!?'). Once the gang is down, open each cage with E: the civilian walks out to the middle of the camp, thanks you ('We'll rest up then head back to town, thanks again.') and drops 15-25 Crystite for you. Free all three and everyone within 150 m gets 1,500 XP (plus the usual event Red Beans).

The cages, civilians, bandits, marker and lines are the game's own; the camp spots, timing and reward amounts are ours, because those were server data and are lost.

Tested in game: cages, marker and gang show; the gang attacked; all three cages opened; the civilians walked out to the middle (picture) and dropped Crystite; 1,500 XP paid. Not done yet: the cage's opening animation (the cage looks shut, the civilian walks out through the bars), the pirate camp near Sunken Harbor and its VIP civilians.

Release date still TBA; nothing to download yet.
- 2026-12-18 16:47 (UTC+0): New wandering encounter: The Birds.

Now and then (every 25-40 minutes while you are out in the open) a small Storm Kestrel nesting area turns up 40-60 m from you, with a map marker 'Storm Kestrel Nesting Area' and a chat line pointing the way. Three Storm Kestrel Nests sit there with kestrels about them. As the game's own text says, the birds are not normally hostile but they are incredibly territorial: come within 25 m and they attack. Destroy each nest with E; every nest you destroy brings 2 more kestrels. Destroy all three and everyone within 150 m gets 2,000 XP and 40-70 Crystite (plus the usual event Red Beans). The area goes away if nobody touches it for 15 minutes.

The nests and the birds are the game's own (Storm Kestrel Nest, Storm Kestrel); the timing and the reward amounts are ours, because those were server data and are lost.

Tested in game: the nests draw, the kestrels attack, all three nests destroyed paid +2,000 XP and +44 Crystite (picture). Not checked: the marker on the world map.

Release date still TBA; nothing to download yet.
- 2026-12-18 16:27 (UTC+0): The SIN uplink towers now stand at their outposts all the time, as in the original.

Before, the uplink tower of Broken Shores, Northern Shores and Nutretic Processing only appeared when the Chosen attacked, so those outposts stood empty the rest of the time. Now each tower stands there from the start, facing the way it did in the 2016 recording and with its original lights and screens (the siege towers had neither).

How it plays: when the Chosen attack, they go for the tower that is already there. Hold it and it stays. If it falls it is gone; use the homing beacon and defend it to reclaim the outpost, and a new tower stands there again. If nobody reclaims it, the outpost has no tower until the next attack.

Tested in game at Broken Shores: two attacks held (the same tower both times), one where the tower fell and the outpost was reclaimed (new tower, used again by the next attack), and a picture with and without the tower (left: standing, right: destroyed). An attack at Northern Shores also used its standing tower. Nutretic Processing was not looked at in game.

Also checked: the Codex datapads from the last update. The only achievement that counts codices is 'Codex Collector: Homecoming' (4 codices inside the Homecoming mission), and the 2016 game has no codex screen, so the open-world datapads did nothing you could see back then either.

Release date still TBA; nothing to download yet.
- 2026-12-18 15:51 (UTC+0): Three fixes and one check.

1. The launcher no longer gets stuck when another program uses port 5000. Some programs (on this PC it was Salad) answer on port 5000, the port Firefall Reborn's local web server uses. The launcher took that program for its own server and stopped with 'could not create your account (404)'. Now it checks who answers; if it is not ours, it moves its web server to the next free port (5001 in the test) and tells the game to use that. Tested with the real game: account ready, world entered. Not covered yet: playing with a friend over Steam when host and guest end up on different ports.

2. Every battleframe's level and XP now reach the game at login. Before, the game only learned them after the first kill, so the Dashboard's battleframe list was empty and a script error showed on every start. Now all five starter frames (and the frame you wear) are sent at login and after every XP award, the same way the original 2016 server did (it always sent the full list). In 4 test starts the old error showed once: a timing issue inside the game client remains. A second line, 'elitelevels cache', still shows in the log; it only matters at max level and the original server never listed starter frames there either.

3. Codex datapads: an earlier check said Codex objects (13 of them around New Eden) draw nothing. That was wrong: they are small datapads lying flat on the ground and draw fine, with their yellow/blue glow (picture). What reading one does is not checked yet.

4. Two other log errors looked at: one is in Red 5's own PvP end-of-match screen (not used here), and six missing particle textures are missing from Red 5's own game files too. Nothing of ours.

Release date still TBA; nothing to download yet.
- 2026-12-08 09:55 (UTC+0): Two checks and one small fix. First, weapons: every distinct weapon model in the game data, 158 of them (player weapons, NPC weapons and carried objects such as bomb parts and crates), was put in the hands of an Accord Soldier and photographed in daylight. All 158 draw a textured model; none is white or missing. The screenshot is one sheet of 20 from that run. This is a rough check: the weapon is small in the picture, it is held by an NPC and seen in third person only, so a fine paint error would not show. Second, fast travel follow-up: the arrival spot was looked at for all 12 outposts that have a price, and each one puts you in the open at the outpost. The map menu's own rules were run too: it offers Teleport for Copacabana and Broken Shores, not for a watchtower, and after Broken Shores fell to the Chosen it hid the option and the server did not move the player. The map's resource scan mode also works: each outpost shows 'Resources Detected' with Crystite. The fix: the world map was only revealed on foot; driving into an area now reveals it as well. That fix is one line that calls the tested walking code, but it has not been driven yet: the test rig cannot hold a key down. Still to do by hand: that drive, clicking Teleport on the map with the mouse, and a second player at someone else's thumper.
- 2026-12-08 08:02 (UTC+0): Fast travel from the world map works again, as in the original. Open the map, right-click an outpost, pick Teleport and confirm: the outpost's price is taken from your Credits and you arrive there. The menu and the confirm step are the game's own; what was missing was the server's answer, so until now the choice did nothing. Prices are the ones recorded from the live game in November 2016: 50 Credits for Copacabana, up to 75 for the far outposts. Watchtowers have no price and cannot be travelled to, as before. An outpost held by the Chosen refuses. Tested: the client's own teleport request to Broken Shores, then Trans-Hub and Copacabana; 70, 65 and 50 Credits taken and the arrival on open ground each time (screenshot: arrival at Trans-Hub). With too few Credits nothing happens and chat says the price. Not known from the recordings: the exact spot the original put you on; ours is beside the outpost's centre. Not checked yet: the arrival spot at the other nine outposts, and clicking through the map menu by hand (the same request was sent by script).
- 2026-12-08 07:48 (UTC+0): Follow-up on the original thumpers. Three things. First: three thumper items have now been tried through the real item path (take it from the inventory and use it), not only with a test command. Personal Thumper III, Squad Thumper III and Personal Tiki Thumper III each call down their own thumper, with their own model and name on the tracker entry; the screenshot shows the Tiki one. Second: the ending is cleaner. When the dig is done the thumper now reports itself completed, the tracker entry leaves at once, and then it lifts off. Before, the entry stayed on screen reading 'Thumping' with a stopped timer for the whole lift-off. Third, for anyone who read the last note: the picture freezes seen during testing were not in the game. The game kept drawing the whole time; it was our test screenshot tool going stale, and that tool is fixed. Not covered yet: a second player standing at someone else's thumper, and sending a thumper back early. How long the original stayed on 'completed' before lifting off is not known, ours is 2 seconds. Next: the glider and teleport screens, now that the client knows the outposts.
- 2026-12-08 06:55 (UTC+0): Thumper items now call down the original thumper. Until now every thumper item showed as the same Accord Thumper with our own stand-in progress bar. Now the game client draws the thumper that belongs to the item (Personal, Squad, Tiki, each with its own model) and its original displays, exactly as it did on the live servers: the tracker entry on the right with the thumper's name, 'Defend <player>'s Thumper', the distance, a timer with the state (Initializing, then Thumping) and the Integrity and Capacity bars, plus the Thumper Status ring floating above the thumper. Integrity drops as creatures hit it; at zero the thumper is destroyed and the entry goes away. When the dig completes the thumper lifts off and the rewards are paid as before. Compared with a 2016 player screenshot: the tracker lines are the same. How: the original game sent a thumper as its own kind of object (a resource node), which our server never did; the object's layout and state numbers were read out of the 2016 client itself. Second fix: when the Chosen take an outpost in a siege, the land around it now turns red on the world map, as in the original (before, only the icon changed). The cause was on our side: the server was holding back the outpost's change of owner. Not covered yet: tested with one player and the Personal Thumper II; Squad and Tiki thumpers and a second player still need a check, and sending a thumper back early is not built. Next: more side-by-side checks against original screenshots.
- 2026-12-08 05:51 (UTC+0): Two follow-ups to the outposts that went in earlier today.

Walking into an outpost's area now shows its name across the screen (Broken Shores, Copacabana and the rest), and the minimap names the area you are in, as in the original.

Sieges now show on the map: when the Chosen destroy an outpost's SIN uplink, the outpost's icon on the world map turns red, and it turns back when the outpost is defended or reclaimed. Not there yet: the red area around a lost outpost that the original map showed. The game can draw it (it does for an outpost that is already lost when you log in), but not yet for one that falls while you play.

Also checked against original pictures today, with nothing to fix: the Omnidyne-M LGV, the Cobra Cycle, the Accord Thumper and the five basic battleframes. One difference found and still open: the thumper display. The original showed a timer with Integrity and Capacity bars and a large status ring above the thumper. Ours shows less. That is next.
- 2026-12-08 05:10 (UTC+0): The world map now shows in its real colours, with the town names and level ranges on it, as in the original game. Before this it was washed blue and had no names.

The cause: the game colours land on the map only around friendly outposts, and our server did not send any. A recording of the live game from November 2016 holds all 24 outposts of New Eden (Copacabana, Broken Shores, Nutretic Processing, the watchtowers and the rest), so they are now sent exactly as Red 5's server sent them: same place, same reach, same name and level range.

A correction to the earlier post about exploring: land around an outpost shows on the map even before you have been there. That is how the original works. Only land outside the reach of every outpost stays dark until you walk into it.

One tower was held by the Chosen on the day of the recording. It is shown as Accord-held for now, because winning towers back is not in yet.
- 2026-12-08 03:01 (UTC+0): The world map is now revealed as you explore, the way the original game did it. Each area of New Eden (Copacabana, Sunken Harbor, Thump Dump and the rest, 47 in all) shows on your map once you have walked into it, and it stays revealed for that character for good. Areas you have not visited yet stay dark.

This replaces the first fix from earlier today, where the whole map was shown from the start. Which area is which comes from the game's own data, so the borders are the original ones.

Your character starts with the area it stands in. Everything else fills in as you travel. Not known from the old recordings: whether the original also revealed areas through missions or levels. For now only walking in counts.
- 2026-12-08 02:59 (UTC+0): Two fixes around starting the game, and one correction.

Character select shows your battleframe in its real colours. The frame on the pedestal was drawn plain white for every character. It now wears the default paint of the frame you have equipped, taken from the game's own data: a Firecat stands there in red and cream, a starter frame in white and grey with its orange glow.

Sharper picture on first start. The 2016 game does not know today's graphics cards, so on a fresh install it fell back to Medium quality with low shadows, no ambient occlusion and no anti-aliasing, which made everything look flat. The launcher now writes High settings the first time you start the game. If you already have your own video settings, they are left alone.

Correction to an earlier post: I wrote that the Starter Packs advert screen works at all the kiosks in Copacabana. It has been seen working at three of the four. The fourth has not been checked yet.
- 2026-12-08 02:35 (UTC+0): The world map works again. Open it and you now see the land, the roads and the rivers under the markers, with the region name on top. Before, the flat map was black unless you zoomed all the way out to the globe.

Cause: the game only draws the parts of the map your character has unlocked, and our server never told the game about any unlocked region, so every region was faded out to black. The server now sends the regions as unlocked.

One difference from the original game: there the map was revealed region by region as you explored. For now everyone sees the whole map from the start. Discovery by exploring is not built yet.
- 2026-12-08 01:07 (UTC+0): Battleframes were being drawn without any paint. The server never told the game which colours a player's frame wears, so every player frame showed plain white armour, whatever frame it was.

What changed:
- Every player battleframe now gets its own default paint from the game's data, the same way NPC frames already did. Example from testing: the frame in the screenshot was plain white before and is now its proper red and cream.
- Things a player builds wear the owner's colours. The Engineer's Heavy Turret was drawn solid yellow; it now takes the paint of the frame that placed it. The colour layout comes from a 2016 recording of the live game (a Heavy Turret next to its owner's frame).
- Checked while here: the remaining 46 kinds of world fixtures that got their screens, holograms and lights back yesterday. All of them draw.

Not covered yet: paint you pick yourself is not saved, so each frame shows its default colours for now. Only one frame and one turret were checked in game. The Codex stand still shows no screen.

Next: the rest of the texture check (other frames, vehicles, loot, other zones).

Release is still TBA, nothing to download yet.
- 2026-12-07 23:57 (UTC+0): Town terminals and stations now show their holograms and lights, like on the live servers.

What changed: until now every terminal in town stood there dark. The original server kept a set of status effects on each of them (power on, the floating hologram icon, glowing lines, idle animation) and the game client draws those by itself once the server sends them. Our server sent none. Now it sends the same effects the live server did, taken from the 2016 gameplay recording: 56 kinds of objects.

Checked in game: Battleframe Garage (wrench hologram), Battleframe Station, Marketplace Terminal, Molecular Printer, Army Terminal, New You, LGV Rental Terminal and Accord Terminal all light up. Glider Pads still launch you once per step, as before.

Also checked: the Starter Packs kiosks. Their advert screen (Red Bean Packs) has been seen working at three of the four real kiosks in Copacabana (the fourth not checked); it is part of the map itself. Nothing to fix there.

Not covered yet: objects that were not in the 2016 recording get no effects (we do not invent them). Effects that only ran for a few seconds in the recording (a Teleportal in use) are left out on purpose. The Codex stand still draws nothing. Ore deposits, bandit camp barricades and pickups got their recorded effects too but have not been looked at one by one yet.

Next: the rest of the texture check (parked vehicles near the Accord building, HD texture pack compared with the original files).
- 2026-12-07 05:59 (UTC+0): Done: Sandsharks render untextured grey (owner screenshot 2026-12-05, Vomica the Noxious): every sandshark model (chassis
- 2026-12-07 05:45 (UTC+0): Started: Sandsharks render untextured grey (owner screenshot 2026-12-05, Vomica the Noxious): every sandshark model (chassis
- 2026-12-07 05:42 (UTC+0): Sandsharks back in Super Bugs (paint now matches the live server; the grey look is NOT fixed): Sandsharks render untextured grey (owner screenshot 2026-12-05, Vomica the Noxious): every sandshark model (chassis
- 2026-12-05 07:40 (UTC+0): New wandering encounter from the original game: the Wounded Bandit. In the original, you'd come across a bandit calling for help - and it was a setup.
- Every 25-40 minutes while you are out in the open, someone calls for help 30-50 m away (chat tells you how far and which way).
- Get close and the wounded bandit begs for medical supplies; there are some 20-30 m away.
- Bring them back to him: he shields himself and calls Big Brother, who teleports in with a shotgun and homing missiles.
- Kill Big Brother: everyone within 150 m gets 1,500 XP. The bandit panics and gives up the location of his stolen supplies (a crate worth 40-70 Crystite, marked on the map) - unless he lied, which he does about one time in four, just like the original. After that, his life is yours.
Tested in the live client: from the call for help to the crate.
- 2026-12-05 07:32 (UTC+0): New wandering encounter from the original game: the Distress Beacon. In the original, a player out in Coral Forest would find an Accord supply crate with a distress beacon on it - and it was a trap.
- Every 20-35 minutes while you are out in the open, an "Accord Distress Beacon" marker appears 30-50 m away (the game's own marker), at an Accord supply crate with its yellow beacon lights.
- Use the crate: it throws you into the air and bandits break out and run off with the supplies.
- After a few seconds they turn and fight. Each bandit you kill drops a Stolen Supplies crate (the marker changes to "Stolen Supplies") worth 20-35 Crystite.
- Get all the supplies back: everyone within 150 m gets 1,500 XP.
- Not yet: the short stun after the launch (the original also disabled you for a moment).
Tested in the live client: from the marker to the last crate and the payout.
- 2026-12-05 07:13 (UTC+0): New wandering encounters from the original game: Super Bugs. In the original, a player out in Coral Forest would hear a loud rumbling and get a map marker to something that looked normal - until it was not. Two of the three kinds are back:
- Every 25-40 minutes while you are out in the open, a "Seismic Activity Detected" marker appears 40-60 m away (the game's own marker for it).
- Aranha nest: shoot the nest open and Kalidor the Giant comes out, a named Giant Aranha who keeps calling small Aranha to help him.
- Culex hive: walk up to it and three waves of Culex pour out; kill them all and Akreatrix the Untame, a huge Culex with a ranged stinger, comes for you.
- Kill the boss: everyone within 150 m gets 2,500 XP and 60-100 Crystite, plus the boss's own loot. Wandering encounters paid less than world events in the original, so these do too.
- The third kind (a resource deposit hiding Vomica the Noxious, a Sandshark) works, but it stays out of the rotation for now: every Sandshark model in the game renders untextured grey (spotted while testing). That is on the roadmap to fix.
Tested in the live client: all three kinds, from the marker to the boss kill and the payout.
- 2026-12-05 06:54 (UTC+0): New world event from the original game: the Bandit Cache. In the original game (patch 0.7.1725) a small bandit encampment could appear near you out in New Eden: a fire, awnings, supply crates and a few watchmen. Now it is back:
- Every 20-35 minutes, while you are out in the open, a bandit camp sets up 40-60 m away and shows on your map as "Bandit Cache".
- The camp is the real one: its layout is copied piece by piece from a camp seen in a 2016 recording of the live game - seven bandit caches, two shelters, torches, a campfire, barricades and the automated callbox, each at its recorded spot and facing.
- The bandits are the gang seen around that camp: Black Hills Bandits, Shotgunners and Hounds.
- Walk within 30 m and the watchmen set off the callbox: three waves of bandits come in, 20 seconds apart, then the Black Hills Leader arrives.
- Kill the leader: everyone within 150 m gets 3,500 XP, and his datapad unlocks the caches.
- Open each cache with E: 15-30 Crystite each, and a 1 in 4 chance of an Explosive Device.
- The camp packs up 5 minutes after the leader falls, or after 15 minutes if nobody comes.
Tested in the live client: camp placed, callbox triggered, all three waves and the leader arrived, the leader's death paid out and the caches opened.
Not yet: the bandits do not teleport in with an effect, and the datapad is not a pickup (killing the leader unlocks the caches).
- 2026-12-05 06:29 (UTC+0): Enemy AI no longer just side-steps left and right while shooting you. Reported by a player: in a fight, enemies ran to about 12 m and then strafed side to side forever. Every enemy type was checked against what survives of the game's own behaviour data (archetype names and tuning: combat distance, distance jitter, walk-in-combat, strafe chance, leash distance, wander distance), and movement is now per type:
- Soldiers (Chosen troopers, bandits, Accord, Ophanim...): pick a firing spot at their own combat distance (20-30 m by their data) on a flank of you, with a clear line of fire, run there (walk the last few metres), hold it for 3-6 seconds firing bursts, then move to a new spot. Get too close and they back off.
- Move-then-fire enemies (e.g. Vile Carcass): advance, stop, and only shoot while standing; they hold a spot 2.5-4.5 s.
- Snipers: stay back at range, hold a spot 8-14 s, and only fire standing still.
- Stationary types stay put; only the monsters whose data says they strafe still side-step.
- Melee creatures: run in and bite; fixed one that kept running on the spot when it reached you.
- Leash: enemies give up the chase when you are too far from where they spawned (their data, else 60 m plus their sight range) and walk back home.
- Out of combat, creatures and enemies now wander a little around their spawn instead of standing frozen.
Tested in the live client with troopers, a sniper, a Juggernaut, a bandit, a Vile Carcass and an Aranha, measuring each one's distance and movement every second.
Not yet: cover, dive rolls/jukes and squad tactics (the game's behaviour trees were server-side and are lost; these come with the Phase 3 AI behaviours item).
- 2026-12-05 06:06 (UTC+0): Started: Reputation with the 50 factions; faction relations drive who attacks whom Started 2026-12-05: reputation per character with every faction that has tiers (start/min/max and tier nam...
- 2026-12-05 05:43 (UTC+0): Fixes: enemy turrets shoot back, and the Chosen Juggernaut no longer one-shots you

Two follow-ups to the Chosen Thumper event:

1. The Chosen Heavy Thumper Turret now fires at players. It aims at the nearest player in sight within 60 m and hits for 1,375 every 0.9 seconds (a quarter of its weapon's 5,500 damage, which is our tuning). Seizing the thumper still means taking the turret out first, and now it fights back. This works for any enemy turret we place from now on.

2. Bug fix: the Chosen Juggernaut (Strike Teams, outpost sieges, Chosen Thumpers) could kill a full-health level-40 battleframe in one hit: 480,392 damage. Its gatling's 110-round burst was counted as 110 shotgun pellets landing at once. It is the only weapon in the game data built that way. It now hits for one round at a time: about 4,400 per shot at level 40.

Screenshot: my test frame, downed in the open in front of the Chosen Thumper by its guards and turret. Fighting it standing still without cover is not recommended.
- 2026-12-05 05:30 (UTC+0): Done: World events: thumper attacks, Chosen drop pods, crashed thumpers, Melding tornadoes, faction skirmishes Done 2026-12-04: Chosen Drop Pods (deployable 404 + 3 Chosen Shock Troopers...
- 2026-12-05 05:22 (UTC+0): Started: SIN: SIN uplink towers, SIN imprints (collectibles), SIN cards (604 templates) Started 2026-12-05: outpost sieges at Broken Shores, Northern Shores and Nutretic Processing (the out...
- 2026-12-05 05:05 (UTC+0): Done: Event director that spawns encounters on a timer and by player count ("Legend of the Accord" - 100 events) Built 2026-12-05: every world event runs on its own per-player timer (mor...
- 2026-12-05 04:54 (UTC+0): Done: World events: thumper attacks, Chosen drop pods, crashed thumpers, Melding tornadoes, faction skirmishes Done 2026-12-04: Chosen Drop Pods (deployable 404 + 3 Chosen Shock Troopers...
- 2026-12-05 04:46 (UTC+0): Crossfire, seen properly: an Accord squad holding out on a Coral Forest beach while the Convoy Driver radios 'That's an Accord patrol under attack! Go provide backup!' The bandits who jumped them are already down at their feet.
- 2026-12-05 04:36 (UTC+0): Started: World events: thumper attacks, Chosen drop pods, crashed thumpers, Melding tornadoes, faction skirmishes Done 2026-12-04: Chosen Drop Pods (deployable 404 + 3 Chosen Shock Troopers...
- 2026-12-05 03:51 (UTC+0): Started: World events: thumper attacks, Chosen drop pods, crashed thumpers, Melding tornadoes, faction skirmishes Done 2026-12-04: Chosen Drop Pods (deployable 404 + 3 Chosen Shock Troopers...
- 2026-12-05 02:58 (UTC+0): Started: World events: thumper attacks, Chosen drop pods, crashed thumpers, Melding tornadoes, faction skirmishes Done 2026-12-04: Chosen Drop Pods (deployable 404 + 3 Chosen Shock Troopers...
- 2026-12-05 02:30 (UTC+0): Started: World events: thumper attacks, Chosen drop pods, crashed thumpers, Melding tornadoes, faction skirmishes Done 2026-12-04: Chosen Drop Pods (deployable 404 + 3 Chosen Shock Troopers...
- 2026-12-04 18:01 (UTC+0): Started: World events: thumper attacks, Chosen drop pods, crashed thumpers, Melding tornadoes, faction skirmishes Done 2026-12-04: Chosen Drop Pods (deployable 404 + 3 Chosen Shock Troopers...
- 2026-12-04 17:43 (UTC+0): Started: Vendors, quartermasters, the Red Bean Store and other shops (RB is earned in game, see "Store and premium currency")
- 2026-12-04 17:32 (UTC+0): Started: Vendors, quartermasters, the Red Bean Store and other shops (RB is earned in game, see "Store and premium currency")
- 2026-12-04 17:09 (UTC+0): Started: All original missions: 563 (285 achievement-type, 43 secret) with their 1715 objectives and 442 rewards
- 2026-12-04 15:02 (UTC+0): Started: All original missions: 563 (285 achievement-type, 43 secret) with their 1715 objectives and 442 rewards
- 2026-11-26 07:32 (UTC+0): Back to Copacabana
- 2026-11-26 07:28 (UTC+0): Four more real missions
- 2026-11-26 07:20 (UTC+0): Real missions
- 2026-11-26 07:04 (UTC+0): More quest givers
- 2026-11-26 06:58 (UTC+0): Quest givers and new missions in Copacabana
- 2026-11-26 06:46 (UTC+0): Screenshots of today's additions: a Baby Red Panda pet following its owner at the New Eden outpost; Danko the Stalker, one of the four Coral Forest Big Game Hunts (shown here at level 1); and Corporal Belle's Specialty Goods shop in Copacabana, paid in Campaign Tokens.
- 2026-11-26 06:42 (UTC+0): Big Game Hunt - Coral Forest
- 2026-11-26 06:31 (UTC+0): Two more achievements
- 2026-11-26 06:26 (UTC+0): Polymorphs: three more achievements
- 2026-11-26 06:25 (UTC+0): Started: Content achievements (moved here from Phase 2 on 2026-11-26: the achievement system is done, these unlock once the
- 2026-11-26 06:14 (UTC+0): Started: Vendors, quartermasters, the Red Bean Store and other shops (RB is earned in game, see "Store and premium currency")
- 2026-11-26 06:14 (UTC+0): Done: Pets: pet items (Boon Boon Tiki, Baby Red Panda, Ankylot, 9 Tailed Fox) run server-only steps (Subtype127/89): spawn a pet that follows you
- 2026-11-26 04:00 (UTC+0): Done: Vehicle and glider-pad rentals: the shops' "Activate Rental" items (Cobra K-12, Cheetah, Locust; Crystalwing and
- 2026-11-26 03:53 (UTC+0): Done: Resource gathering: thumpers (personal/squad/stock tiers, call down, defend waves, return/salvage crashed ones),
- 2026-11-26 03:29 (UTC+0): Started: Resource gathering: thumpers (personal/squad/stock tiers, call down, defend waves, return/salvage crashed ones),
- 2026-11-26 03:19 (UTC+0): Started: Resource gathering: thumpers (personal/squad/stock tiers, call down, defend waves, return/salvage crashed ones),
- 2026-11-26 03:00 (UTC+0): Done: Achievements must work. The client never calls Steam stats (Red 5's servers unlocked them), so our own process
- 2026-11-26 02:47 (UTC+0): Started: Exploration ones first (vistas, hidden landmarks, SIN imprints, "stand in the palm of the hand"): the 9 vistas, 9 hidden zones (Mushroom Rock, Colossal Remains = the palm of the ha...
- 2026-11-25 16:56 (UTC+0): We checked every item the shops sell by buying and using each one in the game. 

Fixed:
- All 10 thumpers (Personal and Squad Thumper I-III, the Tiki thumpers) did nothing when used. They now call a thumper down in front of you and start the thumper fight: defend it while it digs, then collect the haul. For now every tier digs like the Accord Thumper.
- The 4 one-use vehicles (1-Use Cobra, Zephyr, Vapor LGV, Locust Chopper) did nothing either. Now the vehicle appears in front of you - press E to drive. The first one unlocks the Test Drive achievement.

Working as they should: Fireworks, King Cake, Jump Pad and Glider Pad, Mobile Battleframe Station, Accord Supply Cache, Ranger Supplies, XP and Reputation boosts, Emergency Glider, Celestial Wings and the Red Bean Medkit. The Recharging Ammo Pack only works when your ammo isn't full, as in the original, and isn't used up if it can't work.

Taken out of the shops for now: the 8 'Activate Rental' items (vehicles and glider pads) and the 4 pets. In the original they needed parts of Red 5's servers that are lost (a garage for rented vehicles, pets that follow you), so using them did nothing - we won't sell something that doesn't work. They come back once those parts are rebuilt (both are on the roadmap now). The Red Bean Store has 10 items until then.

Tested in the game: a Personal Thumper I started the thumper fight, a 1-Use Cobra LGV put a Cobra XLR in front of the player, each was used up once, and the store now lists 10 items. Release date still TBA, nothing to download yet.
- 2026-11-25 16:40 (UTC+0): Started: Progress counters for "do X n times" achievements (kill counts, thumper returns, 25 races, distances)
- 2026-11-25 16:34 (UTC+0): Started: Progress counters for "do X n times" achievements (kill counts, thumper returns, 25 races, distances)
- 2026-11-25 16:11 (UTC+0): Roadmap clean-up: we went through every item and fixed the ones that were marked wrong. 15 things that are already partly working were still shown as not started. They now show as in progress:

- Battleframe abilities (all 5 frames), turrets and deployables, the original enemy roster
- Original missions and the Accord campaign (Mission 1 is being rebuilt) and its instances
- XP and levels, inventory and equipment, vehicles, thumpers and resource gathering
- Daily login rewards and the store, world events (thumpers, melding repulsors)
- Chat, squads and emotes, the in-game panels (the store now opens in the game), the single/host mode switch

Also ticked off: 'no payment code, no purchase flows, no account data collection' - it holds, Reborn has none. Phase 1 (launcher and install) and Phase 7 (our own server) are both marked DONE in their headings. Nothing was ticked that isn't done. Overall progress went from 29% to 35%: the bar gives part credit to items in progress (35 of 140 items are fully done).
- 2026-11-25 16:09 (UTC+0): Done: Unlock plumbing + persistence: in-game unlocks, saved per character, no double unlock (Steam sync dropped: owner chose (a)).
- 2026-11-25 16:03 (UTC+0): Why Firefall's Steam achievements can't unlock in Reborn: Valve lets each game decide who may unlock its achievements, and every Firefall achievement is set to 'official game server only'. Only Red 5's own servers, using Red 5's private publisher key, could ever unlock them. We tried both ways a fan project can: from the game itself, and by running as a Steam game server. Steam refuses both. Getting round that would mean breaking Valve's and the publisher's protection, which we won't do; only the rights holder could change it.

So achievements now live inside the game, where Firefall always showed them: the Atlas Records panel. All 285 of the game's achievements are there (the 117 Steam ones included) with the game's own ACHIEVEMENT UNLOCKED! banner, and each one pays its Atlas Points in Red Beans, once per character. Your achievements and Atlas Points are saved on your character.

The Steam thread title is updated to match: it now says 'achievements back in game' instead of 'all 117 achievements'. Release date still TBA, nothing to download yet.
- 2026-11-25 15:54 (UTC+0): Started: Achievements must work. The client never calls Steam stats (Red 5's servers unlocked them), so our own process
- 2026-11-25 15:35 (UTC+0): Started: Earning RB: missions and campaign chapters, daily login rewards, dailies/bounties/challenges, achievements,
- 2026-11-25 15:27 (UTC+0): Started: Earning RB: missions and campaign chapters, daily login rewards, dailies/bounties/challenges, achievements,
- 2026-11-25 15:13 (UTC+0): Done: HUD store button (red bean icon) opens the Red Bean Store in the game's own shop panel, anywhere (replaces the old web store pages)
- 2026-11-25 09:46 (UTC+0): The shops in New Eden, taken in the game today: Luau Larry (luau thumpers, Cobra LGV, fireworks), Supply Officer Cross in Copacabana (thumpers, glider and jump pads, Mobile Battleframe Station), the Accord Quartermaster (Ranger Supplies, Accord Supply Cache, Squad Thumper III, Emergency Glider), an LGV Rental Terminal (1-use LGVs, Locust Chopper, 1-day rentals) - all priced in Credits - and the Red Bean Store at the Starter Packs kiosks, priced in Red Beans (shown as Red Bean Reward Tokens; RB is earned by playing, 100 a day for logging in for now).
- 2026-11-25 09:40 (UTC+0): Done: Server-side RB ledger per character (balance, history, anti-duplicate), shown in the existing wallet UI (rb_balance)
- 2026-11-25 09:18 (UTC+0): Started: Dialogue and voice: 39,261 dialogue script lines wired to NPCs and missions; battle chatter
- 2026-11-25 09:04 (UTC+0): More shops: there are now four more places to spend Credits in New Eden, and buying works end to end.

- Supply Officer Cross (Copacabana) and Supply Officer Booker: walk up and press E to open their shop. They sell field supplies: Personal Thumper I/II/III (500 / 1,500 / 4,000 Credits), Squad Thumper I/II (2,500 / 5,000), 1-Use Glider Pad (300), 1-Use Jump Pad (200), 1-Use Mobile Battleframe Station (800) and Recharging Ammo Pack (2,000).
- Accord Quartermaster (by the Army Terminals in Copacabana): press E to open his shop. He sells Accord Supply Cache (1,000), Accord Emergency Glider (1,500), Ranger Supplies (750), Squad Thumper III (9,000), 1-Use Mobile Battleframe Station (800) and Recharging Ammo Pack (2,000).
- LGV Rental Terminals (three in New Eden): 1-Use Cobra, Zephyr and Vapor LGVs (600-800), 1-Use Locust Chopper (2,500) and 1-day rentals of the Cobra K-12, Cheetah Model S and Locust (1,500-3,000).
- Tested one purchase each at Luau Larry, Supply Officer Cross, the Accord Quartermaster and an LGV Rental Terminal: the Credits are taken, the item lands in your inventory and is still there after logging out. If you cannot afford something, the game refuses it before asking the server.

The original stock lists were kept on Red 5's servers and no recording ever opened a shop, so these lists are ours, picked from the game's own items to fit each seller. Not done yet: checking that every bought item works when used (some calldowns and rentals may not yet), shops in the other zones, NPC greetings and the Red Bean Store. Release date still TBA, nothing to download yet.
- 2026-11-19 00:54 (UTC+0): Started: Vendors, quartermasters, the Red Bean Store and other shops (RB is earned in game, see "Store and premium currency")
- 2026-11-18 23:57 (UTC+0): Started: All NPCs: 453 town/story characters (vendors, quest givers, ambient wanderers, guards) with interactions
- 2026-11-18 23:07 (UTC+0): Vehicles: pressing E next to a bike now gets you in. Found in a playtest: after !vehicle 28 the Cobra Cycle stood there but E did nothing. Cause: when you look at something, the game asks the server what you can do with it, and the server never answered for vehicles, so no prompt appeared and E was ignored. Now an empty vehicle within 5 m answers with the 'get in' interaction: the bike gets the highlight outline, and E puts you in the driver seat with the vehicle HUD (speed, gear) and the driving tips (W/S accelerate/reverse, A/D steer, Space brake). Tested with !vehicle 28 on the test client (seat + HUD confirmed); the real E key press still needs a check in normal play. Still being worked on: the world map is black unless zoomed all the way out to the globe - found where the game draws it, fix in progress. Release date still TBA, nothing to download yet.
- 2026-11-18 16:31 (UTC+0): The first step of the story campaign works.

Lieutenant Draper is back in Copacabana, standing where he stood on the live servers (taken from the recording). Walk up to him, look at him and press E to talk. He gives his original voiced briefing, with his portrait and subtitles ('Captain Fuller has returned to the WARCOM facility, and needs your help.'), and Accord Mission: Everything is Shadow starts in your mission tracker with the next objective, 'Use Glider to Travel to WARCOM'.

The objective texts are the game's own, read from its mission data.

Not there yet: mission progress isn't saved between sessions, and the next part (gliding to WARCOM and the mission inside) is what we're rebuilding next. Release TBA, nothing to download yet.
- 2026-11-18 16:25 (UTC+0): We've started rebuilding the Accord story campaign, mission by mission, as close to the original as we can. First up: Mission 1, 'Everything is Shadow'.

What we have so far:
- The mission's own map (WARCOM) is in the game files and loads.
- The original voice acting works. The server can play any of the game's dialog scenes, with the voice, the character portrait and the subtitles, exactly as the old server did. Tested: Lieutenant Draper's intro ('ARES, 35? I'm Lieutenant Draper.').
- The whole mission script is in the game files as dialog lines: Draper's briefing in Copacabana, gliding to WARCOM, Captain Fuller inside, Aranha in the halls, the forced blast door, the fallen security team, the stealthed Chosen ambush revealed by the fire-suppression halon, the Arclight data, the Ultimate Ability fight and the trip back to New Eden. We've written it all out in order.
- The live-server recording shows exactly where Lieutenant Draper stood in Copacabana.

What has to be rebuilt by hand: where things are inside WARCOM, the doors, consoles and enemy waves, and the order of events. No guide for this mission survives online, so we're working from the game files and the dialog.

Next: Draper in his real spot and talking to him to start the mission. Release TBA, nothing to download yet.
- 2026-11-18 16:06 (UTC+0): Missions now appear in the game's own mission tracker (top right), the way the live servers showed them, not just in chat.

- When you start a mission, its name and current objective appear in the tracker, for example 'Pest Control - Go down to the beach'.
- Kill objectives show their count ('Defeat 3/10 enemies').
- Each objective updates as you go and is marked done when finished.
- Abandoning a mission clears it from the tracker.

How: the live-server recording contains exactly how the old server drove this tracker. The mission name comes from the game's own mission list; the objective texts can be anything, which is what the story missions need.

Also looked at: the main Accord story campaign is all in the game files, in order (from 'Everything is Shadow' to 'Homecoming'), with every objective's text, for example 'Meet with Lieutenant Draper', 'Use Glider to Travel to WARCOM'. What made each objective happen (the NPCs, the instanced areas, the scripted events) was on Red 5's servers and has to be rebuilt.

Tested in game: Pest Control appeared with its first objective, and abandoning it cleared the tracker. Not tested yet: finishing a whole mission. Release TBA, nothing to download yet.
- 2026-11-18 15:58 (UTC+0): Races now use the objective tracker too: 'Limited Time Trial - Reach the finish line', your checkpoints (0/5) and a Time Remaining bar that runs down. Release TBA, nothing to download yet.
- 2026-11-18 15:55 (UTC+0): The known loot bug from earlier today is fixed: loot you pick up now flies to you and disappears, as it should.

What was wrong: when you pick something up, the game waits for the server to confirm before it removes the item from the ground. Our server did send that confirmation, but its own 'what can this player see' system forgot about loot about a second after it dropped, and then threw the confirmation away. If you picked something up within that first second it worked; otherwise the item stayed on the ground and the game kept asking for it. That's why it looked random.

How we found it: we read how the game client handles loot (which messages remove an item and what it checks), then watched the running game while picking things up. That showed the confirmation never arriving, and our server's log showed where it was being dropped.

Tested in game: loot dropping right on top of you and loot you walk onto both disappear after pickup now (both stayed every time before), and the Crystite goes into your inventory once. Release TBA, nothing to download yet.
- 2026-11-18 15:37 (UTC+0): Two things from playtesting:

1) Fixed: flying creatures could not be hurt. The server kept creatures like the Culex at ground level, but the game draws them hovering several metres up. Shots aimed at what you see went over the server's idea of where the creature was, so its health never dropped. Flying bodies (Culex, drones and the like) now have a hit area that reaches up to where the game draws them. This is our estimate of the hover height and still needs checking in real play.

2) Known bug: loot that stays on the ground after pickup. Picking loot up always works: the Crystite or item goes into your inventory and the pickup notice shows. But sometimes the crystal stays on the ground afterwards. In our tests the same setup sometimes cleared it and sometimes didn't, so the cause is inside the game client, not in what the server sends. Next step is to look at how the game itself removes picked-up loot, instead of guessing. Release TBA, nothing to download yet.
- 2026-11-18 15:02 (UTC+0): Started: Mission waypoints, map markers (398), UI hints, tutorials (410 tutorial cards)
- 2026-11-18 14:47 (UTC+0): Kill loot now drops on the ground like it did on the live servers, instead of going straight into your bag.

When a creature dies, its loot lies where it fell: Crystite crystals, Health and Ammo Powerups, gear. Point at it to see what it is (for example '4x Crystite'). Walk over it to pick it up, and the usual pickup notice shows.

- Gear belongs to whoever got the kill. Crystite and power-ups are free for anyone.
- Health Powerups only get picked up when you're hurt.
- Loot left lying around disappears after 2 minutes. That's our choice; the original time isn't known.

How we know: the live-server recording turned out to contain 108 pieces of ground loot. That showed us exactly how the server described loot on the ground and what the game sends when you walk over it. (This corrects my earlier note that the live game picked loot up automatically.)

Tested in game: a kill dropped Crystite and a Health Powerup on the ground; walking over them picked both up, they disappeared, and the Crystite count went up. Release TBA, nothing to download yet.
- 2026-11-18 14:23 (UTC+0): You can salvage items again.

Salvaging takes an item from your inventory and gives you its salvage rewards, using the game's own salvage tables (36,296 items can be salvaged, with 167 different reward sets). Stacks are salvaged per unit. The item leaves your inventory and the rewards arrive with the usual loot notice.

Tested in game: salvaging an Ammo Pack gave 3 Research Points. Items without salvage rewards, such as Credits, are refused and nothing is taken.

Not tested yet: clicking Salvage in the inventory window itself (tested through the server so far). The gear you start with can't be salvaged yet; only items you loot can. Release TBA, nothing to download yet.
- 2026-11-18 14:05 (UTC+0): Boss mechanic back: Giant Aranha mini-bosses lay egg sacks during the fight, and Aranha Hatchlings come out of them.

How: the egg-sack move is in the game files, but it only plays the boss's animation. What hatched from it was in Red 5's lost AI scripts. The server now rebuilds that part: after the animation, 3 Aranha Hatchlings appear beside the boss at its level, on the boss's own cooldown from the game files (15 s for the main one), with at most 9 hatchlings alive around it. The number 3 is our choice.

Also from the creature behaviour settings:
- More special moves are read, including the Fire Hisser's Flutter and the Crystal Aranha's ability.
- 255 gunner types now hold their own preferred combat distance.

Tested in game: a Giant Aranha laid two egg sacks 22 seconds apart, with 3 hatchlings each time. Release TBA, nothing to download yet.
- 2026-11-18 13:56 (UTC+0): Started: AI behaviours: wander, aggro, chase, ranged, flee, group tactics (behaviour strings in dbcharacter::Monster)
- 2026-11-18 13:51 (UTC+0): Started: Drops: loot tables, crystite/resources, salvage
- 2026-11-18 13:32 (UTC+0): Started: Elites, bosses (e.g. Baneclaw) with phases and mechanics; mini-bosses in encounters
- 2026-11-18 13:27 (UTC+0): Fix: bandits and other rifle-carrying enemies (Bandit Punks, Black Hills Bandits, soldiers) were doing only 1 damage per shot.

Their rifles have a placeholder damage of 1 in the game files. The real number came from each creature's own damage modifier applied to the level damage table, so that's what the server uses now. A level-13 Bandit Punk now hits for 43 per shot instead of 1, so bandit camps are a real fight again.

This is our reading of the files. Red 5's exact formula was on their servers, and the live recording has almost no creature hits on the player to check it against. Creatures that already had real weapon damage (Aranhas, Culex and so on) are unchanged. Release TBA, nothing to download yet.
- 2026-11-18 13:18 (UTC+0): Started: Creature spawning and despawning per zone/sub-zone (dbzonemetadata, 565 sub-zone records)
- 2026-11-18 13:07 (UTC+0): Your turrets, Healing Generators and other things you build are no longer safe: creatures now go for them.

- If one of your deployables is closer to a creature than you are, the creature runs to it and attacks it. Ranged creatures shoot at it, melee creatures hit it.
- Deployables now have real health and show their health bar dropping. At zero they're destroyed and disappear, and you get a message ('Your Heavy Turret was destroyed').
- Once the deployable is gone, the creature comes for you.
- Only things players build count: Engineer turrets, Healing Generators, Artillery beacons and the like. Glider Pads, terminals and the Thumper aren't attacked (the Thumper's own fight comes with the encounter work).

Tested in game: a strong creature (level 30) destroyed an Engineer Heavy Turret in about two seconds and then went for the player. Release TBA, nothing to download yet.
- 2026-11-18 09:54 (UTC+0): We went through every ability in the recording of Red 5's live servers and compared it with what our server does.

- Charge (Dreadnaught) now plays out like on the real servers: the charge goes through its three stages one after another, and while charging your turning is locked and gravity is off, exactly the values the live server sent. Before, only the first stage ran.
- The general fix behind it: when an ability's effect ends and starts the next effect (many abilities work in stages like this), that next effect now really goes on your character. This helps a lot of abilities, not just Charge.
- Adrenaline Rush, Incendiary Grenade, Energy Sword, Emergency Response and Healing Wave: the effects and timings follow the game's own data. The recording showed some effects lasting longer, but that turned out to be how the old server tidied up, not a different duration.

Still open: two effects the live server added on top for Incendiary Grenade and Emergency Response come from server-side triggers the game files don't describe; we'll keep working on those. Release TBA, nothing to download yet.
- 2026-11-18 07:21 (UTC+0): Big find for the abilities work. The community group The Melding Wars kept network recordings of the original live game servers, including a 44-minute play session from November 2016, close to the final version of Firefall. We built tools to read them, and for the first time we can see exactly what Red 5's own server did when someone used an ability - including the parts that were never in the game files.

What it showed, and what we fixed with it:
- Speed and fire-rate boosts: the real server told the game client about every speed, turn, gravity and fire-rate change itself. Ours never did, so boosts like Adrenaline Rush (+30% run speed) and Overcharge (+20% fire rate) didn't actually change anything in game. Now they do, matching the recording exactly (Adrenaline Rush: run speed x1.3).
- Follow-up effects: abilities often start a second effect from the first one (Adrenaline Rush's speed boost is one of those). The real server put those on the player too; now ours does.
- Gliding: from a Glider Pad your weapon is put away while you glide and comes back when you land, like on the live server.
- Our basic permissions (what a player may do) turned out to match the live server exactly.

The recording covered Healing Wave, Emergency Response, Incendiary Grenade, Charge, Energy Sword, Adrenaline Rush, a Glider Pad, the Locust bike and more, so we'll keep using it to check other abilities. (The recordings stay private on our side: they can contain other players' details.) Release TBA, nothing to download yet.
- 2026-11-18 06:49 (UTC+0): Two more steps on the battleframe abilities.

Healing Generator heals your friends too: anyone standing near your generator now gets healed, not just you. Tested with two players: the second player's health went up tick by tick from the first player's generator. It also now lasts its real 12 seconds (it was 8).

We checked the abilities against the original game: the in-game descriptions and numbers in the game files, plus the Firefall wiki (the 1.6-era pages match our files exactly):
- Overcharge (Assault): +20% rate of fire, no heat and unlimited ammo for 4 seconds, 30 s recharge. Our version already does exactly that.
- Heavy Armor (Dreadnaught): you take 50% less damage for 6 seconds, 30 s recharge. Confirmed with an automatic test.
- Healing Generator (Biotech): 12 seconds, 5 m heal radius, about 6 health per second. Now matches.

Some ability steps only existed on Red 5's servers. We searched the files the community saved from the old servers as well: they list those steps but almost never their values, so where a step's job is clear from the ability's own description (like Overcharge's unlimited ammo) we build it from that. Release TBA, nothing to download yet.
- 2026-11-18 06:35 (UTC+0): More work on the battleframe abilities item (Assault, Biotech, Dreadnaught, Engineer, Recon).

- All five ultimates (the abilities that need a full supercharge bar) now tested and working: Assault Shockwave (hit for 1051), Biotech Heroism (buffs), Dreadnaught Absorption Bomb (two hits of 1262), Engineer Anti-Personnel Turret (built, and it killed a creature), Recon Artillery Strike.
- Artillery Strike works end to end: the beacon now lands on the ground where you aim (ability shots used to only 'land' on a creature), the beacon appears, and the strike pounds the area (our test dummy died to it); the beacon then goes away.
- Healing Generator (Biotech) works: it's placed, then heals you while you stand near it, and disappears after its time is up.
- These abilities work by putting their effects on the object they create (the beacon, the generator), which our server couldn't do before; that now works for any such ability.
- Your energy bar now uses your battleframe's real numbers (300 to 500 energy, recharging 75 to 125 per second) instead of the same made-up values for everyone. Ability cooldowns already came from each ability's own recharge value.
- Fixed: the Anti-Personnel Turret had 4 million health by mistake; deployables now get their real health.

Still to do for this item: placing a Supply Station or Remote Explosive (needs a real click, which is on the playtest list), the Healing Generator healing friends standing near you (only the owner for now), and some ability steps that existed only on the original servers. Release TBA, nothing to download yet.
- 2026-11-18 05:58 (UTC+0): Done: Gliding and jetpack rules (energy, fall damage)
- 2026-11-18 05:48 (UTC+0): Done: Status effects, buffs/debuffs, damage types, resistances
- 2026-11-18 04:58 (UTC+0): More work on the battleframe abilities after checking every ability on all five frames.

- Stuns and freezes now hold creatures: when an ability freezes or knocks down an enemy (Meteor Strike's impact, the Dreadnaught's Charge and others), the creature stops moving and attacking for as long as the effect lasts.
- Delayed effects now go off: some abilities do their work a moment later (melee follow-ups, timed blasts). Those delayed steps now run, once, at the right time.
- Charges and dashes (Afterburner, Charge): your own dash was already handled by the game; creatures that use the same kind of charge now move too.
- Crash fix: when several rounds hit a creature at the very same moment, it could be 'killed' several times over (extra XP and repeated death messages), and in one test that knocked the game off the server. A dead target now ignores further hits, so it dies exactly once.

Not done yet: placing a Supply Station or Remote Explosive (needs a real click to test, which we'll do in the playtest), and a handful of ability steps that only existed on the original servers with no data left in the game files. Release TBA, nothing to download yet.
- 2026-11-18 02:43 (UTC+0): Two changes.

Your Steam name, everywhere: every player's character now carries their full Steam name - over your head, in chat, in the squad list, in the JOIN window. It's checked every time you start the game, so if you change your Steam name, your character follows. A name you typed on the character screen is replaced by your Steam name the next time you start. If someone else in the same world already uses your exact name, you get a number after it (for example walkingcorpse2). Spaces and symbols are left out (letters, numbers, _ and - stay) so other players can whisper you by name.

Engineer turrets: the Engineer's Heavy Turret ability now really builds its turret where you aim (up to 4 m away, one at a time - placing a new one replaces the old). It fights for you: in our test it shot the first Aranha that came into range. This came out of a check of every ability on all five battleframes; the other abilities that still skip a step (dashes like Afterburner and Charge, some timed effects, the Supply Station and Remote Explosive placement) are next on the list.

Tested: names for three cases (our pre-Steam test name, a name typed in game, and a second account with the same Steam name), the turret in game with the Engineer. Release TBA, nothing to download yet.
- 2026-11-18 02:17 (UTC+0): Done: Health, shields, death and respawn, resurrect by other players
- 2026-11-18 02:09 (UTC+0): Done: Weapon fire, projectiles, hit detection, headshots, damage numbers, ammo/reload (dbitems::Weapons, 318 templates)
- 2026-11-18 01:53 (UTC+0): Change to yesterday's squads: you now choose who is in your squad. Nobody joins automatically any more.

How it works:
- Invite with the game's own squad invite (or type !squad invite <name>). Your friend gets the game's own 'Squad Invitation' notice (press N to view) and can accept or decline it. Unanswered invites run out.
- Once they accept, both of you see the squad list top left (leader marked with a star) and the squad marker over each other's heads.
- !squad accept / !squad decline / !squad leave work as chat commands too; the leader can !squad kick <name> and hand over the lead with !squad lead <name>. Up to 5 per squad.
- Squad chat now only reaches your squad. Leaving the world takes you out of the squad.

Tested with two game clients: the invite notice showed up, the accept came through the game's own button path, both squad lists filled, and a kick cleared both. With nobody accepting, nobody joined.

Also new: the connection relay (how friends reach your world through Steam without any router setup) now carries the real game. On one PC we sent everything through Steam's own peer-to-peer network to ourselves: login, loading, the world and playing all ran through it with a perfect connection rating. What still needs a real friend is the internet path between two different homes.

Not there yet: the squad list shows level 1 for everyone, and the game's kick/promote buttons are wired by best guess (the !squad commands work for sure). Release TBA, nothing to download yet.
- 2026-11-18 01:23 (UTC+0): Done: Squad/party mapped to Steam friends; in-game chat works between players
- 2026-11-18 01:22 (UTC+0): --help
- 2026-11-17 23:53 (UTC+0): Invites from inside the world (!friends, !invite <name>, host only); HOST window = privacy + START.
- 2026-11-17 20:33 (UTC+0): HOST window: friends can join / invite only, Steam invites to online friends, START HOSTING.
- 2026-11-17 20:26 (UTC+0): Join from Steam ("Join Game" / overlay invites start the game and join), bigger JOIN window (7 rows).
- 2026-11-17 19:22 (UTC+0): JOIN window (friends playing Firefall, JOIN each); start menu no longer skipped; Phase 8 + connect by address + servers provide static.vtex0-2.
- 2026-11-17 19:12 (UTC+0): Done: Animations for everything (owner 2026-11-15: "make sure you add the animations for everything later"): NPC melee/attack _(started 2026-11-16 19:19 (UTC+0))_
- 2026-11-17 19:05 (UTC+0): Done: AI and encounters (rewrite of the first creature AI), NPCs, missions _(started 2026-11-17 15:24 (UTC+0))_
- 2026-11-17 18:54 (UTC+0): Carryables (pick up/put down with E); mission framework with two Coral Forest missions (goto/kill/carry steps, waypoint, XP + item rewards).
- 2026-11-17 15:44 (UTC+0): Thumper encounter: 90 s dig, creature waves, chat progress, Crystite + Sifted Earth haul; general encounter framework.
- 2026-11-17 15:37 (UTC+0): Turrets shoot with their real weapon (kills credited to the owner); vehicles: spawn, get in as driver (vehicle HUD), get out.
- 2026-11-17 15:24 (UTC+0): Started: AI and encounters (rewrite of the first creature AI), NPCs, missions
- 2026-11-17 15:09 (UTC+0): Done: Gameplay systems: chat + ! commands (!level, !pos, !tp), emotes, logout, ability activation + recharge + self status effects (Afterburner dash works) done 2026-10-21.
- 2026-11-17 15:01 (UTC+0): Done: Player character: loadout/stats/appearance from RIN data, spawn pose, movement relay. Character appears with head, hair, Assault armour, starting loadout and item stats; walk/sprin...
- 2026-11-17 14:50 (UTC+0): Battleframe switching (!frame, five frames, level per frame), fall damage (from landing speed; game gravity measured ~24 m/s²), reviving downed friends (hold E 3 s).
- 2026-11-17 14:25 (UTC+0): Done: World: entities, scoping, views/keyframes/updates (GSS), zone load from game data. Real client now shows terrain + HUD + own character from our server; still to do: scoping of othe...
- 2026-11-17 14:11 (UTC+0): Firefall Reborn now runs entirely on our own server code. The launcher and the installer start Reborn.Server, and PIN (the community server we started from, which has no licence) is no longer in the installer at all. That also settles the PIN licence question: we no longer need anyone's permission to ship.

What this means for players: nothing changes in how you start the game. Click Play in Steam and the launcher starts the local services and our server in the background, the same as before. Checked today with a fresh launch: the launcher started reborn-server, the character logged in and landed in Coral Forest. The installer shrank from 468 MB to 416 MB of server files.

The collision and physics item is ticked as well. It has been done since 15 November: our own reader for the game's Havok collision data (terrain, floors and rocks; walls block shots and line of sight) plus A* path finding for creatures.

Phase 7 finish line (replace everything PIN did, plus the frameworks later phases fill with content), in build order:
1. World: range-based visibility, zone transfer, logout and leave-zone
2. Player: switching battleframes (all 5), gear slots, consumables, scopes, reviving other players, jetpack energy and fall damage
3. Admin commands
4. Deployables and turrets, vehicles, thumpers and resource nodes, carryables
5. Encounter and mission frameworks with working examples (thumper encounter, melding repulsor, LGV race)
6. Animations part 2: hit reactions, reloads, idle, NPC ability animations

Release still TBA, nothing to download yet.
- 2026-11-17 14:11 (UTC+0): Our own server replaces PIN: the launcher and installer now start Reborn.Server, PIN is gone from the installer (416 MB instead of 468 MB); collision/physics item ticked (done since 2026-11-15).
- 2026-11-17 14:00 (UTC+0): Multiplayer follow-ups: Say reaches 50 m, Yell 200 m, Whisper only the named player; enemy camps match the level of the player who wakes them; no PvP in the open world (as in the original); a downed player is seen collapsing and getting back up on the other client.
- 2026-11-16 20:00 (UTC+0): Done: Shared world: players in a zone see each other (character, movement, shots, health, downed/death, respawn, level-up, chat) and fight the same enemies (shared camps; each enemy atta...
- 2026-11-16 19:35 (UTC+0): Own server update: knock-backs work both ways now. Meteor Strike's impact throws the enemies it hits back from the crater, as the game's own ability data says it should.
- 2026-11-16 19:19 (UTC+0): Own server update, animations part 1: enemies now play their death animation when you kill them (an Aranha flips over and collapses) instead of freezing upright until they vanish, and knock-backs work: a Brontodon's charge sends you flying about 13 m. Creature attack animations (bites, pounces, charges) already played; next are hit reactions and the rest of the list.
- 2026-11-16 19:19 (UTC+0): Started: Animations for everything (owner 2026-11-15: "make sure you add the animations for everything later"): NPC melee/attack
- 2026-11-16 19:05 (UTC+0): Own server fix: levelling up now raises your health properly. Before, your maximum went up but you stayed at your old health; now the extra health is yours straight away (an Assault goes from 576 at level 10 to 801 at level 12, following the game's own level table).
- 2026-11-16 18:59 (UTC+0): Own server update: two more creatures from the old fan wiki live near Praia Tropical now. A pair of Culex (flying insects with a ranged stinger) hover east of the beach, and a Skiver nest to the west: Skivers leap at you from mid range and spit acid. Both render fully textured with their real names, and the death screen tells you which one got you.
- 2026-11-16 18:50 (UTC+0): Own server update: Brontodons now throw boulders. The herd near Praia Tropical leaves you alone until you shoot one; then it throws a boulder from up to 20 m, charges you and sweeps with its tusks. (The plain Brontodon in the game data has no boulder, so the herd uses the Brontodon variant that does.)
- 2026-11-16 16:50 (UTC+0): Own server update: the XP pop-up now says KILL under the XP instead of 'unknown', and enemies show their real level on their health plates (it was 0). The Giant Aranha's acid now splashes where it lands instead of around the spider itself, and leaves you burning briefly: the game's own acid burn effect now ticks on the server (status effects with timed updates work in general now). Next: more creatures from the old fan wiki, the Brontodon's boulder throw, animations.
- 2026-11-16 12:14 (UTC+0): Done: Finest virtual-texture levels static.vtex0-2 (23 GB, streamed by the dead servers): the real files, shared by
- 2026-11-16 07:55 (UTC+0): Own server fix: creature path finding is smarter. Creatures now step down off ledges, no longer get stuck inside rocks, and when they can't reach you (you're up on a platform) they wait at the closest spot instead of wandering into caves underneath.
- 2026-11-16 07:47 (UTC+0): Own server update: three fixes. (1) Your health now comes from your battleframe, its gear and its level instead of a flat 1000 (a level 10 Assault has 576, it grows as you level). (2) The launcher no longer fails with 'could not create your account (500)' after the game was closed badly: it now waits until the database has finished starting. (3) Creatures find their way round rocks and buildings: when something blocks them they work out a path (A*) over the real world collision, e.g. Aranha Workers walked 60 m round the cliff and up the slope toward a player standing on a platform above them.
- 2026-11-16: NPC path finding (World/PathFinder.cs): when the straight line to the player is blocked, A* on a grid built on demand (1.5 m cells, 8 directions, 45 m window, at most 2500 cells) over the world collision: a move is allowed when a knee-height line is free and the ground rises at most 2 m. Searches run off the NPC tick (600-700 ms each in Coral Forest), again when the player moves 4 m; local steering still handles the rest. Unreachable targets: the path ends at the nearest reachable cell. Selftests: wall, open ground, closed box. NPCs on a path skip the old level look-ahead check (uphill it hit the slope and turned them away). Unreachable target: searched again every 10 s instead of 2 s. In game: the camp Aranha Workers walked ~60 m and climbed ~15 m to the foot of the platform the player stands on (80 m up, not reachable on foot); one climbed to 440 m. Fixed the same day: moves down off a ledge are tested at the higher height (walk out, then drop), an NPC the ground snap left inside a rock mesh may take its first step through it, the goal cell only counts at the target's height (no more paths into a cave 136 m under the player) and "nearest reachable" is measured in 3D. In game: no more failed searches.
- 2026-11-16: Player health from the game data instead of a fixed 1000: the Health attribute (6) of the chassis and its gear, plus the battleframe level bonus (dbitems::LevelItemAttributes: +100 at level 7-11, +4120 at 40), times Bonus Health Percent (1395, Assault 25). Starter Assault 451, level 10 576 (HUD shows 576, checked in game). Level-ups and `!level` resend the maximum (level-up path not yet seen in game). Launcher "could not create your account (500)" fixed: after an unclean stop Postgres opens its port while still recovering and refuses logins ("the database system is starting up"); RIN started in that gap. The launcher now waits for pg_isready (reproduced by killing Postgres: waited 5 s, then account ready).
- 2026-11-15 12:35 (UTC+0): Own server update: the world's creatures are the real ones now, fully textured: Aranha Workers that leap at you, a Giant Aranha that spits acid, and a herd of Brontodons that ignore you until you shoot one, then charge and knock you back. Their move sets come from the old Firefall fan wiki (rescued from the Internet Archive), since the original creature AI lived only on Red 5's servers. Next: enemy names on health bars and XP pop-ups, acid pools, more creatures.
- 2026-11-15: Creatures from the old fan wiki (Internet Archive dumps, research/wiki, tools/wiki_extract.py): World/CreatureMoves.cs gives each creature the moves its wiki page lists (Aranha Worker 2345: leap; Brontodon 582: neutral until attacked, tusk sweep, charge, boulder throw). Camps now use the real named creatures (Aranha Workers, a Giant Aranha 2346, a Brontodon herd) and they render fully textured (the black/pale creatures were generic test monsters 54/57, not missing textures). NPC weapons now carry their ammo (WeaponTemplates.default_ammo_id): ammo with an impact ability flies as a projectile and its ability does the damage (Giant Aranha acid spit, ammo 118 -> 33829: 19 direct + 28 splash in game). Brontodons ignore the player until hit (forget at 80 m), then charge (NPC ability 37474: 298 at level 10, knock-back) and attack; their second weapon (20 m) is thrown from 8 m+. In game: worker pounced 84 then bit 47s; giant spat acid every ~2.6 s; Brontodon calm until hit, then charged. **Open:** splash is centred on the spitter (use_init_pos), acid pool damage over time (update chains) not run, boulder throw not seen yet, XP pop-up and plates say "unknown" (NPC names).
- 2026-11-15 11:59 (UTC+0): Own server update: creatures fight like creatures now. Aranhas and other melee creatures use the game's own creature attacks: a bite with its attack animation (damage from the original level tables), and a pounce where they leap at you from up to 16 m away and land a hard hit. Next: more enemy moves (lunges, knock-back) and more animations.
- 2026-11-15: Creature attacks from the game's own NPC abilities: melee creatures bite with 36071 (effect 4820 on the NPC's public slots plays "AttackSingle"; its end bites in a 3.25 m cone for 0.125 x MonsterScaling.damage = 47 at level 10) and pounce with 35820 from 6-16 m (effect 4342: AttackSingle + leap, server moves the NPC up to 1.5 m short of the player; landing 4343 = 100% weapon damage, 84) at most every 8 s. Found by replaying effects on a frozen NPC (dev knob REBORN_NPC_FX_TEST=<effect>; "MeleeAttack" does nothing on an Aranha, "AttackSingle" moves its forelegs). Runner: NPC effects go on their public CombatView slots with remove chains at the end, LoadRegisterFromLevel (0 level, 2 level damage, 3 health), InflictDamage weapondamage = % of weapon damage, MovementSlide/ApplyImpulse = server dash for NPCs, NPC facing kept as a vector (the client's rotation convention is not a plain forward). Enemy special attacks are NOT in the client data for these creatures (server AI); the per-creature ability lists (dbitems::MonsterSlot, module items) cover 111 elites/bosses only. In game: bites 47 each, a pounce from 14 m landed for 84. Dev: REBORN_DUMMY_DIST=<m>. **Open:** lunge 37474 not used yet, ForcePush knock-back not done, animation seen in stills only.
- 2026-11-15 11:33 (UTC+0): Own server update: the supercharge meter is in. Damage you deal fills it (about 2% per hit on an Aranha), Shockwave needs a full bar and empties it, and the supercharge power-up fills it straight away. Abilities whose conditions aren't met are now refused properly instead of half-firing. Next: enemy special attacks.
- 2026-11-15: Supercharge meter: CombatController.SuperCharge (0-100, half float; the HUD fills the HKM ring from it, full at 99.999). Charges from damage the player really deals: a full bar = damage worth ~8 kills of the enemies hit x the HKM charge speed stat 959 (our own rate; the original rules were server-side). RequireSuperCharge / ConsumeSuperCharge run for real (the supercharge power-up is ConsumeSuperCharge -100 = fill). Abilities now run their chain BEFORE confirming: a failed requirement answers AbilityFailed (no recharge spent). In game: Shockwave refused at 2%, hits gave +2% each on an Aranha, supercharge power-up 14% -> 100%. **Unchecked:** the ring drawing on the HUD.
- 2026-11-15 11:25 (UTC+0): Own server update: melee works. The swing plays its animation and hits the nearest enemy in front of you for the module's Melee Damage. With Meteor Strike, Overcharge and Shockwave already working, all four starter abilities now do their job. Next: the supercharge meter for Shockwave.
- 2026-11-15: Melee works (ability 39844, ability slot 5 = loadout slot 122): animation effect 130 (1166 ms) + hit effect 7035, which has no duration chain, so it ends after one update tick (450 ms) and its remove chain strikes: TargetConeAE (3 m, nearest hostile in front), damage = Melee Damage x (1 + bonus %). New commands: TargetConeAE (flat cone), RegisterRandom, RegisterComparison, RequireEquippedItem. In game: hit an Aranha 2.1 m in front for 200. **Unchecked:** that the melee key sends ActivateAbility for slot 5 (tested with REBORN_AUTO_ABILITY=5).
- 2026-11-15 11:21 (UTC+0): Own server update: Shockwave works. It charges, then sends its wave forward, and every enemy the wave touches takes the module's Shockwave Damage (tested: one wave killed an Aranha). Overcharge runs for its full time as well. Next: melee, and the supercharge meter that Shockwave needs (for now you can use it again straight away).
- 2026-11-15: Shockwave and Overcharge work. Stock Shockwave 35540 is only server-only commands, so it runs as the game's readable PvP Shockwave 39573 (AptData.StandIns): charge effect 15129 (1.1 s), its remove chain fires wave ammo 1400 (dbitems::Ammo now loaded: impact/touch/airburst ability, radius stat, speed) out to Shockwave Range; the server simulates it as a straight path that touches hostiles within the AOE stat (8 m on the owner's module) after range/speed seconds and runs touch ability 41832 -> effect 15133 = Shockwave Damage. Effect remove chains now run when a player effect ends (not for Meteor Strike, still the hand-made landing trigger). New commands: FireProjectile, TargetTrim, TargetByEffect, HasTargetsDuration. In game: an Aranha 2.1 m in front took 1051 and died; Overcharge (slot 2) puts effect 3639 on for its 4 s. **Open:** supercharge is not tracked (Shockwave can be used again at once), the client may not draw the wave, impact ammo hits characters only (no ground impact).
- 2026-11-15 11:16 (UTC+0): Own server update: boosts now really work. The damage power-up doubles the damage you deal, the armour power-up cuts the damage you take to a tenth (tested: Aranha bites went from 84 to 8 for the boost's 7 seconds), and Meteor Strike's leap gives its real damage protection. Overcharge's no-ammo effect is counted on the server too. Next: Overcharge, Shockwave and melee themselves.
- 2026-11-15: Stat modifiers on the server: StatModifier in a slotted effect's apply chain is kept per effect and ends with it; op 2 = percent (values 0/50/110/125/200...), op 3 = times value. Damage dealt (5) and taken (4) now scale every hit (player shots, ability damage, NPC attacks). regop 4/5 re-read as min/max (snare min(100, 50) = 50% speed; Overcharge max(1.1, 1) x 100 = 110% fire rate). Overcharge: ammo use x0 now stops the server clip count. Verified in game: armour power-up cut Aranha bites 84 -> 8 for 7 s, then back to 84; self-tests: damage boost x2, armour x0.1, Overcharge fire rate x1.1 / ammo x0.
- 2026-11-15 11:10 (UTC+0): Own server fix: enemy health bars now show as soon as you aim at an enemy, not only after your first hit. Still missing: enemy names and levels on those bars.
- 2026-11-15: Enemy health bars: the client takes no vitals from an NPC's ObserverView keyframe (HUD EntityPlates had health_pct nil until the first hit), so the server now sends the Observer view again as an update 500 ms after spawning; the plate then shows full health when you aim at it (checked by logging EntityPlates.lua). **Open:** plates show no name or level (info.name nil, level 0; DisplayName "" made no difference; PIN sends the same fields).
- 2026-11-15 10:58 (UTC+0): Own server update: the ability system has started. The server now runs the game's own ability scripts: health packs heal you, ammo packs refill your weapons, boost power-ups light up, and Meteor Strike's landing now damages every enemy in its blast radius (using the module's real Crater Damage and radius). Next: damage/armour boosts counted on the server, then Overcharge, Shockwave and melee.
- 2026-11-15: Ability system, first part: aptitude chain runner (World/Aptitude.cs + MatrixSession.Aptitude.cs) loads all 143k commands, 15k status effects and the ability chains at server start (about a second) and runs them: registers (regop 0 value / 1 add / 2 multiply / 5 subtract, our reading), targets (clear/self/initiator/PBAE/hostiles/friendlies/by hostility 2, push/pop), requirements (StatRequirement health %, CState living, NeedsAmmo, IsNPC, HasEffect, ItemAttribute; others pass for now), ConditionalBranch/LogicAnd/LogicOr/Call/WhileLoop, TimeDuration, HealDamage, InflictDamage, ImpactApplyEffect (player's top-level effects go on its slots with the duration from the effect's duration chain; inside effect chains and on NPCs only the server part runs). Server-only commands (no client table) are known by subtype: 162 = restore ammo. Power-ups now look up their ability (110589-110592 boosts use 37773-37776, not their own id). Meteor Strike's impact runs effect 1375 (real chain: 10488 launch -> 10531 airborne -> 1375 impact): hostiles within Crater Splash Radius take Crater Damage (stock module 362). Verified in game (hands-free): heal 200 (20% of 1000), ammo pack refused at full ammo, damage boost effect 7811 on for 7 s, Meteor hit an Aranha 2.1 m away for 362. Dev: `!powerup <item>`, REBORN_AUTO_POWERUP=<items>, tools/apt_dump.py prints any ability as a tree.
- 2026-11-15 04:46 (UTC+0): Own server update: kills now give XP and loot. XP comes with the +XP pop-up, fills the XP bar and levels your battleframe up (saved to your character). Loot rolls from the game's own loot tables (checked for all 3109 enemy types): Crystite and items land in your inventory and stay there between sessions, and power-ups trigger on pickup. Next: the ability system (power-up heals and ammo, enemy special attacks, your own abilities).
- 2026-11-15 03:43 (UTC+0): Own server update: the world now has real collision (our own reader for the game's Havok collision data): enemies walk on terrain, floors and rocks, steer around obstacles, and walls and hills block shots both ways. Enemy camps are placed around Praia Tropical (Aranhas, Dark Ones, Chosen, beetles); they wake up when you come near and come back a couple of minutes after you clear them, with status messages in chat. Next: loot and XP, then animations.
- 2026-11-15 02:39 (UTC+0): Own server progress: combat works. Enemies from the game's own data can be spawned (soldiers, Aranhas, Brontodons) with their real models, names, factions and weapons. You can shoot them (weapon damage from game data, floating damage numbers) and they fight back: creatures close in and bite, soldiers keep their distance and fire at their weapon's rate. Enemy health and damage scale with level from the original level tables, and the death screen shows who killed you. Also fixed: Meteor Strike launch and impact, flashing energy bar, screen shake. Next: terrain and walls for enemies and shots, then animations.
- 2026-11-15: Loot from kills: monster loot table (dbitems::LootTable/ItemDist/SubTableDist; roll modes read from the data: 0 pick-one of 100, 2 each row, 3 pick-one of total) with campaign-token, chest and empty tables replaced by the generic CORE kill table for its kind (human 5311 / creature 5704). Audit of all 3109 monsters: 41 tables, no unknown items. Shown with SimulateLootPickup (132) and kept: own table webapi.reborn_inventory (resources = type 0 or stack size > 1 as running totals, single items one row each), sent in the login InventoryUpdate and as partial updates on pickup (owner sees Crystite). Power-ups (item type 9, ability modules) are not kept: their ability's self effects run on pickup (shortcut: no heal/ammo commands yet).
- 2026-11-15: XP from kills (owner confirmed pop-up + XP bar): 1/25 of the NPC level's xp_cost (dbitems::FrameProgressionLevel; our guess, monster XP rewards are 0 in the data), RewardInfo (88) pop-up, ProgressionXp on the BaseController = XP into the level, ProgressionXpRefresh (89), LevelUpEvent (171), saved to webapi.Battleframes. EliteLevels_InitAllFrames (186) at login fixes the HUD scripts that failed on the empty elite-levels cache (XP bar).
- 2026-11-15: Enemy camps (owner found and fought them): src/Reborn.Server/spawns/448.json (5 hand-placed camps around Praia Tropical: Aranhas, Dark Ones, Chosen, beetles; the original spawn data is lost) + player camps via `!camp <monster> [count]` saved to %LOCALAPPDATA%/FirefallReborn/spawns. Camps fill within 150 m, empty beyond 220 m, refill 90-120 s after being cleared.
- 2026-11-15: NPC steering (owner confirmed: walks round the rock and over its low part): blocked = try 45/90/135 degrees, keep the detour side 2 s. No path finding yet (dead ends can trap). (2026-11-16: A* path finding added, see above.)
- 2026-11-15: Full world collision: our own Havok binary tagfile reader (Zones/HavokTagfile.cs, clean-room from the game files) + shape tree to triangles (Zones/CollisionShapes.cs: list/MOPP/transform/extended mesh/box/capsule/cylinder/sphere/convex hull; round shapes as boxes). Terrain, buildings and props together: outpost floor 491.88 vs client 491.9, rock 402.5 vs 402.75. NPCs stand on floors/rocks, walls stop them, walls/rocks/hills block shots. Spawn chunk: 2.3M triangles, 1.9 s load.
- 2026-11-15: Terrain from the game's map files (Zones/Terrain.cs, FauFau EnwfLayer LOD3 meshes; matches where the client lands to 0.1 m): NPCs stand on the ground outdoors, hills block shots both ways. NPCs with only a secondary weapon hold it (Dark One had empty hands). **Open:** props and buildings (rocks, outpost) are not in the terrain data: NPCs walk through rocks and indoors keep the old height easing; next = prop collision.
- 2026-11-15: NPC level scaling (owner chose "use level tables", confirmed it plays well): NPC level = player level or `!spawn <id> <level>`; health = dbcharacter::MonsterScaling.health(level); damage = weapon damage x MonsterScaling.damage(level)/1000 (our guess, tune in CharacterStore.LoadMonsterAsync). Player health still a fixed 1000.
- 2026-11-15: NPC attacks follow their weapon data (owner confirmed): melee weapons (range < 5 m, e.g. Aranha 20010 2.6 m / 1.6 s / 225) close in and strike; guns keep ~12 m, side-step, fire at ms_per_burst (min 1 s) and reload after a clip. Death screen names the NPC ("You were killed by" + its portrait/health): Killed.Killer = npc guid | 1.
- 2026-11-15: `!spawn <monster id>` spawns any NPC from sdb dbcharacter::Monster with its model, localized name, faction (own faction = friendly, only watches), weapon damage and warpaint (battleframe default palettes + monster palettes, as PIN builds them); soldiers show their colours. **Open:** creatures (Aranha 57, Brontodon 54) still render untextured (pale / black): their look is not from warpaint, cause not found. Creature attacks still use the soldier brain (Aranha 225 dmg per shot every 1.5 s). World tick no longer overlaps (crashed the server).
- 2026-11-15: Dummies fight back (owner confirmed): face the player (CurrentPoseUpdate on MovementView), shoot every 1.5 s inside 40 m (WeaponProjectileFired on CombatView + TookHit, 20 damage; shortcut: every shot hits). They run in past 12 m and side-step while shooting (running/walking movestates; no terrain/collision yet).
- 2026-11-15: One clock for every server timestamp (unix ms mod 2^32, as PIN does): energy bar fills normally, controls stable. `!dummy` spawns an NPC (monster 72) the player can shoot: hitscan hit test, weapon damage per round x pellets and weapon range from the weapon template / item attributes 954/957 (owner saw 100 primary, 11 secondary), DealtHit to the shooter + TookHit to the target (damage numbers show; entity ids in message bodies need the type byte 1 in the low byte), dies after 10 hits and is removed 5 s later (shortcut: no travel time/walls/weapon stats yet).
- 2026-11-15: Meteor Strike confirmed in game. Also fixed: endless screen shake + frozen controls (effects stamped with the uptime clock; leap-mode removal now its own update) and flashing blue energy bars (server echoed the client's JetpackEnergy 0 in every ConfirmedPoseUpdate; now sends 0x639c = full).
- 2026-11-14: Meteor Strike launch works in the server trace: ForcedMovement needs ClientMs (unix ms mod 2^32), Teleport switched too. Dev: `REBORN_AUTO_ABILITY=0` = Ability 1 slot (ability slots are 0-based).
- 2026-10-29: Death and respawn work in game (R taps out after 1 s, forced respawn after 20 s, health restored). Found the client's absolute clock = Unix ms mod 2^32; ForcedMovement likely needs it too (Meteor Strike lead).
- 2026-10-29: Roadmap additions from owner: Original/Revamped graphics choice (6G), join by address (Phase 4), Phase 8 dedicated server package + server browser website.
- 2026-10-28: Player health, `!hurt/!heal/!kill`, death (Killed + RespawnTimes) and respawn (Respawned) built; downed screen appears, respawn not yet working in the client (see Phase 7). Paused by owner, resume here.
- 2026-10-21 (evening): Meteor Strike debug: client never runs the server-applied impulse; ForcedMovement type 5 / type 1+velocity ignored (see Phase 7 "Open bug"). Added hands-free ability test knobs (`REBORN_AUTO_ABILITY`, pose trace). Next: ForcedMovement type 3 (arc), launch before leap-mode effect.
- 2026-10-20 19:05 (UTC+1): Done: Two repos: private source repo + public releases repo (README, screenshots, Setup.exe asset, version tags)
- 2026-10-20 19:03 (UTC+1): Done: Auto-updater: on launch check the public releases repo for a newer mod version, download (sha256 checked), apply, restart.
- 2026-10-20 18:53 (UTC+1): Done: Uninstaller / restore: put every *.reborn.bak back (built into the installer; tested end to end on the Steam copy: originals back, saves kept, reinstall works)
- 2026-10-20 18:50 (UTC+1): Done: Replace Red 5's licence agreement screen (first-run EULA mentions their servers and the RedHanded anti-cheat) with a short
- 2026-10-20 18:41 (UTC+1): Done: Quiet logging (previous session kept as .prev.log), health checks (incl. a warning if a server dies mid-game), TCP ports configurable in reborn.json, clear error naming the log if ...
- 2026-10-20 18:35 (UTC+1): Done: Account identity from the Steam ID (one account per Steam user; first user inherits the existing account), saved per player
- 2026-10-20 18:31 (UTC+1): Done: Installer exe (src/Reborn.Setup + src/Reborn.Patcher, no Python/.NET needed by the player): finds the Steam library, _(started 2026-10-20 15:32 (UTC+1))_
- 2026-10-20 15:32 (UTC+1): Started: Installer exe (src/Reborn.Setup + src/Reborn.Patcher, no Python/.NET needed by the player): finds the Steam library,
- 2026-10-20 15:32 (UTC+1): Done: Self-contained server bundle (bundled .NET runtime, published RIN/PIN, portable Postgres) so nothing else is installed
- 2026-10-20 15:32 (UTC+1): Done: Launcher exe (src/Reborn.Launcher) is the file Steam runs (system/bin/FirefallClient.exe --steam, the real client is
- 2026-10-20 15:22 (UTC+1): Public repository is live. Local server, launcher, Reborn menu and character screens already run the real game; release date TBA.
- 2026-10-20: Launcher built and verified (cold start from an empty database in ~25 s). Character creation/select screens kept
  (no auto-skip). Back-from-character-creation fix (login screen now re-shows the logo and bottom bar).
  Known: Steam passes `--steam`, which makes the client try a Steam-ticket login our server does not support; the launcher
  drops that flag. Revisit if we want Steam rich presence from the client.
- 2026-10-20: Phase 0 done; roadmap and content catalog written; Phase 1 starting with the launcher.

## Working rules
- Core gameplay (combat, enemies, missions, zones, instances) aims to match the original. Social/meta systems (armies, mail,
  daily rewards, replays, settings, store/earned currency) are ours to redesign.
- Every patch is reproducible from the repo (`mod/patches/*.json`, `tools/*`); originals are always backed up as `*.reborn.bak`.
- New code gets comments (header + what/why). Art comes from the image model with the logo style.
- The test game window is left open and visible for the owner to see and click; never close it by process name.
- Public release only after the owner has tried the build; PIN permission settled first.
