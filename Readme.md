# ⚡ Computational Physics Laboratory

<div align="center">

██████╗ ██████╗ ███╗   ███╗██████╗     ██╗  ██╗  
██╔════╝██╔═══██╗████╗ ████║██╔══██╗    ██║  ██║  
██║     ██║   ██║██╔████╔██║██████╔╝    ███████║  
██║     ██║   ██║██║╚██╔╝██║██╔═══╝     ██╔══██║  
╚██████╗╚██████╔╝██║ ╚═╝ ██║██║         ██║  ██║  
 ╚═════╝ ╚═════╝ ╚═╝     ╚═╝╚═╝         ╚═╝  ╚═╝  

### *Where physics meets computation*

<br>

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Scientific-013243?style=flat-square&logo=numpy)
![SciPy](https://img.shields.io/badge/SciPy-Advanced-8CAAE6?style=flat-square)
![Matplotlib](https://img.shields.io/badge/Visualization-Matplotlib-11557C?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)

</div>

---

## 🚀 Overview

This repository is a **computational playground for physics** — built to simulate systems where analytical solutions break down.

From chaotic motion to quantum behavior, each module explores how **simple rules lead to complex, emergent phenomena**.

> *“The purpose of computation is insight, not numbers.”* — Richard Hamming

---

## 🧪 Featured Simulations

### 🔹 Double Pendulum — *Chaos in Motion*
**Domain:** Lagrangian Mechanics  
**Method:** RK4 Integration  

A nonlinear system exhibiting **deterministic chaos** — extremely sensitive to initial conditions.

**Highlights**
- Lyapunov exponent estimation  
- Phase space visualization  
- Ensemble-based sensitivity analysis  

---

### 🔹 N-Body Orbital Simulator — *Gravity Unleashed*
**Domain:** Classical Gravitation  
**Method:** Velocity Verlet  

Simulates interacting bodies with **long-term energy stability**.

**Highlights**
- Stable orbital configurations  
- Gravitational slingshots  
- Galactic collision modeling  

---

### 🔹 Ising Model — *Emergence & Phase Transitions*
**Domain:** Statistical Mechanics  
**Method:** Metropolis–Hastings (MCMC)  

Shows how **local interactions create global order**.

**Highlights**
- Magnetization & symmetry breaking  
- Critical behavior near \(T_c\)  
- Finite-size scaling  

---

### 🔹 Quantum Wavepacket Scattering — *Quantum Dynamics*
**Domain:** Quantum Mechanics (TDSE)  
**Method:** Split-Step Fourier / Crank–Nicolson  

Simulates wavepacket evolution through a potential barrier.

**Highlights**
- Quantum tunneling  
- Reflection & transmission  
- Interference & dispersion  

---

## 🧠 Mathematical Core

All simulations reduce to solving:

\[
\frac{d\mathbf{y}}{dt} = f(t, \mathbf{y})
\]

### Runge–Kutta (RK4)

\[
y_{n+1} = y_n + \frac{h}{6}(k_1 + 2k_2 + 2k_3 + k_4)
\]

- Local error: \( \mathcal{O}(h^5) \)  
- Global error: \( \mathcal{O}(h^4) \)

### Why Symplectic Methods?

For Hamiltonian systems:
- Preserve energy over long simulations  
- Maintain phase-space structure  
- Essential for orbital dynamics  

---

## 🛠 Tech Stack

| Layer | Tools |
|------|------|
| Language | Python 3.10+ |
| Numerics | NumPy · SciPy |
| Visualization | Matplotlib · Manim |
| Performance | Numba (JIT) |

---

## ⚙️ Getting Started

```bash
# Clone repository
git clone https://github.com/AndrewsDuah/Computational-Physics-Projects-.git
cd Computational-Physics-Projects-

# Install dependencies
pip install -r requirements.txt
