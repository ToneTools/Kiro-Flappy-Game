# Structure

```
app/
  index.html        Entry point and all game code
  assets/           Sprites and audio (ghosty.png, jump.wav, game_over.wav, hit.wav, score.wav, music.wav)
img/                Screenshots and images
tests/              Optional tests (create only when real tests exist)
.kiro/specs/flappy-kiro/   requirements.md, design.md, tasks.md
.kiro/steering/            These steering files
```

- Put all game files in `app/`. Put assets in `app/assets/`.
- `app/app` is a symlink to `.` used so the server maps `/app/` to the project folder. Do not delete or edit it.
- Keep the code in `app/index.html` ordered: `CONFIG`, state, input, `update()`, `draw()`, loop.
- Follow the spec in `.kiro/specs/flappy-kiro/` before changing behavior, and update it when behavior changes.
