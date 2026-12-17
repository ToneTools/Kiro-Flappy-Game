# Design Document

## Overview

Flappy Kiro is a single-page, canvas-based browser game. All code lives in `app/index.html` (inline CSS and JavaScript, no build step, no dependencies). Assets load with relative paths from `app/assets/`, so the game works when served under `/app/` on port 8081.

Assets:

- Existing: `ghosty.png`, `jump.wav`, `game_over.wav`.
- New, not yet in the repo and must be added: `hit.wav`, `score.wav`, `music.wav`.

Serve from the `app/` folder with: `ln -sfn . app && python3 -m http.server 8081`

All constraints and parameters live in one central `CONFIG` object, defined at the top of the script and frozen with `Object.freeze` (nested groups too). No other code contains literal tuning values. Values are chosen during implementation. Groups:

- `CONFIG.physics`: `GRAVITY`, `FLAP_VELOCITY`, `TERMINAL_VELOCITY`, `TIMESTEP`, `MAX_FRAME_TIME` (accumulator cap)
- `CONFIG.pipes`: `RAMP_START_SCORE`, `RAMP_END_SCORE`, `START_SPEED`, `MAX_SPEED`, `START_GAP`, `MIN_GAP`, `GAP_MIN_TOP`, `GAP_MIN_BOTTOM`, `SPACING`, `WIDTH`
- `CONFIG.ghost`: `X`, `WIDTH`, `HEIGHT`, `HITBOX_RADIUS` (radius of the Hit_Circle)
- `CONFIG.timing`: `RESTART_DELAY`, `INPUT_BUFFER_WINDOW`, `SHAKE_DURATION`, `SHAKE_MAGNITUDE`, `FLASH_DURATION`, `POPUP_LIFE`, `PARTICLE_LIFE`, `CRASH_BURST_COUNT`, `CRASH_BURST_SPEED`, `CRASH_FLASH_DURATION`
- `CONFIG.world`: `CANVAS_WIDTH`, `CANVAS_HEIGHT`, `GROUND_HEIGHT`, `SCORE_BAR_HEIGHT`, `CLOUD_COUNT`, `CLOUD_PUFFS` (puff positions and radii as fractions of cloud size), `SNOWFLAKE_COUNT`, `DUSK_SCORE` (score at which the sky is fully dusk)
- `CONFIG.audio`: `MUSIC_VOLUME`, `SFX_VOLUME`
- `CONFIG.storage`: `HIGH_SCORE_KEY` (`flappyKiroHigh`)
- `CONFIG.powerup`: `SPAWN_CHANCE` (chance a new pipe carries a Shield), `DURATION`, `WARN_TIME` (bubble flashes), `RADIUS`
- `CONFIG.candy`: `SPAWN_CHANCE`, `BONUS` (points per Candy Cane), `RADIUS`, `OFFSET` (distance from the gap center, so it does not sit on a Shield)
- `CONFIG.movingPipes`: `START_SCORE` (10), `AMPLITUDE`, `SPEED` (oscillation rate)
- `CONFIG.blizzard`: `SNOWFLAKE_COUNT`, `WIND`, `WHITEOUT_ALPHA_MIN`, `WHITEOUT_ALPHA_MAX`, `PULSE_PERIOD`
- `CONFIG.colors`: sky, pipe, snow, and Score_Bar colors
- `CONFIG.text`: start instructions and the festive game over lines

## Architecture

One game loop runs on `requestAnimationFrame` with a fixed-timestep accumulator (Req 1.9). Each frame adds the elapsed time to `accumulator`, capped so a long pause cannot cause a burst of steps. While `accumulator >= TIMESTEP`, the loop calls `update()` and subtracts `TIMESTEP`. It then calls `draw(alpha)` with `alpha = accumulator / TIMESTEP`.

A three-state machine controls behavior:

```mermaid
stateDiagram-v2
    [*] --> Ready: page load
    Ready --> Playing: space / click
    Playing --> Over: hits pipe or ground
    Over --> Ready: space / click after restart delay
```

## Components and Interfaces

All components are functions and plain objects in one script scope.

