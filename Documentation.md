###

# Multiplayer

## Protocol description


1) When game client connects to game server it introduces himself by his unique ID:
(in the future this will be replaced with more secure handshake)

```json
{
    "playerId" : "<player's unique id, known to server>"
}
```

2) The server responds with one of the following auth results (JSON format):
   - "0" - OK
   - "1" - FAILED_UNKNOWN_PLAYER
   - "2" - FAILED_INVALID_CREDENTIALS
   - "255" - FAILED_SERVER_ERROR


3) When player wants a game with random opponents,  it declares to the server.
At this stage, game client should enter some waiting state, with "cancel" button for player

```json
{
    "@type" : "tnt.protocol.GameRequest",
    "gameType" : "<game type, just 1 for now>",
    "characterId" : "<id of the character the player chose to use>"
}
```

4) If player decides to leave game during the game waiting stage:

```json
{
    "@type" : "tnt.protocol.Quit"
}
```

5) Now server will look for opponents, when game is ready it will dispatch following
to all participating clients. This message will repeat for every player

```json
{
    "@type"       : "tnt.protocol.GameFound",
    "gameType"    : "<game type, just 1 for now>",
    "playerId"    : "<player's unique id, known to server>",
    "characterId" : "<id of the character the player chose to use>",
    "pid"         : "<short generated player id for faster in-game messages>",
    "gameData"    : { 
        "trackNumber" : "1"
    }
}
```

6) When all players are connected and waiting, server sends game start signal:

| Variable       | Size | Description                           |
| ------------|:--------------:|---------------------------------------|
| message     |      4         | GOGO (0x474f474f)                     |

7) When game client receives the start signal, it responds the same:

| Variable       | Size | Description                           |
 ------------|:--------------:|---------------------------------------|
| message     |      4         | GOGO (0x474f474f)                     |

8) When all clients responded server sends start once again.
When client receives this it should start the game calculations.

| Variable       | Size | Description                           |
| -----------|:--------------:|---------------------------------------|
| message    |      4         | GOGO (0x474f474f)                     |

9) Following packet is periodically sent by server to synchronize client state;
Client will receive state updates for all participating players. Special action number will
mark game end, to simplify message parsing.

| Variable       | Size | Description                           |
| -----------|:--------------:|---------------------------------------|
| pid        |      1         | player this packet addresses          |
| state time |      4         | time of the character this state      |
| position   |      4         | position of the character on the route|                                                     
| action     |      1         | * 1 - jump                            |
|            |                | * 2 - accelerate                      |
|            |                | * 255 - game over                     |

10) Following packet is sent by client when player performs an action. Special action id will be
sent if the player decided to leave game in the middle.

| Variable       | Size | Description                           |
| ------------|:--------------:|---------------------------------------|
| action time |      4         | time of the character action          |
| action      |      1         | * 1 - jump                            |
|             |                | * 2 - accelerate                      |
|             |                | * 255 - player quit                   |

11) Following packet sent by server to inform client of match result; It repeats according to number of players:

```json
{
    "@type" : "tnt.protocol.Quit",
    "pid"   : "<layer this packet addresses>",
    "time"  : "<game time the player finished>",
    "position : "<player finishing rank>"
}
```

12) If the client quit or disconnected from game in progress, it may reenter the game by
sending 
```json
{
    "@type" : "tnt.protocol.Help",
}
```
* Server will respond by resending game messages 5,6 and 9, after which the client may start the calculations. If the game is already over, message 11 will be sent.




## Links
* [[Some theory|http://www.gabrielgambetta.com/fpm1.html]]
* [[Netty framework|http://netty.io/wiki/user-guide-for-4.x.html]]
* [[Netty multiplayer|http://nerdronix.blogspot.co.il/2013/06/creating-multiplayer-game-using-html-5.html]]
* [[Flash multiplayer|https://playerio.com/documentation/tutorials/building-flash-multiplayer-games-tutorial/]]