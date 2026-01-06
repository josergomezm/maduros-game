# Design Document: Venezuela Runner Game

## Overview

A single-file Vue 3 infinite runner game using Three.js. The player (red cylinder) dodges wooden crate obstacles on an endless road. The game uses a simple requestAnimationFrame loop for updates, distance-based collision detection, and keyboard input for movement.

## Architecture

```mermaid
graph TD
    subgraph "App.vue"
        A[Vue Component] --> B[Three.js Scene]
        A --> C[Game State Refs]
        A --> D[Keyboard Handler]
        
        B --> E[Renderer]
        B --> F[Camera]
        B --> G[Lights]
        B --> H[Player Mesh]
        B --> I[Obstacles Array]
        B --> J[Road Mesh]
        
        K[Game Loop] --> L[Update Player Position]
        K --> M[Spawn Obstacles]
        K --> N[Move Obstacles]
        K --> O[Check Collisions]
        K --> P[Render Frame]
    end
```

## Components and Interfaces

### Scene Setup

The Three.js scene is initialized in `onMounted`:

```typescript
// Scene, camera, renderer
const scene = new THREE.Scene()
const camera = new THREE.PerspectiveCamera(75, aspect, 0.1, 1000)
const renderer = new THREE.WebGLRenderer({ antialias: true })

// Camera positioned behind and above player, looking forward
camera.position.set(0, 5, 10)
camera.lookAt(0, 0, -10)
```

### Player

```typescript
interface PlayerConfig {
  radius: number      // 0.5 units
  height: number      // 2 units
  color: number       // 0xff0000 (red)
  speed: number       // lateral movement speed
  minX: number        // left road boundary
  maxX: number        // right road boundary
}

// Red cylinder mesh
const playerGeometry = new THREE.CylinderGeometry(0.5, 0.5, 2, 16)
const playerMaterial = new THREE.MeshStandardMaterial({ color: 0xff0000 })
const player = new THREE.Mesh(playerGeometry, playerMaterial)
player.position.set(0, 1, 0)  // centered, slightly above road
```

### Obstacles

```typescript
interface Obstacle {
  mesh: THREE.Mesh
  speed: number
}

// Wooden crate - brown box
const crateGeometry = new THREE.BoxGeometry(1.5, 1.5, 1.5)
const crateMaterial = new THREE.MeshStandardMaterial({ color: 0x8B4513 })

// Spawn at random X within road, far ahead on Z
function spawnObstacle(): Obstacle {
  const mesh = new THREE.Mesh(crateGeometry, crateMaterial)
  mesh.position.set(
    randomInRange(-roadWidth/2, roadWidth/2),
    0.75,  // half height above road
    -50    // far ahead
  )
  scene.add(mesh)
  return { mesh, speed: obstacleSpeed }
}
```

### Road

```typescript
// Simple plane for the road
const roadGeometry = new THREE.PlaneGeometry(roadWidth, 200)
const roadMaterial = new THREE.MeshStandardMaterial({ color: 0x333333 })
const road = new THREE.Mesh(roadGeometry, roadMaterial)
road.rotation.x = -Math.PI / 2  // lay flat
road.position.z = -50           // extend forward
```

### Input Handling

```typescript
const keys = reactive({ left: false, right: false })

function onKeyDown(e: KeyboardEvent) {
  if (e.key === 'a' || e.key === 'A') keys.left = true
  if (e.key === 'd' || e.key === 'D') keys.right = true
}

function onKeyUp(e: KeyboardEvent) {
  if (e.key === 'a' || e.key === 'A') keys.left = false
  if (e.key === 'd' || e.key === 'D') keys.right = false
}
```

### Game Loop

```typescript
function gameLoop() {
  if (gameOver.value) return
  
  // 1. Update player position based on input
  if (keys.left) player.position.x = Math.max(player.position.x - playerSpeed, minX)
  if (keys.right) player.position.x = Math.min(player.position.x + playerSpeed, maxX)
  
  // 2. Spawn obstacles at intervals
  if (shouldSpawn()) spawnObstacle()
  
  // 3. Move obstacles toward player
  for (const obs of obstacles) {
    obs.mesh.position.z += obs.speed
  }
  
  // 4. Remove passed obstacles
  obstacles = obstacles.filter(obs => {
    if (obs.mesh.position.z > 10) {
      scene.remove(obs.mesh)
      return false
    }
    return true
  })
  
  // 5. Check collisions
  for (const obs of obstacles) {
    if (checkCollision(player, obs.mesh)) {
      gameOver.value = true
      return
    }
  }
  
  // 6. Render
  renderer.render(scene, camera)
  requestAnimationFrame(gameLoop)
}
```

### Collision Detection

```typescript
function checkCollision(player: THREE.Mesh, obstacle: THREE.Mesh): boolean {
  // Simple bounding box collision
  const playerBox = new THREE.Box3().setFromObject(player)
  const obstacleBox = new THREE.Box3().setFromObject(obstacle)
  return playerBox.intersectsBox(obstacleBox)
}
```

## Data Models

### Game State

