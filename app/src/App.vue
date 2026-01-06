<script setup lang="ts">
import { ref, reactive, onMounted, onUnmounted } from 'vue'
import * as THREE from 'three'

// ============================================================================
// VISUAL CONFIGURATION
// ============================================================================

interface SpriteSheetConfig {
  frameWidth: number
  frameHeight: number
  frameCount: number
  framesPerRow: number
}

interface VisualConfig {
  player: {
    spriteSheet: string
    frameWidth: number
    frameHeight: number
    frameCount: number
    framesPerRow: number
    frameRate: number
    scale: { x: number; y: number }
    collisionSize: { width: number; height: number; depth: number }
  }
  obstacle: {
    spriteSheet: string
    frameWidth: number
    frameHeight: number
    frameCount: number
    framesPerRow: number
    baseFrameRate: number
    scale: { x: number; y: number }
    collisionSize: { width: number; height: number; depth: number }
  }
  background: {
    images: string[]
    opacity: number
    parallaxEnabled: boolean
  }
  fallback: {
    playerColor: number
    obstacleColor: number
    backgroundColor: number
  }
}

const VISUAL_CONFIG: VisualConfig = {
  player: {
    spriteSheet: '/assets/player-run.svg',
    frameWidth: 64,
    frameHeight: 64,
    frameCount: 8,
    framesPerRow: 8,
    frameRate: 10,
    scale: { x: 2, y: 2 },
    collisionSize: { width: 1, height: 2, depth: 1 }
  },
  obstacle: {
    spriteSheet: '/assets/chaser-run.svg',
    frameWidth: 64,
    frameHeight: 64,
    frameCount: 8,
    framesPerRow: 8,
    baseFrameRate: 8,
    scale: { x: 1.5, y: 1.5 },
    collisionSize: { width: 1.5, height: 1.5, depth: 1.5 }
  },
  background: {
    images: ['/assets/bg-city.svg', '/assets/bg-sky.svg'],
    opacity: 0.8,
    parallaxEnabled: true
  },
  fallback: {
    playerColor: 0xff0000,
    obstacleColor: 0x8B4513,
    backgroundColor: 0x87CEEB
  }
}

// ============================================================================
// ASSET LOADER
// ============================================================================

interface AssetLoader {
  loadSpriteSheet(url: string, config: SpriteSheetConfig): Promise<THREE.Texture>
  loadBackgroundImage(url: string): Promise<THREE.Texture>
  onLoadError(callback: (error: Error) => void): void
}

interface AssetState {
  playerTextureLoaded: boolean
  obstacleTextureLoaded: boolean
  backgroundTexturesLoaded: boolean
  useFallback: boolean
}

class GameAssetLoader implements AssetLoader {
  private textureLoader: THREE.TextureLoader
  private loadedAssets: Map<string, THREE.Texture>
  private errorCallbacks: Array<(error: Error) => void>
  public assetState: AssetState

  constructor() {
    this.textureLoader = new THREE.TextureLoader()
    this.loadedAssets = new Map()
    this.errorCallbacks = []
    this.assetState = reactive({
      playerTextureLoaded: false,
      obstacleTextureLoaded: false,
      backgroundTexturesLoaded: false,
      useFallback: false
    })
  }

  async loadSpriteSheet(url: string, config: SpriteSheetConfig): Promise<THREE.Texture> {
    // Check if already loaded
    if (this.loadedAssets.has(url)) {
      return this.loadedAssets.get(url)!
    }

    try {
      const texture = await this.textureLoader.loadAsync(url)
      // Configure for pixel art style
      texture.magFilter = THREE.NearestFilter
      texture.minFilter = THREE.NearestFilter
      texture.colorSpace = THREE.SRGBColorSpace
      
      // Store for reuse
      this.loadedAssets.set(url, texture)
      return texture
    } catch (error) {
      const err = error instanceof Error ? error : new Error(`Failed to load sprite sheet: ${url}`)
      console.warn('Failed to load sprite sheet:', url, error)
      this.notifyError(err)
      throw err
    }
  }

  async loadBackgroundImage(url: string): Promise<THREE.Texture> {
    // Check if already loaded
    if (this.loadedAssets.has(url)) {
      return this.loadedAssets.get(url)!
    }

    try {
      const texture = await this.textureLoader.loadAsync(url)
      texture.colorSpace = THREE.SRGBColorSpace
      
      // Store for reuse
      this.loadedAssets.set(url, texture)
      return texture
    } catch (error) {
      const err = error instanceof Error ? error : new Error(`Failed to load background image: ${url}`)
      console.warn('Failed to load background image:', url, error)
      this.notifyError(err)
      throw err
    }
  }

  onLoadError(callback: (error: Error) => void): void {
    this.errorCallbacks.push(callback)
  }

  private notifyError(error: Error): void {
    this.errorCallbacks.forEach(callback => callback(error))
  }

  async loadAllAssets(): Promise<void> {
    const loadPromises: Promise<void>[] = []

    // Load player sprite sheet
    loadPromises.push(
      this.loadSpriteSheet(VISUAL_CONFIG.player.spriteSheet, {
        frameWidth: VISUAL_CONFIG.player.frameWidth,
        frameHeight: VISUAL_CONFIG.player.frameHeight,
        frameCount: VISUAL_CONFIG.player.frameCount,
        framesPerRow: VISUAL_CONFIG.player.framesPerRow
      })
        .then(() => {
          this.assetState.playerTextureLoaded = true
        })
        .catch(() => {
          this.assetState.playerTextureLoaded = false
        })
    )

    // Load obstacle sprite sheet
    loadPromises.push(
      this.loadSpriteSheet(VISUAL_CONFIG.obstacle.spriteSheet, {
        frameWidth: VISUAL_CONFIG.obstacle.frameWidth,
        frameHeight: VISUAL_CONFIG.obstacle.frameHeight,
        frameCount: VISUAL_CONFIG.obstacle.frameCount,
        framesPerRow: VISUAL_CONFIG.obstacle.framesPerRow
      })
        .then(() => {
          this.assetState.obstacleTextureLoaded = true
        })
        .catch(() => {
          this.assetState.obstacleTextureLoaded = false
        })
    )

    // Load background images
    const bgPromises = VISUAL_CONFIG.background.images.map(url =>
      this.loadBackgroundImage(url).catch(() => null)
    )
    loadPromises.push(
      Promise.all(bgPromises).then(results => {
        this.assetState.backgroundTexturesLoaded = results.some(r => r !== null)
      })
    )

    // Wait for all load attempts to complete
    await Promise.all(loadPromises)

    // Determine if we need to use fallback
    this.assetState.useFallback = !this.assetState.playerTextureLoaded || 
                                   !this.assetState.obstacleTextureLoaded
  }

  getTexture(url: string): THREE.Texture | undefined {
    return this.loadedAssets.get(url)
  }

  shouldUseFallback(): boolean {
    return this.assetState.useFallback
  }

  dispose(): void {
    this.loadedAssets.forEach(texture => texture.dispose())
    this.loadedAssets.clear()
    this.errorCallbacks = []
  }
}

// Initialize asset loader
const assetLoader = new GameAssetLoader()

