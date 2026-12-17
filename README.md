# Particle study

**524,288 grains of sand that agree to look like a picture.** A single HTML file: no build,
no install, no network. Drop in your own images and they are taken apart into a half-million
points, given a depth guessed from their own brightness, and blown around on the GPU.

![A lit point cloud of a cratered surface, turned slightly so the depth shows, with tracker
boxes reading out live coordinates](docs/hero.webp)

---

# To View visit this website

Click here : [Particle-Study](https://naveen77qwerty.github.io/Particle-Study/)

## Run it

The page loads ES modules, and browsers refuse those over `file://`. So it needs a local
server — any one of these, from this folder:

```sh
./start.sh                  # Mac / Linux  (needs Python)
start.bat                   # Windows      (double-click)

python3 -m http.server 8000 # then open http://localhost:8000
npx serve .                 # then open the address it prints
```

Or in VS Code: install **Live Server**, right-click `index.html` → *Open with Live Server*.

Needs **WebGL 2 with float textures** — Chrome or Edge with hardware acceleration on. If the
card can't do it, the page says so instead of showing a black screen.

---

## What you're looking at

**Every grain has a home in every picture.** A picture is read once at load: each pixel's
brightness becomes a weight, grains are scattered in proportion to it (bright areas get
crowded, dark ones stay empty), and that pixel's blurred brightness becomes its **z**. There
is no depth model — a soft dome is raised under each bright region and the fine tone is laid
on top of it, which is enough to make the cloud hold its shape when you turn it.

Position and velocity live in two floating-point textures and are stepped entirely in a
fragment shader, so all 524,288 grains are integrated every frame without touching the CPU.

![The same cloud mid-flight between two pictures, grains swirling and smeared through the
air](docs/travel.webp)

**Changing picture is a journey, not a cross-fade.** Press `NEXT` and every grain is released
from its old home, hangs in a curl-noise flow field, then is pulled toward its new one. Each
grain gets its own delay, so the cloud arrives as a wave rather than a snap. `SWARM` sends
them tumbling like a flock; `MELT` pours them down like an hourglass and makes them climb
back.

![The cursor's circular path carved through the cloud as long bright streaks, with grains
drifting off the right-hand edge](docs/trails.webp)

**The sand is never still.** The drift line (the small `LINE` box in the controls) marks one
side of the picture as the shaded side, and grains there keep peeling off into the wind and
reforming — you can see them streaming off the right edge above. Your cursor pushes grains
out of the way and a click detonates them. With `TRAILS` on, only the *moving* grains write
into a fading float buffer, so the picture itself keeps its contrast while the motion leaves
light behind it.

![A thin slice of light passing through the cloud, lighting a crater rim as a glowing
contour](docs/scan.webp)

**`SCAN` is the depth made visible.** A thin plane sweeps front to back and lights only the
grains sitting at its depth, so the picture briefly collapses into contour lines. The
trackers (`TRACK`) pin a handful of real grains and print their live x/y/z; `LINKS` joins each
to its two nearest neighbours.

![The cloud on white paper, drawn as dark pencil grain, with the spiral test image and
particles blowing off to the right](docs/white.webp)

**Two kinds of paper.** On black, the sand glows. On white it is drawn dark, like graphite,
and `NEGATIVE` / `TRUE` chooses whether grains pile up in the bright parts of the picture or
the dark ones.

---

## Your own pictures

Click **ADD PICTURES**, hit **+** under the strip, or drop files anywhere on the page — PNG,
JPG or WebP, as many as you like. The first batch replaces the three built-in test images;
after that they're appended to the rail.

Everything happens in your browser. Nothing is uploaded, and there is no server to upload to.

Images with a bright subject on a dark ground read best, because brightness *is* the depth.
A dark-ink-on-light-paper scan is detected and inverted automatically.

---

## Controls

| Key             |                          |
| --------------- | ------------------------ |
| `Space`       | next picture             |
| `S`           | light on / off           |
| `H` / `Esc` | hide / show the controls |
| drag            | turn the cloud           |
| scroll          | zoom                     |
| move / click    | kick the sand            |

| Slider     |                                                          |
| ---------- | -------------------------------------------------------- |
| `DRIFT`  | how hard the shaded side blows away (left = not at all)  |
| `SPLASH` | cursor force — right is a sharp snap, left a slow bloom |
| `GATHER` | how long grains hang in the air before reforming         |
| `DEPTH`  | how far bright areas stand out toward you                |
| `SPEED`  | global time scale                                        |
| `TRAIL`  | how long the streaks take to fade                        |

| Toggle                 |                                                              |
| ---------------------- | ------------------------------------------------------------ |
| `TRACK` / `LINKS`  | tracked grains with live coordinates, and lines between them |
| `SPARSE` / `DENSE` | track 11 or 40 grains (click again to re-pick)               |
| `SCAN`               | sweeping depth slice                                         |
| `TRAILS`             | moving grains leave fading streaks                           |
| `MARKS`              | frame ruler, corner crosses, readouts                        |
| `LINE`               | draw the drift line onto the cloud                           |
| `SWARM` / `MELT`   | how grains travel between pictures                           |
| `LIGHT`              | coloured light that follows the cursor and drifts on its own |

Every control has a hover tooltip in the page with a longer explanation.

---

## What's in the repo

```
index.html        the whole thing — styles, shaders, HUD, controls (~60 KB)
vendor/three/     three.js r170, vendored so the page works offline
start.sh          one-click local server (Mac / Linux)
start.bat         one-click local server (Windows)
docs/             the screenshots above
```

No `package.json`, no bundler, no dependencies to install. The only thing fetched from the
network is the Manrope webfont; offline it falls back to a system font and nothing breaks.

On a coarse pointer (phones, tablets) the grid drops to 1024 × 256 = 262,144 grains to keep
the frame rate up; on desktop it's 1024 × 512 = 524,288.

---

## Credits

Built on [three.js](https://threejs.org)

The look and behaviour are a study of **Gather Lite** by DAO
([gather.be-of-dao.com](https://gather.be-of-dao.com)); all of the code here is written from
scratch.
