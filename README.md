# Tower Waiter

**A browser balancing game: carry 16 drinks through a busy restaurant without dropping them.**

[Play it here](https://tower-waiter.netlify.app/). It runs on laptops, phones and tablets, with nothing to install.

![A waiter carrying a tall, leaning tower of drinks through a restaurant](docs/tower-waiter.jpg)

The waiter never stops walking. You choose his speed and his lane, and the tower reacts to both. Speeding up leans it back, braking throws it forward, and the further you get, the harder it is to hold steady. If you bump into a customer you lose cups, and you lose more of them at high speed.

## Controls

| | 1 player | 2 players | Touch |
|---|---|---|---|
| Speed up | → or D | P1: D, P2: → | ▶ |
| Brake, hold to reverse | ← or A | P1: A, P2: ← | ◀ |
| Change lane | ↑ ↓ or W S | P1: W S, P2: ↑ ↓ | ▲ ▼ |
| Mute | M | M | 🔊 |

A tip: if the tower leans back, slow down. If it leans forward, speed up.

## Two players, one tray

![Two waiters holding one tray with a tower of drinks](docs/two-players.jpg)

On the same device, each player controls one waiter. If one walks faster than the other, the tray tilts and the tower goes with it.

## How it works

Everything is in `index.html`, written in plain JavaScript with Canvas and Web Audio. There are no libraries, image files or sound files. The drawings and the cafe music are made by the code.

The tower is 16 linked pendulums standing upside down, one for each cup, updated 120 times a second. Each cup feels gravity, its neighbours, the waiter's acceleration and a little air drag.

## Run it yourself

Download `index.html` and open it in a browser.

## Known limits

- The best score is forgotten when you close the page.
- Two-player mode works on one device only, not online.
- The score text is small on a phone held upright.

I built this with help from AI, and changed the physics several times until bumps and braking felt right.
