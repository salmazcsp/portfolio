---
layout: post
title: 3.01 Variables and Assignments
description: Model a UESL game maker with variables, types and assignments in Python and College Board pseudocode.
categories: [Python, Variables-and-Assignments]
lesson_language: Python
lesson_topic: Variables-and-Assignments
lesson_source: APCSP
lesson_type: lesson
assignment_name: 3.1 Variables and Assignments
codemirror: true
microblog: true
assignment: true
author: Adhvay Iyer, Ishan Shrivastava, Rohan Chandra
permalink: /python/variables
---


## Popcorn

```python
stars = 8
checkpoint_stars = stars
stars = stars + 4
print(stars)
print(checkpoint_stars)
```

Prediction: `12`, then `8`.
Actual output: `12`, then `8`.

The two values differ because `checkpoint_stars` copied the value of `stars` at the moment of assignment (8). Reassigning `stars` to 12 afterward did not update the checkpoint.

## MCQ

1. A player tag is `"007"`. Best type? **B** (string, which keeps the leading zeros)
2. After `stars ← 8`, `checkpoint ← stars`, `stars ← 12`, what is `checkpoint`? **A** (8)
3. Which AP operator assigns a value? **C** (`←`)
4. When does a previously stored total change? **B** (when it is reassigned or recalculated)

`MCQ 3.1: 4/4 | answers: B,A,C,B`

## Homework

```python
game_name = "Mario Bros"
reduced_motion = True

level1_stars = 12
level2_stars = 18
level3_stars = 10

total = level1_stars + level2_stars + level3_stars

print(game_name)
print(reduced_motion)
print("Original total:", total)

bonus = 5
level2_stars = level2_stars + bonus

print("Stored total after bonus (not recalculated):", total)

total = level1_stars + level2_stars + level3_stars
print("Recalculated total:", total)
```

Prediction: `Mario Bros`, `True`, `40`, `40`, `45`.
Actual output:

```text
Mario Bros
True
Original total: 40
Stored total after bonus (not recalculated): 40
Recalculated total: 45
```

The stored total stays 40 after the bonus because `total` holds a result, not a live formula. It only changes to 45 when I reassign it with the sum.

## Tests

### Test 1: bonus of 5

Prediction: original/stored total `40`, updated total `45`.
Actual output: `40`, `40`, `45` (see the Homework section above).
Explanation: the bonus raised level two from 18 to 23, but the total only updated after recalculation.

### Test 2: bonus of 0

Everything is initialized again here, so no old values carry over.

```python
level1_stars = 12
level2_stars = 18
level3_stars = 10

total = level1_stars + level2_stars + level3_stars
print("Original total:", total)

bonus = 0
level2_stars = level2_stars + bonus
print("Stored total after bonus:", total)

total = level1_stars + level2_stars + level3_stars
print("Recalculated total:", total)
```

Prediction: all three totals are `40`.
Actual output:

```text
Original total: 40
Stored total after bonus: 40
Recalculated total: 40
```

Explanation: a bonus of 0 adds nothing, so the recalculated total matches the original.

## Design Thinking

- **Player need:** Some players need to reduce screen motion because of nausea or epilepsy, or simply because they don't like it.
- **Goal:** Give players a real option to turn screen motion off.
- **Setting considered:** A setting that turns screen motion on or off.
- **Prototype:** A Boolean variable, `reduced_motion = True`.
- **Test or revision:** I would revise it to offer several levels of motion instead of a plain on/off switch.
- **Why it should be a player choice:** Motion is a preference and sometimes a medical need, so players should decide for themselves.
- **Peer playtest:** (Fill this in with real feedback from a classmate: their name, what confused them or what they needed, what you changed, and the result of retesting.)