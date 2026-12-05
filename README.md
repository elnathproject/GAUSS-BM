# gauss-bm

Pure Data abstractions for generating **Gaussian-distributed random numbers** using the [Box-Muller transform](https://en.wikipedia.org/wiki/Box%E2%80%93Muller_transform). Includes both control-rate (`[gauss-bm]`) and audio-rate (`[gauss-bm~]`) versions.

## Features

- Two independent Gaussian outputs per bang (cos and sin components)
- Creation arguments for mean and standard deviation
- Automatic random seed on open — every session starts with a different sequence
- Built-in auto re-seeding (every 10s) controllable via the 5th inlet
- Manual seed inlet for reproducible sequences
- High resolution: 1,000,000 discrete levels, tails up to ±3.72σ
- Zero-safe: `ln(0)` is impossible by design
- No externals required — vanilla Pd only

## Installation

Copy all `.pd` files into one of the following locations:

| Method | Path |
|---|---|
| **Pd search path** (recommended) | Create a folder (e.g. `~/pd-externals/`) and add it via *File → Preferences → Path* |
| **Pd extra folder** | Linux: `/usr/lib/pd/extra/` · macOS: `Pd-*.app/Contents/Resources/extra/` · Windows: `C:\Program Files\Pd\extra\` |
| **Project folder** | Same directory as your patch |

Once installed, create `[gauss-bm]` (control-rate) or `[gauss-bm~]` (audio-rate) in any patch.  
Right-click → *Help* to open the built-in documentation.

## gauss-bm (control-rate)

```
      [bang(   [float(   [float(   [float(   [toggle(
         |        |         |         |          |
      [inlet]  [inlet]  [inlet]   [inlet]    [inlet]
       bang     mean     stddev     seed     auto-reseed
         \        |         |        |         /
          +---[gauss-bm]---+--------+--------+
               /     \
         [outlet]   [outlet]
           cos        sin
```

### Creation arguments

```
[gauss-bm]           → mean=0, stddev=1 (standard normal)
[gauss-bm 10]        → mean=10, stddev=1
[gauss-bm 10 2.5]    → mean=10, stddev=2.5
```

Arguments can be overridden at any time via the inlets.

### Inlets

| # | Type | Description |
|---|------|-------------|
| 1 (left) | bang | Triggers generation of a new sample pair |
| 2 | float | Sets the mean (default: **0**) |
| 3 | float | Sets the standard deviation (default: **1**) |
| 4 | float | Sets the random seed manually for reproducibility |
| 5 (right) | toggle | Enables/disables automatic re-seeding (every 10 seconds) |

### Outlets

| # | Type | Description |
|---|------|-------------|
| 1 (left) | float | Gaussian sample — cos component |
| 2 (right) | float | Gaussian sample — sin component |

Both outlets produce **independent** samples from the same distribution. This doubles the throughput at no extra computational cost, as the Box-Muller transform naturally yields two values.

### Seed

The seed is **randomized automatically on each open** via an internal `[loadbang] → [random 100000]`. Every time you open the patch, the sequence is different.

**Manual seed** (inlet 4): send a float to get a deterministic, reproducible sequence. Useful for:

- Deterministic composition
- Debugging
- Installations that need identical performances

**Auto re-seeding** (inlet 5): send a toggle (1/0) to enable or disable periodic re-seeding every 10 seconds via an internal `[metro 10000] → [random 100000]`. This is useful in live performance to introduce variation over time. The internal seed offset (+1 for the second random generator) ensures decorrelated sequences.

### Example

```
[bng]              [0(   [1(
  |                 |     |
  |              [float] [float]
  |                |       |
  +--[gauss-bm]---+-------+
       |      |
     [print] [print]
```

For continuous generation with auto re-seeding:

```
[tgl]
  |
[metro 100]     [10(   [2.5(           [tgl]
  |               |      |               |
  +--[gauss-bm]--+------+-----+---------+
       |      |              seed    auto-reseed
     [print] [print]
```

---

## gauss-bm~ (audio-rate)

Audio-rate Gaussian noise generator. Uses two internal `[noise~]` objects fed through the Box-Muller transform via `[expr~]`.

```
      [float(     [float(
         |           |
      [inlet]     [inlet]
       mean        stddev
         \          /
       [gauss-bm~]
         /     \
   [outlet~]  [outlet~]
      cos        sin
```

### Creation arguments

```
[gauss-bm~]          → mean=0, stddev=1
[gauss-bm~ 5]        → mean=5, stddev=1
[gauss-bm~ 0 0.5]    → mean=0, stddev=0.5
```

### Inlets

| # | Type | Description |
|---|------|-------------|
| 1 (left) | float | Sets the mean (default: **0**) |
| 2 (right) | float | Sets the standard deviation (default: **1**) |

### Outlets

| # | Type | Description |
|---|------|-------------|
| 1 (left) | signal | Gaussian noise — cos component |
| 2 (right) | signal | Gaussian noise — sin component |

Both outlets produce **independent** audio-rate Gaussian noise signals.

### Example

```
[gauss-bm~]
  |     \
[*~ 0.05] [*~ 0.05]    ← scale down for safe listening!
  |         |
[dac~]------+
```

> **Warning**: with stddev=1, peaks can reach ±3.7. Always scale with `[*~ 0.05]` or lower before `[dac~]`.

### Implementation details

- Two `[noise~]` objects generate uniform random signals in [-1, 1]
- Signals are normalized to (0, 1] via `[+~ 1] → [*~ 0.5] → [clip~ 0.000001 1]` (u1) and [0, 1) via `[+~ 1] → [*~ 0.5]` (u2)
- A single `[expr~]` computes both Box-Muller components (cos and sin) sample-by-sample
- No seed control — `[noise~]` uses Pd's internal random state, which is non-deterministic

---

## Algorithm

The [Box-Muller transform](https://en.wikipedia.org/wiki/Box%E2%80%93Muller_transform) converts two independent uniform random variables into two independent Gaussian-distributed variables:

```
u1 ~ Uniform(0, 1]    (zero excluded)
u2 ~ Uniform[0, 1)

z1 = sqrt(-2 · ln(u1)) · cos(2π · u2)
z2 = sqrt(-2 · ln(u1)) · sin(2π · u2)

output = mean + z · stddev
```

### Implementation details (gauss-bm)

- **u1** is generated via `[random 999999] → [+ 1] → [/ 1000000]`, producing values in **(0.000001 … 0.999999)**. Adding 1 before dividing guarantees `u1 > 0`, preventing `ln(0) = -∞`.
- **u2** is generated via `[random 1000000] → [/ 1000000]`, producing values in **[0 … 0.999999]**. Zero is safe here since `cos(0) = 1` and `sin(0) = 0`.
- Both outputs are computed by a single `[expr]` object with two expressions separated by `;`.
- Resolution: 1,000,000 discrete levels per uniform variable. The practical z-range is approximately **±3.72σ**, covering 99.98% of the distribution.
- **Seed offset**: the two `[random]` objects receive seeds N and N+1 respectively to ensure independent sequences.
- **Auto re-seeding**: an internal `[loadbang]` provides a random seed on open; an internal `[metro 10000]` (controlled by the 5th inlet) re-seeds every 10 seconds when enabled.

### Implementation details (gauss-bm~)

- Two `[noise~]` objects produce uniform signals in [-1, 1], normalized to (0, 1] and [0, 1) respectively.
- `[clip~ 0.000001 1]` on u1 prevents `log(0)`.
- A single `[expr~]` with two expressions computes both cos and sin components at audio rate.

## How `[random]` and seed work internally

Pd's `[random N]` uses a **Linear Congruential Generator (LCG)**, one of the simplest pseudo-random number generator (PRNG) algorithms. Internally, it maintains a state integer that evolves on each bang:

```
state(n+1) = (a * state(n) + c) mod m
```

where `a`, `c`, `m` are fixed constants in Pd's source code (`x_misc.c`, function `random_bang()`). The state is an `unsigned int` and the modulus is implicit in the 32-bit overflow. The output is the state mapped to the range `[0, N-1]`.

### What the seed does

The seed is simply the **initial value of the state**. When you send `[seed 42(` to `[random]`:

- The internal state is set to 42 (or a value derived from 42)
- From that point on, every bang produces a **fully deterministic sequence** — always the same numbers, in the same order

### Key properties

| Property | Description |
|----------|-------------|
| **Same seed → same sequence** | `seed 42` followed by 5 bangs will always produce the same 5 numbers, on any computer, any Pd version |
| **Different seed → different sequence** | Even `seed 42` and `seed 43` produce completely unrelated sequences |
| **No explicit seed → non-deterministic** | Without a `seed` message, Pd initializes the state from system-dependent values (time, memory address), so every patch open yields a different sequence |
| **Seed doesn't affect distribution** | It only changes *which* sequence is generated, not its statistical properties. All sequences are equally "pseudo-random" |
| **Seed acts forward only** | It resets the state from that point on. Values already generated are not affected |

### Why gauss-bm uses seed offset

In `[gauss-bm]`, the two internal `[random]` objects receive seeds **N** and **N+1** respectively. If both started from the same seed, they would generate identical values, making u1 = u2 at every step — the Box-Muller transform requires **independent** uniform variables, so the +1 offset decorrelates the two sequences.

## Files

| File | Description |
|------|-------------|
| `gauss-bm.pd` | Control-rate abstraction (use as `[gauss-bm]` in your patches) |
| `gauss-bm-help.pd` | Help file for `[gauss-bm]` |
| `gauss-bm-test.pd` | Demo patch for `[gauss-bm]` with toggle, metro, auto re-seeding |
| `gauss-bm~.pd` | Audio-rate abstraction (use as `[gauss-bm~]` in your patches) |
| `gauss-bm~-help.pd` | Help file for `[gauss-bm~]` |

## Requirements

- **Pure Data** (vanilla) ≥ 0.43  
- No external libraries needed — uses only built-in objects (`random`, `expr`, `expr~`, `noise~`, `clip~`, `f`, `t`, `sel`, `metro`)

## License

Copyright (C) 2026 Elnath Project.

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version (GPL-3.0-or-later). It is distributed WITHOUT ANY WARRANTY. The full text is in [LICENSE](LICENSE).
