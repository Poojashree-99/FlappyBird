# Implementation Plan: Flappy Bird Game

## Overview

Build a complete single-file Flappy Bird clone (`flappy-bird.html`) with all HTML, CSS, and JavaScript inline. Implementation proceeds module by module, each building on the last, wired together in the final bootstrap step.

## Tasks

- [x] 1. HTML structure and CSS
  - Create `flappy-bird.html` with a `<canvas>` element, pause button, and mute button as overlay controls
  - Write inline `<style>` for full-viewport layout, canvas centering, and `touch-action: none` on the canvas
  - Ensure all UI controls (pause, mute) are sized to at least 44×44 CSS pixels for touch targets
  - _Requirements: 1.1, 1.2, 2.1, 2.3, 15.3, 15.4_

- [x] 2. Constants and state initialisation
  - [x] 2.1 Declare all constants at the top of the `<script>` block
    - Include `CANVAS_WIDTH`, `CANVAS_HEIGHT`, `GRAVITY`, `JUMP_VELOCITY`, `PIPE_WIDTH`, `PIPE_SPEED_INIT`, `GAP_SIZE_INIT`, `GAP_SIZE_MIN`, `PIPE_INTERVAL`, `GROUND_HEIGHT`, `BIRD_RADIUS`, `HITBOX_INSET`, `LS_HIGH_SCORE`, `LS_MUTED`, and `DIFFICULTY_LEVELS`
    - _Requirements: 4.1, 5.3, 11.1, 11.2_
  - [x] 2.2 Implement `initState()` that returns a fresh state object
    - Fields: `gameState`, `bird` (x, y, vy, angle), `pipes`, `score`, `highScore`, `pipeSpeed`, `gapSize`, `distanceSinceLastPipe`, `muted`, `difficultyFlashTimer`, `lastTimestamp`, `rafId`
    - _Requirements: 8.3, 11.4_

- [x] 3. localStorage integration
  - [x] 3.1 Implement `loadHighScore()` and `saveHighScore(score)` wrapped in `try/catch`
    - Default to `0` when unavailable
    - _Requirements: 12.1, 12.5_
  - [x] 3.2 Implement `loadMuted()` and `saveMuted(muted)` wrapped in `try/catch`
    - Default to `false` when unavailable
    - _Requirements: 14.4, 14.5_

- [x] 4. Audio module
  - [x] 4.1 Implement `initAudio()` that lazily creates an `AudioContext` on first user gesture
    - _Requirements: 14.3_
  - [x] 4.2 Implement `playJumpSound()`, `playScoreSound()`, `playHitSound()`, and `playDifficultySound()` using the Web Audio API
    - Each function must be a no-op when `state.muted === true`
    - Wrap all audio calls in `try/catch` to prevent crashes
    - _Requirements: 14.2, 14.3_
  - [ ]* 4.3 Write property test for mute suppression (Property 17)
    - **Property 17: Sound functions are no-ops when muted**
    - **Validates: Requirements 14.3**

- [x] 5. Input handling
  - [x] 5.1 Implement `handleKeyDown(e)` dispatching on `Space` (jump/start/resume/restart) and `Escape` (toggle pause)
    - _Requirements: 3.3, 4.2, 8.3, 13.1_
  - [x] 5.2 Implement `handleTouch(e)` calling `e.preventDefault()` then delegating to the same action as `Space`
    - _Requirements: 15.2_
  - [x] 5.3 Implement `handleClick(e)` for canvas click events
    - _Requirements: 3.3, 8.3_
  - [x] 5.4 Implement `handleResize()` that scales the canvas CSS dimensions to fit the viewport while preserving the `CANVAS_WIDTH / CANVAS_HEIGHT` aspect ratio
    - _Requirements: 2.2, 15.1, 15.5_
  - [ ]* 5.5 Write property test for canvas resize (Property 1)
    - **Property 1: Canvas aspect ratio is preserved on resize**
    - **Validates: Requirements 2.2, 15.1, 15.5**

