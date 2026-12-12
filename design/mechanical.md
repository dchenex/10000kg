# Mechanical stage: the line

Draft for the designer. All numbers are placeholders. Nothing here is coded yet.

## Goal

**Make the line's useful power go up.** The number is **useful per sec**, shown once at the bottom of the line as "useful 80 of 100 per sec". It goes up in two ways. The player can waste less (a better order, so less heat goes to the CORE). Or the player can bring in more (a better engine, which the line's own output helps build up through thermal). A perfect score is when all of it is useful and none is lost, so balance is how you push the number up.

## Core loop

A thermal engine turns a long shaft called **the line**. Machines sit in a short stack of slots on the line, top to bottom. Power runs down from the engine and each machine takes what it needs as it passes. Some power is lost at every step, and a machine on the wrong kind of power wastes most of what it takes. All of that loss is heat, and it goes to the CORE. The player's job is to choose **which machines go on the line and in what order**. The same machines in a good order give about four times as much useful work as in a bad order. Most of that work goes back into thermal (more wood, packed wood), which raises the engine's power, which feeds the line again.

## Hands-on: drag the machines

Instead of "move up" buttons, the player drags a machine's box up or down the line. While it's held, the other boxes slide aside, and "useful per sec" updates live as it passes each slot. Dropping it keeps that order.

This makes the puzzle physical: you feel the number rise and fall as you sweep a machine through the line, and the best spot is something you find, not something a button tells you. It also answers the open question about "move up" giving the answer away. On a phone, holding a box and tapping a slot does the same thing.

## How placement works on a text page

The line is one column. Its top box names the engine that drives it. Below that, each slot is either a machine's own bordered box or a one-line "empty slot". Order on the page is order on the line.

Four simple rules give the depth:

1. **Distance.** 5% of the power is lost at each step down the line. Thirsty machines want to be near the top.
2. **Order is priority.** Each machine takes what it needs in turn. Whatever is left goes on down. A machine low on the line can starve.
3. **Fast or strong.** The line starts out fast. Below a **gearbox** it is strong. A machine on the wrong kind runs at a quarter and the rest becomes heat.
4. **Hand-off.** A machine that makes something gives it straight to the machine just below it at no cost. Anywhere else it is carried, and carrying costs Energy.

Rules 3 and 4 pull against each other. The saw wants the fast side, and the press wants the strong side right below the saw. But the gearbox has to go between them. That clash is the heart of the puzzle.

### Worked example

The engine gives 100 Energy per sec. The saw (fast) needs 40, the press (strong) needs 40, and the gearbox loses 10%.

| Order | Useful work | Into flywheel | Heat to CORE |
|---|---|---|---|
| Press, gearbox, saw, flywheel (bad) | 20 | 8.3 | 71.7 |
| Saw, gearbox, press, flywheel (good) | 80 | 8.3 | 11.7 |

In the bad order, the press runs on the fast side and the saw runs on the strong side. Each wastes 30 of the 40 it takes. The good order keeps both on the right side, but the press still pays to carry wood because the gearbox sits between it and the saw. Finding a better answer to that is the next step of the puzzle: a better engine, a longer line, or letting the gearbox pass hand-offs through (see open questions).

## The machines (four, plus the line)

| Machine | Kind | What it does |
|---|---|---|
| **Line** | (none) | Takes power from the chosen engine. It starts with 3 slots and grows to 6 at most. Upgrades are bought as Projects and lower the loss at each step. |
| **Big saw** | fast | Turns kg into wood quickly. Feeds the furnaces. |
| **Press** | strong | Packs wood, so each furnace feeder carries twice as much. It adds no new resource. |
| **Gearbox** | (none) | Everything below it is strong instead of fast. It loses 10%. |
| **Flywheel** | either | Stores whatever power reaches it. It smooths out the engine's surges for every machine below it. Its button is "take Energy". It replaces today's flywheel once the thermal engines exist. |

Each machine costs both Energy and kg, and shows its kg in its corner. Every machine costs the same kg except the line. Suggested border words: SHAFT, TEETH, PACK, COG, TURN (already used).

## Power from thermal

The line's top box reads "driven by: Engine II" and has a single button, **next engine**, which shows the power the next engine would give (for example "+38 per sec"). Any thermal engine can drive it. A better engine means more power, so the line can be longer and machines can sit lower. The thermal engines stay thermal's code. The line only reads the engine's output each tick and does not change how the engine works.

## Losses and the energy ledger

- Every tick, the engine's work output enters the line. Step losses, gearbox loss, wrong-kind waste and any leftover at the bottom all go to `S.core`.
- The flywheel's store is `S.fly`, which is already on the ledger.
- The saw's cutting work ends up as heat in the CORE. Its wood comes out of mass, the same as chopping.
- The press moves no energy of its own. It changes how much wood a feed carries, and its work goes to heat in the CORE.
- The line holds no hidden store. Power in = useful work + flywheel + heat. A per-tick check of that sum should sit beside the existing ledger check, and the energy-ledger agent should review it.

## How mechanical feeds electrical

Electrical's first machine, the **dynamo**, goes in a slot on the line. It wants fast, steady power, so it belongs below the flywheel and above the gearbox. The line's slots are also its budget, so adding the dynamo forces the player to re-solve the order. Patterns and resonance stay electrical's.

## How it stays worth tending

The line is the shared spine of the station. Later stages add their machines to it rather than mechanical adding more of its own.

- **Electrical:** dynamos compete for the fast, steady slots near the top. The saw and press still feed thermal, which still powers everything, so the line can't be ignored.
- **Nuclear:** the reactor's heat runs much stronger engines, so the line can reach its full 6 slots. Nuclear's coolant pump (strong) goes on the line and must never starve. Putting it high, right under the gearbox, turns order from a matter of efficiency into a matter of safety.
- Every new engine or machine changes what the best order is, so the player comes back to re-sort the line with a few clicks.

## On-screen footprint (at its biggest)

- **Boxes:** one narrow column (the prototype's 310px column) with up to 7 boxes: the line plus 6 slots. 4 of the slots hold mechanical machines; the others are empty or hold a dynamo or pump.
- **Buttons:** next engine (1), move up on each machine (4), take Energy (1). That is 6 buttons in all, every one with a fixed size.
- **Text:** one line per box: "gets 48 · uses 40 per sec", or "runs at a quarter" in red when the kind is wrong. One line at the bottom holds the goal number: "useful 80 of 100 per sec". The rest goes to the CORE, so the loss is not shown again.
- **Total:** about 12 lines of text and 6 buttons, roughly 450px tall. Each **move up** button shows the change it would make to useful power, for example "+6.1 per sec" (green) or "−3.0 per sec" (red).

## Why it's minimal

There are four machines, two kinds of power, and four rules. There is no new resource counter and no grid, map or drawing. The puzzle comes from those few rules pulling against each other, and later depth comes from other stages' machines joining the same short line. The page only gets longer by one box for each new machine.

## Open questions for the designer

1. When a machine moves up, should its box really move on the page? This is clearest, but it means boxes shift. The other option is to leave boxes fixed and show a slot number.
2. Every button must show what it would give, and the **move up** preview makes the puzzle much easier. Is that OK, or should it show only the change for that one machine?
3. Should the gearbox pass hand-offs through? If yes, the saw/press clash goes away. If no, the clash stays as the main tension.
4. One line only, or a second line later, so an older engine can drive a short line of its own?
5. Is "press packs wood" a strong enough thermal link? Bellows (more air into the furnaces) is the backup idea.
6. Should the dynamo and the coolant pump be owned by their own stages but placed on this line? This draft assumes yes.
