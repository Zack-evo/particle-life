![GitHub repo size](https://img.shields.io/github/repo-size/hunar4321/life_code)
![GitHub](https://img.shields.io/github/license/hunar4321/life_code)

# Particle Life Simulation

A simple program to simulate primitive Artificial Life using simple rules of attraction or repulsion among atom-like particles, producing complex self-organizing life-like patterns. Excluding the GUI elements, the code is less than a page. The video tutorial and walkthrough are available below.

> **This is a fork.** The original project is [hunar4321/particle-life](https://github.com/hunar4321/particle-life)
> by Hunar Ahmad. This fork adds wrap-around topology, parallel physics, and
> settings presets to the JavaScript version. See
> [What this fork adds](#what-this-fork-adds) below. Credit for the idea, the
> original implementation, and all of the C++ and Python code belongs upstream.

Learn More Here (YouTube video tutorial):
-----------------------------------------------
https://youtu.be/0Kx4Y9TVMGg

Online Demo (JavaScript version, upstream):
-------------
Click here for a live demo (JavaScript):
  - 2d - https://hunar4321.github.io/particle-life/particle_life.html
  - 3d - https://hunar4321.github.io/particle-life/particle_life_3d.html

The demo above runs the *upstream* version. This fork's version is not
deployed; run `particle_life.html` from your own copy instead (see
[Running this fork](#running-this-fork)).

---

## What this fork adds

![The fork running: recording indicator, torus enabled, 8 workers](images/fork-overview.png)

*All four additions in one frame: the recording indicator at the top-left, the
torus checkbox, Workers set to 8, and the Save/Load settings buttons — all in
the Config panel at the right.*

All changes are confined to `particle_life.html` (the 2D JavaScript version).
The C++, Python, Lua and 3D variants are untouched.

### Torus topology (on by default)

The world is no longer a box with walls. Opposite edges are joined, so an atom
leaving the right edge re-enters at the left with its velocity unchanged — the
same for top and bottom. Toggle with **Config → Torus (wrap edges)**.

![Torus and Workers controls, with Wall Repel greyed out](images/fork-torus-workers.png)

*Torus is checked and Workers is set to 8. Wall Repel is greyed out because it
is meaningless on a torus — it would leave a repulsion band along the seam.*

Making this seamless needed more than a coordinate wrap:

- **Forces** use the minimum image convention, so atoms interact across the
  seam instead of only across the canvas.
- **Rendering** draws ghost images of atoms and cluster rings just past the
  opposite edge, so anything straddling the seam is not sliced in half.
- **Interaction lines** are drawn to the wrapped neighbour position, so a line
  crossing the seam stays short instead of spanning the whole canvas.
- **Spawning** fills the whole world rather than the old 50px inset, which
  would have left an empty strip along the seam at t=0.
- **Wall Repel** is disabled and greyed out while torus is on; it would
  otherwise leave a permanent repulsion band along the seam.

Turn torus off to get the original bounded behaviour, which is unchanged and
bit-identical to upstream.

### Parallel physics

The force loop is O(atoms²) and dominated the frame. It now runs across worker
threads, one shard of the outer loop per worker.

Measured on an i5-8350U (4 cores / 8 threads), 6 colours × 500 atoms:

| | physics step | whole frame |
|---|---|---|
| 1 thread | 104–110 ms | ~10 fps |
| 8 workers | 33 ms | ~20 fps |

About 3.2× on the physics step, and closer to 2× end to end — rendering 3000
atoms stays on the main thread at ~16 ms and becomes the floor. The 3.2×
rather than 8× is expected: four physical cores with hyperthreading.

The parallel and single-threaded paths produce **identical** results
(maximum difference 0.0 across torus on/off, gravity, wall repel and click
pulse, at 1, 3 and 8 workers). Set **Config → Workers** to the number of
threads you want, or 0 to run single-threaded for comparison.

Notes:

- No `SharedArrayBuffer` is used. It requires cross-origin isolation, which
  this page does not have, so state moves by message passing.
- Positions travel as `Float64`. A `Float32` round trip quantises them to about
  seven significant digits, which is enough drift to visibly diverge in a
  chaotic simulation.
- **Draw Lines** forces the single-threaded path, because line drawing happens
  inside the force loop. Expect the framerate to drop when it is on.

### Saved presets (JSON)

**Config → Save settings (.json)** writes a `.json` file; **Load settings
(.json)** reads one back. A preset stores the seed, colour count, atoms per
colour, atom radius, time scale, viscosity, gravity, wall repel, click-pulse
duration, random exploration settings, worker count, torus flag, drawing
toggles, background colour, the full rules matrix, per-colour radii, and every
atom position.

Positions are stored rather than replayed from the seed, because spawning
depends on canvas size — replaying a seed in a different window would put the
atoms somewhere else. Storing the rules matrix explicitly also means anything
produced by **Random Exploration** survives, which the seed alone never could.

Presets are rescaled to the current window on load, so a file saved at
900×720 opens proportionally in a 1800×1440 canvas. Loading rebuilds the GUI to
match the restored colour count.

Unknown fields fall back to their current value and out-of-range values are
clamped, so a hand-edited or older file still loads what it can.

### Recording indicator

The **Export → Video: Start / stop** button now shows a red dot and elapsed
time in the top-left of the viewport while a recording is running. It is drawn
outside the canvas, so it never appears in the exported video, and it is driven
by the recorder's own start/stop/error events — if recording fails to start, the
badge stays off rather than claiming otherwise.

![The recording indicator, top-left, showing REC 00:11](images/fork-recording-indicator.png)

---

## Running this fork

No build step and no server. Open the file directly:

```
xdg-open particle_life.html
```

or point a browser at `file:///path/to/particle-life/particle_life.html`.

Append `#<seed>` to the URL to start from a specific seed, e.g.
`particle_life.html#91651088029`.

The only external dependency is `lil-gui` from a CDN, which needs network
access on first load.

## Controls

| Config | |
|---|---|
| Reset | re-spawn atoms with the current seed |
| Random Rules | new rules from a new seed |
| Symmetric Rules | average each rule pair so A→B equals B→A |
| Torus (wrap edges) | wrap-around topology, on by default |
| Workers | physics threads; 0 runs single-threaded |
| Save / Load settings | JSON presets |
| Number of Colors | 1–7 (the upstream README's "four particle types" is out of date) |
| Atoms per-color | up to 1000 |
| Time Scale, Viscosity, Gravity | dynamics |
| Click Pulse Duration | strength of the click impulse |
| Wall Repel | edge repulsion; only active when torus is off |

**Drawings**

| Drawings | |
|---|---|
| Radius | atom size |
| Circle Shape | draw atoms as circles rather than squares |
| Track Clusters | draw rings around detected clusters |
| Draw Lines | draw lines between interacting atoms (slow; disables workers) |
| Background Color | |

Keyboard, with the canvas focused:

- `r` — random rules
- `s` — symmetric rules
- `o` — reset atoms
- `t` — toggle Track Clusters

Click the canvas to apply an impulse at the cursor; **shift-click** pulls
instead of pushes.

## Known issues

- **Video export is mislabeled.** The recorder is created without an explicit
  `mimeType`, so Chromium records WebM, but the Blob is typed `video/mp4` and
  the download carries no file extension. Some players cope; some do not. The
  image export is likewise saved without a `.png` extension.
- **Cluster tracking has a bug.** `trackClusters()` clears its accumulators
  with `for (let a of accums) a = [...]`, which only rebinds the loop variable,
  so the sums are never reset. Cluster centroids can drift. Pre-existing in
  upstream.
- Rendering is the bottleneck once physics is parallelised; every atom is
  redrawn each frame with no culling or spatial index.

---

Interface (C++ version)
--------------------------------------------------------
![](images/interface.jpg)

Example Results
--------------------------------------------------------
![](images/big_pic.jpg)

Some Interesting Patterns to Reproduce:
-------------------------------------
You do not need to be exact with the parameters to reproduce these patterns. The best way to get interesting patterns is to first try random parameter explorations, once you find an interesting pattern, try fine-tuning it gradually. To avoid becoming stuck at a local maximum, you can make some occasional big parameter jumps. In this way interesting and different patterns shall keep poping up.

![](images/some_patterns.jpg)

To use the C++ version:
-------------
Download this repo. unzip the file then go to /particle_life/bin/ folder and click on particle_life.exe

Code:
----------------
The source code is available in C++, JavaScript, and Python.
Watch this YouTube video for a walkthrough tutorial: https://youtu.be/0Kx4Y9TVMGg

If you would like to contribute to the C++ program, the core algorithm is the first 100 lines of code at:  "/particle_life/src/ofApp.cpp". The rest are GUI components and rendering controls which are provided by the openFrameworks library an opensource and easy-to-use image rendering library.

To start, download this repository then download openFrameworks library from here: https://openframeworks.cc/. Use openFramework's projectGenerator and import /particle_life/ folder to the project.

Alternatively, generate a new openFramework project and add ofxGui. Once the project files are generated replace the /src/ folder with the one provided here.

You can now compile the C++ code on your machine.

The minimal JavaScript version:
-------------------------------------
`particle_life.html` in this fork is the optimized version. The original
single-page demonstration is kept below for reference — it has no GUI, no
torus, and no workers, which makes it a clearer illustration of the core idea.

```html
<canvas id="life" width="500" height="500"></canvas>
<script>
  //Hunar Ahmad @ brainxyz
  m = document.getElementById("life").getContext("2d");
  draw = (x, y, c, s) => {
    m.fillStyle = c;
    m.fillRect(x, y, s, s);
  };
  atoms = [];
  atom = (x, y, c) => {
    return { x: x, y: y, vx: 0, vy: 0, color: c };
  };
  random = () => {
    return Math.random() * 400 + 50;
  };
  create = (number, color) => {
    group = [];
    for (let i = 0; i < number; i++) {
      group.push(atom(random(), random(), color));
      atoms.push(group[i]);
    }
    return group;
  };
  rule = (atoms1, atoms2, g) => {
    for (let i = 0; i < atoms1.length; i++) {
      fx = 0;
      fy = 0;
      for (let j = 0; j < atoms2.length; j++) {
        a = atoms1[i];
        b = atoms2[j];
        dx = a.x - b.x;
        dy = a.y - b.y;
        d = Math.sqrt(dx * dx + dy * dy);
        if (d > 0 && d < 80) {
          F = (g * 1) / d;
          fx += F * dx;
          fy += F * dy;
        }
      }
      a.vx = (a.vx + fx) * 0.5;
      a.vy = (a.vy + fy) * 0.5;
      a.x += a.vx;
      a.y += a.vy;
      if (a.x <= 0 || a.x >= 500) { a.vx *= -1; }
      if (a.y <= 0 || a.y >= 500) { a.vy *= -1; }
    }
  };
  yellow = create(200, "yellow");
  red = create(200, "red");
  green = create(200, "green");
  update = () => {
    rule(green, green, -0.32);
    rule(green, red, -0.17);
    rule(green, yellow, 0.34);
    rule(red, red, -0.1);
    rule(red, green, -0.34);
    rule(yellow, yellow, 0.15);
    rule(yellow, green, -0.2);
    m.clearRect(0, 0, 500, 500);
    draw(0, 0, "black", 500);
    for (i = 0; i < atoms.length; i++) {
      draw(atoms[i].x, atoms[i].y, atoms[i].color, 5);
    }
    requestAnimationFrame(update);
  };
  update();
</script>
```
</br>

Other Ports:
-----------------------
- [Godot](https://github.com/NiclasEriksen/game-of-leif)
- [Rust](https://github.com/ChevyRay/smarticles)
- [Go-1](https://github.com/sikora507/go-artificial-life), [Go-2](https://github.com/fglo/particles-rules-of-attraction), [Go-3](https://github.com/youssefboulmalf/Particle-Life-Go)
- [Python](https://github.com/gianfa/pyrticleslife)
- [Lua](https://github.com/ravener/love-life)
- [QB64-PE](https://github.com/a740g/Particle-Life)
- [Webgl](https://github.com/CapsAdmin/webgl-particles)
- [Java](https://github.com/helloimalemur/ParticleSimulation)
- [C# Winforms](https://github.com/BlinkSun/ParticleLifeSimulation)
- [FreeBasic](https://www.freebasic.net/forum/viewtopic.php?p=294331#p294331)
- [Julia](https://github.com/RomeoV/ParticleLife.jl)
- [Flutter](https://github.com/JillyTaboga/particles)


Related topics:
--------------------
Particle Life Simulation,
Primordial Soup - Evolution,
Conway's game of life,
Cellular automata,
Self organzing patterns,

This project was inspired by: Jeffery Ventrella's Clusters http://www.ventrella.com/Clusters/. I do not have access to Ventrella's code but I guess the main difference of this project from the other particle life projects is that I did not implement collision detection and this made simulating thousands of particles possible in real-time. Also, I added GUI controls to change the parameters in real-time allowing easy fine-tuning and exploration, hence, I was able to find some never-seen-before patterns emerge form some extremely simple models of relations.
The code here is probably an order of magnitude simpler than any other Artificial Life codes out there because I started this code solely as an educational material for non-programmers and general audience to prove the point that complexity can arise from simplicity.


Todos:
--------------------
Status as of this fork. Items 1, 5, 6 and 7 are addressed in the JavaScript
version; the rest are untouched upstream.

1. ~~Saving and loading parameters, so interesting models can be shared~~ —
   done, see [Saved presets](#saved-presets-json). Note this fork stores JSON
   files rather than the C++ version's flat numeric format.
2. Ability to add more particle types. **Partially done:** the JS version
   supports up to 7 colours (upstream was fixed at 4). The C++ version is still
   fixed at four.
3. The nested for-loops make the pairwise distance calculation quadratic. Still
   the case, but it now runs in parallel across worker threads — see
   [Parallel physics](#parallel-physics). A spatial index or grid would cut the
   work itself, which is the bigger remaining win.
4. Computing pairwise distances on the GPU. Untouched. Workers are a partial
   answer; WebGL or WebGPU compute would go further.
5. ~~Resizing the screen and boundary checking~~ — the canvas now follows the
   window and dimensions are rounded and re-assigned only on change, so atoms
   no longer escape on resize. Fast-moving atoms are wrapped or reflected
   correctly at the boundary.
6. ~~A more intuitive UI~~ — partially. The Config panel now groups torus,
   workers and presets, and gives presets their own controls. Not a redesign.
7. ~~A randomize button, or a meta rule that mutates rules continuously~~ —
   done. **Random Exploration** already mutated rules periodically in
   upstream; this fork keeps it and it is now captured by saved presets.
8. A better way to fine-tune would be an evolutionary algorithm over the
   parameters, which needs a fitness function. I currently don't know what
   fitness function corresponds to in the realm of this program. In our world
   the fitness function is competition and survival of the fittest. But here we
   fine-tune and select the parameters that produce interesting patterns for
   us but the word "interesting" is easier to say than to define!
