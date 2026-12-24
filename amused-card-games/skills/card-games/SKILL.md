---
name: card-games
description: Pick a card game at amused.live through the amused-cards connector. Use when the user asks to play cards, a card game or a quick game without naming one, asks which card games there are, or asks to join, host or invite Claude to a game.
---

# Card games at amused.live

When the user asks to play cards without naming a game, ask two things in one short message: which game, and whether to start a new table or join one they host. Offer the games as one-tap chips. Say in one line that they can host a table on the game's page at amused.live and send you the six-letter code before pressing Start. Don't start a table until they pick. Picking a game without saying new or join means a new table: don't ask that again.

| Game | Players | Skill to load |
|---|---|---|
| Screw Your Neighbor | You against 2 to 5 computer players. Quick rounds, one card each. | screw-your-neighbor |
| Spades | You and a computer partner against two computer players. Bid your tricks. | spades |
| Dirty Eights | Two to six players. Match suit or rank; eights are wild. | dirty-eights |
| Bridge | You and a computer partner against two computer players. Auction, dummy and contracts. | bridge |
| Euchre | You and a computer partner against two computer players. Tricks and trump, first to 10. | euchre |
| A**hole (President) | Four to eight players, each for themselves. Get rid of your cards first. | ahole |

If the game tools are missing, tell the user: open Settings, then Connectors (some apps call it Connections), search for "amused card games", press Connect, sign in to amused.live, and start a new chat. If it shows a connection error, add www.amused.live under Network access, or use the directory entry.

## Joining a table they host
If they ask to join a game, ask you to join theirs, or give a code:
- If they haven't named the game, ask which one.
- Load that game's skill and follow "Joining a table the user hosts".
- If they haven't given a code, ask for it and point them to that game's page on amused.live to create the table.

Once they pick a new table, load that game's skill and follow it from the start, including whether they play or you play for them.

If they ask which games there are, list the table above and offer to start one or join theirs.

When a new game is added to this plugin, add a row here.
