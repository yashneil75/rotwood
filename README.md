# Rotwood

A voxel-style first-person zombie shooter set in a foggy, haunted pine forest. Everything is in one HTML file (`index.html`), built with three.js.

## Play

Open `index.html` in Chrome, Firefox, Safari or Edge (needs an internet connection the first time to load three.js and fonts). If GitHub Pages is enabled for this repo, it also plays straight from the Pages URL.

## Controls

**Desktop**

| Key | Action |
|---|---|
| W A S D | Move |
| Mouse | Look, click or hold to shoot |
| Shift | Sprint |
| Space | Jump |
| R | Reload |
| Q / 1 / 2 | Switch between rifle and shotgun |
| F | Flashlight |
| Esc | Pause |

**Phones and tablets** (detected automatically): left thumb moves, right thumb looks, and the gun fires on its own when the crosshair is on a zombie. On-screen buttons handle fire, reload, weapon switch, jump, flashlight and pause.

## Multiplayer (up to 4)

1. Enter a name and press **Host a party**. You get a 5-character join code and an invite link.
2. Friends open the game, type the code and press **Join** (or just open the invite link).
3. The host presses **Start the night**. Friends can also join a game that's already running.

Zombies hunt whoever is closest, waves and boss health scale with the party size, and teammates show up as colored survivors with name tags. If you go down, you watch from above and get back up when the party clears the wave. The game ends when everyone is down.

It's peer-to-peer, with no game server to run. The host's browser runs the zombies and the other players connect straight to it, using the free PeerJS service only to find each other. A few things follow from that:

- Some strict networks (school or office Wi-Fi, some mobile carriers) block direct connections, so a player there may not be able to join.
- If the host closes the tab, the party ends. The host should keep the game tab in the foreground, because browsers slow down background tabs.

## Weapons

- **Rifle**: 24 rounds, automatic, accurate at range.
- **Shotgun**: 6 shells, 9 pellets per blast, pump action, reloads one shell at a time. Brutal up close.

## Bosses

A boss rises every third wave; from wave 12, two at once.

- **The Brute** (wave 3): charges from range and slams the ground up close.
- **The Spitter** (wave 6): keeps its distance and lobs arcing acid globs, sometimes three at a time.
- **The Widow** (wave 9): screams to raise new zombies around her.

Headshots do extra damage. Clearing a wave restores 25 health and killing a boss restores 20.

<!-- Deploy check: verify the Vercel Git integration auto-deploys on push. -->
