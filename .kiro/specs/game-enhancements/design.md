# Design Document: Game Enhancements

## Overview

Enhanced gameplay features for the Venezuela Runner Game including a comprehensive scoring system, progressive difficulty scaling, restart functionality, and persistent high score storage. The design focuses on smooth progression curves and engaging feedback loops to maximize player retention and replayability.

## Architecture

```mermaid
graph TD
    subgraph "Enhanced Game System"
        A[Game State Manager] --> B[Score System]
        A --> C[Difficulty Manager]
        A --> D[High Score Storage]
        A --> E[Restart System]
        
        B --> F[Distance Tracker]
        B --> G[Obstacle Counter]
        B --> H[Score Calculator]
        
        C --> I[Speed Scaler]
        C --> J[Spawn Rate Controller]
        C --> K[Progression Timer]
        
        D --> L[localStorage Interface]
        D --> M[Score Comparator]
        
        E --> N[State Reset]
        E --> O[Scene Cleanup]
        
        P[Enhanced UI] --> Q[Score Display]
        P --> R[High Score Display]
        P --> S[Restart Button]
        P --> T[Distance Display]
    end
```

## Components and Interfaces

### Score System

```typescript
interface ScoreSystem {
  currentScore: number
  distancePoints: number
  obstacleBonus: number
  obstaclesPassed: number
  
  updateDistance(deltaTime: number): void
  addObstacleBonus(): void
  calculateTotalScore(): number
  reset(): void
}

class ScoreManager implements ScoreSystem {
  private readonly DISTANCE_MULTIPLIER = 1.0  // 1 point per unit
  private readonly OBSTACLE_BONUS = 10         // 10 points per obstacle
  
  updateDistance(deltaTime: number) {
    // Convert game time to distance based on current speed
    const distanceTraveled = this.gameSpeed * deltaTime
    this.distancePoints += distanceTraveled * this.DISTANCE_MULTIPLIER
    this.currentScore = this.calculateTotalScore()
  }
  
  addObstacleBonus() {
    this.obstaclesPassed++
    this.obstacleBonus += this.OBSTACLE_BONUS
    this.currentScore = this.calculateTotalScore()
  }
}
```

### Difficulty Manager

