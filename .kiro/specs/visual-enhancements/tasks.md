# Implementation Plan: Visual Enhancements

## Overview

Transform the Venezuela Runner Game's visuals by replacing geometric shapes with animated sprite characters and adding atmospheric backgrounds. Implementation follows an incremental approach: asset loading → player sprite → obstacle sprites → background → animation system integration.

## Tasks

- [x] 1. Set up asset loading system with fallback support
  - [x] 1.1 Create asset loader and visual configuration
    - Add VISUAL_CONFIG constants for sprite sheets and backgrounds
    - Create GameAssetLoader class with texture loading and error handling
    - Implement fallback flag to use geometric shapes when assets fail
    - _Requirements: 4.4, 6.1, 6.2_

- [x] 2. Implement player character sprite
  - [x] 2.1 Create PlayerSprite class replacing cylinder mesh
    - Create CharacterAnimator class for frame cycling
    - Create PlayerSprite class with Three.js Sprite
    - Replace cylinder creation with sprite creation in initScene
    - Maintain collision bounds matching original cylinder dimensions
    - _Requirements: 1.1, 1.2, 1.3, 5.1_
  
  - [x] 2.2 Write property test for player animation frame cycling
    - **Property 1: Player Animation Frame Cycling**
    - **Validates: Requirements 1.2, 5.1**
  
  - [x] 2.3 Write property test for collision bounds consistency
    - **Property 2: Collision Bounds Consistency**
    - **Validates: Requirements 1.3, 2.3, 6.3**

- [x] 3. Implement obstacle character sprites
  - [x] 3.1 Create ObstacleSprite class replacing crate mesh
    - Create ObstacleSprite class with Three.js Sprite
    - Update spawnObstacle to create sprite obstacles
    - Ensure obstacles face toward player (positive Z)
    - Maintain collision bounds matching original crate dimensions
    - _Requirements: 2.1, 2.2, 2.3_
  
  - [x] 3.2 Write property test for obstacle orientation and animation
    - **Property 3: Obstacle Orientation and Animation**
    - **Validates: Requirements 2.2, 5.2**

- [x] 4. Implement background system
  - [x] 4.1 Create AtmosphericBackground class
    - Create background plane meshes behind game scene
    - Position backgrounds to not interfere with gameplay
    - Implement responsive scaling for different viewport sizes
    - _Requirements: 3.1, 3.2, 3.3, 3.4_
  
  - [x] 4.2 Write property test for background responsive scaling
    - **Property 4: Background Responsive Scaling**
    - **Validates: Requirements 3.4**

- [x] 5. Integrate animation system with game loop
  - [x] 5.1 Update game loop to animate all sprites
    - Call player sprite update with deltaTime
    - Call obstacle sprite updates with deltaTime and movement speed
    - Sync animation speed with difficulty-based movement speed
    - _Requirements: 4.3, 5.3, 6.2_
  
  - [x] 5.2 Write property test for animation timing consistency
    - **Property 5: Animation Timing Consistency**
    - **Validates: Requirements 4.3**
  
  - [x] 5.3 Write property test for animation speed synchronization
    - **Property 6: Animation Speed Synchronization**
    - **Validates: Requirements 5.3**

- [x] 6. Create placeholder sprite assets
  - [x] 6.1 Create simple sprite sheet images for player and obstacles
    - Create player running sprite sheet (8 frames)
    - Create obstacle/chaser running sprite sheet (8 frames)
    - Create background image(s) for atmosphere
    - Place assets in app/public/assets directory
    - _Requirements: 1.1, 2.1, 3.1_

- [x] 7. Final checkpoint and integration testing
  - Ensure all tests pass
  - Verify sprites display correctly in game
  - Test fallback behavior when assets are missing
  - Verify collision detection works with sprite characters
  - Ask the user if questions arise

## Notes

- All tasks including property-based tests are required for comprehensive validation
- All code integrates with existing `app/src/App.vue` using `<script setup>` syntax
- Sprites use Three.js Sprite class for billboard rendering (always faces camera)
- Collision bounds match original geometric shapes for consistent gameplay
- Property tests use fast-check library for TypeScript
- Use 'pnpm' for package management
