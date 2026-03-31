# Design Document: Flappy Bird Game

## Overview

A self-contained Flappy Bird clone delivered as a single `.html` file with all CSS and JavaScript embedded inline. The game runs entirely in the browser with no build step, no external dependencies, and no server — just open the file and play.

The implementation uses a `<canvas>` element for all rendering, vanilla JavaScript for game logic, and the Web Audio API for sound effects. Game state is managed through a simple state machine with four states: `START`, `PLAYING`, `PAUSED`, and `GAME_OVER`. A `requestAnimationFrame` loop drives physics, rendering, and input processing each frame using delta-time to keep speed consistent across different refresh rates.

Key design goals:
- Zero external dependencies — pure HTML/CSS/JS
- Single file, works over `file://`
- Responsive canvas that adapts to viewport and orientation changes
- Forgiving hitboxes for a fair-feeling game
- Persistent high score and sound preference via `localStorage`
- Difficulty that scales with score to maintain engagement

---

## Architecture

The entire game lives in one HTML file. Logical sections are separated by comments:

```
index.html
├── <style>          — layout, canvas centering, UI overlay styles
├── <canvas>         — the rendering surface
├── <script>
│   ├── Constants    — GRAVITY, JUMP_VELOCITY, PIPE_SPEED, GAP_SIZE, thresholds, etc.
│   ├── State        — mutable game-state variables (bird, pipes, score, gameState)
│   ├── Audio        — Web Audio API context + sound generation helpers
│   ├── Input        — keyboard and touch event handlers
│   ├── Physics      — update functions (bird, pipes, collision, scoring)
│   ├── Renderer     — all canvas draw calls
│   ├── GameControl  — start / pause / resume / reset / game-over transitions
│   └── Bootstrap    — event listener wiring + initial render call
```

### State Machine

```mermaid
stateDiagram-v2
    [*] --> START
    START --> PLAYING : spacebar / tap
    PLAYING --> PAUSED : Escape / pause button
    PLAYING --> GAME_OVER : collision
    PAUSED --> PLAYING : Escape / pause button / tap
    GAME_OVER --> START : spacebar / tap
```

### Game Loop

```mermaid
flowchart TD
    RAF[requestAnimationFrame] --> DT[Compute delta-time]
    DT --> PHY[Update physics\nbirdUpdate + pipesUpdate]
    PHY --> COL[Collision detection]
    COL -->|hit| GO[Transition → GAME_OVER]
    COL -->|clear| SCR[Update score]
    SCR --> DRAW[Render frame]
    DRAW --> RAF
```

---

## Components and Interfaces

### Constants

All tunable values are declared as `const` at the top of the script block so they are easy to find and adjust.

```js
const CANVAS_WIDTH  = 480;   // logical width (px)
const CANVAS_HEIGHT = 640;   // logical height (px)
const GRAVITY       = 1800;  // px/s²
const JUMP_VELOCITY = -520;  // px/s (negative = upward)
const PIPE_WIDTH    = 60;    // px
const PIPE_SPEED_INIT = 200; // px/s
const GAP_SIZE_INIT   = 160; // px
const GAP_SIZE_MIN    = 110; // px
const PIPE_INTERVAL   = 220; // px of travel between spawns
const GROUND_HEIGHT   = 80;  // px
const BIRD_RADIUS     = 16;  // px (used for hitbox inset)
const HITBOX_INSET    = 4;   // px inset on each side
const LS_HIGH_SCORE   = 'fbg_highScore';
const LS_MUTED        = 'fbg_muted';

// Difficulty thresholds: [scoreThreshold, pipeSpeed, gapSize]
const DIFFICULTY_LEVELS = [
  [0,  200, 160],
  [5,  230, 150],
  [10, 260, 140],
  [20, 300, 125],
  [35, 340, 110],
];
```

### Game State Object

A single mutable `state` object holds all runtime data. Resetting the game means re-initialising this object.

