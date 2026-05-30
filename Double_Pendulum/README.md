# 🌀 Double Pendulum Simulation

**Andrews Agyemang-Duah & Gabriel Tanaka Gozo**  
Department of Physics, Gettysburg College — Computational Physics

---

## 📖 Overview

A numerical simulation of the **double pendulum** — one of the most iconic systems in classical chaotic dynamics. Using the **fourth-order Runge-Kutta (RK4)** method to solve the equations of motion derived via the **Euler-Lagrange formalism**, the simulation tracks the system's behavior over 100 seconds and produces animated visualizations of both the pendulum trajectory and energy evolution.

> **Key Result:** Total mechanical energy is conserved throughout the simulation, validating the numerical approach. The system exhibits clear sensitivity to initial conditions — a hallmark of classical chaos.

---

## ✨ Features

- Numerically solves the **4 coupled first-order ODEs** derived from the double pendulum Lagrangian
- Tracks angular displacements, velocities, and Cartesian coordinates of both bobs
- Animated real-time visualization of pendulum motion
- Energy plots (kinetic, potential, and total) over time
- Step-size comparison demonstrating RK4 truncation error behavior

---

## 🔭 Physical Model

### System Description

Two point masses of equal mass `m` are attached to massless rigid rods of equal length `l`. The upper rod connects to a fixed frictionless pivot. The system is fully described by two generalized coordinates:

| Symbol | Meaning |
|--------|---------|
| θ₁ | Angle of upper arm from vertical |
| θ₂ | Angle of lower arm from vertical |
| ω₁ | Angular velocity of upper arm |
| ω₂ | Angular velocity of lower arm |

### Lagrangian

The total kinetic and potential energies are:

$$T = ml^2\left[\dot{\theta}_1^2 + \tfrac{1}{2}\dot{\theta}_2^2 + \dot{\theta}_1\dot{\theta}_2\cos(\theta_1 - \theta_2)\right]$$

$$V = -mgl(2\cos\theta_1 + \cos\theta_2)$$

Applying the **Euler-Lagrange equations** yields two coupled nonlinear ODEs:

```
2θ̈₁ + θ̈₂ cos(θ₁−θ₂) + θ̇₂² sin(θ₁−θ₂) + 2(g/l) sin θ₁ = 0
θ̈₂ + θ̈₁ cos(θ₁−θ₂) − θ̇₁² sin(θ₁−θ₂) + (g/l) sin θ₂ = 0
```

### First-Order Reduction

To apply RK4, these are reduced to a 4D first-order system with state vector **r** = [θ₁, θ₂, ω₁, ω₂]:

```
ω̇₁ = −[ω₁² sin(2θ₁−2θ₂) + 2ω₂² sin(θ₁−θ₂) + (g/l)(sin(θ₁−2θ₂) + 3 sin θ₁)] / [3 − cos(2θ₁−2θ₂)]

ω̇₂ = [4ω₁² sin(θ₁−θ₂) + ω₂² sin(2θ₁−2θ₂) + 2(g/l)(sin(2θ₁−θ₂) − sin θ₂)] / [3 − cos(2θ₁−2θ₂)]
```

---

## ⚙️ Simulation Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| `g` | 9.81 m/s² | Gravitational acceleration |
| `l` | 0.4 m | Arm length |
| `m` | 1.0 kg | Bob mass |
| `θ₁₀, θ₂₀` | 90°, 90° | Initial angles |
| `ω₁₀, ω₂₀` | 0, 0 rad/s | Initial angular velocities |
| `t` | 0 → 100 s | Simulation duration |
| `N` | 100,000 | Number of time steps |
| `h` | 0.001 s | Step size |

---

## 🧮 Algorithm: Fourth-Order Runge-Kutta (RK4)

At each time step `h`, the state vector is advanced via:

```python
k₁ = h · f(r, t)
k₂ = h · f(r + k₁/2, t + h/2)
k₃ = h · f(r + k₂/2, t + h/2)
k₄ = h · f(r + k₃,   t + h)

r  = r + (k₁ + 2k₂ + 2k₃ + k₄) / 6
```

Where `f(r, t)` implements the four coupled first-order ODEs and returns the derivative array [θ̇₁, θ̇₂, ω̇₁, ω̇₂].

---

## 📊 Results

### Angular Trajectories
The angles θ₁ and θ₂ initially evolve in a highly correlated pattern. After approximately **2–3 seconds**, they abruptly diverge — the lower bob begins tracing a complex, non-repeating fractal-like path, visually confirming the **onset of chaos**.

### Energy Conservation
The simulation reveals the expected complementary relationship between kinetic and potential energy: as one increases, the other decreases by an equal amount — consistent with conservation of total mechanical energy in a frictionless system.

### Step-Size Sensitivity (Truncation Error)

| Step Size `h` | Energy Drift |
|---------------|-------------|
| 0.1 s | Significant drift |
| 0.01 s | Moderate drift |
| 0.001 s | Minimal drift ✅ |
| 0.0001 s | Negligible drift |

RK4 accumulates small truncation errors at each step. The simulation is reliable for short-to-medium timescales provided the step size is sufficiently small.

---

## 🔬 Further Development

- **Lyapunov Exponents:** Run two simulations with initial angles offset by a small perturbation δθ and plot `|Δθ(t)|` on a log scale to quantitatively measure the degree of chaos.
- **Symplectic Integrators:** Replace RK4 with a Verlet or Leapfrog integrator for perfect phase-space volume conservation and zero long-term energy drift.
- **Variable Parameters:** Expose arm lengths, masses, and initial conditions as user-adjustable inputs to explore the broader parameter space.

---

## 🛠️ Dependencies

```bash
pip install numpy matplotlib
```

| Library | Usage |
|---------|-------|
| `numpy` | Numerical operations (sin, cos, array, arange, radians) |
| `matplotlib` | Plotting and animation (`FuncAnimation`, `IPython.display.HTML`) |

---

## 👥 Contributions

| Author | Contributions |
|--------|--------------|
| **Andrews Agyemang-Duah** | RK4 implementation, equations of motion, energy conservation verification, paper (Abstract → Simulation Program), presentation slides 1–7 |
| **Gabriel Tanaka Gozo** | Pendulum and energy animations, paper (Results → References), presentation slides 8–14 |

---

## 📚 References

- M. Newman, *Computational Physics*, revised ed. CreateSpace Independent Publishing, 2013.

---

*Department of Physics, Gettysburg College — Computational Physics*