Based on research from [GameDev StackExchange](https://gamedev.stackexchange.com/questions/80553/mathematics-of-difficulty-acceleration-in-endless-runners), the difficulty progression uses exponential scaling with a cap to maintain playability.

```typescript
interface DifficultyConfig {
  initialSpeed: number      // 0.3 (starting obstacle speed)
  maxSpeed: number         // 1.2 (maximum obstacle speed)
  initialSpawnRate: number // 60 frames between spawns
  minSpawnRate: number     // 20 frames between spawns
  scalingConstant: number  // 0.995 (must be between 0 and 1)
  progressionTime: number  // Time in seconds for full progression
}

class DifficultyManager {
  private config: DifficultyConfig
  private gameTime: number = 0
  
  updateDifficulty(deltaTime: number) {
    this.gameTime += deltaTime
    
    // Exponential scaling: difficulty = 1 - C^t
    const progressionFactor = 1 - Math.pow(this.config.scalingConstant, this.gameTime)
    
    // Scale obstacle speed
    const speedRange = this.config.maxSpeed - this.config.initialSpeed
    this.currentObstacleSpeed = this.config.initialSpeed + (speedRange * progressionFactor)
    
    // Scale spawn rate (lower = more frequent)
    const spawnRange = this.config.initialSpawnRate - this.config.minSpawnRate
    this.currentSpawnRate = this.config.initialSpawnRate - (spawnRange * progressionFactor)
  }
}
```

### High Score Storage

```typescript
interface HighScoreStorage {
  loadHighScore(): number
  saveHighScore(score: number): boolean
  isNewRecord(score: number): boolean
}

class LocalStorageHighScore implements HighScoreStorage {
  private readonly STORAGE_KEY = 'venezuela-runner-high-score'
  
  loadHighScore(): number {
    const stored = localStorage.getItem(this.STORAGE_KEY)
    return stored ? parseInt(stored, 10) : 0
  }
  
  saveHighScore(score: number): boolean {
    try {
      localStorage.setItem(this.STORAGE_KEY, score.toString())
      return true
    } catch (error) {
      console.warn('Failed to save high score:', error)
      return false
    }
  }
  
  isNewRecord(score: number): boolean {
    return score > this.loadHighScore()
  }
}
```

### Restart System

```typescript
interface RestartSystem {
  resetGameState(): void
  clearScene(): void
  resetPlayer(): void
  resetUI(): void
}

class GameRestarter implements RestartSystem {
  resetGameState() {
    // Reset all reactive refs to initial values
    gameOver.value = false
    scoreManager.reset()
    difficultyManager.reset()
    obstacleManager.clearAll()
  }
  
  clearScene() {
    // Remove all obstacles from Three.js scene
    obstacles.value.forEach(obstacle => {
      scene.remove(obstacle.mesh)
      obstacle.mesh.geometry.dispose()
      obstacle.mesh.material.dispose()
    })
    obstacles.value = []
  }
  
  resetPlayer() {
    // Reset player position and state
    player.position.set(0, 1, 0)
    keys.left = false
    keys.right = false
  }
}
```

## Data Models

### Enhanced Game State

```typescript
// Extended reactive state
const gameState = reactive({
  // Existing state
  gameOver: false,
  obstacles: [] as Obstacle[],
  
  // New scoring state
  score: {
    current: 0,
    high: 0,
    distance: 0,
    obstaclesPassed: 0,
    isNewRecord: false
  },
  
  // New difficulty state
  difficulty: {
    obstacleSpeed: 0.3,
    spawnRate: 60,
    gameTime: 0
  },
  
  // UI state
  ui: {
    showRestart: false,
    scoreAnimating: false
  }
})

// Configuration constants
const CONFIG = {
  scoring: {
    distanceMultiplier: 1.0,
    obstacleBonus: 10,
    updateFrequency: 10 // updates per second
  },
  difficulty: {
    initialSpeed: 0.3,
    maxSpeed: 1.2,
    initialSpawnRate: 60,
    minSpawnRate: 20,
    scalingConstant: 0.995,
    progressionTimeSeconds: 120 // 2 minutes to reach max difficulty
  },
  ui: {
    scorePosition: { top: '20px', left: '20px' },
    highScorePosition: { top: '20px', right: '20px' },
    restartButtonDelay: 1000 // ms after game over
  }
}
```

### Distance Calculation

```typescript
interface DistanceTracker {
  totalDistance: number
  currentSpeed: number
  
  update(deltaTime: number): void
  getFormattedDistance(): string
  reset(): void
}

class DistanceCalculator implements DistanceTracker {
  update(deltaTime: number) {
    // Distance = speed × time (in game units)
    const distanceIncrement = this.currentSpeed * deltaTime * 60 // 60fps normalization
    this.totalDistance += distanceIncrement
  }
  
  getFormattedDistance(): string {
    if (this.totalDistance < 1000) {
      return `${Math.floor(this.totalDistance)}m`
    } else {
      return `${(this.totalDistance / 1000).toFixed(1)}km`
    }
  }
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Score Distance Progression

*For any* game session running for a known duration with constant speed, the distance-based score component SHALL increase proportionally to the time elapsed and current game speed.

**Validates: Requirements 1.1, 6.1, 8.1**

### Property 2: Obstacle Bonus Consistency

*For any* obstacle that passes behind the player without collision, the score system SHALL award exactly 10 bonus points and increment the obstacles passed counter by 1.

**Validates: Requirements 1.2, 8.2**

### Property 3: Difficulty Speed Progression

*For any* game time value, the obstacle speed SHALL follow the exponential progression formula: initialSpeed + (maxSpeed - initialSpeed) × (1 - scalingConstant^gameTime), and SHALL never exceed the maximum speed cap.

**Validates: Requirements 2.1, 2.4**

### Property 4: Difficulty Spawn Rate Progression

*For any* game time value, the obstacle spawn rate SHALL follow the exponential progression formula and SHALL never be faster than the minimum spawn interval.

**Validates: Requirements 2.2, 2.4**

### Property 5: Difficulty Smoothness

*For any* two consecutive game frames during difficulty progression, the change in obstacle speed and spawn rate SHALL not exceed predefined maximum delta values to ensure smooth transitions.

**Validates: Requirements 2.3, 7.1, 7.2**

### Property 6: High Score Update Logic

*For any* final score and existing high score pair, the high score SHALL be updated if and only if the final score exceeds the existing high score.

**Validates: Requirements 3.1, 3.2**

### Property 7: Score Display Consistency

*For any* game state, the displayed current score and high score SHALL always match their respective internal values.

**Validates: Requirements 1.4, 3.4**

### Property 8: Restart State Reset

*For any* game restart operation, all game state variables (score, difficulty, player position, obstacles) SHALL return to their exact initial values.

**Validates: Requirements 2.5, 4.2, 4.3, 4.4, 4.5, 6.5**

### Property 9: Score Calculation Formula

*For any* distance traveled and obstacles passed, the total score SHALL equal exactly (distance × 1.0) + (obstacles × 10).

**Validates: Requirements 6.3, 8.3**

### Property 10: Distance Unit Formatting

*For any* distance value, the display format SHALL use meters for values under 1000 and kilometers (with one decimal place) for values 1000 and above.

**Validates: Requirements 6.4**

### Property 11: Score Update Frequency

*For any* one-second interval during gameplay, the score display SHALL update at least 10 times to ensure smooth visual feedback.

**Validates: Requirements 8.4**

### Property 12: Score Determinism

*For any* identical sequence of game inputs (time, obstacles passed), the score calculation SHALL produce identical results across multiple runs.

**Validates: Requirements 8.5**

### Property 13: New Record Detection

*For any* final score that exceeds the stored high score, the UI SHALL display new record indication, and for any final score that does not exceed it, no indication SHALL be shown.

**Validates: Requirements 5.5**

### Property 14: Navigable Gap Preservation

*For any* difficulty level including maximum, the minimum gap between consecutive obstacles SHALL always be sufficient for the player to navigate through at the current game speed.

**Validates: Requirements 7.3**

<function_calls>
<invoke name="prework">
<parameter name="featureName">game-enhancements

## Enhanced Game Loop

```typescript
function enhancedGameLoop() {
  if (gameOver.value) return
  
  const deltaTime = clock.getDelta()
  
  // 1. Update difficulty progression
  difficultyManager.update(deltaTime)
  
  // 2. Update distance and score
  distanceTracker.update(deltaTime)
  scoreManager.updateDistance(deltaTime)
  
  // 3. Update player position (existing logic)
  if (keys.left && !gameOver.value) {
    player.position.x = Math.max(player.position.x - playerSpeed, minX)
  }
  if (keys.right && !gameOver.value) {
    player.position.x = Math.min(player.position.x + playerSpeed, maxX)
  }
  
  // 4. Spawn obstacles with dynamic rate
  spawnTimer.value++
  if (spawnTimer.value >= difficultyManager.currentSpawnRate) {
    spawnObstacle()
    spawnTimer.value = 0
  }
  
  // 5. Move obstacles with dynamic speed
  for (const obs of obstacles.value) {
    obs.mesh.position.z += difficultyManager.currentObstacleSpeed
  }
  
  // 6. Check for passed obstacles (award points)
  obstacles.value.forEach(obs => {
    if (obs.mesh.position.z > player.position.z && !obs.passed) {
      obs.passed = true
      scoreManager.addObstacleBonus()
    }
  })
  
  // 7. Remove passed obstacles (existing cleanup logic)
  obstacles.value = obstacles.value.filter(obs => {
    if (obs.mesh.position.z > 10) {
      scene.remove(obs.mesh)
      return false
    }
    return true
  })
  
  // 8. Check collisions (existing logic)
  for (const obs of obstacles.value) {
    if (checkCollision(player, obs.mesh)) {
      handleGameOver()
      return
    }
  }
  
  // 9. Update UI displays
  updateScoreDisplay()
  updateDistanceDisplay()
  
  // 10. Render frame
  renderer.render(scene, camera)
  requestAnimationFrame(enhancedGameLoop)
}

function handleGameOver() {
  gameOver.value = true
  
  // Check for new high score
  const finalScore = scoreManager.calculateTotalScore()
  if (highScoreStorage.isNewRecord(finalScore)) {
    gameState.score.isNewRecord = true
    highScoreStorage.saveHighScore(finalScore)
    gameState.score.high = finalScore
  }
  
  // Show restart button after delay
  setTimeout(() => {
    gameState.ui.showRestart = true
  }, CONFIG.ui.restartButtonDelay)
}
```

## UI Components

### Score Display Component

```vue
<template>
  <div class="game-ui">
    <!-- Current Score -->
    <div class="score-display" :style="CONFIG.ui.scorePosition">
      <div class="score-label">Score</div>
      <div class="score-value">{{ formatScore(gameState.score.current) }}</div>
      <div class="distance-value">{{ distanceTracker.getFormattedDistance() }}</div>
    </div>
    
    <!-- High Score -->
    <div class="high-score-display" :style="CONFIG.ui.highScorePosition">
      <div class="score-label">Best</div>
      <div class="score-value">{{ formatScore(gameState.score.high) }}</div>
    </div>
    
    <!-- Game Over Overlay -->
    <div v-if="gameOver" class="game-over-overlay">
      <div class="game-over-content">
        <h1>CAPTURED</h1>
        <div class="final-score">
          <div v-if="gameState.score.isNewRecord" class="new-record">NEW RECORD!</div>
          <div class="score-breakdown">
            <div>Distance: {{ formatScore(scoreManager.distancePoints) }}</div>
            <div>Obstacles: {{ gameState.score.obstaclesPassed }} × 10 = {{ formatScore(scoreManager.obstacleBonus) }}</div>
            <div class="total-score">Total: {{ formatScore(gameState.score.current) }}</div>
          </div>
        </div>
        <button 
          v-if="gameState.ui.showRestart" 
          @click="restartGame"
          class="restart-button"
        >
          Try Again
        </button>
      </div>
    </div>
  </div>
</template>
```

### Restart Functionality

```typescript
function restartGame() {
  // Reset all game state
  gameRestarter.resetGameState()
  gameRestarter.clearScene()
  gameRestarter.resetPlayer()
  
  // Reset managers
  scoreManager.reset()
  difficultyManager.reset()
  distanceTracker.reset()
  
  // Reset UI state
  gameState.ui.showRestart = false
  gameState.score.isNewRecord = false
  
  // Restart game loop
  enhancedGameLoop()
}
```

## Error Handling

| Scenario | Handling |
|----------|----------|
| localStorage unavailable | Graceful fallback to session-only high scores |
| Score calculation overflow | Cap scores at safe maximum values |
| Difficulty progression errors | Reset to safe default values |
| UI update failures | Log errors but continue gameplay |
| Restart system failures | Force page reload as last resort |

## Testing Strategy

### Unit Tests
- Score calculation accuracy with known inputs
- Difficulty progression formula validation
- High score storage and retrieval
- Restart system state reset verification
- UI component rendering with various game states

### Property-Based Tests

**Property 1 Test**: Generate random game durations and speeds, verify distance-based scoring is proportional.
- Minimum 100 iterations
- Tag: **Feature: game-enhancements, Property 1: Score Distance Progression**

**Property 2 Test**: Generate random obstacle sequences, verify bonus points are awarded correctly.
- Minimum 100 iterations  
- Tag: **Feature: game-enhancements, Property 2: Obstacle Bonus Consistency**

**Property 3 Test**: Generate random game times, verify speed progression follows exponential formula and respects caps.
- Minimum 100 iterations
- Tag: **Feature: game-enhancements, Property 3: Difficulty Speed Progression**

**Property 4 Test**: Generate random game times, verify spawn rate progression follows formula and respects limits.
- Minimum 100 iterations
- Tag: **Feature: game-enhancements, Property 4: Difficulty Spawn Rate Progression**

**Property 5 Test**: Generate consecutive frame pairs, verify difficulty changes are within smoothness bounds.
- Minimum 100 iterations
- Tag: **Feature: game-enhancements, Property 5: Difficulty Smoothness**

**Property 6 Test**: Generate random score pairs, verify high score update logic is correct.
- Minimum 100 iterations
- Tag: **Feature: game-enhancements, Property 6: High Score Update Logic**

**Property 7 Test**: Generate random game states, verify displayed scores match internal values.
- Minimum 100 iterations
- Tag: **Feature: game-enhancements, Property 7: Score Display Consistency**

**Property 8 Test**: Generate random pre-restart states, verify all values reset to initial state.
- Minimum 100 iterations
- Tag: **Feature: game-enhancements, Property 8: Restart State Reset**

**Property 9 Test**: Generate random distance and obstacle counts, verify score formula accuracy.
- Minimum 100 iterations
- Tag: **Feature: game-enhancements, Property 9: Score Calculation Formula**

**Property 10 Test**: Generate random distance values, verify unit formatting is correct.
- Minimum 100 iterations
- Tag: **Feature: game-enhancements, Property 10: Distance Unit Formatting**

**Property 11 Test**: Monitor score updates over one-second intervals, verify minimum update frequency.
- Minimum 100 iterations
- Tag: **Feature: game-enhancements, Property 11: Score Update Frequency**

**Property 12 Test**: Generate identical input sequences, verify score calculations are deterministic.
- Minimum 100 iterations
- Tag: **Feature: game-enhancements, Property 12: Score Determinism**

**Property 13 Test**: Generate various final scores, verify new record indication logic.
- Minimum 100 iterations
- Tag: **Feature: game-enhancements, Property 13: New Record Detection**

**Property 14 Test**: Generate maximum difficulty scenarios, verify navigable gaps are preserved.
- Minimum 100 iterations
- Tag: **Feature: game-enhancements, Property 14: Navigable Gap Preservation**

### Integration Tests
- End-to-end gameplay session with scoring
- High score persistence across browser sessions
- Restart functionality from various game states
- UI responsiveness during rapid score changes

### Performance Tests
- Score update performance with high frequencies
- Memory usage during long gameplay sessions
- localStorage write performance with frequent updates