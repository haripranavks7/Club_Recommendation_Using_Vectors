# VIBE//VECTOR — Maths Behind the Club Match

## 1. The seven preference values

The website asks each student to score seven areas from **1 to 10**:

1. Tech
2. Creative
3. Language
4. Physical activity
5. Time load
6. Competition
7. Collaboration

These seven numbers become a **vector** — a compact mathematical description of a student's interests.

Example:

`You = [8, 6, 5, 4, 7, 6, 8]`

Every club also has a seven-value vector. For example:

`IEEE Robotics = [10, 5, 2, 6, 8, 8, 8]`

## 2. Why the website centres the values

The number **5** is treated as neutral. Before comparing vectors, the website subtracts 5 from each preference:

`centred value = slider value − 5`

So a score of 10 becomes +5, 5 becomes 0, and 1 becomes −4.

This is important because it tells the system whether a student is actively drawn toward or away from each area. A highly creative and language-focused profile therefore points in a different direction from a tech and competition-focused profile.

## 3. Dot product — shared strength

The dot product multiplies matching preferences and adds them together:

`dot product = (u₁ × c₁) + (u₂ × c₂) + ... + (u₇ × c₇)`

It answers: **how much do the two profiles overlap overall?**

If both a student and a club are strong in a category, that category contributes positively. Opposing preferences reduce the total. The website displays this calculation in the **Dot Product** card.

## 4. Magnitude — how strong is the signal?

Magnitude is the length of a vector:

`magnitude = √(x₁² + x₂² + ... + x₇²)`

It measures how strongly defined a profile is. Values close to neutral create a smaller magnitude; strong likes and dislikes create a larger one.

## 5. Cosine similarity — the final match score

The site ranks clubs using **centred cosine similarity**:

`similarity = dot(centred student, centred club) ÷ (magnitude student × magnitude club)`

This compares the *direction* of the two vectors, not simply whether one vector has bigger numbers.

- **1.0** = almost the same direction
- **0** = no meaningful relationship
- **Negative** = opposing preferences

The value is presented as the visible match percentage and used to sort the club recommendations.

## 6. Why different inputs produce different top clubs

Because the comparison uses directions around the neutral midpoint, the top club changes as the student's interest pattern changes:

| Example preference pattern | Likely recommendation type |
| --- | --- |
| High tech and competition | IEEE Robotics or Tech Researchers |
| High creative and language | Literary Club or Fine Arts Club |
| High physical activity and collaboration | NCC or Dance Club |
| High business, time load and competition | Entrepreneurship Cell |
| High language and collaboration | MUN Society |

## 7. What the graphs mean

### Coordinate graph

The live graph plots **Tech** on the horizontal axis and **Creative** on the vertical axis. The silver line represents the student; the gold line represents the current best-matching club.

### Seven-axis radar graph

The radar graph compares all seven preferences at once:

- **Silver shape:** student vector
- **Gold shape:** recommended club vector

When the two shapes overlap closely, the cosine match is higher.

## Summary

VIBE//VECTOR does not choose a club randomly. It turns preferences into seven-dimensional vectors, recentres them around a neutral point, measures overlap with a dot product, accounts for intensity with magnitude, and uses cosine similarity to rank every club by directional fit.
