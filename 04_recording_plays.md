# Lesson 4: Recording Plays Ball by Ball

Now we put symbols inside the cell diamond. This is where scorekeeping becomes visual: by the end of each at-bat, the cell tells the whole story of that plate appearance.

## The cell diamond, again

```
+----------+
|    2     |
|   / \    |
|  3   1   |
|   \ /    |
|    H     |
+----------+
```

- The path from **H to 1** represents reaching first base
- The path from **1 to 2** represents advancing to second
- The path from **2 to 3** represents advancing to third
- The path from **3 to H** (closing the box) represents scoring

You draw lines along these paths as a runner advances.

---

## Outs

### Groundout (6-3)

Write the play in the lower portion of the cell. Add a circled out number.

```
+----------+
|    2     |
|   / \    |
|  3   1   |
|   \ /    |
| 6-3  ①  |
+----------+
```

### Fly out (F7)

```
+----------+
|    2     |
|   / \    |
|  3   1   |
|   \ /    |
| F7   ②  |
+----------+
```

### Strikeout swinging (K)

```
+----------+
|    2     |
|   / \    |
|  3   1   |
|   \ /    |
|  K   ③  |
+----------+
```

### Strikeout looking (backward K)

```
+----------+
|    2     |
|   / \    |
|  3   1   |
|   \ /    |
| ꓘ    ①  |
+----------+
```

---

## Singles

Draw a line from H toward 1B. Write the hit symbol near the bottom.

```
+----------+
|    2     |
|   / \    |
|  3   1—  |   ← line stops at 1B
|   \ /    |
|   —      |   ← hit symbol
+----------+
```

---

## Doubles

Draw a line from H to 1B to 2B.

```
+----------+
|   =2     |   ← line ends at 2B, hit symbol here
|   / \    |
|  3   1   |
|   \ /    |
|          |
+----------+
```

---

## Triples

Line goes H → 1 → 2 → 3.

```
+----------+
|    2     |
|   /≡\    |
| ≡3   1   |   ← line reaches 3B, ≡ symbol here
|   \ /    |
|          |
+----------+
```

---

## Home runs

The batter touches all four bases — draw the complete diamond path and mark it HR (or circle the 4 if you prefer that convention). Many scorers shade or fill in the whole diamond.

```
+----------+
|  [HR]    |
|  [   ]   |   ← full diamond drawn/filled
|  [   ]   |
|  [   ]   |
|   HR     |
+----------+
```

---

## Walks (BB) and Hit by pitch (HBP)

These are recorded the same way as a single for movement purposes — draw the path to 1B and write the symbol.

```
+----------+
|    2     |
|   / \    |
|  3   1—  |
|   \ /    |
|   BB     |
+----------+
```

---

## Errors (E)

The batter reaches base on an error — draw the path to first but write `E` followed by the fielder's number. This matters later when you calculate earned vs. unearned runs.

```
+----------+
|    2     |
|   / \    |
|  3   1—  |
|   \ /    |
|   E6     |
+----------+
```

---

## Advancing on someone else's at-bat

When a runner on base advances because of a hit, walk, or any other play, you extend their line in *their* original at-bat cell — not the current batter's cell. The current batter's cell only shows what happened to *that batter*.

This is a critical concept. Each cell is the story of one plate appearance. When someone else bats and your runner moves, you go back to the runner's cell and extend the line.

---

## Runs scored

When a runner scores, close the diamond (draw the final line from 3B back to home) and **circle the home plate corner** of the diamond, or shade it in. This makes runs pop visually when you scan the card.

---

## Putting it all together: a three-batter sequence

Here's how three consecutive plate appearances might look:

**Batter 3:** Singles  
**Batter 4:** Doubles, scoring batter 3  
**Batter 5:** Strikes out swinging

**Batter 3's cell** (shows his path: reaches first, advances to third on the double, scores):
```
+----------+
|    2     |
|  /3\     |   ← line continues to 3B
|  3   1—  |   ← line from H to 1
|   ○/     |   ← diamond closed (scored); home circled
|   —      |
+----------+
```

**Batter 4's cell** (doubles — line goes H → 1 → 2; RBI noted):
```
+----------+
|   =2     |
|   / \    |
|  3   1   |
|   \ /    |
| = RBI    |
+----------+
```

**Batter 5's cell** (strikeout):
```
+----------+
|    2     |
|   / \    |
|  3   1   |
|   \ /    |
|  K   ③  |
+----------+
```

---

Next: [Lesson 5 — Tracking Runners Around the Bases →](05_baserunning.md)
