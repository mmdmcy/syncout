# syncout

A dependency-free web app for home bodyweight workouts: a set of exercises, with animated demonstrations and timers, shown on one screen or split across two.

It needs no equipment. A small Node server serves the page, so a phone or a computer on the same network can open it.


## Layout

- `index.html`: The page shell: the home, setup and workout views.
- `styles.css`: The stylesheet.
- `app.js`: The views, the plan generator, the timers and the split-screen mode.
- `exercises.js`: The exercise data: 45 entries, each with its muscles, sets and reps or duration, steps and animation keyframes.
- `anim.js`: The canvas engine that draws the stick-figure animation.
- `visual-assets.js`: Optional frame-based demonstrations.
- `assets/workout-guide/`: Third-party frame images, with their [attribution](assets/workout-guide/ATTRIBUTION.md) and [license notice](assets/workout-guide/LICENSE-ASSETS).
- `server.js`: A static file server for the app's files, using Node's built-in modules only.


## Status

| Check                                        | Linux | macOS | Windows |
|----------------------------------------------|-------|-------|---------|
| `node --check` on each `.js` file            | Y     | N     | N       |
| `server.js` serves `/` and `app.js` (HTTP 200) | Y   | N     | N       |
| The app in a phone or TV browser, by hand    | N     | N     | N       |
| Automated tests                              | N     | N     | N       |

N: not run there. The repository has no automated tests. Checks ran on Linux with Node 24.


## Run

```sh
node server.js
```

The server listens on all network interfaces, on port 3000 by default. Set `PORT` to change it. It prints the addresses to open:

```
This device:   http://localhost:3000
Phone / TV:    http://ADDRESS:3000
```

Open the first address on the computer and the second on a phone or TV on the same network. The server has no login, so run it only on a network you trust.


## Exercises

An exercise is one object in `exercises.js`: `id`, `name`, `target`, `muscles`, `groups`, a `type` (`reps` or `time`), its sets, reps or duration, rest and `steps`, and an `anim` entry. The `anim` entry holds keyframes: poses of a 14-joint skeleton (`head`, shoulders, elbows, wrists, hip, knees and ankles) in a 200 by 200 canvas. The engine tweens between them.

To add an exercise, copy an existing entry, change its values and pose coordinates, and load the page.


## Build

Nothing is built and nothing is installed. The browser loads the files as they are.


## License

The app code and the exercise data are MIT, see [LICENSE](LICENSE).

The third-party frame images under `assets/workout-guide/` are licensed under CC BY-SA 4.0. The notice and attribution are in that folder.
