PARTICLE STUDY - run it on your own machine
===========================================

The page loads its code as JavaScript modules, and browsers block those when you
open a file straight from disk (file://). So start a tiny local web server in
this folder and open it from there. Pick ONE of these:

1) Easiest on Windows: double-click  start.bat
   On Mac / Linux:      run  ./start.sh   in a terminal
   (both need Python installed; they open http://localhost:8000 for you)

2) Python by hand, in this folder:
     python -m http.server 8000        (or python3 on Mac/Linux)
   then open  http://localhost:8000

3) Node.js, in this folder:
     npx serve .
   then open the address it prints (usually http://localhost:3000)

4) VS Code: install the "Live Server" extension, open this folder,
   right-click index.html > "Open with Live Server".

Use Chrome or Edge with hardware acceleration on (it needs WebGL 2).

What's inside
- index.html            the whole effect (styles, shaders, controls)
- vendor/three/         three.js r170 (MIT licence, see vendor/three/LICENSE),
                        bundled so the page works offline and never depends on a CDN
- start.sh / start.bat  one-click local server for Mac/Linux / Windows
- The Manrope font still comes from Google Fonts; offline it falls back to your
  system font, which is fine.

Keys and mouse
- Space             next picture
- S                 light on / off
- H                 hide or show the controls (Esc also brings them back)
- drag              turn the cloud to see its depth
- scroll            zoom
- move / click      the sand reacts to your cursor

Using your own pictures
Click ADD PICTURES (or the + under the picture strip), or drop up to four images
(PNG, JPG or WebP) anywhere on the page. They replace the stand-in pictures.
Nothing is uploaded; it all happens in your browser. Depth is guessed from each
picture's brightness, not by a depth model.

Controls (hover any of them in the page for a longer explanation)
- Sliders   DRIFT, SPLASH, GATHER, DEPTH, SPEED, TRAIL
- Toggles   TRACK, LINKS, SCAN, TRAILS, MARKS, LINE; SPARSE / DENSE sets how
            many grains are tracked
- TRAVEL    SWARM or MELT: how the sand moves between pictures
- Paper     switch between black and white paper; ON WHITE (NEGATIVE / TRUE)
            sets how tones are drawn on white
- LINE box  the drift line: drag it to choose which side of the picture blows away
- LIGHT     pick the colour of the light (the S key turns it on)
- Full screen button; CREDITS for what it's built on
