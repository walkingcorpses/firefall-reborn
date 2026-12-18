# Progress log

Newest first. Release date: TBA.

- **2026-12-18 17:33 (UTC+0)** - Campaign, Mission 01 "Everything is Shadow" - the road to WARCOM. After Lieutenant Draper's briefing in Copacabana, your first glide ticks off "Use Glider to Travel to WARCOM". At the WARCOM door stands the original "Enter Mission" device, placed where the 2016 live-server recording saw it. Press E there and "Travel to WARCOM" is done: you load into the mission's own map (Everything is Shadow), at the way in its zone file marks. Inside, the tracker goes quiet on purpose: the game data hides the "Follow Fuller through WARCOM" step from the tracker, as the original did. WARCOM's inside (Fuller, the Aranha, the stealth Chosen fight) is the next part; until then a second device just inside takes you back out to the door. Also fixed: story missions now come back in the tracker after any zone change.

  ![Mission 01: into WARCOM](images/progress/2026-12-18_173339_1.jpg)

- **2026-12-18 17:15 (UTC+0)** - Four Chosen dailies join the daily missions.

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

- **2026-12-18 17:08 (UTC+0)** - New wandering encounter: LGV Ambush.

While you are driving an LGV, every 20-35 minutes an ambush site can turn up 70-100 m from you: three Wrecked LGVs, a Civilian Hostage calling for help, and an Anti-LGV mine nearby. Drive within 3 m of the mine and your LGV is destroyed and you are thrown out, so watch for it, or disarm it on foot with E. Come within 30 m and six Black Hills bandits attack you; two of them shoot the hostage. With every bandit down a reward crate appears with the map marker 'Bandit Ambush Reward': opening it gives everyone within 150 m 1,500 XP and 30-50 Crystite, twice that if the hostage is still alive.

The wrecks, mine, hostage, bandits and marker are the game's own; the timing and reward amounts are ours, because those were server data and are lost.

Tested in game: wrecks, hostage and bandits draw (picture); with two bandits shooting it the hostage lasted about a minute; both payouts (hostage alive = double, hostage dead) worked. Not tested in play: the mine blowing up a driven LGV (the code is in, but a test run cannot drive). No explosion or teleport-in effects yet.

Release date still TBA; nothing to download yet.

  ![New wandering encounter: LGV Ambush](images/progress/2026-12-18_170819_1.jpg)