// Set up error handling for asset loading
assetLoader.onLoadError((error) => {
  console.warn('Asset loading error:', error.message)
})

// ============================================================================
// CHARACTER ANIMATION SYSTEM
// ============================================================================

interface SpriteAnimator {
  currentFrame: number
  frameCount: number
  frameRate: number
  elapsedTime: number
  
  update(deltaTime: number): void
  setFrameRate(fps: number): void
  reset(): void
}

class CharacterAnimator implements SpriteAnimator {
  currentFrame: number = 0
  frameCount: number
  frameRate: number
  elapsedTime: number = 0
  
  constructor(frameCount: number, frameRate: number = 8) {
    this.frameCount = frameCount
    this.frameRate = frameRate
  }
  
  update(deltaTime: number): void {
    this.elapsedTime += deltaTime
    const frameDuration = 1 / this.frameRate
    
    while (this.elapsedTime >= frameDuration) {
      this.currentFrame = (this.currentFrame + 1) % this.frameCount
      this.elapsedTime -= frameDuration
    }
  }
  
  setFrameRate(fps: number): void {
    this.frameRate = Math.max(1, fps) // Ensure minimum 1 FPS
  }
  
  reset(): void {
    this.currentFrame = 0
    this.elapsedTime = 0
  }
}

// ============================================================================
// PLAYER SPRITE SYSTEM
// ============================================================================

interface PlayerCharacter {
  sprite: THREE.Sprite | null
  mesh: THREE.Mesh | null
  animator: CharacterAnimator | null
  collisionBounds: THREE.Box3
  useFallback: boolean
  
  create(scene: THREE.Scene, texture: THREE.Texture | null): void
  update(deltaTime: number): void
  getPosition(): THREE.Vector3
  setPosition(x: number, y: number, z: number): void
  getObject3D(): THREE.Object3D | null
  dispose(): void
}

class PlayerSprite implements PlayerCharacter {
  sprite: THREE.Sprite | null = null
  mesh: THREE.Mesh | null = null
  animator: CharacterAnimator | null = null
  collisionBounds: THREE.Box3
  useFallback: boolean = false
  
  private spriteConfig = {
    frameWidth: VISUAL_CONFIG.player.frameWidth,
    frameHeight: VISUAL_CONFIG.player.frameHeight,
    frameCount: VISUAL_CONFIG.player.frameCount,
    framesPerRow: VISUAL_CONFIG.player.framesPerRow
  }
  
  constructor() {
    // Initialize collision bounds matching original cylinder dimensions (1x2x1)
    this.collisionBounds = new THREE.Box3(
      new THREE.Vector3(-0.5, 0, -0.5),
      new THREE.Vector3(0.5, 2, 0.5)
    )
  }
  
  create(scene: THREE.Scene, texture: THREE.Texture | null): void {
    if (texture) {
      // Create sprite-based player
      this.useFallback = false
      
      const material = new THREE.SpriteMaterial({ 
        map: texture,
        transparent: true
      })
      
      this.sprite = new THREE.Sprite(material)
      this.sprite.scale.set(
        VISUAL_CONFIG.player.scale.x, 
        VISUAL_CONFIG.player.scale.y, 
        1
      )
      this.sprite.position.set(0, 1, 0)
      
      this.animator = new CharacterAnimator(
        this.spriteConfig.frameCount,
        VISUAL_CONFIG.player.frameRate
      )
      
      // Set initial UV coordinates for first frame
      this.updateSpriteFrame()
      
      scene.add(this.sprite)
    } else {
      // Fallback to cylinder mesh
      this.useFallback = true
      
      const playerGeometry = new THREE.CylinderGeometry(0.5, 0.5, 2, 16)
      const playerMaterial = new THREE.MeshStandardMaterial({ 
        color: VISUAL_CONFIG.fallback.playerColor 
      })
      this.mesh = new THREE.Mesh(playerGeometry, playerMaterial)
      this.mesh.position.set(0, 1, 0)
      
      scene.add(this.mesh)
    }
    
    // Update collision bounds to initial position
    this.updateCollisionBounds()
  }
  
  update(deltaTime: number): void {
    if (this.animator && !this.useFallback) {
      this.animator.update(deltaTime)
      this.updateSpriteFrame()
    }
    this.updateCollisionBounds()
  }
  
  private updateSpriteFrame(): void {
    if (!this.sprite || !this.animator) return
    
    const material = this.sprite.material as THREE.SpriteMaterial
    const texture = material.map
    if (!texture) return
    
    const frameX = this.animator.currentFrame % this.spriteConfig.framesPerRow
    const totalRows = Math.ceil(this.spriteConfig.frameCount / this.spriteConfig.framesPerRow)
    const frameY = Math.floor(this.animator.currentFrame / this.spriteConfig.framesPerRow)
    
    const frameU = frameX / this.spriteConfig.framesPerRow
    const frameV = 1 - (frameY + 1) / totalRows
    
    texture.offset.set(frameU, frameV)
    texture.repeat.set(
      1 / this.spriteConfig.framesPerRow,
      1 / totalRows
    )
  }
  
  private updateCollisionBounds(): void {
    const pos = this.getPosition()
    const size = VISUAL_CONFIG.player.collisionSize
    
    this.collisionBounds.min.set(
      pos.x - size.width / 2, 
      pos.y - size.height / 2, 
      pos.z - size.depth / 2
    )
    this.collisionBounds.max.set(
      pos.x + size.width / 2, 
      pos.y + size.height / 2, 
      pos.z + size.depth / 2
    )
  }
  
  getPosition(): THREE.Vector3 {
    if (this.sprite) {
      return this.sprite.position.clone()
    } else if (this.mesh) {
      return this.mesh.position.clone()
    }
    return new THREE.Vector3(0, 1, 0)
  }
  
  setPosition(x: number, y: number, z: number): void {
    if (this.sprite) {
      this.sprite.position.set(x, y, z)
    } else if (this.mesh) {
      this.mesh.position.set(x, y, z)
    }
    this.updateCollisionBounds()
  }
  
  getObject3D(): THREE.Object3D | null {
    return this.sprite || this.mesh
  }
  
  dispose(): void {
    if (this.sprite) {
      // Remove from parent scene if attached
      if (this.sprite.parent) {
        this.sprite.parent.remove(this.sprite)
      }
      const material = this.sprite.material as THREE.SpriteMaterial
      if (material.map) {
        material.map.dispose()
      }
      material.dispose()
      this.sprite = null
    }
    if (this.mesh) {
      // Remove from parent scene if attached
      if (this.mesh.parent) {
        this.mesh.parent.remove(this.mesh)
      }
      const geometry = this.mesh.geometry
      const material = this.mesh.material as THREE.Material
      geometry.dispose()
      material.dispose()
      this.mesh = null
    }
  }
}

// ============================================================================
// OBSTACLE SPRITE SYSTEM
// ============================================================================

interface ObstacleCharacter {
  sprite: THREE.Sprite | null
  mesh: THREE.Mesh | null
  animator: CharacterAnimator | null
  collisionBounds: THREE.Box3
  speed: number
  passed: boolean
  useFallback: boolean
  
