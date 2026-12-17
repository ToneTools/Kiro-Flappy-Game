# Implementation Plan: Flappy Kiro

## Overview

Build the game as a single file, `app/index.html`, with inline CSS and JavaScript. The file already holds a working simpler version, so tasks refactor and extend it in place and keep its sprite, pipe drawing, hitbox, and layout. Assets load by relative path from `app/assets/`. Serve from `app/` on port 8081 under `/app/` with `ln -sfn . app && python3 -m http.server 8081`. Tests are optional in this workshop and `tests/` does not exist, so no test tasks are included.

## Tasks

- [x] 1. Add the hit, score, and music assets
  - Write a small Python script (standard `wave` module) that generates a short, funny "boing"-style `app/assets/hit.wav`, a short bright chime `app/assets/score.wav`, and a short loopable Christmas-style jingle `app/assets/music.wav`
  - Run it once to create the files, then remove the script
  - _Requirements: 2.5, 3.2, 4.4_

- [x] 2. Scaffold the page and game loop
  - Refactor the existing `app/index.html` in place (do not overwrite it): keep the canvas and retro CSS, and put named tuning constants at the top of the script (`GRAVITY`, `FLAP_VELOCITY`, `TERMINAL_VELOCITY`, `TIMESTEP`, scroll speed, gap size, pipe spacing, restart delay)
  - Load `ghosty.png`, `jump.wav`, `hit.wav`, `score.wav`, `music.wav` (looping), and `game_over.wav` using relative paths
  - Add the `state` machine (`ready`, `playing`, `over`) and data models (including `ghost.prevY` and `accumulator`)
  - Add a `requestAnimationFrame` loop with a fixed-timestep accumulator: call `update()` once per `TIMESTEP` (capping the accumulator), then `draw(alpha)` with `alpha = accumulator / TIMESTEP`
  - Add a `play()` helper that ignores rejected audio promises
  - _Requirements: 1.9, 4.1_

- [x] 3. Implement flap control and ghost physics
  - Bind space key and canvas click to `flap()`
  - In `ready`, `flap()` starts the round; in `playing`, it sets `vy` to `-FLAP_VELOCITY` (replacing the current velocity) and plays the jump sound
  - In each `update()`, store `prevY`, apply gravity to `vy`, clamp `vy` to `TERMINAL_VELOCITY`, and integrate `y`, without resetting `vy` between steps
  - Draw the Character at the position interpolated between `prevY` and `y` using `alpha`
  - Start the looping music when `flap()` starts a round (inside the input handler, so autoplay rules allow it)
  - Emit snowflake or sparkle trail particles behind the Character while playing, and age and remove them each update
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.7, 1.8, 1.9, 4.4_

- [x] 4. Implement pipes, clouds, and scoring
  - Scroll Pipes right to left and spawn new Pipes with random gap heights while playing, keeping every gap size greater than 0
  - Move clouds and wrap them around, giving each cloud a distinct speed that differs from every other cloud's speed
  - Increase the score by one when the Character passes a Pipe, play the score sound, add a "+1" pop-up near the Character, and start the Score_Bar flash
  - Age and remove pop-ups and the flash each update
  - _Requirements: 1.5, 1.6, 3.1, 3.2, 3.3, 5.3_

- [x] 5. Implement collisions, game over, and high score
  - Detect Character collisions with Pipes and the ground
  - `die()` sets state to `over`, stops the music, starts the screen shake, plays the hit sound, and on its `ended` event plays the game over sound and shows the game over message
  - Save the high score to `localStorage` key `flappyKiroHigh` when beaten, and load it on page load
  - _Requirements: 2.1, 2.2, 2.3, 2.5, 2.6, 2.7, 3.5, 4.5_

- [x] 6. Implement rendering
  - Draw the sky, snowy Christmas-themed clouds, green capped pixel-style Pipes, the trail particles, the Ghosty sprite, and the "+1" pop-ups
  - Offset the play area by a small fading random amount while the shake is active
  - Draw the Score_Bar below the play area with the current score and high score, highlighted during the flash
  - Draw the start screen instructions and the game over message
  - _Requirements: 1.4, 2.6, 3.3, 3.4, 4.1, 5.1, 5.2, 5.4_