- **Input**: `keydown` (space) and `mousedown` on the canvas both call `flap()`.
- **flap()**, by state:
  - `Ready`: starts the round and starts the looping music. This runs inside a player input handler, so autoplay rules allow it (Req 4.4).
  - Any state: a press that is not yet valid (during the restart delay) is remembered as `bufferedAt`. When the restart delay ends within the input buffer window of that press, the press is applied once (Req 6.2).
  - `Playing`: sets `ghost.vy = -FLAP_VELOCITY`, replacing the current velocity rather than adding to it, and plays the jump sound (Req 1.1, 1.3).
  - `Over`: ignored until the restart delay since `die()` has elapsed (Req 4.2). After that, it resets all round data and returns to `Ready` (Req 4.3).
- **update()**: runs once per fixed `TIMESTEP`, only while `Playing` for gameplay logic.
  - Physics: stores `ghost.prevY = ghost.y`, applies gravity (`vy += CONFIG.physics.GRAVITY * TIMESTEP`), clamps `vy` to `TERMINAL_VELOCITY`, then integrates `y += vy * TIMESTEP`. `vy` is never reset between steps, so it changes only through gravity and flaps (Req 1.2, 1.7, 1.8).
  - Pipes: scrolls them left at `speed = lerp(START_SPEED, MAX_SPEED, ramp)` where `ramp = clamp((score - RAMP_START_SCORE) / (RAMP_END_SCORE - RAMP_START_SCORE), 0, 1)` (Req 6.1), and spawns new ones with `gap = lerp(START_GAP, MIN_GAP, ramp)`, stored on the pipe, and a random gap position kept at least `GAP_MIN_TOP` from the ceiling and `GAP_MIN_BOTTOM` from the floor, so the gap is always greater than 0 (Req 1.5, 1.6, 6.1).
  - Collisions: see Collision Detection below. A Wall or ground hit calls `die()`; a ceiling hit clamps (Req 2.1 to 2.4).
  - Scoring: when a pipe is passed, increments `score`, plays `score.wav`, adds a "+1" pop-up near the Character, and starts a Score_Bar flash (Req 3.1 to 3.3).
  - Particles: emits trail particles behind the Character, and ages and removes particles and pop-ups (Req 1.4).
- **Clouds**: updated every step in all states. Each cloud moves at its own speed, and no two clouds share a speed. They wrap around at the left edge (Req 5.3).
- **M key**: toggles `muted`. Muting pauses the music and makes `play()` do nothing. Unmuting while `Playing` resumes the music (Req 6.4).
- **Shield (Req 7)**: a new pipe carries a pickup `{ x, y }` in its gap with probability `SPAWN_CHANCE`. `update()` scrolls it with the pipe and, when the Hit_Circle overlaps it (circle-vs-circle with `RADIUS`), removes it, sets `shieldLeft = DURATION`, and plays the score sound. `shieldLeft` counts down each step. While `shieldLeft > 0`, the Wall tests are skipped; the ground test still runs. `draw()` renders a bubble around the Character, flashing when `shieldLeft < WARN_TIME`, and the pickup as a small glowing bubble in the gap.
- **Candy Cane pickup (Req 9)**: a new pipe carries `candy: { dy } | null` with probability `CONFIG.candy.SPAWN_CHANCE`, drawn at the gap center plus `OFFSET` (and never together with a Shield). While `update()` runs, the pickup follows its pipe horizontally and the gap center vertically. On Hit_Circle overlap (circle-vs-circle with `RADIUS`) it is removed, `score += BONUS`, the score sound plays, and a "+BONUS" pop-up and Score_Bar flash start. It is never a collision. The pipe-passed point is unaffected.
- **Moving pipes (Req 10)**: a pipe spawned while `score >= START_SCORE` gets `moves = true`, `baseTop`, and `phase = 0`. Each step, `phase += SPEED * TIMESTEP` and `top = baseTop + AMPLITUDE * sin(phase)`, with `AMPLITUDE` limited so the gap stays within `GAP_MIN_TOP` and `GAP_MIN_BOTTOM`. Starting at phase 0 means no jump when a pipe appears. Wall rectangles, drawing, and pickups read the current `top`. Pipes already on screen when the score hits 10 stay still.
- **Blizzard mode (Req 8)**: the B key toggles `blizzard` in `Ready` and `Playing` (not in `Over`). Toggling mid-round rebuilds the `snow` array for the new flake count. While `blizzard` is true, `snow` uses `CONFIG.blizzard.SNOWFLAKE_COUNT` flakes with a horizontal `WIND` drift, and `draw()` adds a white overlay over the pipes whose alpha pulses between `WHITEOUT_ALPHA_MIN` and `WHITEOUT_ALPHA_MAX` with period `PULSE_PERIOD`. Physics, pipes, and collisions are unchanged.
- **die()**:
  1. Sets state to `Over` and records the time for the restart delay.
  2. Stops the music (Req 4.5).
  3. Starts a brief screen shake (Req 2.6), emits `CRASH_BURST_COUNT` snow and confetti particles outward from the Character at random angles and up to `CRASH_BURST_SPEED`, and starts a white screen flash lasting `CRASH_FLASH_DURATION` (Req 2.8). Particles keep aging in `Over` so the burst plays out.
  4. Plays `hit.wav` (Req 2.3). Its `ended` event plays `game_over.wav` and shows the game over message with a score-based festive line, or "New high score!" (Req 2.5, 6.3).
  5. Saves the high score to `localStorage` if the score beat it (Req 3.5).
