# Implementation Plan: Flappy Kiro

## Overview

Build the game as a single file, `app/index.html`, with inline CSS and JavaScript. Assets load by relative path from `app/assets/`. Serve from `app/` on port 8081 under `/app/` with `ln -sfn . app && python3 -m http.server 8081`. Tests are optional in this workshop and `tests/` does not exist, so no test tasks are included.

## Tasks

- [ ] 1. Add the hit, score, and music assets
  - Write a small Python script (standard `wave` module) that generates a short, funny "boing"-style `app/assets/hit.wav`, a short bright chime `app/assets/score.wav`, and a short loopable Christmas-style jingle `app/assets/music.wav`
  - Run it once to create the files, then remove the script
  - _Requirements: 2.3, 3.2, 4.4_

- [ ] 2. Scaffold the page and game loop
  - Create `app/index.html` with a canvas, retro CSS, and a script with named tuning constants at the top (`GRAVITY`, `FLAP_VELOCITY`, `TERMINAL_VELOCITY`, `TIMESTEP`, scroll speed, gap size, pipe spacing, restart delay)
  - Load `ghosty.png`, `jump.wav`, `hit.wav`, `score.wav`, `music.wav` (looping), and `game_over.wav` using relative paths
  - Add the `state` machine (`ready`, `playing`, `over`) and data models (including `ghost.prevY` and `accumulator`)
  - Add a `requestAnimationFrame` loop with a fixed-timestep accumulator: call `update()` once per `TIMESTEP` (capping the accumulator), then `draw(alpha)` with `alpha = accumulator / TIMESTEP`
  - Add a `play()` helper that ignores rejected audio promises
  - _Requirements: 1.9, 4.1_

- [ ] 3. Implement flap control and ghost physics
  - Bind space key and canvas click to `flap()`
  - In `ready`, `flap()` starts the round; in `playing`, it sets `vy` to `-FLAP_VELOCITY` (replacing the current velocity) and plays the jump sound
  - In each `update()`, store `prevY`, apply gravity to `vy`, clamp `vy` to `TERMINAL_VELOCITY`, and integrate `y`, without resetting `vy` between steps
  - Draw the Character at the position interpolated between `prevY` and `y` using `alpha`
  - Start the looping music when `flap()` starts a round (inside the input handler, so autoplay rules allow it)
  - Emit snowflake or sparkle trail particles behind the Character while playing, and age and remove them each update
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.7, 1.8, 1.9, 4.4_

- [ ] 4. Implement pipes, clouds, and scoring
  - Scroll Pipes right to left and spawn new Pipes with random gap heights while playing, keeping every gap size greater than 0
  - Move clouds and wrap them around, giving each cloud a distinct speed that differs from every other cloud's speed
  - Increase the score by one when the Character passes a Pipe, play the score sound, add a "+1" pop-up near the Character, and start the Score_Bar flash
  - Age and remove pop-ups and the flash each update
  - _Requirements: 1.5, 1.6, 3.1, 3.2, 3.3, 5.3_

- [ ] 5. Implement collisions, game over, and high score
  - Detect Character collisions with Pipes and the ground
  - `die()` sets state to `over`, stops the music, starts the screen shake, plays the hit sound, and on its `ended` event plays the game over sound and shows the game over message
  - Save the high score to `localStorage` key `flappyKiroHigh` when beaten, and load it on page load
  - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 3.5, 4.5_

- [ ] 6. Implement rendering
  - Draw the sky, snowy Christmas-themed clouds, green capped pixel-style Pipes, the trail particles, the Ghosty sprite, and the "+1" pop-ups
  - Offset the play area by a small fading random amount while the shake is active
  - Draw the Score_Bar below the play area with the current score and high score, highlighted during the flash
  - Draw the start screen instructions and the game over message
  - _Requirements: 1.4, 2.4, 3.3, 3.4, 4.1, 5.1, 5.2, 5.4_

- [ ] 7. Implement restart and final wiring
  - Record the time of `die()` and ignore `flap()` on the game over screen until the restart delay has passed
  - After the delay, reset the Character, Pipes, and score and return to `ready` on space or click
  - Confirm all pieces are connected in the loop and the page works when served at `/app/` on port 8081
  - _Requirements: 4.2, 4.3_

- [x] 8. Checkpoint - Ensure all tests pass
  - `tests/` does not exist, so there is nothing to run. Marked done.

## Notes

- All game code lives in `app/index.html`, so tasks run sequentially.
- Tuning values are chosen during implementation.

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1", "2"] },
    { "id": 1, "tasks": ["3"] },
    { "id": 2, "tasks": ["4"] },
    { "id": 3, "tasks": ["5"] },
    { "id": 4, "tasks": ["6"] },
    { "id": 5, "tasks": ["7"] }
  ]
}
```
