# 10,000kg — working rules

Rules for anyone (human or Claude) changing this repo. The full design lives in the claude.ai Project "10,000kg".

## Words on screen
- **Use simple terms.** Plain words, never symbols or jargon. "Temperature", not "T". Degrees (°), not "K". "Spin", not "ω". "Energy", not "kJ".
- Labels stay short. Machine names may be in capitals (WOODPILE, FURNACE I).

## Look
- Universal Paperclips style: one plain web page, black text on white, light mode only.
- Text only, except very simple single-colour graphics for later mechanics (the ball chute, the recorder plot).
- **Every machine is its own bordered box.** Each border hides a resonance word as notches in the bumper alphabet (see `bumper-alphabet.md` in the Project).
- No tabs. Anything that has appeared stays on the page.
- Upgrades to a machine live inside that machine's box (the saw is part of the WOODPILE).

## Costs
- **Every machine costs both Energy and kg.** The kg is matter built into the machine; both move into committed infrastructure on the ledger. Show both: "800 Energy · 0.2 kg".
- **Similar machines cost the same kg** (both furnaces, both feed arms, every set of bumpers).

## Temperature
- Starts at 0°. Burning is most efficient at **100°**.
- Furnaces always cool toward 0°. The heat they lose flows into the broken CORE (never just disappears).
- Above 100° the temperature number turns gradually redder (full red by 200°). This is the only colour in the opening.

## Feedback
- Show what each burn produced: "Last burn: +23 Energy" in each furnace (and "Last fire" in the FIRE box).

## Pacing
- The game starts with one button (chop wood). Introduce one element at a time; each appears only after the previous one is used.
- Opening: chop wood → set fire → make furnace.

## Energy accounting
- Energy is conserved. Every action moves energy or mass between buckets; nothing is created or destroyed. 1 kg = 100,000 Energy.
- Keep the ledger check passing: (mass + wood) × 100,000 + Energy + all stored energy = constant.
