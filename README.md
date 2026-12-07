# 3D Room Escape

A first-person mystery escape room built as a browser game, blending a stylized 3D environment with illustrated 2D puzzle panels and atmospheric visual effects.

**Every secret has a key.**

## Play

After GitHub Pages is enabled for this repository, open:

https://saaeiddev.github.io/3D-Room-Escape/

## Controls

### Desktop
- **W / A / S / D** or **Arrow Keys** — Move
- **Mouse** — Look around
- **E** or **Left Click** — Interact
- **Shift** — Move faster
- **Tab** — Open the investigation journal
- **Esc** — Pause

### Mobile
- Left virtual joystick — Move
- Drag the scene — Look around
- Aim at an object and use the on-screen interaction control

## The mystery

Explore the Clockmaker's Workshop and solve a connected sequence of six puzzles:

1. Read the painting and unlock the symbol drawer.
2. Find the UV lantern and reveal the hidden desk code.
3. Open the iron safe to recover the clock's winding key.
4. Restart the grandfather clock and retrieve its brass gear.
5. Repair the projector and discover the final symbol sequence.
6. Unlock the cabinet, collect the exit key, and escape.

The journal records discovered clues. The hint system offers progressive nudges without immediately giving away every answer. Progress is saved locally in the browser.

## Visual direction

- First-person 3D room rendered with Three.js
- Hybrid 2D/3D art direction
- Hand-illustrated puzzle panels and symbolography
- Antique wood, brass, paper, rain, warm practical lights, and cool moonlight
- Procedurally generated ambient tones and interaction sounds

## Technology

- HTML, CSS, JavaScript
- Three.js (loaded from jsDelivr CDN)
- Web Audio API
- LocalStorage for local progress

## Run locally

Because the game uses JavaScript modules, serve the repository through a local web server rather than opening `index.html` directly. For example:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## GitHub Pages

In the repository, open **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then save. GitHub Pages will publish the root `index.html`.

---

Created by **AMIR SAEID DEHGHAN**.
