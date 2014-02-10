###

# Multiplayer

## Protocol description


1) When game client connects to game server it introduces himself by his unique ID:
(in the future this will be replaced with more secure handshake)

| Variable       | Size | Description                           |
| ---------------|:--------------:|---------------------------------------|
| player id      |      16         | player's unique id, known to server  |

2) When player wants a game with random opponents,  it declares to the server.
At this stage, game client should enter some waiting state, with "cancel" button for player

| Variable       | Size | Description                           |
| ---------------|:--------------:|---------------------------------------|
| message        |      4         | GAME (0x47414d45)                       |
| game type      |      2         | just 0x01 for now                      |
| character id   |      16        | id of the character the player chose to use |

3) If player decides to leave game during the game waiting stage:

| Variable       | Size | Description                           |
| ------------|:--------------:|---------------------------------------|
| message     |      4         | QUIT(0x51554954 )                     |


4) Now server will look for opponents, when game is ready it will dispatch following
to all participating clients. This message will repeat for every player

| Variable       | Size | Description                           |
| ---------------|:--------------:|---------------------------------------|
| message        |      4         | GAME (0x47414d45)                                |
| player id      |      16        | player's unique id, known to server  |
| character id   |      16        | id of the character the player chose to use |
| pid            |      1         | short generated player id for faster in-game messages |
| track number   |      1         | player's racing track number          |

5) When all players are connected and waiting, server sends game start signal:

| Variable       | Size | Description                           |
| ------------|:--------------:|---------------------------------------|
| message     |      4         | GOGO (0x474f474f)                     |

6) When game client receives the start signal, it responds the same:

| Variable       | Size | Description                           |
 ------------|:--------------:|---------------------------------------|
| message     |      4         | GOGO (0x474f474f)                     |

7) When all clients responded server sends start once again.
When client receives this it should start the game calculations.

| Variable       | Size | Description                           |
| -----------|:--------------:|---------------------------------------|
| message    |      4         | GOGO (0x474f474f)                     |

8) Following packet is periodically sent by server to synchronize client state;
Client will receive state updates for all participating players. Special action number will
mark game end, to simplify message parsing.

| Variable       | Size | Description                           |
| -----------|:--------------:|---------------------------------------|
| pid        |      1         | player this packet addresses          |
| state time |      4         | time of the character this state      |
| x position |      4         |                                       |
| y position |      4         |                                       |
| action     |      1         | * 1 - jump                            |
|            |                | * 2 - accelerate                      |
|            |                | * 255 - game over                     |

9) Following packet is sent by client when player performs an action. Special action id will be
sent if the player decided to leave game in the middle.

| Variable       | Size | Description                           |
| ------------|:--------------:|---------------------------------------|
| action time |      4         | time of the character action          |
| action      |      1         | * 1 - jump                            |
|             |                | * 2 - accelerate                      |
|             |                | * 255 - player quit                   |

10) Following packet sent by server to inform client of match result; It repeats according to number of players:

| Variable       | Size | Description                           |
| -----------|:--------------:|---------------------------------------|
| message    |      4         | STOP (0x53544f50)                     |
| pid        |      1         | player this packet addresses          |
| time       |      4         | game time the player finished         |
| position   |      1         | player finishing place                |

11) If the client quit or disconnected from game in progress, it may reenter the game by
sending 

| Variable       | Size | Description                           |
 ------------|:--------------:|---------------------------------------|
| message     |      4         | HELP (0x48454c50 )                     |

* Server will respond by resending game messages 4,5 and 8, after which the client may start the calculations. If the game is already over, message 10 will be sent.




## Links
* [[Some theory|http://www.gabrielgambetta.com/fpm1.html]]
* [[Netty framework|http://netty.io/wiki/user-guide-for-4.x.html]]
* [[Netty multiplayer|http://nerdronix.blogspot.co.il/2013/06/creating-multiplayer-game-using-html-5.html]]
* [[Flash multiplayer|https://playerio.com/documentation/tutorials/building-flash-multiplayer-games-tutorial/]]