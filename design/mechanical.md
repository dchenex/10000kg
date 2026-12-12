# Mechanical stage: the floor

Draft for the designer. All numbers are placeholders. Nothing here is coded yet. This replaces the older "one line of four machines" draft.

## Goal

**Make one number go up: useful per sec.** It is shown once, under the floor: "useful 80 of 100 per sec". The 100 is what the engine gives the factory each second. The 80 is what working machines actually use well. The rest is heat to the CORE, so it is not shown again. The player raises the number in two ways: by laying out the same machines better, which wastes less, and by getting a better engine from thermal, which brings in more.

## Core loop

Build a small machine, place it on the floor, and watch useful per sec move. Power comes in from the thermal engine on the floor's left edge. It runs along shafts, and every step costs a little heat. Working machines that touch the shafts take what they need. What they make goes back to thermal (wood, packed wood, engine parts), and that gives thermal a better engine, which feeds the floor more power, which pays for more machines. The question is always "where does this piece go, and what should it touch?"

## Build, then place

1. **Build.** The WORKSHOP box has one fixed-size button per machine type, each showing its cost ("saw · 2,000 Energy · 30 kg"). Building moves the Energy and kg into the machine right away. The new piece waits in one stock line: "stock: SAW ×2 · SHAFT ×3".
2. **Place.** Drag a piece from the stock onto an empty slot on the floor. Drag a placed piece to another slot to move it, or back to the stock to lift it. Moving is free. Only building costs.
3. **Live preview.** While a piece is held, useful per sec updates for whichever slot it is over, so the player feels the number rise and fall as they sweep across the floor. Nothing tells them the best slot; they find it.
4. **Phone.** Tap a piece to pick it up (it gets a thick border), then tap a slot to drop it. Tap it again to put it back. The preview shows on the goal line while a piece is picked up.
5. **Automatic version.** A later project, "auto place", drops each newly built piece onto the slot that is best for that piece alone right now. It never moves pieces that are already down, so it misses layouts where two machines have to move together. It is always a little worse than a player who rearranges by hand.

## The placement area

The FLOOR box is a small grid of slots, 3 wide and 2 tall at first, growing to 6 by 4 (each growth is a project costing Energy and kg). Each slot is about 48 px, so 6 slots fit the 310 px column. A placed machine is a tiny bordered tile with its name in capitals; an empty slot is a faint dot. The engine sits outside the left edge and feeds the top-left slot.

```
ENGINE II →  [SHAFT][SHAFT][GEAR ]  ·
             [LATHE][ SAW ][PRESS]  ·
useful 80 of 100 per sec
```

Tapping a placed tile (without dragging) shows one info line under the grid: "SAW I · fast · gets 30 of 30 · 30 kg", with a **bigger** button. A machine on the wrong kind of power shows its name in red.

## The small machines (8 types)

| Tile | Kind | One rule |
|---|---|---|
| **SHAFT** | carries power | Passes power to every tile it touches and loses 5% each step. |
| **GEAR** | carries power | Like a shaft, but power leaving it is the other kind (fast becomes strong, strong becomes fast), and it loses 10%. |
| **BELT** | carries goods | Counts as touching for goods, so a machine can hand things on across a gap. It carries no power. |
| **SAW** | fast | Cuts kg into wood for the woodpile. |
| **PRESS** | strong | Packs wood from a saw it touches, so each furnace feed carries twice as much. |
| **LATHE** | fast | Turns kg into the parts thermal's engine rebuilds need (cylinder, regenerator, blades). |
| **FAN** | strong | Blows on the engine's cold side and helps it cool. Works only in the left column, touching the engine. |
| **WHEEL** | either | Stores any power that reaches it, gives it back when the engine dips, and has the **take Energy** button. It replaces today's flywheel. |

Working machines (saw, press, lathe, fan) take power but do not pass it on: they are dead ends. Every tile can be rebuilt **bigger** in place (I, II, III). Each size doubles both what it needs and what it makes, and doubles its kg.

## Four rules

1. **Distance.** Power loses 5% at each shaft it crosses (10% at a gear). Hungry machines want to be close to the engine.
2. **First come, first served.** Machines are fed in order of distance from the engine. Whatever is left goes on. Far machines can starve, and power that reaches no one at the end of a shaft is heat (unless a wheel catches it).
3. **Fast or strong.** A machine gets the kind of power of the tile it touches. On the wrong kind it does a quarter of its work and the rest of what it takes is heat.
4. **Touching.** Goods move only between touching tiles (a belt counts as touching). A press that touches no saw, directly or by belt, sits idle.

Rules 3 and 4 pull against each other: the press wants to touch the saw but sit past a gear, while the saw has to stay before it. The grid lets the player solve that by bending the shaft, which the old single line could not do.

## Worked example

The engine gives 100 per sec of fast power. Saw (fast) needs 30, press (strong) needs 30 and lathe (fast) needs 20.

**Careless** (pieces dropped in build order):
```
[SHAFT][SHAFT][GEAR ][SHAFT]
[ SAW ][PRESS][LATHE][  ·  ]
```
Shaft 1 has 95; the saw takes 30 (useful 30). Shaft 2 has 61.75; the press is on fast power and takes 30 (useful 7.5, heat 22.5). The gear leaves 28.6 strong; the lathe is on the wrong kind (useful 5, heat 15). The last shaft carries 8.1 to no one. **Useful 42.5 of 100.**

