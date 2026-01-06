# Implementation Plan: Venezuela Runner Game

## Overview

Implement a single-file Vue 3 infinite runner game using Three.js. The implementation follows an incremental approach: scene setup → player → input → obstacles → collision → game over UI.

## Tasks

- [x] 1. Set up Three.js scene and renderer
  - Install Three.js dependency
  - Create basic scene, camera, and WebGL renderer in App.vue
  - Add ambient and directional lighting
  - Implement window resize handler
  - Attach renderer to DOM via template ref
  - _Requirements: 1.1, 1.2, 1.3, 1.4_

- [x] 2. Create road and player
  - [x] 2.1 Create road mesh
    - Add gray plane geometry for the road surface
    - Position road beneath player, extending forward
    - _Requirements: 8.1_
  - [x] 2.2 Create player mesh
    - Add red cylinder geometry for the player
    - Position at center of road, slightly above surface
    - _Requirements: 2.1, 2.2, 2.3_

- [x] 3. Implement player movement
  - [x] 3.1 Add keyboard event listeners
    - Track A/D key state in reactive object
    - Add listeners on mount, remove on unmount
    - _Requirements: 3.1, 3.2_
  - [x] 3.2 Update player position in game loop
    - Move left/right based on key state
    - Clamp position to road boundaries
    - _Requirements: 3.3, 3.4_
  - [x] 3.3 Write property test for player movement bounds
    - **Property 1: Player Movement and Boundary Constraint**
    - **Validates: Requirements 3.1, 3.2, 3.3, 3.4**

- [x] 4. Implement obstacle system
  - [x] 4.1 Create obstacle spawning
    - Define crate geometry and brown material
    - Spawn at random X within road, far ahead on Z
    - Spawn at timed intervals
    - _Requirements: 4.1, 4.2, 4.3, 4.4_
  - [x] 4.2 Implement obstacle movement
    - Move obstacles toward player each frame
    - _Requirements: 5.1_
  - [x] 4.3 Implement obstacle cleanup
    - Remove obstacles that pass behind player
    - Remove from both array and scene
    - _Requirements: 5.2, 5.3_
  - [x] 4.4 Write property test for obstacle spawn validity
    - **Property 3: Obstacle Spawn Validity**
    - **Validates: Requirements 4.2, 4.3**
  - [x] 4.5 Write property test for obstacle cleanup
    - **Property 5: Obstacle Cleanup**
    - **Validates: Requirements 5.2**

- [x] 5. Implement collision detection
  - [x] 5.1 Create collision check function
    - Use Three.js Box3 for bounding box intersection
    - Check player against all obstacles each frame
    - _Requirements: 6.1, 6.2, 6.3_
  - [x] 5.2 Trigger game over on collision
    - Set gameOver ref to true
    - Stop game loop
    - _Requirements: 7.1, 7.2_
  - [x] 5.3 Write property test for collision detection
    - **Property 6: Collision Detection Accuracy**
    - **Validates: Requirements 6.2**

- [x] 6. Implement game over UI
  - [x] 6.1 Create CAPTURED overlay
    - Add overlay div in template, conditionally shown
    - Style with centered text, semi-transparent background
    - _Requirements: 7.3_
  - [x] 6.2 Disable controls when game over
    - Skip input processing when gameOver is true
    - _Requirements: 7.4_
  - [x] 6.3 Write property test for game over state freeze
    - **Property 8: Game Over State Freeze**
    - **Validates: Requirements 7.2, 7.4**

- [x] 7. Final checkpoint
  - Ensure all tests pass
  - Verify game plays correctly end-to-end
  - Ask the user if questions arise

## Notes

- All tasks including property-based tests are required
- All code goes in `app/src/App.vue` using `<script setup>` syntax
- Three.js is used directly (not TresJS) for imperative game loop control
- Property tests use fast-check library for TypeScript