- **draw(alpha)**:
  - Draws the Ghosty sprite at `prevY + (y - prevY) * alpha` (Req 1.9, 5.1).
  - Renders the sky, blending from day blue to dusk with stars as `score` rises (Req 5.1), the snowy Christmas-themed clouds (each drawn as a cluster of 4 overlapping round puffs on a flat base, with a shaded underside and a white snow highlight on the tallest puff; smaller clouds are the slower ones), and falling snow across the play area (Req 5.2).
  - Renders red and white candy-cane pipes with holly-green capped ends in a retro pixel style (Req 5.4).
  - Draws a Santa hat shape over the top of the Ghosty sprite (Req 5.1).
  - Renders trail particles and "+1" pop-ups.
  - Renders the Score_Bar, in holly green, below the play area, showing the score, high score, and sound state, highlighted during a flash (Req 3.3, 3.4, 6.4).
  - Renders the start screen instructions in `Ready` (Req 4.1) and the game over message in `Over`.
  - While a shake is active, offsets the play area by a small random amount that fades to zero.

## Collision Detection

All tests use the state after the physics step, in play-area coordinates (y grows downward).

- **Hit_Circle**: center `cx = GHOST_X + WIDTH / 2`, `cy = ghost.y + HEIGHT / 2`, radius `r = CONFIG.ghost.HITBOX_RADIUS`. It is smaller than half the sprite so the transparent edges and the hat do not cause unfair hits. `GHOST_X` is fixed, so only `cy` changes.
- **Wall rectangles**: each Pipe produces two axis-aligned rectangles `{ x, y, w, h }`, each including its cap and cap overhang:
  - Upper Wall: `x = pipe.x - CAP_OVERHANG`, `y = CEILING_Y`, `w = WIDTH + 2 * CAP_OVERHANG`, `h = pipe.top`.
  - Lower Wall: same `x` and `w`, `y = pipe.top + pipe.gap`, `h = FLOOR - y`.
- **Circle vs rectangle**: clamp the circle center to the rectangle to get the closest point, `qx = clamp(cx, x, x + w)` and `qy = clamp(cy, y, y + h)`. They overlap when `(cx - qx)^2 + (cy - qy)^2 < r^2`. This compares squared distances, so it needs no square root, and it handles the rectangle corners correctly. A center inside the rectangle gives distance 0 and counts as a hit.
- **Broad phase**: skip any Pipe whose horizontal range `[x, x + w]` is farther than `r` from `cx`, so only nearby Pipes get the exact test.
- **Ground**: hit when `cy + r >= FLOOR`. The Character is placed at `FLOOR - r` (center) before `die()` so it rests on the ground.
- **Ceiling**: when `cy - r < CEILING_Y`, set `cy = CEILING_Y + r` and `vy = 0`. The round continues. This keeps the existing behavior; the round does not end at the ceiling.
- **Order per update**: physics, then ceiling clamp, then Wall tests, then ground test, so a ground hit placed at rest cannot be mistaken for a Wall hit.