  create(scene: THREE.Scene, texture: THREE.Texture | null, position: THREE.Vector3): void
  update(deltaTime: number, movementSpeed: number): void
  getPosition(): THREE.Vector3
  setPosition(x: number, y: number, z: number): void
  getObject3D(): THREE.Object3D | null
  dispose(): void
}

class ObstacleSprite implements ObstacleCharacter {
  sprite: THREE.Sprite | null = null
  mesh: THREE.Mesh | null = null
  animator: CharacterAnimator | null = null
  collisionBounds: THREE.Box3
  speed: number = OBSTACLE_SPEED
  passed: boolean = false
  useFallback: boolean = false
  
  private spriteConfig = {
    frameWidth: VISUAL_CONFIG.obstacle.frameWidth,
    frameHeight: VISUAL_CONFIG.obstacle.frameHeight,
    frameCount: VISUAL_CONFIG.obstacle.frameCount,
    framesPerRow: VISUAL_CONFIG.obstacle.framesPerRow
  }
  
  constructor() {
    // Initialize collision bounds matching original crate dimensions (1.5x1.5x1.5)
    this.collisionBounds = new THREE.Box3(
      new THREE.Vector3(-0.75, 0, -0.75),
      new THREE.Vector3(0.75, 1.5, 0.75)
    )
  }
  
  create(scene: THREE.Scene, texture: THREE.Texture | null, position: THREE.Vector3): void {
    if (texture) {
      // Create sprite-based obstacle
      this.useFallback = false
      
      // Clone texture to allow independent UV manipulation per obstacle
      const clonedTexture = texture.clone()
      clonedTexture.needsUpdate = true
      
      const material = new THREE.SpriteMaterial({ 
        map: clonedTexture,
        transparent: true
      })
      
      this.sprite = new THREE.Sprite(material)
      this.sprite.scale.set(
        VISUAL_CONFIG.obstacle.scale.x, 
        VISUAL_CONFIG.obstacle.scale.y, 
        1
      )
      this.sprite.position.copy(position)
      this.sprite.position.y = 0.75 // Half height above road
      
      this.animator = new CharacterAnimator(
        this.spriteConfig.frameCount,
        VISUAL_CONFIG.obstacle.baseFrameRate
      )
      
      // Set initial UV coordinates for first frame
      this.updateSpriteFrame()
      
      scene.add(this.sprite)
    } else {
      // Fallback to box mesh (original crate)
      this.useFallback = true
      
      const geometry = new THREE.BoxGeometry(1.5, 1.5, 1.5)
      const material = new THREE.MeshStandardMaterial({ 
        color: VISUAL_CONFIG.fallback.obstacleColor 
      })
      this.mesh = new THREE.Mesh(geometry, material)
      this.mesh.position.copy(position)
      this.mesh.position.y = 0.75 // Half height above road
      
      scene.add(this.mesh)
    }
    
    // Update collision bounds to initial position
    this.updateCollisionBounds()
  }
  
  update(deltaTime: number, movementSpeed: number): void {
    if (this.animator && !this.useFallback) {
      // Sync animation speed with movement speed
      const baseSpeed = 0.3 // Base obstacle speed
      const speedMultiplier = movementSpeed / baseSpeed
      const adjustedFrameRate = VISUAL_CONFIG.obstacle.baseFrameRate * speedMultiplier
      this.animator.setFrameRate(adjustedFrameRate)
      
      this.animator.update(deltaTime)
      this.updateSpriteFrame()
    }
    this.updateCollisionBounds()
  }
  
  private updateSpriteFrame(): void {
    if (!this.sprite || !this.animator) return
    
    const material = this.sprite.material as THREE.SpriteMaterial
    const texture = material.map
    if (!texture) return
    
    const frameX = this.animator.currentFrame % this.spriteConfig.framesPerRow
    const totalRows = Math.ceil(this.spriteConfig.frameCount / this.spriteConfig.framesPerRow)
    const frameY = Math.floor(this.animator.currentFrame / this.spriteConfig.framesPerRow)
    
    const frameU = frameX / this.spriteConfig.framesPerRow
    const frameV = 1 - (frameY + 1) / totalRows
    
    texture.offset.set(frameU, frameV)
    texture.repeat.set(
      1 / this.spriteConfig.framesPerRow,
      1 / totalRows
    )
  }
  
  private updateCollisionBounds(): void {
    const pos = this.getPosition()
    const size = VISUAL_CONFIG.obstacle.collisionSize
    
    this.collisionBounds.min.set(
      pos.x - size.width / 2, 
      pos.y - size.height / 2, 
      pos.z - size.depth / 2
    )
    this.collisionBounds.max.set(
      pos.x + size.width / 2, 
      pos.y + size.height / 2, 
      pos.z + size.depth / 2
    )
  }
  
  getPosition(): THREE.Vector3 {
    if (this.sprite) {
      return this.sprite.position.clone()
    } else if (this.mesh) {
      return this.mesh.position.clone()
    }
    return new THREE.Vector3(0, 0.75, 0)
  }
  
  setPosition(x: number, y: number, z: number): void {
    if (this.sprite) {
      this.sprite.position.set(x, y, z)
    } else if (this.mesh) {
      this.mesh.position.set(x, y, z)
    }
    this.updateCollisionBounds()
  }
  
  getObject3D(): THREE.Object3D | null {
    return this.sprite || this.mesh
  }
  
  dispose(): void {
    if (this.sprite) {
      // Remove from parent scene if attached
      if (this.sprite.parent) {
        this.sprite.parent.remove(this.sprite)
      }
      const material = this.sprite.material as THREE.SpriteMaterial
      if (material.map) {
        material.map.dispose()
      }
      material.dispose()
      this.sprite = null
    }
    if (this.mesh) {
      // Remove from parent scene if attached
      if (this.mesh.parent) {
        this.mesh.parent.remove(this.mesh)
      }
      const geometry = this.mesh.geometry
      const material = this.mesh.material as THREE.Material
      geometry.dispose()
      material.dispose()
      this.mesh = null
    }
  }
}

// ============================================================================
// ATMOSPHERIC BACKGROUND SYSTEM
// ============================================================================

interface BackgroundSystem {
  layers: THREE.Mesh[]
  
  create(scene: THREE.Scene, textures: THREE.Texture[]): void
  update(cameraPosition: THREE.Vector3): void
  setOpacity(opacity: number): void
  handleResize(width: number, height: number): void
  dispose(): void
}

interface BackgroundConfig {
  width: number
  height: number
  positionZ: number
  positionY: number
  opacity: number
  parallaxEnabled: boolean
}

class AtmosphericBackground implements BackgroundSystem {
  layers: THREE.Mesh[] = []
  private config: BackgroundConfig
  private useFallback: boolean = false
  
  constructor(config?: Partial<BackgroundConfig>) {
    this.config = {
      width: 100,
      height: 60,
      positionZ: -80,
      positionY: 20,
      opacity: VISUAL_CONFIG.background.opacity,
      parallaxEnabled: VISUAL_CONFIG.background.parallaxEnabled,
      ...config
    }
  }
  