```js
// Conceptual shape (not a class — plain object)
state = {
  gameState: 'START',   // 'START' | 'PLAYING' | 'PAUSED' | 'GAME_OVER'
  bird: {
    x: Number,          // fixed horizontal position
    y: Number,          // vertical position (px from top)
    vy: Number,         // vertical velocity (px/s)
    angle: Number,      // rotation in radians
  },
  pipes: [              // array of active Pipe_Pair objects
    {
      x: Number,        // left edge of pipe column
      gapTop: Number,   // y of top of gap
      gapSize: Number,  // height of gap (px)
      scored: Boolean,  // whether this pipe has already awarded a point
    }
  ],
  score: Number,
  highScore: Number,
  pipeSpeed: Number,    // current px/s
  gapSize: Number,      // current gap height for new pipes
  distanceSinceLastPipe: Number,
  muted: Boolean,
  difficultyFlashTimer: Number,  // seconds remaining for flash indicator
  lastTimestamp: Number,         // for delta-time calculation
  rafId: Number,                 // requestAnimationFrame handle
}
```

### Audio Module

Uses the Web Audio API to synthesise simple sounds without external files, keeping the single-file constraint.

```js
// Functions
initAudio()                  // creates AudioContext on first user gesture
playJumpSound()              // short rising tone
playScoreSound()             // short ding
playHitSound()               // short noise burst
playDifficultySound()        // ascending arpeggio
```

Sound is suppressed when `state.muted === true`. The `AudioContext` is created lazily on the first user interaction to comply with browser autoplay policies.

### Input Module

```js
// Wired once at bootstrap
document.addEventListener('keydown', handleKeyDown)
canvas.addEventListener('touchstart', handleTouch, { passive: false })
canvas.addEventListener('click', handleClick)
pauseBtn.addEventListener('click', handlePauseButton)
muteBtn.addEventListener('click', handleMuteButton)
window.addEventListener('resize', handleResize)
window.addEventListener('orientationchange', handleResize)
```

`handleKeyDown` dispatches on `event.code`:
- `Space` → jump / start / resume / restart depending on `state.gameState`
- `Escape` → toggle pause

`handleTouch` calls `event.preventDefault()` to block scroll/zoom, then delegates to the same action as `Space`.

### Physics Module

```js
updateBird(dt)     // apply gravity, clamp to ceiling, update angle
updatePipes(dt)    // move pipes left, spawn new ones, cull off-screen
checkCollisions()  // returns true if bird hit pipe or ground
updateScore()      // check each pipe for pass-through, increment score
applyDifficulty()  // check thresholds, update pipeSpeed/gapSize, trigger flash
```

Bird angle is computed as a smooth clamp:

```
angle = clamp(vy / 400, -0.5, 1.2)  // radians; negative = nose up
```

Hitbox for the bird is a rectangle inset by `HITBOX_INSET` on all sides from the visible sprite bounding box. Pipe hitboxes are inset by `HITBOX_INSET` on the sides facing the gap.

### Renderer Module

```js
drawBackground()
drawGround()
drawPipes()
drawBird()
drawScore()
drawStartScreen()
drawPauseOverlay()
drawGameOverScreen()
drawDifficultyFlash()
drawMuteButton()
drawPauseButton()
render()           // orchestrates all draw calls based on gameState
```

The canvas uses a fixed logical resolution (`480×640`) scaled to fit the viewport via CSS `object-fit: contain` on the canvas element, or via a CSS transform on a wrapper div. This keeps all coordinate math simple and device-independent.

### GameControl Module

```js
startGame()        // START → PLAYING
pauseGame()        // PLAYING → PAUSED, cancel RAF
resumeGame()       // PAUSED → PLAYING, restart RAF
gameOver()         // PLAYING → GAME_OVER, cancel RAF, update high score
resetGame()        // GAME_OVER → START, re-initialise state
```

---

## Data Models

