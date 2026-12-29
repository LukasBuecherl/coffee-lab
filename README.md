# ☕ Coffee Lab

> A little science, a lot of espresso.

![Espresso](https://img.shields.io/badge/espresso-in%20progress-795548) ![Shots](https://img.shields.io/badge/logged%20shots-0-lightgrey)

A personal laboratory for dialing in coffee, one delicious shot at a time.

## 🫘 The coffee corner

| Equipment | Model |
|---|---|
| Espresso machine | Lelit Bianca V3 |
| Grinder | Fellow Opus |

## 🔬 The dial-in loop

```mermaid
flowchart LR
 A[Choose beans] --> B[Pull shot]
 B --> C[Taste and log]
 C --> D{Balanced?}
 D -->|Not yet| E[Adjust one variable]
 E --> B
 D -->|Yes| F[Save recipe]
```

## 📊 Extraction dashboard

**0 shots logged.** This reference chart is illustrative, not measured data.

```mermaid
xychart-beta
 title "Yield reference at 18 g dose"
 x-axis ["1:1.5", "1:2", "1:2.5", "1:3"]
 y-axis "Yield (g)" 0 --> 60
 bar [27,36,45,54]
```

```mermaid
flowchart TD
 A[Taste] --> B[Sour or thin]
 A --> C[Bitter or drying]
 A --> D[Balanced and sweet]
 B --> E[Consider finer grind or longer yield]
 C --> F[Consider coarser grind or shorter yield]
 D --> G[Repeat and verify]
```

Taste cues are hypotheses, not diagnoses. Check puck preparation and channeling first.

## 📓 The notebook

- [Equipment](equipment.md)
- [Taste preferences](preferences.md)
- [Water](water.md)
- [Coffee profiles](coffees/README.md)
- [Shot data](shots.csv)
- [Proven recipes](recipes/README.md)
- [Experiments](experiments/README.md)
- [Shot template](templates/shot.md)
- [Coffee template](templates/coffee.md)
- [Journal operating instructions](AGENTS.md)

*May your puck prep be consistent and your espresso sweet.* ☕
