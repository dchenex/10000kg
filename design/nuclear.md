# Nuclear stage (draft)

Status: proposal for the designer. Nothing here is built. All numbers are placeholders.
Spoiler level: high. Nothing in this file should reach the player-facing page.

## Goal

**Balance.** Keep the CORE at 10,000° or more while keeping Glow as close to 0 as you can. Feed too little and the CORE goes out. Feed too much, or catch too little of its heat, and Glow rises and others see you. The balance is between the CORE's Temperature and Glow, and kg pays for it.

## Core loop

Once the CORE is running, you can feed your own kg straight into it and get Energy back with nothing wasted. The catch: the CORE must stay at 10,000° or more, and everything that hot shines. The heat it lets go leaves the station as **glow**, and glow is what others can see. So the loop is: feed the CORE enough kg to stay lit, catch as much of its spare heat as you can with the machines you already own, and let as little as possible shine out. Every gram you feed is a gram you never get back.

## Hands-on: feed on the pulse

The CORE pulses, shown as its Temperature number ticking up and down in a steady beat (and a soft sound, if sound is on). Pressing **feed 1 g** on the beat turns the gram into Energy cleanly. Off the beat, more of it escapes as Glow.

The steady slider is the lazy version: it feeds on its own but never perfectly in time, so it always leaks a little Glow. A player who wants to stay unnoticed feeds by hand. This ties straight to the dark forest theme: carelessness makes you visible.

## The turning point: the CORE

The CORE has been filling all game. Every bit of heat a furnace lost while cooling, every Energy a running machine drained, every bounce of the ball: it all went into the hidden CORE (`S.core`). The player's waste was never gone. It was going somewhere.

How the reveal can work without explaining it:

1. **The box appears late and already warm.** `#mCore` shows up below the flywheel with "Status: broken" and a temperature that is already in the thousands. No message. The player has to ask: why is this hot, and where did that come from?
2. **The player connects it themselves.** Its temperature ticks up exactly when a furnace cools or a machine runs. A careful player sees the link. A careless player still finds that being wasteful makes it climb faster, which is the first time waste helps.
3. **It lights on its own.** At 10,000° the status reads "running", and nothing else happens. There is no button yet.
4. **Knowledge gate.** The first way to feed it is something the player could always have done: roll the 1 kg ball into the CORE's box. The ball vanishes, Energy jumps by 100,000, and kg drops by 1. Nothing says this works. Once the player knows, the Press (below) appears inside the game the normal way.

The quiet lesson: everything was always turning mass into Energy. Burning wood was mass to Energy at a few percent. The CORE is the same thing done perfectly.

## Spending your own 10,000 kg

- Feeding the CORE gives 100,000 Energy per kg. That is far better than any fire or engine.
- But kg is the station itself. Every machine costs kg, and kg is the number in the title. Feeding the CORE eats into the one number that never goes back up.
- The CORE cools toward 0° like everything else, so keeping it lit costs a steady trickle of kg. If you stop feeding it, it goes out and has to be rebuilt to 10,000° from waste heat again.
- The question the stage asks: how much of yourself will you burn, and how loudly?

## Machines (3)

Each is its own bordered box, shows its kg in the corner, and costs Energy and kg.

| Machine | Word (suggested) | What it does | Buttons |
|---|---|---|---|
| **CORE** | HEART (exists) | Shows Status and Temperature. Once running, it is the hottest thing in the station. | none |
| **PRESS** | WEIGHT | Feeds kg into the CORE. One button: "feed 1 g", showing "+100 Energy · −1 g". Later, a slider for a steady feed. | 1 button, later 1 slider |
| **VENT** | GLOW | Where the CORE's spare heat leaves the station. Shows one number: Glow. | none at first, later 1 slider ("open/closed") |

The PRESS replaces rolling the ball by hand. The VENT exists because the CORE's heat has to go somewhere, and the only place left is outside.

## Why each earlier stage still matters

- **Thermal: the CORE is the best hot side ever.** An engine's yield depends on the gap between its hot and cold sides. Hook the flywheel between the CORE and a cold furnace, and it turns spare CORE heat into Energy instead of glow. Good furnace work (keeping the cold side cold) now means less glow. Furnaces are also how you relight a CORE that has gone out.
- **Mechanical: steady feed, steady CORE.** An uneven feed makes the CORE flare, and flares show up as spikes of glow. A well-ordered factory that feeds in an even rhythm keeps the CORE calm. Placement and order now decide how quiet you are.
- **Electrical: match the CORE's rhythm.** The station played a rhythm when it started. The running CORE pulses in that same rhythm. Feeding on the beat (by pattern, or by resonance from the bumpers) yields more Energy per gram. Feeding off the beat wastes it as glow. The resonance skills the player already learned become how to burn less of themselves.