### Pipe_Pair

```
{
  x:        number   // left edge x-coordinate
  gapTop:   number   // y-coordinate of the top of the gap
  gapSize:  number   // height of the gap in pixels
  scored:   boolean  // true once the bird has passed this pipe
}
```

Derived values (not stored):
- Upper pipe rect: `{ x, y: 0, w: PIPE_WIDTH, h: gapTop }`
- Lower pipe rect: `{ x, y: gapTop + gapSize, w: PIPE_WIDTH, h: CANVAS_HEIGHT - GROUND_HEIGHT - (gapTop + gapSize) }`

### Bird

```
{
  x:      number   // fixed at ~25% of canvas width
  y:      number   // vertical centre position
  vy:     number   // vertical velocity (px/s, positive = downward)
  angle:  number   // rotation in radians
}
```

### localStorage Schema

| Key | Type | Description |
|-----|------|-------------|
| `fbg_highScore` | string (integer) | All-time high score |
| `fbg_muted` | string (`"true"` / `"false"`) | Sound preference |

Both reads and writes are wrapped in `try/catch` to handle unavailable storage gracefully.

### Difficulty Level

```
{
  scoreThreshold: number   // score at which this level activates
  pipeSpeed:      number   // pipe movement speed in px/s
  gapSize:        number   // gap height in px for new pipes
}
```

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Canvas aspect ratio is preserved on resize

*For any* viewport width and height passed to the resize handler, the resulting canvas CSS dimensions should maintain the original aspect ratio (`CANVAS_WIDTH / CANVAS_HEIGHT`) and neither dimension should exceed the corresponding viewport dimension.

**Validates: Requirements 2.2, 15.1, 15.5**

---

### Property 2: Start input transitions state to PLAYING

*For any* game in the `START` state, triggering the primary action (spacebar / tap) should transition `state.gameState` to `'PLAYING'` and start the game loop.

**Validates: Requirements 3.3**

---

### Property 3: Physics updates scale linearly with delta-time

*For any* bird state and any positive delta-time `dt`, applying `updateBird(dt/2)` twice should produce the same bird position and velocity as applying `updateBird(dt)` once (within floating-point tolerance). This validates both gravity application (Req 4.1) and delta-time consistency (Req 9.2).

**Validates: Requirements 4.1, 9.2**

---

### Property 4: Jump overrides current velocity

*For any* bird vertical velocity `vy` (positive or negative), after a jump action the bird's `vy` should equal `JUMP_VELOCITY` regardless of its prior value.

**Validates: Requirements 4.2**

---

### Property 5: Bird angle is monotonically related to velocity

*For any* two vertical velocities `vy1 < vy2`, the computed bird angle for `vy1` should be less than or equal to the computed angle for `vy2` (more downward velocity → more nose-down rotation).

**Validates: Requirements 4.3**

---

### Property 6: Pipe gap is always within canvas bounds

*For any* newly spawned pipe, `gapTop` should be >= a minimum top margin and `gapTop + gapSize` should be <= `CANVAS_HEIGHT - GROUND_HEIGHT`, ensuring the gap is always reachable and fully visible.

**Validates: Requirements 5.2**

---

### Property 7: Pipes move left by exactly pipeSpeed × dt

*For any* active pipe with position `x` and any positive `dt`, after `updatePipes(dt)` the pipe's new position should equal `x - pipeSpeed * dt` (within floating-point tolerance).

**Validates: Requirements 5.3**

---

### Property 8: Off-screen pipes are removed from the active set

*For any* game state after `updatePipes(dt)`, no pipe in `state.pipes` should have `x + PIPE_WIDTH < 0` — pipes that have fully left the canvas are culled.

**Validates: Requirements 5.4**

---

### Property 9: Overlapping hitboxes trigger collision

*For any* bird position and pipe position where the inset bird hitbox rectangle overlaps the inset pipe hitbox rectangle, `checkCollisions()` should return `true`.

