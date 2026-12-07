# Ghostball — ghost-ball trainer

[![CI](https://github.com/Jonny1987/ghostball/actions/workflows/ci.yml/badge.svg)](https://github.com/Jonny1987/ghostball/actions/workflows/ci.yml)

**[▶ Play it in your browser](https://jonny1987.github.io/ghostball/)** — no install, no
account, works on a phone.

Ghostball trains the one skill every pool aiming system comes back to: seeing the *ghost
ball* — the spot the cue ball has to occupy at the moment of contact for the object ball to
go in. It deals you a shot, shows it from the shooter's eyes, lets you place a ghost ball
where you think it belongs, and then tells you to the tenth of a millimetre how close you
were — and whether the ball would really have dropped, against real pocket-jaw geometry.

<p align="center">
  <img src="docs/screenshots/standing.webp" width="260" alt="Standing view: the cue ball and cue at the bottom, the red object ball with a white ghost ball placed against it, and the target corner pocket ringed at the top." />
  <img src="docs/screenshots/down.webp" width="260" alt="Down-on-the-shot view: sighting along the cue through the cue ball to the ghost ball, with a zoomed inset of the contact point." />
  <img src="docs/screenshots/result-potted.webp" width="260" alt="Result panel: Potted, graded Excellent at 1.0 mm from perfect, with the cut angle, the margin inside the jaws, the pocket's forgiveness window and a top-down mini-map." />
</p>
<p align="center">
  <sub>Standing at the table · down on the shot · the verdict.
  (<a href="https://jonny1987.github.io/ghostball/?seed=27&level=2&gv=6">This exact shot</a>.)</sub>
</p>

## How to play

1. **Read the shot.** The target pocket is ringed. Toggle **Standing / Down** to look at it
   the way you would at a real table — walk-up view first, then down on the cue. The down
   view adds a zoomed inset of the contact point.
2. **Place the ghost ball.** Drag anywhere on the screen to slide it, then tighten up with
   the ◀ ▶ ▲ ▼ buttons (0.25 mm per tap; hold to repeat, and it speeds up to 1 mm steps).
   The ghost can sit anywhere near the object ball — overlapping it or short of it — so
   judging the *touching distance* is part of the drill, not just the angle.
3. **Submit.** The true ghost ball is revealed, the object ball rolls, and the result panel
   breaks down your guess.

The chip above the submit bar reads out your current contact live — fullness (how much of
the object ball the cue ball covers), the nearest fraction-ball name, the cut angle, and any
gap or overlap.

| Key | Action |
|---|---|
| `←` `→` `↑` `↓` | Nudge the ghost 0.25 mm (`Shift` for 1 mm) |
| `Enter` | Submit, then next shot |
| `S` | Switch stance |
| `N` / `R` | Next shot / retry (after a result) |
| `Esc` | Close settings |

## What you get back

<p align="center">
  <img src="docs/screenshots/result-miss.webp" width="260" alt="Result panel for a miss: hit the cushion, graded Close at 4.0 mm from perfect, aimed too full, missed by 9.3 mm; the pocket forgave ±3.2° and the guess was 3.7° off." />
  <img src="docs/screenshots/peek.webp" width="260" alt="Hold to peek: the true ghost ball shown as a translucent cyan ball next to the white guess." />
  <img src="docs/screenshots/settings.webp" width="260" alt="Settings popup: show the ghost ball when standing, show when down, semi-transparent, and a placement restriction dropdown." />
</p>
<p align="center">
  <sub>A miss, explained · hold to peek at the answer · drill settings.</sub>
</p>

- **A verdict from simulation, not a rule of thumb.** Potted, missed into a cushion,
  rattled in the jaws, dropped in the wrong pocket, or a whiff (the cue ball misses the
  object ball entirely).
- **How far off, and which way.** Position error in mm, direction error in degrees, "aimed
  too thin" / "too full", your cut angle against the true one, and whether your ghost was
  touching, short, or overlapping.
- **A grade** on position error: Perfect ≤ 0.5 mm, Excellent ≤ 1.5 mm, Good ≤ 3 mm,
  Close ≤ 6 mm, otherwise Miss.
- **The pocket's forgiveness from where you were.** "The pocket forgave ±5.4° from here;
  you were 0.8° off" — the lesson that the same error pots a short shot and misses a long
  one. When the grade and the outcome disagree, the panel says why.
- **A top-down mini-map** of the shot: your aim line, where the object ball actually went,
  and the true ghost position.

### Training tools

- **Three levels** — tap the level pill to cycle *Straight-ish* (cuts up to 20°), *Club*
  (up to 55°, the default) and *Sharp* (25–80°, longer shots, more side pockets). The app
  suggests moving up after 8 pots in a row or 80 % over your last 20.
- **Hold to peek** shows the true ghost ball while you aim. Peeked and retried attempts are
  marked *assisted* and don't count towards your streak.
- **Blind drill** — hide the ghost ball in the standing view, the down view, or both. You
  still move it and the contact chip stays live; it only appears at the reveal.
- **Placement restriction** — *Anywhere* (free placement, the default), *Touching* (the
  ghost stays in contact with the object ball, so only the angle is judged), or
  *Perpendicular* (the ghost slides along a line through the object ball, square to the
  cue-ball line).
- **Semi-transparent ghost** so the object ball stays visible when the two overlap.
- **Shareable shots.** Every shot is generated from a seed shown in the top bar and kept in
  the URL — send the link and the other person gets the same shot on any device.

Streaks, stats and settings are kept in your browser's `localStorage`. There is no back end.

## URL parameters

| Parameter | Effect |
|---|---|
| `?seed=<n>&level=<1\|2\|3>&gv=<n>` | A specific shot. `gv` is the generator version; a link from an older generator deals a fresh shot (with a notice) rather than silently showing a different one. |
| `?debug=1` | Top-down overlay drawn from the same state as the 3D scene. |
| `?rig=d1\|d2\|d3` | Down-view camera candidates, for on-device comparison (`d3` is the default). |

<p align="center">
  <img src="docs/screenshots/debug.webp" width="720" alt="Desktop layout with ?debug=1: the standing view of the shot with a top-down table overlay in the top-right corner showing the cue ball, object ball, ghost and target pocket." />
</p>
<p align="center"><sub><code>?debug=1</code> on a desktop viewport.</sub></p>

## Development

Node 22 is what CI uses.

```bash
npm ci
npm run dev
```

| Script | What it does |
|---|---|
| `npm run dev` | Vite dev server |
| `npm test` | Vitest — geometry core (golden vectors, properties, boundaries) |
| `npm run typecheck` | `tsc` for the app, and again for `src/core` with no DOM lib |
| `npm run lint` | Biome (`npm run lint:fix` to apply fixes) |
| `npm run purity` | Fails if `src/core` imports Three.js or any scene/UI/debug code |
| `npm run build` | Production build into `dist/` |
| `npm run ci` | All of the above, in the order CI runs them |

Pushes to `main` run the same checks in GitHub Actions and deploy `dist/` to GitHub Pages
(Pages source: "GitHub Actions"). The app is served from `/ghostball/` — see `base` in
`vite.config.ts` if you fork under another name.

### Repo layout

```
src/core/    pure geometry, simulation, scoring, shot generation + tests (mm / radians)
src/scene/   Three.js first-person layer: cameras, balls, aids, animation, input
src/ui/      store, HUD, result panel, localStorage settings and stats
src/debug/   top-down canvas view (?debug=1 overlay and the result mini-map)
docs/        decisions log, research notes, screenshots
```

## How it works

- **The guess is an aim, not a contact.** Your ghost ball is a 2D position near the object
  ball. On submit the cue ball is driven from its spot along the line through your
  placement, and geometry resolves where it first touches the object ball. A placement that
  overlaps or stops short still produces a real contact (at a slightly different angle than
  you drew); an aim line passing more than a ball-width from the object ball is a whiff.
- **The object ball is then simulated to its first event** against the real table: cushions
  bounded by the pocket jaws, a jaw-rattle rule, and a cap on the approach angle a pocket
  will accept. The forgiveness window quoted in the result is clipped against that same
  simulation, so the text never claims a margin the simulator wouldn't honour.
- **Shots are generated, not authored.** A seeded generator picks cue ball, object ball and
  pocket within the level's cut-angle and distance ranges, and rejects any shot that
  can't be framed — target pocket, cue ball and every legal ghost placement must fit the
  standing view on a reference phone viewport.
- **`src/core` is pure.** No DOM, no Three.js — enforced in CI by an import check and a
  separate no-DOM `tsconfig`. The 3D scene and the top-down view are two independent
  projections of the same core state, cross-checked at runtime by an assertion.
- **One runtime dependency** (`three`). The table, cloth, balls and lighting are all
  procedural; the scene renders on demand rather than every frame.

### Physics simplifications (deliberate)

A pure line-of-centres model on a WPA 9 ft table: no throw, spin, squirt, swerve or speed
effects. Pocket forgiveness is an effective mouth width plus a slop allowance and the
approach-angle cap. The simulation ends at the first cushion — the bounce you see in the
animation is theatre, asserted to end at the analytic event point. Every tunable lives in
`TableConfig` (`src/core/table.ts`).

## Project docs

- [`PLAN.md`](./PLAN.md) — the development plan: design decisions, architecture, the
  geometry and scoring spec (§4), milestones.
- [`docs/decisions.md`](./docs/decisions.md) — running log of decisions made since. It
  takes precedence over the plan where they differ; most notably the move from the plan's
  "touching-only" model to free 2D placement, and the camera and drill changes that
  followed.
- [`docs/research/`](./docs/research/) — longer background notes on geometry, rendering,
  stack and UX (superseded by `PLAN.md` §4 where they disagree).

### Status

Playable end to end in both stances. Still open, per the decisions log: a stats screen (the
data is already collected), the rest of the settings (sound, haptics, cue stick, contact
chip and inset toggles), onboarding, sounds, PWA/offline support, a browser smoke test in
CI, and on-device tuning of the feel constants and pocket-forgiveness knobs.
