# Ghostball

A mobile-first web trainer for pool players' ghost-ball aiming: it sets up a shot, shows it
from the shooter's eye, lets you place the ghost ball where you think the cue ball must
arrive, then simulates the shot and tells you how many millimetres out you were and whether
the ball would have dropped.

**Live demo: <https://jonny1987.github.io/ghostball/>** (best on a phone, in portrait)

<!-- TODO: add screenshot docs/screenshot.png -->

## What it does

- **First-person 3D views** in two stances, standing and down on the shot, each with its
  own camera rig that keeps the cue ball, ghost and target pocket in frame.
- **Free 2D ghost placement.** Drag anywhere on screen to move the ghost by relative
  swipes, then refine with four-way nudge buttons (0.25 mm fine, 1 mm coarse). The ghost
  may overlap the object ball or sit short of it, so judging the touching distance is part
  of the skill, not just the angle.
- **Honest outcomes.** A submitted shot is potted, sent to the wrong pocket, rattled in the
  jaws, run into a cushion, or missed altogether (a whiff), decided against real
  pocket-mouth geometry.
- **Measured feedback.** Position error in mm with its direction ("too thin"), a signed
  gap/overlap figure, a grade band (perfect ≤ 0.5 mm, excellent ≤ 1.5, good ≤ 3,
  close ≤ 6), and the pocket's actual forgiveness window at that distance.
- **Three difficulty levels**: Straight-ish (cuts up to 20°), Club (up to 55°, the default)
  and Sharp (25–80°, weighted towards the side pockets).
- **Drill settings**: hide the ghost per stance for a blind drill, a semi-transparent
  ghost, and a placement restriction (anywhere / on the perpendicular line through the
  object ball / touching only).
- **Deterministic, shareable shots.** `?seed=…&level=…&gv=…` reproduces the same shot on
  any device.
- **Per-level stats** (attempts, pots, streaks, best error) kept in `localStorage`. There
  is no backend and no account.

## Tech stack

TypeScript (strict), Three.js (the only runtime dependency), Vite, Vitest, Biome for
lint and format, GitHub Actions for CI and the GitHub Pages deploy. The UI is plain DOM,
with no framework.

## How it works

1. **Generate.** `src/core/generate.ts` builds a shot from `(seed, level, generator
   version)` using a seeded PRNG and rejection sampling. A shot is only accepted if it is
   pottable and can be framed by the standing camera, including at the extreme ghost
   placements. The framing maths (`fitStandingZoom`) lives in the core and is shared by
   the generator's check and the runtime camera.
2. **Place.** The ghost moves freely inside a disc around the object ball, out to one
   ball diameter of gap and in to full overlap. Swipes and nudges are converted from
   screen space to table millimetres through the current camera. With a placement
   restriction active, movement is projected onto that constraint instead: a line
   through the object ball, or the touching circle clamped to the arc the cue ball can
   physically reach.
3. **Resolve the contact.** The placed ghost is treated as an *aim*, not as the contact
   itself. The cue ball is driven from its position along the ray through the ghost, and
   `effectiveContact` (`src/core/simulate.ts`) finds the first point on that ray where
   the two ball centres are one diameter apart. An overlapping or short ghost therefore
   strikes at a slightly different angle than drawn, and an aim line that passes more
   than a ball diameter from the object ball is a whiff.
4. **Simulate.** The object ball leaves along the line of centres. An exact event
   simulation intersects that ray with pocket-capture segments, mouth gaps and
   jaw-bounded cushion spans; the earliest valid event wins, with a jaw-rattle rule and
   an approach-angle cap on the pockets.
5. **Score.** `src/core/score.ts` grades the distance between the placed ghost and the
   true ghost position in mm, and reports the window of contacts that would still pot,
   clipped against the simulator so the feedback text never contradicts the outcome.

### Architecture

```
src/core/    pure geometry in mm and radians: table, generate, constraint,
             simulate, score (tests alongside)
src/scene/   Three.js layer: cameras, balls, materials, input, animation,
             contact-zoom inset, off-frame pocket chevron, runtime assertions
src/ui/      store, HUD, result panel, localStorage settings and stats
src/debug/   top-down canvas view (?debug=1 overlay and the result mini-map)
src/main.ts  wiring
```

- `src/core/` has no dependencies and no DOM access. CI enforces this twice: an import
  check (`scripts/purity-check.sh`) and a separate `src/core/tsconfig.json` with no DOM
  lib.
- The 3D scene and the top-down canvas are two independent projections of the same core
  state, cross-checked by a runtime assertion in development and under `?debug=1`.
- The core is covered by golden-vector, property and boundary tests (Vitest).

## Getting started

Prerequisites: Node.js 22 (the version CI uses) and npm. No environment variables are
needed.

```bash
npm ci
npm run dev        # local dev server
npm test           # unit tests
npm run ci         # typecheck + lint + tests + purity check + build (what CI runs)
```

Other scripts: `npm run typecheck`, `npm run lint`, `npm run lint:fix`,
`npm run test:watch`, `npm run purity`, `npm run build`, `npm run preview`.

Every push to `main` runs the same pipeline in GitHub Actions and deploys `dist/` to
GitHub Pages. The Vite `base` is `/ghostball/`, so change it in `vite.config.ts` if you
host the build elsewhere.

### URL parameters

| Parameter | Effect |
| --- | --- |
| `?seed=<n>&level=<1\|2\|3>&gv=<n>` | Reproduces a specific shot. `gv` is the generator version (currently 6); a link made with an older version regenerates rather than silently showing a different shot. |
| `?debug=1` | Top-down overlay drawn from the same core state as the 3D scene, plus runtime assertions. |
| `?rig=d1\|d2\|d3` | Switches between candidate camera rigs for the down stance. |

## Status and limitations

Working prototype (v0.1), deployed and playable.

- The physics is deliberately simple: a pure line-of-centres model with no throw, spin,
  squirt, swerve or speed effects. Pocket forgiveness is modelled as an effective mouth
  width plus slop and an approach-angle cap.
- The simulation ends at the first cushion or pocket event. The bounce in the animation
  is cosmetic.
- Table and pocket dimensions are constants in `TableConfig` (`src/core/table.ts`) and
  have not yet been calibrated against a physical table.
- Settings for sound, haptics, the cue stick, the contact chip and the inset exist in
  storage but have no UI yet.
- The build ships as one JavaScript chunk containing all of Three.js; it has not been
  code-split.

## Further reading

- [`docs/decisions.md`](./docs/decisions.md): the decision and tuning log, including the
  move from the original touching-only placement to free placement. It is the up-to-date
  record where it differs from the plan.
- [`PLAN.md`](./PLAN.md): the original development plan and geometry specification.
- [`docs/research/`](./docs/research/): background notes on geometry, rendering, stack
  and UX.

## Author

Built by [Jonny1987](https://github.com/Jonny1987).
