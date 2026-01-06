# Design Document: Visual Enhancements

## Overview

This design transforms the Venezuela Runner Game's visual presentation by replacing basic geometric shapes with animated sprite-based characters and adding atmospheric background elements. The implementation uses Three.js Sprite objects with sprite sheet animations for efficient rendering while maintaining compatibility with the existing game systems.

## Architecture

```mermaid
graph TD
    subgraph "Visual Enhancement System"
        A[Asset Loader] --> B[Sprite Manager]
        A --> C[Background Manager]
        
        B --> D[Player Sprite]
        B --> E[Obstacle Sprites]
        
        D --> F[Animation Controller]
        E --> F
        
        C --> G[Background Layers]
        
        F --> H[Frame Updater]
        H --> I[Game Loop Integration]
        
        G --> I
    end
    
    subgraph "Existing Systems"
        J[Collision System] --> K[Bounding Box]
        L[Movement System] --> M[Position Updates]
    end
    
    D --> K
    E --> K
    D --> M
    E --> M
```

## Components and Interfaces

### Asset Loader

Handles loading sprite sheets and background images with fallback support.

```typescript
interface AssetLoader {
  loadSpriteSheet(url: string, config: SpriteSheetConfig): Promise<THREE.Texture>
  loadBackgroundImage(url: string): Promise<THREE.Texture>
  onLoadError(callback: (error: Error) => void): void
}

interface SpriteSheetConfig {
  frameWidth: number
  frameHeight: number
  frameCount: number
  framesPerRow: number
}

class GameAssetLoader implements AssetLoader {
  private textureLoader: THREE.TextureLoader
  private loadedAssets: Map<string, THREE.Texture>
  private fallbackEnabled: boolean = true
  
  async loadSpriteSheet(url: string, config: SpriteSheetConfig): Promise<THREE.Texture> {
    try {
      const texture = await this.textureLoader.loadAsync(url)
      texture.magFilter = THREE.NearestFilter // Pixel art style
      texture.minFilter = THREE.NearestFilter
      this.loadedAssets.set(url, texture)
      return texture
    } catch (error) {
      console.warn('Failed to load sprite sheet:', url, error)
      throw error
    }
  }
}
```

### Sprite Animation System

Manages sprite sheet frame cycling for running animations.

```typescript
interface SpriteAnimator {
  currentFrame: number
  frameCount: number
  frameRate: number
  elapsedTime: number
  
  update(deltaTime: number): void
  setFrameRate(fps: number): void
  reset(): void
}

interface AnimatedSprite {
  sprite: THREE.Sprite
  animator: SpriteAnimator
  spriteSheetConfig: SpriteSheetConfig
  
  updateAnimation(deltaTime: number): void
  setPosition(x: number, y: number, z: number): void
}

class CharacterAnimator implements SpriteAnimator {
  currentFrame: number = 0
  frameCount: number
  frameRate: number = 8 // 8 FPS for running animation
  elapsedTime: number = 0
  
  constructor(frameCount: number, frameRate: number = 8) {
    this.frameCount = frameCount
    this.frameRate = frameRate
  }
  
  update(deltaTime: number): void {
    this.elapsedTime += deltaTime
    const frameDuration = 1 / this.frameRate
    
    if (this.elapsedTime >= frameDuration) {
      this.currentFrame = (this.currentFrame + 1) % this.frameCount
      this.elapsedTime -= frameDuration
    }
  }
  
  setFrameRate(fps: number): void {
    this.frameRate = fps
  }
  
  reset(): void {
    this.currentFrame = 0
    this.elapsedTime = 0
  }
}
```

### Player Character Sprite

Replaces the red cylinder with an animated running person sprite.

```typescript
interface PlayerCharacter {
  sprite: THREE.Sprite
  animator: CharacterAnimator
  collisionBounds: THREE.Box3
  
  create(scene: THREE.Scene, texture: THREE.Texture): void
  update(deltaTime: number): void
  getPosition(): THREE.Vector3
  setPosition(x: number, y: number, z: number): void
}

class PlayerSprite implements PlayerCharacter {
  sprite: THREE.Sprite
  animator: CharacterAnimator
  collisionBounds: THREE.Box3
  
  private spriteConfig: SpriteSheetConfig = {
    frameWidth: 64,
    frameHeight: 64,
    frameCount: 8,
    framesPerRow: 8
  }
  
  create(scene: THREE.Scene, texture: THREE.Texture): void {
    const material = new THREE.SpriteMaterial({ 
      map: texture,
      transparent: true
    })
    
    this.sprite = new THREE.Sprite(material)
    this.sprite.scale.set(2, 2, 1) // Match original cylinder size
    this.sprite.position.set(0, 1, 0)
    
    this.animator = new CharacterAnimator(this.spriteConfig.frameCount)
    
    // Initialize collision bounds matching original cylinder
    this.collisionBounds = new THREE.Box3(
      new THREE.Vector3(-0.5, 0, -0.5),
      new THREE.Vector3(0.5, 2, 0.5)
    )
    
    scene.add(this.sprite)
  }
  
  update(deltaTime: number): void {
    this.animator.update(deltaTime)
    this.updateSpriteFrame()
    this.updateCollisionBounds()
  }
  
  private updateSpriteFrame(): void {
    const material = this.sprite.material as THREE.SpriteMaterial
    const texture = material.map
    if (!texture) return
    
    const frameX = this.animator.currentFrame % this.spriteConfig.framesPerRow
    const frameY = Math.floor(this.animator.currentFrame / this.spriteConfig.framesPerRow)
    
    const frameU = frameX / this.spriteConfig.framesPerRow
    const frameV = 1 - (frameY + 1) / Math.ceil(this.spriteConfig.frameCount / this.spriteConfig.framesPerRow)
    
    texture.offset.set(frameU, frameV)
    texture.repeat.set(
      1 / this.spriteConfig.framesPerRow,
      1 / Math.ceil(this.spriteConfig.frameCount / this.spriteConfig.framesPerRow)
    )
  }
  
  private updateCollisionBounds(): void {
    const pos = this.sprite.position
    this.collisionBounds.min.set(pos.x - 0.5, pos.y - 1, pos.z - 0.5)
    this.collisionBounds.max.set(pos.x + 0.5, pos.y + 1, pos.z + 0.5)
  }
}
```

