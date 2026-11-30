# Planet Physics Simulation

A real-time, N-body solar system simulation written from scratch in **C++ and OpenGL**. Planets attract each other with Newtonian gravity, are rendered as lit 3D spheres, and bend a spacetime-style grid beneath them using Flamm's paraboloid.

No physics engine and no game engine: just vector math, a gravity loop, and OpenGL.

https://github.com/user-attachments/assets/48fb3e1d-cb70-43cf-9f0e-8664d51b49f3

<p align="center">
  <a href="A%20Guide%20to%20PLanet%20Physics%20simulations.pdf"><b>Read the full guide (PDF)</b></a>
</p>

---

## Features

- **N-body gravity**: every body pulls on every other body, so orbits emerge naturally instead of being scripted.
- **Softened gravity** that stays numerically stable when two bodies get close.
- **Procedural 3D spheres** built from latitude/longitude parametric equations (no model files).
- **Dot-product lighting**: each vertex is shaded by how much its normal faces the sun, with an ambient floor so the night side is never fully black.
- **Spacetime grid deformation**: a floor grid dips beneath every body using the Schwarzschild radius and Flamm's paraboloid, so heavier bodies carve deeper wells.
- **Orbit camera** with keyboard yaw, pitch, and zoom.

## How it works

The project is documented in detail in the [guide](A%20Guide%20to%20PLanet%20Physics%20simulations.pdf). Here is the short version.

### 1. Gravity and integration

Every frame, each body sums the acceleration contributed by all the others:

```
r²  = Δx² + Δy² + Δz² + 25          // +25 softening avoids division by ~0
a   = G · m_other / r²
a_axis += a · (Δaxis / r)           // project onto each axis
```

Velocities are updated first for **all** bodies, then positions, which is semi-implicit (symplectic) Euler. It is simple and keeps orbits much more stable than plain Euler.

```
v += a · dt
p += v · dt
```

Initial speeds are chosen close to circular-orbit speed, `v ≈ √(G·M / r)`, so planets start in near-circular orbits. For example, the Earth-like planet at distance 140 from a sun of mass 4000 gets `v ≈ 4.1`.

### 2. Sphere rendering

Vertices come from two angles, θ (latitude, 0 → π) and φ (longitude, 0 → 2π):

```
x = Cx + R · sin(θ) · cos(φ)
y = Cy + R · cos(θ)
z = Cz + R · sin(θ) · sin(φ)
```

The sphere is drawn as a stack of `GL_TRIANGLE_STRIP`s (20 stacks × 30 slices).

### 3. Lighting

The outward normal of a vertex on a sphere is simply its unit offset from the center. Brightness comes from its dot product with the unit vector pointing toward the sun:

```
light = 0.15 + 0.85 · max(dot(normal, toSun), 0)
```

### 4. Gravity-well grid

For every grid point, each body lowers the height using Flamm's paraboloid, the embedding diagram of the Schwarzschild solution:

```
r_s = 2 · G · m / c²
y  += 2 · √( r_s · (r − r_s) )
```

The contributions of all bodies are summed on top of a base height, which produces the funnel shapes you see under the planets.

## Controls

| Key | Action |
|-----|--------|
| `A` / `D` | Orbit camera left / right |
| `W` / `S` | Tilt camera up / down |
| `E` / `Q` | Zoom in / out |

Camera movement is applied per frame, so its speed depends on your frame rate (VSync is enabled).

## Building

### Requirements

