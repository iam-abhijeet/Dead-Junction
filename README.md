# Dead Junction

A 3D co-op zombie wave survival shooter that runs in the browser on phone, tablet and PC, with soft round clay characters. Play alone with up to 5 bot buddies, or host a game for up to 5 friends (6 players).

## Play

| Where | Link | Online co-op |
|---|---|---|
| GitHub Pages | https://iam-abhijeet.github.io/Dead-Junction/ | Works for anyone with the link, no login (PeerJS / WebRTC) |
| Claude | https://claude.ai/artifact/EPD8sLqFgie84eYY5v3VWS | Works for signed-in Claude users through the Claude room |

Invite links look like `https://iam-abhijeet.github.io/Dead-Junction/?join=ABCD`: whoever opens one joins that game straight away. A GitHub Pages player and a claude.ai player can't be in the same game, because the two links use different connections.

## Maps

There are 11 maps: 5 looks, each with 2 layouts, plus the Neon Tower. Since v6 every map is about half as big again: each one has a new East Street with the East Block, a three floor building you can go into (see below). Pick one on the solo screen, or in the lobby when you host (friends get the host's map). The game remembers your last map.

### The looks

| Look | Feel |
|---|---|
| Dead Junction | The original night railway station, now in light rain (v7) |
| Neon Bazaar | Neon signs, rain, a ferris wheel on the skyline |
| Vine Temple | Jungle stone, mud pools that slow you down, fireflies |
| Ember Forge | Lava pools that burn you, embers in the air |
| Frostbite Depot | Falling snow, flake by flake, and a slippery ice patch |

### Station layout (5 maps: Dead Junction, Neon Bazaar, Vine Temple, Ember Forge, Frostbite Depot)

| Area | Opens with |
|---|---|
| Start platform | Open from the start |
| 3 station rooms (for example Ticket Hall, Signal Yard, Engine Shed) | Barricaded doors, coins to clear |
| **Old Quarter** (new in v4) | A 1500-coin door in the west wall of the first room (the Ticket Hall on Dead Junction) |

The Old Quarter is an abandoned street with an **old hotel you can go into and up**: stairs inside, an upper floor with a gun rack and a drink stall, look-out windows, and zombies that climb the outside wall to the upstairs window or come up the stairs after you. Next to it is a **single-storey godown** with crates for cover and a drink stall. Old cars stand around as cover.

### Abandoned City layout (5 maps: Ghost Town, Neon Downtown, Jungle City, Ash City, Frozen City)

| Area | Opens with |
|---|---|
| Main Street (start) | Open from the start |
| Fountain Plaza | 750 coins |
| Old Hotel and its yard (2 floors, stairs, upstairs window) | 1000 coins |
| Old Godown (single storey, crates) | 1250 coins |
| Garage (Turbo Kiln is here) | 1250 coins |

Wrecked cars all over the street work as cover, like crate stacks. The tall coloured blocks around the edge, with balconies, awnings and water tanks, are for the view only.

### Neon Tower (new in v5)

One tall abandoned building in an old square, in the neon look.

| Area | Opens with |
|---|---|
| Old Square (start, outside) | Open from the start |
| Tower Lobby (ground floor) | Open from the start |
| First Floor | 750-coin door at the foot of the first stairs |
| Second Floor | 1000-coin door at the foot of the second stairs |
| Rooftop | 1250-coin door at the foot of the third stairs |

Every floor has windows you can jump out of. Zombies climb the outside walls to some first and second floor windows, and follow you up the stairs all the way to the roof. Cars in the square, a fountain and a reception counter give cover.

### East Street and the East Block (new in v6, on every map)

Every map grows east. A 1750-coin barricade in the old east wall (in the Signal Yard on the station maps, at the east end of Main Street on the city maps, on the east side of the Old Square on the Neon Tower) opens the **East Street**: a 42 m wide street with wrecked cars for cover, lamps, and broken shop fronts zombies climb through. In the middle stands the **East Block**:

| Area | Opens with |
|---|---|
| East Street and the East Block lobby | 1750-coin barricade in the old east wall |
| East Block 1st floor | 1000-coin door at the foot of the first stairs |
| East Block 2nd floor | 1250-coin door at the foot of the second stairs |
| East Block roof | 1500-coin door at the foot of the third stairs |

Inside: a Ranger rifle rack in the lobby, a Nimbu Dash stall on the 1st floor, a Longshot rack on the 2nd floor. Every floor has windows to jump out of and drainpipes to climb back in; zombies climb the outside walls to some upstairs windows.

### Buildings and floors

- Walk up and down the stairs smoothly; no jumping needed.
- Floors and roofs stop bullets, blasts and zombie swipes between levels.
- Zombies follow you upstairs by the stairs, and some climb the wall to the upstairs window.
- Upstairs you can't use the Magic Crate or the Turbo Kiln; go down for those. Doors at the foot of a stair can be bought on that floor.
- **Jump through building windows** (new in v5): windows without planks are building windows. Face one and press Jump to climb out; from upstairs you drop to the ground with no damage. Jump at the drainpipe next to an upstairs window to climb back in, or through a ground floor window. Zombies can't use these windows. You can only climb into a floor once its door is open.

## Survivors

New in v7: six new clay survivors with their own faces, hair, beards, glasses and clothes. Abhi is the first one and the default. Roles and perks are the same as before.

| Survivor | Role | Perk |
|---|---|---|
| Abhi | The Fixer | Nails planks twice as fast, +50% coins for repairs |
| Rahul | The Scout | Runs 12% faster, jumps higher |
| Shubham | The Big Guy | 40% more health, kukri hits twice as hard |
| Navin | The Gunner | Reloads 30% faster, 25% more spare ammo |
| Vinay | The Medic | Helps friends up twice as fast, heals sooner after a hit |
| Ashu | The Blaster | Carries 2 more sutli bombs, and they hit 50% harder |

## Zombie types

| Zombie | From wave | What it does |
|---|---|---|
| Walker, Runner | 1 | The usual; more of them run in later waves |
| Brute | later waves | Big and slow, hits hard |
| **Blaze** (orange, flames) | 4 | Its hit sets you on fire for 2 seconds. When it dies it bursts (hurts survivors within 2.5 m) and leaves a fire patch for 4.5 seconds |
| **Toxic** (green, acid drips) | 5 | Its hit splashes acid that eats at you for 3 seconds. When it dies it leaves an acid puddle for 6.5 seconds |
| **Volt** (blue, sparks) | 7 | Fast; its hit gives an extra shock. When it dies it shocks survivors within 3 m and stuns every zombie within 3.5 m for 1.5 seconds |
| The Stationmaster (boss) | every 5th wave | Big health bar, worth 500 coins |

Step out of fire and acid quickly; bots do it too.

## Opening film (new in v8.3)

Every time you press Play, a 23-second film runs on the map you picked: "MVP Zone presents", the name of the game, then the six friends running from the zombies and shouting at each other in Hindi. The match starts when the last line ends.

- **Skip** shows after 3 seconds (Enter, Space, Esc or any controller button work too).
- **Voices Off** plays the film with subtitles only.
- **Online:** nobody loses time. The first wave waits until every friend has finished or skipped the film, at most 32 seconds. A friend who joins a running game goes straight in.
- **The lines have swear words (gaali).**
- **Voices:** made with AI, not recordings of the real friends. Models: Supertonic 3 (OpenRAIL-M) and Kokoro v1.0 (Apache 2.0).
- **Letters:** MgOpen Moderna Bold, Copyright (c) 2004 MAGENTA Ltd., MgOpen licence.

## Voices (new Hindi lines in v8.4)

The six friends talk in Hindi, each in a voice of their own: 126 recorded lines, 21 moments for each friend. **They have swear words (gaali).**

- **Moments:** a wave starts, a wave is cleared, reload, three kills in a row, headshot, low health, going down, a friend going down, helping somebody up, getting helped up, out of ammo, Magic Crate, a door opens, Turbo Kiln, a drink, jumping out of a window, sutli bomb, the boss, on fire, acid, and game over.
- One line at a time. The same friend does not repeat a line soon, and friends far away are quieter or silent. The mouth of whoever talks moves.
- **Voices On/Off:** on the title screen and in the pause menu.
- The voices are made with AI, they are not recordings of the real friends. Models: Supertonic 3 (OpenRAIL-M) and Kokoro v1.0 (Apache 2.0).
- The lines are in `voices.bin` (1.9 MB), which loads after the title screen is up. If it can't load, the game plays on without them.

## First person (new in v6)

**View: Third person / First person** on the title screen and in the pause menu (C on a keyboard switches it during play). In first person the camera sits at your survivor's eyes, your own body is hidden and you see your gun and hands in front; aiming zooms in. When you go down the camera moves out so you can see who comes to help.

## How it plays

- Zombies climb in through boarded windows. Every hit and kill gives you your own coins: hit 10, kill 60, headshot kill 100, knife kill 130.
- Hold Use at a window to nail the planks back (10 coins a plank).
- Doors to new rooms: 750, 1000 and 1250 (the last room has two ways in).
- Wall guns: Buzzsaw SMG 1000, Thunder Pipe shotgun 1200, Ranger rifle 1400, Longshot sniper 1500. Buying again refills ammo for half price.
- Magic Crate (950): a random gun, including Rattler, Hand Cannon and the wonder guns Spark Coil, Frost Fan and Boom Tube. It sits in one of two spots; when the rubber chicken pops out you get your coins back and the crate moves to the other spot.
- Drink stalls: Iron Lassi (more health), Quick Chai (fast reload), Nimbu Dash (faster run), Gulab Sharbat (help up faster; alone it gets you up once).
- Drops: Ammo Bag, Double Coins, Big Boom, One Hit, Fix All.
- **Turbo Kiln (5000):** a round clay kiln in the last room (the Engine Shed spot on every map). Stand at it with the gun you want and hold Use: the gun is baked into a stronger one with a new name, about 2.6x damage (1.7x for the wonder guns), a 50% bigger magazine and spare ammo, a little faster fire, one more zombie per bullet, violet shots and a glowing look. Ammo for an upgraded wall gun costs 2500.

  | Gun | Upgraded |
  |---|---|
  | Pocket Pop | Popstorm |
  | Buzzsaw | Buzzkill |
  | Thunder Pipe | Storm Pipe |
  | Ranger | Star Ranger |
  | Longshot | Moonshot |
  | Rattler | Rattle King |
  | Hand Cannon | Hand Howitzer |
  | Spark Coil | Storm Coil |
  | Frost Fan | Blizzard Fan |
  | Boom Tube | Doom Tube |

- Guns reload by themselves when the magazine runs empty (you can still reload early).
- Waves never stop. Every 5th wave the giant Stationmaster comes.
- Down? You sit on the ground and wave for help. A friend holds Use next to you to help you up. Everyone down means game over.

## Controls

All controls can be changed in **Controls** (on the title screen and in the pause menu). Settings are saved on the device.

| Action | Keyboard and mouse | Xbox | PlayStation | Touch |
|---|---|---|---|---|
| Move | W A S D | Left stick | Left stick | Left thumb (push far to sprint) |
| Look | Mouse (click to lock) | Right stick | Right stick | Drag the right side, or drag on Fire |
| Shoot | Left click | RT | R2 | Fire |
| Aim | Right click | LT | L2 | — |
| Jump | Space | A | ✕ | Jump |
| Sprint | Shift | L stick click | L3 | Push the stick far |
| Reload | R | D-pad up, or tap X | D-pad up, or tap □ | Reload |
| Use, buy, fix, help up | E (hold) | X (hold) | □ (hold) | Use |
| Swap gun | Q or mouse wheel | Y | △ | Swap |
| Knife | V | B | ○ | Knife |
| Sutli bomb | G | RB | R1 | Bomb |
| Pause | P or Esc | Menu | Options | II |
| First or third person | C | (pause menu) | (pause menu) | (pause menu) |

- **Touch screen:** press Move buttons, drag every button where you want it, then Done. Sideways and upright each keep their own layout. You can also change button size, how see-through they are, look speed, and whether the move stick follows your thumb or stays in one place.
- **Keyboard and mouse:** click an action, then press the key or mouse button you want. Taking a key that is already in use swaps the two. Mouse speed and flip up/down are there too.
- **Controller:** PlayStation (DualShock 4, DualSense) and Xbox controllers are found by themselves, over USB or Bluetooth; press any button once. Hints use your controller's button names. Change any button, stick speed, flip up/down and vibration. The D-pad (or left stick) and ✕ / A move round the menus, ○ / B goes back.

## Online co-op (up to 6)

Press **Host game** to get a 4-letter code, the map picker and an invite link. Friends open the link, or press Join game and type the code. Up to 5 friends can join; bot buddies fill a team up to 4 and step aside when friends join.

- **Ping:** the lobby and the player list on the right of the screen show each friend's ping in milliseconds (green under 90, yellow under 180, red above). Since v8.6 this is the internet line only. Before that, slow frames on either device were counted in, so a good line could show 400 ms or more.
- **Smooth play:** friends and zombies are drawn a fraction of a second behind the newest update and glide between updates on a steady clock, with a short guess ahead when a packet is late. Out-of-order packets are ignored. In a test over an uneven connection, frame-to-frame jerks dropped from 27% to under 4%.
- **FPS counter:** turn it on in the title screen or pause menu; online it also shows three numbers: **net** (the internet line), **game** (the full time until your action comes back, with both devices' frames in it) and **host** (the host's fps). If the host's device is too slow, the game says so.
- **Lighter network (v8.6):** the running match travels on a quick WebRTC channel where a lost packet does not hold up the next one. A sure channel carries the lobby and one full copy a second. If the line is full, old pictures are skipped instead of queued.
- **Connections:** on GitHub Pages players connect to each other with WebRTC through the free PeerJS service; some strict mobile or office networks block these connections. The host's game is the one that counts: zombies, coins and doors are run on the host's device, so the host should be the player with the best phone and connection.

## Full screen

- On Android, iPad and PC, the game goes full screen when you tap Start, and there is a Full screen button on the title screen and in the pause menu.
- Safari on iPhone does not let any web page hide its own bar. For true full screen there: tap Share, then **Add to Home Screen**, and open Dead Junction from your Home Screen. It then opens with no bars, sideways or upright.
- Turning the phone refits the game to the new screen size straight away.

## Graphics (v7 and v8)

Everything is drawn in code: no downloaded pictures or models except the six small portraits on the pick screen, which are inside `index.html`.

- **Shapes and surfaces:** smooth high-detail models, brick, wood, tile and asphalt surfaces with bumps, wear and potholes, and materials that react to light like painted metal, chrome, rubber and glass
- **Light:** a high dynamic range night sky for each look, soft shadows, darker corners where things touch, glowing neon, windows and tail lights, and headlight beams in light fog
- **Wet ground:** neon, walls and cars are mirrored in puddles and wet tiles
- **Weather and smoke:** single raindrops that land and splash, snowflakes, smoking tyre stacks, exhaust and torch smoke. Rooms stay dry
- **Instancing:** cars, lamps, trees, benches and zombies are each drawn many times from one copy
- **Motion blur (new in v8):** the street smears while you sprint, fall or whip the camera round. Players, zombies and guns stay sharp. Turn it on or off with the Blur switch on the title screen and in the pause menu
- **Color grade (new in v8):** a film-style final pass with its own colours for each look, soft blacks, gentle highlights and fine grain

v8.1 removes the coloured circles under players and bots, and fixes small black specks on wet road and ice.

No ray tracing is used.

## Performance

Quality is Auto by default. New in v8.5: Auto measures the frame rate and goes to a fitting step in about a second. It used to need 10 seconds or more. If the game then runs smoothly for a while, Auto carefully tries one step better. The step that worked is remembered on your device. A phone in Low Power Mode is held at 30 fps by the phone itself; Auto notices that and keeps the good look.

On phones Auto starts at Medium with a slightly smaller picture and lighter people and zombies in the distance, so the phone stays smooth and cool. High can still be picked by hand.

Also new in v8.5: Low is lighter, things hidden behind other things are not painted, the mirror and shadow drawings take turns so frames are even, and all shaders are built before the match, so nothing stops in the middle of a fight. The first loading takes a little longer for that.

Pick High, Medium or Low yourself on the title screen or in the pause menu. The FPS counter also shows the quality, the picture size and the name of your graphics chip. If a browser runs without the graphics card, the game says so.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole game in one file. Three.js 0.170 and PeerJS load from jsDelivr. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. |
| `voices.bin` | The 126 Hindi lines, small mp3s one after the other. |
| `README.md` | This page. |

## Publishing

GitHub Pages serves this repo from the `main` branch, root folder: Settings → Pages → Source "Deploy from a branch" → `main` / `/ (root)`. The game lives at https://iam-abhijeet.github.io/Dead-Junction/.

## Tested

Each version goes through a team pass (v4 added a stairs and floors test and a check that every spot on every map can be reached; v6 ran the whole pass 5 full rounds of 21 test suites, see REPORT.md in the project, and adds voice, first person and zombie type tests; v7 and v8 add checks for the new graphics on every map) before it is published: storyboard, design, build, tester (laptop and phone), 20 full bot matches across the maps including 4-player and 6-player host/join, a benchmark, a graphics check, a review and a final approval.
