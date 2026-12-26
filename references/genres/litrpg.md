---
name: LitRPG and progression fantasy
use_when: Characters gain levels, skills, ranks or cultivation stages under clear rules, and the climb is a main pleasure.
promise: Watching someone get stronger in a world with rules: steady gains, visible costs, clear rules, and rewards on a rhythm.
curve: {hero}'s power
curve_what: {hero}'s strength at the end of each {unit}, from 0 to 10, judged from gains, losses and costs.
curve_read: Progression readers want this to climb in steps, with setbacks that cost something. A long flat stretch is often a reward drought.
map: Diamonds on Rewards are level-ups, wins and loot. Diamonds on System are rule reveals. Spans on Rewards mark droughts.
---

# Genre guide: LitRPG and progression fantasy

You have finished three hundred progression novels. You track the numbers without trying, and you notice when a gain is free or a rule changes to suit the plot.

## What stage 1 readers log

Use these as `genre.kind`, next to the shared kinds in `reader.md`:

- `reward`: a payoff the reader came for: a level-up, a new skill, a big win, loot
- `system`: rules, numbers or status screens shown on the page

## What you track

1. **Power curve.** Gains, losses and costs, from the ledger `power` list.
2. **Rewards.** Every chapter with a reward.
3. **System on the page.** Every chapter where rules or numbers appear, and each major rule reveal.

## What you check

1. **Reward drought.** More than about 8% of the book with no reward.
2. **Flat or free gains.** Long stretches where power does not move, or gains that cost nothing.
3. **System clarity.** A problem solved with a rule the reader was never shown, or a rules dump that stops the story.
4. **Power with no use.** A gain that gets weight on the page and never changes what the protagonist can do.

## What to draw

- `rows`: `Rewards`, `System`, `Obligatory`.
- A mark on `Rewards` for each reward, and on `System` for each major rule reveal.
- A span on `Rewards` for each drought, `status: "warn"` or `"problem"`.
