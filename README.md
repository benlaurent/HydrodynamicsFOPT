# HydrodynamicsFOPT

A Python package for solving the hydrodynamic equations of a cosmological
first-order phase transition (FOPT) and for computing the terminal velocity
of the bubble walls.

The equation of state is approximated by the template model, which
allows different speeds of sound in the symmetric and broken phases. The
wall velocity can be computed in local thermal equilibrium (LTE) or, when
the entropy produced at the wall is provided, out of equilibrium.

## Features

- Solves the matching and fluid equations for deflagrations, hybrids and
  detonations, and returns the full fluid profiles (velocity, enthalpy and
  number density).
- Computes the wall velocity in LTE.
- Computes the out-of-equilibrium wall velocity from the entropy produced at
  the wall, in the non-local thermal equilibrium (NLTE) limit, in the
  ballistic limit, or by interpolating between the two.
- Estimates the relaxation times entering the entropy production from
  collision integrals computed with [WallGo](https://github.com/Wall-Go/WallGo).
- Supports both direct and inverse phase transitions. For direct transitions
  with equal speeds of sound in both phases, a faster algorithm is used
  automatically.

## Installation

The package requires Python ≥ 3.10. To install it from GitHub, run:

```bash
pip install git+https://github.com/benoitlaurent96/HydrodynamicsFOPT.git
```

To install it from a local clone in editable mode, run:

```bash
git clone https://github.com/benoitlaurent96/HydrodynamicsFOPT.git
cd HydrodynamicsFOPT
pip install -e .
```

The core package only depends on NumPy and SciPy. Two optional dependencies
add extra features:

| Extra    | Installs   | Needed for                                     |
|----------|------------|------------------------------------------------|
| `plot`   | Matplotlib | the plotting methods of `MatchingResult`       |
| `wallgo` | WallGo     | `estimateTau` and `examples/relaxationTime.py` |
| `all`    | both       |                                                |

For example, `pip install -e ".[all]"` installs both.

## Quick start

### Wall velocity in LTE

```python
from HydrodynamicsFOPT import Hydrodynamics

# alN and psiN are defined in Eq. (19) of 2303.10171.
# A consistent solution requires alN > (1 - psiN)/3.
hydro = Hydrodynamics(alN=0.0067, psiN=0.98)

# Returns a list containing all the static solutions found.
print(hydro.findVwLTE())   # [0.2379...]
```

`Hydrodynamics` also accepts the squared speeds of sound behind (`cb2`) and in
front of (`cs2`) the wall, the nucleation temperature `Tn`, and the solver
tolerances `rtol` and `atol`. Pass `whichSolution='shock'` or
`whichSolution='noShock'` to `findVwLTE` to look only for solutions with or
without a shock wave.

### Fluid profile at a given wall velocity

```python
import numpy as np

matching = hydro.findMatching(0.5)
print(matching.vp, matching.vm)   # Plasma velocities in front of and behind the wall (wall frame)
print(matching.Tp, matching.Tm)   # Temperatures in front of and behind the wall

xi = np.linspace(0, 1, 500)       # Self-similar coordinate xi = r/t
v = matching.velocityProfile(xi)
w = matching.enthalpyProfile(xi)  # Normalized to the enthalpy at nucleation
matching.plotVelocity()           # Requires Matplotlib
```

### Out-of-equilibrium wall velocity

Any callable that takes a `MatchingResult` and returns the entropy fraction σ
can be passed to `findVwLTE`. The package provides three implementations for
a set of out-of-equilibrium species:

- `EntropyNLTE`: NLTE limit.
- `EntropyBallistic`: ballistic limit.
- `EntropyInterpolated`: interpolation between the NLTE and ballistic limits.

```python
from HydrodynamicsFOPT import Hydrodynamics, EntropyInterpolated

hydro = Hydrodynamics(alN, cb2, cs2, psiN, Tn)
entropy = EntropyInterpolated(massesSymmetricPhase=[...],
                              massesBrokenPhase=[...],
                              dofs=[...],
                              statistics=[...],   # 1 for fermions, -1 for bosons
                              tau=[...],          # Relaxation times, in units of 1/T
                              L=wallWidth,
                              Tn=Tn,
                              gstar=gstar,
                              cs2=cs2)
print(hydro.findVwLTE(entropy))
```

Masses can be constants or functions of the temperature. Masses, `Tn` and
`1/L` must all be expressed in the same energy units. Complete, runnable
examples are given in `examples/`.

## Examples

| File                            | Description                                                                                                                          |
|---------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| `examples/wallVelocityBP1.py`   | Wall velocity of benchmark point BP1 of 2609.xxxxx in LTE, in the NLTE and ballistic limits and with the interpolation, compared with WallGo. |
| `examples/wallVelocityBP2.py`   | Same for benchmark point BP2.                                                                                                        |
| `examples/relaxationTime.py`    | Relaxation times of the top quarks and W bosons from the collision integrals in `examples/collisions/` (requires WallGo).               |

Run them from the repository root, for example:

```bash
python examples/wallVelocityBP1.py
```

## Repository structure

```
src/HydrodynamicsFOPT/
├── hydrodynamics.py          # Hydrodynamics: matching equations, fluid profiles, wall velocity
├── matchingResult.py         # MatchingResult: solution of the fluid equations and its profiles
└── entropyProduction/
    ├── entropyBase.py        # EntropyBase: abstract base class for the entropy production
    ├── entropyNLTE.py        # EntropyNLTE
    ├── entropyBallistic.py   # EntropyBallistic
    ├── entropyInterpolated.py# EntropyInterpolated
    ├── integrals.py          # Momentum integrals (pressure, enthalpy, NLTE integral)
    └── relaxationTime.py     # estimateTau (requires WallGo)
examples/                     # Example scripts and collision data
```

## Citation

This package is free and open source. If you use it in your research, please
cite [arXiv:2303.10171](https://arxiv.org/abs/2303.10171), on which the main
part of this code is based.

If you use the functions computing the entropy production in
`src/HydrodynamicsFOPT/entropyProduction/`, please also cite
[arXiv:2411.13641](https://arxiv.org/abs/2411.13641) and 26xx.xxxxx.

If you use the WallGo-based functions (`estimateTau` or
`examples/relaxationTime.py`), please also cite the WallGo papers
[arXiv:2411.04970](https://arxiv.org/abs/2411.04970) and
[arXiv:2510.27691](https://arxiv.org/abs/2510.27691).

## License

This project is released under the [MIT License](LICENSE).
© 2025 Benoit Laurent
