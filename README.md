# Particle Manipulation Studio

2,500 particles and four ways to push them around with your cursor. Each particle has its own velocity, friction, and color; faster particles burn brighter and shift warmer, so you can read the energy in the field at a glance. Before you first move the mouse, a slow invisible hand wanders the field so the page is never sitting still.

Play: https://shimrana00-ux.github.io/particle-studio/

![Particle Manipulation Studio demo](demo.svg)

## Tools

- **Attractor** — pulls particles toward your cursor
- **Repulsor** — blasts them away
- **Vortex** — mostly tangential force with a slight inward pull, so the swirl keeps feeding itself
- **Orbit well** — settles particles onto a spinning ring around your cursor instead of collapsing into it

Hold the mouse down to boost any tool. Keys **1–4** switch tools. The amber ring shows your current reach.

## Controls

- **Strength** — force multiplier
- **Reach** — radius of influence, 60 to 460 px
- **Friction** — low values feel like honey, high values let particles slingshot and coast
- **Trail** — how slowly old frames fade

## Presets

- **Scatter** — random impulse for every particle
- **Grid** — particles spring back to a neat lattice (then disturb it)
- **Ring** — a pre-spinning ring formation in the center of the screen

## Running it locally

Open `index.html` in any browser. Single file, no dependencies.

Built by Shimran Alam.
