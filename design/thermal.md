# Thermal stage design (draft)

Owner: thermal stage agent. All numbers are placeholders. Code names refer to `prototype/index.html`.

## Goal

**Make Energy per g go up.** This is the number on the engine box (on the burn button before the engine arrives), out of a best possible 100. Under it sits one balance: keep heat going in equal to heat going out, so the furnace temperature holds where the best Energy per g is. Energy per g is the stage's number. The balance is how you raise it.

## Core loop

Chop wood, burn it, and turn its heat into Energy while wasting as little as you can. Every gram of wood holds 100 Energy, and the player always sees how many of those 100 they actually got. The loop never changes. Only the machine that turns heat into Energy gets better, and each better machine changes which settings give the most per gram. The question is always "how do I waste less?", never "how do I click more?".

## Hands-on: time the burn

Burning by hand is a timing move. The furnace's temperature rises and falls, and pressing **burn** at the moment it sits right at 100° gets the most Energy per g. Press too early or too late and more of the wood becomes heat instead. Nothing extra is created: you are only catching the top of the existing efficiency curve.

Auto burn is the lazy version. It burns whenever the furnace drops below its set temperature, so it lands near 100° but rarely right on it. A player paying attention always beats it a little, and a better engine makes that gap worth more. The burn button shows the Energy it would give right now, so the player can watch the number climb and fall and pick their moment.

## Progression

Each step appears only after the one before it is used. Thermal never has more than three boxes: **WOODPILE**, **FURNACE** and **ENGINE**.

1. **Open fire.** One button. 1 per g. The player learns that wood holds far more than they are getting.
2. **Furnace.** The fire goes inside. Temperature now matters: it rises as you burn, always cools toward 0°, and burning is cleanest at 100°. Then the saw, a feeder and auto burn, each inside its own box. Peak around 8 per g. *(This means retuning `eff()`, which currently peaks at 90. See the open questions.)*
3. **Engine.** This replaces the flywheel project. From here on, burning only makes heat in the furnace. The engine turns heat into Energy by moving it from the furnace (the hot side) to its own **cold side**. One rule covers every engine:
   - best possible share = (hot − cold) ÷ hot, using the shown degrees (0° is the true bottom, so the formula works directly)
   - the engine gets a fixed fraction of that best share (its **quality**)
   - the rest of the moved heat warms the cold side, and the cold side cools toward 0° by leaking heat to the CORE
   - one slider sets **heat flow**. More flow gives more Energy per second, but it warms the cold side, so each gram gives less. That is the power-against-waste choice.

   The engine is **rebuilt in the same box** through five models. Each rebuild is one project and changes one or two numbers. It never adds a button.

| Engine (inspired by) | Quality | What changes | What it teaches | Rough result |
|---|---|---|---|---|
| Beam engine (Newcomen) | 0.25 | tiny cold side that warms fast | run slow, or the cold side catches up with the hot side | hot 100°, cold ~60° → 10 of 100 |
| Condenser engine (Watt) | 0.35 | large cold side that cools quickly | a colder cold side matters as much as a hotter hot side | cold ~30° → 25 of 100 |
| Twin-stage engine (compound) | 0.5 | safe up to 200° (older engines leak heat to the CORE above 120°) | going hotter than the cleanest burn can pay overall; find the sweet spot | hot ~130°, cold ~30° → 38 of 100 |
| Hot-air loop (Stirling, with regenerator) | 0.7 | 30% of the waste heat returns to the furnace | waste can be reused; the best setting is a slow, steady flow | ~55 of 100 |
| Turbine with waste stage (combined cycle) | 0.85 | safe up to 1,000° | made for much hotter heat sources later | ~70 of 100 now, ~83 with nuclear heat |

Each figure is below its best possible share, so the Carnot-style limit always holds.

## Moment to moment

Early on, the player clicks to chop, add wood and burn, and watches the temperature. In the middle game they set three things: the feeder speed, the auto burn temperature and the engine's heat flow. Then they watch two numbers, the cold side temperature and **Energy per g**. A rebuild moves the sweet spot, so they have to tune again. They are optimizing Energy per gram of wood (efficiency) against Energy per second (power). Later stages ask for power, while kg are limited (wood comes out of the 10,000 kg), so efficiency always matters.

