# Tech

## Stack
- One HTML file, `app/index.html`, with inline CSS and JavaScript.
- Canvas 2D rendering. No build step, no frameworks, no dependencies.
- Audio through `HTMLAudioElement`. Persistence through `localStorage`.

## Running
- Serve on port 8081 under the `/app/` path. From the `app/` folder run:
  `ln -sfn . app && python3 -m http.server 8081`
- Never stop, kill, or reuse a process on port 8080. It runs the Kiro IDE.
- Requests arrive with a `.cloudfront.net` host name. Any dev server that checks the Host header must allow it.
- For Vite, set `base: '/app/'`, `port: 8081`, and `allowedHosts: ['.cloudfront.net']`.

## Conventions
- Use relative paths for assets and scripts so they load under `/app/`.
- `CONFIG` in `app/index.html` is the only source of tuning values. Do not add a separate config file.
- Every tuning value lives in the frozen `CONFIG` object at the top of the script. Do not put literal tuning values elsewhere, and never modify `CONFIG` at runtime.
- Game loop: `requestAnimationFrame` with a fixed-timestep accumulator. `update()` runs per fixed step, `draw(alpha)` interpolates.
- Collisions: circle (Hit_Circle) against pipe rectangles, with the ground and ceiling handled separately.
- Catch and ignore audio `play()` rejections so autoplay rules never stop the game.
- Tests are optional. If `tests/` does not exist, do not add placeholder tests.
