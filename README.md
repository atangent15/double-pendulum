# 🎯 Double Pendulum Simulation

A real-time chaotic double pendulum simulation built with vanilla HTML5 Canvas and JavaScript.

![demo](https://img.shields.io/badge/demo-GitHub%20Pages-blue)

## Features

- **RK4 integration** for accurate physics
- **Rainbow trail** showing the chaotic path of the second bob
- **Interactive controls**: gravity, trail length, damping
- **Click to reset** with random initial angles
- **Pause/Play** support

## Run Locally

Just open `index.html` in a browser. No build step, no dependencies.

## Deploy

Enable GitHub Pages (source: root, branch: main) and it's live.

## Physics

The double pendulum is a classic example of a chaotic system — small changes in initial conditions lead to wildly different trajectories. The simulation uses 4th-order Runge-Kutta integration for numerical stability.

## License

MIT