  create(scene: THREE.Scene, textures: THREE.Texture[]): void {
    // Clear any existing layers
    this.dispose()
    this.layers = []
    
    if (textures.length === 0 || textures.every(t => t === null)) {
      // Fallback: create solid color background plane
      this.useFallback = true
      this.createFallbackBackground(scene)
      return
    }
    
    this.useFallback = false
    
    // Create background plane geometry
    const bgGeometry = new THREE.PlaneGeometry(this.config.width, this.config.height)
    
    textures.forEach((texture, index) => {
      if (!texture) return
      
      const material = new THREE.MeshBasicMaterial({
        map: texture,
        transparent: true,
        opacity: this.config.opacity,
        depthWrite: false,
        side: THREE.DoubleSide
      })
      
      const plane = new THREE.Mesh(bgGeometry.clone(), material)
      
      // Position each layer at increasing depth behind the game scene
      plane.position.set(
        0, 
        this.config.positionY, 
        this.config.positionZ - (index * 20)
      )
      
      // Render behind everything else
      plane.renderOrder = -100 - index
      
      this.layers.push(plane)
      scene.add(plane)
    })
  }
  
  private createFallbackBackground(scene: THREE.Scene): void {
    // Create a simple gradient-like background using a solid color plane
    const bgGeometry = new THREE.PlaneGeometry(this.config.width, this.config.height)
    const material = new THREE.MeshBasicMaterial({
      color: VISUAL_CONFIG.fallback.backgroundColor,
      transparent: true,
      opacity: 0.9,
      depthWrite: false,
      side: THREE.DoubleSide
    })
    
    const plane = new THREE.Mesh(bgGeometry, material)
    plane.position.set(0, this.config.positionY, this.config.positionZ)
    plane.renderOrder = -100
    
    this.layers.push(plane)
    scene.add(plane)
  }
  
  update(cameraPosition: THREE.Vector3): void {
    if (!this.config.parallaxEnabled || this.useFallback) return
    
    // Apply parallax effect based on camera position
    this.layers.forEach((layer, index) => {
      const parallaxFactor = 0.1 * (index + 1)
      layer.position.x = cameraPosition.x * parallaxFactor
    })
  }
  
  setOpacity(opacity: number): void {
    this.config.opacity = Math.max(0, Math.min(1, opacity))
    
    this.layers.forEach(layer => {
      const material = layer.material as THREE.MeshBasicMaterial
      material.opacity = this.config.opacity
    })
  }
  
  handleResize(width: number, height: number): void {
    // Calculate aspect ratio to maintain proper scaling
    const aspectRatio = width / height
    
    // Scale background to cover viewport while maintaining aspect ratio
    // Use a base scale that ensures coverage
    const baseWidth = this.config.width
    const baseHeight = this.config.height
    
    // Calculate scale factors to ensure background covers the visible area
    // The background should be large enough to cover the camera's field of view
    const scaleX = Math.max(1, aspectRatio / (baseWidth / baseHeight))
    const scaleY = Math.max(1, (baseWidth / baseHeight) / aspectRatio)
    
    this.layers.forEach(layer => {
      // Apply responsive scaling while maintaining minimum coverage
      layer.scale.set(scaleX, scaleY, 1)
    })
  }
  
  getLayers(): THREE.Mesh[] {
    return this.layers
  }
  
  isUsingFallback(): boolean {
    return this.useFallback
  }
  
  getConfig(): BackgroundConfig {
    return { ...this.config }
  }
  
  dispose(): void {
    this.layers.forEach(layer => {
      const material = layer.material as THREE.MeshBasicMaterial
      if (material.map) {
        material.map.dispose()
      }
      material.dispose()
      layer.geometry.dispose()
      
      // Remove from parent scene if attached
      if (layer.parent) {
        layer.parent.remove(layer)
      }
    })
    this.layers = []
  }
}

// Template ref for the canvas container
const canvasContainer = ref<HTMLDivElement>()

// Keyboard state tracking
const keys = reactive({
  left: false,
  right: false
})

// Game constants
const ROAD_WIDTH = 10
const PLAYER_SPEED = 0.15
const PLAYER_MIN_X = -ROAD_WIDTH / 2
const PLAYER_MAX_X = ROAD_WIDTH / 2
const OBSTACLE_SPEED = 0.3
const SPAWN_Z = -50 // far ahead of player

// Difficulty configuration interface and implementation
interface DifficultyConfig {
  initialSpeed: number      // 0.3 (starting obstacle speed)
  maxSpeed: number         // 1.2 (maximum obstacle speed)
  initialSpawnRate: number // 60 frames between spawns
  minSpawnRate: number     // 20 frames between spawns
  scalingConstant: number  // 0.995 (must be between 0 and 1)
  progressionTime: number  // Time in seconds for full progression
}

interface DifficultyManager {
  currentObstacleSpeed: number
  currentSpawnRate: number
  gameTime: number
  
  update(deltaTime: number): void
  reset(): void
  getProgressionFactor(): number
}

class DifficultyController implements DifficultyManager {
  private config: DifficultyConfig
  
  currentObstacleSpeed: number
  currentSpawnRate: number
  gameTime: number = 0
  
  constructor(config?: Partial<DifficultyConfig>) {
    this.config = {
      initialSpeed: 0.3,
      maxSpeed: 1.2,
      initialSpawnRate: 60,
      minSpawnRate: 20,
      scalingConstant: 0.995,
      progressionTime: 120, // 2 minutes to reach max difficulty
      ...config
    }
    
    this.currentObstacleSpeed = this.config.initialSpeed
    this.currentSpawnRate = this.config.initialSpawnRate
  }
  
  update(deltaTime: number): void {
    this.gameTime += deltaTime
    
    // Exponential scaling: difficulty = 1 - C^t
    const progressionFactor = this.getProgressionFactor()
    
    // Scale obstacle speed with smooth transitions
    const speedRange = this.config.maxSpeed - this.config.initialSpeed
    const targetSpeed = this.config.initialSpeed + (speedRange * progressionFactor)
    
    // Smooth transition to prevent jarring changes (max 0.01 change per frame)
    const maxSpeedDelta = 0.01
    const speedDiff = targetSpeed - this.currentObstacleSpeed
    if (Math.abs(speedDiff) > maxSpeedDelta) {
      this.currentObstacleSpeed += Math.sign(speedDiff) * maxSpeedDelta
    } else {
      this.currentObstacleSpeed = targetSpeed
    }
    
    // Ensure speed doesn't exceed maximum
    this.currentObstacleSpeed = Math.min(this.currentObstacleSpeed, this.config.maxSpeed)
    
    // Scale spawn rate (lower = more frequent) with smooth transitions
    const spawnRange = this.config.initialSpawnRate - this.config.minSpawnRate
    const targetSpawnRate = this.config.initialSpawnRate - (spawnRange * progressionFactor)
    
    // Smooth transition to prevent jarring changes (max 0.5 change per frame)
    const maxSpawnDelta = 0.5
    const spawnDiff = targetSpawnRate - this.currentSpawnRate
    if (Math.abs(spawnDiff) > maxSpawnDelta) {
      this.currentSpawnRate += Math.sign(spawnDiff) * maxSpawnDelta
    } else {
      this.currentSpawnRate = targetSpawnRate
    }
    
    // Ensure spawn rate doesn't exceed minimum (fastest spawning)
    this.currentSpawnRate = Math.max(this.currentSpawnRate, this.config.minSpawnRate)
  }
  
