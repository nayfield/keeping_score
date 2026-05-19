# Lesson 8: Earned vs. Unearned Runs

This is the most conceptually demanding part of scorekeeping, and the one most beginners skip. It's worth learning because it's the only way to properly complete a pitcher's line — and because understanding it makes you a more precise observer of the game.

## The core question

**Would this run have scored if the defense had played perfectly?**

If yes: **earned run**.  
If no — if an error or passed ball kept the inning alive or put the runner on base in the first place: **unearned run**.

The pitcher's ERA (Earned Run Average) is based only on earned runs. Unearned runs are charged to the team's defense, not the pitcher.

## The mental reconstruction

To determine whether a run is earned, you reconstruct the inning *as if no errors or passed balls had occurred*:

1. Remove from the inning every batter who reached base solely due to an error or passed ball
2. Remove any additional bases runners gained due to an error or passed ball
3. Add outs for every opportunity the defense should have had (the dropped ball, the muffed grounder)

Then ask: if you replay the inning with those corrections, would the run still have scored?

## What causes unearned runs

| Event | Effect on earned run calculation |
|-------|----------------------------------|
| Fielding error | The batter/runner it benefited is "reconstructed out"; runs they subsequently score are unearned |
| Throwing error | Same — if the error allowed a runner to advance, extra bases and resulting runs are unearned |
| Passed ball | Treated like an error on the catcher for earned run purposes |
| Wild pitch | Does **not** affect earned run status — wild pitches are charged to the pitcher |
| Error extends inning | All subsequent runs in that extended portion may be unearned |
| Error on would-be third out | Every run that scores after the "should-have-been" third out is unearned |

> **Wild pitch vs. passed ball:** A wild pitch is the pitcher's fault — it counts against earned runs if a run results. A passed ball is the catcher's fault — it does not. The scorer must decide which it is.

## Step-by-step example

**Inning scenario:**

1. Batter 1: grounds out (5-3) — **Out 1**
2. Batter 2: singles
3. Batter 3: grounds to short — shortstop **boots it** (E6); Batter 2 goes to third, Batter 3 reaches first
4. Batter 4: singles — Batter 2 **scores**, Batter 3 goes to third
5. Batter 5: fly out (F8) — **Out 2**
6. Batter 6: singles — Batter 3 **scores**, Batter 4 goes to second
7. Batter 7: grounds out (4-3) — **Out 3**

**Two runs scored. Are they earned?**

**Reconstruction:**

Remove Batter 3, who reached only because of E6. In the reconstructed inning:
- Batter 1: out 1
- Batter 2: singles
- Batter 3: would have been **out 2** (the E6 is reconstructed as an out)
- Batter 4: singles — but now Batter 2 is only at first or second (he can't have advanced to third on a play where Batter 3 was out)
- Batter 5: fly out — **out 3**

The inning ends after Batter 5. Neither run scores in the reconstruction.

**Result:** Both runs are **unearned**. The pitcher is charged with 2 runs (R) but 0 earned runs (ER).

## The "third out" rule

This is the subtlest part: when an error occurs on what would have been the **third out**, every run scored on every subsequent batter is unearned — because those plate appearances shouldn't have happened.

If Batter 5's fly ball in the example above had been dropped (another error), making it Batter 5's error — and then Batter 6 and Batter 7 both scored — those two runs would be unearned because the inning should have ended.

## Notation on the scorecard

When an error occurs, many scorers add a small asterisk (*) or bracket the runners affected by it. Some draw a dotted line (instead of solid) for paths that result from errors, so they can visually reconstruct the inning later.

A practical convention:

- **Solid lines** = earned paths (hit, walk, HBP, wild pitch)
- **Dashed lines** = paths that resulted from errors or passed balls

At the end of the inning, count runs with solid paths back to home = earned. Runs with any dashed segment = unearned (unless they would have scored anyway in reconstruction).

## When to call it ambiguous

Sometimes reconstruction is genuinely unclear — a run might or might not have scored with perfect defense depending on small judgment calls. In those cases, use your best judgment and mark the run as earned when uncertain. The official scorer will ultimately make the call; your job is to track enough information to reason about it.

## Passed ball vs. wild pitch: the scorer's judgment

This is one of the most debated calls a scorer makes. The standard:

- **Wild pitch:** The pitch was so errant that an ordinary catcher, with ordinary effort, could not have caught it
- **Passed ball:** An ordinary catcher should have handled it

When in doubt watching a live game, see how the official scorer rules before committing to your scorecard.

---

Next: [Lesson 9 — Scoring a Full Half-Inning, Step by Step →](09_full_inning.md)