- A C++11 (or newer) compiler
- [GLFW 3](https://www.glfw.org/)
- [GLEW](https://glew.sourceforge.net/)
- [GLM](https://github.com/g-truc/glm) (header-only)
- OpenGL 2.1+ (the project uses the fixed-function pipeline)

### macOS (Homebrew)

```bash
brew install glfw glew glm
g++ main.cpp -o sim -std=c++11 \
  -I/opt/homebrew/include -L/opt/homebrew/lib \
  -lglfw -lGLEW -framework OpenGL
./sim
```

> On Intel Macs, replace `/opt/homebrew` with `/usr/local`. You may also add `-DGL_SILENCE_DEPRECATION` to silence Apple's OpenGL deprecation warnings.

### Linux (Debian/Ubuntu)

```bash
sudo apt install build-essential libglfw3-dev libglew-dev libglm-dev
g++ main.cpp -o sim -std=c++11 -lglfw -lGLEW -lGL
./sim
```

### Windows (MSYS2 / MinGW-w64)

```bash
pacman -S mingw-w64-x86_64-glfw mingw-w64-x86_64-glew mingw-w64-x86_64-glm
g++ main.cpp -o sim.exe -std=c++11 -lglfw3 -lglew32 -lopengl32 -lgdi32
./sim.exe
```

> Exact flags can vary with your setup. If linking fails, check the library names and paths for your install.

### Prebuilt binaries

The repository also includes prebuilt binaries: `sim` (macOS) and `sim.exe` (Windows). If one doesn't start on your machine, build from source using the steps above.

## Configuration

Everything interesting is tweakable at the top of `main.cpp` or in the `planets` list inside `main()`.

| Constant | Default | Meaning |
|----------|---------|---------|
| `G` | `0.6` | Gravitational constant (simulation units) |
| `dt` | `0.05` | Time step per frame |
| `C` | `20.0` | "Speed of light", which controls the Schwarzschild radius and well shape |

Each planet is one line:

```cpp
//  x    y  z   vx   vy   vz   radius  mass  r     g     b
{140,  0, 0, 0.0, 0.0, 4.1,    16,    20, 0.35, 0.62, 1.00},
```

Try adding a planet, changing a mass, or giving a body a slightly different velocity to see how the system reacts.

### Default system

| Body | Mass | Radius | Notes |
|------|------|--------|-------|
| Sun | 4000 | 40 | Light source and dominant well |
| Earth | 20 | 16 | Near-circular orbit |
| Mars | 12 | 12 | Starts diagonally opposite Earth |
| Saggar | 14 | 14 | Slightly inclined orbit |

## Project structure

```
.
├── main.cpp                                  # the entire simulation (engine, physics, rendering)
├── A Guide to PLanet Physics simulations.pdf # full documentation of the math and ideas
├── sim / sim.exe                             # prebuilt binaries (macOS / Windows)
└── README.md
```

## Known limitations

- **Fixed-function OpenGL** (`glBegin`/`glEnd`): easy to read and great for learning, but deprecated and slow compared with VBOs and shaders.
- **Frame-rate dependent**: the physics step runs once per frame with a constant `dt`.
- **Momentum is not re-centered**: the sun also feels the planets' pull, so the whole system can slowly drift.
- **No collisions**: bodies pass through each other (softening only prevents force spikes).
- **O(N²) force calculation**: fine for a handful of bodies, but it will not scale to thousands.
- The grid is a visual analogy for gravity wells, not a physically exact simulation of general relativity.

## Ideas for the future

- [ ] Move rendering to modern OpenGL (VAOs, VBOs, GLSL shaders)
- [ ] Fixed-timestep loop with an accumulator
- [ ] Higher-order integrators (Velocity Verlet or RK4) and an energy-drift comparison
- [ ] Orbit trails
- [ ] Mouse-controlled camera and click-to-add planets
- [ ] Collisions and merging
- [ ] Barnes-Hut tree for large N

## Credits

- Inspired by the videos and projects of **kavan**: [YouTube](https://youtube.com/@kevkev-70) · [Website](https://build.kavang.com)
- Built with [GLFW](https://www.glfw.org/), [GLEW](https://glew.sourceforge.net/), and [GLM](https://github.com/g-truc/glm).

## Author

**Suliman Ashraf Suliman Al Suweiti**
Computer Science student · [GitHub: Greenish420](https://github.com/Greenish420)
