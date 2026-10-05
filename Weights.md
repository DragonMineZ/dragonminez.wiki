# Weights

Weights are wearable training gear. Wearing them while you train **multiplies the Training Points (TP) you earn** — but overloading yourself makes you weaker. Getting the balance right is the whole point.

> Weights work hand-in-hand with gravity — see [[Gravity System|Gravity-System]]. All numbers here are **defaults** and are tunable in [[General Server|general-server]] (`gravity`).

## Weight items

Weights are **Curios** worn in the dedicated *Weights* slot (one slot, with a cosmetic slot next to it). There are three, each holding its own **weight value** (kg, shown in the tooltip):

| Item | Given by |
| :-- | :-- |
| **Turtle Shell** (`weight_turtle_shell`) | Master **Roshi** |
| **Workout Weights** (`workout_weights`) | **King Kai** |
| **Weighted Cape** (`weight_piccolo_cape`) | **Piccolo** |

Ask the master for their **weight service** and type how many kg you want: you receive a new weight item with that value. Requests are capped at **100,000 kg** by default (`maxWeightRequested`). See [[Masters|Masters]].

An admin can also hand them out with **`/dmzweight <type> <amount>`** (see [[Commands|Commands]]). A weight item is also one of the ingredients of the [[Gravity Device|Gravity-Device]].

## How training with weights works

The bonus isn't just "more weight = more TP". The game compares how much weight you carry to how much your character *should* be able to handle:

- **Effective weight** = your total worn weight **× gravity load factor**. Training under higher gravity makes the same weight count for much more (see [[Gravity System|Gravity-System]]).
- **Ideal weight** = scales with your power level (roughly your relative level ÷ 2).
- **Load ratio** = **effective weight ÷ ideal weight**. This ratio decides your TP multiplier and your training zone.

You can check all of this in the **Gravity** row of the Stats menu (`V`): your weight (raw → effective), your ideal weight, the zone you're in and the current *Weight Training* multiplier.

### The load-ratio zones (defaults)

| Load ratio | Zone shown in-game | TP multiplier | Stat penalty |
| :-- | :-- | :-- | :-- |
| 0 (no weights) | None | ×1.0 | none |
| up to 0.5 | Comfortable | 1.0 → 1.5 | none |
| 0.5 – 0.75 | Comfortable | 1.5 → 2.0 | none |
| **0.75 – 1.25** | **Ideal** | **×2.0** | **none** |
| 1.25 – 2.0 | Pushing Hard | 2.0 → **2.5** | rising |
| 2.0 – 2.5 | Pushing Hard | 2.5 → 1.0 | rising to max |
| 2.5 and above | Overloaded | ×1.0 | **×0.6 (−60% stats)** |

**What this means:**

- The **Ideal zone (ratio 0.75–1.25)** gives a safe **×2.0 TP** with **no penalty** — the recommended place to sit.
- **Pushing Hard** can reach up to **×2.5 TP**, but you start taking a **stat penalty** (up to −60% of your stats), and the same penalty also slows your movement and attack speed — so you fight much weaker while overloaded.
- Going **too heavy (ratio ≥ 2.5, Overloaded)** is the worst of both: the TP bonus collapses back to ×1.0 **and** you keep the full penalty.
- Heavier zones also raise your **stamina cost per attack** and the **drain of active forms** (×1.15 Comfortable, ×1.3 Ideal, ×1.5 Pushing Hard, ×2.0 Overloaded).

Because *ideal weight grows with your level*, weights that once overloaded you become the ideal zone as you get stronger — so you keep asking for heavier weights over time.

### Gravity synergy

Training under gravity stacks with weights:

- Gravity **amplifies effective weight**, so you can hit the Ideal/Pushing Hard zones with less physical weight.
- Gravity also grants a **flat TP bonus** (+2.5% per point of net gravity by default) and a small **mastery bonus** (+0.25% per point of net gravity). Both stop once net gravity reaches the hard-stop threshold (75 by default).
- In the [[Hyperbolic Time Chamber|Dimension-Hyperbolic-Time-Chamber]] the chamber's 10× gravity still amplifies your weights, but it doesn't add the flat gravity TP bonus — the chamber has its own TP multiplier instead.
- Completing Bulma's **Gravity Room Mk.II / Mk.III** sidequests reduces the weight stat penalty while you train inside an active Gravity Device (the relief fades as you get stronger — see [[Gravity System|Gravity-System]]).

So the strongest training setup is **weights + a Gravity Device**, kept in (or just into) the Ideal zone. For how to build and use the machine itself, see [[Gravity Device|Gravity-Device]].

---

Related: [[Gravity Device|Gravity-Device]] · [[Training Points & Mastery|Training-Points-and-Mastery]] · [[Gravity System|Gravity-System]] · [[Hyperbolic Time Chamber|Dimension-Hyperbolic-Time-Chamber]] · [[Stats & Attributes|Stats-and-Attributes]] · [[Masters|Masters]] · [[Commands|Commands]]