- [x] 6. Physics module
  - [x] 6.1 Implement `updateBird(dt)` applying gravity, clamping to ceiling (set `vy = 0` if `y <= 0`), and computing `angle = clamp(vy / 400, -0.5, 1.2)`
    - _Requirements: 4.1, 4.3, 4.4_
  - [ ]* 6.2 Write property test for physics delta-time linearity (Property 3)
    - **Property 3: Physics updates scale linearly with delta-time**
    - **Validates: Requirements 4.1, 9.2**
  - [ ]* 6.3 Write property test for jump velocity override (Property 4)
    - **Property 4: Jump overrides current velocity**
    - **Validates: Requirements 4.2**
  - [ ]* 6.4 Write property test for bird angle monotonicity (Property 5)
    - **Property 5: Bird angle is monotonically related to velocity**
    - **Validates: Requirements 4.3**
  - [x] 6.5 Implement `updatePipes(dt)` that moves all pipes left by `pipeSpeed * dt`, spawns a new pipe when `distanceSinceLastPipe >= PIPE_INTERVAL`, and removes pipes with `x + PIPE_WIDTH < 0`
    - Clamp `gapTop` between `minGapTop = 40` and `CANVAS_HEIGHT - GROUND_HEIGHT - gapSize - 40`
    - _Requirements: 5.1, 5.2, 5.3, 5.4_
  - [ ]* 6.6 Write property test for pipe gap bounds (Property 6)
    - **Property 6: Pipe gap is always within canvas bounds**
    - **Validates: Requirements 5.2**
  - [ ]* 6.7 Write property test for pipe movement (Property 7)
    - **Property 7: Pipes move left by exactly pipeSpeed × dt**
    - **Validates: Requirements 5.3**
  - [ ]* 6.8 Write property test for off-screen pipe culling (Property 8)
    - **Property 8: Off-screen pipes are removed from the active set**
    - **Validates: Requirements 5.4**
  - [x] 6.9 Implement `checkCollisions()` returning `true` if the inset bird hitbox overlaps any inset pipe hitbox or the bird reaches the ground
    - _Requirements: 6.1, 6.2, 6.3_
  - [ ]* 6.10 Write property test for hitbox collision (Property 9)
    - **Property 9: Overlapping hitboxes trigger collision**
    - **Validates: Requirements 6.1**
  - [x] 6.11 Implement `updateScore()` checking each pipe's right edge against the bird's horizontal center; increment `score` and set `pipe.scored = true` on first pass
    - _Requirements: 7.1, 7.3_
  - [ ]* 6.12 Write property test for score idempotency (Property 10)
    - **Property 10: Score increments by exactly one per pipe, at most once**
    - **Validates: Requirements 7.1, 7.3**
  - [x] 6.13 Implement `applyDifficulty()` that checks `DIFFICULTY_LEVELS` thresholds against `state.score`, updates `pipeSpeed` and `gapSize`, clamps `gapSize >= GAP_SIZE_MIN`, and sets `difficultyFlashTimer` on a threshold crossing
    - _Requirements: 11.1, 11.2, 11.3_
  - [ ]* 6.14 Write property test for difficulty thresholds (Property 12)
    - **Property 12: Difficulty thresholds set correct speed and gap**
    - **Validates: Requirements 11.1, 11.2**

- [x] 7. Checkpoint — core logic complete
  - Verify physics, collision, scoring, and difficulty logic are correct before building the renderer.
  - Ensure all tests pass, ask the user if questions arise.

- [x] 8. Renderer module
  - [x] 8.1 Implement `drawBackground()` and `drawGround()`
    - _Requirements: 2.1_
  - [x] 8.2 Implement `drawPipes()` rendering upper and lower pipe rectangles for each entry in `state.pipes`
    - _Requirements: 2.1, 5.1_
  - [x] 8.3 Implement `drawBird()` rendering the bird sprite with rotation based on `state.bird.angle`
    - _Requirements: 2.1, 4.3_
  - [x] 8.4 Implement `drawScore()` displaying the current score during gameplay in a non-obstructing position
    - _Requirements: 7.2_
  - [x] 8.5 Implement `drawStartScreen()` showing the game title and start instruction
    - _Requirements: 3.1, 3.2_
  - [x] 8.6 Implement `drawPauseOverlay()` showing "Paused" label and resume instruction
    - _Requirements: 13.1, 13.2_
  - [x] 8.7 Implement `drawGameOverScreen()` showing current score, high score, "New High Score" indicator when applicable, and restart instruction
    - _Requirements: 8.1, 8.2, 12.3, 12.4_
  - [x] 8.8 Implement `drawDifficultyFlash()` rendering a brief visual indicator when `difficultyFlashTimer > 0`
    - _Requirements: 11.3_
  - [x] 8.9 Implement `drawMuteButton()` and `drawPauseButton()` visible in all game states
    - _Requirements: 14.1_
  - [x] 8.10 Implement `render()` orchestrating all draw calls based on `state.gameState`
    - _Requirements: 2.1_

