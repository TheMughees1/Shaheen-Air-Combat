# 🦅 Shaheen Air Combat

**A 3D Pakistan Air Force fighter-jet combat game that runs in your browser — no install needed.**

Fly the **JF-17 Thunder**, **F-16 Falcon** or **J-10C** over mountain valleys and an airbase, lock on to enemy jets, and fight through combat waves — or switch to endless mode and see how long you survive.

![Platform](https://img.shields.io/badge/platform-Web%20%7C%20Android%20%7C%20Windows-0b3d2e)
![Engine](https://img.shields.io/badge/engine-Three.js%20%2F%20WebGL-111111)
![Offline](https://img.shields.io/badge/works-offline-1f7a4d)

## ▶️ Play

Open **`index.html`** in any modern browser, or play it online via GitHub Pages (once enabled in repo Settings → Pages):

```
https://themughees1.github.io/Shaheen-Air-Combat/
```

The whole game — engine, jet models, sky and textures — is bundled into the single `index.html`, so it also works fully offline after downloading.

## ✈️ Choose your jet

| Jet | Role |
| --- | --- |
| **JF-17 Thunder** | Pakistan's own multirole fighter |
| **F-16 Falcon** | Agile dogfighter |
| **J-10C** | Advanced delta-wing fighter |

All three use real, free-licensed (CC0) 3D models with PAF markings.

## 🎮 Features

- **Real flight feel** — bank-and-pitch aerodynamics with roll-induced yaw, gravity speed bleed/gain, stall with warning and buffet, and dive recovery
- **Cinematic camera** — spring-damped chase camera, dynamic FOV on afterburner, screen shake and wind streaks
- **Combat** — 1.5-second green-to-red lock-on, proportional-navigation missiles with smoke trails, cannon tracers, sparks and multi-stage explosions, flares to dodge enemy missiles
- **Enemy AI** — dogfighting opponents with evasive manoeuvres and predictive lead fire
- **Missions** — 5 combat waves plus an endless survival mode, score and mission debrief
- **Synthesized audio** — engine, wind and lock-on sounds generated live (no audio files)
- **Next-gen style graphics** — PBR materials, RT-style reflections, Lumen-style global illumination, Nanite-style LOD detail, bloom/AO/FXAA post-processing, Low–Ultra presets with FPS counter and auto-quality
- **Premium PAF UI** — ink-navy / PAF green / gold military-aviation interface, compass tape, pitch ladder, radar sweep, dossier-style jet cards
- **PC + mobile controls** — keyboard/mouse on desktop, touch joystick and buttons on phones

## 🕹️ Controls

**PC**

| Action | Key |
| --- | --- |
| Steer / pitch | `W` `A` `S` `D` or arrow keys |
| Throttle / afterburner | `Shift` |
| Fire missile (after lock) | `F` |
| Cannon | `Space` |
| Flares | `X` |
| Camera (chase / cockpit) | `C` |
| Pause | `Esc` / `P` |

**Mobile** — on-screen joystick to steer, throttle slider, and touch buttons for missile, cannon, flares and camera.

> Tip: keep the enemy in your reticle — in 1.5 seconds the lock turns red, then fire your missile.

## 📱 Downloads

Android APK and Windows setup builds are prepared separately and will be attached under **Releases**. The browser version above is always the latest.

## 🛠️ Tech

- [Three.js](https://threejs.org/) / WebGL — rendering, PBR, post-processing
- Meshopt-compressed GLB jet models, decoded in-browser
- HDRI sky and PBR textures for environment lighting
- Web Audio API — fully synthesized sound
- Single-file build: everything inlined, zero network requests at runtime

## 🙏 Credits

- JF-17 / F-16 / J-10C models: Aviation Gazetteer ([airmuseums.co.uk](https://airmuseums.co.uk)) by mgg8 — **CC0 1.0**
- Enemy jet model: Mint — **CC0**
- HDRI sky and PBR textures: [Poly Haven](https://polyhaven.com) / ambientCG — **CC0**
- Meshopt decoder: meshoptimizer by Arseny Kapoulkine — **MIT**
- Three.js — **MIT**

See [CREDITS.md](CREDITS.md) for details.

## 👤 Author

**Mughees Ur Rehman** — BS Artificial Intelligence, The Islamia University of Bahawalpur.
Built as a gift, with pride in the Pakistan Air Force. 🇵🇰

## 📄 License

Game code © Mughees Ur Rehman. Third-party assets remain under their own licenses (CC0 / MIT) as credited above. See [LICENSE](LICENSE).