  getProgressionFactor(): number {
    // Exponential progression: 1 - scalingConstant^gameTime
    // This creates a smooth curve that approaches 1.0 asymptotically
    return 1 - Math.pow(this.config.scalingConstant, this.gameTime)
  }
  
  reset(): void {
    this.gameTime = 0
    this.currentObstacleSpeed = this.config.initialSpeed
    this.currentSpawnRate = this.config.initialSpawnRate
  }
}

// Scoring system interface and implementation
interface ScoreSystem {
  currentScore: number
  distancePoints: number
  obstacleBonus: number
  obstaclesPassed: number
  
  updateDistance(deltaTime: number, gameSpeed: number): void
  addObstacleBonus(): void
  calculateTotalScore(): number
  reset(): void
}

class ScoreManager implements ScoreSystem {
  private readonly DISTANCE_MULTIPLIER = 1.0  // 1 point per unit
  private readonly OBSTACLE_BONUS = 10         // 10 points per obstacle
  
  currentScore: number = 0
  distancePoints: number = 0
  obstacleBonus: number = 0
  obstaclesPassed: number = 0
  
  updateDistance(deltaTime: number, gameSpeed: number = OBSTACLE_SPEED): void {
    // Convert game time to distance based on current speed
    // Using 60fps normalization for consistent distance calculation
    const distanceTraveled = gameSpeed * deltaTime * 60
    this.distancePoints += distanceTraveled * this.DISTANCE_MULTIPLIER
    this.currentScore = this.calculateTotalScore()
  }
  
  addObstacleBonus(): void {
    this.obstaclesPassed++
    this.obstacleBonus += this.OBSTACLE_BONUS
    this.currentScore = this.calculateTotalScore()
  }
  
  calculateTotalScore(): number {
    return Math.floor(this.distancePoints + this.obstacleBonus)
  }
  
  reset(): void {
    this.currentScore = 0
    this.distancePoints = 0
    this.obstacleBonus = 0
    this.obstaclesPassed = 0
  }
}

// Game state
const gameOver = ref(false)
const obstacles = ref<Array<ObstacleSprite>>([])
let spawnTimer = 0

// Distance tracking interface and implementation
interface DistanceTracker {
  totalDistance: number
  currentSpeed: number
  
  update(deltaTime: number): void
  getFormattedDistance(): string
  reset(): void
}

class DistanceCalculator implements DistanceTracker {
  totalDistance: number = 0
  currentSpeed: number = OBSTACLE_SPEED
  
  update(deltaTime: number): void {
    // Distance = speed × time (in game units)
    // Using 60fps normalization for consistent distance calculation
    const distanceIncrement = this.currentSpeed * deltaTime * 60
    this.totalDistance += distanceIncrement
  }
  
  getFormattedDistance(): string {
    if (this.totalDistance < 1000) {
      return `${Math.floor(this.totalDistance)}m`
    } else {
      return `${(this.totalDistance / 1000).toFixed(1)}km`
    }
  }
  
  reset(): void {
    this.totalDistance = 0
    this.currentSpeed = OBSTACLE_SPEED
  }
}

// High score storage interface and implementation
interface HighScoreStorage {
  loadHighScore(): number
  saveHighScore(score: number): boolean
  isNewRecord(score: number): boolean
}

class LocalStorageHighScore implements HighScoreStorage {
  private readonly STORAGE_KEY = 'venezuela-runner-high-score'
  
