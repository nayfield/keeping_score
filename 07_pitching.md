# Lesson 7: Pitcher Lines

Every pitcher who appears in a game gets their own line in the pitcher section of the scorecard. That line summarizes their entire outing: how many innings they threw, how many hits and runs they allowed, and whether they earned a decision.

## The pitcher section

At the bottom of most scorecards, you'll find a grid like this:

```
PITCHERS        | IP  | H | R | ER | BB | K  | HR | Decision |
----------------|-----|---|---|----|----|----|----|---------:|
                |     |   |   |    |    |    |    |          |
                |     |   |   |    |    |    |    |          |
                |     |   |   |    |    |    |    |          |
```

Fill in one row per pitcher. Some scorecards also track pitch count and strikes.

## Innings pitched (IP)

IP is recorded in thirds. Each out counts as one-third of an inning.

| Outs recorded | Written as |
|---------------|-----------|
| 1 out | 0.1 |
| 2 outs | 0.2 |
| 3 outs (full inning) | 1.0 |
| 1 inning + 1 out | 1.1 |
| 4⅓ innings | 4.1 |
| 7 full innings | 7.0 |

> Note: `0.1` means "one-third of an inning." It does not mean one-tenth. The denominator is always 3.

### When a pitcher is removed mid-inning

If a pitcher leaves with runners on base, the outs they record count for their IP. The runs those stranded runners eventually score may or may not count as *earned* runs for that pitcher — see [Lesson 8](08_earned_unearned.md).

Mark the substitution on the scorecard by drawing a line across the columns after the last batter the pitcher faced.

## Hits allowed (H)

Count the hits that occurred while this pitcher was on the mound. Errors do **not** count as hits.

## Runs and earned runs (R / ER)

- **R** = all runs that scored while this pitcher was pitching (regardless of cause)
- **ER** = only the earned runs (no errors, no passed balls in the chain of events — see Lesson 8)

## Walks (BB) and strikeouts (K)

Count from your play-by-play in the main grid. Intentional walks count toward BB total; some scorecards separate `IBB`.

## Pitcher decisions: Win, Loss, Save

### The Win (W)

The winning pitcher is the pitcher who was pitching when their team took the lead for the last time, *provided that lead is maintained through the end of the game*.

Rules:
- A starting pitcher must pitch at least 5 innings to be eligible for a win (in most standard scorekeeping; the official rules have nuances)
- If the starter leaves before 5 innings, the official scorer designates the most effective reliever as the winner
- Only one pitcher per team can get a win

### The Loss (L)

The losing pitcher is the pitcher who was pitching when the opposing team scored the run that proved to be the winning run. It's the run that put them ahead for good.

### The Save (SV)

A save is awarded to a relief pitcher who finishes the game for the winning team and meets one of these conditions:
1. Entered with a lead of three runs or fewer and pitched at least one inning
2. Entered with the potential tying run on base, at the plate, or on deck
3. Pitched at least three effective innings (regardless of score)

A pitcher cannot receive both a win and a save.

### The Hold (HLD or H)

An unofficial (but widely tracked) stat for a relief pitcher who:
- Enters with his team in the lead
- Records at least one out
- Leaves without surrendering the lead
- Does not qualify for the save

Mark it in the notes column.

### Blown Save (BS)

When a pitcher enters in a save situation and allows the tying or go-ahead run. Note `BS` in the decision column.

## Pitch count (optional but valuable)

Many serious scorers track pitch count — just make a tally mark for each pitch in the pitcher's row or in a margin column. Some also track **balls and strikes** separately.

A pitcher who reaches 100 pitches is a notable moment in any game; having this data at your fingertips makes you a sharper observer.

## Example pitcher section, filled in

```
PITCHERS        | IP  | H | R | ER | BB | K  | Decision |
----------------|-----|---|---|----|----|----|----------|
Anderson        | 6.2 | 7 | 3 |  3 |  2 |  8 | W        |
Murphy          | 0.1 | 0 | 0 |  0 |  0 |  1 | —        |
Chen            | 2.0 | 1 | 0 |  0 |  1 |  2 | S        |
```

Reading this: Anderson started and went 6⅔ innings, allowing 7 hits, 3 earned runs, 2 walks, 8 strikeouts, and got the win. Murphy got one out in relief. Chen closed it out with a two-inning save.

---

Next: [Lesson 8 — Earned vs. Unearned Runs →](08_earned_unearned.md)
