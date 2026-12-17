# Splash

A color card game for 2 to 8 friends that you play in the browser, on a phone or a computer. No sign-up and no app: open the page, create a room, and send the invite link.

## How to play with friends

1. Open the game page, type your name and press **Create a room**.
2. Press **Copy invite link** and send it to your friends.
3. They open the link, type a name and press **Join**.
4. When everyone is in, press **Start game**.

The person who creates the room is the host. Their device runs the game for everyone, so the host keeps the page open until the game is done. If someone's page reloads or their connection drops, the game reconnects them by itself.

## Rules

- 108 cards: numbers 0 to 9 in four colors (Coral, Sun, Mint, Ocean), Skip, Reverse, Draw Two, Wild and Wild Draw Four. Everyone starts with 7 cards.
- Match the top card by color or by number or symbol. Wild cards can always be played and let you pick the color.
- Wild Draw Four can only be played when you have no card of the current color.
- If you can't or don't want to play, draw a card. You may play the drawn card right away if it fits, or keep it and pass.
- With 2 players, Reverse works like Skip.
- When you're down to one card, press **Splash!**. If you forget, anyone can press **Catch!** before the next move and you draw 2.
- The first player with no cards wins the round. The draw pile is reshuffled from the played cards when it runs out.

## How it works

The whole game is one `index.html` file. Players connect directly to the host's browser over WebRTC using [PeerJS](https://peerjs.com/) (MIT license, included as `peerjs.min.js`). Each player only receives their own cards.