  loadHighScore(): number {
    try {
      const stored = localStorage.getItem(this.STORAGE_KEY)
      return stored ? parseInt(stored, 10) : 0
    } catch (error) {
      console.warn('Failed to load high score:', error)
      return 0
    }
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

// Restart system interface and implementation
interface RestartSystem {
  resetGameState(): void
  clearScene(): void
  resetPlayer(): void
  resetUI(): void
}

class GameRestarter implements RestartSystem {
  private scene: THREE.Scene
  private player: THREE.Mesh
  private getObstacles: () => Array<{ mesh: THREE.Mesh; speed: number; passed: boolean }>
  private scoreManager: ScoreManager
  private distanceTracker: DistanceCalculator
  private difficultyManager: DifficultyController
  private clock: THREE.Clock
  
  constructor(
    scene: THREE.Scene,
    player: THREE.Mesh,
    getObstacles: () => Array<{ mesh: THREE.Mesh; speed: number; passed: boolean }>,
    scoreManager: ScoreManager,
    distanceTracker: DistanceCalculator,
    difficultyManager: DifficultyController,
    clock: THREE.Clock
  ) {
    this.scene = scene
    this.player = player
    this.getObstacles = getObstacles
    this.scoreManager = scoreManager
    this.distanceTracker = distanceTracker
    this.difficultyManager = difficultyManager
    this.clock = clock
  }
  
  resetGameState(): void {
    // Reset game over state
    gameOver.value = false
    spawnTimer = 0
    
    // Reset all managers
    this.scoreManager.reset()
    this.distanceTracker.reset()
    this.difficultyManager.reset()
    
    // Reset keyboard state
    keys.left = false
    keys.right = false
    
    // Restart clock
    this.clock.start()
  }
  
  clearScene(): void {
    // Get current obstacles array
    const currentObstacles = this.getObstacles()
    
    // Remove all obstacles from Three.js scene
    // Note: Don't dispose geometry/material as they are shared and reused
    currentObstacles.forEach(obstacle => {
      this.scene.remove(obstacle.mesh)
    })
    // Clear obstacles array by resetting the ref
    obstacles.value = []
  }
  
  resetPlayer(): void {
    // Reset player position to starting location
    if (this.player) {
      this.player.position.set(0, 1, 0)
    }
  }
  
  resetUI(): void {
    // Reset UI values
    currentScore.value = 0
    currentDistance.value = '0m'
    // Note: highScore.value is not reset as it should persist across games
    isNewRecord.value = false
    showRestartButton.value = false
  }
  
  restart(): void {
    this.resetGameState()
    this.clearScene()
    this.resetPlayer()
    this.resetUI()
  }
}

// Initialize scoring, distance tracking, difficulty systems, and high score storage
const scoreManager = new ScoreManager()
const distanceTracker = new DistanceCalculator()
const difficultyManager = new DifficultyController()
const highScoreStorage = new LocalStorageHighScore()
const currentScore = ref(0)
const currentDistance = ref('0m')
const highScore = ref(0)
const isNewRecord = ref(false)
const showRestartButton = ref(false)

// Three.js objects
let scene: THREE.Scene
let camera: THREE.PerspectiveCamera
let renderer: THREE.WebGLRenderer
let player: THREE.Mesh
let playerSprite: PlayerSprite | null = null
let atmosphericBackground: AtmosphericBackground | null = null
let clock: THREE.Clock

// Obstacle geometry and material (reused for all obstacles)
let crateGeometry: THREE.BoxGeometry
let crateMaterial: THREE.MeshStandardMaterial

// Keyboard event handlers
function onKeyDown(event: KeyboardEvent) {
  if (gameOver.value) return // Skip input processing when game over
  
  if (event.key === 'a' || event.key === 'A') {
    keys.left = true
  }
  if (event.key === 'd' || event.key === 'D') {
    keys.right = true
  }
}

function onKeyUp(event: KeyboardEvent) {
  if (gameOver.value) return // Skip input processing when game over
  
  if (event.key === 'a' || event.key === 'A') {
    keys.left = false
  }
  if (event.key === 'd' || event.key === 'D') {
    keys.right = false
  }
}

// Get responsive canvas dimensions
function getCanvasDimensions() {
  const container = canvasContainer.value
  if (!container) return { width: window.innerWidth, height: window.innerHeight }
  
  const rect = container.getBoundingClientRect()
  return { width: rect.width, height: rect.height }
}

// Initialize Three.js scene
function initScene() {
  // Create scene
  scene = new THREE.Scene()
  
  // Initialize clock for delta time calculation
  clock = new THREE.Clock()
  
  // Get responsive dimensions
  const { width, height } = getCanvasDimensions()
  const aspect = width / height
  
  // Create camera with perspective projection
  camera = new THREE.PerspectiveCamera(75, aspect, 0.1, 1000)
  
  // Position camera behind and above player, looking forward
  camera.position.set(0, 5, 10)
  camera.lookAt(0, 0, -10)
  
  // Create WebGL renderer with antialiasing
  renderer = new THREE.WebGLRenderer({ antialias: true })
  renderer.setSize(width, height)
  renderer.setClearColor(0x87CEEB) // Sky blue background
  
  // Add ambient lighting for general illumination
  const ambientLight = new THREE.AmbientLight(0x404040, 0.6) // Soft white light
  scene.add(ambientLight)
  
  // Add directional lighting for shadows and depth
  const directionalLight = new THREE.DirectionalLight(0xffffff, 0.8)
  directionalLight.position.set(10, 10, 5)
  directionalLight.castShadow = true
  scene.add(directionalLight)
  
  // Create road mesh - gray plane geometry
  const roadWidth = 10
  const roadLength = 200
  const roadGeometry = new THREE.PlaneGeometry(roadWidth, roadLength)
  const roadMaterial = new THREE.MeshStandardMaterial({ color: 0x333333 }) // Gray color
  const road = new THREE.Mesh(roadGeometry, roadMaterial)
  
  // Position road beneath player, extending forward
  road.rotation.x = -Math.PI / 2  // Rotate to lay flat (horizontal)
  road.position.set(0, 0, -50)    // Center horizontally, extend forward
  scene.add(road)
  
  // Create player using PlayerSprite class (with fallback support)
  playerSprite = new PlayerSprite()
  const playerTexture = assetLoader.getTexture(VISUAL_CONFIG.player.spriteSheet) || null
  playerSprite.create(scene, playerTexture)
  
  // Get the underlying mesh/sprite for collision detection compatibility
  const playerObject = playerSprite.getObject3D()
  if (playerObject instanceof THREE.Mesh) {
    player = playerObject
  } else {
    // Create a dummy mesh for collision detection when using sprite
    // The actual collision uses playerSprite.collisionBounds
    const playerGeometry = new THREE.CylinderGeometry(0.5, 0.5, 2, 16)
    const playerMaterial = new THREE.MeshStandardMaterial({ 
      color: VISUAL_CONFIG.fallback.playerColor,
      visible: false // Hidden, only used for collision bounds reference
    })
    player = new THREE.Mesh(playerGeometry, playerMaterial)
    player.position.copy(playerSprite.getPosition())
  }
  
  // Initialize obstacle geometry and material (reused for performance)
  crateGeometry = new THREE.BoxGeometry(1.5, 1.5, 1.5)
  crateMaterial = new THREE.MeshStandardMaterial({ color: 0x8B4513 }) // Brown/wooden color
  
  // Initialize atmospheric background
  atmosphericBackground = new AtmosphericBackground()
  const backgroundTextures: THREE.Texture[] = VISUAL_CONFIG.background.images
    .map(url => assetLoader.getTexture(url))
    .filter((texture): texture is THREE.Texture => texture !== undefined)
  atmosphericBackground.create(scene, backgroundTextures)
  atmosphericBackground.handleResize(width, height)
  
  // Attach renderer to DOM
  if (canvasContainer.value) {
    canvasContainer.value.appendChild(renderer.domElement)
  }
  
  // Start render loop
  animate()
}

// Animation/render loop
function animate() {
  requestAnimationFrame(animate)
  
  if (gameOver.value) return
  
  // Get delta time for frame-rate independent updates
  const deltaTime = clock.getDelta()
  
  // Update difficulty progression
  difficultyManager.update(deltaTime)
  
  // Update distance tracking with current speed
  distanceTracker.currentSpeed = difficultyManager.currentObstacleSpeed
  distanceTracker.update(deltaTime)
  currentDistance.value = distanceTracker.getFormattedDistance()
  
  // Update score based on distance traveled with current speed
  scoreManager.updateDistance(deltaTime, difficultyManager.currentObstacleSpeed)
  currentScore.value = scoreManager.currentScore
  
  // Update player position based on keyboard input
  if (player) {
    if (keys.left) {
      player.position.x = Math.max(player.position.x - PLAYER_SPEED, PLAYER_MIN_X)
    }
    if (keys.right) {
      player.position.x = Math.min(player.position.x + PLAYER_SPEED, PLAYER_MAX_X)
    }
    
    // Sync playerSprite position with player mesh and update animation
    if (playerSprite) {
      playerSprite.setPosition(player.position.x, player.position.y, player.position.z)
      playerSprite.update(deltaTime)
    }
  }
  
  // Update atmospheric background (parallax effect)
  if (atmosphericBackground && camera) {
    atmosphericBackground.update(camera.position)
  }
  
  // Spawn obstacles at dynamic intervals based on difficulty
  spawnTimer++
  if (spawnTimer >= difficultyManager.currentSpawnRate) {
    spawnObstacle()
    spawnTimer = 0
  }
  
  // Move obstacles toward player with dynamic speed and update animations
  // Sync all obstacle speeds with current difficulty for consistent gameplay
  const currentSpeed = difficultyManager.currentObstacleSpeed
  for (const obstacle of obstacles.value) {
    // Update obstacle speed to match current difficulty (ensures all obstacles move at same speed)
    obstacle.speed = currentSpeed
    
    const pos = obstacle.getPosition()
    obstacle.setPosition(pos.x, pos.y, pos.z + obstacle.speed)
    
    // Update animation with current movement speed for synchronized animation
    obstacle.update(deltaTime, currentSpeed)
  }
  
  // Check for passed obstacles and award bonus points
  obstacles.value.forEach(obstacle => {
    const obsPos = obstacle.getPosition()
    if (obsPos.z > player.position.z && !obstacle.passed) {
      obstacle.passed = true
      scoreManager.addObstacleBonus()
      currentScore.value = scoreManager.currentScore
    }
  })
  
  // Remove obstacles that pass behind player (cleanup)
  obstacles.value = obstacles.value.filter(obstacle => {
    const obsPos = obstacle.getPosition()
    if (obsPos.z > 10) { // Passed behind player
      const obj = obstacle.getObject3D()
      if (obj) scene.remove(obj) // Remove from scene
      obstacle.dispose() // Clean up resources
      return false // Remove from array
    }
    return true // Keep in array
  })
  
  // Check collisions between player and all obstacles
  for (const obstacle of obstacles.value) {
    if (checkCollisionWithObstacle(obstacle)) {
      handleGameOver()
      return // Stop game loop
    }
  }
  
  renderer.render(scene, camera)
}

// Handle window resize
function onWindowResize() {
  if (!camera || !renderer) return
  
  // Get new responsive dimensions
  const { width, height } = getCanvasDimensions()
  
  // Update camera aspect ratio
  camera.aspect = width / height
  camera.updateProjectionMatrix()
  
  // Update renderer size
  renderer.setSize(width, height)
  
  // Update background responsive scaling
  if (atmosphericBackground) {
    atmosphericBackground.handleResize(width, height)
  }
}

// Collision detection using Three.js Box3 for bounding box intersection
function checkCollision(player: THREE.Mesh, obstacle: THREE.Mesh): boolean {
  // Create bounding boxes for both objects
  const playerBox = new THREE.Box3().setFromObject(player)
  const obstacleBox = new THREE.Box3().setFromObject(obstacle)
  
  // Check if bounding boxes intersect
  return playerBox.intersectsBox(obstacleBox)
}

// Collision detection for ObstacleSprite using pre-computed collision bounds
function checkCollisionWithObstacle(obstacle: ObstacleCharacter): boolean {
  if (!playerSprite) return false
  
  // Use pre-computed collision bounds from both player and obstacle sprites
  return playerSprite.collisionBounds.intersectsBox(obstacle.collisionBounds)
}

// Spawn obstacle at random X position within road bounds
function spawnObstacle() {
  // Calculate safe spawn positions to ensure navigable gaps
  const obstacleWidth = 1.5 // Box geometry width
  const playerWidth = 1.0 // Player cylinder diameter
  const safeGap = playerWidth + 0.5 // Minimum gap for navigation
  
  // Define safe spawn zones within road bounds
  const roadHalfWidth = ROAD_WIDTH / 2
  const maxSafeX = roadHalfWidth - obstacleWidth / 2
  const minSafeX = -maxSafeX
  
  // Ensure there's always a navigable path by limiting spawn density
  // Check if there are recent obstacles in similar X positions
  const recentObstacles = obstacles.value.filter(obs => {
    const obsPos = obs.getPosition()
    return obsPos.z < SPAWN_Z + 20 && obsPos.z > SPAWN_Z - 20
  })
  
  let randomX: number
  let attempts = 0
  const maxAttempts = 10
  
  do {
    randomX = minSafeX + Math.random() * (maxSafeX - minSafeX)
    attempts++
    
    // Check if this position conflicts with recent obstacles
    const hasConflict = recentObstacles.some(obs => 
      Math.abs(obs.getPosition().x - randomX) < safeGap
    )
    
    if (!hasConflict || attempts >= maxAttempts) break
  } while (attempts < maxAttempts)
  
  // Create ObstacleSprite with texture (or fallback)
  const obstacleSprite = new ObstacleSprite()
  const obstacleTexture = assetLoader.getTexture(VISUAL_CONFIG.obstacle.spriteSheet) || null
  const spawnPosition = new THREE.Vector3(randomX, 0.75, SPAWN_Z)
  
  obstacleSprite.create(scene, obstacleTexture, spawnPosition)
  obstacleSprite.speed = difficultyManager.currentObstacleSpeed
  
  obstacles.value.push(obstacleSprite)
}

// Component lifecycle
onMounted(async () => {
  // Load high score from localStorage
  highScore.value = highScoreStorage.loadHighScore()
  
  // Load visual assets (with fallback support)
  await assetLoader.loadAllAssets()
  
  initScene()
  window.addEventListener('resize', onWindowResize)
  window.addEventListener('keydown', onKeyDown)
  window.addEventListener('keyup', onKeyUp)
})

onUnmounted(() => {
  window.removeEventListener('resize', onWindowResize)
  window.removeEventListener('keydown', onKeyDown)
  window.removeEventListener('keyup', onKeyUp)
  
  // Clean up Three.js resources
  if (renderer) {
    renderer.dispose()
  }
  
  // Clean up playerSprite resources
  if (playerSprite) {
    playerSprite.dispose()
  }
  
  // Clean up atmospheric background resources
  if (atmosphericBackground) {
    atmosphericBackground.dispose()
  }
  
  // Clean up obstacle sprites
  obstacles.value.forEach(obstacle => {
    obstacle.dispose()
  })
  
  // Clean up asset loader resources
  assetLoader.dispose()
})

// Handle game over and high score checking
function handleGameOver() {
  gameOver.value = true
  
  // Get final score
  const finalScore = scoreManager.calculateTotalScore()
  
  // Check for new high score
  if (highScoreStorage.isNewRecord(finalScore)) {
    // Save new high score
    if (highScoreStorage.saveHighScore(finalScore)) {
      highScore.value = finalScore
      isNewRecord.value = true
    }
  }
  
  // Show restart button after a delay
  setTimeout(() => {
    showRestartButton.value = true
  }, 1000) // 1 second delay as specified in design
}

// Restart game function
function restartGame() {
  // Remove all obstacle sprites from scene and dispose resources
  for (const obstacle of obstacles.value) {
    const obj = obstacle.getObject3D()
    if (obj && scene) {
      scene.remove(obj)
    }
    obstacle.dispose()
  }
  
  // Clear obstacles array
  obstacles.value = []
  
  // Reset player position
  player.position.set(0, 1, 0)
  
  // Reset playerSprite position if it exists
  if (playerSprite) {
    playerSprite.setPosition(0, 1, 0)
    if (playerSprite.animator) {
      playerSprite.animator.reset()
    }
  }
  
  // Reset game state
  gameOver.value = false
  spawnTimer = 0
  
  // Reset all managers
  scoreManager.reset()
  distanceTracker.reset()
  difficultyManager.reset()
  
  // Reset keyboard state
  keys.left = false
  keys.right = false
  
  // Reset UI
  currentScore.value = 0
  currentDistance.value = '0m'
  isNewRecord.value = false
  showRestartButton.value = false
  
  // Restart clock
  clock.start()
}
</script>

<template>
  <div class="app-container">
    <div ref="canvasContainer" class="game-container"></div>
    
    <!-- Score Display -->
    <div v-if="!gameOver" class="score-display">
      <div class="score-label">Score</div>
      <div class="score-value">{{ currentScore }}</div>
      <div class="distance-label">Distance</div>
      <div class="distance-value">{{ currentDistance }}</div>
    </div>
    
    <!-- High Score Display -->
    <div v-if="!gameOver" class="high-score-display">
      <div class="score-label">Best</div>
      <div class="score-value">{{ highScore }}</div>
    </div>
    
    <!-- Game Over Overlay -->
    <div v-if="gameOver" class="game-over-overlay">
      <div class="game-over-content">
        <div class="captured-text">CAPTURED</div>
        <div v-if="isNewRecord" class="new-record">NEW RECORD!</div>
        <div class="final-score">
          <div class="score-breakdown">
            <div>Distance: {{ Math.floor(scoreManager.distancePoints) }}</div>
            <div>Obstacles: {{ scoreManager.obstaclesPassed }} × 10 = {{ scoreManager.obstacleBonus }}</div>
            <div class="total-score">Total: {{ currentScore }}</div>
          </div>
        </div>
        <button 
          v-if="showRestartButton" 
          @click="restartGame"
          class="restart-button"
        >
          Try Again
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* Reset any parent container constraints */
:global(#app) {
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
  width: 100dvw !important;
  height: 100dvh !important;
  overflow: hidden !important;
}

:global(body) {
  margin: 0 !important;
  padding: 0 !important;
  overflow: hidden !important;
  width: 100dvw !important;
  height: 100dvh !important;
}

:global(html) {
  margin: 0 !important;
  padding: 0 !important;
  overflow: hidden !important;
  width: 100dvw !important;
  height: 100dvh !important;
}

/* Mobile-first responsive design */
.app-container {
  width: 100dvw;
  height: 100dvh;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: #000;
  margin: 0;
  padding: 0;
  overflow: hidden;
  position: fixed;
  top: 0;
  left: 0;
}

.game-container {
  /* Mobile-first: portrait aspect ratio for mobile devices */
  width: 100dvw;
  height: 100dvh;
  max-width: 100dvw;
  max-height: 100dvh;
  
  /* Mobile-first portrait aspect ratio */
  aspect-ratio: 9/16;
  
  /* Center the game frame */
  display: flex;
  justify-content: center;
  align-items: center;
  
  overflow: hidden;
  margin: 0;
  padding: 0;
  
  /* Ensure canvas fills container */
  position: relative;
}

.game-container canvas {
  width: 100% !important;
  height: 100% !important;
  object-fit: contain;
  display: block;
}

/* Tablet and larger screens */
@media (min-width: 768px) {
  .game-container {
    /* Constrain size on larger screens while maintaining portrait aspect ratio */
    width: min(60dvw, calc(90dvh * 9/16));
    height: min(90dvh, calc(60dvw * 16/9));
    max-width: 600px;
    max-height: 1067px; /* 600 * 16/9 */
    
    /* Add subtle border for desktop */
    border: 2px solid #333;
    border-radius: 12px;
    overflow: hidden;
  }
}

/* Desktop and ultra-wide screens */
@media (min-width: 1200px) {
  .game-container {
    /* Further constraints for very large screens - keep it phone-like */
    width: min(50dvw, calc(80dvh * 9/16));
    height: min(80dvh, calc(50dvw * 16/9));
    max-width: 500px;
    max-height: 889px; /* 500 * 16/9 */
  }
}

/* Portrait orientation adjustments (natural for mobile) */
@media (orientation: portrait) {
  .game-container {
    /* On portrait, use full width and maintain aspect ratio */
    width: 100dvw;
    height: calc(100dvw * 16/9);
    max-height: 100dvh;
  }
}

/* Landscape orientation adjustments (tablets/desktop) */
@media (orientation: landscape) {
  .game-container {
    /* On landscape, prioritize height and maintain portrait game aspect */
    width: calc(90dvh * 9/16);
    height: 90dvh;
    max-width: 60dvw;
  }
}

/* Very small screens (phones in portrait) - optimal experience */
@media (max-width: 480px) and (orientation: portrait) {
  .game-container {
    width: 100dvw;
    height: 100dvh;
    /* Let it fill the entire screen on small phones */
  }
}

.game-over-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100dvw;
  height: 100dvh;
  background-color: rgba(0, 0, 0, 0.8);
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.game-over-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  padding: 2rem;
  max-width: 90vw;
}

.captured-text {
  /* Responsive font sizing */
  font-size: clamp(2rem, 8vw, 4rem);
  font-weight: bold;
  color: #ff0000;
  text-align: center;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.8);
  font-family: 'Arial', sans-serif;
  
