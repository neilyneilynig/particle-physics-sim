# ⚛️ Particle Physics Simulator

A real-time particle physics simulation with collisions, gravity, and interactive forces.

## Features

- 🎯 Real-time physics simulation with elastic collisions
- 🌌 Gravity and attraction/repulsion forces
- 🖱️ Mouse interaction - click and drag to attract particles
- ✨ Trail effects with configurable length
- 💥 Explode/Implode buttons for chaos
- 📊 Live FPS and collision counter

## Physics Implemented

- **Elastic collisions** with momentum conservation
- **Gravity** (configurable strength)
- **Center attraction/repulsion** force
- **Wall bouncing** with energy loss
- **Air friction** for realistic damping

## Controls

| Control | Description |
|---------|-------------|
| Click & Drag | Attract particles to cursor |
| Gravity Slider | Adjust gravitational pull |
| Particles Slider | Number of particles (50-1000) |
| Attraction Slider | Center force (-1 to 1) |
| Trail Slider | Particle trail length |
| RESET | Reinitialize simulation |
| EXPLODE | Push particles outward |
| IMPLODE | Pull particles to center |

## Run

Just open `index.html` in a browser. No dependencies required!

## The Math

Elastic collision between two particles:
```
v1' = v1 - (2m2/(m1+m2)) * <v1-v2, x1-x2> / |x1-x2|² * (x1-x2)
v2' = v2 - (2m1/(m1+m2)) * <v2-v1, x2-x1> / |x2-x1|² * (x2-x1)
```

## License

MIT
