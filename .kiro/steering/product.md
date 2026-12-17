# Product

Flappy Kiro is a single-player browser game with a Christmas theme. The player taps space or clicks to flap Ghosty, the Kiro ghost, through gaps in candy-cane pipes.

- Score: one point per pipe passed. The high score persists in `localStorage` under `flappyKiroHigh`.
- Difficulty ramps up gradually. The first pipes are slow with wide gaps, then speed rises and gaps narrow up to a limit.
- Sound: jump, score, hit, and game over effects, plus looping music. The M key mutes everything.
- Look: Santa hat on Ghosty, snow, round-puff clouds, and a sky that darkens to dusk as the score rises.
- Scope: keep it a small workshop prototype. Do not add features the user did not ask for. Touch and mobile input, resizing, and asset failure handling are out of scope.

Detailed requirements and design live in `.kiro/specs/flappy-kiro/`.
