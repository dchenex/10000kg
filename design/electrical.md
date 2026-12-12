# Electrical stage — design draft

Stage 3 of 4 (thermal → mechanical → electrical → nuclear). Draft for the designer to accept, change or cut. All numbers are placeholders.

## Goal

**Make the station's number go up.** The number is **Energy**, as its "+ per sec" (already shown on the Energy row once automation runs). Electrical raises it by wasting less of the spin it is given, not by taking more spin. Each generator's button shows its share of that "+ per sec", so the player always sees what their pattern adds.

## Core loop

Spin from the engines (via the mechanical stage) turns a **generator**. The generator only turns spin into Energy where it has **contacts**, and it loses part of every turn as heat. The player arranges contacts in a row of 8 groups of 5, exactly like the chute's bumpers. When the row spells resonance words in the bumper alphabet, far less is lost. So the loop is: notice a pattern, copy it into a generator, watch the number go up, look for longer or better patterns.

## Hands-on: spell with your fingers

The contact row is clicked directly: each dot is a contact you place or lift. Each click plays the station's click sound, and when a group of five completes a letter that belongs to a word, the row's clicks fall into an even rhythm. When a whole word lands, the generator's number jumps.

The player plays the row a bit like an instrument, by ear as much as by eye. There is no word list and no "resonant" label, so finding a new word is a real discovery.

## From motion to electricity

- The generator draws from the flywheel's stored spin (`S.fly`), later from whatever engine mechanical connects to it.
- Each contact moves 1% of that stored spin per second. More contacts move more, but they also change what the row spells.
- Of what is moved, a share becomes Energy and the rest is heat sent to the CORE.
- There is no new resource. Generator output goes straight into Energy, so the page gets no new number.

## Patterns and resonance (four rules)

All the depth comes from four rules acting on each other:

1. **Contacts set the speed.** More contacts means more spin moved per second.
2. **Words set the loss.** The row is read with `readLayout()` and scored with `resonance()`. Loss = 40% ÷ (1 + resonance). No word gives 40%, ×1 gives 20%, ×2 gives 13%, ×3 gives 10%.
3. **A box's own word counts double.** A generator's border notches spell COIL (new entry in `WORDS`). COIL in that generator counts as ×2.
4. **A word works in one place at a time.** If two generators (or a generator and the chute) spell the same word, only the first one counts. A second generator therefore needs different words.

Contacts come from the same bumper stock as the chute (`S.stock`, "Bumpers ×5"), so they cost kg and Energy, and moving them between the chute and generators is a real choice.

### Worked example (flywheel holding 10,000 Energy of spin)

| Row (divisions I–VIII) | Contacts | Resonance | Moved per sec | To Energy | Heat to CORE |
|---|---|---|---|---|---|
| 7 random contacts | 7 | 0 | 700 | 420 | 280 |
| `TURN` = 01000 00110 10001 11000 | 7 | ×1 | 700 | 560 | 140 |
| `ONE TWO` (blank division IV) | 8 | ×2 | 800 | 693 | 107 |
| `COIL ONE` (blank division V) | 10 | ×3 (COIL ×2 + ONE) | 1,000 | 900 | 100 |

`COIL ONE` uses exactly 8 divisions, so it is the best this generator can do with known words. That is the kind of small "aha" the stage is built on: the longest phrase that fits, with your own word in it.

## How the player finds out (no tutorial)

- **Same marks, three places.** The contact row is drawn with the same short tick marks as the border notches (`marks()`, same spacing) and the chute. A player who looks closely sees that a border is a row of contacts.
- **The button tells the truth.** The generator's button always shows "+ per sec". Moving one contact changes it a little; completing a word makes it jump. Nothing says why.
- **Sound.** Each contact clicks as it passes (`click()`, timed like `hits()`). A random row sounds ragged; a word sounds like a rhythm, the same kind of rhythm the station played at start (`rhythm(NAME)`). The ear notices before the eye.
- **The chute primes it.** If the player already saw the chute say "resonant", the idea carries over. If not, the generator teaches it first and the chute makes sense later.

## Machines

Only two kinds, at most three boxes. Each is a bordered box with a hidden word, costs Energy and kg, and shows its kg in the corner.