- [x] 7. Implement restart and final wiring
  - Record the time of `die()` and ignore `flap()` on the game over screen until the restart delay has passed
  - After the delay, reset the Character, Pipes, and score and return to `ready` on space or click
  - Confirm all pieces are connected in the loop and the page works when served at `/app/` on port 8081
  - _Requirements: 4.2, 4.3_

- [x] 8. Add the Christmas look
  - Draw red and white candy-cane Pipes with capped ends
  - Add falling snow across the play area (`snow` array, wrapping at the bottom)
  - Draw a Santa hat over the Ghosty sprite
  - Blend the sky from day blue to dusk with stars as the score rises
  - _Requirements: 5.1, 5.2, 5.4_
- [x] 9. Add feel and controls
  - Raise the scroll speed with the score up to `MAX_SPEED`, using named constants
  - Add the input buffer: a press during the restart delay is applied once the delay ends if it fell inside the buffer window
  - Show a festive score-based message, or "New high score!", on the game over screen
  - Toggle `muted` with the M key (pause music, silence `play()`, resume music if playing), and show the sound state in the Score_Bar
  - If the browser blocks music at round start, retry on the next flap
  - _Requirements: 4.4, 6.1, 6.2, 6.3, 6.4_
- [x] 10. Verify audio and the final game
  - Check the music files and the server responses, and re-check the syntax
  - State clearly what could not be verified without a browser
- [x] 11. Checkpoint - Ensure all tests pass
  - `tests/` does not exist, so there is nothing to run. Marked done.
- [x] 12. Move all tuning values into a central `CONFIG` object
  - In `app/index.html`, replace the scattered named constants and literal values with one `CONFIG` object at the top of the script, grouped as in the design (`physics`, `pipes`, `ghost`, `timing`, `world`, `audio`, `storage`, `colors`, `text`)
  - Freeze `CONFIG` and its nested groups with `Object.freeze`
  - Update every use in the loop, physics, pipes, rendering, audio, storage, and text to read from `CONFIG`, keeping current values so behavior and look do not change
  - Confirm no tuning literals remain outside `CONFIG`, the script has no syntax errors, and the game still loads at `/app/` on port 8081
  - _Requirements: 1.1, 1.2, 1.6, 1.9, 6.1, 6.2_

- [x] 13. Replace the collision test with circle-vs-rectangle detection
  - In `app/index.html`, add `HITBOX_RADIUS` to `CONFIG.ghost` and remove `HITBOX_INSET` once unused
  - Add pure helper functions: `clamp`, `circleHitsRect(cx, cy, r, rect)` using closest-point squared distance, and `wallsOf(pipe)` returning the upper and lower Wall rectangles including caps and overhang
  - Compute the Hit_Circle from the sprite center, skip Pipes farther than `r` horizontally, and call `die()` when any Wall overlaps
  - Ground: end the round when `cy + r >= FLOOR`, resting the Character at `FLOOR - r` first
  - Ceiling: clamp `cy` to `CEILING_Y + r` and set `vy = 0` without ending the round
  - Apply the order: physics, ceiling clamp, Wall tests, ground test
  - Confirm no syntax errors and the game still loads at `/app/` on port 8081
  - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7_

- [x] 14. Redraw clouds as clusters of round puffs
  - Draw each cloud as overlapping circles on a flat base with a shaded underside and a white snow highlight, using opaque fills so overlaps do not darken
  - Remove the ornament squares and their `CONFIG` entries; keep cloud size, speed, and wrapping unchanged
  - Keep puff positions and radii in `CONFIG.world.CLOUD_PUFFS`
  - _Requirements: 5.2, 5.3_

- [x] 15. Ease the start and ramp difficulty gradually
  - Replace the linear speed increase with a ramp: easy start speed and wide gap until `RAMP_START_SCORE`, then linear to `MAX_SPEED` and `MIN_GAP` at `RAMP_END_SCORE`
  - Store the gap on each pipe when it spawns, and use it for collision and drawing
  - Keep the gap position inside the play area for any gap size
  - _Requirements: 1.6, 6.1_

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
    { "id": 5, "tasks": ["7"] },
    { "id": 6, "tasks": ["8"] },
    { "id": 7, "tasks": ["9"] },
    { "id": 8, "tasks": ["10"] },
    { "id": 9, "tasks": ["12"] },
    { "id": 10, "tasks": ["13"] },
    { "id": 11, "tasks": ["14"] },
    { "id": 12, "tasks": ["15"] }
  ]
}
```
