# 10,000kg

A minimalist web game about operating a mysterious station. It mixes automation, incremental, and factory-building play with metroidbrainia-style discovery, built around **conservation of energy** and the **dark forest theory**.

You start with 10,000 kg of matter and one button. Nothing is explained. You learn the station by making it behave differently, and it grows as you understand it.

> **Spoiler note:** this repo is private. If it ever goes public, trim this README so it doesn't give away the late-game reveals.

---

## Status

Early prototype. The playable mockup in [`prototype/`](prototype/) covers the opening and a rough version of the mid-game. All tuning values (costs, rates, efficiencies) are placeholders.

## Play the prototype

Open `prototype/index.html` in any modern browser. No build step or server is needed. Sound should be on: the station plays a rhythm when it starts up.

## How it plays (opening)

1. **Chop wood.** Turns a little of your 10,000 kg into wood.
2. **Set fire.** Burns wood in the open. Only a small fraction becomes Energy.
3. **Make furnace.** Encloses the fire. From here, temperature matters, and new machines are bought as Projects.

Each new element appears only once the one before it has been used. Every panel that appears stays on the page; there are no tabs.

## Core rules

- **Energy is conserved.** Every action moves energy or mass between buckets; nothing is created or destroyed. 1 kg of matter = 100,000 Energy.
- **No tutorial, no objectives.** The station teaches through numbers, sound, and behaviour.
- **Universal Paperclips style.** One plain web page of text, numbers, and buttons. Light mode. Very simple graphics only for later mechanics (the ball chute and the recorder).

## Planned stack

| Layer | Choice |
|---|---|
| Client | TypeScript + plain DOM, built with Vite |
| Graphics | `<canvas>` or SVG, only for later mechanics |
| Audio | Web Audio API |
| Backend | Nakama (self-hosted) with PostgreSQL |
| Hosting | Static host for the page; one small VM for the backend |
| Platform | Web only |

The single-player phases need no backend and can ship as a static page first.

## Repo layout

```
prototype/   Playable single-file HTML mockup
README.md    This file
```

## Design docs

The full design lives in the claude.ai Project **"10,000kg"**:

- `station-game-design.md` — full game design
- `technical-plan.md` — stack, client/server split, build phases
- `feature-plans.md` — recorder, first contact, agitation, derelict stations
- `bumper-alphabet.md` — the chute's 8 divisions and the A–Z bumper alphabet
- `lessons-from-similar-games.md` — research notes

## License

Not yet chosen.
