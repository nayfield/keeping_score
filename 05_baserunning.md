# Lesson 5: Tracking Runners Around the Bases

A runner's journey doesn't always end in the same at-bat it began. A batter singles, then steals second, then scores on a wild pitch — three separate plays, all recorded in the **same cell** (the original single).

This lesson covers how to track runners through everything that happens after they reach base.

## The rule: one cell, one runner's whole story

Every time a player appears at the plate, they get one cell. That cell records not just how they reached base, but every base they touched and how they got there — no matter how many at-bats later it happens.

When you need to extend a runner's path, go back to their original cell.

## How to notate advancement

Draw the base path lines in sequence. Add a small notation near each base angle to show *how* the runner got there.

Common notations:

| Notation | Meaning |
|----------|---------|
| `—` or `1B/2B/3B` | Advanced on a hit (note the hit type or batter's number) |
| `SB` | Stolen base |
| `WP` | Wild pitch |
| `PB` | Passed ball |
| `E6` | Advanced on error (by the shortstop) |
| `BK` | Balk |
| `SAC` | Advanced on sacrifice bunt or sacrifice fly |
| Batter's lineup number | Most common — just note who was batting when the advance occurred |

The most efficient approach: when a runner advances on a hit, write the batting order number of the hitter in the cell corner near the base they advanced to. This links the stories together.

## Example: single, stolen base, scored on double

**Batter 2 singles in the 1st inning.** Draw the path H → 1B, write `—`.

```
Cell for Batter 2, Inning 1:
+----------+
|    2     |
|   / \    |
|  3   1—  |   ← reached 1B on single
|   \ /    |
|   —      |
+----------+
```

**Batter 2 steals second** while Batter 3 is at the plate. Go back to Batter 2's cell and extend the line, noting `SB`:

```
+----------+
| SB2      |   ← arrived at 2B via stolen base
|   / \    |
|  3   1—  |
|   \ /    |
|   —      |
+----------+
```

**Batter 4 doubles**, scoring Batter 2. Go back to Batter 2's cell, extend line to 3B and close the diamond at home. Note how he advanced (on batter #4's hit), and circle or shade the home plate corner:

```
+----------+
| SB2  4   |   ← 2B via SB, 3B on Batter 4's double
|   /4 \   |
|  ○3   1—  |   ← scored; home plate circled (○)
|   \ /    |
|   —      |
+----------+
```

## Stolen bases

When a runner steals, note `SB` next to the base stolen in the runner's cell. If they're caught stealing, write `CS` and note the fielding play (e.g., `CS 2-6` means catcher threw to shortstop to make the tag at second).

A caught stealing is an **out** — add a circled out number in the runner's cell, not the current batter's cell (since the batter isn't out).

```
+----------+
|  CS ②   |   ← caught stealing 2nd; this runner is out 2
| 2-6/ \   |
|  3   1—  |
|   \ /    |
|   —      |
+----------+
```

## Sacrifices

**Sacrifice bunt:** The batter is out (write `SAC` and the fielding play with a circled out number in the *batter's* cell), but the runner advances. Go to the runner's cell and extend the path, noting `SAC`.

**Sacrifice fly:** Same concept. The batter is out on a fly ball (`SF F7` in the batter's cell), but a runner tags and scores. Close the runner's diamond and circle home.

The key distinction: a sacrifice is still an **out for the batter**, but it doesn't count against the batter's official at-bat total for batting average purposes. Mark this clearly in the batter's cell so you remember when tallying.

## Wild pitches and passed balls

If a runner advances on a wild pitch, go to the runner's cell and extend the path with `WP`. If it's a passed ball (the catcher's error in judgment), write `PB`.

```
+----------+
|  WP 2    |   ← advanced to 2B on a wild pitch
|   / \    |
|  3   1—  |
|   \ /    |
|   —      |
+----------+
```

## Balks

A balk advances all runners one base. In each affected runner's cell, extend the path and write `BK`.

## Fielder's choice advancement

Sometimes a runner is forced or thrown out at a base, but another runner advances because the defense chose to retire someone else. Note how each runner moved independently in their own cell.

## Keeping track of who's where

As the inning develops, it helps to keep a mental (or physical) note of who's on which base. Some scorers draw a small sidebar mini-diamond in the margin to track the current baserunner situation between pitches. You'll develop your own shortcuts.

---

Next: [Lesson 6 — Special Situations →](06_special_situations.md)