Short version: the CORE gives the most Energy, and the earlier stages decide how much of yourself it costs and how much it shows.

## Dark forest (without spoiling it)

- Glow is the only number in this stage that points outward. Nothing says who might see it.
- Early hint: after the player first transmits, `firstContact()` already takes 3 kg away without a word. After the CORE is running, small unexplained losses like that could follow periods of high glow. The player learns on their own that being bright brings visits.
- The player chooses between running hot (fast, bright) and running quiet (slow, careful, using every earlier stage). Hiding takes effort. Being seen happens for free.
- Multiplayer later: glow can be what another player's station sees. Other players' glow can show up as faint changes in your own numbers, never as a label.

## Energy ledger notes

- Feeding 1 g: `S.mass -= 0.001` and `S.kj += 100` (or `S.core += 100` while it is still heating). Exact.
- Glow needs its own bucket (say `S.out`), and it has to be in the ledger sum. Heat that leaves the station is moved, not destroyed.
- CORE cooling goes: CORE to the engines (Energy), the rest to the VENT (glow). Never to nowhere.
- **Found in the prototype, not changed:**
  - `firstContact()` does `S.mass -= 3; C0 -= 3e5`. That changes the constant total, so 300,000 Energy leaves the ledger. It should move into an outside bucket (like `S.out` or a "taken" store) so the total stays fixed.
  - `payDeficit()` can push `S.core` below zero if Energy runs out. That needs a floor, or the cost should come from somewhere else.
  - With `CORE_CAP = 10`, 10,000° is only 100,000 Energy, which is 1 kg of waste. The CORE would light during the thermal stage. `CORE_CAP` probably needs to be much larger, sized to roughly the total waste of the first three stages.

## Why it's minimal

- Three machines, and one of them (CORE) already exists. One button and two sliders in total.
- One new number on screen: Glow. Everything else (kg, Energy, Temperature) the player already reads.
- No new resource types and no new rules for energy. The stage is just the old rule (energy is conserved and lost heat goes somewhere) followed to its end.
- The depth comes from rules the player already knows, meeting each other: engines between hot and cold sides, steady feeding, rhythm. Nuclear adds one hot thing and one way out, and the old machines do the rest.
- Cut on purpose: a "listener" machine, a "shade" machine, any shop of nuclear upgrades. Glow and silent losses carry the dark forest idea on their own.

## On-screen footprint (at its biggest)

All four stages share one page, so nuclear stays small and narrow, about the width of the flywheel box, stacked in the same column under it.

| Box | Lines of text | Buttons / sliders |
|---|---|---|
| CORE | 2 (Status, Temperature). The "Needs 10,000°" row goes away once it is running. | 0 |
| PRESS | 1 (title) | 1 button ("feed 1 g"), later 1 slider in the same row |
| VENT | 1 (Glow) | later 1 slider |
| **Total** | **about 4 lines plus 3 small titles** | **1 button, 2 sliders** |

- No new rows in the resources area: kg and Energy already show there, with their per-second rates.
- The CORE-to-flywheel link reuses the flywheel's existing Heat flow slider. It adds no new control.
- No graphics. Glow is a number, and silent losses show up only in kg.
- Roughly 10–12 lines of screen height in total, less than the furnace stage.

## Open questions for the designer

1. What is Energy for in the end? The stage needs a large final use: sending a signal, hiding the station, leaving, or something else.
2. Is glow the right word, and should the player see it as a number, or only notice its effects?
3. When should the CORE box appear: at the start of nuclear, or earlier (warm and broken) as a long-running mystery?
4. Should rolling the ball into the CORE be the knowledge gate, or should the PRESS just appear when the CORE starts running?
5. What sets the right `CORE_CAP`, so the CORE lights after electrical and not during thermal?
6. Can kg ever come back (from derelict stations, or from other players), or is 10,000 kg a hard ceiling for the whole game?
7. Should high glow cause losses in single player, or only once multiplayer exists?
8. Is a station allowed to lose mass to outside at all, or does it break "nothing created or destroyed"? (This decides how `firstContact()` gets fixed.)
