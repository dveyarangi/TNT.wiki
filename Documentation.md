###

# Multiplayer

## Protocol description


* When game client connects to game server it introduces himself by his unique ID:
(in the future this will be replaced with more secure handshake)

| Variable       | Len           | Description                           |
| ---------------|:--------------:|---------------------------------------|
| player id      |      16         | player's unique id, known to server  |

* When player wants a game with random opponents,  it declares to the server.
At this stage, game client should enter some waiting state, with "cancel" button for player

| Variable       | Len           | Description                           |
| ---------------|:--------------:|---------------------------------------|
| message        |      4         | GAME (0x47414d45)                       |
| game type      |      2         | just 0x01 for now                      |
| character id   |      16        | id of the character the player chose to use |

* If player decides to leave game during the game waiting stage:

| Variable       | Len           | Description                           |
| ------------|:--------------:|---------------------------------------|
| message     |      4         | QUIT(0x51554954 )                     |

* Now server will look for opponents, when game is ready it will dispatch following
to all participating clients. This message will repeat for every player

| Variable       | Len           | Description                           |
| ---------------|:--------------:|---------------------------------------|
| message        |      4         | GAME (0x47414d45)                                |
| player id      |      16        | player's unique id, known to server  |
| character id   |      16        | id of the character the player chose to use |
| pid            |      1         | short generated player id for faster in-game messages |
| track number   |      1         | player's racing track number          |

* When all players are connected and waiting, server sends game start signal:

| Variable       | Len           | Description                           |
| ------------|:--------------:|---------------------------------------|
| message     |      4         | GOGO (0x474f474f)                     |

* When game client receives the start signal, it responds the same:

| Variable       | Len           | Description                           |
 ------------|:--------------:|---------------------------------------|
| message     |      4         | GOGO (0x474f474f)                     |

* When all clients responded server sends start once again.
When client receives this it should start the game calculations.

| Variable       | Len           | Description                           |
| -----------|:--------------:|---------------------------------------|
| message    |      4         | GOGO (0x474f474f)                     |

* Following packet is periodically sent by server to synchronize client state;
Client will receive state updates for all participating players. Special action number will
mark game end, to simplify message parsing.

| Variable       | Len           | Description                           |
| -----------|:--------------:|---------------------------------------|
| pid        |      1         | player this packet addresses          |
| state time |      4         | time of the character this state      |
| x position |      4         |                                       |
| y position |      4         |                                       |
| action     |      1         | * 1 - jump                            |
|            |                | * 2 - accelerate                      |
|            |                | * 255 - game over                     |

* Following packet is sent by client when player performs an action. Special action id will be
sent if the player decided to leave game in the middle.

| Variable       | Len           | Description                           |
| ------------|:--------------:|---------------------------------------|
| action time |      4         | time of the character action          |
| action      |      1         | * 1 - jump                            |
|             |                | * 2 - accelerate                      |
|             |                | * 255 - player quit                   |


* Following packet sent by server to inform client of match result; It repeats according to number of players:

| Variable       | Len           | Description                           |
| -----------|:--------------:|---------------------------------------|
| pid        |      1         | player this packet addresses          |
| time       |      4         | game time the player finished         |
| position   |      1         | player finishing place                |




## Links
* [[Some theory|http://www.gabrielgambetta.com/fpm1.html]]
* [[Netty framework|http://netty.io/wiki/user-guide-for-4.x.html]]
* [[Netty multiplayer|http://nerdronix.blogspot.co.il/2013/06/creating-multiplayer-game-using-html-5.html]]
* [[Flash multiplayer|https://playerio.com/documentation/tutorials/building-flash-multiplayer-games-tutorial/]]