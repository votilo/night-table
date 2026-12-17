# Night Table

A Texas Hold'em table to play with friends on your phones. Play chips only, no real money.

## How to play
1. Open the site and start a table. You get a four-letter code and an invite link.
2. Send the link to friends. They type a name and tap Join. No accounts.
3. Once two or more are seated, tap Deal.

## How it works
- It's one static page, so it runs on GitHub Pages.
- Phones never connect to each other directly. Every message goes through free public MQTT brokers (broker.emqx.io and broker.hivemq.com, both at once) over secure WebSockets, so it works on mobile data and behind any router.
- Each player's link to the dealer is end-to-end encrypted (ECDH P-256 + AES-GCM), so the brokers can't read anyone's cards. The invite link carries the dealer's key fingerprint, so nobody else can pose as the dealer.
- The phone that starts the table deals and keeps the deck. Each player is sent only their own two cards.
- One other connected phone keeps an encrypted backup of the table. If the dealer's phone goes quiet for about 15 seconds (for example, it switched to another app), the backup phone takes over dealing with the same table, and the old dealer rejoins as a player.

Fonts: Inter, Big Shoulders Display and DM Serif Display, self-hosted from Fontsource under the SIL Open Font License 1.1.