  /* Ensure text is readable on all screen sizes */
  padding: 1rem;
  max-width: 90vw;
  word-wrap: break-word;
  margin-bottom: 1rem;
}

.new-record {
  font-size: clamp(1.2rem, 5vw, 2.5rem);
  font-weight: bold;
  color: #00ff00;
  text-align: center;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.8);
  font-family: 'Arial', sans-serif;
  margin-bottom: 1rem;
  animation: pulse 1s infinite;
}

@keyframes pulse {
  0% { opacity: 1; }
  50% { opacity: 0.7; }
  100% { opacity: 1; }
}

.final-score {
  font-size: clamp(1rem, 4vw, 2rem);
  font-weight: bold;
  color: #ffffff;
  text-align: center;
  text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.8);
  font-family: 'Arial', sans-serif;
  margin-bottom: 2rem;
}

.score-breakdown {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.total-score {
  font-size: 1.2em;
  color: #ffff00;
  border-top: 1px solid #666;
  padding-top: 0.5rem;
  margin-top: 0.5rem;
}

.restart-button {
  font-size: clamp(1rem, 4vw, 1.5rem);
  font-weight: bold;
  color: #ffffff;
  background-color: #ff0000;
  border: none;
  border-radius: 8px;
  padding: 12px 24px;
  cursor: pointer;
  font-family: 'Arial', sans-serif;
  text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.8);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.3);
  transition: all 0.2s ease;
}