## Handing energy to mechanical

The engine puts its output straight into **Energy**. There is no new store and no new hand-off control. The mechanical factory spends Energy per second, so the engine's per-second figure is its power budget, and any engine model can run it. The cross-stage pull: **rebuilds 3 to 5 each need a part made by the mechanical factory** (a fitted cylinder, a regenerator, turbine blades). Mechanical gives thermal its next engine, and thermal gives mechanical more power. There is no new UI, just one extra cost line on the project.

## Staying worth tending in later stages

- **Mechanical:** the engine is the only power source, and better engines need factory parts. Every rebuild is a reason to go back and tune again.
- **Electrical:** electricity can **chill the cold side**. This uses Energy, and the chilled heat plus the Energy spent both go to the CORE. It only pays off with a good engine, so it is a real choice. Generators still run on engine output.
- **Nuclear:** the reactor replaces wood as the furnace's heat source. It is far hotter, so only the turbine's safe limit can use it, and the engine's quality still decides what share becomes Energy. The woodpile goes quiet, but the hot-to-cold loop remains the station's power and gets more important.

## Energy ledger notes

- Only one new store: **cold side heat** (`S.eng.cold`). Add it to the total in `tick()`. Engine output goes straight to `S.kj`. The regenerator's returned heat goes straight back into furnace heat in the same tick, so it needs no store.
- Losses go to the CORE: the cold side cooling, heat leaking above an engine's safe temperature, and with engines, the unclean part of a burn (smoke, `1 − eff`). The electrical chiller's heat and Energy also go there.
- Engine step per tick: `q` heat leaves the furnace, `w = q × quality × (hot − cold) ÷ hot` goes to Energy, `r × (q − w)` returns to the furnace, and the rest goes to the cold side. Moving heat only when hot > cold keeps the sum exact.
- Each rebuild costs Energy and kg (committed). The old engine's kg stays built into the box, and the corner kg adds up.
- Cutting the flywheel removes `S.fly` from the total, but `lift` (the ball) uses it. That is outside thermal, so it is flagged for the owner of the ball/chute.

## On-screen footprint (largest)

- **3 boxes** (WOODPILE, FURNACE, ENGINE), in one column about 310 px wide.
- **7 buttons, 2 sliders**: chop, saw, sharpen, add wood, burn, feeder, auto burn; the auto burn slider and the heat flow slider. The faster-feeder button can stay, which makes 8.
- **About 5 lines of numbers**: wood, Energy (shared), furnace temperature, wood inside, cold side temperature, Energy per g (shown on the engine box only, with "best possible").
- Thermal projects appear one at a time in the shared Projects column.

## Why it's minimal

One loop, one rule (hot minus cold over hot), one engine box rebuilt five times. Each engine changes a few hidden numbers, never the controls, so the depth comes from three settings interacting (burn temperature, feeder speed, heat flow) as the engine's numbers change. It recommends cutting the second furnace with its feeder and auto burn (one box and 4 or 5 buttons), because the engine's cold side does the second furnace's job. It also drops the flywheel, and with it the spin readout.

## Open questions for the designer

1. Should `eff()` be retuned so the furnace alone peaks around 8 per g (it is 90 now), so engines feel like the big step? And should the clean-burn curve be wider, so running hotter than 100° is a real trade-off and not a cliff?
2. Cut the second furnace and the flywheel as proposed? (The ball's `lift` would need a new source.)
3. Should engines need mechanical-made parts, or is that too tight a link between stages?
4. Late game: should the CORE (which holds all lost heat, aiming for 10,000°) become a hot side the engine can draw from, so lost heat is the final fuel?
5. What resonance word goes on the ENGINE border (for example STEAM)? It must be added to `WORDS`.
6. Should the box title show the model name ("ENGINE — CONDENSER"), or stay plain and let the numbers tell the story?
