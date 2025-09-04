# 3D Gravity Simulation

A real-time 3D gravity simulation built with OpenGL that demonstrates gravitational physics, spacetime curvature visualization, and interactive particle dynamics.

**Made by Haradhat Ramanathan**

## Overview

This project implements a sophisticated gravity simulation featuring:
- Real-time gravitational interactions between celestial bodies
- Dynamic spacetime grid visualization showing gravitational curvature
- Interactive particle creation and manipulation
- Realistic physics calculations based on Newton's law of universal gravitation
- 3D camera controls for exploring the simulation

## Features

- **Interactive Object Creation**: Click and drag to create new gravitational bodies
- **Mass Adjustment**: Hold right-click to increase object mass in real-time
- **Spacetime Visualization**: Grid warping shows gravitational effects on spacetime
- **Collision Detection**: Objects interact when they collide
- **Pause/Resume**: Toggle simulation with keyboard controls
- **Free Camera**: WASD movement with mouse look controls

## Physics Implementation

### Gravitational Force Calculation
The simulation uses Newton's law of universal gravitation:

```
F = G * (m1 * m2) / r²
```

Where:
- `G` = 6.6743e-11 (gravitational constant)
- `m1, m2` = masses of interacting objects
- `r` = distance between object centers

### Spacetime Curvature
The grid visualization demonstrates Einstein's concept of spacetime curvature using:

```
rs = (2 * G * M) / c²
dz = 2 * sqrt(rs * (distance - rs))
```

Where:
- `rs` = Schwarzschild radius
- `c` = speed of light (299,792,458 m/s)
- `M` = object mass
- Grid vertices are displaced vertically based on nearby masses

### Object Properties
- **Mass**: Determines gravitational influence and orbital dynamics
- **Density**: Used to calculate object radius (`r = ∛((3m)/(4πρ))`)
- **Velocity**: Updated each frame based on gravitational acceleration
- **Position**: Updated using velocity integration

## Architecture

### Core Components

1. **Object Class**: Encapsulates gravitational bodies with properties:
   - Position, velocity, mass, density, radius
   - Sphere mesh generation and rendering
   - Physics update methods

2. **Grid System**: Dynamic spacetime visualization:
   - Procedural grid generation
   - Real-time vertex displacement based on nearby masses
   - Center-of-mass tracking for grid positioning

3. **Physics Engine**: Per-frame calculations:
   - N-body gravitational interactions
   - Collision detection and response
   - Numerical integration for position updates

4. **Rendering Pipeline**: OpenGL-based graphics:
   - Vertex/fragment shaders with lighting
   - Dynamic mesh updates for mass changes
   - Transparency and glow effects

### Mathematical Framework

The simulation employs several mathematical concepts:

- **Spherical Coordinates**: Converting (r, θ, φ) to Cartesian for sphere generation
- **Vector Mathematics**: 3D position, velocity, and acceleration calculations
- **Matrix Transformations**: Model-view-projection matrices for 3D rendering
- **Numerical Integration**: Euler method for velocity/position updates
- **Inverse Square Law**: Distance-based force calculations

## Controls

### Camera
- **WASD**: Move camera horizontally
- **Space/Shift**: Move camera up/down
- **Mouse**: Look around
- **Scroll**: Zoom in/out

### Simulation
- **Left Click**: Create new object
- **Right Click (Hold)**: Increase object mass while creating
- **Arrow Keys**: Move object during creation
- **K**: Pause/resume simulation
- **Q**: Quit

## Technical Requirements

- OpenGL 3.3+
- GLFW (window management)
- GLEW (OpenGL extension loading)
- GLM (mathematics library)
- C++17 compiler

## Building

```bash
g++ -std=c++17 gravity_sim.cpp -o gravity_sim.exe -lglfw3 -lopengl32 -lgdi32 -lglew32
```

## Simulation Parameters

- **Initial Mass**: 10²² kg (configurable)
- **Size Ratio**: 30,000:1 scale factor
- **Time Step**: Approximately 1/94th real-time
- **Grid Size**: 20,000 units with 25 divisions
- **View Distance**: Up to 750,000 units

## Physics Accuracy

While simplified for real-time performance, the simulation maintains physical accuracy in:
- Gravitational force calculations
- Conservation of momentum
- Orbital mechanics principles
- Relative mass-to-size relationships

The spacetime curvature visualization provides an intuitive representation of how mass warps space according to general relativity principles.
