###Creating a Game
Create a new game by posting the owner of the repository, the name of the repository, your username and a GitHub access token that can be used to retrieve commits:

    POST /game
    send:
      {
        owner: "sw701e14",
        repo: "code",
        username: "name",
        token: "abcdefghijlkmnopqrstuvwxyz"
      }
    return:
      {
        gameId: "hash",
        userId: "hash2"
      }

The `gameId` can be used by other players to join the game.
In fact, any operation regarding a game requires the `gameId` in order to identify the game.
The `userId` should be supplied as authentication when sending requests to the server after creating a game.

###Joining a Game
A game can be joined by posting a username to a game.
To do this the `gameId` is required.
Any operation regarding a game requires the `gameId` in order to identify the game.

    POST /game/{gameId}/players
    send:
      { username: "stufkan" }
    return:
      { userId: "hash3" }

The `userId` should be supplied as authentication when sending requests to the server after joining a game.

###Authentication
blah blah blah

###Game State
The state of a game can be retrieved provided you have the `gameId`.
You do not have to be part of a game to retrieve its state - no authentication is required.

The state can only be set by the game creator (requiring authentication) and can only by set to the `started` state.
This can only happen when the game is in the `setup` state.

    GET /game/{gameId}/state
    return one of:
      { state: 'setup' }
      { state: 'started' }
      { state: 'finished' }

    PUT /game/{gameId}/state
    send:
      { state: "started" }

### Game Settings
The game settings can be modified by posting changes to a setup `resource`.
Below is an example of all the changes that can be applied to a game.
Each of these changes is optional.

    PUT /game/{gameId}/setup
    send:
      {
        contributors: [ { name: "mikaelec", active: true }, ... ],
        excludeMerges: true,
        lowerCase: false
      }

```
GET /game/{gameid}/messages
  If-Modified-Since: 07-09-2015 17:15:02
  return: { messages: [  ] }

MESSAGES
All messages have {... timestamp: 07-09-2015 17:16:01 ...}
{ name: 'state', url: "/game/{gameId}/state", resource: { state: "started" } }
{ name: "setup", url: "/game/{gameId}/setup", resource: { lowerCase: true } }
{ name: "player", url: "/game/{gameId}/players", resource: { usernames: [ "malte", "john" ] } }
{ name: "roundstart", url: "/game/{gameId}/rounds/2", resource: { round: 2 } }
{ name: "roundguess", url: "/game/{gameId}/rounds/2/guesses", resource: { username: "hans" } }
{ name: "rounddone", url: "/game/{gameId}/rounds/2", resource: { round: 2 } }

POST /game/{gameId}/rounds/{round}/guesses
  send: { guess: "mikaelec" }
GET /game/{gameId}/rounds/{round}/guesses
  return: [ { name: "mikaelec", hasGuess: true, guess: "mikaelec" } ]
GET /game/{gameId}/rounds/{round}
  return: { message: "blah", linesAdded: 14, linesRemoved: 10, comitter: "mikaelec" }
```