- [x] 9. GameControl module
  - [x] 9.1 Implement `startGame()` transitioning `START → PLAYING` and starting the RAF loop
    - _Requirements: 3.3_
  - [x] 9.2 Implement `pauseGame()` transitioning `PLAYING → PAUSED` and cancelling the RAF
    - _Requirements: 13.1, 13.3, 9.3_
  - [x] 9.3 Implement `resumeGame()` transitioning `PAUSED → PLAYING` and restarting the RAF
    - _Requirements: 13.4_
  - [x] 9.4 Implement `gameOver()` transitioning `PLAYING → GAME_OVER`, cancelling the RAF, comparing and saving the high score
    - _Requirements: 6.1, 6.2, 9.3, 12.1, 12.2, 12.3_
  - [x] 9.5 Implement `resetGame()` transitioning `GAME_OVER → START` and re-initialising all state to initial values
    - _Requirements: 8.3, 11.4, 13.5_
  - [ ]* 9.6 Write property test for START → PLAYING transition (Property 2)
    - **Property 2: Start input transitions state to PLAYING**
    - **Validates: Requirements 3.3**
  - [ ]* 9.7 Write property test for reset producing clean state (Property 11)
    - **Property 11: Reset produces a clean initial state**
    - **Validates: Requirements 8.3, 11.4**
  - [ ]* 9.8 Write property test for pause freezing state (Property 14)
    - **Property 14: Pause freezes all game state**
    - **Validates: Requirements 13.3**
  - [ ]* 9.9 Write property test for pause/resume round-trip (Property 15)
    - **Property 15: Pause then resume is a state round-trip**
    - **Validates: Requirements 13.4**
  - [ ]* 9.10 Write property test for high score persistence (Property 13)
    - **Property 13: High score is the maximum of all session scores**
    - **Validates: Requirements 12.1, 12.2, 12.3**
  - [ ]* 9.11 Write property test for mute toggle involution (Property 16)
    - **Property 16: Mute toggle is an involution**
    - **Validates: Requirements 14.2**
  - [ ]* 9.12 Write property test for mute preference persistence (Property 18)
    - **Property 18: Mute preference persists to localStorage**
    - **Validates: Requirements 14.4**

- [x] 10. Bootstrap — wire everything together
  - [x] 10.1 Implement the main game loop function using `requestAnimationFrame`, computing delta-time, calling `updateBird`, `updatePipes`, `checkCollisions`, `updateScore`, `applyDifficulty`, and `render` in sequence
    - _Requirements: 9.1, 9.2_
  - [x] 10.2 Wire all event listeners: `keydown`, `touchstart`, `click` on canvas, pause button click, mute button click, `resize`, and `orientationchange`
    - _Requirements: 4.2, 13.1, 14.2, 15.2, 15.5_
  - [x] 10.3 Load persisted `highScore` and `muted` from `localStorage` into initial state, then call `render()` to show the start screen
    - _Requirements: 3.1, 12.1, 14.4_

- [x] 11. Final checkpoint — full game playable
  - Open `flappy-bird.html` in a browser and verify start screen, gameplay, pause, game over, high score, mute, and responsive scaling all work end-to-end.
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP
- Each task references specific requirements for traceability
- Property tests use [fast-check](https://github.com/dubzzz/fast-check) and target pure logic functions extracted from the HTML file
- Checkpoints ensure incremental validation before moving to the next module
