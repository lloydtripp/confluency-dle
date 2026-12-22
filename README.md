# 🔬 Confluency

A daily cell biology guessing game. Each day you get a new stylized image of a
HEK293 culture at a random confluency — estimate the percentage of the dish
surface covered by cells.

**▶️ Play it live: https://lloydtripp.github.io/confluency-dle/**

## How to play

Use the slider to estimate the coverage percentage, then submit. Scoring is
based on how close your guess is:

| Error | Verdict | Score |
| --- | --- | --- |
| Within 5% | Excellent! | ≥ 90 pts |
| Within 10% | Great | ≥ 80 pts |
| Within 20% | Good | ≥ 60 pts |
| Within 30% | Fair | ≥ 40 pts |
| More than 30% | Keep practicing | < 40 pts |

One image per day, seeded from the date — everyone gets the same puzzle. It
resets at midnight local time.

## Running locally

The whole game is a single static file with no dependencies:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.
