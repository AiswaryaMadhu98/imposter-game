# IMPOSTER — Multiplayer Party Game

Real-time web game for **3–40 players**. One host creates a room, shares a code or link, deals secret words, watches who the imposters are, opens voting, and reveals results.

## How it works

1. **Host** creates a room and shares the code or join link.
2. Players join live in the lobby (host sees everyone arrive).
3. Host starts the game and enters one crew word plus separate imposter word(s).
4. Each player gets a private word notification. Imposters get the odd word(s). Host sees who the imposters are.
5. Discussion uses a shared **speaking order**: a random first speaker is highlighted, and only the host taps **Next** to move turns.
6. After everyone has spoken, the UI shows “Everyone has spoken! Time to vote.” Then the host opens voting.
7. Everyone connected votes. If someone leaves mid-game, voting can still finish.
8. Host reveals results, then can play another round, return to lobby, or exit.

## Run locally
1. Install Node.js 18+.
2. In this folder run `npm install`.
3. Run `npm start`.
4. Open the URL printed in the terminal (default port **3847**).
```bash
npm install
npm start
```
Open http://localhost:3847
## Deploy
Deploy this folder to a Node host that supports WebSockets (Render, Railway, etc.).
- Build / install: `npm install`
- Start: `npm start`
- Set `PORT` if the host requires it

[5 lines collapsed]

- Players who disconnect or leave **do not block** voting / reveal
- Host can **start a new round** or **exit** from mid-game, not only after results
- Shareable join links (`?join=CODE`)
- Synced speaking order during discussion (host-only Next)
