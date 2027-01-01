# ☕ Coffee Lab

> A little science, a lot of espresso.

![Espresso](https://img.shields.io/badge/espresso-in%20progress-795548) ![Shots](https://img.shields.io/badge/logged%20shots-11-lightgrey)

A personal laboratory for dialing in coffee, one delicious shot at a time.

## 🫘 The coffee corner

| Equipment | Model |
|---|---|
| Espresso machine | Lelit Bianca V3 |
| Grinder | Fellow Opus |
| Upcoming grinder | Timemore Sculptor 064S Gen 2 — preordered, expected to ship late February 2027 |

## 💧 Brewing water

Refrigerator-filtered tap water → ZeroWater → measured 0 ppm TDS → Third Wave Water Espresso Machine Profile → measured 45–50 ppm TDS. Actual mineral dose, hardness and alkalinity unconfirmed. See [water profile](water.md).

## 🫘 Current coffee selection

**7 remaining coffees · 5 frozen bags · 1 not frozen · 1 storage unknown · 1 finished** (2027-01-01)

| Coffee | Origin | Status |
|---|---|---|
| [Speicherstadt — Frischer Wind](coffees/frischer-wind.md) | Germany (roaster); bean origins unknown | Frozen 2026-12-29 |
| [Cottage Roasters — Simony](coffees/simony.md) | Colombia, Huila | Frozen 2026-12-29 |
| [Speicherstadt — Sommer](coffees/sommer.md) | Bean origins unknown | Frozen 2026-12-29 |
| [MY Coffee — Ethiopia Guji 1 Anaerobic Hambela](coffees/guji-hambela.md) | Ethiopia, Guji, Hambela | Frozen 2026-12-29 |
| [Four Barrel — El Salvador Lagunetas](coffees/lagunetas.md) | El Salvador, Lagunetas, Chalatenango | Frozen 2026-12-29 |
| [Ritual — Goth Summer](coffees/goth-summer.md) | Blend; earlier lookup reported Costa Rica, Ethiopia, Mexico | Not frozen |
| [Even — Quitupamba](coffees/quitupamba.md) | Colombia, Nariño | Gift; storage and opening unknown |

```mermaid
pie showData
 title Coffee collection by roaster (bags)
 "Speicherstadt" : 2
 "Cottage Roasters" : 1
 "MY Coffee" : 1
 "Four Barrel" : 1
 "Ritual" : 1
 "Even" : 1
```

Counts are bags, not remaining grams. See individual profiles for label details and verification caveats.

### Goth Summer — blend composition

```mermaid
pie showData
 title Goth Summer — reported blend composition
 "Costa Rica — Producer’s Pride" : 1
 "Ethiopia — Keffa" : 1
 "Mexico — Coatepec" : 1
```

| Component | Reported share |
|---|---:|
| Costa Rica — Producer’s Pride | ⅓ |
| Ethiopia — Keffa | ⅓ |
| Mexico — Coatepec | ⅓ |

Source: [Ritual Goth Summer](https://ritualcoffee.com/shop/coffee/goth-summer-seasonal-espresso/), as reported in earlier research; exact proportions have not been independently rechecked. This is blend composition, not inventory weight.

[La Fleur](coffees/la-fleur.md) finished 2027-01-01 after 11 shots. Preferred candidate #010; repeatability unresolved. Goth Summer recommended next; opening not confirmed.

## 🗓️ Freshness & opening queue

Planning date: 2026-12-29. Five bags were frozen on 2026-12-29; Goth Summer remains unfrozen. Opening not confirmed. Priority now guides thawing, not urgency for frozen bags.

| Priority | Coffee | Date evidence | Suggested action |
|---:|---|---|---|
| 1 | Goth Summer | Roasted Sep 15, 2026 | Open now; oldest confirmed roast |
| Next if unfrozen | Quitupamba | Stamped Nov 5, 2026 (date type unconfirmed) | Freeze if not brewing soon; storage pending |
| 2 | Lagunetas | Roasted Sep 27, 2026 | Thaw next after Goth Summer |
| 3 | Guji Hambela | Roasted Sep 29, 2026 | Keep frozen until needed |
| 4 | Simony Geisha | Best before Oct 6, 2027 | Keep frozen; reserve for grinder upgrade if desired |
| 5 | Frischer Wind | Best before Nov 3, 2027 | Keep frozen; roast date unknown |
| TBD | Sommer | Best before Sep 23, 2027; roast date unknown | Keep frozen; roast date unknown |

The three confirmed September roast dates are already roughly three months old. Goth Summer original bag weight: 10.5 oz (approximately 298 g). Freshness is not a safety expiration date. Best-before dates cannot establish roast dates or peak flavor. Light roasts often benefit from longer rest than darker roasts, but there is no universal peak window. Aim to finish opened bags within about 2–4 weeks for flavor, sooner if quality declines. Freeze airtight portions of beans not planned for near-term use; thaw sealed before opening or grind individual frozen doses if suitable. Avoid repeated thawing and condensation. Reorder when roast dates, storage and opening dates are confirmed.

## Suggested starting recipes

| Coffee | Dose (g) | Yield (g) | Ratio | Temp (°C) | Time (s) |
|---|---:|---:|---:|---:|---:|
| Frischer Wind | 18 | 36 | 1:2.00 | 93 | 25–35 |
| Simony Geisha | 18 | 50 | 1:2.78 | 95 | 25–35 |
| Sommer | 18 | 42 | 1:2.33 | 94 | 25–35 |
| Guji Hambela | 18 | 45 | 1:2.50 | 94 | 25–35 |
| Lagunetas | 18 | 40 | 1:2.22 | 93 | 25–35 |
| Goth Summer | 17.5 | 30 | 1:1.71 | 92.2–93.3 | 30 |
| Quitupamba | 18 | 45 | 1:2.50 | 94 | 25–35 |

Starting targets only; La Fleur completed. Goth Summer proposed initial Opus setting: outer 4.25, inner neutral, 93°C, 17.5 g / 30 g, 25–30 s machine time; untested. Assume suitable basket capacity. Time from pump activation, including any preinfusion (Ritual's timing convention not confirmed). Start with consistent puck prep, paddle open, normal pressure around 9 bar; adjust grind to reach target yield and taste. Goth Summer uses the previously reported roaster recipe (not independently rechecked); others are assistant suggestions. For sour/thin shots consider finer grind or longer yield; for bitter/drying shots consider shorter yield or coarser grind, checking channeling first. Change one variable at a time. Opus baseline reported as outer 4 / inner neutral; shots 001 and 002 confirmed at outer 4 and 5 respectively.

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

**11 shots logged.** La Fleur #001: machine 53 s, scale 44 s, very bitter. #002: machine 18 s, scale 14 s, sour. Both: 18 g in, 45 g out, 93°C, inner neutral, paddle fully open. Outer settings 4 and 5 respectively. Shot #003: outer 4.5, yield 46.8 g, machine 23 s, scale 15 s, sour; dose and other settings not reconfirmed. Shot #004: repeat at 4.5, 18 g beans / 17.9 g grounds, machine 19 s, scale 13 s; side spraying reported. Taste extremely sour; actual yield unknown. Shot #005: 18 g beans / 18.2 g grounds, 46.3 g yield, machine 23 s, scale 17 s. Outer 4.5, no distributor, slight initial spraying (less than 004), still sour. Shot #006: outer 4.25, 18 g beans / 17.7 g grounds, 45 g yield, machine 28 s, scale 23 s, no distributor or spraying, slightly sour but best so far. Shot #007: outer 4.25, 18 g beans / 18.4 g grinder output, corrected puck dose 18 g, yield 49.1 g (1:2.73), machine 28 s, scale 24 s, same puck prep. Taste better than 006, less sour but still slightly sour; no visible channeling; original 45–50 ppm water confirmed. New candidate best shot 007. Shot #008: 94°C, outer 4.25 (Beanie nominal 850 µm, user-reported), 18.1 g beans / 18.2 g output / 18 g puck, machine 21 s, scale 18 s, no distributor, flow open, massive spraying. User suspects uneven grounds after WDT and tapping. Yield 49.9 g (1:2.77); sour. Repeat 94°C with even distribution. Shot #009: 18.1 g whole and ground in, outer 4.25, 94°C, yield 50.3 g (1:2.78), machine 28 s, scale 22 s. Taste: very drinkable. Candidate recipe; some spraying reported; water and exact prep pending confirmation. Shot #010: 18.1 g whole / 18 g ground in, everything same as 009, 94°C, outer 4.25, 49.2 g yield (1:2.73), machine 34 s, scale 27 s. Taste described as mellow, no bitterness, tang not sour at tip of tongue. Preferred candidate based on taste; spraying pending; repeat unchanged. Shot #011 (2027-01-01): 18.1 g beans / 18.1 g output / 18 g puck, outer 4.25, 94°C, no distributor, some spraying, yield 50.2 g (1:2.79), machine 25 s, scale 19 s, sour. Repeatability not established. 

```mermaid
xychart-beta
 title "La Fleur extraction times (n=11)"
 x-axis ["001", "002", "003", "004", "005", "006", "007", "008", "009", "010", "011"]
 y-axis "Seconds" 0 --> 60
 bar [53,18,23,19,23,28,28,21,28,34,25]
 bar [44,14,15,13,17,23,24,18,22,27,19]
```

First series: machine timer; second series: scale timer. Shot 005 distributor omission coincided with reduced spraying, but dose differed from shot 004; causation unconfirmed. Target machine time 25–35 s. First-drop estimates (timer difference): 9 s, 4 s, 8 s, 6 s, 6 s, 5 s, 4 s, 3 s, 6 s, 7 s and 6 s (chronological order). Peak pressure not reported. The yield reference chart below remains illustrative.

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

## ⚙️ Grinder retention & consistency dashboard

[Raw grinder measurements](grinder-retention.csv) · Paired measurements only; updated with each reported pair.

| Metric | Fellow Opus | Timemore Sculptor 064S Gen 2 |
|---|---:|---:|
| Paired doses | 8 | — |
| Beans in (g) | 144.4 | — |
| Grounds out (g) | 144.6 | — |
| Net loss (g) | -0.20 | — |
| Mean absolute difference (g) | 0.150 | — |
| Maximum absolute difference (g) | 0.40 | — |
| Output recovery | 100.14% | — |

### Per-dose weight difference — Fellow Opus

```mermaid
xychart-beta
 title "Opus output minus input (n=8)"
 x-axis ["004", "005", "006", "007", "008", "009", "010", "011"]
 y-axis "Grams" -0.4 --> 0.4
 bar [-0.1,0.2,-0.3,0.4,0.1,0,-0.1,0]
```

### Cumulative net loss — Fellow Opus

```mermaid
xychart-beta
 title "Opus cumulative input minus output (n=8)"
 x-axis ["Start", "004", "005", "006", "007", "008", "009", "010", "011"]
 y-axis "Grams" -0.4 --> 0.4
 line [0,0.1,-0.1,0.2,-0.2,-0.3,-0.3,-0.2,-0.2]
```

### Ground dose consistency — Fellow Opus

```mermaid
xychart-beta
 title "Opus whole beans vs ground output (n=8)"
 x-axis ["004", "005", "006", "007", "008", "009", "010", "011"]
 y-axis "Grams" 17.5 --> 18.5
 line [18,18,18,18,18.1,18.1,18.1,18.1]
 line [17.9,18.2,17.7,18.4,18.2,18.1,18,18.1]
```

First series: whole beans; second: ground output before any dose correction. Shot 007: 0.4 g removed after weighing output. Net differences are not total internal retention. Scale uncertainty, exchange, unmeasured doses and purges may affect results. Cumulative values cover measured pairs only. Keep separate series for each grinder after the upgrade; do not reset Opus history.

## 📓 The notebook

- [Equipment](equipment.md)
- [Taste preferences](preferences.md)
- [Water](water.md)
- [Coffee profiles](coffees/README.md)
- [Shot data](shots.csv)
- [Grinder measurements](grinder-retention.csv)
- [Proven recipes](recipes/README.md)
- [Experiments](experiments/README.md)
- [Shot template](templates/shot.md)
- [Coffee template](templates/coffee.md)
- [Journal operating instructions](AGENTS.md)

*May your puck prep be consistent and your espresso sweet.* ☕
