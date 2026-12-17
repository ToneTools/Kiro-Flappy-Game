# Requirements Document

## Introduction

Flappy Kiro is a retro, browser-based endless scroller. The player guides a Christmas character (the Ghosty sprite) through gaps in scrolling pipes. The look follows the reference screenshot: a sky-blue play area with clouds, green pipes, and a score bar below the play area. Passing a pipe pair scores a point. Colliding with a pipe makes a funny sound. Colliding with the ground ends the game. 

## Glossary

- **Game**: The Flappy Kiro browser application served from `app/index.html`.
- **Character**: The Ghosty sprite controlled by the player.
- **Velocity**: The Character's vertical speed and direction, in play-area units per second.
- **Hit_Circle**: The circle centered on the Character's sprite that is used for all collision tests.
- **Wall**: One rectangular half of a Pipe (the upper or lower part, including its cap) on either side of the gap.
- **Pipe**: A candy-cane obstacle pair with a gap the Character must pass through.
- **Particle**: A small snowflake or sparkle that fades out after being emitted.
- **Score_Bar**: The strip below the play area showing the current score and the high score.

## Requirements

### Requirement 1: Flight and Pipes

**User Story:** As a player, I want to make the Character flap through an endless stream of pipes, so that I can steer it and keep playing as long as I survive.

#### Acceptance Criteria

1. WHEN the player presses the space key or clicks the canvas, THE Game SHALL set the Character's Velocity to a fixed upward ascent velocity.
2. WHILE a round is in progress, THE Game SHALL apply a constant downward gravity acceleration to the Character's Velocity on every physics update.
3. WHEN the Character flaps, THE Game SHALL play the jump sound.
4. WHILE a round is in progress, THE Game SHALL emit a trail of snowflake or sparkle particles behind the Character.
5. WHILE a round is in progress, THE Game SHALL scroll Pipes from right to left.
6. WHILE a round is in progress, THE Game SHALL spawn new Pipes with gaps at varying heights, each gap height being strictly greater than 0.
7. WHILE a round is in progress, THE Game SHALL limit the Character's downward Velocity to a terminal velocity.
8. WHILE a round is in progress, THE Game SHALL carry the Character's Velocity over between physics updates, changing it only through gravity and flaps.
9. WHILE a round is in progress, THE Game SHALL advance physics in fixed timesteps and render the Character at a position interpolated between the last two physics steps, so that motion is independent of display frame rate.

### Requirement 2: Collisions

**User Story:** As a player, I want collisions to end the round, so that the game has a challenge.

#### Acceptance Criteria

1. THE Game SHALL test collisions using the Hit_Circle for the Character and axis-aligned rectangles for each Wall.
2. IF the Hit_Circle overlaps a Wall rectangle, THEN THE Game SHALL end the round.
3. IF the Hit_Circle reaches the ground, THEN THE Game SHALL end the round.
4. IF the Hit_Circle reaches the ceiling, THEN THE Game SHALL stop the Character at the ceiling and set its Velocity to zero, without ending the round.
5. WHEN the Character collides with a Wall or the ground, THE Game SHALL play the hit sound.
6. WHEN the Character collides with a Wall or the ground, THE Game SHALL shake the screen briefly.
7. WHEN the hit sound finishes playing, THE Game SHALL play the game over sound and show the game over message.
8. WHEN the Character collides with a Wall or the ground, THE Game SHALL emit a burst of snow and confetti Particles from the Character and flash the screen white briefly.

### Requirement 3: Scoring

**User Story:** As a player, I want to see my score, so that I can track and beat my best run.

#### Acceptance Criteria

1. WHEN the Character passes a Pipe, THE Game SHALL increase the score by one.
2. WHEN the score increases, THE Game SHALL play the score sound.
3. WHEN the score increases, THE Game SHALL show a "+1" pop-up near the Character and flash the Score_Bar.
4. THE Score_Bar SHALL display the current score and the high score.
5. WHEN a round ends with a score above the high score, THE Game SHALL save the new high score in the browser.

### Requirement 4: Start and Restart

**User Story:** As a player, I want to start and restart easily, so that I can jump into a new round quickly.

#### Acceptance Criteria

