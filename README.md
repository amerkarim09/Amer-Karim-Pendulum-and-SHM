# Amer Karim - Pendulum and SHM Lab

The Thanawiya simple harmonic motion chapter as a working page: the simple pendulum (with the
large-amplitude correction), the length for a given period, g measured from a timed period, the spring
oscillator and its stiffness and mass, and the state of an oscillator at any moment with its kinetic
and potential energy. Every number on the page comes from `lib.js`, the file the test suite runs.
`g` is 9.8 by default.

Built by **Amer Karim**.

- Live page: https://amerkarim114-hab.github.io/Amer-Karim-Pendulum-SHM-Lab/
- Source: https://github.com/amerkarim114-hab/Amer-Karim-Pendulum-SHM-Lab

## The formulas

```
T = 2π√(L/g)        T = T0 (1 + θ²/16 + 11θ⁴/3072)     L = g T² / (4π²)
g = 4π² L / T²      T = 2π√(m/k)      k = 4π² m / T²      m = k T² / (4π²)
ω = 2π/T            f = 1/T
x = A cos(ωt + φ)   v = −Aω sin(ωt + φ)   a = −ω² x
K = ½ m v²          U = ½ m ω² x²        K + U = ½ m ω² A²
```

## Worked examples the tests assert

- **A one metre pendulum at g = 9.8:** T = **2.0071 s**, and four times the length doubles the period.
- **Large amplitude:** at 30° the period is longer than the small-angle value and matches the
  correction formula exactly; at 90° the tool refuses.
- **Length for a 2 s pendulum:** **0.9930 m**, and the round trip back to 2 s is exact.
- **g from a timed period:** the formula recovers 9.8 from the library's own period, and 9.81 from a
  period computed with 9.81.
- **Spring of 0.5 kg on 20 N/m:** T = **0.9935 s**, and the stiffness and mass come back exactly from
  the period.
- **At the extreme of an oscillation** (A = 2 m, ω = π): x = 2, v = 0, a = −2π², no kinetic energy,
  all potential, total = ½ m ω² A².
- **Through a whole cycle** the total energy stays constant to 1e-12, and a = −ω²x holds at every
  moment sampled.

## What the tests also check

- A phase shift of π/2 starts the motion at the middle instead of the amplitude.
- Refusals: a zero or negative length, g or period, a zero spring constant, a zero angular frequency,
  a non-number, and an amplitude that is not a number.

This repo needed no bug fix in the library: the suite passed against the shipped code once two of my
own numbers were corrected (I had quoted 2.0064 s, which is the period at g = 9.81, not 9.8).

## Tests

```bash
npm test          # node --test, 11 groups
```

## Layout

```
index.html   the page: pendulum, spring, and the live oscillator with its energy bars
lib.js       the library (browser global ShmCore, or require in Node)
test/        node:test suite against lib.js
```

## Limits

- The large-amplitude correction is the two-term series, good to a fraction of a percent up to about
  60°; it is not an exact elliptic integral.
- Springs are massless and ideal; the pendulum bob is a point mass on a massless string.
- Damping is not modelled.

## License

MIT, Copyright (c) 2026 Amer Karim. See [LICENSE](LICENSE).