# Lesson 6: Special Situations

Baseball invents chaos. Here's how to handle the plays that don't fit neatly into "out" or "hit."

## Fielder's Choice (FC)

A fielder's choice occurs when a fielder with the ball chooses to retire a baserunner rather than the batter. The batter reaches first base safely — but there was no hit.

**In the batter's cell:** Write `FC` and note the play on the runner who was retired.

```
+----------+
|    2     |
|   / \    |
|  3   1—  |
|   \ /    |
|   FC     |   ← batter reached on FC
+----------+
```

**In the retiring runner's cell:** Write the fielding play with a circled out number.

```
+----------+  (original runner's cell)
|    2     |
|  5-2 ①  |   ← thrown out at 2nd: 5 to 2
|  3   1—  |
|   \ /    |
|   —      |
+----------+
```

**Why it matters:** A fielder's choice is not a hit. It doesn't count toward the batter's hit total. But the batter did reach base, which matters for tracking earned runs.

## Errors (E)

An error is scored when a fielder fails to make a play that, in the official scorer's judgment, an ordinary major league fielder would have made with ordinary effort. Two things happen:

1. The batter or runner reaches (or advances further than they should have)
2. The fielder is charged with an error

**Write:** `E5` (or whichever fielder number made the mistake) in the affected batter's or runner's cell.

```
+----------+
|    2     |
|   / \    |
|  3   1—  |
|   \ /    |
|   E6     |   ← reached on error by shortstop
+----------+
```

**Why it matters:** Errors are the key to the earned/unearned run distinction (covered in [Lesson 8](08_earned_unearned.md)). Mark every error clearly.

### Types of errors

| Situation | Note |
|-----------|------|
| Throwing error | Fielder's throw is wild (E5-throw, or just E5) |
| Fielding error | Fielder muffs the ball (E6) |
| Dropped foul pop | Batter gets new life (E2 if catcher drops it) |
| Error on advance | Runner advances extra base due to error; note E# in runner's cell for that base |

## Interference

| Symbol | Situation |
|--------|-----------|
| `CI` | Catcher's interference (batter awarded first) |
| `OI` | Offensive (batter's side) interference — runner called out |
| `DI` | Defensive interference |

Catcher's interference is the most common: the catcher's mitt makes contact with the bat before the swing is complete. The batter is awarded first base. Write `CI` in the batter's cell and draw the path to first.

## Obstruction

**Obstruction (OB):** A fielder without the ball impedes a baserunner's progress. The runner is awarded the base they would have reached without the interference.

Write `OB` in the runner's cell at the base they were awarded.

## Double plays and force plays

A double play involves two outs on the same play. In the first batter/runner's cell, write the fielding sequence and out number `①`. In the batter's cell, continue the sequence and add `②`.

Example: **4-6-3 double play** with a runner on first.

**Runner's cell (Batter 1, on first):**
```
+----------+
| 4-6  ①  |   ← retired at 2nd
|  3   1—  |
|   \ /    |
|   —      |
+----------+
```

**Batter's cell (Batter 2, at plate):**
```
+----------+
|    2     |
|   / \    |
|  3   1   |
|   \ /    |
| 6-3  ②  |   ← thrown out at first to complete DP
+----------+
```

**The GDP (Grounded into Double Play):** Mark `GDP` in the batter's cell if you want the stat visible at a glance.

## Substitutions: pinch hitters and pinch runners

When a pinch hitter bats for someone, they take that player's spot in the lineup. In the scorecard:

1. Cross out or bracket the original player's name in the lineup
2. Write the substitute's name below it
3. Continue recording in the same row — the substitution is in the same lineup slot

For a **pinch runner**, the same applies: cross out the runner's name, write the pinch runner's name, and continue recording in the same cell/row.

Mark the substitution clearly — a common convention is `PH` or `PR` next to the new player's name.

```
3. J. Smith   [crossed out]
   M. Jones   PH    | ...cell continues...
```

## Relief pitchers

When a new pitcher comes in, draw a horizontal line across the scorecard at the batter who faced the new pitcher. Write the new pitcher's name or number below the line.

Track which pitcher faced which batters — this matters a great deal for pitcher decisions and earned runs.

## The infield fly rule

If the umpire calls the infield fly rule, the batter is out automatically — regardless of whether the fielder catches the ball. Write the fielding play as if the ball were caught (e.g., `P5`) and add `IFF` to the cell.

```
+----------+
|    2     |
|   / \    |
|  3   1   |
|   \ /    |
| P5 IFF①  |
+----------+
```

Runners may still advance at their own risk, so track their movement in their own cells if they do.

---

Next: [Lesson 7 — Pitcher Lines: IP, ER, and Decisions →](07_pitching.md)