**Validates: Requirements 6.1**

---

### Property 10: Score increments by exactly one per pipe, at most once

*For any* pipe that the bird passes through, the score should increase by exactly 1, and subsequent passes of the same pipe (e.g. if the bird somehow moved back) should not increment the score again (`scored` flag is idempotent).

**Validates: Requirements 7.1, 7.3**

---

### Property 11: Reset produces a clean initial state

*For any* `GAME_OVER` state (regardless of score, pipe positions, or difficulty level reached), calling `resetGame()` should produce a state where `gameState === 'START'`, `score === 0`, `pipeSpeed === PIPE_SPEED_INIT`, `gapSize === GAP_SIZE_INIT`, `pipes` is empty, and the bird is at its starting position.

**Validates: Requirements 8.3, 11.4**

---

### Property 12: Difficulty thresholds set correct speed and gap

*For any* score value, `applyDifficulty()` should set `pipeSpeed` and `gapSize` to the values defined in `DIFFICULTY_LEVELS` for the highest threshold that the score meets or exceeds, and `gapSize` should never fall below `GAP_SIZE_MIN`.

**Validates: Requirements 11.1, 11.2**

---

### Property 13: High score is the maximum of all session scores

*For any* sequence of game sessions with scores `s1, s2, ..., sN`, the value stored in `localStorage` under `fbg_highScore` after each session should equal `max(s1, ..., si)` for session `i`.

**Validates: Requirements 12.1, 12.2, 12.3**

---

### Property 14: Pause freezes all game state

*For any* `PAUSED` game state, calling `updateBird(dt)`, `updatePipes(dt)`, or `updateScore()` should produce no change to `state.bird`, `state.pipes`, or `state.score`.

**Validates: Requirements 13.3**

---

### Property 15: Pause then resume is a state round-trip

*For any* `PLAYING` game state `S`, pausing and then immediately resuming should restore all physics state (bird position, velocity, pipe positions, score) to the values they had at the moment of pausing.

**Validates: Requirements 13.4**

---

### Property 16: Mute toggle is an involution

*For any* muted state `m`, toggling twice should return to `m` (i.e. `toggle(toggle(m)) === m`).

**Validates: Requirements 14.2**

---

### Property 17: Sound functions are no-ops when muted

*For any* call to `playJumpSound()`, `playScoreSound()`, `playHitSound()`, or `playDifficultySound()` while `state.muted === true`, no `AudioContext` nodes should be started or connected.

**Validates: Requirements 14.3**

---

### Property 18: Mute preference persists to localStorage

*For any* muted state value, after the toggle handler runs, `localStorage.getItem('fbg_muted')` should equal the string representation of the new muted state.

**Validates: Requirements 14.4**

---

## Error Handling

### localStorage Unavailability

Both high score and mute preference reads/writes are wrapped in `try/catch`. If `localStorage` throws (private browsing mode, storage quota exceeded, security policy), the game silently falls back to in-memory defaults:
- High score defaults to `0`
- Mute preference defaults to `false` (unmuted)

No error is surfaced to the player.

```js
function loadHighScore() {
  try { return parseInt(localStorage.getItem(LS_HIGH_SCORE)) || 0; }
  catch { return 0; }
}

function saveHighScore(score) {
  try { localStorage.setItem(LS_HIGH_SCORE, String(score)); }
  catch { /* silently ignore */ }
}
```

### AudioContext Restrictions

The `AudioContext` is created lazily on the first user gesture to comply with browser autoplay policies. If `AudioContext` is unavailable (very old browser), sound functions are no-ops. All audio calls are wrapped in `try/catch` to prevent audio errors from crashing the game loop.

### Ceiling Boundary Clamp

If the bird's `y` would go negative (above the canvas top), it is clamped to `0` and `vy` is set to `0`. This prevents the bird from escaping the canvas upward.

### Pipe Spawn Bounds

