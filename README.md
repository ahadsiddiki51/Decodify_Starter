# Decodify · Signal Foundry

**A six-stage platformer by JU_Token_sesh for the Decode December Online Preliminary.**

Restore power to open gates and change the route ahead. The two rebuilt starter stages introduce the platforming skills you’ll need in Signal Foundry, where relays light alternate paths, raise a crossing, and power the final climb.

**Built with Phaser 3, TypeScript, and Vite.**

## Play locally

Use Node.js 22.12 or later.

```bash
npm ci
npm run dev
```

Open the URL printed by Vite. Press **Enter** to open Level Select, then **Enter** again to start First Steps. Progress unlocks the next stage as you play. On Windows PowerShell, use `npm.cmd` if your execution policy blocks `npm`.

> **For judges:** Press **U** on Level Select to unlock all six stages. Try **1-3 Relay Yard** for the first relay puzzle or **1-5 Slag Run** to see a relay change the terrain.

After dependencies are installed, the game can run locally without internet access. The levels and Keeper dialogue are authored and use no runtime AI service.

## Stages

| Stage | What to look for |
| --- | --- |
| **1-1 · First Steps** | Practice jumping over a recoverable dip, pass a walker, and climb a ridge. |
| **1-2 · The Toolkit** | Use a spring to reach an upper walkway, ride a moving platform, and climb to the exit. |
| **1-3 · Relay Yard** | Restore circuits in a snow-covered yard and light the route to the raised exit. |
| **1-4 · Signal Tower** | Power both beacons and cross the storm tower by shuttle or service ledges. |
| **1-5 · Slag Run** | The first S relay releases coolant and raises a shortcut. The second opens the gate. |
| **1-6 · Core Vault** | Send power from both decks to light the extraction climb in the crystal vault. |

## What we changed

- **Level design.** Rebuilt both starter layouts with safe practice areas and a progression from basic jumps to springs and timed crossings. Added four stages that build on those skills with relay puzzles and route choices.
- **Gameplay.** Added touch-activated relays and gates linked by channel. Each distinct switch contributes once per attempt. A gate stops blocking the player when its channel reaches the required count. Pause preserves relay progress, while a restart or retry resets it. Dropper enemies warn the player before falling.
- **Visuals and sound.** Added snow, storm, slag, and crystal environments, readable relay states, and activation effects. Coin pickups use a short chime, with separate cues for damage and level completion.
- **Menus and HUD.** Reworked Level Select into a two-row layout with keyboard focus and explicit lock labels. Moved level hints below the score and lives bar and updated the Result screen to make advancing or retrying clear.

## Controls

| Action | Input |
| --- | --- |
| Move | `A` / `D` or `←` / `→` |
| Jump | `Space`, `W`, `Z`, or `↑` |
| Choose a stage | `←` / `→`, then `Enter` or `Space`. Use `1`–`6` to open an unlocked stage directly. |
| Pause or resume | `Esc` or `P` |
| Restart or retry | `R` |
| Return to Level Select | `Q` from Pause or `Esc` from Result |
| Confirm the Result action | `Enter` or `Space` |
| Unlock all stages | `U` on Level Select |
| Open the physics tuning panel | Backtick |
| Clear saved progress | Press `R` twice on the title screen |

Touch devices display on-screen controls.

## Implementation

| Area | Where to look |
| --- | --- |
| Stage layouts and progression | [Level JSON](src/levels/world1/) · [Stage registry](src/levels/worlds.ts) |
| Entity registration and spawning | [Entity factories](src/content/index.ts) · [LevelManager](src/systems/LevelManager.ts) |
| Relay state and collisions | [RelayState](src/entities/RelayState.ts) · [GameScene](src/scenes/GameScene.ts) |
| Stage-specific environmental changes | [FoundryScenarios](src/systems/FoundryScenarios.ts) |
| Art and audio | [Procedural textures](src/core/textures.ts) · [AudioFeedback](src/systems/AudioFeedback.ts) |

See the [level format](docs/LEVEL_FORMAT.md), [extension guide](docs/EXTENDING.md), [physics tuning guide](docs/TUNING.md), and [art and asset guide](docs/ASSETS.md) for development details.

## Verification and build

```bash
npm run check
```

The submission check verifies the game name, scans source files for hardcoded API keys, validates the levels, runs TypeScript and unit checks, and builds the production bundle in `dist/`.

For separate browser coverage, run `npx playwright install chromium` once, then `npm run test:e2e`. The suite includes [relay interactions](tests/e2e/relay.spec.ts) and [Foundry scenario resets](tests/e2e/foundry-scenarios.spec.ts). Use `npm run preview` to serve the production build locally after building it.

## Credits

**JU_Token_sesh:** Oywon Islam, Md. Ahad Siddiki, Md kabir Hossain, and Md. Al-Mizan.

Built on the Decodify workshop starter. Signal Foundry’s procedural environments, tiles, and relay art were created by the team alongside the original starter artwork. See the [audio inventory](public/audio/README.md) for the supplied gameplay clips and their uses.

[Decode December problem statement and judging criteria](docs/Decodify_Problem_Statement.pdf)
