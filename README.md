# Piston Bout

A 3D tabletop robot-boxing game you play with your hands. Two tin robots, **Rivet** (copper boiler)
and **Gauge** (teal, with a chest dial), stand on posts in a ring. Rattle the other robot's chin latch
loose and its head springs up on a coil.

Runs in the browser: three.js for the 3D and MediaPipe Hand Landmarker for hand tracking, which runs
on-device (no video leaves the browser).

## Controls

Each hand is one handle of the twin-handle controller:

- **Thumb up** = that arm on guard. **Swing the thumb down to horizontal** = throw that fist (lift it again before the next punch).
- **Move your hands** to move the handles: side to side sways the robot, pushing toward the camera
  (or raising your hands, set in the menu) leans it in or back. Lean out of line or back to dodge.
- Hold both thumbs flat after a knockout for the next bout. **C** re-centres the handles.
- Keyboard: **A/D** sway, **W/S** lean, **Q/E** punch, **Space** next bout, **V** view.
  Second player on the same keyboard: arrows, **,** and **.**

## Playing with others

1. Type your name, press **Host a match**, and share the link (or the 6-digit code).
2. Anyone who opens it joins the room from their own computer or phone, with their own camera.
3. The first two people box. Everyone else watches from a ringside camera and waits in line.
   After each knockout the loser goes to the back of the line and the next person steps in (winner stays on).
   The next bout starts on its own 6 seconds after a knockout.
4. Untick **I'll box too** to host without fighting. The CPU boxes any empty robot.

The host's page runs the fight, so keep it open. Rooms hold the host plus up to 8 guests. Messages go
through the WebSocket relay shared with Boxsmith and Rubens Tube
(`wss://marktheartist-boxsmith-relay.hf.space/ws`; use `?relay=wss://…/ws` to point at another one).
Two tabs in the same browser connect directly, without the relay.

## Run locally

```sh
python3 -m http.server 8000     # then open http://localhost:8000
```

Camera access needs `localhost` or HTTPS.

## Robot models (Blender)

[`blender/build_models.py`](blender/build_models.py) models the robots and the controller, saves
`blender/*.blend`, and exports `models/*.glb` for the game:

```sh
blender --background --python blender/build_models.py
# or: pip install bpy && python blender/build_models.py [--preview blender/preview.png]
```

Keep the named pivot empties (`lean`, `torso`, `neck`, `coil`, `head`, `shoulder_L/R`, `elbow_L/R`,
`glove_L/R`, `needle`, `porthole`, `handle_L/R`, `plunger_L/R`) with zero rotation: the game animates them.
If the models fail to load, the game falls back to simple built-in shapes.

![Rivet and Gauge](blender/preview.png)

## Install it on a phone

The site is an installable web app (manifest, icons and a service worker), so it opens full screen like an app and works offline after the first visit.

- **iPhone / iPad (Safari):** Share button, then **Add to Home Screen**.
- **Android (Chrome):** menu (⋮), then **Install app** (or **Add to Home screen**).
## Seen the tour? Suggest a change

This app gets better with ideas from the people who use it.

- **Suggest a change:** tap the button in the app, or [open a suggestion](https://github.com/markplaga/piston-bout/issues/new?template=suggestion.yml). Approved ideas get built, with your name on them.
- **Show what you made:** post it in [Show and tell](https://github.com/markplaga/piston-bout/discussions/categories/show-and-tell), or tag Mark's Workshop on Instagram.

### Ideas from the community

<!-- Add one line per shipped suggestion: - Feature name, suggested by @username (#issue) -->
_Yours could be first._
