# Multiplayer Timeline

A small multiplayer engine in TypeScript. Players send timestamped events through a WebSocket server, and each client rebuilds the same game state from the ordered timeline.

## How it works

- **Server** (`server.ts`): WebSocket rooms, broadcast to everyone watching, history saved on disk, and rejection of events that arrive more than 150 ms late.
- **Time sync** (`client.ts`): the client estimates the server clock from its best ping, reconnects by itself and asks for the events it missed.
- **Timeline** (`timeline.ts`): keeps events in time order and ignores duplicates.
- **State machine** (`StateMachine.ts`): calculates the state at any moment. When an event arrives out of order, it goes back to a valid checkpoint and replays from there.

## Run it

```bash
npm install
npx tsx server.ts
```

In other terminals, using any hexadecimal room id:

```bash
export SERVER_URL=ws://localhost:8080
npm run game -- ab12
npm run post -- ab12 up-pressed
```

The demo game shows an `X` that moves with `up-pressed` and `down-pressed`.

bronze
