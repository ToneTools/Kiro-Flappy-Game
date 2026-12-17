# Flappy Kiro

A Christmas-themed, single-player browser game. Flap Ghosty, the Kiro ghost, through gaps in candy-cane pipes, grab shields and candy canes, and survive as the pipes speed up and start to move.

The whole game is one file, `app/index.html`, with inline CSS and JavaScript. It uses Canvas 2D, has no build step, and has no dependencies.

![Flappy Kiro UI](img/example-ui.png)

## Contents

- [Quick start](#quick-start)
- [How to play](#how-to-play)
- [Features](#features)
- [Project layout](#project-layout)
- [How the code fits together](#how-the-code-fits-together)
- [Configuration](#configuration)
- [Spec-driven development](#spec-driven-development)
- [Limitations](#limitations)

## Quick start

Serve the `app/` folder on port 8081 under the `/app/` path. From inside `app/`:

```bash
cd app
ln -sfn . app && python3 -m http.server 8081
```

Then open `http://localhost:8081/app/`.

The `app/app` symlink lets the server map `/app/` to the project folder. Keep it. Assets load by relative path, so the game works under any prefix that serves `index.html` and `assets/` together.

Port 8080 is used by the Kiro IDE. Do not run the game there.

## How to play

| Input | Action |
| --- | --- |
| Space, Up arrow, or click | Start a round, flap, or restart after game over |
| `B` | Toggle Blizzard mode (start screen or during a round) |
| `M` | Mute or unmute all sound |

- Each pipe you pass scores 1 point. The high score is saved in `localStorage` under `flappyKiroHigh`.
- Hitting a pipe or the ground ends the round. Touching the ceiling stops you at the ceiling but does not end the round.
- After game over, input is ignored for a short delay. A press just before the delay ends is remembered and applied once.
- Background music starts on your first flap, because browsers block audio before user input.

## Features

| Feature | What it does |
| --- | --- |
| Difficulty ramp | Easy and slow for the first 5 points. Speed rises and the gap narrows linearly until score 40, then stays at the limits. |
| Shield (bubble pickup) | Appears in about 30% of gaps. Collecting it gives 5 seconds of immunity to pipes. The bubble flashes near the end. The ground still ends the round. |
| Candy cane pickup | Appears in about 30% of the gaps that have no shield. Collecting it adds 3 bonus points, plays the score sound, and shows a "+3" pop-up. It never ends the round. |
| Moving pipes | Pipes spawned once the score is 10 or more slide up and down. The gap size stays constant and inside the play area. Pipes already on screen when you reach 10 stay still. |
| Blizzard mode | Heavy wind-blown snow and a pulsing white overlay that partly hides the pipes. It changes visuals only. Pipe positions and collisions are the same. |
| Crash effects | A snow and confetti burst, a white flash, and a screen shake. |
| Christmas look | Santa hat on Ghosty, candy-cane pipes, falling snow, round-puff clouds, and a sky that darkens to a starry dusk as the score rises. |
| Sound | Jump, score, hit, and game over effects plus looping music. |

## Project layout

```text
app/
  index.html          Entry point and all game code
  assets/             ghosty.png, jump.wav, hit.wav, score.wav, game_over.wav, music.wav
  app -> .            Symlink so the server maps /app/ to this folder
img/                  Screenshots
tests/                Optional; not created until real tests exist
.kiro/
  specs/flappy-kiro/  requirements.md, design.md, tasks.md
  steering/           product.md, structure.md, tech.md
```

## How the code fits together

All code is one IIFE in `app/index.html`. The script is ordered: `CONFIG`, derived constants, state, helpers, `update()`, `draw()`, then the loop and input wiring.

### Module map

```mermaid
flowchart TD
    subgraph Config["Configuration (frozen)"]
        CONFIG["CONFIG: physics, pipes, ghost, timing, world,<br/>audio, powerup, candy, blizzard, movingPipes,<br/>storage, colors, text"]
    end

    subgraph Input["Input"]
        KEYS["keydown: Space / ArrowUp / B / M"]
        CLICK["canvas mousedown"]
    end

    subgraph Core["Game core"]
        LOOP["loop(now)<br/>fixed-timestep accumulator"]
        UPDATE["update()<br/>one fixed step"]
        DRAW["draw(alpha)<br/>interpolated render"]
        FLAP["flap()"]
        DIE["die()"]
        RESET["reset()"]
        ADDPIPE["addPipe()"]
    end

    subgraph Helpers["Helpers"]
        COLL["circleHitsRect(), wallsOf(), clamp()"]
        DIFF["rampFor(), speedFor(), gapFor()"]
        MAKE["makeClouds(), makeSnow()"]
        PLAY["play(), startMusic()"]
    end

    subgraph Browser["Browser APIs"]
        CANVAS["Canvas 2D"]
        AUDIO["HTMLAudioElement"]
        STORE["localStorage"]
        RAF["requestAnimationFrame"]
    end

    CONFIG --> UPDATE
    CONFIG --> DRAW
    CONFIG --> ADDPIPE
    KEYS --> FLAP
    CLICK --> FLAP
    KEYS -->|B| MAKE
    RAF --> LOOP
    LOOP --> UPDATE
    LOOP --> DRAW
    FLAP --> PLAY
    FLAP --> RESET
    UPDATE --> ADDPIPE
    UPDATE --> COLL
    UPDATE --> DIE
    UPDATE --> DIFF
    ADDPIPE --> DIFF
    DIE --> PLAY
    DIE --> STORE
    PLAY --> AUDIO
    DRAW --> CANVAS
```

### Game loop

Physics advances in fixed `TIMESTEP` units (1/60 s), so motion does not depend on the display frame rate. Rendering interpolates Ghosty's position between the last two physics steps.

```mermaid
sequenceDiagram
    participant B as Browser (rAF)
    participant L as loop(now)
    participant U as update()
    participant D as draw(alpha)

    B->>L: frame at time now
    L->>L: accumulator += min(elapsed, MAX_FRAME_TIME)
    loop while accumulator >= TIMESTEP
        L->>U: update()
        U-->>L: state advanced one step
        L->>L: accumulator -= TIMESTEP
    end
    L->>D: draw(accumulator / TIMESTEP)
    L->>B: requestAnimationFrame(loop)
```

### State machine

```mermaid
stateDiagram-v2
    [*] --> ready: page load
    ready --> playing: Space / click (starts music)
    playing --> over: hits pipe or ground
    over --> ready: Space / click after restart delay
    note right of over
        A press during the delay is buffered
        and applied once the delay ends.
    end note
```

`B` toggles Blizzard in `ready` and `playing`. `M` toggles mute in any state.

### What `update()` does each step

```mermaid
flowchart TD
    A([update]) --> B["Move snow and clouds,<br/>age effects, popups, particles"]
    B --> C{"state?"}
    C -->|over| Z([return])
    C -->|ready| D["Bob Ghosty up and down"] --> Z
    C -->|playing| E["Gravity, clamp to terminal velocity,<br/>integrate position"]
    E --> F["Ceiling clamp: vy = 0, round continues"]
    F --> G["Emit trail particles"]
    G --> H["Scroll pipes at speedFor(score);<br/>addPipe() every SPACING"]
    H --> I["Moving pipes: top = baseTop + sin(age) * AMPLITUDE"]
    I --> J["Count down shield"]
    J --> K["Pickups: shield bubble and candy cane<br/>(circle vs circle)"]
    K --> L{"shield active?"}
    L -->|no| M["Wall tests: circle vs rectangle"]
    M -->|hit| X["die()"]
    L -->|yes| N
    M -->|clear| N["Score pipes that were passed"]
    N --> O{"circle reaches ground?"}
    O -->|yes| X
    O -->|no| Z
    X --> Z
```

The order is fixed on purpose: physics, ceiling clamp, pickups, Wall tests, scoring, ground test. A ground hit that places Ghosty at rest cannot be mistaken for a Wall hit.

### Collision detection

Ghosty is tested as a circle (the Hit_Circle) and each pipe as two axis-aligned rectangles (upper and lower Wall, caps included).

```mermaid
flowchart LR
    G["Ghosty sprite<br/>44 px wide"] --> HC["Hit_Circle<br/>center = sprite center<br/>radius = HITBOX_RADIUS"]
    P["Pipe"] --> W1["Upper Wall<br/>ceiling to top"]
    P --> W2["Lower Wall<br/>top + gap to floor"]
    HC --> T["circleHitsRect()"]
    W1 --> T
    W2 --> T
    T --> R["closest point on rectangle<br/>(clamp center to rect);<br/>hit if squared distance < r squared"]
```

The Hit_Circle is smaller than half the sprite, so the transparent edges and the hat do not cause unfair hits. A broad phase skips pipes that are farther than `r` horizontally.

### Pipe lifecycle

```mermaid
flowchart LR
    S["addPipe()<br/>x = canvas width"] --> G["gap = gapFor(score)"]
    G --> M{"score >= 10?"}
    M -->|yes| MV["moving = true<br/>keep baseTop away from limits<br/>by AMPLITUDE"]
    M -->|no| ST["moving = false"]
    MV --> PK{"random roll"}
    ST --> PK
    PK -->|30%| SH["shield pickup"]
    PK -->|otherwise 30%| CA["candy cane"]
    PK -->|else| NONE["no pickup"]
    SH --> SC["scrolls left each step"]
    CA --> SC
    NONE --> SC
    SC --> PASS{"x + width < ghost x?"}
    PASS -->|yes| PT["score + 1"]
    SC --> OFF{"fully off screen?"}
    OFF -->|yes| RM["removed"]
```

### Difficulty ramp

```mermaid
flowchart LR
    SC["score"] --> R["ramp = clamp((score - 5) / (40 - 5), 0, 1)"]
    R --> SP["speed = lerp(START_SPEED, MAX_SPEED, ramp)"]
    R --> GP["gap = lerp(START_GAP, MIN_GAP, ramp)"]
    SC --> MP["score >= 10: new pipes move"]
    SC --> DK["sky blends toward dusk<br/>until DUSK_SCORE"]
```

The gap is stored on each pipe when it spawns, and collision and drawing both use that stored value.

### Drawing order

`draw(alpha)` paints back to front:

```mermaid
flowchart TD
    A["Shake offset (fades out)"] --> B["Sky: day to dusk blend"]
    B --> C["Stars (as dusk deepens)"]
    C --> D["Clouds"]
    D --> E["Candy-cane pipes"]
    E --> F["Shield pickups"]
    F --> G["Candy cane pickups"]
    G --> H["Blizzard whiteout overlay (if on)"]
    H --> I["Snow"]
    I --> J["Trail and crash particles"]
    J --> K["Ghosty + Santa hat"]
    K --> L["Shield bubble"]
    L --> M["Score pop-ups"]
    M --> N["Crash flash (not shaken)"]
    N --> O["Score bar (not shaken)"]
    O --> P["Start screen or game over text"]
```

The score bar and crash flash are drawn after the shake is restored, so they stay still.

### Audio and persistence

```mermaid
flowchart LR
    F["flap()"] -->|first flap| MU["music loops"]
    F --> J["jump.wav"]
    U["update(): pass pipe"] --> S["score.wav"]
    U2["update(): pickup"] --> S
    D["die()"] --> MS["music stops"]
    D --> H["hit.wav"]
    H -->|ended| GO["game_over.wav + game over text"]
    D --> LS["save high score if beaten<br/>localStorage flappyKiroHigh"]
    M["M key"] --> MUTE["muted: pause music,<br/>play() does nothing"]
```

All sounds go through `play()`, which does nothing when muted and ignores rejected promises, so autoplay rules never stop the game. If the browser blocks the music at round start, it retries on the next flap.

## Configuration

Every tuning value lives in the frozen `CONFIG` object at the top of the script. It is never modified at runtime, and no other file holds tuning values.

| Group | Contents |
| --- | --- |
| `physics` | gravity, flap velocity, terminal velocity, timestep, frame-time cap |
| `pipes` | ramp start and end scores, speeds, gaps, spacing, size, stripe drawing |
| `ghost` | position, size, hitbox radius, trail, hat |
| `timing` | restart delay, input buffer, shake, flash, pop-ups, particles, crash burst |
| `world` | canvas size, score bar height, clouds, snow, stars, dusk score |
| `audio` | volumes and asset paths |
| `powerup` | shield spawn chance, duration, warning time, radius, bubble look |
| `candy` | spawn chance, bonus points, radius, look |
| `blizzard` | flake count, wind, whiteout alpha range, pulse period |
| `movingPipes` | start score, amplitude, speed |
| `storage` | the `localStorage` key |
| `colors`, `text` | palette, labels, festive game over lines |

To change how the game feels, edit a value in `CONFIG`. For example, set `movingPipes.START_SCORE` to `5` to start moving pipes earlier, or raise `candy.BONUS` for bigger rewards.

## Spec-driven development

The game was built from a Kiro spec in `.kiro/specs/flappy-kiro/`:

- `requirements.md`: ten requirements with acceptance criteria.
- `design.md`: architecture, collision design, data models, and correctness properties.
- `tasks.md`: the implementation plan.

The steering files in `.kiro/steering/` record the product, tech, and structure rules. Update the spec before changing behavior.

## Limitations

- Touch and mobile input, window resizing, and asset or audio load failures are out of scope.
- There are no automated tests. The correctness properties in `design.md` are checked by playing the game.