```typescript
// Reactive state managed by Vue refs
const gameOver = ref(false)
const obstacles = ref<Obstacle[]>([])
const spawnTimer = ref(0)

// Constants
const ROAD_WIDTH = 10
const PLAYER_SPEED = 0.15
const OBSTACLE_SPEED = 0.3
const SPAWN_INTERVAL = 60  // frames
const COLLISION_THRESHOLD = 1.5
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Player Movement and Boundary Constraint

*For any* sequence of left/right key inputs and any initial player X position, the player's X coordinate after processing inputs SHALL:
- Decrease when 'A' is pressed (move left)
- Increase when 'D' is pressed (move right)
- Always remain within road boundaries (minX ≤ player.x ≤ maxX)
- Remain unchanged when no movement key is pressed

**Validates: Requirements 3.1, 3.2, 3.3, 3.4**

### Property 2: Player Z Position Invariant

*For any* number of game loop iterations while the game is running, the player's Z coordinate SHALL remain constant (player stays in place, world moves toward them)

**Validates: Requirements 2.2**

### Property 3: Obstacle Spawn Validity

*For any* spawned obstacle, its initial position SHALL satisfy:
- X coordinate within road boundaries (-roadWidth/2 ≤ x ≤ roadWidth/2)
- Z coordinate far ahead of player (z < spawnThreshold, typically -50)

**Validates: Requirements 4.2, 4.3**

### Property 4: Obstacle Movement Consistency

*For any* obstacle during each game loop iteration while the game is running, the obstacle's Z coordinate SHALL increase by exactly the obstacle speed value

**Validates: Requirements 5.1**

### Property 5: Obstacle Cleanup

*For any* obstacle whose Z coordinate exceeds the cleanup threshold (passed behind player), that obstacle SHALL be removed from both the obstacles array and the Three.js scene

**Validates: Requirements 5.2**

### Property 6: Collision Detection Accuracy

*For any* player and obstacle positions where their 3D bounding boxes intersect, the collision check function SHALL return true

**Validates: Requirements 6.2**

### Property 7: Collision Triggers Game Over

*For any* collision detection that returns true, the game state SHALL immediately transition to "captured" (gameOver = true)

**Validates: Requirements 7.1**

### Property 8: Game Over State Freeze

*For any* game state where gameOver is true:
- The game loop SHALL not process player movement inputs
- The game loop SHALL not spawn new obstacles
- The game loop SHALL not move existing obstacles
- Player position SHALL remain unchanged regardless of key inputs

**Validates: Requirements 7.2, 7.4**

## Error Handling

| Scenario | Handling |
|----------|----------|
| WebGL not supported | Display fallback message |
| Window resize | Update camera aspect and renderer size |
| Key events after unmount | Remove event listeners in onUnmounted |
| Memory leaks | Dispose geometries/materials on unmount |

## Testing Strategy

### Unit Tests
- Scene initialization creates required objects (scene, camera, renderer, lights)
- Player mesh has correct geometry and initial position
- Road mesh exists and is positioned correctly
- Obstacle material has correct color

### Property-Based Tests

**Property 1 Test**: Generate random sequences of A/D key presses with random initial X positions. Verify player always stays within bounds and moves in correct direction.
- Minimum 100 iterations
- Tag: **Feature: venezuela-runner-game, Property 1: Player Movement and Boundary Constraint**

**Property 2 Test**: Run game loop for random number of iterations, verify player Z never changes.
- Minimum 100 iterations
- Tag: **Feature: venezuela-runner-game, Property 2: Player Z Position Invariant**

**Property 3 Test**: Generate random obstacle spawns, verify all spawn within valid X range and at correct Z depth.
- Minimum 100 iterations
- Tag: **Feature: venezuela-runner-game, Property 3: Obstacle Spawn Validity**

**Property 4 Test**: Generate obstacles at random Z positions, run one loop iteration, verify Z increased by exactly speed value.
- Minimum 100 iterations
- Tag: **Feature: venezuela-runner-game, Property 4: Obstacle Movement Consistency**

**Property 5 Test**: Generate obstacles at various Z positions including past cleanup threshold, verify cleanup removes correct obstacles.
- Minimum 100 iterations
- Tag: **Feature: venezuela-runner-game, Property 5: Obstacle Cleanup**

**Property 6 Test**: Generate random player/obstacle positions, compare collision function result with actual bounding box intersection.
- Minimum 100 iterations
- Tag: **Feature: venezuela-runner-game, Property 6: Collision Detection Accuracy**

**Property 7 Test**: Generate colliding positions, verify gameOver becomes true after collision check.
- Minimum 100 iterations
- Tag: **Feature: venezuela-runner-game, Property 7: Collision Triggers Game Over**

**Property 8 Test**: Set gameOver=true, generate random inputs, verify no state changes occur.
- Minimum 100 iterations
- Tag: **Feature: venezuela-runner-game, Property 8: Game Over State Freeze**

### Manual Testing
- Visual verification of game feel and aesthetics
- Keyboard responsiveness and smoothness
- "CAPTURED" overlay display and styling
- Overall gameplay experience