| Box | Border word | What it has | Cost (placeholder) |
|---|---|---|---|
| GENERATOR I | COIL | one line of 40 contacts, one button "run: on/off" showing "+ per sec" | 10,000 Energy · 5 kg |
| GENERATOR II | COIL | same | 15,000 Energy · 5 kg (same kg) |
| GENERATOR III (nuclear era) | COIL | same | 22,000 Energy · 5 kg |

All three share the border word COIL, so rule 4 means only one of them can use it. The others must find other words.

## Storage and losses

- **No new store in the base design.** Spin is already stored in the flywheel; the generator moves it straight to Energy. Nothing is held in the generator itself, so the ledger total in `tick()` does not change.
- **Losses:** every generator loss goes to `S.core`. In `tick()`, per generator: `m = min(S.fly, contacts × 0.01 × S.fly × dt); S.fly -= m; S.kj += m × (1 − loss); S.core += m × loss;` Both halves use the same `m`.
- **Contacts** are bought as bumpers, which already add to `S.committed`.
- **If a JAR (battery) is added later** (see open questions), its charge must be added to the `tot` sum in `tick()`, and its slow leak must go to `S.core`.
- After building, ask the energy-ledger agent to check it.

## How it stays worth tending

- **Thermal still matters:** better engines make more spin, so generators have more to move.
- **Mechanical still matters:** the layout decides how much spin reaches each generator.
- **In nuclear:** amounts get huge, so the gap between 40% and 10% loss becomes the biggest number on the page. Each new nuclear machine brings a new border word. Because of rule 4, every new word frees up a better row for some generator. Each new machine is a reason to come back and rewrite the rows.

## On-screen footprint (at its biggest)

- **Boxes:** 3 (one per generator).
- **Buttons:** 3 (one "run" per generator). Contacts are clicked on the row itself, and bumpers are bought in the existing Projects slot.
- **Lines of text:** about 3 per box (title, contact row, button row), so about 9 lines in all, in one 310-pixel column.
- **New numbers:** one per box (the "+ per sec" on its button). No new resource row.

## Why it's minimal

One new kind of machine and no new resource. The bumper alphabet, the hidden words, the bumper stock and the click sound already exist. The four rules each fit in one sentence, and the puzzle comes from how they interact: speed against loss, your own word against shared words, one word in one place. There is no "resonant" label, no list of words found, and no extra screen. The player keeps their discoveries in their head, or on paper.

## Inspiration: Orb of Creation

What this stage borrows from the wizard incremental, and nothing more:

- **Patterns are combos.** In Orb of Creation, finding the right mix of spells is how you get ahead. Here a contact row is the combo, and the four rules are what make it combine: words stack (`ONE TWO` is ×2), your own word counts double, and the row has to fit in 8 groups. `COIL ONE` is the "found the combo" moment.
- **A clever row beats waiting.** Going from a random row to `COIL ONE` takes Energy from 420 to 900 per sec with the same spin, more than doubling the goal number. Thinking pays more than idling.
- **Active, not idle.** A row is never finished for good: each new border word, and rule 4, makes the player come back and rewrite their rows.
- **No hand-holding.** There is no word list, no "resonant" label and no hint text. Players find the depth at their own pace, by sound and by the number on the button.

It adds no machines, buttons or numbers. It only sets the tone for rules that are already here.

## Open questions for the designer

1. **JAR or not?** The brief asks for storage, but nothing in this loop needs it yet. I'd leave it out unless nuclear needs energy that arrives in bursts.
2. **Station name on a generator:** in the chute, `NAME` scores ×1 and starts first contact. Should spelling your own name on a generator also broadcast it? (That fits the dark forest idea: power lines carry your name.)
3. **Shared bumper stock** between the chute and generators: is that a good tension, or should contacts be a separate part?
4. **The five unused 5-bit codes** (`readLayout()` shows "?"): leave them as noise, or hide a secret in them?
5. **Is the word list fixed?** Adding the COIL border word means `WORDS` grows with each new machine. Should it ever include words that appear on no border?
6. **Should a word slowly lose its effect** (wear) to give the player more to tend, or is rule 4 enough? I'd say rule 4 is enough.
