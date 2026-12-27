# H5 Games

A collection of polished HTML5 browser games, organized as independent projects with reproducible local and platform-specific builds.

## Games

| Game | Description | Stack | Status |
| --- | --- | --- | --- |
| [Ludo Royale · The Prince of Nowhere](https://sakuralabs.vip/ludo-royale/) | Enter the Royal Cup in a voiced solo adventure, or jump straight into a Ludo match against Elara. Progress saves in your browser. Source maintained privately. | Three.js, Vite | [Play the story](https://sakuralabs.vip/ludo-royale/play/) · [Quick match](https://sakuralabs.vip/ludo-royale/play/?demo=quick) |
| [Ludo Royale](games/ludo-royale) | A mobile-first 3D Ludo adventure with kingdom building, treasury encounters and local practice rivals. Source maintained privately. | Three.js, Vite | [Play the preview](https://jj-h5-games.iamjared.chatgpt.site/games/ludo-royale/index.html) |
| [The Impossible Snake](games/the-impossible-snake) | A cinematic 3D snake survival game with ten levels, hunters, obstacles, lives, boosters, adaptive audio, and desktop/mobile controls. | React, Three.js, React Three Fiber, Vite | [Play over HTTPS](https://jaredjos.github.io/H5-Games/the-impossible-snake/) |
| [NIGHTTRACE](games/nighttrace) | A landscape-first horde-survival action game with eight fully staged weapon VFX systems, ten animated boss patterns, timed support relics, a clock-shaped difficulty curve, build-aware sovereign durability, Trace circuits, awakenings, and persistent progression. | React, TypeScript, PixiJS, Vite | [Play latest public build](https://nighttrace-game.vercel.app/) |

## Repository Layout

```text
games/
  nighttrace/
  the-impossible-snake/
```

Each game owns its source, assets, dependency lockfile, submission metadata, and packaging scripts. Generated folders and upload archives are intentionally excluded from Git.

## Run A Game

```powershell
cd games/nighttrace
pnpm install --frozen-lockfile
pnpm dev
```

## Production Build

```powershell
cd games/nighttrace
pnpm build
```

Each game documents any additional launchers or platform-specific packaging in
its own README.