## Data Models

- `CONFIG`: the frozen, read-only configuration object described in the Overview. It is not game state and is never modified at runtime.

- `state`: `'ready' | 'playing' | 'over'`
- `ghost`: `{ y, prevY, vy }` (x is fixed; `prevY` is the position at the previous physics step, used for interpolation)
- `accumulator`: unspent frame time in seconds, carried between frames
- `pipes`: array of `{ x, top, gap, scored, moves, baseTop, phase, candy }`; the gap starts at `top` and is `gap` tall. Stationary pipes have `moves = false`
- `clouds`: array of `{ x, y, w, h, speed }`; every `speed` is distinct
- `snow`: array of `{ x, y, vy, drift }` for the falling snow, wrapping at the bottom
- `shieldLeft`: remaining Shield time in seconds (0 when off); pipes may also carry `shield: { x, y } | null`
- `blizzard`: boolean, whether Blizzard mode is on
- `muted`: boolean, whether sound is off
- `bufferedAt`: time of the last press that was not yet valid
- `particles`: array of `{ x, y, vx, vy, life }`; snowflakes or sparkles
- `popups`: array of `{ x, y, life }` for the "+1" indicators
- `shake`, `flash`: remaining effect time
- `overAt`: time of the last `die()`, used for the restart delay
- `score`: current round score
- `high`: high score, persisted in `localStorage` under `flappyKiroHigh`

## Correctness Properties

A property is a statement that should hold for every valid run of the game. These are checked by the manual verification below, not by automated tests.

### Property 1: Flap sets velocity

For any flap while `Playing`, `ghost.vy` equals `-FLAP_VELOCITY` immediately afterward, regardless of the prior velocity.

**Validates: Requirements 1.1**

### Property 2: Velocity bounded by gravity and terminal speed

For any physics step, `vy` never exceeds `TERMINAL_VELOCITY` downward, and without a flap it changes only by gravity.

**Validates: Requirements 1.2, 1.7, 1.8**

### Property 3: Pipe gap is positive

For any spawned pipe, the gap size is greater than 0.

**Validates: Requirements 1.6**

### Property 4: Frame-rate independent motion

For any frame, rendered motion depends on elapsed time, not on frame rate, because physics advances in `TIMESTEP` units.

**Validates: Requirements 1.9**

### Property 5: Collision ends the round

For any pipe or ground contact while `Playing`, the state becomes `Over` and the music stops.

**Validates: Requirements 2.1, 2.2, 4.5**

### Property 6: Score increments once per pipe

For any pipe passed, `score` increases by exactly one, once.

**Validates: Requirements 3.1**

### Property 7: High score is saved

For any round that ends with `score` above `high`, `high` is saved to `localStorage`.

**Validates: Requirements 3.5**

### Property 8: Restart delay blocks input

For any input in `Over` before the restart delay has elapsed, the state does not change.

**Validates: Requirements 4.2**

### Property 9: Cloud speeds are distinct

For any two clouds, their speeds differ.

**Validates: Requirements 5.3**

### Property 10: Difficulty ramp is monotonic and bounded

For any score up to `RAMP_START_SCORE`, speed is `START_SPEED` and gap is `START_GAP`. Above it, speed never decreases and gap never increases as score rises, bounded by `MAX_SPEED` and `MIN_GAP`.

**Validates: Requirements 6.1**

### Property 11: Buffered restart happens at most once

For any press during the restart delay, at most one restart occurs, and only if it falls within the input buffer window.

**Validates: Requirements 6.2**

### Property 12: Muted means silent

For any time while `muted` is true, no sound plays.

**Validates: Requirements 6.4**

### Property 13: Circle-rectangle hit is exact

For any Hit_Circle and Wall rectangle, a hit is reported exactly when the closest point on the rectangle is closer than `r` to the circle center.

**Validates: Requirements 2.1, 2.2**

### Property 14: Ground ends the round