.restart-button:hover {
  background-color: #cc0000;
  transform: translateY(-2px);
  box-shadow: 0 6px 12px rgba(0, 0, 0, 0.4);
}

.restart-button:active {
  transform: translateY(0);
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
}

.score-display {
  position: fixed;
  top: 20px;
  left: 20px;
  z-index: 100;
  background-color: rgba(0, 0, 0, 0.7);
  padding: 10px 15px;
  border-radius: 8px;
  color: white;
  font-family: 'Arial', sans-serif;
  font-weight: bold;
}

.high-score-display {
  position: fixed;
  top: 20px;
  right: 20px;
  z-index: 100;
  background-color: rgba(0, 0, 0, 0.7);
  padding: 10px 15px;
  border-radius: 8px;
  color: white;
  font-family: 'Arial', sans-serif;
  font-weight: bold;
}

.score-label {
  font-size: 0.8rem;
  color: #cccccc;
  margin-bottom: 2px;
}

.score-value {
  font-size: 1.2rem;
  color: #ffffff;
  margin-bottom: 8px;
}

.distance-label {
  font-size: 0.8rem;
  color: #cccccc;
  margin-bottom: 2px;
}

.distance-value {
  font-size: 1rem;
  color: #ffffff;
}

/* High DPI display optimizations */
@media (-webkit-min-device-pixel-ratio: 2), (min-resolution: 192dpi) {
  .game-container canvas {
    image-rendering: -webkit-optimize-contrast;
    image-rendering: crisp-edges;
  }
}
</style>
