# Requirements Document

## Introduction

An infinite runner game built with Vue 3 and Three.js, themed as a parody of recent Venezuela news. The player controls a character (red cylinder) running endlessly on a road while dodging obstacles (wooden crates). The game features simple collision detection and keyboard controls.

## Glossary

- **Game_Scene**: The Three.js scene containing all 3D objects and rendering logic
- **Player**: The controllable red cylinder character that moves left/right to dodge obstacles
- **Obstacle**: Wooden crates that spawn randomly and move toward the player
- **Road**: The endless ground surface the player runs on
- **Collision_System**: Simple distance-based collision detection between player and obstacles
- **Game_State**: The current state of the game (running, captured/game over)

## Requirements

### Requirement 1: Scene Initialization

**User Story:** As a player, I want the game to load a 3D scene when I open the app, so that I can see the game environment.

#### Acceptance Criteria

1. WHEN the Vue component mounts, THE Game_Scene SHALL initialize a Three.js scene with a perspective camera
2. WHEN the scene initializes, THE Game_Scene SHALL create a WebGL renderer attached to the DOM
3. WHEN the scene initializes, THE Game_Scene SHALL add ambient and directional lighting for visibility
4. WHEN the browser window resizes, THE Game_Scene SHALL update the camera aspect ratio and renderer size

### Requirement 2: Player Character

**User Story:** As a player, I want to see my character on screen, so that I know my position in the game.

#### Acceptance Criteria

1. WHEN the game starts, THE Player SHALL appear as a red cylinder mesh at the center-bottom of the road
2. WHILE the game is running, THE Player SHALL remain at a fixed forward position while the world moves toward them
3. THE Player SHALL have visible dimensions that make collision detection intuitive

### Requirement 3: Player Movement

**User Story:** As a player, I want to move left and right using keyboard controls, so that I can dodge obstacles.

#### Acceptance Criteria

1. WHEN the 'A' key is pressed, THE Player SHALL move left on the road
2. WHEN the 'D' key is pressed, THE Player SHALL move right on the road
3. WHILE moving, THE Player SHALL stay within the road boundaries (cannot move off the road)
4. WHEN no movement key is pressed, THE Player SHALL maintain current horizontal position

### Requirement 4: Obstacle Spawning

**User Story:** As a player, I want obstacles to appear ahead of me, so that I have something to dodge.

#### Acceptance Criteria

1. WHILE the game is running, THE Game_Scene SHALL spawn wooden crate obstacles at random intervals
2. WHEN an obstacle spawns, THE Obstacle SHALL appear at a random horizontal position within the road width
3. WHEN an obstacle spawns, THE Obstacle SHALL appear far ahead of the player (out of immediate view)
4. THE Obstacle SHALL be rendered as a brown/wooden colored box mesh

### Requirement 5: Obstacle Movement

**User Story:** As a player, I want obstacles to move toward me, so that the game feels like I'm running forward.

#### Acceptance Criteria

1. WHILE the game is running, THE Obstacle SHALL move toward the player at a constant speed
2. WHEN an obstacle passes behind the player, THE Game_Scene SHALL remove it from the scene to free memory
3. WHILE the game is running, THE Game_Scene SHALL maintain multiple obstacles on screen simultaneously

### Requirement 6: Collision Detection

**User Story:** As a player, I want the game to detect when I hit an obstacle, so that the game has consequences.

#### Acceptance Criteria

1. WHILE the game is running, THE Collision_System SHALL check distance between Player and each Obstacle every frame
2. WHEN the distance between Player and an Obstacle is below a threshold, THE Collision_System SHALL trigger a collision event
3. THE Collision_System SHALL use simple 3D distance or bounding box checks (no physics engine required)

### Requirement 7: Game Over State

**User Story:** As a player, I want to see a game over screen when I'm captured, so that I know the game has ended.

#### Acceptance Criteria

1. WHEN a collision is detected, THE Game_State SHALL change to "captured"
2. WHEN the game state is "captured", THE Game_Scene SHALL stop the game loop (no more updates)
3. WHEN the game state is "captured", THE Game_Scene SHALL display a "CAPTURED" overlay on screen
4. WHILE the game state is "captured", THE Player movement controls SHALL be disabled

### Requirement 8: Endless Road Visual

**User Story:** As a player, I want to see an endless road, so that the game feels like continuous running.

#### Acceptance Criteria

1. WHEN the game starts, THE Game_Scene SHALL display a road surface beneath the player
2. WHILE the game is running, THE Road SHALL create the illusion of forward movement (scrolling texture or repeating segments)

### Requirement 9: Single File Implementation

**User Story:** As a developer, I want all game logic in a single Vue file, so that it's easy to edit and understand.

#### Acceptance Criteria

1. THE Game_Scene SHALL be implemented entirely within App.vue using `<script setup>` syntax
2. THE implementation SHALL use basic Three.js (not TresJS) for direct imperative control over the render loop
3. THE implementation SHALL keep all game logic, rendering, and state management in one file
4. THE implementation SHALL be compatible with Vue 3 Composition API and Pinia (though Pinia is optional for core game state)