For any position where `cy + r >= FLOOR`, the round ends.

**Validates: Requirements 2.3**

### Property 15: Ceiling clamps without ending

For any position where `cy - r < CEILING_Y`, the Character is held at the ceiling with `vy = 0` and the round does not end.

**Validates: Requirements 2.4**

### Property 16: Tuning values come from CONFIG

For any tuning value, the game reads it from `CONFIG`, and `CONFIG` is never modified at runtime.

**Validates: Requirements 6.5**

### Property 17: Shield ignores Walls only

For any step while `shieldLeft > 0`, Wall contact does not end the round, and ground contact does.

**Validates: Requirements 7.3, 7.4**

### Property 18: Blizzard changes visuals only

For any Blizzard mode setting, pipe positions, gaps, and collision results are identical.

**Validates: Requirements 8.2, 8.3**

### Property 19: Candy Cane adds bonus once

For any Candy Cane collected, `score` increases by exactly `BONUS` once, and the round does not end.

**Validates: Requirements 9.2, 9.4**

### Property 20: Moving pipes stay fair

For any moving pipe, the gap size is constant and the gap stays inside the play area. No pipe moves while the score is below `START_SCORE` at its spawn.

**Validates: Requirements 10.1, 10.2, 10.3**

## Error Handling

Asset and audio failure handling is out of scope. Audio `play()` promise rejections (for example, from autoplay rules) are caught and ignored so the game keeps running.

## Testing Strategy

Automated property-based tests are not planned. The game is mostly canvas rendering, input handling, and side effects (sound, local storage), and the workshop marks tests as optional. The Correctness Properties above are verified manually.

Verification is manual in the browser at `/app/` on port 8081:

- The start screen shows instructions, and space or click starts the round with music (Req 4.1, 4.4).
- Each flap launches the Character upward at the same speed, even mid-fall, and plays the jump sound (Req 1.1, 1.3).
- Idle falling accelerates, then stops accelerating at terminal velocity, along a smooth arc (Req 1.2, 1.7, 1.8).
- A trail of particles follows the Character (Req 1.4).
- Pipes scroll left with varying gap heights (Req 1.5, 1.6).
- Motion looks the same at different refresh rates or with the browser throttled (Req 1.9).
- A near miss at a Wall corner survives when the sprite's corner would overlap but the circle does not; a graze inside the circle ends the round (Req 2.1, 2.2).
- Flying into the ceiling holds the Character there without ending the round (Req 2.4).
- Hitting a pipe or the ground ends the round with a shake, the hit sound, then the game over sound and message, and the music stops (Req 2.1 to 2.7, 4.5).
- Passing a pipe raises the score with the score sound, a "+1" pop-up, and a Score_Bar flash (Req 3.1 to 3.3).
- The Score_Bar shows the score and high score, and the high score survives a page reload (Req 3.4, 3.5).
- Input on the game over screen is ignored briefly, then starts a new round (Req 4.2, 4.3).
- The Ghosty sprite wears a Santa hat, the sky darkens to starry dusk as the score rises, snow falls, clouds move at different speeds, and pipes are red and white candy canes with caps (Req 5.1 to 5.4).
- The first few pipes are slow with wide gaps. After that, pipes get faster and gaps narrower as the score rises, up to a limit (Req 6.1).
- A press just before the restart delay ends still restarts the game (Req 6.2).
- The game over screen shows a festive line, or "New high score!" (Req 6.3).
- Pressing M silences and restores all sound, and the Score_Bar shows the state (Req 6.4).
- Music: the first flap on a fresh page load starts the music. If the browser blocks it, the next flap retries (Req 4.4).
- A Shield pickup appears now and then in a gap. Collecting it shows a bubble that lets the Character pass through Walls briefly, flashes before ending, and still dies on the ground (Req 7.1 to 7.4).
- B on the start screen toggles Blizzard mode, shown on the start screen and Score_Bar. Heavy wind-blown snow and a pulsing whiteout partly hide the pipes, but gameplay is unchanged (Req 8.1 to 8.3).
- Hitting a pipe or the ground also bursts snow and confetti from the Character and flashes the screen white briefly (Req 2.8).
