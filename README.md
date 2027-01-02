# Japan Trip Games

Small 3D games set in Japan, for phones and computers.

**Play:** https://rajieluo.github.io/japan-trip-games/

## Rush Hour Runner

ラッシュアワーランナー

Every train in Tokyo is packed, so run the tracks to your station instead. A 3D runner for phones and computers, set on the Tokyo subway, nine JR lines including the Yamanote, Chuo and Keihin-Tohoku, the Yurikamome and Rinkai lines to Odaiba, and the lines to Haneda and Narita airports.

| | Touch | Keyboard |
|---|---|---|
| Switch track | Swipe left or right | ← → or A D |
| Jump | Swipe up | ↑, W or Space |
| Roll | Swipe down | ↓ or S |
| Pause | Pause button | P or Esc |

## Fry Night

You run the kitchen of a Tokyo izakaya: coat, chop and fry orders, pour beer, wash plates and serve the counter before guests walk out. Six nights, plus an endless one.

| | Touch | Keyboard |
|---|---|---|
| Move | Tap the floor | Arrow keys or WASD |
| Use a station | Tap it, and the cook walks there | Space |
| Pause | Pause button | P |

**Play together:** up to four cooks, each on their own phone or computer. One opens a shop, and the others scan its QR code, open its link or type its four-letter code. Nobody needs an account. Two cooks can also share one keyboard: WASD and Space for one, arrow keys and Enter for the other.

The devices talk directly to each other (WebRTC). [PeerJS](https://peerjs.com/)'s free public server only introduces them, and relays the traffic when a network blocks direct connections. The host's device runs the kitchen, so its screen has to stay on.

## How it's laid out

- `index.html` is the page that lists the games, with their pictures in `covers/`.
- Each game is one file in its own folder: `rush-hour-runner/index.html` and `fry-night/index.html`.
- To add a game, give it a folder and add one `<li>` to the list in `index.html`.

There is no build step. Open any page in a browser while online: the games load [three.js](https://threejs.org/) from jsDelivr and fonts from Google Fonts.
