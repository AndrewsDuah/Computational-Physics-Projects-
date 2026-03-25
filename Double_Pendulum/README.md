\# 🌀 Double Pendulum Simulation



```

&#x20;  ●

&#x20;  │

&#x20;  ●──────────────────────────────────────────

&#x20;        chaotic motion. numerical beauty.

```



> A fourth-order Runge-Kutta integration of a double pendulum system — exploring deterministic chaos, energy conservation, and the fragility of long-term prediction.



\---



\## ✦ Overview



This simulation models the motion of a \*\*double pendulum\*\* — two equal-length, equal-mass rods connected end to end — one of the canonical demonstrations of chaos in classical mechanics. Despite being governed by fully deterministic equations of motion, the system exhibits extreme sensitivity to initial conditions: infinitesimally different starting angles diverge exponentially over time.



The equations of motion are derived from the \*\*Lagrangian formulation\*\*, and integrated numerically using the \*\*4th-order Runge-Kutta (RK4)\*\* method.



\---



\## ⚙️ Parameters



| Symbol | Description | Value |

|--------|-------------|-------|

| `g` | Gravitational acceleration | `9.81 m/s²` |

| `l` | Length of each pendulum arm | `0.4 m` |

| `m` | Mass of each bob | `1 kg` |

| `θ₁₀` | Initial angle of upper bob | `90°` |

| `θ₂₀` | Initial angle of lower bob | `90°` |

| `ω₁₀` | Initial angular velocity (upper) | `0.0 rad/s` |

| `ω₂₀` | Initial angular velocity (lower) | `0.0 rad/s` |



\---



\## 🔢 Equations of Motion



The state vector is \*\*r\*\* = \[θ₁, θ₂, ω₁, ω₂], evolved by:



$$\\dot{\\omega}\_1 = \\frac{-\\omega\_1^2 \\sin(2\\theta\_1 - 2\\theta\_2) - 2\\omega\_2^2 \\sin(\\theta\_1 - \\theta\_2) - \\frac{g}{l}\\left\[\\sin(\\theta\_1 - 2\\theta\_2) + 3\\sin\\theta\_1\\right]}{3 - \\cos(2\\theta\_1 - 2\\theta\_2)}$$



$$\\dot{\\omega}\_2 = \\frac{4\\omega\_1^2 \\sin(\\theta\_1 - \\theta\_2) + \\omega\_2^2 \\sin(2\\theta\_1 - 2\\theta\_2) + 2\\frac{g}{l}\\left\[\\sin(2\\theta\_1 - \\theta\_2) - \\sin\\theta\_2\\right]}{3 - \\cos(2\\theta\_1 - 2\\theta\_2)}$$



These follow from the \*\*Euler-Lagrange equations\*\* applied to the two-body pendulum Lagrangian.



\---



\## 🧮 Numerical Method — RK4



The simulation uses the classical \*\*4th-order Runge-Kutta\*\* integrator:



```

k₁ = h · f(r, t)

k₂ = h · f(r + ½k₁, t + ½h)

k₃ = h · f(r + ½k₂, t + ½h)

k₄ = h · f(r + k₃,  t + h)



r(t+h) = r(t) + (k₁ + 2k₂ + 2k₃ + k₄) / 6

```



| Integration Parameter | Value |

|----------------------|-------|

| Time span | `0 → 100 s` |

| Number of steps `N` | `1000` |

| Step size `h` | `0.1 s` |



> 💡 \*\*Tip:\*\* For better energy conservation, increase `N` (try `N = 10000`). The step size `h` directly controls numerical accuracy.



\---



\## ⚡ Energy Conservation Check



Total mechanical energy is computed as:



$$T = ml^2 \\left(\\omega\_1^2 + \\tfrac{1}{2}\\omega\_2^2 + \\omega\_1 \\omega\_2 \\cos(\\theta\_1 - \\theta\_2)\\right)$$



$$V = -mgl\\left(2\\cos\\theta\_1 + \\cos\\theta\_2\\right)$$



$$E = T + V$$



The simulation reports the \*\*energy variation\*\* `max(E) − min(E)` over the full integration window:



```

✓  variation < 1e-5 J  →  step size is sufficient

✗  variation ≥ 1e-5 J  →  increase N

```



\---



\## 📊 Outputs



The script produces two plots:



\### 1 · Angular Displacement vs. Time

Tracks θ₁ and θ₂ over the full simulation window. The rapid onset of irregular, non-repeating oscillations is a hallmark of chaotic dynamics.



\### 2 · Total Energy vs. Time

A flat horizontal line indicates good numerical stability. Any drift or oscillation signals that the step size is too large.



\---



\## 🚀 Usage



```python

\# Dependencies

from numpy import \*

import matplotlib.pyplot as plt



\# Run the script — all parameters are set at the top

python double\_pendulum.py

```



\*\*Requirements:\*\*

```

numpy

matplotlib

```



Install with:

```bash

pip install numpy matplotlib

```



\---



\## 🔬 Physics Notes



\- \*\*Chaos threshold:\*\* This system is chaotic for almost all initial conditions where the bobs are not hanging straight down. The 90°/90° initial condition used here is well within the chaotic regime.

\- \*\*Equal masses \& lengths:\*\* The equations of motion shown here assume `m₁ = m₂ = m` and `l₁ = l₂ = l`. Unequal parameters require a generalized Lagrangian.

\- \*\*Symplectic integrators:\*\* For very long simulations, energy-preserving methods (e.g., Störmer-Verlet) outperform RK4, which accumulates a small secular drift.



\---



\## 📁 File Structure



```

.

└── double\_pendulum.py    # Main simulation script

└── README.md             # This file

```



\---



<div align="center">



\*"The butterfly does not power the hurricane — it only shifts when it strikes."\*



\*\*Classical Mechanics · Numerical Methods · Deterministic Chaos\*\*



</div>

