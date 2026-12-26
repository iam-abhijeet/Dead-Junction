# Dead Junction

A 3D co-op zombie wave survival shooter that runs in the browser, on phone and laptop, with soft round clay characters.

The last train never came. Hold an abandoned railway junction at night against endless waves of zombies with up to 3 friends (or bot buddies).

- Play on Claude: https://claude.ai/artifact/EPD8sLqFgie84eYY5v3VWS
- Play on GitHub Pages: https://iam-abhijeet.github.io/Dead-Junction/ (open this link to play and to share the game with friends)

## How it plays
- Zombies climb in through boarded windows. Shoot them; every hit and kill gives you your own coins (hit 10, kill 60, headshot kill 100, knife kill 130).
- Hold Use at a window to nail the planks back (10 coins a plank).
- Spend coins on doors to new areas: Ticket Hall 750, Signal Yard 1000, Engine Shed 1250 (two ways in).
- Wall guns: Buzzsaw SMG 1000, Thunder Pipe shotgun 1200, Ranger rifle 1400, Longshot sniper 1500 (buy again for ammo at half price).
- Magic Crate (950): a random gun, including Rattler, Hand Cannon and the wonder guns Spark Coil, Frost Fan and Boom Tube. It sits in one of two spots (Platform 1 or Engine Shed); when the rubber chicken pops out you get your coins back and the crate moves.
- Drink stalls: Iron Lassi (more health), Quick Chai (fast reload), Nimbu Dash (faster run), Gulab Sharbat (help up faster; alone, gets you up once).
- Drops: Ammo Bag, Double Coins, Big Boom, One Hit, Fix All.
- Waves never stop. Every 5th wave the giant Stationmaster comes.
- Down? A friend holds Use next to you to help you up. Everyone down = game over.

## Online co-op (up to 4)
Press Host game: you get a 4-letter code and an invite link (…?join=CODE). Friends who open the link join straight away, or they press Join game and type the code. No login needed on GitHub Pages: it connects player to player with WebRTC through the free PeerJS service. Some strict mobile or office networks can block player-to-player connections.

## Controls
- Laptop: WASD move, mouse look (click to lock), left click shoot, right click aim, Space jump, Shift sprint, R reload, Q or wheel swap, E hold to use/buy/repair/help up, V kukri knife, G sutli bomb, P or Esc pause. Gamepad works.
- Phone: left thumb moves (push far to sprint), drag the right side to look, hold Fire (drag on it to aim), plus Jump, Reload, Swap, Use, Knife and Bomb buttons.

## Files
One self-contained `index.html` (Three.js and PeerJS load from jsDelivr). `.nojekyll` keeps GitHub Pages from processing it.

## Publishing
GitHub Pages serves this repo from the `main` branch, root folder: Settings → Pages → Source "Deploy from a branch" → `main` / `/ (root)`. The game then lives at https://iam-abhijeet.github.io/Dead-Junction/ and invite links look like https://iam-abhijeet.github.io/Dead-Junction/?join=ABCD.

## Coming next
Movable touch buttons, PlayStation and Xbox controller support, key rebinding, auto reload and four more maps (city, jungle, lava, ice) are being built and tested now; this page will be updated when they pass.
