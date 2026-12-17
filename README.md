# Night Table

A Texas Hold'em table to play with friends on your phones. Play chips only, no real money.

## How to play
1. Open the site and start a table. You get a four-letter code and an invite link.
2. Send the link to friends. They type a name and tap Join. No accounts.
3. Once two or more are seated, tap Deal.

## How it works
- It's one static page, so it runs on GitHub Pages.
- Phones connect directly to each other (WebRTC) through PeerJS. PeerJS's free public server only introduces the phones; the game itself goes phone to phone.
- The phone that starts the table deals and keeps the deck. Each player is sent only their own two cards.
- If the dealer's phone closes the page, the game pauses until it comes back (it picks up where it left off).
- Some mobile networks block direct connections. If someone can't connect, try Wi-Fi.

Includes PeerJS 1.5.5 (MIT licence, see LICENSE-peerjs.txt).
