# Lesson 9: Scoring a Full Half-Inning, Step by Step

Let's walk through a complete top half of an inning together, narrating each play and showing exactly what to write. This is the lesson where everything comes together.

## The setup

**Team:** Visitors (batting in the top of the 3rd)  
**Score:** Visitors 0, Home 2  
**Lineup positions in the order:** We're picking up mid-lineup

| Slot | Player | Position |
|------|--------|----------|
| 4 | Williams | 3B |
| 5 | Garcia | LF |
| 6 | Patel | 1B |
| 7 | Kim | RF |
| 8 | Okafor | C |
| 9 | Torres | 2B |

**Pitcher on the mound:** Harris (for the home team)

---

## Play by play

### Batter 4 — Williams (3B)

**Play:** Williams works a full count, then draws a walk.

**What to write:**
```
+----------+
|    2     |
|   / \    |
|  3   1—  |
|   \ /    |
|   BB     |
+----------+
```
Draw the path from home to first. Write `BB`.

---

### Batter 5 — Garcia (LF)

**Play:** Garcia hits a sharp grounder to the second baseman. The second baseman (4) throws to the shortstop (6) who steps on second, then fires to first (3) — a 4-6-3 double play.

Williams is retired at second. Garcia is retired at first.

**Williams's cell (already started from his walk):**
```
+----------+
|  4-6 ①  |   ← retired at 2nd on the DP; out 1
|   / \    |
|  3   1—  |   ← (path already drawn from BB)
|   \ /    |
|   BB     |
+----------+
```

**Garcia's cell:**
```
+----------+
|    2     |
|   / \    |
|  3   1   |
|   \ /    |
| 6-3 ②   |   ← out 2; his part of the DP
+----------+
```

Write `GDP` or `DP` in Garcia's cell if you want the stat visible.

---

### Batter 6 — Patel (1B)

**Play:** Patel lines a single to right field.

**Patel's cell:**
```
+----------+
|    2     |
|   / \    |
|  3   1—  |
|   \ /    |
|   —      |
+----------+
```

---

### Batter 7 — Kim (RF)

**Play:** Kim hits a long fly ball to left. The left fielder drifts back, gets under it — and drops it. The official scorer rules it an error on the left fielder (E7). Patel, running on the play, reaches second. Kim reaches first.

**Patel's cell** (extends his story from the single):
```
+----------+
|  E72     |   ← advanced to 2B on E7
|   / \    |
|  3   1—  |
|   \ /    |
|   —      |
+----------+
```

**Kim's cell:**
```
+----------+
|    2     |
|   / \    |
|  3   1—  |
|   \ /    |
|   E7     |   ← reached on error by LF
+----------+
```

---

### Batter 8 — Okafor (C)

**Play:** With runners on first and second, Okafor hits a 3-2 pitch to deep left-center. It bounces off the wall. Patel scores from second. Kim scores from first. Okafor is held at second with a double.

**Patel's cell** (Patel scores — close the diamond):
```
+----------+
|  E72  8○ |   ← scored on Okafor's double (batter 8); home circled
|  /3   \  |
| ○3   1—  |   ← Patel scored; home plate circled
|   \ /    |
|   —      |
+----------+
```

**Kim's cell** (Kim advances to third, then scores — close the diamond):
```
+----------+
|   8  ○   |   ← scored on Okafor's double
|  /3\     |
|  ○3  1—  |
|   \ /    |
|   E7     |
+----------+
```

**Okafor's cell:**
```
+----------+
| =2       |   ← stands at 2B with a double
|   / \    |
|  3   1   |
|   \ /    |
| = 2RBI   |
+----------+
```

Write `2 RBI` or mark two tallies in the RBI column.

---

### Are those runs earned?

Two runs scored. Let's check:

- Patel reached on a **hit** — earned path
- Kim reached on **E7** — error path

**Reconstruction:** Remove Kim. Okafor's double would have scored Patel (on base via hit). Kim wouldn't have been on base to score.

**Result:** Patel's run = **earned**. Kim's run = **unearned**.

Harris is charged with: 2 R, 1 ER.

---

### Batter 9 — Torres (2B)

**Play:** Torres grounds out to the pitcher, who throws to first. 1-3. Out 3.

**Torres's cell:**
```
+----------+
|    2     |
|   / \    |
|  3   1   |
|   \ /    |
| 1-3  ③  |
+----------+
```

---

## End of the half-inning

**Inning summary:** 2 runs, 2 hits (Patel's single, Okafor's double), 1 error (E7), 1 walk (Williams), 2 LOB (none actually left — Okafor scored and Torres grounded out... wait, Okafor was on second when Torres batted, and Torres made the third out).

**LOB correction:** Okafor was still on second base when Torres made the third out. So **1 runner left on base** (Okafor).

**Tally at the bottom of the inning column:**

```
Inning 3: R=2, H=2, E=1, LOB=1
```

---

## Harris's pitcher line (after this inning)

Harris entered the 3rd already having pitched 2 innings. After the 3rd:

```
Harris | IP: 3.0 | H: 2 | R: 2 | ER: 1 | BB: 1 | K: 0
```

(Accumulated over the full game, of course — we're just showing this inning's contribution.)

---

## What you've just practiced

- Walk → `BB`, path to first
- Double play → two cells, two out numbers, linked play
- Single → `—`, path to first
- Error → `E7`, dashed path, affects earned run calculation
- Double with 2 RBI → `=`, full line in batter's cell, extending lines in scorer cells, closing diamonds
- Groundout for the final out
- Earned/unearned determination

---

Next: [Lesson 10 — Quick-Reference Cheat Sheet →](10_reference.md)