**Careful:**
```
[SHAFT][SHAFT][GEAR ]
[LATHE][ SAW ][PRESS]
```
Shaft 1 has 95; the lathe takes 20. Shaft 2 has 71.25; the saw takes 30. The gear leaves 37.1 strong; the press takes 30, and it touches the saw. 7.1 is left over. **Useful 80 of 100**, from the same three machines and one shaft fewer (less kg). A wheel touching the gear would also catch the 7.1 left over.

## Where the mass goes

This is the stage that spends the most kg in the game, on purpose:

- **Many pieces.** A full 6 by 4 floor holds 24 tiles. Placeholder kg: shaft and belt 10, working machines and gear 30, wheel 60. Similar tiles cost the same kg.
- **Bigger in place.** Size II costs double and size III costs four times as much. A fully grown floor is about 3,500–4,500 kg built in, against roughly 1,000 for thermal's engine rebuilds.
- **Floor growth** costs kg too.
- **Saws and lathes eat kg** as raw stock (wood and parts both come out of mass).

Mass is the one thing that never comes back, so every tile has to earn its place. A careless layout needs more shafts and bigger machines to reach the same useful per sec, so it burns more of the 10,000 kg. That makes good layout matter for the whole run, not just for one number.

## Hand-offs

- **From thermal:** the floor takes up to the engine's per-second output from Energy each tick and shows it on the engine label ("ENGINE II → 100 per sec"). Any engine model works. Thermal's code is untouched; the floor only reads its output. If engines differ in kind (older ones strong, newer ones fast), each rebuild moves where the gears belong.
- **Back to thermal:** wood (saw), packed feeds (press), the engine parts rebuilds 3 to 5 need (lathe), and a cooler cold side (fan). The fan reaches into thermal's cold-side code, so it is a proposal for the thermal agent, not something mechanical changes.
- **To electrical:** proposal: each generator gets one **drive** tile (electrical's own) that is placed on this floor and wants fast, steady power. Whatever the drive takes feeds that generator. This needs the electrical agent's yes, since their draft draws from the flywheel store. Patterns and resonance stay electrical's.

## How it stays worth tending

- **Electrical:** drive tiles compete with saws and lathes for the close, fast slots, and every new generator means re-solving the floor. Generators get only what the floor delivers, so a sloppy floor caps electrical.
- **Nuclear:** much more power means bigger machines and a full floor. Nuclear's coolant pump (strong) goes on the floor and must never starve, so rule 2 becomes a safety rule, not just an efficiency one.
- **Thermal keeps mattering:** every engine rebuild changes the power (and maybe its kind), and the lathe is the only way to make the parts.
- Each new tile type, size or floor growth changes the best layout, so the player comes back to drag a few pieces around.

## Energy ledger notes

- **Building** moves Energy and kg into `S.committed` (as the current projects do). Pieces in the stock are already committed, so the stock needs no ledger change. Bigger and floor growth work the same way.
- **Each tick:** power in = useful work + wheel charge + heat. Shaft and gear losses, wrong-kind waste and leftover power all go to `S.core`. Useful work also ends up as heat in `S.core` (the saw's cutting, the press's packing). What the player gains is wood, parts or cooling, not stored Energy. A per-tick check of this sum should sit beside the existing ledger check.
- **Wheel:** stays `S.fly`, already on the ledger.
- **New store:** `S.parts` (kg of finished parts waiting for a rebuild) must be added to the total as kg × 100,000. Saw wood goes to `S.wood`, as chopping does.
- The fan's cooling moves cold-side heat to the CORE inside thermal's store (`S.eng.cold`), so thermal's ledger line covers it.
- Ask the energy-ledger agent to check this before any code goes in.

## On-screen footprint (at its biggest)

- **Boxes:** 2: WORKSHOP and FLOOR. Tiles are tiny boxes inside FLOOR.
- **Buttons:** 8 build buttons (they appear one at a time, 2 rows of 4, fixed size), plus **bigger** and **take Energy** on the info line, and **auto place** once bought. That makes 11.
- **Text:** the stock line, the 6 by 4 grid, one info line and one goal line. About 9 lines, roughly 330 px tall, in one 310 px column.
- **Numbers:** useful per sec, plus the selected tile's line. No new resource row.

## Why it's minimal

There are eight tile types, each with one sentence of rules, and four rules for how they interact. Everything is text: names in small boxes on a grid. The many machines are copies of a few types, so the player learns 8 things and then plays with 24 slots. Depth comes from distance, order, kind and touching pulling against each other, and later stages add their own tiles to the same floor instead of new screens.

## Open questions for the designer

1. **Tiles as machines.** CLAUDE.md wants every machine in its own bordered box with a border word and kg in its corner. On a 48 px tile that is tight. Should each tile be a real tiny box with notches (words like SHAFT, COG, CARRY, TEETH, PACK, BORE, AIR, TURN) with its kg shown only on the info line, and FLOOR's corner showing the total? Or should FLOOR be the one box?
2. **Live preview while dragging:** keep it (it makes the puzzle feel physical but easier), or show only the number after the drop?
3. **Lifting and scrapping:** moving is free, but can a piece be scrapped? If so, does its kg come back (and the Energy go to the CORE), or is all mass spent for good?
4. **Engine kind:** should older engines give strong power and newer ones fast, so each thermal rebuild reshuffles the gears?
5. **Electrical drive tiles** placed on this floor, or generators drawing from the wheel as in electrical's draft?
6. **Is the fan worth reaching into thermal,** or should it be cut to keep stages cleanly apart (7 types)?
