# Valcorsa

A single-page website for **Valcorsa**, a fictional Italian supercar brand, built as a design study with real-time 3D.

The car drives along a mountain pass or a forest road, the scenery moves past it, and the camera follows as you scroll.

## Features

- **Real-time 3D car (Three.js).** The wheels spin with the road, the brake lights glow when it slows down, and the tyres sit on the asphalt.
- **Two roads.** One is a Tian Shan mountain pass and the other an autumn forest road. Each has a real 360° sky, 3D-scanned rocks and ferns, a guardrail and fog in the distance.
- **Scroll-driven camera.** The camera moves through hero, design, performance, configure and heritage shots.
- **Four models.** GT, Perla, Opaca and Corsa. Each has its own paint, roof, wheels, calipers and ride height, and the Corsa adds a carbon aero kit.
- **3D model viewer.** It shows stats, comparison bars and Drive, Rotate and Next buttons.
- **Configurator.** You can pick from seven finishes, including matte grey, and toggle the headlights.
- **Gallery.** The photos are rendered in the browser from the live scene.
- **About, Careers, Dealers and Contact pages.** Their forms validate input and show a confirmation. This is a demo, so nothing is sent or saved.
- **Responsive.** The layout works on phone, tablet and desktop, and respects reduced motion.

## Run it locally

The page loads 3D files from CDNs, so it needs to be served over HTTP. Opening the file directly will not work.

**Windows (no install needed):**

```powershell
powershell -ExecutionPolicy Bypass -File server.ps1
```

Then open <http://localhost:5173>.

**Any other static server works too**, for example `npx serve .` or `python -m http.server 5173`.

You need an internet connection, because the car, the skies, the rocks and Three.js are loaded from their sources. Before the page shows, it downloads about 18 MB on desktop and 13 MB on phones (phones get a smaller sky); the rocks, ferns and gallery photos load afterwards.

## Credits

- **3D car:** "Car Concept" by Eric Chadwick, © Darmstadt Graphics Group, licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), from the [Khronos glTF Sample Assets](https://github.com/KhronosGroup/glTF-Sample-Assets).
- **Skies:** "Orbita" by Alex Radosnov and "Autumn Road" by Sergej Majboroda, from [Poly Haven](https://polyhaven.com) (CC0).
- **Rocks, ferns, stump and ground/asphalt textures:** [Poly Haven](https://polyhaven.com) (CC0).
- **3D engine:** [three.js](https://threejs.org) (MIT).
- **Fonts:** Archivo and Inter from Google Fonts (OFL).

Valcorsa, its V badge, the models, people, dealers and addresses are all fictional.
