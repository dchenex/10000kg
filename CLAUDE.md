# 10,000kg — working rules

Game-wide rules for anyone (human or Claude) changing this repo. The full design lives in the claude.ai Project "10,000kg". Only rules that affect the whole game belong here.

## Words on screen
- **Use simple terms.** Plain words, never symbols or jargon. "Temperature", not "T". Degrees (°), not "K". "Spin", not "ω". "Energy", not "kJ".
- **Every button shows what it would give** before it is pressed.
- **Green for + values, red for − values.**
- **No repeated information.** Each fact appears once on the page.

## Look
- Universal Paperclips style: one plain web page, black text on white, light mode only.
- Text only, except very simple graphics for later mechanics.
- **Every machine is its own bordered box.** Each border hides a resonance word as notches in the bumper alphabet. A machine's upgrades and automation live inside its box.
- No tabs. Anything that has appeared stays on the page.
- **Fixed button sizes:** a button never resizes or shifts because its text changes. A machine may grow and rearrange its buttons when it gains new functionality. New machines appear below or to the right of existing ones.
- Each machine shows the kg built into it in small text in its corner.
- Once any automatic machine is on, each resource shows its + or − per second.

## Pacing
- The game starts with one button (chop wood). Introduce one element at a time; each appears only after the previous one is used.

## Costs
- **Every machine costs both Energy and kg.** Similar machines cost the same kg.

## Temperature
- Starts at 0°, best at 100°, and always cooling toward 0°.

## Energy accounting
- Energy is conserved. Every action moves energy or mass between buckets; nothing is created or destroyed. 1 kg = 100,000 Energy.
- Lost heat and drained Energy go into the CORE store, never nowhere.
- Keep the ledger check passing: (mass + wood) × 100,000 + Energy + all stored energy = constant.