### Obstacle Character Sprite

Replaces wooden crates with animated running person sprites facing the player.

```typescript
interface ObstacleCharacter {
  sprite: THREE.Sprite
  animator: CharacterAnimator
  collisionBounds: THREE.Box3
  speed: number
  passed: boolean
  
  create(scene: THREE.Scene, texture: THREE.Texture, position: THREE.Vector3): void
  update(deltaTime: number, movementSpeed: number): void
  dispose(): void
}

class ObstacleSprite implements ObstacleCharacter {
  sprite: THREE.Sprite
  animator: CharacterAnimator
  collisionBounds: THREE.Box3
  speed: number
  passed: boolean = false
  
  private spriteConfig: SpriteSheetConfig = {
    frameWidth: 64,
    frameHeight: 64,
    frameCount: 8,
    framesPerRow: 8
  }
  
  create(scene: THREE.Scene, texture: THREE.Texture, position: THREE.Vector3): void {
    const material = new THREE.SpriteMaterial({ 
      map: texture.clone(), // Clone to allow independent UV manipulation
      transparent: true
    })
    
    this.sprite = new THREE.Sprite(material)
    this.sprite.scale.set(1.5, 1.5, 1) // Match original crate size
    this.sprite.position.copy(position)
    this.sprite.position.y = 0.75
    
    this.animator = new CharacterAnimator(this.spriteConfig.frameCount)
    
    // Initialize collision bounds matching original crate
    this.collisionBounds = new THREE.Box3()
    this.updateCollisionBounds()
    
    scene.add(this.sprite)
  }
  
  update(deltaTime: number, movementSpeed: number): void {
    // Sync animation speed with movement speed
    const baseFrameRate = 8
    const speedMultiplier = movementSpeed / 0.3 // Normalize to base speed
    this.animator.setFrameRate(baseFrameRate * speedMultiplier)
    
    this.animator.update(deltaTime)
    this.updateSpriteFrame()
    this.updateCollisionBounds()
  }
  
  private updateCollisionBounds(): void {
    const pos = this.sprite.position
    this.collisionBounds.min.set(pos.x - 0.75, pos.y - 0.75, pos.z - 0.75)
    this.collisionBounds.max.set(pos.x + 0.75, pos.y + 0.75, pos.z + 0.75)
  }
}
```

### Background System

Adds atmospheric background imagery using skybox or billboard planes.

```typescript
interface BackgroundSystem {
  layers: THREE.Mesh[]
  
  create(scene: THREE.Scene, textures: THREE.Texture[]): void
  update(cameraPosition: THREE.Vector3): void
  setOpacity(opacity: number): void
}

class AtmosphericBackground implements BackgroundSystem {
  layers: THREE.Mesh[] = []
  
  create(scene: THREE.Scene, textures: THREE.Texture[]): void {
    // Create background plane behind the game area
    const bgGeometry = new THREE.PlaneGeometry(100, 60)
    
    textures.forEach((texture, index) => {
      const material = new THREE.MeshBasicMaterial({
        map: texture,
        transparent: true,
        opacity: 0.8,
        depthWrite: false
      })
      
      const plane = new THREE.Mesh(bgGeometry, material)
      plane.position.set(0, 20, -80 - (index * 20))
      plane.renderOrder = -1 // Render behind everything
      
      this.layers.push(plane)
      scene.add(plane)
    })
  }
  
  update(cameraPosition: THREE.Vector3): void {
    // Optional: parallax effect based on camera position
    this.layers.forEach((layer, index) => {
      const parallaxFactor = 0.1 * (index + 1)
      layer.position.x = cameraPosition.x * parallaxFactor
    })
  }
}
```

## Data Models

### Visual Configuration

