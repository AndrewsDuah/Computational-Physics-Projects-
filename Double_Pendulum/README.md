<div align="center">

```
        ⬤
        │
        │   l = 0.4 m
        │
        ⬤ ──── θ₁ = 90°
        │
        │   l = 0.4 m
        │
        ⬤ ──── θ₂ = 90°
```

# Double Pendulum Simulation

**Deterministic chaos. Lagrangian mechanics. Runge-Kutta integration.**

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![NumPy](https://img.shields.io/badge/NumPy-numerical-013243?style=flat-square&logo=numpy&logoColor=white)](https://numpy.org)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-plotting-11557c?style=flat-square)](https://matplotlib.org)
[![Method](https://img.shields.io/badge/Integrator-RK4-brightgreen?style=flat-square)]()
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)]()

<br>

*A numerical simulation of one of classical mechanics' most beautiful chaotic systems —*
*two coupled pendulums whose future, though fully determined, is practically unknowable.*

</div>

---

## ✦ Overview

The **double pendulum** consists of two rigid rods of equal length and equal-mass bobs, connected in series. It is one of the simplest physical systems that exhibits **deterministic chaos**: the equations of motion are perfectly known, yet long-term prediction is impossible due to exponential sensitivity to initial conditions.

This simulation:
- Derives the dynamics from the **Lagrangian formulation**
- Integrates the equations of motion with a **4th-order Runge-Kutta (RK4)** scheme
- Verifies correctness via **energy conservation** over the full simulation window

---

## ⚙️ System Parameters

<div align="center">

| Symbol | Description | Value |
|:------:|:------------|:-----:|
| `g` | Gravitational acceleration | `9.81 m/s²` |
| `l` | Length of each pendulum arm | `0.4 m` |
| `m` | Mass of each bob | `1 kg` |
| `θ₁₀` | Initial angle — upper bob | `90°` |
| `θ₂₀` | Initial angle — lower bob | `90°` |
| `ω₁₀` | Initial angular velocity — upper | `0.0 rad/s` |
| `ω₂₀` | Initial angular velocity — lower | `0.0 rad/s` |

</div>

> [!NOTE]
> The 90° / 90° initial condition places the system deep in the chaotic regime. Even a 0.001° difference in starting angle produces a completely different trajectory after ~20 seconds.

---

## 📐 Equations of Motion

The state vector **r** = [θ₁, θ₂, ω₁, ω₂] is evolved by the following coupled ODEs, derived from the **Euler-Lagrange equations** of the two-body pendulum:

$$\dot{\omega}_1 = \frac{-\,\omega_1^2\sin(2\theta_1-2\theta_2)\;-\;2\omega_2^2\sin(\theta_1-\theta_2)\;-\;\dfrac{g}{l}\!\left[\sin(\theta_1-2\theta_2)+3\sin\theta_1\right]}{3-\cos(2\theta_1-2\theta_2)}$$

<br>

$$\dot{\omega}_2 = \frac{4\omega_1^2\sin(\theta_1-\theta_2)\;+\;\omega_2^2\sin(2\theta_1-2\theta_2)\;+\;2\dfrac{g}{l}\!\left[\sin(2\theta_1-\theta_2)-\sin\theta_2\right]}{3-\cos(2\theta_1-2\theta_2)}$$

The system is **non-integrable** — no closed-form solution exists for arbitrary initial conditions.

---

## 🧮 Numerical Integrator — RK4

The simulation advances the state using the classical **4th-order Runge-Kutta** method, which achieves $\mathcal{O}(h^5)$ local error per step:

```
  k₁ = h · f( r,            t       )
  k₂ = h · f( r + ½k₁,     t + ½h  )
  k₃ = h · f( r + ½k₂,     t + ½h  )
  k₄ = h · f( r + k₃,      t + h   )

  r(t+h) = r(t) + ⅙( k₁ + 2k₂ + 2k₃ + k₄ )
```

<div align="center">

| Parameter | Symbol | Value |
|:----------|:------:|:-----:|
| Simulation duration | `T` | `100 s` |
| Number of steps | `N` | `1000` |
| Step size | `h` | `0.1 s` |

</div>

> [!TIP]
> Increase `N` to `10 000` or higher for long-time accuracy. The chaotic divergence of nearby trajectories means energy drift becomes noticeable at coarse step sizes.

---

## ⚡ Energy Conservation

Since the system is conservative (no friction, no driving), **total mechanical energy must remain constant**. This is used as a built-in accuracy diagnostic.

$$E = T + V$$

$$T = ml^2\!\left(\omega_1^2 + \tfrac{1}{2}\omega_2^2 + \omega_1\omega_2\cos(\theta_1-\theta_2)\right)$$

$$V = -\,mgl\!\left(2\cos\theta_1 + \cos\theta_2\right)$$

The script computes and prints the **peak-to-peak energy variation** over the full run:

```
  ✔  ΔE < 1×10⁻⁵ J  →  step size is sufficient
  ✘  ΔE ≥ 1×10⁻⁵ J  →  increase N for better accuracy
```

A flat $E(t)$ plot is the gold standard for numerical correctness.

---

## 📊 Simulation Outputs

The script generates **two plots**:

### 1 — Angular Displacement θ(t)

Plots θ₁ and θ₂ as functions of time. The transition from near-periodic to fully irregular motion — typically within the first 10–20 seconds — is a direct signature of chaos.

### 2 — Total Energy E(t)

Monitors $E = T + V$ over time. Any visible slope or oscillation in this curve indicates accumulated numerical error and calls for a finer step size.

---

## 🚀 Getting Started

**Install dependencies:**

```bash
pip install numpy matplotlib
```

**Run the simulation:**

```bash
python double_pendulum.py
```

All physical parameters (`g`, `l`, `m`) and integration settings (`N`, `a`, `b`) are defined at the top of the script and can be freely modified.

---

## 🔬 Physics Notes

> [!IMPORTANT]
> **Equal masses & lengths assumed.** These equations of motion hold only for the symmetric case $m_1 = m_2 = m$, $l_1 = l_2 = l$. Asymmetric pendulums require re-deriving the Lagrangian.

**On chaos:** The 90°/90° initial condition is firmly in the chaotic regime. Lyapunov exponents for this system are positive — meaning nearby trajectories diverge at an exponential rate. This is *not* a numerical artifact; it is physical.

**On RK4 vs. symplectic integrators:** RK4 is an excellent general-purpose integrator, but it is not *symplectic* — it does not preserve the Hamiltonian structure of the equations of motion. For very long simulations (thousands of seconds), energy-preserving methods like **Störmer-Verlet** or **symplectic Euler** are preferable. For the 100 s window used here, RK4 performs well.

---

## 📁 Project Structure

```
double-pendulum/
├── double_pendulum.py    ← simulation, integration, and plotting
└── README.md             ← this file
```

---

<div align="center">

<br>

```
"The present determines the future,
  but the approximate present
    does not approximately determine the future."
                              — Lorenz
```

<br>

**Classical Mechanics · Lagrangian Dynamics · Numerical Methods · Deterministic Chaos**

<br>

*Made with Python · numpy · matplotlib*

</div>