Gap position is clamped during spawn:
```js
const minGapTop = 40;  // minimum margin from top
const maxGapTop = CANVAS_HEIGHT - GROUND_HEIGHT - gapSize - 40;
gapTop = Math.random() * (maxGapTop - minGapTop) + minGapTop;
```
This ensures the gap is always reachable regardless of `gapSize`.

### requestAnimationFrame Cancellation

`cancelAnimationFrame(state.rafId)` is called before any state transition that stops the loop (`gameOver`, `pauseGame`). The RAF callback checks `state.gameState` at the top and returns early if not `PLAYING`, providing a safety net against double-scheduling.

---

## Testing Strategy

### Dual Testing Approach

Both unit tests and property-based tests are required. They are complementary:
- Unit tests catch concrete bugs at specific inputs and verify integration points
- Property-based tests verify universal correctness across the full input space

### Property-Based Testing

**Library**: [fast-check](https://github.com/dubzzz/fast-check) (JavaScript, works in Node.js with no browser required for logic tests)

Each correctness property defined above maps to exactly one property-based test. Tests run a minimum of **100 iterations** each.

Tag format in test comments:
```
// Feature: flappy-bird-game, Property N: <property text>
```

Example:
```js
// Feature: flappy-bird-game, Property 3: Physics updates scale linearly with delta-time
fc.assert(fc.property(
  fc.record({ y: fc.float(), vy: fc.float() }),
  fc.float({ min: 0.001, max: 0.1 }),
  (bird, dt) => {
    const s1 = applyPhysics(applyPhysics(bird, dt / 2), dt / 2);
    const s2 = applyPhysics(bird, dt);
    return Math.abs(s1.y - s2.y) < 0.001 && Math.abs(s1.vy - s2.vy) < 0.001;
  }
), { numRuns: 100 });
```

Properties to implement as property-based tests:
- Property 1: Canvas resize aspect ratio
- Property 2: START → PLAYING transition
- Property 3: Physics delta-time linearity
- Property 4: Jump overrides velocity
- Property 5: Bird angle monotonicity
- Property 6: Pipe gap within canvas bounds
- Property 7: Pipe movement by pipeSpeed × dt
- Property 8: Off-screen pipe culling
- Property 9: Overlapping hitboxes trigger collision
- Property 10: Score increments once per pipe
- Property 11: Reset produces clean initial state
- Property 12: Difficulty thresholds correctness
- Property 13: High score is running maximum
- Property 14: Pause freezes state
- Property 15: Pause/resume round-trip
- Property 16: Mute toggle involution
- Property 17: Sound no-ops when muted
- Property 18: Mute preference persists

### Unit Tests

Unit tests focus on specific examples, edge cases, and integration points that property tests don't cover well:

- Initial render shows Start_Screen (Req 3.1, 3.2)
- Score is displayed during gameplay (Req 7.2)
- Game Over screen shows current score and high score (Req 8.1, 8.2, 12.4)
- RAF is cancelled on game over (Req 9.3)
- Difficulty flash timer is set on threshold crossing (Req 11.3)
- Mute toggle is visible in all game states (Req 14.1)
- Touch targets are >= 44px (Req 15.3)
- Canvas has `touch-action: none` (Req 2.3)
- Hitbox is inset from sprite bounds (Req 6.3)
- Ceiling clamp edge case (Req 4.4)
- Ground collision edge case (Req 6.2)
- localStorage unavailable — high score graceful fallback (Req 12.5)
- localStorage unavailable — mute graceful fallback (Req 14.5)
- Pause cleared on game over / reset (Req 13.5)

### Test Organisation

Since the game is a single HTML file, pure logic functions (physics, collision, scoring, difficulty, localStorage wrappers) should be extractable as ES modules or testable via a thin test harness that imports the logic without a DOM. Rendering functions require a canvas mock (e.g. `jest-canvas-mock`) or are covered by manual/visual testing only.