1. WHEN the page loads, THE Game SHALL show a start screen with instructions.
2. WHEN the game over screen appears, THE Game SHALL ignore restart input for a short delay.
3. WHEN the player presses the space key or clicks the canvas on the game over screen after the delay has elapsed, THE Game SHALL start a new round.
4. WHEN a round starts, THE Game SHALL start playing the background music, so that music begins only after player input.
5. WHEN a round ends, THE Game SHALL stop the background music.

### Requirement 5: Retro Christmas Look
**User Story:** As a player, I want a retro Christmas look, so that the game feels like a festive arcade game.
#### Acceptance Criteria
1. THE Game SHALL render the Ghosty sprite wearing a Santa hat as the Character over a sky background that shifts from day toward a starry dusk as the score rises.
2. THE Game SHALL render snowy, Christmas-themed clouds and falling snow across the play area.
3. WHILE the Game is running, THE Game SHALL move each cloud at a distinct speed that differs from every other cloud's speed, so that clouds appear to sit at different distances.
4. THE Game SHALL render Pipes as red and white candy canes with green capped ends, in a retro pixel style, and render the Score_Bar in green.

### Requirement 6: Feel and Controls
**User Story:** As a player, I want fair, rewarding controls, so that the game stays fun and replayable.
#### Acceptance Criteria
1. WHILE a round is in progress, THE Game SHALL keep difficulty easy for the first few points, then progressively increase the Pipe scroll speed and decrease the gap size as the score rises, up to fixed limits.
2. WHEN the player presses flap shortly before a round can start or restart, THE Game SHALL act on that press once it becomes valid.
3. WHEN the game over screen appears, THE Game SHALL show a festive message based on the score, and a "New high score!" message if the high score was beaten.
4. WHEN the player presses the M key, THE Game SHALL toggle all sound on or off, and THE Score_Bar SHALL show the sound state.
5. THE Game SHALL read every tuning value from a single frozen configuration object that is never modified at runtime.

### Requirement 7: Shield Power-up
**User Story:** As a player, I want to grab a short shield, so that I can survive a mistake and feel rewarded for a risky flight.
#### Acceptance Criteria
1. WHILE a round is in progress, THE Game SHALL occasionally place a Shield pickup inside a Pipe gap.
2. WHEN the Hit_Circle overlaps a Shield pickup, THE Game SHALL collect it, activate the Shield for a short duration, and play the score sound.
3. WHILE the Shield is active, THE Game SHALL ignore Wall collisions and draw a bubble around the Character, with the bubble flashing in its last moments.
4. WHEN the Shield duration ends, THE Game SHALL resume Wall collisions. Ground collisions SHALL end the round even while the Shield is active.

### Requirement 8: Blizzard Mode
**User Story:** As a player, I want a harder blizzard mode, so that I can challenge myself with reduced visibility.
#### Acceptance Criteria
1. WHEN the player presses the B key on the start screen or while a round is in progress, THE Game SHALL toggle Blizzard mode, and THE Game SHALL show the mode state on the start screen and in the Score_Bar.
2. WHILE Blizzard mode is on and a round is in progress, THE Game SHALL draw heavy, wind-blown snow and a pulsing whiteout that partly hides the Pipes.
3. WHILE Blizzard mode is on, THE Game SHALL keep Pipe positions, gaps, and collisions the same as in normal mode.

### Requirement 9: Candy Cane Pickups
**User Story:** As a player, I want to grab candy canes in the pipes, so that I can boost my score by taking risks.
#### Acceptance Criteria
1. WHILE a round is in progress, THE Game SHALL occasionally place a Candy Cane pickup inside a Pipe gap.
2. WHEN the Hit_Circle overlaps a Candy Cane pickup, THE Game SHALL collect it, add bonus points to the score, and play the score sound.
3. WHEN a Candy Cane is collected, THE Game SHALL show a bonus pop-up near the Character and flash the Score_Bar.
4. THE Game SHALL NOT end the round when the Character touches a Candy Cane.

### Requirement 10: Moving Pipes
**User Story:** As a player, I want pipes to start moving at higher scores, so that the game gets more challenging.
#### Acceptance Criteria
1. WHEN the score reaches 10, THE Game SHALL make each newly spawned Pipe move its gap up and down as it scrolls.
2. WHILE a Pipe is moving, THE Game SHALL keep its gap size constant and inside the play area, and use its current position for collisions and drawing.
3. WHILE the score is below 10, THE Game SHALL keep Pipes stationary.

