###

# Multiplayer

## Protocol description


* When game client connects to game server it introduced himself by his unique ID:

| Variable       | Lenght(bytes)  | Description                           |
| ---------------|:--------------:|---------------------------------------|
| player id      |      16         | player's unique id, known to server  |
| character id   |      16         | id of the character the player chose to use |

* Server dispatches following to all clients, when new client connects and introduces himself:
* This message is repeated per every player that is already connected to the game

| Variable       | Lenght(bytes)  | Description                           |
| ---------------|:--------------:|---------------------------------------|
| message        |      4         | ascii "WAIT"  - 0x57414954            |
| player id      |      16        | player's unique id, known to server   |
| character id   |      16        | id of the character the player chose to use |
| pid            |      1         | generated player id                   |

* When player is ready to start the game he sends following message to the server:

| Variable    | Lenght(bytes)  | Description                           |
| ------------|:--------------:|---------------------------------------|
| message     |      4         | ascii "GOGO"  - 0x474f474f            |

* When all players are ready, server sents following to all clients:

| Variable   | Lenght(bytes)  | Description                           |
| -----------|:--------------:|---------------------------------------|
| message    |      4         | ascii "GOGO"  - 0x474f474f            |


* Following packet is periodically sent by server to synchronize client state;
Client will receive state updates for all participating players

| Variable   | Lenght(bytes)  | Description                           |
| -----------|:--------------:|---------------------------------------|
| pid        |      1         | player this packet addresses          |
| state time |      4         | time of the character this state      |
| x position |      4         |                                       |
| y position |      4         |                                       |
| action     |      1         | * 1 - jump                            |
|            |                | * 2 - accelerate                      |
|            |                | * 255 - game over                     |

* Following packet is sent by client when player performs an action

| Variable    | Lenght(bytes)  | Description                           |
| ------------|:--------------:|---------------------------------------|
| action time |      4         | time of the character action          |
| action      |      1         | * 1 - jump                            |
|             |                | * 2 - accelerate                      |


* Following packet sent by server to inform client of match result; It repeats according to number of players:

| Variable   | Lenght(bytes)  | Description                           |
| -----------|:--------------:|---------------------------------------|
| pid        |      1         | player this packet addresses          |
| time       |      4         | game time the player finished         |
| position   |      1         | player finishing place                |




## Links
* [[Some theory|http://www.gabrielgambetta.com/fpm1.html]]
* [[Netty framework|http://netty.io/wiki/user-guide-for-4.x.html]]
* [[Netty multiplayer|http://nerdronix.blogspot.co.il/2013/06/creating-multiplayer-game-using-html-5.html]]
* [[Flash multiplayer|https://playerio.com/documentation/tutorials/building-flash-multiplayer-games-tutorial/]]