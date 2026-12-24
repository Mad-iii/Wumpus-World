# Hunt the Wumpus: Logic Agent

> The classic cave game with an AI player that works out which rooms are safe using propositional logic.

**Live:** https://wumpus-world-seven.vercel.app

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## The game

Find the gold and climb out without falling into a pit or meeting the Wumpus. You only sense what is next door: a **breeze** near a pit, a **stench** near the Wumpus. You have one arrow.

- **Manual play:** move, shoot, pick up the gold and climb out
- **Auto solver:** watch the agent reason and play
- **World size:** from 3 to 8 rows and columns

## How the agent thinks

```mermaid
flowchart TD
    P[Enter a room] --> S[Sense breeze and stench]
    S --> K[Add facts and rules<br/>to the knowledge base as clauses]
    K --> Q{Resolution: can we prove<br/>no pit and no Wumpus there?}
    Q -- yes --> M[Mark the room safe and move]
    Q -- not proven --> R[Leave it for later]
    M --> P
    R --> P
```

There are two inference modes: strict resolution refutation, and a faster expert heuristic. The screen shows the inference steps, the current percepts and an explanation of each move.

## Tech stack

HTML, CSS and JavaScript in one file, served with Vite

## Getting started

```bash
git clone https://github.com/Mad-iii/Wumpus-World.git
cd Wumpus-World
npm install
npm run dev        # http://localhost:3000
```

The whole game, including the knowledge base, is in `index.html`. No API keys are needed.

## License

MIT. See [LICENSE](LICENSE).
