# Design Document

## Overview

Flappy Kiro is a single-page, canvas-based browser game. All code lives in `app/index.html` (inline CSS and JavaScript, no build step, no dependencies). Assets are loaded with relative paths from `app/assets/` (`ghosty.png`, `jump.wav`, `game_over.wav`, and the new `hit.wav`, `score.wav`, and `music.wav`) so the game works when served under `/app/` on port 8081.

Serve with: `ln -sfn . app && python3 -m http.server 8081`, run from the `app/` folder.

Tuning values are chosen during implementation as named constants at the top of the script: `GRAVITY` (constant downward acceleration), `FLAP_VELOCITY` (fixed upward velocity set on a flap), `TERMINAL_VELOCITY` (maximum downward velocity), `TIMESTEP` (fixed physics step duration), plus scroll speed, gap size, and pipe spacing.

## Architecture

A single game loop driven by `requestAnimationFrame` uses a fixed-timestep accumulator. Each frame, the elapsed time is added to an `accumulator` (capped so a long pause cannot trigger a burst of steps). While `accumulator >= TIMESTEP`, the loop calls `update()` once and subtracts `TIMESTEP`. The loop then calls `draw(alpha)` with `alpha = accumulator / TIMESTEP`. A small state machine controls behavior.

```mermaid
stateDiagram-v2
    [*] --> Ready: page load
    Ready --> Playing: space / click
    Playing --> Over: hits pipe or ground
    Over --> Ready: space / click
```

## Components and Interfaces

All components are functions and plain objects inside one script scope.

- **Input**: `keydown` (space) and `mousedown` on the canvas both call `flap()`.
- **flap()**: In `Ready`, starts the round and starts the looping music (this runs inside a player input handler, so browser autoplay rules allow it). In `Playing`, sets `ghost.vy = -FLAP_VELOCITY` (replacing, not adding to, the current velocity) and plays the jump sound. In `Over`, resets to `Ready`, but only after a short restart delay has passed since `die()`; earlier input is ignored.
- **update()**: Runs once per fixed `TIMESTEP`. It first stores `ghost.prevY = ghost.y`. It then applies gravity (`vy += GRAVITY * TIMESTEP`), clamps `vy` to `TERMINAL_VELOCITY`, and integrates position (`y += vy * TIMESTEP`). `vy` is never reset between steps, so momentum carries over and changes only through gravity and flaps. It also scrolls Pipes left, spawns Pipes with a random gap height (the gap size is always greater than 0, so a passable gap always exists), moves each cloud at a distinct speed that differs from every other cloud's speed (slower clouds look farther away) and wraps it around, checks collisions, and increments the score when a Pipe is passed. On a score it plays `score.wav`, adds a floating "+1" pop-up near the Character, and starts a short Score_Bar flash. While playing it emits trail particles behind the Character, and it ages and removes particles and pop-ups.
- **die()**: Sets state to `Over`, stops the music, starts a brief screen shake, and plays the hit sound (`app/assets/hit.wav`). When the hit sound ends, it plays the game over sound and shows the game over message. It also saves the high score to `localStorage` if beaten.
- **draw(alpha)**: Draws the Ghosty sprite at `prevY + (y - prevY) * alpha`, so motion is smooth and independent of display frame rate. Renders the sky, snowy Christmas-themed clouds (white and snow-capped, with festive touches such as a red and green tint or small ornaments; smaller clouds are the slower ones), Pipes (green with capped ends), the trail particles, the Ghosty sprite, the "+1" pop-ups, the Score_Bar below the play area (highlighted during a flash), and the start or game over text for the current state. While a shake is active, `draw()` offsets the play area by a small random amount that fades to zero.

## Data Models

- `state`: `'ready' | 'playing' | 'over'`
- `ghost`: `{ y, prevY, vy }` (x is fixed; `prevY` is the position at the previous physics step, used for interpolation)
- `accumulator`: unspent frame time in seconds, carried between frames
- `pipes`: array of `{ x, top, scored }`; the gap starts at `top`
- `clouds`: array of `{ x, y, w, h, speed }`; each cloud has a distinct `speed` that no other cloud shares
- `particles`: array of `{ x, y, vx, vy, life }`; Christmas-themed snowflakes or sparkles
- `popups`: array of `{ x, y, life }` for the "+1" indicators
- `shake`: remaining shake time; `flash`: remaining Score_Bar flash time
- `score`: number for the current round
- `high`: number, persisted in `localStorage` under the key `flappyKiroHigh`

## Error Handling

Asset and audio failure handling is out of scope. `app/assets/hit.wav`, `score.wav`, and `music.wav` do not exist yet and must be added. Audio `play()` promise rejections (for example, browser autoplay rules) are caught and ignored so the game keeps running.

## Testing Strategy

Property-based testing does not apply. The game is canvas rendering, input handling, and side effects (sound, local storage), with no pure logic that has meaningful universal properties.

Verification is manual in the browser at `/app/` on port 8081:

- The start screen shows instructions; space or click starts the round (Req 4.1).
- Flapping moves the Character up and plays the jump sound; it falls when idle; a particle trail follows the Character (Req 1.1 to 1.4).
- Pipes scroll left with varying gap heights (Req 1.5, 1.6).
- Every flap launches the Character at the same upward speed, even mid-fall or mid-rise (Req 1.1).
- A long fall stops accelerating once it reaches terminal velocity (Req 1.7).
- The Character's rise and fall follow a smooth arc with no per-frame resets (Req 1.2, 1.8).
- Motion looks the same at different display refresh rates, or with the browser throttled (Req 1.9).
- Hitting a pipe or the ground ends the round, plays the hit sound, then the game over sound and message, with a brief screen shake (Req 2).
- Score rises when a Pipe is passed, with the score sound, a "+1" pop-up, and a Score_Bar flash; the high score persists across page reloads (Req 3).
- Space or click on the game over screen is ignored briefly, then starts a new round (Req 4.2, 4.3). Music starts with the round and stops on game over (Req 4.4, 4.5).
- The look matches the sky, snowy Christmas-themed clouds moving at different speeds, green capped pipes, and Ghosty sprite (Req 5).

The workshop marks tests as optional, so no automated tests are planned.