- **2026-12-18 16:57 (UTC+0)** - New wandering encounter: Captive Civilians (the wiki's 'Distress Call').

When you are near Broken Shores or Nutretic Processing (the two places the original had it), every 25-40 minutes a bandit camp can turn up 120-220 m from the outpost, with the map marker 'Captive Civilians' and a chat line pointing the way. Three Civilian Cages stand there, each with a Captive Civilian inside, guarded by Black Hills bandits and two Bandit Hounds. Come within 35 m and they attack (with the camp's own lines, like 'Huh? Aw man! How'd you find us!?'). Once the gang is down, open each cage with E: the civilian walks out to the middle of the camp, thanks you ('We'll rest up then head back to town, thanks again.') and drops 15-25 Crystite for you. Free all three and everyone within 150 m gets 1,500 XP (plus the usual event Red Beans).

The cages, civilians, bandits, marker and lines are the game's own; the camp spots, timing and reward amounts are ours, because those were server data and are lost.

Tested in game: cages, marker and gang show; the gang attacked; all three cages opened; the civilians walked out to the middle (picture) and dropped Crystite; 1,500 XP paid. Not done yet: the cage's opening animation (the cage looks shut, the civilian walks out through the bars), the pirate camp near Sunken Harbor and its VIP civilians.

Release date still TBA; nothing to download yet.

  ![New wandering encounter: Captive Civilians](images/progress/2026-12-18_165757_1.jpg)

- **2026-12-18 16:47 (UTC+0)** - New wandering encounter: The Birds.

Now and then (every 25-40 minutes while you are out in the open) a small Storm Kestrel nesting area turns up 40-60 m from you, with a map marker 'Storm Kestrel Nesting Area' and a chat line pointing the way. Three Storm Kestrel Nests sit there with kestrels about them. As the game's own text says, the birds are not normally hostile but they are incredibly territorial: come within 25 m and they attack. Destroy each nest with E; every nest you destroy brings 2 more kestrels. Destroy all three and everyone within 150 m gets 2,000 XP and 40-70 Crystite (plus the usual event Red Beans). The area goes away if nobody touches it for 15 minutes.

The nests and the birds are the game's own (Storm Kestrel Nest, Storm Kestrel); the timing and the reward amounts are ours, because those were server data and are lost.

Tested in game: the nests draw, the kestrels attack, all three nests destroyed paid +2,000 XP and +44 Crystite (picture). Not checked: the marker on the world map.

Release date still TBA; nothing to download yet.

  ![New wandering encounter: The Birds](images/progress/2026-12-18_164724_1.jpg)

- **2026-12-18 16:27 (UTC+0)** - The SIN uplink towers now stand at their outposts all the time, as in the original.

Before, the uplink tower of Broken Shores, Northern Shores and Nutretic Processing only appeared when the Chosen attacked, so those outposts stood empty the rest of the time. Now each tower stands there from the start, facing the way it did in the 2016 recording and with its original lights and screens (the siege towers had neither).

How it plays: when the Chosen attack, they go for the tower that is already there. Hold it and it stays. If it falls it is gone; use the homing beacon and defend it to reclaim the outpost, and a new tower stands there again. If nobody reclaims it, the outpost has no tower until the next attack.

Tested in game at Broken Shores: two attacks held (the same tower both times), one where the tower fell and the outpost was reclaimed (new tower, used again by the next attack), and a picture with and without the tower (left: standing, right: destroyed). An attack at Northern Shores also used its standing tower. Nutretic Processing was not looked at in game.

Also checked: the Codex datapads from the last update. The only achievement that counts codices is 'Codex Collector: Homecoming' (4 codices inside the Homecoming mission), and the 2016 game has no codex screen, so the open-world datapads did nothing you could see back then either.

Release date still TBA; nothing to download yet.

  ![SIN uplink towers stand at their outposts again](images/progress/2026-12-18_162725_1.jpg)

- **2026-12-18 15:51 (UTC+0)** - Three fixes and one check.

1. The launcher no longer gets stuck when another program uses port 5000. Some programs (on this PC it was Salad) answer on port 5000, the port Firefall Reborn's local web server uses. The launcher took that program for its own server and stopped with 'could not create your account (404)'. Now it checks who answers; if it is not ours, it moves its web server to the next free port (5001 in the test) and tells the game to use that. Tested with the real game: account ready, world entered. Not covered yet: playing with a friend over Steam when host and guest end up on different ports.

2. Every battleframe's level and XP now reach the game at login. Before, the game only learned them after the first kill, so the Dashboard's battleframe list was empty and a script error showed on every start. Now all five starter frames (and the frame you wear) are sent at login and after every XP award, the same way the original 2016 server did (it always sent the full list). In 4 test starts the old error showed once: a timing issue inside the game client remains. A second line, 'elitelevels cache', still shows in the log; it only matters at max level and the original server never listed starter frames there either.

3. Codex datapads: an earlier check said Codex objects (13 of them around New Eden) draw nothing. That was wrong: they are small datapads lying flat on the ground and draw fine, with their yellow/blue glow (picture). What reading one does is not checked yet.

4. Two other log errors looked at: one is in Red 5's own PvP end-of-match screen (not used here), and six missing particle textures are missing from Red 5's own game files too. Nothing of ours.

Release date still TBA; nothing to download yet.

  ![Launcher port fix, frame levels at login, Codex check](images/progress/2026-12-18_155139_1.jpg)

- **2026-12-08 09:55 (UTC+0)** - Two checks and one small fix. First, weapons: every distinct weapon model in the game data, 158 of them (player weapons, NPC weapons and carried objects such as bomb parts and crates), was put in the hands of an Accord Soldier and photographed in daylight. All 158 draw a textured model; none is white or missing. The screenshot is one sheet of 20 from that run. This is a rough check: the weapon is small in the picture, it is held by an NPC and seen in third person only, so a fine paint error would not show. Second, fast travel follow-up: the arrival spot was looked at for all 12 outposts that have a price, and each one puts you in the open at the outpost. The map menu's own rules were run too: it offers Teleport for Copacabana and Broken Shores, not for a watchtower, and after Broken Shores fell to the Chosen it hid the option and the server did not move the player. The map's resource scan mode also works: each outpost shows 'Resources Detected' with Crystite. The fix: the world map was only revealed on foot; driving into an area now reveals it as well. That fix is one line that calls the tested walking code, but it has not been driven yet: the test rig cannot hold a key down. Still to do by hand: that drive, clicking Teleport on the map with the mouse, and a second player at someone else's thumper.

  ![All 158 weapon models checked, fast travel follow-up](images/progress/2026-12-08_095559_1.jpg)

- **2026-12-08 08:02 (UTC+0)** - Fast travel from the world map works again, as in the original. Open the map, right-click an outpost, pick Teleport and confirm: the outpost's price is taken from your Credits and you arrive there. The menu and the confirm step are the game's own; what was missing was the server's answer, so until now the choice did nothing. Prices are the ones recorded from the live game in November 2016: 50 Credits for Copacabana, up to 75 for the far outposts. Watchtowers have no price and cannot be travelled to, as before. An outpost held by the Chosen refuses. Tested: the client's own teleport request to Broken Shores, then Trans-Hub and Copacabana; 70, 65 and 50 Credits taken and the arrival on open ground each time (screenshot: arrival at Trans-Hub). With too few Credits nothing happens and chat says the price. Not known from the recordings: the exact spot the original put you on; ours is beside the outpost's centre. Not checked yet: the arrival spot at the other nine outposts, and clicking through the map menu by hand (the same request was sent by script).

  ![World map fast travel to outposts](images/progress/2026-12-08_080205_1.jpg)

- **2026-12-08 07:48 (UTC+0)** - Follow-up on the original thumpers. Three things. First: three thumper items have now been tried through the real item path (take it from the inventory and use it), not only with a test command. Personal Thumper III, Squad Thumper III and Personal Tiki Thumper III each call down their own thumper, with their own model and name on the tracker entry; the screenshot shows the Tiki one. Second: the ending is cleaner. When the dig is done the thumper now reports itself completed, the tracker entry leaves at once, and then it lifts off. Before, the entry stayed on screen reading 'Thumping' with a stopped timer for the whole lift-off. Third, for anyone who read the last note: the picture freezes seen during testing were not in the game. The game kept drawing the whole time; it was our test screenshot tool going stale, and that tool is fixed. Not covered yet: a second player standing at someone else's thumper, and sending a thumper back early. How long the original stayed on 'completed' before lifting off is not known, ours is 2 seconds. Next: the glider and teleport screens, now that the client knows the outposts.

  ![Thumper items checked with the real items, cleaner ending](images/progress/2026-12-08_074846_1.jpg)

- **2026-12-08 06:55 (UTC+0)** - Thumper items now call down the original thumper. Until now every thumper item showed as the same Accord Thumper with our own stand-in progress bar. Now the game client draws the thumper that belongs to the item (Personal, Squad, Tiki, each with its own model) and its original displays, exactly as it did on the live servers: the tracker entry on the right with the thumper's name, 'Defend <player>'s Thumper', the distance, a timer with the state (Initializing, then Thumping) and the Integrity and Capacity bars, plus the Thumper Status ring floating above the thumper. Integrity drops as creatures hit it; at zero the thumper is destroyed and the entry goes away. When the dig completes the thumper lifts off and the rewards are paid as before. Compared with a 2016 player screenshot: the tracker lines are the same. How: the original game sent a thumper as its own kind of object (a resource node), which our server never did; the object's layout and state numbers were read out of the 2016 client itself. Second fix: when the Chosen take an outpost in a siege, the land around it now turns red on the world map, as in the original (before, only the icon changed). The cause was on our side: the server was holding back the outpost's change of owner. Not covered yet: tested with one player and the Personal Thumper II; Squad and Tiki thumpers and a second player still need a check, and sending a thumper back early is not built. Next: more side-by-side checks against original screenshots.

  ![Original thumpers, and fallen outposts turn the map red](images/progress/2026-12-08_065542_1.jpg)

- **2026-12-08 05:51 (UTC+0)** - Two follow-ups to the outposts that went in earlier today.

Walking into an outpost's area now shows its name across the screen (Broken Shores, Copacabana and the rest), and the minimap names the area you are in, as in the original.

Sieges now show on the map: when the Chosen destroy an outpost's SIN uplink, the outpost's icon on the world map turns red, and it turns back when the outpost is defended or reclaimed. Not there yet: the red area around a lost outpost that the original map showed. The game can draw it (it does for an outpost that is already lost when you log in), but not yet for one that falls while you play.

Also checked against original pictures today, with nothing to fix: the Omnidyne-M LGV, the Cobra Cycle, the Accord Thumper and the five basic battleframes. One difference found and still open: the thumper display. The original showed a timer with Integrity and Capacity bars and a large status ring above the thumper. Ours shows less. That is next.

  ![Outposts: area names, and sieges on the map](images/progress/2026-12-08_055135_1.jpg)

- **2026-12-08 05:10 (UTC+0)** - The world map now shows in its real colours, with the town names and level ranges on it, as in the original game. Before this it was washed blue and had no names.

The cause: the game colours land on the map only around friendly outposts, and our server did not send any. A recording of the live game from November 2016 holds all 24 outposts of New Eden (Copacabana, Broken Shores, Nutretic Processing, the watchtowers and the rest), so they are now sent exactly as Red 5's server sent them: same place, same reach, same name and level range.

A correction to the earlier post about exploring: land around an outpost shows on the map even before you have been there. That is how the original works. Only land outside the reach of every outpost stays dark until you walk into it.

One tower was held by the Chosen on the day of the recording. It is shown as Accord-held for now, because winning towers back is not in yet.

  ![World map in colour, with place names](images/progress/2026-12-08_051030_1.jpg)

- **2026-12-08 03:01 (UTC+0)** - The world map is now revealed as you explore, the way the original game did it. Each area of New Eden (Copacabana, Sunken Harbor, Thump Dump and the rest, 47 in all) shows on your map once you have walked into it, and it stays revealed for that character for good. Areas you have not visited yet stay dark.

This replaces the first fix from earlier today, where the whole map was shown from the start. Which area is which comes from the game's own data, so the borders are the original ones.

Your character starts with the area it stands in. Everything else fills in as you travel. Not known from the old recordings: whether the original also revealed areas through missions or levels. For now only walking in counts.

  ![The map fills in as you explore](images/progress/2026-12-08_030152_1.jpg)

- **2026-12-08 02:59 (UTC+0)** - Two fixes around starting the game, and one correction.

Character select shows your battleframe in its real colours. The frame on the pedestal was drawn plain white for every character. It now wears the default paint of the frame you have equipped, taken from the game's own data: a Firecat stands there in red and cream, a starter frame in white and grey with its orange glow.

Sharper picture on first start. The 2016 game does not know today's graphics cards, so on a fresh install it fell back to Medium quality with low shadows, no ambient occlusion and no anti-aliasing, which made everything look flat. The launcher now writes High settings the first time you start the game. If you already have your own video settings, they are left alone.

Correction to an earlier post: I wrote that the Starter Packs advert screen works at all the kiosks in Copacabana. It has been seen working at three of the four. The fourth has not been checked yet.

  ![Character select paint and a sharper first start](images/progress/2026-12-08_025909_1.jpg)

- **2026-12-08 02:35 (UTC+0)** - The world map works again. Open it and you now see the land, the roads and the rivers under the markers, with the region name on top. Before, the flat map was black unless you zoomed all the way out to the globe.

Cause: the game only draws the parts of the map your character has unlocked, and our server never told the game about any unlocked region, so every region was faded out to black. The server now sends the regions as unlocked.

One difference from the original game: there the map was revealed region by region as you explored. For now everyone sees the whole map from the start. Discovery by exploring is not built yet.

  ![The world map is back](images/progress/2026-12-08_023532_1.jpg)

- **2026-12-08 01:07 (UTC+0)** - Battleframes were being drawn without any paint. The server never told the game which colours a player's frame wears, so every player frame showed plain white armour, whatever frame it was.

What changed:
- Every player battleframe now gets its own default paint from the game's data, the same way NPC frames already did. Example from testing: the frame in the screenshot was plain white before and is now its proper red and cream.
- Things a player builds wear the owner's colours. The Engineer's Heavy Turret was drawn solid yellow; it now takes the paint of the frame that placed it. The colour layout comes from a 2016 recording of the live game (a Heavy Turret next to its owner's frame).
- Checked while here: the remaining 46 kinds of world fixtures that got their screens, holograms and lights back yesterday. All of them draw.

Not covered yet: paint you pick yourself is not saved, so each frame shows its default colours for now. Only one frame and one turret were checked in game. The Codex stand still shows no screen.

Next: the rest of the texture check (other frames, vehicles, loot, other zones).

Release is still TBA, nothing to download yet.

  ![Battleframes get their paint back](images/progress/2026-12-08_010717_1.jpg)

- **2026-12-07 23:57 (UTC+0)** - Town terminals and stations now show their holograms and lights, like on the live servers.

What changed: until now every terminal in town stood there dark. The original server kept a set of status effects on each of them (power on, the floating hologram icon, glowing lines, idle animation) and the game client draws those by itself once the server sends them. Our server sent none. Now it sends the same effects the live server did, taken from the 2016 gameplay recording: 56 kinds of objects.

Checked in game: Battleframe Garage (wrench hologram), Battleframe Station, Marketplace Terminal, Molecular Printer, Army Terminal, New You, LGV Rental Terminal and Accord Terminal all light up. Glider Pads still launch you once per step, as before.

Also checked: the Starter Packs kiosks. Their advert screen (Red Bean Packs) works at all the real kiosks in Copacabana; it is part of the map itself. Nothing to fix there.

Not covered yet: objects that were not in the 2016 recording get no effects (we do not invent them). Effects that only ran for a few seconds in the recording (a Teleportal in use) are left out on purpose. The Codex stand still draws nothing. Ore deposits, bandit camp barricades and pickups got their recorded effects too but have not been looked at one by one yet.

Next: the rest of the texture check (parked vehicles near the Accord building, HD texture pack compared with the original files).

  ![Town terminals light up: holograms and screens are back](images/progress/2026-12-07_235749_1.jpg)

  ![Town terminals light up: holograms and screens are back](images/progress/2026-12-07_235749_2.jpg)

  ![Town terminals light up: holograms and screens are back](images/progress/2026-12-07_235749_3.jpg)

  ![Town terminals light up: holograms and screens are back](images/progress/2026-12-07_235749_4.jpg)

- **2026-12-07 05:59 (UTC+0)** - Sandsharks have their colours back. They drew as a pale grey shell; now they are dark green with bright green fins. Their textures are a grey base that the game tints with the creature's own colours, but the sandshark's record pointed at the player-armour material, which does not apply creature colours; the installer's database patch now points it at the normal creature material. The texture and colours are the game's own. No picture of a live-game sandshark to compare with.

  ![Sandsharks have their colours back. They drew as a pale grey shell; now they are dark green with bright green fins (before / after in the picture: Vomica the Noxious). The cause: sandshark textures are a grey base that the game tints with the creature's own colours (greens for sandsharks), but the sandshark's record in the game database pointed at the player-armour material, which does not apply creature colours. Our installer's database patch now points it at the normal creature material, the one about 320 other creature models use. The texture and the colours are the game's own, nothing was repainted. We have no recording or picture of a sandshark from the live game, so if you remember them looking different, or have old screenshots or video, please share. Release TBA, nothing to download yet.](images/progress/2026-12-07_055943_1.jpg)

  ![Sandsharks have their colours back. They drew as a pale grey shell; now they are dark green with bright green fins (before / after in the picture: Vomica the Noxious). The cause: sandshark textures are a grey base that the game tints with the creature's own colours (greens for sandsharks), but the sandshark's record in the game database pointed at the player-armour material, which does not apply creature colours. Our installer's database patch now points it at the normal creature material, the one about 320 other creature models use. The texture and the colours are the game's own, nothing was repainted. We have no recording or picture of a sandshark from the live game, so if you remember them looking different, or have old screenshots or video, please share. Release TBA, nothing to download yet.](images/progress/2026-12-07_055943_2.jpg)

- **2026-12-07 05:45 (UTC+0)** - Started: Sandsharks render untextured grey (owner screenshot 2026-12-05, Vomica the Noxious): every sandshark model (chassis

- **2026-12-07 05:42 (UTC+0)** - Sandsharks back in Super Bugs - their look is NOT fixed yet. Vomica the Noxious is back in the Super Bugs wandering encounter. While looking into the pale grey sandsharks we found and fixed a real paint bug (creatures with separate armour/bodysuit/glow paints got colours from the wrong slots; 50 of 53 recorded NPCs now match the original servers), but the sandshark itself still looks the same pale shell, and the see-through parts the originals had are still missing. Still being worked on.

  ![Vomica the Noxious, the Sandshark boss of the Super Bugs wandering encounter. Sandsharks were held back because they drew pale grey. Digging in showed the textures were never missing: the real cause was that our server painted creatures wrongly when they use separate armour, bodysuit and glow paints (it took colours from the wrong slots and left gaps white). We checked the new paint rule against a 2016 recording of the original servers: 50 of 53 recorded NPCs now get exactly the colours Red 5's server sent them (the old rule got 1). That fixes the paint on many creatures and NPCs, not just sandsharks. With that, the Sandshark kind of Super Bugs is back in the rotation: a Resource Deposit out in the open, break it and Vomica the Noxious comes out (poison cloud, claw swipe); kill it for 2,500 XP, Crystite and Red Beans. Tested in game start to finish. No sandshark was in the recording, so if you remember them looking different, tell us. Release TBA, nothing to download yet.](images/progress/2026-12-07_054219_1.jpg)

  ![Vomica the Noxious, the Sandshark boss of the Super Bugs wandering encounter. Sandsharks were held back because they drew pale grey. Digging in showed the textures were never missing: the real cause was that our server painted creatures wrongly when they use separate armour, bodysuit and glow paints (it took colours from the wrong slots and left gaps white). We checked the new paint rule against a 2016 recording of the original servers: 50 of 53 recorded NPCs now get exactly the colours Red 5's server sent them (the old rule got 1). That fixes the paint on many creatures and NPCs, not just sandsharks. With that, the Sandshark kind of Super Bugs is back in the rotation: a Resource Deposit out in the open, break it and Vomica the Noxious comes out (poison cloud, claw swipe); kill it for 2,500 XP, Crystite and Red Beans. Tested in game start to finish. No sandshark was in the recording, so if you remember them looking different, tell us. Release TBA, nothing to download yet.](images/progress/2026-12-07_054219_2.jpg)

- **2026-12-05 07:40 (UTC+0)** - New wandering encounter from the original game: the Wounded Bandit. In the original, you'd come across a bandit calling for help - and it was a setup.
- Every 25-40 minutes while you are out in the open, someone calls for help 30-50 m away (chat tells you how far and which way).
- Get close and the wounded bandit begs for medical supplies; there are some 20-30 m away.
- Bring them back to him: he shields himself and calls Big Brother, who teleports in with a shotgun and homing missiles.
- Kill Big Brother: everyone within 150 m gets 1,500 XP. The bandit panics and gives up the location of his stolen supplies (a crate worth 40-70 Crystite, marked on the map) - unless he lied, which he does about one time in four, just like the original. After that, his life is yours.
Tested in the live client: from the call for help to the crate.

  ![New wandering encounter: the Wounded Bandit (and Big Brother)](images/progress/2026-12-05_074037_1.jpg)

- **2026-12-05 07:32 (UTC+0)** - New wandering encounter from the original game: the Distress Beacon. In the original, a player out in Coral Forest would find an Accord supply crate with a distress beacon on it - and it was a trap.
- Every 20-35 minutes while you are out in the open, an "Accord Distress Beacon" marker appears 30-50 m away (the game's own marker), at an Accord supply crate with its yellow beacon lights.
- Use the crate: it throws you into the air and bandits break out and run off with the supplies.
- After a few seconds they turn and fight. Each bandit you kill drops a Stolen Supplies crate (the marker changes to "Stolen Supplies") worth 20-35 Crystite.
- Get all the supplies back: everyone within 150 m gets 1,500 XP.
- Not yet: the short stun after the launch (the original also disabled you for a moment).
Tested in the live client: from the marker to the last crate and the payout.

  ![New wandering encounter: the Distress Beacon](images/progress/2026-12-05_073214_1.jpg)

- **2026-12-05 07:13 (UTC+0)** - New wandering encounters from the original game: Super Bugs. In the original, a player out in Coral Forest would hear a loud rumbling and get a map marker to something that looked normal - until it was not. Two of the three kinds are back:
- Every 25-40 minutes while you are out in the open, a "Seismic Activity Detected" marker appears 40-60 m away (the game's own marker for it).
- Aranha nest: shoot the nest open and Kalidor the Giant comes out, a named Giant Aranha who keeps calling small Aranha to help him.
- Culex hive: walk up to it and three waves of Culex pour out; kill them all and Akreatrix the Untame, a huge Culex with a ranged stinger, comes for you.
- Kill the boss: everyone within 150 m gets 2,500 XP and 60-100 Crystite, plus the boss's own loot. Wandering encounters paid less than world events in the original, so these do too.
- The third kind (a resource deposit hiding Vomica the Noxious, a Sandshark) works, but it stays out of the rotation for now: every Sandshark model in the game renders untextured grey (spotted while testing). That is on the roadmap to fix.
Tested in the live client: all three kinds, from the marker to the boss kill and the payout.

  ![New wandering encounters: Super Bugs (Kalidor the Giant, Akreatrix the Untame)](images/progress/2026-12-05_071306_1.jpg)

- **2026-12-05 06:54 (UTC+0)** - New world event from the original game: the Bandit Cache. In the original game (patch 0.7.1725) a small bandit encampment could appear near you out in New Eden: a fire, awnings, supply crates and a few watchmen. Now it is back:
- Every 20-35 minutes, while you are out in the open, a bandit camp sets up 40-60 m away and shows on your map as "Bandit Cache".
- The camp is the real one: its layout is copied piece by piece from a camp seen in a 2016 recording of the live game - seven bandit caches, two shelters, torches, a campfire, barricades and the automated callbox, each at its recorded spot and facing.
- The bandits are the gang seen around that camp: Black Hills Bandits, Shotgunners and Hounds.
- Walk within 30 m and the watchmen set off the callbox: three waves of bandits come in, 20 seconds apart, then the Black Hills Leader arrives.
- Kill the leader: everyone within 150 m gets 3,500 XP, and his datapad unlocks the caches.
- Open each cache with E: 15-30 Crystite each, and a 1 in 4 chance of an Explosive Device.
- The camp packs up 5 minutes after the leader falls, or after 15 minutes if nobody comes.
Tested in the live client: camp placed, callbox triggered, all three waves and the leader arrived, the leader's death paid out and the caches opened.
Not yet: the bandits do not teleport in with an effect, and the datapad is not a pickup (killing the leader unlocks the caches).

  ![New world event: the Bandit Cache](images/progress/2026-12-05_065412_1.jpg)

- **2026-12-05 06:29 (UTC+0)** - Enemy AI no longer just side-steps left and right while shooting you. Reported by a player: in a fight, enemies ran to about 12 m and then strafed side to side forever. Every enemy type was checked against what survives of the game's own behaviour data (archetype names and tuning: combat distance, distance jitter, walk-in-combat, strafe chance, leash distance, wander distance), and movement is now per type:
- Soldiers (Chosen troopers, bandits, Accord, Ophanim...): pick a firing spot at their own combat distance (20-30 m by their data) on a flank of you, with a clear line of fire, run there (walk the last few metres), hold it for 3-6 seconds firing bursts, then move to a new spot. Get too close and they back off.
- Move-then-fire enemies (e.g. Vile Carcass): advance, stop, and only shoot while standing; they hold a spot 2.5-4.5 s.
- Snipers: stay back at range, hold a spot 8-14 s, and only fire standing still.
- Stationary types stay put; only the monsters whose data says they strafe still side-step.
- Melee creatures: run in and bite; fixed one that kept running on the spot when it reached you.
- Leash: enemies give up the chase when you are too far from where they spawned (their data, else 60 m plus their sight range) and walk back home.
- Out of combat, creatures and enemies now wander a little around their spawn instead of standing frozen.
Tested in the live client with troopers, a sniper, a Juggernaut, a bandit, a Vile Carcass and an Aranha, measuring each one's distance and movement every second.
Not yet: cover, dive rolls/jukes and squad tactics (the game's behaviour trees were server-side and are lost; these come with the Phase 3 AI behaviours item).

  ![Enemy AI: real combat movement, no more endless side-stepping](images/progress/2026-12-05_062931_1.jpg)

- **2026-12-05 06:06 (UTC+0)** - Started: Reputation with the 50 factions; faction relations drive who attacks whom Started 2026-12-05: reputation per character with every faction that has tiers (start/min/max and tier nam...

- **2026-12-05 05:43 (UTC+0)** - Fixes: enemy turrets shoot back, and the Chosen Juggernaut no longer one-shots you

Two follow-ups to the Chosen Thumper event:

1. The Chosen Heavy Thumper Turret now fires at players. It aims at the nearest player in sight within 60 m and hits for 1,375 every 0.9 seconds (a quarter of its weapon's 5,500 damage, which is our tuning). Seizing the thumper still means taking the turret out first, and now it fights back. This works for any enemy turret we place from now on.

2. Bug fix: the Chosen Juggernaut (Strike Teams, outpost sieges, Chosen Thumpers) could kill a full-health level-40 battleframe in one hit: 480,392 damage. Its gatling's 110-round burst was counted as 110 shotgun pellets landing at once. It is the only weapon in the game data built that way. It now hits for one round at a time: about 4,400 per shot at level 40.

Screenshot: my test frame, downed in the open in front of the Chosen Thumper by its guards and turret. Fighting it standing still without cover is not recommended.

  ![Fixes: enemy turrets shoot back, and the Chosen Juggernaut no longer one-shots you

Two follow-ups to the Chosen Thumper event:

1. The Chosen Heavy Thumper Turret now fires at players. It aims at the nearest player in sight within 60 m and hits for 1,375 every 0.9 seconds (a quarter of its weapon's 5,500 damage, which is our tuning). Seizing the thumper still means taking the turret out first, and now it fights back. This works for any enemy turret we place from now on.

2. Bug fix: the Chosen Juggernaut (Strike Teams, outpost sieges, Chosen Thumpers) could kill a full-health level-40 battleframe in one hit: 480,392 damage. Its gatling's 110-round burst was counted as 110 shotgun pellets landing at once. It is the only weapon in the game data built that way. It now hits for one round at a time: about 4,400 per shot at level 40.

Screenshot: my test frame, downed in the open in front of the Chosen Thumper by its guards and turret. Fighting it standing still without cover is not recommended.](images/progress/2026-12-05_054312_1.jpg)

- **2026-12-05 05:30 (UTC+0)** - Done: World events: thumper attacks, Chosen drop pods, crashed thumpers, Melding tornadoes, faction skirmishes Done 2026-12-04: Chosen Drop Pods (deployable 404 + 3 Chosen Shock Troopers...

  ![Another original world event is back: the Chosen Thumper. The developers disabled it 'for review' in patch 1.0.1786, so few players ever saw it.

What happens: a red Chosen thumper lands near you, out in the open, and starts drilling, guarded by Chosen Shock Troopers, a Sniper, a Juggernaut and its own Heavy Thumper Turret. Your Battleframe OS calls it in with its original voiced line: 'Accord priority alert. Chosen thumper in vicinity. Recommend disrupting enemy supply chain.'

Two ways to win:
- Destroy it: 'Chosen resourcing asset destroyed. Threat extinguished.' +3,500 XP and 80-120 Crystite for everyone within 150 m.
- Seize it: take out the turret first (while it stands: 'Defenses present on thumper. Unable to comply.'), then hold E on the thumper for 5 seconds. 'Attempting asset seizure. Please stand by...' and 'Chosen asset now in Accord hands.' You keep its haul: +3,500 XP and 180-220 Crystite.
Leave it alone for 5 minutes and it finishes and flies off ('Chosen thumper escape detected... colorful language returned. Displeasure suspected.').

It appears on your map with the game's own 'Chosen Thumper' marker, comes every 25-40 minutes when you are out in the open, and counts toward 'Legend of the Accord'.

The wiki has no page for this event, so the whole flow is rebuilt from its 17 voiced lines in the game data.

Screenshots: the Chosen Thumper with its guards (the first with my own battleframe in front), and the payout after seizing it.

Not in yet: the turret does not shoot back (our turrets only target creatures so far), and there is no take-off jet effect.](images/progress/2026-12-05_053055_1.jpg)

- **2026-12-05 05:22 (UTC+0)** - Started: SIN: SIN uplink towers, SIN imprints (collectibles), SIN cards (604 templates) Started 2026-12-05: outpost sieges at Broken Shores, Northern Shores and Nutretic Processing (the out...

  ![New world event: the Chosen besiege Accord outposts.

Where: Broken Shores, Northern Shores and Nutretic Processing. Each outpost's own SIN uplink tower stands where the 2016 recording has it. Go within 200 m of one and a siege comes every 30-45 minutes, one at a time per outpost.

How it plays, built from Accord Command's original voiced lines:
- 'Chosen have begun their attack': Chosen Shock Troopers, Snipers and Juggernauts come in waves every 25 seconds, aiming for the tower, not you.
- The SIN uplink is shielded by 3 shield generators, and the Chosen go for those first ('One of the shield generators is under attack', 'A second generator is down...'). Once all three fall, the uplink itself can be hit.
- Hold the uplink for 4 minutes: Outpost defended, +3,500 XP and +105 Crystite for everyone within 120 m.
- If the uplink falls ('The SIN uplink has just been destroyed. The STIZ relay has been lost.'), a homing beacon drops 20 seconds later. Use it (E) and defend it for 60 seconds while it calls a new uplink: Outpost reclaimed, +3,500 XP and +56 Crystite. Lose the beacon and the outpost stays with the Chosen.
Rewards are the wiki's (defence 3,500 XP + 105, reclamation 3,500 XP + 56), and sieges count toward 'Legend of the Accord'. A running siege shows on the map with the game's 'Defend' marker.

Screenshots: the Broken Shores SIN uplink under attack with its Defend marker, and the Chosen going for the homing beacon after the tower fell (a test with weakened shields so the whole cycle fits in two minutes).

Not in yet: the uplinks only stand during a siege, a lost outpost is not remembered afterwards, and SIN coverage for the map comes later. Full-health sieges are untested; the timing may need tuning.](images/progress/2026-12-05_052227_1.jpg)

- **2026-12-05 05:05 (UTC+0)** - Done: Event director that spawns encounters on a timer and by player count ("Legend of the Accord" - 100 events) Built 2026-12-05: every world event runs on its own per-player timer (mor...

  ![The event director is in. Running world events now appear on your map and minimap, the way SIN towers showed them in the original game.

What you see: every event within 600 m of you gets its own icon, using the game's original marker types: Chosen Drop Pod, Chosen Strike Team, Crashed LGV, Melding Tornado (the icon follows it as it drifts), Crossfire and Crashed Thumper. Up to 15 at once, nearest first; icons go away when an event ends. Like the original, they are map and minimap icons, not HUD waypoints, so your screen does not fill up with arrows.

Under the hood: the client needs each marker tied to an encounter id, or it silently ignores it. Found by testing: markers without ids showed nothing at all. With ids and the original titles they appear straight away. The second screenshot is a test where I forced the drop-pod type that also shows a HUD waypoint ('Chosen Drop Pod 63m / 43m'), to prove the markers reach the client.

How events spawn ('on a timer and by player count'): every world event runs on its own timer for each player out in the open (never in hubs), so more players means more events. Tornado shard and core health, and the payouts, scale with the players nearby. Every finished event counts toward 'Legend of the Accord' (100 world events).

Not in yet: tying marker range to the SIN tower you are linked to (flat 600 m for now; comes with the SIN uplink towers), and the event-tracker panel on the side of the screen for events you are standing in.](images/progress/2026-12-05_050511_1.jpg)

- **2026-12-05 04:54 (UTC+0)** - Done: World events: thumper attacks, Chosen drop pods, crashed thumpers, Melding tornadoes, faction skirmishes Done 2026-12-04: Chosen Drop Pods (deployable 404 + 3 Chosen Shock Troopers...

  ![The world-events roadmap item is finished. The last piece is Chosen thumper attacks.

How it works: when you call down a thumper, about half the time the Chosen come for it. Somewhere between a quarter and 60% of the way through the dig, a Chosen drop pod slams down 12-18 m from your thumper. Aero calls 'Chosen incoming!' with her original voice line. Three Chosen Shock Troopers come out and go straight for the thumper; from grade II thumpers up, a Sniper joins them. The pod is the game's own: its landing ability is literally named 'Chosen Thumper Attack Drop Pod Launch'. Kill the troopers before they wreck your haul, and shoot the pod down for the usual drop-pod killshot: 150 XP + Crystite.

Tested in the real client on an open Coral Forest beach: the thumper landed, the pod and three troopers dropped beside it 3 seconds in, Aero's warning played, the troopers went down, and the pod's killshot paid 150 XP.

The full world-events set now in Reborn, all built from the game's own data and the original wiki:
- Chosen Drop Pods
- Chosen Strike Teams
- Crashed Thumpers
- Crashed LGVs (self-destruct loot or the Data-Worm defence)
- Melding Tornadoes (the real funnel, shielded shards, the core)
- Crossfire faction skirmishes (Accord squads under attack, Chosen vs Bandits/Ophanim)
- Chosen thumper attacks

Not in yet: the pod's landing animation and crush damage, map markers for events, and a director that ties them to watchtowers and outposts. Chosen watchtower sieges and the event director are next candidates.](images/progress/2026-12-05_045410_1.jpg)

- **2026-12-05 04:46 (UTC+0)** - Crossfire, seen properly: an Accord squad holding out on a Coral Forest beach while the Convoy Driver radios 'That's an Accord patrol under attack! Go provide backup!' The bandits who jumped them are already down at their feet.

  ![Crossfire, seen properly: an Accord squad holding out on a Coral Forest beach while the Convoy Driver radios 'That's an Accord patrol under attack! Go provide backup!' The bandits who jumped them are already down at their feet.](images/progress/2026-12-05_044652_1.jpg)

- **2026-12-05 04:36 (UTC+0)** - Started: World events: thumper attacks, Chosen drop pods, crashed thumpers, Melding tornadoes, faction skirmishes Done 2026-12-04: Chosen Drop Pods (deployable 404 + 3 Chosen Shock Troopers...

  ![Faction skirmishes are in, built from Firefall's own Crossfire event (Sept 2014, then part of the regular rotation of dynamic events). Out in New Eden you can now run into a battle that has nothing to do with you, until you join in.

Two kinds, as the original wiki describes them:
- An Accord squad under attack. Four Accord soldiers hold out against bandits (near Copacabana) or the Chosen (elsewhere). A Convoy Driver radios the original voiced line: 'That's an Accord patrol under attack! Go provide backup!' Help them wipe out the attackers. Your shots pass through the soldiers, so you can't hit your own side.
- A firefight between the Chosen and another hostile force: bandits, or the Ophanim away from Copacabana. Everyone there is hostile. Eliminate all combatants.

New under the hood: NPCs of different factions now really fight each other. They run into range, aim, shoot and kill each other, with hit reactions and deaths for everyone to see. Their damage to each other is capped, so a fight lasts a minute or two and players decide it. Tested: uncapped, an Accord squad wiped 4 bandits in 38 seconds on its own; capped, the same fight took about 1:50 with one soldier lost.

When it shows up: about every 20-35 minutes, 50-70 m from a player out in the open (never in hubs, never two close together). An unfinished one moves on after 10 minutes.

Reward when every non-Accord fighter is down: 3,500 XP and 100-150 Crystite for everyone within 150 m, event red beans, a world-event count, and progress on the game's own achievement 'Complete 3 Crossfire Events'.

Tested in the real client: both kinds spawned, fought, and paid out. A player joining in killed the attackers and no Accord soldier was hit.

Not in yet: the map marker, picking a side in the Chosen firefight, and the Crossfire title and perk unlocks. The Ophanim version was not seen in a test yet (the test area is near Copacabana, where it is always bandits). Left on this roadmap item: Chosen thumper attacks (drop pods landing on your thumper).](images/progress/2026-12-05_043635_1.jpg)

- **2026-12-05 03:51 (UTC+0)** - Started: World events: thumper attacks, Chosen drop pods, crashed thumpers, Melding tornadoes, faction skirmishes Done 2026-12-04: Chosen Drop Pods (deployable 404 + 3 Chosen Shock Troopers...

  ![Melding Tornadoes now roam New Eden again. Firefall's original tornado was still in the game files, but it showed up invisible when spawned. We traced why: the funnel is a separate effect that the old servers kept switching on. With that effect restored, the real swirling purple tornado, with its darkened sky, is back over the jungle.

How it works:
- About every 45-75 minutes a tornado forms 150-250 m from a player who is out in the open (never in a hub). Only one tornado per zone at a time. It drifts slowly around where it formed.
- 4 Melding Shards orbit it. They are shielded and only one can be hurt at a time. The open shard changes every 6 seconds, so keep switching targets.
- 2 smaller shards float high above the funnel. They are optional and pay big XP.
- Every destroyed shard drops Melding Core Resources (shoot them for Crystite) and calls in a melding horde: Melding Culex, Melding Carcass and Melded Hissers. Each shard also adds a minute to the tornado's life (10 minutes to start).
- When all four orbiting shards are down, the Melding Tornado Core is exposed under the funnel. Destroy it to end the event.
- Aero is back with her original voice lines: the hollow shards, the core being exposed, the tornado destabilizing.

Rewards, from the original wiki: 3,500 XP per orbiting shard, 15,000 XP per upper shard, and 15,000 XP + about 400 Crystite for the core. Event red beans and a world-event count for Legend of the Accord. Everyone within 150 m of the tornado gets paid. Shard and core health grow with the number of players nearby when it forms.

Tested in the real client: the tornado formed, the shields swapped, 4 shards fell for 3,500 XP each, resources paid Crystite, the core appeared, and destroying it paid out.

Not in yet: the tornado's push-away wind and its own attacks, and the Melding Bubble / Tornado Portal that followed the core in some versions. Next on this roadmap item: crashed thumpers and faction skirmishes.](images/progress/2026-12-05_035133_1.jpg)

- **2026-12-05 02:58 (UTC+0)** - Started: World events: thumper attacks, Chosen drop pods, crashed thumpers, Melding tornadoes, faction skirmishes Done 2026-12-04: Chosen Drop Pods (deployable 404 + 3 Chosen Shock Troopers...

  ![Crashed LGVs are back, built the way the archived wiki describes them and with the game's own pieces: the Crashed LGV wreck, the Data-Worm, the Damaged Courier Cycle reward and Aero's original voiced lines.

How it works:
- Out in the open (not within 150 m of a hub), a crashed LGV turns up 25-45 m from you every 15-25 minutes. Aero tells you about it ("It looks like there is a stalled LGV in your vicinity") and chat gives the distance and direction. An untouched wreck is gone after 8 minutes.
- Walk up and press E. Like the original, it goes one of two ways:
  1. Self-destruct: it blows up after 3 seconds and drops loot: 40-120 Crystite and sometimes a Damaged Courier Cycle. No XP.
  2. Data-Worm: Aero reads a SIN imprint on the LGV's hard drive and sends a Data-Worm. Keep it alive for 1:30. Near Copacabana Aranha come for it, elsewhere Bandit gunmen (the wiki's thugs). Aero calls out "Only one minute left" and "We're halfway there". If it survives, everyone within 60 m gets 3,500 XP and 160 Crystite (the wiki's 160 raw resources, paid as Crystite like the rest of 1.x), and sometimes a Damaged Courier Cycle. If it dies: "The data-worm's dead. You owe me a new one."
- Both outcomes count toward Legend of the Accord and pay the daily event Red Beans.

Tested in game: the wreck shows its E prompt, self-destruct paid 86 Crystite, an undefended Data-Worm was destroyed after about 70 s, and a defended one finished at exactly 1:30 with +3500 XP, +160 Crystite and a Damaged Courier Cycle.

Not covered yet: the explosion does not knock you back, and the Data-Worm cannot be repaired (the wiki says it could). The wiki's other three reward parts (Damaged Cycle Plating, Drive Circuit Board, Ignition Drive System) are not in the game data. Spots and timing are ours, as the event director was server data.

Next: Melding Tornadoes. Release date still TBA, nothing to download yet.](images/progress/2026-12-05_025850_1.jpg)

- **2026-12-05 02:30 (UTC+0)** - Started: World events: thumper attacks, Chosen drop pods, crashed thumpers, Melding tornadoes, faction skirmishes Done 2026-12-04: Chosen Drop Pods (deployable 404 + 3 Chosen Shock Troopers...

  ![Chosen Strike Teams are in. The archived wiki describes them as larger groups of Chosen coming out of the Melding or by drop pod to take over watchtowers, outposts and hubs: mostly Shock Troopers and Juggernauts, with some Snipers and Engineers, never a Siegebreaker. That is the mix we use, with the game's own monsters: 3 Chosen Shock Troopers, a Chosen Juggernaut, a Chosen Sniper and a Chosen Engineer.

How it works:
- When you are out in the open (not within 150 m of a hub), a strike team turns up 60-80 m away every 25-40 minutes. Chat tells you how far and in which direction ("Chosen strike team spotted 70 m to the north-west").
- Beat the whole team and everyone within 150 m gets the wiki's stage-2 reward: 3,500 XP and about 200 Crystite (180-220), plus the daily event Red Beans. It counts toward Legend of the Accord (100 world events).
- A team nobody beats withdraws after 10 minutes.

Tested in game: the team spawned with the right monsters, the Juggernaut went down last and the payout came through on screen (+3500 XP Objective Reward, +198 Crystite, +30 Red Beans).

Bug fix found while testing: ten advanced battleframes (frame ids 76331-76338, 76132 and 76133) started with NO weapons and no abilities. Their first starting loadout in the game data only holds gear slots; the server now takes the frame's first armed loadout and fills the gear from the old one. The starter Assault frame is unchanged.

Not covered yet: the original director sent teams marching on the nearest watchtower or hub; ours stand where they land until the event director (next on the list) gives NPCs a place to walk to. Chosen still have full level-scaled health (a level-40 Juggernaut has about 546,000 HP), the same balance gap as the camps.

Next: Crashed LGVs (Data-Worm defence or self-destruct loot) and Melding Tornadoes. Release date still TBA, nothing to download yet.](images/progress/2026-12-05_023030_1.jpg)

- **2026-12-04 18:01 (UTC+0)** - Started: World events: thumper attacks, Chosen drop pods, crashed thumpers, Melding tornadoes, faction skirmishes Done 2026-12-04: Chosen Drop Pods (deployable 404 + 3 Chosen Shock Troopers...

- **2026-12-04 17:43 (UTC+0)** - Started: Vendors, quartermasters, the Red Bean Store and other shops (RB is earned in game, see "Store and premium currency")

- **2026-12-04 17:32 (UTC+0)** - Started: Vendors, quartermasters, the Red Bean Store and other shops (RB is earned in game, see "Store and premium currency")

- **2026-12-04 17:09 (UTC+0)** - Started: All original missions: 563 (285 achievement-type, 43 secret) with their 1715 objectives and 442 rewards

- **2026-12-04 15:02 (UTC+0)** - Started: All original missions: 563 (285 achievement-type, 43 secret) with their 1715 objectives and 442 rewards

- **2026-11-26 07:32 (UTC+0)** - Back to Copacabana

- **2026-11-26 07:28 (UTC+0)** - Four more real missions

  ![Four more real missions from the game's data, with their real names in the mission tracker and their objectives where the data puts them:

- Investigate Verides SIN Relay Station - just north-east of Copacabana: Enter Verides Station, Repair the SIN Relay Antenna, Resynchronize the SIN Relay, Exit Verides Station.
- ARES Job Board Introduction - Check Out the ARES Job Board in Copacabana (the board's spot in the data matches the old wiki).
- SIN Uplink Repaired: Copacabana - after you have done SIN Uplink: Copacabana, return to the tower and interface with it again.
- Down the Squid Hole - out west: Search Bunker 1 and 2, activate the SIN bridge, speak with Shanafelt.

They start by themselves when you come near and run once per character. The game data has no rewards for these, so the XP and Crystite are ours.

Tested in the real game: all four started and completed. Six real missions are in now; the stand-in Copacabana missions will be replaced as more come back.](images/progress/2026-11-26_072850_1.jpg)

- **2026-11-26 07:20 (UTC+0)** - Real missions

  ![The first of the game's own missions are back - not stand-ins, the real ones from the game's data, with their real names in the game's own mission tracker.

- SIN Uplink: Copacabana - walk toward Copacabana's SIN tower and it starts by itself: Head towards the SIN tower, Interface with the SIN tower. Reward 250 XP and 10 Crystite (as the old wiki lists it).
- Travel to the Cliff-side Cave North of Copacabana - the jumpjet route: six waypoints up the cliffs north of town, exactly where the game's data puts them.
Each one runs once per character.

How: the game files still hold every mission's objectives and waypoints, but the waypoints are stored per map section; we worked out how to turn them into world positions (checked against Copacabana's SIN tower, which lands where the old wiki says it stood).

What's next: the 18 Copacabana missions added earlier today were stand-ins written before we found this data. They will be replaced with the real ones - the new-player chain (Gearing Up with Ratchet and Crank at the Battleframe Garage), the Scan Hammer and Thumper mission, the Accord Thumper north of Copacabana, and the Job Board.

Tested in the real game: both missions started, ran every step and paid out.](images/progress/2026-11-26_072005_1.jpg)

- **2026-11-26 07:04 (UTC+0)** - More quest givers

  ![Three more Copacabana NPCs give missions now - 18 missions from 7 quest givers in all. They stand where the last live-server recording had them; the missions are ours (the original quest scripts are lost).

- Teobalde Palmeiro: Skivers at the shore (3 Skivers on the east shore), Beach patrol (an Aranha raiding the fish traps)
- Alvaro Cordozo: Lost cargo (a Red Resonator fell off his truck north of town: pick it up with E and carry it back to him), The far west (a Skiver on his cousin's farm)
- Warrant Officer Liu: Bounties on the four Big Game hunts - Danko the Stalker, Kojo the Murderer, Nymero the Widowmaker, Kruger the Rampager. Each pays 15,000 XP, 1,000 Crystite and 2 Campaign Tokens. Take friends: they are very tough, at level 40 far too tough until the balance pass.

Talk to a giver with E to get their next mission; follow the waypoint; report back to them.

Tested in the real game: Teobalde, Alvaro and Liu handed out their missions, and Lost cargo was played through from pick-up to delivery with its reward paid.](images/progress/2026-11-26_070409_1.jpg)

- **2026-11-26 06:58 (UTC+0)** - Quest givers and new missions in Copacabana

  ![Copacabana has quest givers now, and it is where you start.

New start: characters now arrive in Copacabana, next to Luau Larry - the hub with the shops, the Red Bean kiosks, the Crusaders and the quest givers. Before, everyone started at the small Praia Tropical outpost, which was only ever a placeholder. (On the live servers new players began in an intro instance; that comes back with the campaign.)

Quest givers: walk up to one and press E. They give you their next mission, and if you are already on one of theirs they tell you where you are with it. Finish the steps, then report back to them for the reward.
- Sergeant Choi: Skiver trouble, Aranha cull, Spitter (hunt the creatures bothering the town's runners)
- Doctor Abrams: Check on the patrol, Samples
- Spicy Al: Fresh crab (Luau night needs crab)
- Crank: Scrap hunt, Get the lay of the land (climb the peak south-west of town)

Each pays XP plus Credits or Crystite, 50 Red Beans and a Campaign Token (once per mission per day). The waypoint marker shows where to go. The missions are ours: the originals' server scripts are lost.

Heads-up for level 40 characters: creatures at level 40 have far too much health for the damage you deal right now, so the kill missions are best done on a new character until the level-40 balance pass.

Tested in the real game: the new spawn, Sergeant Choi's and Crank's missions handed out by talking to them, rewards paid.](images/progress/2026-11-26_065800_1.jpg)

  ![Copacabana has quest givers now, and it is where you start.

New start: characters now arrive in Copacabana, next to Luau Larry - the hub with the shops, the Red Bean kiosks, the Crusaders and the quest givers. Before, everyone started at the small Praia Tropical outpost, which was only ever a placeholder. (On the live servers new players began in an intro instance; that comes back with the campaign.)

Quest givers: walk up to one and press E. They give you their next mission, and if you are already on one of theirs they tell you where you are with it. Finish the steps, then report back to them for the reward.
- Sergeant Choi: Skiver trouble, Aranha cull, Spitter (hunt the creatures bothering the town's runners)
- Doctor Abrams: Check on the patrol, Samples
- Spicy Al: Fresh crab (Luau night needs crab)
- Crank: Scrap hunt, Get the lay of the land (climb the peak south-west of town)

Each pays XP plus Credits or Crystite, 50 Red Beans and a Campaign Token (once per mission per day). The waypoint marker shows where to go. The missions are ours: the originals' server scripts are lost.

Heads-up for level 40 characters: creatures at level 40 have far too much health for the damage you deal right now, so the kill missions are best done on a new character until the level-40 balance pass.

Tested in the real game: the new spawn, Sergeant Choi's and Crank's missions handed out by talking to them, rewards paid.](images/progress/2026-11-26_065800_2.jpg)

  ![Copacabana has quest givers now, and it is where you start.

New start: characters now arrive in Copacabana, next to Luau Larry - the hub with the shops, the Red Bean kiosks, the Crusaders and the quest givers. Before, everyone started at the small Praia Tropical outpost, which was only ever a placeholder. (On the live servers new players began in an intro instance; that comes back with the campaign.)

Quest givers: walk up to one and press E. They give you their next mission, and if you are already on one of theirs they tell you where you are with it. Finish the steps, then report back to them for the reward.
- Sergeant Choi: Skiver trouble, Aranha cull, Spitter (hunt the creatures bothering the town's runners)
- Doctor Abrams: Check on the patrol, Samples
- Spicy Al: Fresh crab (Luau night needs crab)
- Crank: Scrap hunt, Get the lay of the land (climb the peak south-west of town)

Each pays XP plus Credits or Crystite, 50 Red Beans and a Campaign Token (once per mission per day). The waypoint marker shows where to go. The missions are ours: the originals' server scripts are lost.

Heads-up for level 40 characters: creatures at level 40 have far too much health for the damage you deal right now, so the kill missions are best done on a new character until the level-40 balance pass.

Tested in the real game: the new spawn, Sergeant Choi's and Crank's missions handed out by talking to them, rewards paid.](images/progress/2026-11-26_065800_3.jpg)

  ![Copacabana has quest givers now, and it is where you start.

New start: characters now arrive in Copacabana, next to Luau Larry - the hub with the shops, the Red Bean kiosks, the Crusaders and the quest givers. Before, everyone started at the small Praia Tropical outpost, which was only ever a placeholder. (On the live servers new players began in an intro instance; that comes back with the campaign.)

Quest givers: walk up to one and press E. They give you their next mission, and if you are already on one of theirs they tell you where you are with it. Finish the steps, then report back to them for the reward.
- Sergeant Choi: Skiver trouble, Aranha cull, Spitter (hunt the creatures bothering the town's runners)
- Doctor Abrams: Check on the patrol, Samples
- Spicy Al: Fresh crab (Luau night needs crab)
- Crank: Scrap hunt, Get the lay of the land (climb the peak south-west of town)

Each pays XP plus Credits or Crystite, 50 Red Beans and a Campaign Token (once per mission per day). The waypoint marker shows where to go. The missions are ours: the originals' server scripts are lost.

Heads-up for level 40 characters: creatures at level 40 have far too much health for the damage you deal right now, so the kill missions are best done on a new character until the level-40 balance pass.

Tested in the real game: the new spawn, Sergeant Choi's and Crank's missions handed out by talking to them, rewards paid.](images/progress/2026-11-26_065800_4.jpg)

- **2026-11-26 06:46 (UTC+0)** - Screenshots of today's additions: a Baby Red Panda pet following its owner at the New Eden outpost; Danko the Stalker, one of the four Coral Forest Big Game Hunts (shown here at level 1); and Corporal Belle's Specialty Goods shop in Copacabana, paid in Campaign Tokens.

  ![Screenshots of today's additions: a Baby Red Panda pet following its owner at the New Eden outpost; Danko the Stalker, one of the four Coral Forest Big Game Hunts (shown here at level 1); and Corporal Belle's Specialty Goods shop in Copacabana, paid in Campaign Tokens.](images/progress/2026-11-26_064617_1.jpg)

  ![Screenshots of today's additions: a Baby Red Panda pet following its owner at the New Eden outpost; Danko the Stalker, one of the four Coral Forest Big Game Hunts (shown here at level 1); and Corporal Belle's Specialty Goods shop in Copacabana, paid in Campaign Tokens.](images/progress/2026-11-26_064617_2.jpg)

  ![Screenshots of today's additions: a Baby Red Panda pet following its owner at the New Eden outpost; Danko the Stalker, one of the four Coral Forest Big Game Hunts (shown here at level 1); and Corporal Belle's Specialty Goods shop in Copacabana, paid in Campaign Tokens.](images/progress/2026-11-26_064617_3.jpg)

- **2026-11-26 06:42 (UTC+0)** - Big Game Hunt - Coral Forest

- **2026-11-26 06:31 (UTC+0)** - Two more achievements

- **2026-11-26 06:26 (UTC+0)** - Polymorphs: three more achievements

- **2026-11-26 06:25 (UTC+0)** - Started: Content achievements (moved here from Phase 2 on 2026-11-26: the achievement system is done, these unlock once the

- **2026-11-26 06:14 (UTC+0)** - Started: Vendors, quartermasters, the Red Bean Store and other shops (RB is earned in game, see "Store and premium currency")

- **2026-11-26 06:14 (UTC+0)** - Done: Pets: pet items (Boon Boon Tiki, Baby Red Panda, Ankylot, 9 Tailed Fox) run server-only steps (Subtype127/89): spawn a pet that follows you

- **2026-11-26 04:00 (UTC+0)** - Done: Vehicle and glider-pad rentals: the shops' "Activate Rental" items (Cobra K-12, Cheetah, Locust; Crystalwing and

- **2026-11-26 03:53 (UTC+0)** - Done: Resource gathering: thumpers (personal/squad/stock tiers, call down, defend waves, return/salvage crashed ones),

- **2026-11-26 03:29 (UTC+0)** - Started: Resource gathering: thumpers (personal/squad/stock tiers, call down, defend waves, return/salvage crashed ones),

- **2026-11-26 03:19 (UTC+0)** - Started: Resource gathering: thumpers (personal/squad/stock tiers, call down, defend waves, return/salvage crashed ones),

- **2026-11-26 03:00 (UTC+0)** - Done: Achievements must work. The client never calls Steam stats (Red 5's servers unlocked them), so our own process

- **2026-11-26 02:47 (UTC+0)** - Started: Exploration ones first (vistas, hidden landmarks, SIN imprints, "stand in the palm of the hand"): the 9 vistas, 9 hidden zones (Mushroom Rock, Colossal Remains = the palm of the ha...

- **2026-11-25 16:56 (UTC+0)** - We checked every item the shops sell by buying and using each one in the game. 

Fixed:
- All 10 thumpers (Personal and Squad Thumper I-III, the Tiki thumpers) did nothing when used. They now call a thumper down in front of you and start the thumper fight: defend it while it digs, then collect the haul. For now every tier digs like the Accord Thumper.
- The 4 one-use vehicles (1-Use Cobra, Zephyr, Vapor LGV, Locust Chopper) did nothing either. Now the vehicle appears in front of you - press E to drive. The first one unlocks the Test Drive achievement.

Working as they should: Fireworks, King Cake, Jump Pad and Glider Pad, Mobile Battleframe Station, Accord Supply Cache, Ranger Supplies, XP and Reputation boosts, Emergency Glider, Celestial Wings and the Red Bean Medkit. The Recharging Ammo Pack only works when your ammo isn't full, as in the original, and isn't used up if it can't work.

Taken out of the shops for now: the 8 'Activate Rental' items (vehicles and glider pads) and the 4 pets. In the original they needed parts of Red 5's servers that are lost (a garage for rented vehicles, pets that follow you), so using them did nothing - we won't sell something that doesn't work. They come back once those parts are rebuilt (both are on the roadmap now). The Red Bean Store has 10 items until then.

Tested in the game: a Personal Thumper I started the thumper fight, a 1-Use Cobra LGV put a Cobra XLR in front of the player, each was used up once, and the store now lists 10 items. Release date still TBA, nothing to download yet.

- **2026-11-25 16:40 (UTC+0)** - Started: Progress counters for "do X n times" achievements (kill counts, thumper returns, 25 races, distances)

- **2026-11-25 16:34 (UTC+0)** - Started: Progress counters for "do X n times" achievements (kill counts, thumper returns, 25 races, distances)

- **2026-11-25 16:11 (UTC+0)** - Roadmap clean-up: progress figure corrected

- **2026-11-25 16:11 (UTC+0)** - Roadmap clean-up: we went through every item and fixed the ones that were marked wrong. 15 things that are already partly working were still shown as not started. They now show as in progress:

- Battleframe abilities (all 5 frames), turrets and deployables, the original enemy roster
- Original missions and the Accord campaign (Mission 1 is being rebuilt) and its instances
- XP and levels, inventory and equipment, vehicles, thumpers and resource gathering
- Daily login rewards and the store, world events (thumpers, melding repulsors)
- Chat, squads and emotes, the in-game panels (the store now opens in the game), the single/host mode switch

Also ticked off: 'no payment code, no purchase flows, no account data collection' - it holds, Reborn has none. Phase 1 (launcher and install) and Phase 7 (our own server) are both marked DONE in their headings. Nothing was ticked that isn't done. Overall progress is unchanged at 29%, because in-progress items don't count until they're finished.

- **2026-11-25 16:09 (UTC+0)** - Done: Unlock plumbing + persistence: in-game unlocks, saved per character, no double unlock (Steam sync dropped: owner chose (a)).

- **2026-11-25 16:03 (UTC+0)** - Why Firefall's Steam achievements can't unlock in Reborn: Valve lets each game decide who may unlock its achievements, and every Firefall achievement is set to 'official game server only'. Only Red 5's own servers, using Red 5's private publisher key, could ever unlock them. We tried both ways a fan project can: from the game itself, and by running as a Steam game server. Steam refuses both. Getting round that would mean breaking Valve's and the publisher's protection, which we won't do; only the rights holder could change it.

So achievements now live inside the game, where Firefall always showed them: the Atlas Records panel. All 285 of the game's achievements are there (the 117 Steam ones included) with the game's own ACHIEVEMENT UNLOCKED! banner, and each one pays its Atlas Points in Red Beans, once per character. Your achievements and Atlas Points are saved on your character.

The Steam thread title is updated to match: it now says 'achievements back in game' instead of 'all 117 achievements'. Release date still TBA, nothing to download yet.

- **2026-11-25 15:54 (UTC+0)** - Started: Achievements must work. The client never calls Steam stats (Red 5's servers unlocked them), so our own process

  ![Achievements work again, inside the game itself.

Steam only accepts achievement unlocks from Red 5's own game server, so a fan server can't unlock the Steam ones. Instead Reborn tracks achievements itself and shows them where Firefall always did: in the Atlas Records panel (Achievements in the system menu). All 285 of the game's achievements are there, including the 117 that were on Steam, with their real names, descriptions and Atlas Points.

How it works:
- When you earn one you get the game's own ACHIEVEMENT UNLOCKED! banner, a chat line, and the Atlas Records panel marks it Completed with the date.
- Every achievement pays its Atlas Points in Red Beans (10 to 250 RB), once per character.
- Your achievements and your Atlas Points total are kept on your character and come back every time you log in.

Achievements that unlock today: Double Digits, Out of the Teens, Thirtysomething, Pushing Forty and Does it Every Time (battleframe levels 10 / 20 / 30 / 40 / 45) and It's Dangerous to go Alone (join a squad). More will follow as the parts of the game behind them are rebuilt: kill counts, thumper returns, vehicle call-downs, vistas, races and missions.

Tested in the game: the banner appears on unlock, the panel shows the completed achievements and the right total (30 Atlas Points for three), and each one paid once. Not covered yet: the reward items some achievements list (Red Beans are paid instead for now) and nothing is sent to Steam. Release date still TBA, nothing to download yet.](images/progress/2026-11-25_155452_1.jpg)

  ![Achievements work again, inside the game itself.

Steam only accepts achievement unlocks from Red 5's own game server, so a fan server can't unlock the Steam ones. Instead Reborn tracks achievements itself and shows them where Firefall always did: in the Atlas Records panel (Achievements in the system menu). All 285 of the game's achievements are there, including the 117 that were on Steam, with their real names, descriptions and Atlas Points.

How it works:
- When you earn one you get the game's own ACHIEVEMENT UNLOCKED! banner, a chat line, and the Atlas Records panel marks it Completed with the date.
- Every achievement pays its Atlas Points in Red Beans (10 to 250 RB), once per character.
- Your achievements and your Atlas Points total are kept on your character and come back every time you log in.

Achievements that unlock today: Double Digits, Out of the Teens, Thirtysomething, Pushing Forty and Does it Every Time (battleframe levels 10 / 20 / 30 / 40 / 45) and It's Dangerous to go Alone (join a squad). More will follow as the parts of the game behind them are rebuilt: kill counts, thumper returns, vehicle call-downs, vistas, races and missions.

Tested in the game: the banner appears on unlock, the panel shows the completed achievements and the right total (30 Atlas Points for three), and each one paid once. Not covered yet: the reward items some achievements list (Red Beans are paid instead for now) and nothing is sent to Steam. Release date still TBA, nothing to download yet.](images/progress/2026-11-25_155452_2.jpg)

- **2026-11-25 15:35 (UTC+0)** - Started: Earning RB: missions and campaign chapters, daily login rewards, dailies/bounties/challenges, achievements, _(started 2026-11-25 15:27 (UTC+0))_

- **2026-11-25 15:27 (UTC+0)** - Started: Earning RB: missions and campaign chapters, daily login rewards, dailies/bounties/challenges, achievements,

- **2026-11-25 15:13 (UTC+0)** - Done: HUD store button (red bean icon) opens the Red Bean Store in the game's own shop panel, anywhere (replaces the old web store pages)

  ![The red bean icon in the bottom-right corner of the HUD now opens the Red Bean Store wherever you are. You no longer have to walk to the Starter Packs kiosks in New Eden.

How it works: in the live game that icon opened Red 5's web store, and those pages are gone, so the click did nothing. The icon now opens the game's own shop panel on the Red Bean Store stock: the same 18 items as the kiosks (XP and reputation boosts, Celestial Wings, 7-day LGV rentals and more), priced in Red Beans. Your balance shows at the bottom of the panel. The store link on the Dashboard opens it too.

Tested in the game: the icon click opened the panel and the server sent all 18 items. Red Beans are still earned only by playing (100 a day for logging in for now). Next: more ways to earn Red Beans (level milestones, missions, achievements, events).](images/progress/2026-11-25_151337_1.jpg)

- **2026-11-25 09:46 (UTC+0)** - The shops in New Eden, taken in the game today: Luau Larry (luau thumpers, Cobra LGV, fireworks), Supply Officer Cross in Copacabana (thumpers, glider and jump pads, Mobile Battleframe Station), the Accord Quartermaster (Ranger Supplies, Accord Supply Cache, Squad Thumper III, Emergency Glider), an LGV Rental Terminal (1-use LGVs, Locust Chopper, 1-day rentals) - all priced in Credits - and the Red Bean Store at the Starter Packs kiosks, priced in Red Beans (shown as Red Bean Reward Tokens; RB is earned by playing, 100 a day for logging in for now).

  ![The shops in New Eden, taken in the game today: Luau Larry (luau thumpers, Cobra LGV, fireworks), Supply Officer Cross in Copacabana (thumpers, glider and jump pads, Mobile Battleframe Station), the Accord Quartermaster (Ranger Supplies, Accord Supply Cache, Squad Thumper III, Emergency Glider), an LGV Rental Terminal (1-use LGVs, Locust Chopper, 1-day rentals) - all priced in Credits - and the Red Bean Store at the Starter Packs kiosks, priced in Red Beans (shown as Red Bean Reward Tokens; RB is earned by playing, 100 a day for logging in for now).](images/progress/2026-11-25_094630_1.jpg)

  ![The shops in New Eden, taken in the game today: Luau Larry (luau thumpers, Cobra LGV, fireworks), Supply Officer Cross in Copacabana (thumpers, glider and jump pads, Mobile Battleframe Station), the Accord Quartermaster (Ranger Supplies, Accord Supply Cache, Squad Thumper III, Emergency Glider), an LGV Rental Terminal (1-use LGVs, Locust Chopper, 1-day rentals) - all priced in Credits - and the Red Bean Store at the Starter Packs kiosks, priced in Red Beans (shown as Red Bean Reward Tokens; RB is earned by playing, 100 a day for logging in for now).](images/progress/2026-11-25_094630_2.jpg)

  ![The shops in New Eden, taken in the game today: Luau Larry (luau thumpers, Cobra LGV, fireworks), Supply Officer Cross in Copacabana (thumpers, glider and jump pads, Mobile Battleframe Station), the Accord Quartermaster (Ranger Supplies, Accord Supply Cache, Squad Thumper III, Emergency Glider), an LGV Rental Terminal (1-use LGVs, Locust Chopper, 1-day rentals) - all priced in Credits - and the Red Bean Store at the Starter Packs kiosks, priced in Red Beans (shown as Red Bean Reward Tokens; RB is earned by playing, 100 a day for logging in for now).](images/progress/2026-11-25_094630_3.jpg)

  ![The shops in New Eden, taken in the game today: Luau Larry (luau thumpers, Cobra LGV, fireworks), Supply Officer Cross in Copacabana (thumpers, glider and jump pads, Mobile Battleframe Station), the Accord Quartermaster (Ranger Supplies, Accord Supply Cache, Squad Thumper III, Emergency Glider), an LGV Rental Terminal (1-use LGVs, Locust Chopper, 1-day rentals) - all priced in Credits - and the Red Bean Store at the Starter Packs kiosks, priced in Red Beans (shown as Red Bean Reward Tokens; RB is earned by playing, 100 a day for logging in for now).](images/progress/2026-11-25_094630_4.jpg)

  ![The shops in New Eden, taken in the game today: Luau Larry (luau thumpers, Cobra LGV, fireworks), Supply Officer Cross in Copacabana (thumpers, glider and jump pads, Mobile Battleframe Station), the Accord Quartermaster (Ranger Supplies, Accord Supply Cache, Squad Thumper III, Emergency Glider), an LGV Rental Terminal (1-use LGVs, Locust Chopper, 1-day rentals) - all priced in Credits - and the Red Bean Store at the Starter Packs kiosks, priced in Red Beans (shown as Red Bean Reward Tokens; RB is earned by playing, 100 a day for logging in for now).](images/progress/2026-11-25_094630_5.jpg)

- **2026-11-25 09:40 (UTC+0)** - Done: Server-side RB ledger per character (balance, history, anti-duplicate), shown in the existing wallet UI (rb_balance)

- **2026-11-25 09:18 (UTC+0)** - Started: Dialogue and voice: 39,261 dialogue script lines wired to NPCs and missions; battle chatter

- **2026-11-25 09:04 (UTC+0)** - More shops: there are now four more places to spend Credits in New Eden, and buying works end to end.

- Supply Officer Cross (Copacabana) and Supply Officer Booker: walk up and press E to open their shop. They sell field supplies: Personal Thumper I/II/III (500 / 1,500 / 4,000 Credits), Squad Thumper I/II (2,500 / 5,000), 1-Use Glider Pad (300), 1-Use Jump Pad (200), 1-Use Mobile Battleframe Station (800) and Recharging Ammo Pack (2,000).
- Accord Quartermaster (by the Army Terminals in Copacabana): press E to open his shop. He sells Accord Supply Cache (1,000), Accord Emergency Glider (1,500), Ranger Supplies (750), Squad Thumper III (9,000), 1-Use Mobile Battleframe Station (800) and Recharging Ammo Pack (2,000).
- LGV Rental Terminals (three in New Eden): 1-Use Cobra, Zephyr and Vapor LGVs (600-800), 1-Use Locust Chopper (2,500) and 1-day rentals of the Cobra K-12, Cheetah Model S and Locust (1,500-3,000).
- Tested one purchase each at Luau Larry, Supply Officer Cross, the Accord Quartermaster and an LGV Rental Terminal: the Credits are taken, the item lands in your inventory and is still there after logging out. If you cannot afford something, the game refuses it before asking the server.

The original stock lists were kept on Red 5's servers and no recording ever opened a shop, so these lists are ours, picked from the game's own items to fit each seller. Not done yet: checking that every bought item works when used (some calldowns and rentals may not yet), shops in the other zones, NPC greetings and the Red Bean Store. Release date still TBA, nothing to download yet.

- **2026-11-25 09:04 (UTC+0)** - Started: Vendors, quartermasters, the Red Bean Store and other shops (RB is earned in game, see "Store and premium currency") _(started 2026-11-19 00:54 (UTC+0))_

- **2026-11-19 00:54 (UTC+0)** - Started: Vendors, quartermasters, the Red Bean Store and other shops (RB is earned in game, see "Store and premium currency")

- **2026-11-18 23:57 (UTC+0)** - Started: All NPCs: 453 town/story characters (vendors, quest givers, ambient wanderers, guards) with interactions

  ![New Eden's towns are populated again. Copacabana, the watchtowers and the other spots the 2016 live-server recording passed through now have their people back: 329 Accord townsfolk (civilians at the bars and stalls, Accord soldiers, watchtower guards, officers, quest givers such as Spicy Al, Teobalde Palmeiro, Doctor Abrams, Luau Larry, the supply officers) stand exactly where the live servers had them, facing the way they faced, at their recorded level. 85 town fixtures are back too: Battleframe Stations and Garages, New You terminals, Molecular Printers, Marketplace terminals, Army and Accord terminals, glider pads, Teleportals, Codex entries, LGV rental. NPCs that could be talked to on the live servers offer E again (Lieutenant Draper still starts the first story mission). Also fixed on the way: entering a busy town could drop you out of the game (connection lost) - our server's packet resend was encoded wrong; measured the right encoding on the live recordings and fixed it. Not done yet: what each townsperson says when you talk to them, vendor stock (no recording ever opened a vendor, so the stock has to be rebuilt), the Red Bean Store, and other zones (only New Eden was recorded). Release date still TBA, nothing to download yet.](images/progress/2026-11-18_235721_1.jpg)

- **2026-11-18 23:07 (UTC+0)** - Vehicles: pressing E next to a bike now gets you in. Found in a playtest: after !vehicle 28 the Cobra Cycle stood there but E did nothing. Cause: when you look at something, the game asks the server what you can do with it, and the server never answered for vehicles, so no prompt appeared and E was ignored. Now an empty vehicle within 5 m answers with the 'get in' interaction: the bike gets the highlight outline, and E puts you in the driver seat with the vehicle HUD (speed, gear) and the driving tips (W/S accelerate/reverse, A/D steer, Space brake). Tested with !vehicle 28 on the test client (seat + HUD confirmed); the real E key press still needs a check in normal play. Still being worked on: the world map is black unless zoomed all the way out to the globe - found where the game draws it, fix in progress. Release date still TBA, nothing to download yet.

  ![Bikes: E now gets you in](images/progress/2026-11-18_230703_1.jpg)

  ![Bikes: E now gets you in](images/progress/2026-11-18_230703_2.jpg)

- **2026-11-18 16:31 (UTC+0)** - The first step of the story campaign works.

Lieutenant Draper is back in Copacabana, standing where he stood on the live servers (taken from the recording). Walk up to him, look at him and press E to talk. He gives his original voiced briefing, with his portrait and subtitles ('Captain Fuller has returned to the WARCOM facility, and needs your help.'), and Accord Mission: Everything is Shadow starts in your mission tracker with the next objective, 'Use Glider to Travel to WARCOM'.

The objective texts are the game's own, read from its mission data.

Not there yet: mission progress isn't saved between sessions, and the next part (gliding to WARCOM and the mission inside) is what we're rebuilding next. Release TBA, nothing to download yet.

  ![Story Mission 1 starts: talk to Lieutenant Draper](images/progress/2026-11-18_163150_1.jpg)

- **2026-11-18 16:25 (UTC+0)** - We've started rebuilding the Accord story campaign, mission by mission, as close to the original as we can. First up: Mission 1, 'Everything is Shadow'.

What we have so far:
- The mission's own map (WARCOM) is in the game files and loads.
- The original voice acting works. The server can play any of the game's dialog scenes, with the voice, the character portrait and the subtitles, exactly as the old server did. Tested: Lieutenant Draper's intro ('ARES, 35? I'm Lieutenant Draper.').
- The whole mission script is in the game files as dialog lines: Draper's briefing in Copacabana, gliding to WARCOM, Captain Fuller inside, Aranha in the halls, the forced blast door, the fallen security team, the stealthed Chosen ambush revealed by the fire-suppression halon, the Arclight data, the Ultimate Ability fight and the trip back to New Eden. We've written it all out in order.
- The live-server recording shows exactly where Lieutenant Draper stood in Copacabana.

What has to be rebuilt by hand: where things are inside WARCOM, the doors, consoles and enemy waves, and the order of events. No guide for this mission survives online, so we're working from the game files and the dialog.

Next: Draper in his real spot and talking to him to start the mission. Release TBA, nothing to download yet.

  ![The story campaign is coming back - with the original voices](images/progress/2026-11-18_162541_1.jpg)

- **2026-11-18 16:06 (UTC+0)** - Missions now appear in the game's own mission tracker (top right), the way the live servers showed them, not just in chat.

- When you start a mission, its name and current objective appear in the tracker, for example 'Pest Control - Go down to the beach'.
- Kill objectives show their count ('Defeat 3/10 enemies').
- Each objective updates as you go and is marked done when finished.
- Abandoning a mission clears it from the tracker.

How: the live-server recording contains exactly how the old server drove this tracker. The mission name comes from the game's own mission list; the objective texts can be anything, which is what the story missions need.

Also looked at: the main Accord story campaign is all in the game files, in order (from 'Everything is Shadow' to 'Homecoming'), with every objective's text, for example 'Meet with Lieutenant Draper', 'Use Glider to Travel to WARCOM'. What made each objective happen (the NPCs, the instanced areas, the scripted events) was on Red 5's servers and has to be rebuilt.

Tested in game: Pest Control appeared with its first objective, and abandoning it cleared the tracker. Not tested yet: finishing a whole mission. Release TBA, nothing to download yet.

  ![Missions show in the real mission tracker](images/progress/2026-11-18_160606_1.jpg)

- **2026-11-18 15:58 (UTC+0)** - Races now use the objective tracker too: 'Limited Time Trial - Reach the finish line', your checkpoints (0/5) and a Time Remaining bar that runs down. Release TBA, nothing to download yet.

  ![Races now use the objective tracker too: 'Limited Time Trial - Reach the finish line', your checkpoints (0/5) and a Time Remaining bar that runs down. Release TBA, nothing to download yet.](images/progress/2026-11-18_155842_1.jpg)

- **2026-11-18 15:55 (UTC+0)** - The known loot bug from earlier today is fixed: loot you pick up now flies to you and disappears, as it should.

What was wrong: when you pick something up, the game waits for the server to confirm before it removes the item from the ground. Our server did send that confirmation, but its own 'what can this player see' system forgot about loot about a second after it dropped, and then threw the confirmation away. If you picked something up within that first second it worked; otherwise the item stayed on the ground and the game kept asking for it. That's why it looked random.

How we found it: we read how the game client handles loot (which messages remove an item and what it checks), then watched the running game while picking things up. That showed the confirmation never arriving, and our server's log showed where it was being dropped.

Tested in game: loot dropping right on top of you and loot you walk onto both disappear after pickup now (both stayed every time before), and the Crystite goes into your inventory once. Release TBA, nothing to download yet.

- **2026-11-18 15:37 (UTC+0)** - Two things from playtesting:

1) Fixed: flying creatures could not be hurt. The server kept creatures like the Culex at ground level, but the game draws them hovering several metres up. Shots aimed at what you see went over the server's idea of where the creature was, so its health never dropped. Flying bodies (Culex, drones and the like) now have a hit area that reaches up to where the game draws them. This is our estimate of the hover height and still needs checking in real play.

2) Known bug: loot that stays on the ground after pickup. Picking loot up always works: the Crystite or item goes into your inventory and the pickup notice shows. But sometimes the crystal stays on the ground afterwards. In our tests the same setup sometimes cleared it and sometimes didn't, so the cause is inside the game client, not in what the server sends. Next step is to look at how the game itself removes picked-up loot, instead of guessing. Release TBA, nothing to download yet.

- **2026-11-18 15:02 (UTC+0)** - Started: Mission waypoints, map markers (398), UI hints, tutorials (410 tutorial cards)

  ![The real objective tracker is back](images/progress/2026-11-18_150214_1.jpg)

- **2026-11-18 14:47 (UTC+0)** - Kill loot now drops on the ground like it did on the live servers, instead of going straight into your bag.

When a creature dies, its loot lies where it fell: Crystite crystals, Health and Ammo Powerups, gear. Point at it to see what it is (for example '4x Crystite'). Walk over it to pick it up, and the usual pickup notice shows.

- Gear belongs to whoever got the kill. Crystite and power-ups are free for anyone.
- Health Powerups only get picked up when you're hurt.
- Loot left lying around disappears after 2 minutes. That's our choice; the original time isn't known.

How we know: the live-server recording turned out to contain 108 pieces of ground loot. That showed us exactly how the server described loot on the ground and what the game sends when you walk over it. (This corrects my earlier note that the live game picked loot up automatically.)

Tested in game: a kill dropped Crystite and a Health Powerup on the ground; walking over them picked both up, they disappeared, and the Crystite count went up. Release TBA, nothing to download yet.

  ![Loot drops on the ground again](images/progress/2026-11-18_144747_1.jpg)

- **2026-11-18 14:23 (UTC+0)** - You can salvage items again.

Salvaging takes an item from your inventory and gives you its salvage rewards, using the game's own salvage tables (36,296 items can be salvaged, with 167 different reward sets). Stacks are salvaged per unit. The item leaves your inventory and the rewards arrive with the usual loot notice.

Tested in game: salvaging an Ammo Pack gave 3 Research Points. Items without salvage rewards, such as Credits, are refused and nothing is taken.

Not tested yet: clicking Salvage in the inventory window itself (tested through the server so far). The gear you start with can't be salvaged yet; only items you loot can. Release TBA, nothing to download yet.

- **2026-11-18 14:05 (UTC+0)** - Boss mechanic back: Giant Aranha mini-bosses lay egg sacks during the fight, and Aranha Hatchlings come out of them.

How: the egg-sack move is in the game files, but it only plays the boss's animation. What hatched from it was in Red 5's lost AI scripts. The server now rebuilds that part: after the animation, 3 Aranha Hatchlings appear beside the boss at its level, on the boss's own cooldown from the game files (15 s for the main one), with at most 9 hatchlings alive around it. The number 3 is our choice.

Also from the creature behaviour settings:
- More special moves are read, including the Fire Hisser's Flutter and the Crystal Aranha's ability.
- 255 gunner types now hold their own preferred combat distance.

Tested in game: a Giant Aranha laid two egg sacks 22 seconds apart, with 3 hatchlings each time. Release TBA, nothing to download yet.

- **2026-11-18 13:56 (UTC+0)** - Started: AI behaviours: wander, aggro, chase, ranged, flee, group tactics (behaviour strings in dbcharacter::Monster)

  ![Each creature's behaviour settings are still in the game files, even though the AI scripts that used them are lost. The server now reads those settings:

- Special attacks: 60 creature types now use their own abilities in combat, on their own cooldowns, chances and ranges. Examples: Alpha Trapjaw Tremors and Proxy Mines, Magma Salamander Flame Breath, Magma Hisser Fire Flutter, Rockhorn Ground Pound, Blood King Dreadnaught Shield Wall, Chosen Dreadnaught Artillery Strike, Melded Varant Head Slam.
- Aggro range: 67 creature types notice you at their own distance instead of one fixed range.
- Gunfights: 297 gunner types fire in bursts (hold the trigger, then pause) and 42 keep their own preferred distance.

Tested in game: an Alpha Trapjaw laid Proxy Mines from 6 m and kept using Tremors and Proxy Mines on their cooldowns while fighting.

Not checked yet: the burst timing in game, and the Rockhorn Guardian's Ground Pound (it killed the test character before using it). Release TBA, nothing to download yet.](images/progress/2026-11-18_135658_1.jpg)

- **2026-11-18 13:51 (UTC+0)** - Started: Drops: loot tables, crystite/resources, salvage

- **2026-11-18 13:32 (UTC+0)** - Started: Elites, bosses (e.g. Baneclaw) with phases and mechanics; mini-bosses in encounters

  ![Until now every creature of the same level had the same health, so a King Skiver or even Baneclaw went down like a normal Skiver.

The game files give each creature its own health and damage multipliers, and the server now uses them:
- Skiver: 1.5x health
- King Skiver: 25x
- Hisser Queen: 35x
- Baneclaw: 3500x
- Brontodon King: 3850x
1,093 of the 3,109 creature types have one.

Co-op: 52 boss-type creatures (King Skiver, Hisser Queen, Giant Aranha, Skoraith, Septix and more) also get tougher for each extra player in the zone, using the game's own player-count tables (for example +77% health with 4 players).

Tested at level 13: Skiver 1,836 health, King Skiver 30,600, Baneclaw 4.28 million. Baneclaw then flattened the test character.

Not done yet: boss phases and special mechanics. Those were scripts on Red 5's servers and are lost, so they will have to be rebuilt. Release TBA, nothing to download yet.](images/progress/2026-11-18_133208_1.jpg)

- **2026-11-18 13:27 (UTC+0)** - Fix: bandits and other rifle-carrying enemies (Bandit Punks, Black Hills Bandits, soldiers) were doing only 1 damage per shot.

Their rifles have a placeholder damage of 1 in the game files. The real number came from each creature's own damage modifier applied to the level damage table, so that's what the server uses now. A level-13 Bandit Punk now hits for 43 per shot instead of 1, so bandit camps are a real fight again.

This is our reading of the files. Red 5's exact formula was on their servers, and the live recording has almost no creature hits on the player to check it against. Creatures that already had real weapon damage (Aranhas, Culex and so on) are unchanged. Release TBA, nothing to download yet.

- **2026-11-18 13:18 (UTC+0)** - Started: Creature spawning and despawning per zone/sub-zone (dbzonemetadata, 565 sub-zone records)

  ![Phase 3B (enemies) has started.

Red 5's spawn tables (which creature lives where) were kept on their servers and are lost. But the recording of the live servers we found shows every creature the player saw on a 44-minute trip through Coral Forest in 2016: 838 creatures of 140 kinds, with their exact positions.

From that we rebuilt the enemy camps: 78 camps now sit where those creatures really stood - Aranha nests, Skiver packs, Culex, Spitting Aranha, Bandits and Black Hills Bandits, Brinewyrms, Nautilus, Melding Carcasses and more. They fill when you come near, empty when you leave and come back a while after you clear them, at your level (the recording shows they scaled to the player). The 9 hand-made camps around Praia Tropical stay.

Tested in game: teleported to a recorded Aranha spot and the camp filled right where the recording had it.

Also in the recording, for later: 352 friendly town NPCs (Copacabana civilians, Accord and ARES soldiers, scientists) with their spots, for the towns work, and a Chosen invasion (152 Chosen) for the world events.

Not covered: the parts of Coral Forest the recording player never went to, and the other zones. Release TBA, nothing to download yet.](images/progress/2026-11-18_131848_1.jpg)

- **2026-11-18 13:07 (UTC+0)** - Your turrets, Healing Generators and other things you build are no longer safe: creatures now go for them.

- If one of your deployables is closer to a creature than you are, the creature runs to it and attacks it. Ranged creatures shoot at it, melee creatures hit it.
- Deployables now have real health and show their health bar dropping. At zero they're destroyed and disappear, and you get a message ('Your Heavy Turret was destroyed').
- Once the deployable is gone, the creature comes for you.
- Only things players build count: Engineer turrets, Healing Generators, Artillery beacons and the like. Glider Pads, terminals and the Thumper aren't attacked (the Thumper's own fight comes with the encounter work).

Tested in game: a strong creature (level 30) destroyed an Engineer Heavy Turret in about two seconds and then went for the player. Release TBA, nothing to download yet.

- **2026-11-18 09:54 (UTC+0)** - We went through every ability in the recording of Red 5's live servers and compared it with what our server does.

- Charge (Dreadnaught) now plays out like on the real servers: the charge goes through its three stages one after another, and while charging your turning is locked and gravity is off, exactly the values the live server sent. Before, only the first stage ran.
- The general fix behind it: when an ability's effect ends and starts the next effect (many abilities work in stages like this), that next effect now really goes on your character. This helps a lot of abilities, not just Charge.
- Adrenaline Rush, Incendiary Grenade, Energy Sword, Emergency Response and Healing Wave: the effects and timings follow the game's own data. The recording showed some effects lasting longer, but that turned out to be how the old server tidied up, not a different duration.

Still open: two effects the live server added on top for Incendiary Grenade and Emergency Response come from server-side triggers the game files don't describe; we'll keep working on those. Release TBA, nothing to download yet.

- **2026-11-18 07:21 (UTC+0)** - Big find for the abilities work. The community group The Melding Wars kept network recordings of the original live game servers, including a 44-minute play session from November 2016, close to the final version of Firefall. We built tools to read them, and for the first time we can see exactly what Red 5's own server did when someone used an ability - including the parts that were never in the game files.

What it showed, and what we fixed with it:
- Speed and fire-rate boosts: the real server told the game client about every speed, turn, gravity and fire-rate change itself. Ours never did, so boosts like Adrenaline Rush (+30% run speed) and Overcharge (+20% fire rate) didn't actually change anything in game. Now they do, matching the recording exactly (Adrenaline Rush: run speed x1.3).
- Follow-up effects: abilities often start a second effect from the first one (Adrenaline Rush's speed boost is one of those). The real server put those on the player too; now ours does.
- Gliding: from a Glider Pad your weapon is put away while you glide and comes back when you land, like on the live server.
- Our basic permissions (what a player may do) turned out to match the live server exactly.

The recording covered Healing Wave, Emergency Response, Incendiary Grenade, Charge, Energy Sword, Adrenaline Rush, a Glider Pad, the Locust bike and more, so we'll keep using it to check other abilities. (The recordings stay private on our side: they can contain other players' details.) Release TBA, nothing to download yet.

- **2026-11-18 06:49 (UTC+0)** - Two more steps on the battleframe abilities.

Healing Generator heals your friends too: anyone standing near your generator now gets healed, not just you. Tested with two players: the second player's health went up tick by tick from the first player's generator. It also now lasts its real 12 seconds (it was 8).

We checked the abilities against the original game: the in-game descriptions and numbers in the game files, plus the Firefall wiki (the 1.6-era pages match our files exactly):
- Overcharge (Assault): +20% rate of fire, no heat and unlimited ammo for 4 seconds, 30 s recharge. Our version already does exactly that.
- Heavy Armor (Dreadnaught): you take 50% less damage for 6 seconds, 30 s recharge. Confirmed with an automatic test.
- Healing Generator (Biotech): 12 seconds, 5 m heal radius, about 6 health per second. Now matches.

Some ability steps only existed on Red 5's servers. We searched the files the community saved from the old servers as well: they list those steps but almost never their values, so where a step's job is clear from the ability's own description (like Overcharge's unlimited ammo) we build it from that. Release TBA, nothing to download yet.

- **2026-11-18 06:35 (UTC+0)** - More work on the battleframe abilities item (Assault, Biotech, Dreadnaught, Engineer, Recon).

- All five ultimates (the abilities that need a full supercharge bar) now tested and working: Assault Shockwave (hit for 1051), Biotech Heroism (buffs), Dreadnaught Absorption Bomb (two hits of 1262), Engineer Anti-Personnel Turret (built, and it killed a creature), Recon Artillery Strike.
- Artillery Strike works end to end: the beacon now lands on the ground where you aim (ability shots used to only 'land' on a creature), the beacon appears, and the strike pounds the area (our test dummy died to it); the beacon then goes away.
- Healing Generator (Biotech) works: it's placed, then heals you while you stand near it, and disappears after its time is up.
- These abilities work by putting their effects on the object they create (the beacon, the generator), which our server couldn't do before; that now works for any such ability.
- Your energy bar now uses your battleframe's real numbers (300 to 500 energy, recharging 75 to 125 per second) instead of the same made-up values for everyone. Ability cooldowns already came from each ability's own recharge value.
- Fixed: the Anti-Personnel Turret had 4 million health by mistake; deployables now get their real health.

Still to do for this item: placing a Supply Station or Remote Explosive (needs a real click, which is on the playtest list), the Healing Generator healing friends standing near you (only the owner for now), and some ability steps that existed only on the original servers. Release TBA, nothing to download yet.

- **2026-11-18 05:58 (UTC+0)** - Done: Gliding and jetpack rules (energy, fall damage)

  ![Gliding works. Step onto a Glider Pad and it throws you into the air; you then glide with the game's own glider HUD until you touch the ground again.

How it works, the Firefall way:
- In Firefall you can't open a glider whenever you like: a Glider Pad (and its ~40 coloured variants) launches you and gives you the glider for that flight. Our server now reads each pad's trigger from the game data, so standing on one launches you (about 42 m/s in our test).
- While you're airborne from a pad, gliding is allowed; once you land, it's switched off again.
- The jetpack and its energy bar were already working (the game runs them itself with your battleframe's numbers), and fall damage was done earlier, so this roadmap item is complete.

Tested in game: placed a Glider Pad under the character -> launched, glider HUD on, glided about 1.1 km over 88 seconds without any input, landed, glider switched off. Pads are placed with a calldown in the game; the item side of that comes with the inventory work. Release TBA, nothing to download yet.](images/progress/2026-11-18_055847_1.jpg)

- **2026-11-18 05:48 (UTC+0)** - Done: Status effects, buffs/debuffs, damage types, resistances

- **2026-11-18 04:58 (UTC+0)** - More work on the battleframe abilities after checking every ability on all five frames.

- Stuns and freezes now hold creatures: when an ability freezes or knocks down an enemy (Meteor Strike's impact, the Dreadnaught's Charge and others), the creature stops moving and attacking for as long as the effect lasts.
- Delayed effects now go off: some abilities do their work a moment later (melee follow-ups, timed blasts). Those delayed steps now run, once, at the right time.
- Charges and dashes (Afterburner, Charge): your own dash was already handled by the game; creatures that use the same kind of charge now move too.
- Crash fix: when several rounds hit a creature at the very same moment, it could be 'killed' several times over (extra XP and repeated death messages), and in one test that knocked the game off the server. A dead target now ignores further hits, so it dies exactly once.

Not done yet: placing a Supply Station or Remote Explosive (needs a real click to test, which we'll do in the playtest), and a handful of ability steps that only existed on the original servers with no data left in the game files. Release TBA, nothing to download yet.

- **2026-11-18 02:43 (UTC+0)** - Two changes.

Your Steam name, everywhere: every player's character now carries their full Steam name - over your head, in chat, in the squad list, in the JOIN window. It's checked every time you start the game, so if you change your Steam name, your character follows. A name you typed on the character screen is replaced by your Steam name the next time you start. If someone else in the same world already uses your exact name, you get a number after it (for example walkingcorpse2). Spaces and symbols are left out (letters, numbers, _ and - stay) so other players can whisper you by name.

Engineer turrets: the Engineer's Heavy Turret ability now really builds its turret where you aim (up to 4 m away, one at a time - placing a new one replaces the old). It fights for you: in our test it shot the first Aranha that came into range. This came out of a check of every ability on all five battleframes; the other abilities that still skip a step (dashes like Afterburner and Charge, some timed effects, the Supply Station and Remote Explosive placement) are next on the list.

Tested: names for three cases (our pre-Steam test name, a name typed in game, and a second account with the same Steam name), the turret in game with the Engineer. Release TBA, nothing to download yet.

  ![Your Steam name is your name in game + Engineer turrets build](images/progress/2026-11-18_024349_1.jpg)

  ![Your Steam name is your name in game + Engineer turrets build](images/progress/2026-11-18_024349_2.jpg)

- **2026-11-18 02:17 (UTC+0)** - Done: Health, shields, death and respawn, resurrect by other players

  ![The second combat item is done: what happens when you go down, and how you get back up.

How it works now:
- When your health hits zero you go down and bleed out, with the game's own bleedout screen and its timer. If nobody helps, you respawn after 20 seconds.
- Respawn Now (R) brings you back at the spawn point straight away.
- A friend can walk up and hold E for 3 seconds to revive you where you lie, with a quarter of your health.
- New: Self Revive (G) works. It costs 250 Credits, stands you up where you fell with full health, and the Credits come off your wallet. If you can't afford it the button stays greyed out and Respawn Now still works.

About shields: Firefall's battleframes in this version have no separate shield bar (the game sends 0), so protection comes from abilities and armour effects, which already reduce damage.

Tested in game: down -> self revive took 250 of 400 Credits and stood the character up at full health; a second try with 150 left was refused and the bleedout screen stayed usable. Revives by a friend were tested earlier with two clients; the real hold-E prompt still needs the two-PC playtest.

Note: Credits come from daily rewards, repeatable missions and events in the original game (not from kills), so you'll earn them once that part of the economy is in. Release TBA, nothing to download yet.](images/progress/2026-11-18_021710_1.jpg)

- **2026-11-18 02:09 (UTC+0)** - Done: Weapon fire, projectiles, hit detection, headshots, damage numbers, ammo/reload (dbitems::Weapons, 318 templates)

- **2026-11-18 01:53 (UTC+0)** - Change to yesterday's squads: you now choose who is in your squad. Nobody joins automatically any more.

How it works:
- Invite with the game's own squad invite (or type !squad invite <name>). Your friend gets the game's own 'Squad Invitation' notice (press N to view) and can accept or decline it. Unanswered invites run out.
- Once they accept, both of you see the squad list top left (leader marked with a star) and the squad marker over each other's heads.
- !squad accept / !squad decline / !squad leave work as chat commands too; the leader can !squad kick <name> and hand over the lead with !squad lead <name>. Up to 5 per squad.
- Squad chat now only reaches your squad. Leaving the world takes you out of the squad.

Tested with two game clients: the invite notice showed up, the accept came through the game's own button path, both squad lists filled, and a kick cleared both. With nobody accepting, nobody joined.

Also new: the connection relay (how friends reach your world through Steam without any router setup) now carries the real game. On one PC we sent everything through Steam's own peer-to-peer network to ourselves: login, loading, the world and playing all ran through it with a perfect connection rating. What still needs a real friend is the internet path between two different homes.

Not there yet: the squad list shows level 1 for everyone, and the game's kick/promote buttons are wired by best guess (the !squad commands work for sure). Release TBA, nothing to download yet.

  ![Squads are now by invitation + the game runs through the Steam relay](images/progress/2026-11-18_015311_1.jpg)

  ![Squads are now by invitation + the game runs through the Steam relay](images/progress/2026-11-18_015311_2.jpg)

- **2026-11-18 01:23 (UTC+0)** - Done: Squad/party mapped to Steam friends; in-game chat works between players

  ![Everyone who joins your world is now in your squad, and the game's own squad list shows it.

Top left of the HUD you now see your squad: every player in the world with their health bar, and a star next to the leader (the host, or whoever was there first). Squadmates get the green squad marker over their heads, so you can find each other. When a friend leaves, the list clears; when they come back, it fills again.

How we got there: the old servers' squad system was never documented anywhere. We took the game client apart with Ghidra (a free reverse-engineering tool) and followed the code that builds the squad list back to the network message it reads, then made our server send that message the exact way the client expects.

Tested with two game clients in one world: both lists showed both players with the right leader; leaving cleared it; rejoining brought it back. Chat between players already worked.

Not there yet: the list shows level 1 for everyone, and the game's own invite / kick / promote buttons don't do anything yet (for now your squad = everyone in your world). Release TBA, nothing to download yet.](images/progress/2026-11-18_012332_1.jpg)

- **2026-11-18 01:22 (UTC+0)** - --help

- **2026-11-17 23:53 (UTC+0)** - Inviting now happens where it makes sense: in your world, after you've started hosting.

HOST A WORLD: pick FRIENDS CAN JOIN or INVITE ONLY, then START HOSTING. The window explains how inviting works, and no longer asks you to invite people before your world exists.

Once you're in your world:
- !friends lists your Steam friends who are online (those already in Firefall are marked).
- !invite <name> sends that friend a normal Steam game invite straight away. Part of the name is enough. Accepting it starts their Firefall and joins you. In an invite-only world it also lets them in.
- The Steam overlay's 'Invite to game' works too.

Only the host can send invites, so a guest can't send invites from the host's Steam account.

Tested: !friends listed the online friends from Steam, and !invite with a made-up name answered that no such friend is online (no real invites were sent during testing). Sending a real invite and joining through it is part of the upcoming two-PC session. Release TBA, nothing to download yet.

  ![Invite friends from inside your world](images/progress/2026-11-17_235355_1.jpg)

- **2026-11-17 20:33 (UTC+0)** - Hosting a world got its own window.

Press HOST A WORLD and a window opens where you pick who may come in:
- FRIENDS CAN JOIN: any of your Steam friends can join you (from the JOIN window in the game, or 'Join Game' in Steam).
- INVITE ONLY: only the friends you invite can get in. Anyone else is turned away.

Below that are your Steam friends who are online right now (those already in Firefall are marked), each with an INVITE button. Invites go out through Steam the moment your world starts, so your friend gets a normal Steam game invite, and accepting it starts their Firefall and joins you straight away. Then press START HOSTING.

In a friend's JOIN window, an invite-only world is marked '(invite only)'.

Tested on one PC: the window lists the real online friends, the choices and buttons work, and the menu talks to the launcher. The screenshot uses sample names. The full two-PC trip (invite, join, play) is next, in a real session with a friend. Release TBA, nothing to download yet.

  ![Host your world your way: friends or invite only](images/progress/2026-11-17_203308_1.jpg)

- **2026-11-17 20:26 (UTC+0)** - Two changes to playing with friends.

Join from Steam itself: when you host a world, Steam now knows how to join you. Your friends can right-click your name in their Steam friends list and pick 'Join Game', or you can invite them from the Steam overlay. Steam starts their Firefall, and the start menu goes straight into joining you, with no clicking through menus. If their game is already open, the menu picks the request up within a few seconds. Tested on one PC by starting the game the way Steam does for 'Join Game': the menu went straight into joining. The full trip between two PCs is still to be tried in a real session with a friend.

A bigger JOIN window: the friends window is now a large panel of its own, with room for seven friends, big names and a wide JOIN button on each row. Friends who are in Firefall but not hosting are marked '(playing)'. The screenshot uses sample names to show the layout.

Also noted for squads: putting everyone in a world into one squad works on the server side, but the game's own squad list needs a part of the protocol nobody has documented yet, so that's next on the research list. Release TBA, nothing to download yet.

  ![Join from Steam, and a bigger JOIN window](images/progress/2026-11-17_202659_1.jpg)

- **2026-11-17 19:22 (UTC+0)** - Two changes to the start menu, and two new items on the roadmap.

The JOIN window: the menu button is now simply called JOIN. Clicking it opens a window listing your Steam friends who are in Firefall right now, each with their own JOIN button. Friends who are hosting a world are listed first. If a friend is playing but not hosting, the window tells you to ask them to press HOST A WORLD. When nobody's online it says 'None of your friends are playing Firefall right now', as in the screenshot. BACK returns to the menu.

Fixed: the game went straight into the world instead of stopping at the start menu. That came from our test automation, which left its 'skip the menu' switches in the game's settings file. They're removed, and the test script now always takes them back out.

Added to Phase 8 (dedicated servers):
- Connect by address: a box in the JOIN window where you type a dedicated server's address, with a CONNECT button. It needs safe login over the network on the server side first, which is why it comes with the dedicated servers.
- Dedicated servers provide the full-detail textures: a server hands static.vtex0/1/2 (the three sharpest texture levels, 23 GB) to players who connect, like Red 5's servers streamed them, so you don't need the separate download.

Release TBA, nothing to download yet.

  ![New JOIN window, and two Phase 8 additions](images/progress/2026-11-17_192244_1.jpg)

- **2026-11-17 19:12 (UTC+0)** - Done: Animations for everything (owner 2026-11-15: "make sure you add the animations for everything later"): NPC melee/attack _(started 2026-11-16 19:19 (UTC+0))_

- **2026-11-17 19:05 (UTC+0)** - Done: AI and encounters (rewrite of the first creature AI), NPCs, missions _(started 2026-11-17 15:24 (UTC+0))_

  ![AI and encounters finished: repulsor, race, and the world part of our server](images/progress/2026-11-17_190510_1.jpg)

- **2026-11-17 18:54 (UTC+0)** - Two more parts of the world for our own server.

Carrying things: thumper parts, resonators, canisters, datapads and the rest of the game's carryable objects can now lie in the world. Walk up, press E and you pick it up; the game's own 'carrying' effect goes on you (a red resonator glows next to you). Press E again to put it down, and if you go down you drop it. Tested with a Red Resonator (screenshot).

Missions: a first mission system. A mission is a list of steps: go to a place, kill a number of a creature, or carry something from one place to another. The current step gets a waypoint marker, progress shows in chat, and finishing pays out XP (the game shows its own 'Mission Reward' pop-up) plus items. Two example missions for Coral Forest:
- Beach sweep: go down to the beach, kill three Aranha Workers, report back at the outpost. Tested in game: kills counted 1/3, 2/3, 3/3, then +6000 XP Mission Reward and 250 Crystite (screenshot).
- Lost resonator: a resonator lies near the Culex swarm, carry it back to the outpost.
For now you start one with !mission list and !mission start <number>.

Honest notes: these are our own missions, written in a simple file so more are easy to add. The game's 563 original missions had their logic on Red 5's servers, and the game's mission window uses messages nobody has documented yet, so it isn't used yet. Hooking up that window and bringing the real missions back is Phase 4 work. The waypoint marker is wired to the game's own mission marker, but I haven't seen it on screen yet.

Next in Phase 7: two more world events (melding repulsor, race), then animations part 2. Release TBA, nothing to download yet.

  ![Carrying things, and missions](images/progress/2026-11-17_185430_1.jpg)

  ![Carrying things, and missions](images/progress/2026-11-17_185430_2.jpg)

- **2026-11-17 15:44 (UTC+0)** - The first encounter runs on our own server: the thumper, Firefall's signature activity.

How it works: call a thumper down and it lands in front of you and starts digging for 90 seconds. Every 20 seconds a wave of the zone's creatures comes at it: Aranhas, Skivers and Culex, two creatures in the first wave and one more each wave. Chat shows how full it is (25%, 50%, 75%). Defend it until it's done and everyone within 60 m gets the haul: Crystite and Sifted Earth, more for each wave survived. If nobody is left standing near it for 15 seconds, it gives up and lifts off empty.

Tested in game (screenshots): an Accord Thumper standing on the platform, with an auto-turret beside it for backup. Five waves came, the turret and I fought them off (I went down once and got back up), and it finished with 650 Crystite and 45 Sifted Earth in the inventory. The kills along the way took my character from level 10 to 11.

Honest notes: the original thumper rules were on Red 5's servers and are lost, so the timing, waves and haul are our own design built from the game's real pieces, and easy to tune. Creatures go for the players for now, not the thumper itself, and there's no thumper progress window yet (the status is in chat). For now you start one with !thump. Calling one in from an item comes later.

Underneath it's a general encounter system, so the next world events (the melding repulsor, races) plug into the same frame. Release TBA, nothing to download yet.

  ![The first encounter runs on our own server: the thumper, Firefall's signature activity.

How it works: call a thumper down and it lands in front of you and starts digging for 90 seconds. Every 20 seconds a wave of the zone's creatures comes at it: Aranhas, Skivers and Culex, two creatures in the first wave and one more each wave. Chat shows how full it is (25%, 50%, 75%). Defend it until it's done and everyone within 60 m gets the haul: Crystite and Sifted Earth, more for each wave survived. If nobody is left standing near it for 15 seconds, it gives up and lifts off empty.

Tested in game (screenshots): an Accord Thumper standing on the platform, with an auto-turret beside it for backup. Five waves came, the turret and I fought them off (I went down once and got back up), and it finished with 650 Crystite and 45 Sifted Earth in the inventory. The kills along the way took my character from level 10 to 11.

Honest notes: the original thumper rules were on Red 5's servers and are lost, so the timing, waves and haul are our own design built from the game's real pieces, and easy to tune. Creatures go for the players for now, not the thumper itself, and there's no thumper progress window yet (the status is in chat). For now you start one with !thump. Calling one in from an item comes later.

Underneath it's a general encounter system, so the next world events (the melding repulsor, races) plug into the same frame. Release TBA, nothing to download yet.](images/progress/2026-11-17_154456_1.jpg)

- **2026-11-17 15:37 (UTC+0)** - Two more pieces of the world for our own server.

Turrets fight: a turret deployable now takes its real weapon from the game data. The anti-personnel auto-turret, for example, fires 60 damage every 175 ms out to 65 m. It shoots the nearest hostile creature it can see, turns its aim toward it, and the kill counts for the player who placed it (XP and loot). Tested: spawned Aranhas around an auto-turret and it killed them within seconds, the XP went to the player. For now the hits land instantly and the turret shows no muzzle flash or tracer; the shot visuals are still to come.

Vehicles: the server can now put the game's vehicles in the world, built from the game data: name, health and how the driver sits. Walk up and press E to get in the driver seat. The game shows its own vehicle HUD (health and speed gauge) and its 'Press W to accelerate' tip. Getting out puts you next to the vehicle. Your client drives the vehicle and the server passes its position to everyone nearby. Tested with the Cobra Cycle: it appeared on the platform, I got in, the vehicle HUD came up, and I got out again (screenshots). Actually driving it around still needs a real person on the keyboard to try. For now vehicles come from the command !vehicle <id> (e.g. 28 Cobra Cycle, 59 LGV, 53 Thumper Cart); calling one from your vehicle ability comes later.

Still to do in this part: thumpers and resource nodes, carryables, then encounters and missions. Release TBA, nothing to download yet.

  ![Two more pieces of the world for our own server.

Turrets fight: a turret deployable now takes its real weapon from the game data. The anti-personnel auto-turret, for example, fires 60 damage every 175 ms out to 65 m. It shoots the nearest hostile creature it can see, turns its aim toward it, and the kill counts for the player who placed it (XP and loot). Tested: spawned Aranhas around an auto-turret and it killed them within seconds, the XP went to the player. For now the hits land instantly and the turret shows no muzzle flash or tracer; the shot visuals are still to come.

Vehicles: the server can now put the game's vehicles in the world, built from the game data: name, health and how the driver sits. Walk up and press E to get in the driver seat. The game shows its own vehicle HUD (health and speed gauge) and its 'Press W to accelerate' tip. Getting out puts you next to the vehicle. Your client drives the vehicle and the server passes its position to everyone nearby. Tested with the Cobra Cycle: it appeared on the platform, I got in, the vehicle HUD came up, and I got out again (screenshots). Actually driving it around still needs a real person on the keyboard to try. For now vehicles come from the command !vehicle <id> (e.g. 28 Cobra Cycle, 59 LGV, 53 Thumper Cart); calling one from your vehicle ability comes later.

Still to do in this part: thumpers and resource nodes, carryables, then encounters and missions. Release TBA, nothing to download yet.](images/progress/2026-11-17_153738_1.jpg)

- **2026-11-17 15:24 (UTC+0)** - Started: AI and encounters (rewrite of the first creature AI), NPCs, missions

  ![Started: AI and encounters (rewrite of the first creature AI), NPCs, missions](images/progress/2026-11-17_152413_1.jpg)

  ![Started: AI and encounters (rewrite of the first creature AI), NPCs, missions](images/progress/2026-11-17_152413_2.jpg)

- **2026-11-17 15:09 (UTC+0)** - Done: Gameplay systems: chat + ! commands (!level, !pos, !tp), emotes, logout, ability activation + recharge + self status effects (Afterburner dash works) done 2026-10-21.

  ![Done: Gameplay systems: chat + ! commands (!level, !pos, !tp), emotes, logout, ability activation + recharge + self status effects (Afterburner dash works) done 2026-10-21.](images/progress/2026-11-17_150959_1.jpg)

- **2026-11-17 15:01 (UTC+0)** - Done: Player character: loadout/stats/appearance from RIN data, spawn pose, movement relay. Character appears with head, hair, Assault armour, starting loadout and item stats; walk/sprin...

- **2026-11-17 14:49 (UTC+0)** - Three player features for our own server.

Switching battleframes: you can now change between the five battleframes (Assault, Biotech, Dreadnaught, Engineer, Recon). The server swaps your frame and puts you back where you stood, with that frame's armour, weapons, abilities and health. Each frame keeps its own level and XP, as in the original, so a new frame starts at level 1. Tested Assault to Biotech: new armour, the Biotech abilities on the bar, 361 health at level 1. For now you switch with the chat command !frame <name>. The game's own Battleframe Terminal is wired up on the server side (its frame list and its 'equip' request), but there's no terminal standing in the world yet, so that path is untested.

Fall damage: the original had it, but its numbers lived on Red 5's servers, so ours is our best guess. We measured the game's gravity (about 24 m/s², much heavier than Earth's). Landing faster than 35 m/s (about a 25 m drop) hurts, and around 90 m is lethal. Tested: a 23 m drop did nothing, a 55 m drop took 339 of 576 health. Meteor Strike landings, being thrown by a creature and your first landing after spawning don't count.

Reviving friends: when a player is down, a teammate within 4 m can hold E for 3 seconds to get them back up where they fell, with a quarter of their health. Tested with two players: one went down, the other revived them, and on screen the downed player stood back up. The game's 'hold E' prompt is wired to the same messages the original used but hasn't been seen on screen yet.

Still to do in this part: gear and visual slots from the inventory, consumables, scopes. Release TBA, nothing to download yet.

  ![Three player features for our own server.

Switching battleframes: you can now change between the five battleframes (Assault, Biotech, Dreadnaught, Engineer, Recon). The server swaps your frame and puts you back where you stood, with that frame's armour, weapons, abilities and health. Each frame keeps its own level and XP, as in the original, so a new frame starts at level 1. Tested Assault to Biotech: new armour, the Biotech abilities on the bar, 361 health at level 1. For now you switch with the chat command !frame <name>. The game's own Battleframe Terminal is wired up on the server side (its frame list and its 'equip' request), but there's no terminal standing in the world yet, so that path is untested.

Fall damage: the original had it, but its numbers lived on Red 5's servers, so ours is our best guess. We measured the game's gravity (about 24 m/s², much heavier than Earth's). Landing faster than 35 m/s (about a 25 m drop) hurts, and around 90 m is lethal. Tested: a 23 m drop did nothing, a 55 m drop took 339 of 576 health. Meteor Strike landings, being thrown by a creature and your first landing after spawning don't count.

Reviving friends: when a player is down, a teammate within 4 m can hold E for 3 seconds to get them back up where they fell, with a quarter of their health. Tested with two players: one went down, the other revived them, and on screen the downed player stood back up. The game's 'hold E' prompt is wired to the same messages the original used but hasn't been seen on screen yet.

Still to do in this part: gear and visual slots from the inventory, consumables, scopes. Release TBA, nothing to download yet.](images/progress/2026-11-17_144917_1.jpg)

  ![Three player features for our own server.

Switching battleframes: you can now change between the five battleframes (Assault, Biotech, Dreadnaught, Engineer, Recon). The server swaps your frame and puts you back where you stood, with that frame's armour, weapons, abilities and health. Each frame keeps its own level and XP, as in the original, so a new frame starts at level 1. Tested Assault to Biotech: new armour, the Biotech abilities on the bar, 361 health at level 1. For now you switch with the chat command !frame <name>. The game's own Battleframe Terminal is wired up on the server side (its frame list and its 'equip' request), but there's no terminal standing in the world yet, so that path is untested.

Fall damage: the original had it, but its numbers lived on Red 5's servers, so ours is our best guess. We measured the game's gravity (about 24 m/s², much heavier than Earth's). Landing faster than 35 m/s (about a 25 m drop) hurts, and around 90 m is lethal. Tested: a 23 m drop did nothing, a 55 m drop took 339 of 576 health. Meteor Strike landings, being thrown by a creature and your first landing after spawning don't count.

Reviving friends: when a player is down, a teammate within 4 m can hold E for 3 seconds to get them back up where they fell, with a quarter of their health. Tested with two players: one went down, the other revived them, and on screen the downed player stood back up. The game's 'hold E' prompt is wired to the same messages the original used but hasn't been seen on screen yet.

Still to do in this part: gear and visual slots from the inventory, consumables, scopes. Release TBA, nothing to download yet.](images/progress/2026-11-17_144917_2.jpg)

- **2026-11-17 14:25 (UTC+0)** - Done: World: entities, scoping, views/keyframes/updates (GSS), zone load from game data. Real client now shows terrain + HUD + own character from our server; still to do: scoping of othe...

- **2026-11-17 14:11 (UTC+0)** - Firefall Reborn now runs entirely on our own server code. The launcher and the installer start Reborn.Server, and PIN (the community server we started from, which has no licence) is no longer in the installer at all. That also settles the PIN licence question: we no longer need anyone's permission to ship.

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

- **2026-11-17 14:00 (UTC+0)** - Three multiplayer follow-ups for the shared world.

Chat channels now behave like channels: Say reaches players within 50 m, Yell within 200 m, Whisper only the player you name (if nobody by that name is in your world you get a 'not in this world' notice instead). Zone chat and the other channels still reach everyone in the world; squad, platoon and army chat wait for squads and armies to exist. The Say/Yell ranges are our best guess (the original values lived on Red 5's servers) and can be tuned.

Enemy camps now match the level of the player who wakes them, not the level of whoever logged in first. A level 1 friend walking up to a camp alone gets level 1 enemies; a level 10 player gets level 10.

No PvP in the open world, the same as the original outside duels and arenas: your shots and abilities cannot hurt other players, while healing abilities still reach them. Checked with two clients on one PC: when one player goes down, the other sees them collapse, then stand back up on respawn (screenshot is from the second player's view).

Next: Steam friend join flow, squads and squad chat, more creatures. Release still TBA, nothing to download yet.

  ![Three multiplayer follow-ups for the shared world.

Chat channels now behave like channels: Say reaches players within 50 m, Yell within 200 m, Whisper only the player you name (if nobody by that name is in your world you get a 'not in this world' notice instead). Zone chat and the other channels still reach everyone in the world; squad, platoon and army chat wait for squads and armies to exist. The Say/Yell ranges are our best guess (the original values lived on Red 5's servers) and can be tuned.

Enemy camps now match the level of the player who wakes them, not the level of whoever logged in first. A level 1 friend walking up to a camp alone gets level 1 enemies; a level 10 player gets level 10.

No PvP in the open world, the same as the original outside duels and arenas: your shots and abilities cannot hurt other players, while healing abilities still reach them. Checked with two clients on one PC: when one player goes down, the other sees them collapse, then stand back up on respawn (screenshot is from the second player's view).

Next: Steam friend join flow, squads and squad chat, more creatures. Release still TBA, nothing to download yet.](images/progress/2026-11-17_140023_1.jpg)

- **2026-11-16 20:00 (UTC+0)** - Done: Shared world: players in a zone see each other (character, movement, shots, health, downed/death, respawn, level-up, chat) and fight the same enemies (shared camps; each enemy atta...

- **2026-11-16 19:35 (UTC+0)** - Own server update: knock-backs work both ways now. Meteor Strike's impact throws the enemies it hits back from the crater, as the game's own ability data says it should.

- **2026-11-16 19:19 (UTC+0)** - Own server update, animations part 1: enemies now play their death animation when you kill them (an Aranha flips over and collapses) instead of freezing upright until they vanish, and knock-backs work: a Brontodon's charge sends you flying about 13 m. Creature attack animations (bites, pounces, charges) already played; next are hit reactions and the rest of the list.

- **2026-11-16 19:19 (UTC+0)** - Started: Animations for everything (owner 2026-11-15: "make sure you add the animations for everything later"): NPC melee/attack

- **2026-11-16 19:05 (UTC+0)** - Own server fix: levelling up now raises your health properly. Before, your maximum went up but you stayed at your old health; now the extra health is yours straight away (an Assault goes from 576 at level 10 to 801 at level 12, following the game's own level table).

- **2026-11-16 18:59 (UTC+0)** - Own server update: two more creatures from the old fan wiki live near Praia Tropical now. A pair of Culex (flying insects with a ranged stinger) hover east of the beach, and a Skiver nest to the west: Skivers leap at you from mid range and spit acid. Both render fully textured with their real names, and the death screen tells you which one got you.

- **2026-11-16 18:50 (UTC+0)** - Own server update: Brontodons now throw boulders. The herd near Praia Tropical leaves you alone until you shoot one; then it throws a boulder from up to 20 m, charges you and sweeps with its tusks. (The plain Brontodon in the game data has no boulder, so the herd uses the Brontodon variant that does.)

- **2026-11-16 16:50 (UTC+0)** - Own server update: the XP pop-up now says KILL under the XP instead of 'unknown', and enemies show their real level on their health plates (it was 0). The Giant Aranha's acid now splashes where it lands instead of around the spider itself, and leaves you burning briefly: the game's own acid burn effect now ticks on the server (status effects with timed updates work in general now). Next: more creatures from the old fan wiki, the Brontodon's boulder throw, animations.

- **2026-11-16 12:14 (UTC+0)** - Done: Finest virtual-texture levels static.vtex0-2 (23 GB, streamed by the dead servers): the real files, shared by

- **2026-11-16 07:55 (UTC+0)** - Own server fix: creature path finding is smarter. Creatures now step down off ledges, no longer get stuck inside rocks, and when they can't reach you (you're up on a platform) they wait at the closest spot instead of wandering into caves underneath.

- **2026-11-16 07:47 (UTC+0)** - Own server update: three fixes. (1) Your health now comes from your battleframe, its gear and its level instead of a flat 1000 (a level 10 Assault has 576, it grows as you level). (2) The launcher no longer fails with 'could not create your account (500)' after the game was closed badly: it now waits until the database has finished starting. (3) Creatures find their way round rocks and buildings: when something blocks them they work out a path (A*) over the real world collision, e.g. Aranha Workers walked 60 m round the cliff and up the slope toward a player standing on a platform above them.

  ![Own server update: three fixes. (1) Your health now comes from your battleframe, its gear and its level instead of a flat 1000 (a level 10 Assault has 576, it grows as you level). (2) The launcher no longer fails with 'could not create your account (500)' after the game was closed badly: it now waits until the database has finished starting. (3) Creatures find their way round rocks and buildings: when something blocks them they work out a path (A*) over the real world collision, e.g. Aranha Workers walked 60 m round the cliff and up the slope toward a player standing on a platform above them.](images/progress/2026-11-16_074743_1.jpg)

- **2026-11-15 12:35 (UTC+0)** - Own server update: the world's creatures are the real ones now, fully textured: Aranha Workers that leap at you, a Giant Aranha that spits acid, and a herd of Brontodons that ignore you until you shoot one, then charge and knock you back. Their move sets come from the old Firefall fan wiki (rescued from the Internet Archive), since the original creature AI lived only on Red 5's servers. Next: enemy names on health bars and XP pop-ups, acid pools, more creatures.

- **2026-11-15 11:59 (UTC+0)** - Own server update: creatures fight like creatures now. Aranhas and other melee creatures use the game's own creature attacks: a bite with its attack animation (damage from the original level tables), and a pounce where they leap at you from up to 16 m away and land a hard hit. Next: more enemy moves (lunges, knock-back) and more animations.

- **2026-11-15 11:33 (UTC+0)** - Own server update: the supercharge meter is in. Damage you deal fills it (about 2% per hit on an Aranha), Shockwave needs a full bar and empties it, and the supercharge power-up fills it straight away. Abilities whose conditions aren't met are now refused properly instead of half-firing. Next: enemy special attacks.

- **2026-11-15 11:25 (UTC+0)** - Own server update: melee works. The swing plays its animation and hits the nearest enemy in front of you for the module's Melee Damage. With Meteor Strike, Overcharge and Shockwave already working, all four starter abilities now do their job. Next: the supercharge meter for Shockwave.

- **2026-11-15 11:21 (UTC+0)** - Own server update: Shockwave works. It charges, then sends its wave forward, and every enemy the wave touches takes the module's Shockwave Damage (tested: one wave killed an Aranha). Overcharge runs for its full time as well. Next: melee, and the supercharge meter that Shockwave needs (for now you can use it again straight away).

- **2026-11-15 11:16 (UTC+0)** - Own server update: boosts now really work. The damage power-up doubles the damage you deal, the armour power-up cuts the damage you take to a tenth (tested: Aranha bites went from 84 to 8 for the boost's 7 seconds), and Meteor Strike's leap gives its real damage protection. Overcharge's no-ammo effect is counted on the server too. Next: Overcharge, Shockwave and melee themselves.

- **2026-11-15 11:10 (UTC+0)** - Own server fix: enemy health bars now show as soon as you aim at an enemy, not only after your first hit. Still missing: enemy names and levels on those bars.

- **2026-11-15 10:58 (UTC+0)** - Own server update: the ability system has started. The server now runs the game's own ability scripts: health packs heal you, ammo packs refill your weapons, boost power-ups light up, and Meteor Strike's landing now damages every enemy in its blast radius (using the module's real Crater Damage and radius). Next: damage/armour boosts counted on the server, then Overcharge, Shockwave and melee.

- **2026-11-15 04:46 (UTC+0)** - Own server update: kills now give XP and loot. XP comes with the +XP pop-up, fills the XP bar and levels your battleframe up (saved to your character). Loot rolls from the game's own loot tables (checked for all 3109 enemy types): Crystite and items land in your inventory and stay there between sessions, and power-ups trigger on pickup. Next: the ability system (power-up heals and ammo, enemy special attacks, your own abilities).

- **2026-11-15 03:43 (UTC+0)** - Own server update: the world now has real collision (our own reader for the game's Havok collision data): enemies walk on terrain, floors and rocks, steer around obstacles, and walls and hills block shots both ways. Enemy camps are placed around Praia Tropical (Aranhas, Dark Ones, Chosen, beetles); they wake up when you come near and come back a couple of minutes after you clear them, with status messages in chat. Next: loot and XP, then animations.

  ![Own server update: the world now has real collision (our own reader for the game's Havok collision data): enemies walk on terrain, floors and rocks, steer around obstacles, and walls and hills block shots both ways. Enemy camps are placed around Praia Tropical (Aranhas, Dark Ones, Chosen, beetles); they wake up when you come near and come back a couple of minutes after you clear them, with status messages in chat. Next: loot and XP, then animations.](images/progress/2026-11-15_034313_1.jpg)

- **2026-11-15 02:39 (UTC+0)** - Own server progress: combat works. Enemies from the game's own data can be spawned (soldiers, Aranhas, Brontodons) with their real models, names, factions and weapons. You can shoot them (weapon damage from game data, floating damage numbers) and they fight back: creatures close in and bite, soldiers keep their distance and fire at their weapon's rate. Enemy health and damage scale with level from the original level tables, and the death screen shows who killed you. Also fixed: Meteor Strike launch and impact, flashing energy bar, screen shake. Next: terrain and walls for enemies and shots, then animations.

  ![Own server progress: combat works. Enemies from the game's own data can be spawned (soldiers, Aranhas, Brontodons) with their real models, names, factions and weapons. You can shoot them (weapon damage from game data, floating damage numbers) and they fight back: creatures close in and bite, soldiers keep their distance and fire at their weapon's rate. Enemy health and damage scale with level from the original level tables, and the death screen shows who killed you. Also fixed: Meteor Strike launch and impact, flashing energy bar, screen shake. Next: terrain and walls for enemies and shots, then animations.](images/progress/2026-11-15_023911_1.jpg)

  ![Own server progress: combat works. Enemies from the game's own data can be spawned (soldiers, Aranhas, Brontodons) with their real models, names, factions and weapons. You can shoot them (weapon damage from game data, floating damage numbers) and they fight back: creatures close in and bite, soldiers keep their distance and fire at their weapon's rate. Enemy health and damage scale with level from the original level tables, and the death screen shows who killed you. Also fixed: Meteor Strike launch and impact, flashing energy bar, screen shake. Next: terrain and walls for enemies and shots, then animations.](images/progress/2026-11-15_023911_2.jpg)

- **2026-10-20 19:05 (UTC+1)** - Done: Two repos: private source repo + public releases repo (README, screenshots, Setup.exe asset, version tags)

- **2026-10-20 19:03 (UTC+1)** - Done: Auto-updater: on launch check the public releases repo for a newer mod version, download (sha256 checked), apply, restart.

- **2026-10-20 18:53 (UTC+1)** - Done: Uninstaller / restore: put every *.reborn.bak back (built into the installer; tested end to end on the Steam copy: originals back, saves kept, reinstall works)

- **2026-10-20 18:50 (UTC+1)** - Done: Replace Red 5's licence agreement screen (first-run EULA mentions their servers and the RedHanded anti-cheat) with a short

- **2026-10-20 18:41 (UTC+1)** - Done: Quiet logging (previous session kept as .prev.log), health checks (incl. a warning if a server dies mid-game), TCP ports configurable in reborn.json, clear error naming the log if ...

- **2026-10-20 18:35 (UTC+1)** - Done: Account identity from the Steam ID (one account per Steam user; first user inherits the existing account), saved per player

- **2026-10-20 18:31 (UTC+1)** - Done: Installer exe (src/Reborn.Setup + src/Reborn.Patcher, no Python/.NET needed by the player): finds the Steam library, _(started 2026-10-20 15:32 (UTC+1))_

- **2026-10-20 15:32 (UTC+1)** - Started: Installer exe (src/Reborn.Setup + src/Reborn.Patcher, no Python/.NET needed by the player): finds the Steam library,

- **2026-10-20 15:32 (UTC+1)** - Done: Self-contained server bundle (bundled .NET runtime, published RIN/PIN, portable Postgres) so nothing else is installed

- **2026-10-20 15:32 (UTC+1)** - Done: Launcher exe (src/Reborn.Launcher) is the file Steam runs (system/bin/FirefallClient.exe --steam, the real client is

- **2026-10-20 15:22 (UTC+1)** - Public repository is live. Local server, launcher, Reborn menu and character screens already run the real game; release date TBA.

  ![The Reborn start menu, and the first walk through Coral Forest on the local server](images/progress/2026-10-20_152238_1.jpg)

  ![The Reborn start menu, and the first walk through Coral Forest on the local server](images/progress/2026-10-20_152238_2.jpg)
