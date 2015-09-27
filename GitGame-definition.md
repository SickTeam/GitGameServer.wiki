```
POST /game
  send: { owner: "sw701e14", repo: "code", username: "name", token: "abcdefghijlkmnopqrstuvwxyz" }
  return: { gameId: "hash", userId: "hash2" }

GET /game/{gameId}/setup
  send: 
  return: { contributors: [ { name: "mikaelec", active: true }, ... ], excludeMerges: true, lowerCase: false }
PUT /game/{gameId}/setup
  as above...

GET /game/{gameId}/players
  send:
  return: [{ username: "stufkan" }, { username: "deaddog" }]

POST /game/{gameId}/players
  send: { username: "stufkan" }
  return: { userId: "hash3" }

GET /game/{gameid}/messages
  If-Modified-Since: 07-09-2015 17:15:02
  return: { messages: [  ] }

MESSAGES
All messages have {... timestamp: 07-09-2015 17:16:01 ...}
{ name: 'state', url: "/game/{gameId}/state", resource: { state: "started" } }
{ name: "setup", url: "/game/{gameId}/setup", resource: { lowerCase: true } }
{ name: "player", url: "/game/{gameId}/players", resource: { username: "malte" } }
{ name: "roundstart", url: "/game/{gameId}/rounds/2", resource: { round: 2 } }
{ name: "roundguess", url: "/game/{gameId}/rounds/2/guesses", resource: { username: "hans" } }
{ name: "rounddone", url: "/game/{gameId}/rounds/2", resource: { round: 2 } }

GET /game/{gameId}/state
PUT /game/{gameId}/state
  send: { state: "started" }

STATES
{ state: 'setup' }
{ state: 'started', round: 1 }
{ state: 'finished' }

POST /game/{gameId}/rounds/{round}/guesses
  send: { guess: "mikaelec" }
GET /game/{gameId}/rounds/{round}/guesses
  return: [ { name: "mikaelec", hasGuess: true, guess: "mikaelec" } ]
GET /game/{gameId}/rounds/{round}
  return: { message: "blah", linesAdded: 14, linesRemoved: 10, comitter: "mikaelec" }
```