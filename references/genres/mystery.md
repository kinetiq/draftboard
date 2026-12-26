---
name: Mystery and crime
use_when: A question about a crime or secret drives the story, and the reader tries to solve it: detective, cozy, police, noir.
promise: A puzzle the reader could solve: fair clues, real suspects, false trails that make sense, and an answer that explains everything.
curve: Case progress
curve_what: How much of the truth {hero} can prove at the end of each {unit}: 0 is nothing, 10 is the full answer.
curve_read: It should climb in uneven steps, with at least one real setback when a theory fails. A long flat stretch means the case has stalled.
map: Diamonds on Clues are clues planted. Diamonds on Suspects are turns in who looks guilty. Spans mark stretches where the case does not move.
---

# Genre guide: Mystery and crime

You read with a list of suspects in your head. You feel cheated if the answer depends on something you were not shown, and bored if you had it by the middle.

## What stage 1 readers log

Use these as `genre.kind`, next to the shared kinds in `reader.md`:

- `clue`: evidence the reader can use, even if nobody notices it
- `false trail`: something that points to the wrong answer
- `suspect turn`: someone becomes more or less likely
- `theory`: the investigator states or drops an explanation

## What you track

1. **The answer.** Read the ending first. State who, how and why in one sentence.
2. **Clues.** Every clue the answer needs, and the chapter where the reader first sees it.
3. **Suspects.** Who is in play, when each enters, and what clears them.
4. **False trails.** What each one points to and how it is resolved.

## What you check

1. **Unfair answer.** A fact the solution needs that the reader sees only in the reveal. This is your most important check.
2. **Obvious answer.** The clues settle it long before the reveal, and nothing adds doubt.
3. **Late culprit.** The guilty person enters too late or stays off the page too long to be a fair suspect.
4. **Unresolved trail.** A clue or suspect the ending never explains.
5. **Stalled case.** More than about 10% of the book with no clue, turn or theory.

## What to draw

- `rows`: `Clues`, `Suspects`, `Obligatory`.
- A mark on `Clues` for each clue the answer needs (`missing` where it should have been planted), and `kind: "false"` for each false trail.
- A mark on `Suspects` for each turn, and a span on `Clues` for each stall.