```typescript
const VISUAL_CONFIG = {
  player: {
    spriteSheet: '/assets/player-run.png',
    frameWidth: 64,
    frameHeight: 64,
    frameCount: 8,
    framesPerRow: 8,
    frameRate: 10,
    scale: { x: 2, y: 2 },
    collisionSize: { width: 1, height: 2, depth: 1 }
  },
  obstacle: {
    spriteSheet: '/assets/chaser-run.png',
    frameWidth: 64,
    frameHeight: 64,
    frameCount: 8,
    framesPerRow: 8,
    baseFrameRate: 8,
    scale: { x: 1.5, y: 1.5 },
    collisionSize: { width: 1.5, height: 1.5, depth: 1.5 }
  },
  background: {
    images: ['/assets/bg-city.png', '/assets/bg-sky.png'],
    opacity: 0.8,
    parallaxEnabled: true
  },
  fallback: {
    playerColor: 0xff0000,
    obstacleColor: 0x8B4513,
    backgroundColor: 0x87CEEB
  }
}
```

### Asset State

```typescript
interface AssetState {
  playerTextureLoaded: boolean
  obstacleTextureLoaded: boolean
  backgroundTexturesLoaded: boolean
  useFallback: boolean
}

const assetState = reactive<AssetState>({
  playerTextureLoaded: false,
  obstacleTextureLoaded: false,
  backgroundTexturesLoaded: false,
  useFallback: false
})
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Player Animation Frame Cycling

*For any* game session running for time T with frame rate F, the player animation frame index SHALL cycle through all frames (0 to frameCount-1) at the configured frame rate, returning to frame 0 after reaching the last frame.

**Validates: Requirements 1.2, 5.1**

### Property 2: Collision Bounds Consistency

*For any* player or obstacle position, the collision bounding box SHALL maintain dimensions matching the original geometric shapes (player: ~1x2x1 units, obstacle: ~1.5x1.5x1.5 units) and SHALL update correctly when the character position changes.

**Validates: Requirements 1.3, 2.3, 6.3**

### Property 3: Obstacle Orientation and Animation

*For any* obstacle character during gameplay, the sprite SHALL face toward the player (positive Z direction) and SHALL display animation frames that cycle at a rate proportional to movement speed.

**Validates: Requirements 2.2, 5.2**

### Property 4: Background Responsive Scaling

*For any* viewport size, the background elements SHALL remain visible and properly positioned behind the game scene without clipping or distortion.

**Validates: Requirements 3.4**

### Property 5: Animation Timing Consistency

*For any* sequence of game frames with known delta times, the animation system SHALL update frame indices at consistent intervals matching the configured frame rate (±10% tolerance for frame timing variations).

**Validates: Requirements 4.3**

### Property 6: Animation Speed Synchronization

*For any* obstacle with movement speed S, the animation frame rate SHALL be proportional to S, such that faster-moving obstacles animate faster (frameRate = baseRate × S/baseSpeed).

**Validates: Requirements 5.3**

## Error Handling

| Scenario | Handling |
|----------|----------|
| Sprite sheet fails to load | Fall back to colored geometric shapes (cylinder/box) |
| Background image fails to load | Use solid color background (sky blue) |
| Invalid sprite sheet dimensions | Log warning, use fallback geometry |
| Animation frame out of bounds | Wrap to valid frame index (modulo frameCount) |
| Texture memory exceeded | Reduce texture quality or disable backgrounds |

## Testing Strategy

### Unit Tests
- Asset loader error handling with mock failed loads
- Animation frame cycling with known time inputs
- Collision bounds calculation accuracy
- Sprite UV coordinate calculations

### Property-Based Tests

**Property 1 Test**: Generate random game durations and verify animation frames cycle correctly through all frames.
- Minimum 100 iterations
- Tag: **Feature: visual-enhancements, Property 1: Player Animation Frame Cycling**

**Property 2 Test**: Generate random character positions and verify collision bounds maintain correct dimensions and update with position changes.
- Minimum 100 iterations
- Tag: **Feature: visual-enhancements, Property 2: Collision Bounds Consistency**

**Property 3 Test**: Generate random obstacle states and verify orientation faces player and animation rate correlates with speed.
- Minimum 100 iterations
- Tag: **Feature: visual-enhancements, Property 3: Obstacle Orientation and Animation**

**Property 4 Test**: Generate random viewport dimensions and verify background elements remain properly positioned.
- Minimum 100 iterations
- Tag: **Feature: visual-enhancements, Property 4: Background Responsive Scaling**

**Property 5 Test**: Generate random delta time sequences and verify animation updates occur at consistent intervals.
- Minimum 100 iterations
- Tag: **Feature: visual-enhancements, Property 5: Animation Timing Consistency**

**Property 6 Test**: Generate random movement speeds and verify animation frame rate scales proportionally.
- Minimum 100 iterations
- Tag: **Feature: visual-enhancements, Property 6: Animation Speed Synchronization**

### Integration Tests
- Full game session with sprite characters
- Fallback behavior when assets fail to load
- Performance with multiple animated obstacles
- Visual consistency across browser window resizes
