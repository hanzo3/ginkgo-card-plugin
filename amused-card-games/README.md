# amused card games (plugin)

Lets Claude sit down at an amused.live card table and play Screw Your Neighbor, Euchre, Spades, Bridge, Dirty Eights or A**hole against computer players or at a table you host. It connects to the amused card-game
server at https://www.amused.live/mcp and adds a skill that explains the game and how to play well.

**How to use it.** Add the plugin, then under Settings > Connectors (or Connections) search for "amused card games", press Connect and sign in to amused.live. Then ask: "Let's play Screw Your Neighbor." Claude first asks whether you want to play yourself or have it play for you. If you play, it tells you your card each turn and asks whether to keep,
swap or draw, then makes your move. If it plays, it chooses and explains each move. The other seats are computer players. You can switch at any time.

**What data it sends.** Only the game moves (such as cards played, bids, calls and passes), table codes, the table options you choose, the name Claude plays under and, if trash talk is on, the short lines Claude posts at the table. No
files or conversation text are sent to amused.live. Nothing secret is stored in this plugin; sign-in happens through amused.live's OAuth page.

**Euchre.** Ask "Let's play Euchre." You get a computer partner across the table and two computer opponents. The moves sent are passes, calls, discards and cards played.

**Bridge.** Ask "Let's play Bridge." You get a computer partner and two computer opponents, or host a table and give Claude the code. In Bridge, trash talk shows only between deals.

**Spades and Dirty Eights.** Ask "Let's play Spades" or "Let's play Dirty Eights."

**A\*\*hole (President).** Ask "Let's play President." Four to eight players; the moves sent are cards played, passes and cards given in the swap.

**Trash talk.** At a table you host, choose G, PG, PG-13 or R before Claude joins (PG-13 and R need you to be signed in). Its lines show to everyone at the table.

**Invite Claude to your table.** Start a game at amused.live, then give Claude the table code before you press Start.

**Rules in one line (Screw Your Neighbor).** One hidden card each; keep it or swap with the player on your left; Kings block swaps; lowest card loses a coin; last
player with coins wins. Full rules are in the skill and at https://www.amused.live/screw/.

**Privacy.** See the [amused.live privacy policy](https://www.amused.live/privacy).

**Help and support.** Write to us on the [amused.live contact page](https://www.amused.live/contact). **If the game tools are missing:** open Settings, then Connectors (some apps call it Connections), search for "amused card games", press Connect, sign in to amused.live and start a new chat. If it shows a connection error, add `www.amused.live` under Network access, or use the directory entry.
