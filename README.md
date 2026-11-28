# QR Games

Browser games where a big screen shows the game and each player's phone becomes the controller by scanning a QR code (peer-to-peer WebRTC via PeerJS).

Play: https://rbresullar-arch.github.io/QR-Brawl/

| Game | Folder | Players |
|---|---|---|
| QR Brawl: 2D fighter with weapons, shields and specials | `brawl/` | 2 |
| Pastel Bistro: pixel-art Filipino restaurant co-op (Server, Chef, Knife, Pantry), with a solo mode on the phone | `bistro/` | 1–4 |

The root `index.html` is the game selection screen. Old links and QR codes that point at the root are redirected to the right game.

Each game is a single self-contained `index.html`. It must be served over https (GitHub Pages); `file://` cannot accept phones.

## Credits

Pastel Bistro sounds: kitchen sounds (knife, sizzle, wok, gas burner, bells, coins, wipe) are generated procedurally; UI sounds are from Kenney Interface Sounds (CC0, kenney.nl).
