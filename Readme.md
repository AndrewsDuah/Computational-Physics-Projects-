\# 🌌 Computational Physics Projects



Welcome to the \*\*Computational Physics\*\* repository. This collection serves as a digital laboratory where the laws of the universe meet numerical methods. From chaotic dynamics to quantum simulations, these projects explore physical phenomena through the lens of computation.



\---



\## 🚀 Overview



The primary goal of this repository is to implement, visualize, and analyze complex physical systems that are often impossible to solve analytically. By using numerical integration, stochastic modeling, and iterative solvers, we can observe emergent behaviors in high-fidelity simulations.



\## 🔬 Featured Projects



\### 1. The Double Pendulum (Chaotic Dynamics)

A classic example of a simple physical system that exhibits extreme sensitivity to initial conditions.

\* \*\*Physics:\*\* Lagrangian mechanics and the Euler-Lagrange equations.

\* \*\*Method:\*\* 4th Order Runge-Kutta (RK4) integration.

\* \*\*Highlight:\*\* Real-time Lyapunov exponent calculation and phase space mapping.



\### 2. N-Body Orbital Simulator

Simulates the gravitational interaction between multiple celestial bodies.

\* \*\*Physics:\*\* Newton's Law of Universal Gravitation.

\* \*\*Method:\*\* Velocity Verlet integration for energy conservation.

\* \*\*Highlight:\*\* Stable orbits, slingshot maneuvers, and galactic collision modeling.



\### 3. Ising Model (Statistical Mechanics)

A mathematical model of ferromagnetism in statistical mechanics.

\* \*\*Physics:\*\* Phase transitions and the Metropolis-Hastings algorithm.

\* \*\*Method:\*\* Monte Carlo Markov Chain (MCMC).

\* \*\*Highlight:\*\* Observation of spontaneous magnetization at the critical temperature.



\### 4. Quantum Wavepacket Scattering

Visualizing the evolution of a quantum state encountering a potential barrier.

\* \*\*Physics:\*\* The Time-Dependent Schrödinger Equation (TDSE).

\* \*\*Method:\*\* Split-Step Fourier Method (SSFM) or Crank-Nicolson.

\* \*\*Highlight:\*\* Quantum tunneling effects and wave interference patterns.



\---



\## 🛠 Tech Stack



\* \*\*Language:\*\* Python 3.10+

\* \*\*Libraries:\*\* \* `NumPy` \& `SciPy`: For high-performance numerical computation.

&#x20;   \* `Matplotlib` \& `Manim`: For static and cinematic visualizations.

&#x20;   \* `Numba`: JIT compilation for physics-heavy loops.



\---



\## 📐 Mathematical Foundations



Most simulations in this repo involve solving systems of Ordinary Differential Equations (ODEs). For a state vector $\\mathbf{y}$ and time $t$, we generally solve:



$$\\frac{d\\mathbf{y}}{dt} = f(t, \\mathbf{y})$$



Using the RK4 method, we iterate through time steps $h$:



$$k\_1 = f(t\_n, y\_n)$$

$$k\_2 = f(t\_n + \\frac{h}{2}, y\_n + h\\frac{k\_1}{2})$$

$$k\_3 = f(t\_n + \\frac{h}{2}, y\_n + h\\frac{k\_2}{2})$$

$$k\_4 = f(t\_n + h, y\_n + hk\_3)$$

$$y\_{n+1} = y\_n + \\frac{h}{6}(k\_1 + 2k\_2 + 2k\_3 + k\_4)$$



\---



\## 🚦 Getting Started



1\.  \*\*Clone the Repo:\*\*

&#x20;   ```bash

&#x20;   git clone \[https://github.com/yourusername/computational-physics.git](https://github.com/yourusername/computational-physics.git)

&#x20;   ```

2\.  \*\*Install Dependencies:\*\*

&#x20;   ```bash

&#x20;   pip install -r requirements.txt

&#x20;   ```

3\.  \*\*Run a Simulation:\*\*

&#x20;   ```bash

&#x20;   python double\_pendulum/main.py

&#x20;   ```



\## 🤝 Contributing

Contributions are what make the open-source community an amazing place to learn! If you have a suggestion for a new simulation (e.g., Fluid Dynamics, Lattice Boltzmann, or General Relativity), please fork the repo and create a pull request.



\---

\*Developed with ❤️ for Physics and Code.\*

