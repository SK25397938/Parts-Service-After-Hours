# Under the Bulb

Under the Bulb is an interactive browser-based 3D horror experience built with Three.js. The original scene, animation, lighting, audio, models, textures, and interactions are preserved from the supplied HTML.

## Features

- First-person 3D exploration and camera movement
- Bonnie, Freddy, Foxy, Chica, Cupcake, and Golden Freddy scene behaviour
- Dynamic bulb lighting, blackout events, flicker effects, particles, mirror and security-camera views
- Procedural/embedded audio and embedded glTF model and texture payloads

## Run locally

Serve the project directory over HTTP (ES modules and browser audio work more reliably over a local server), then open `index.html`:

```bash
npx serve .
```

Alternatively use any static-file server, for example VS Code Live Server. No build step or package installation is required by the project itself.

## Controls

The original controls and interaction behaviour are unchanged. Use the on-screen/in-experience prompts and standard pointer/keyboard controls presented by the experience. Browser audio may require an initial user gesture.

## Dependencies and credits

- [Three.js r128](https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js), loaded from cdnjs.
- [GLTFLoader r128](https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/loaders/GLTFLoader.js), loaded from jsDelivr.

The supplied HTML contains embedded base64/data payloads for the scene's models, textures, and audio. No source URLs or licence metadata for those embedded assets were included in the original file, so their redistribution terms could not be independently verified. Review and document the original asset licences before publishing a public repository.

## Structure

`src/app.js` contains the original runtime extracted without behavioural changes. The requested `animatronics`, `systems`, and asset directories are present for future separation, but the current code remains in one module to preserve initialization order and runtime semantics exactly.
