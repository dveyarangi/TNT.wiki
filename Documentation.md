###

# Multiplayer

## Protocol description

### Server packet

This packet is periodically sent by server to synchronize client state

| Variable   | Lenght(bytes)  | Description                           |
| -----------|:--------------:|---------------------------------------|
| player id  |      1         | player this packet addresses          |
| state time |      4         | time of the character this state      |
| x position |      4         |                                       |
| y position |      4         |                                       |
| action     |      1         | * 1 - jump                            |
|            |                | * 2 - accelerate                      |



### Client packet

This packet is sent when a player performs an action

| Variable    | Lenght(bytes)  | Description                           |
| ------------|:--------------:|---------------------------------------|
| player id   |      1         | player this packet addresses          |
| action time |      4         | time of the character action          |
| action      |      1         | * 1 - jump                            |
|             |                | * 2 - accelerate                      |

## Links
* [[Some theory|http://www.gabrielgambetta.com/fpm1.html]]
* [[Netty framework|http://netty.io/wiki/user-guide-for-4.x.html]]
* [[Netty multiplayer|http://nerdronix.blogspot.co.il/2013/06/creating-multiplayer-game-using-html-5.html]]
* [[Flash multiplayer|https://playerio.com/documentation/tutorials/building-flash-multiplayer-games-tutorial/]]