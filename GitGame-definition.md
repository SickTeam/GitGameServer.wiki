```
POST /game
  send: { owner: "sw701e14", repo: "code", username: "name", token: "abcdefghijlkmnopqrstuvwxyz" }
  return: { gameid: "hash", userid: "hash2" }

GET /game/{gameid}/setup
  send: 
  return: { contributors: [ { name: "mikaelec", active: true }, ... ], excludemerges: true, lowercase: false }
PUT /game/{gameid}/setup
  as above...

GET /game/{gameId}/players
  send:
  return: [{ username: "stufkan" }, { username: "deaddog" }]

POST /game/{gameid}/players
  send: { username: "stufkan" }
  return: { userid: "hash3" }

GET /game/{gameid}/messages
  If-Modified-Since: 07-09-2015 17:15:02
  return: { messages: [  ] }

MESSAGES
All messages have {... timestamp: 07-09-2015 17:16:01 ...}
{ name: 'state', url: "/game/{gameId}/state", resource: { state: "started", round: 1 } }
{ name: "setup", url: "/game/{gameid}/setup", resource: { lowercase: true } }
{ name: "players", url: "/game/{gameid}/players", resource: { username: "malte" } }
{ name: "roundstart", url: "/game/{gameid}/rounds/2", resource: { round: 2 } }
{ name: "roundguess", url: "/game/{gameid}/rounds/2/guesses", resource: { username: "hans" } }
{ name: "rounddone", url: "/game/{gameid}/rounds/2", resource: { round: 2 } }

GET /game/{gameid}/state
PUT /game/{gameid}/state
  send: { state: "started" }

STATES
{ state: 'setup' }
{ state: 'started', round: 1 }
{ state: 'finished' }

POST /game/{gameid}/rounds/{round}/guesses
  send: { guess: "mikaelec" }
GET /game/{gameid}/rounds/{round}/guesses
  return: [ { name: "mikaelec", hasguess: true, guess: "mikaelec" } ]
GET /game/{gameid}/rounds/{round}
  return: { message: "blah", linesadd: 14, linesremove: 10, comitter: "mikaelec" }
```