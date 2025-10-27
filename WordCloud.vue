<template>
  <div class="word-cloud-container">
    <canvas ref="canvasRef"></canvas>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount } from 'vue'
import * as THREE from 'three'
import { TrackballControls } from 'three/examples/jsm/controls/TrackballControls.js'
import { TextGeometry } from 'three/examples/jsm/geometries/TextGeometry.js'
import { FontLoader } from 'three/examples/jsm/loaders/FontLoader.js'
import { EffectComposer } from 'three/examples/jsm/postprocessing/EffectComposer.js'
import { RenderPass } from 'three/examples/jsm/postprocessing/RenderPass.js'
import { BokehPass } from 'three/examples/jsm/postprocessing/BokehPass.js'

const canvasRef = ref<HTMLCanvasElement | null>(null)

// Emit for topic selection
const emit = defineEmits<{
  topicSelected: [topic: string]
}>()

let scene: THREE.Scene
let camera: THREE.PerspectiveCamera
let renderer: THREE.WebGLRenderer
let composer: EffectComposer
let renderPass: RenderPass
let bokehPass: BokehPass
let controls: TrackballControls
let animationId: number
let controlCamera: THREE.PerspectiveCamera  // Dummy camera for controls
let rotationQuaternion: THREE.Quaternion = new THREE.Quaternion()  // Tracks the rotation
let gradientMesh: THREE.Mesh
const GRADIENT_Z = -50

type WordData = {
  mesh: THREE.Mesh
  targetColor: THREE.Color
  occlusionValue: number
  sphericalPosition: THREE.Spherical
  baseRadius: number
  hoverProxy: THREE.Mesh
  word: string
}

let words: WordData[] = []
let hoveredWord: WordData | null = null

// Click vs drag detection
let mouseDownPos = { x: 0, y: 0 }
let mouseUpPos = { x: 0, y: 0 }
const CLICK_THRESHOLD = 5 // pixels - if mouse moves less than this, it's a click

// Auto-rotation after inactivity
let lastInteractionTime = Date.now()
const AUTO_ROTATE_DELAY = 5000 // 5 seconds
const AUTO_ROTATE_SPEED = 0.25 // radians/second (~14.3°/s)

// Clock for time-based animation
const clock = new THREE.Clock()

// Drift config (for wandering auto-rotation)
const DRIFT_UPDATE_INTERVAL = 2.5   // seconds between new drift targets
const DRIFT_AXIS_JITTER_Y  = 0.20   // how much the axis can deviate on Y
const DRIFT_AXIS_JITTER_XZ = 0.12   // how much on X/Z (tilt)
const DRIFT_AXIS_LERP      = 0.08   // how fast we ease to new axis (per second)
const DRIFT_SPEED_LERP     = 0.10   // how fast we ease to new speed (per second)
const SPEED_MIN_FACTOR     = 0.6    // min speed relative to AUTO_ROTATE_SPEED
const SPEED_MAX_FACTOR     = 1.4    // max speed relative to AUTO_ROTATE_SPEED

let driftTimer   = 0
let currentAxis  = new THREE.Vector3(0, 1, 0)
let targetAxis   = new THREE.Vector3(0, 1, 0)
let currentSpeed = AUTO_ROTATE_SPEED
let targetSpeed  = AUTO_ROTATE_SPEED

function pickNewDriftTargets() {
  // axis stays close to Y, with small random tilt on X/Z
  targetAxis.set(
    (Math.random() - 0.5) * DRIFT_AXIS_JITTER_XZ,
    1 + (Math.random() - 0.5) * DRIFT_AXIS_JITTER_Y,
    (Math.random() - 0.5) * DRIFT_AXIS_JITTER_XZ
  ).normalize()

  const factor = THREE.MathUtils.clamp(
    1 + (Math.random() - 0.5) * 0.8,   // ±40%
    SPEED_MIN_FACTOR,
    SPEED_MAX_FACTOR
  )
  targetSpeed = AUTO_ROTATE_SPEED * factor
}

// Distance-based fade constants
const FADE_FALLOFF = 6   // smaller = faster fade after the nearest words
const MIN_OPACITY = 0.18 // low cap for background words

// Depth-of-Field constants
const DOF = { 
  aperture: 0.00035,  // typical range ~0.0001..0.002
  maxblur: 0.01,      // small cap so blur stays subtle
  focusOffset: 0 
}

// Word to topic mapping - expanded with subtopics to avoid repetition
const wordToTopicMap: Record<string, string> = {
  // Energy Consumption Analysis
  'Consumption': 'Energy Consumption Analysis',
  'Energy': 'Energy Consumption Analysis',
  'Monthly': 'Energy Consumption Analysis',
  'Peak': 'Energy Consumption Analysis',
  'Trends': 'Energy Consumption Analysis',
  'Sites': 'Energy Consumption Analysis',
  
  // Cost Optimization
  'Cost': 'Cost Optimization',
  'Optimization': 'Cost Optimization',
  'Bills': 'Cost Optimization',
  'Tariff': 'Cost Optimization',
  'Budget': 'Cost Optimization',
  'Savings': 'Cost Optimization',
  
  // Equipment Performance
  'Equipment': 'Equipment Performance',
  'Performance': 'Equipment Performance',
  'Efficiency': 'Equipment Performance',
  'Maintenance': 'Equipment Performance',
  'Load': 'Equipment Performance',
  
  // Sustainability & Reporting
  'Sustainability': 'Sustainability & Reporting',
  'Reporting': 'Sustainability & Reporting',
  'Carbon': 'Sustainability & Reporting',
  'Renewable': 'Sustainability & Reporting',
  'Green': 'Sustainability & Reporting',
  'Footprint': 'Sustainability & Reporting',
  
  // Alerts & Monitoring
  'Alerts': 'Alerts & Monitoring',
  'Monitoring': 'Alerts & Monitoring',
  'Anomaly': 'Alerts & Monitoring',
  'Threshold': 'Alerts & Monitoring',
  'Realtime': 'Alerts & Monitoring',
  'KPIs': 'Alerts & Monitoring',
  
  // Opportunities
  'Opportunities': 'Opportunities',
  'Initiatives': 'Opportunities',
  
  // Reports Generation
  'Reports': 'Reports Generation',
  'Climate': 'Reports Generation',
  'Analysis': 'Reports Generation',
  'Benchmarking': 'Reports Generation',
  'Dashboard': 'Reports Generation',
  'Emissions': 'Reports Generation'
}

// Track used words to ensure no repetition
const usedWords = new Set<string>()

// Generate random words from the topic map without repetition
const generateWord = (): string => {
  const availableWords = Object.keys(wordToTopicMap).filter(w => !usedWords.has(w))
  
  // If all words used, reset
  if (availableWords.length === 0) {
    usedWords.clear()
    return generateWord()
  }
  
  const word = availableWords[Math.floor(Math.random() * availableWords.length)]
  usedWords.add(word)
  return word
}

// Update word positions when window resizes (just triggers recalculation in next frame)
const updateWordPositions = () => {
  // The positions will be updated in the next animate frame
  // This function exists for future extensions if needed
}

const createWordCloud = (font: any, count: number = 8, radius: number = 20) => {
  // Clear used words to ensure no repetition in this word cloud
  usedWords.clear()
  
  const spherical = new THREE.Spherical()
  const phiSpan = Math.PI / (count + 1)
  const thetaSpan = (Math.PI * 2) / count
  
  // Calculate aspect ratio for ellipsoid shape
  const aspectRatio = window.innerWidth / window.innerHeight
  
  for (let i = 1; i < count + 1; i++) {
    for (let j = 0; j < count; j++) {
      // Store spherical coordinates
      const phi = phiSpan * i
      const theta = thetaSpan * j
      const storedSpherical = new THREE.Spherical(1, phi, theta)  // radius = 1 (normalized)
      
      // Calculate initial position
      const position = new THREE.Vector3().setFromSpherical(
        spherical.set(radius, phi, theta)
      )
      
      // Transform sphere into ellipsoid based on screen orientation
      if (aspectRatio > 1) {
        // Landscape: stretch horizontally (wider ellipsoid)
        position.x *= aspectRatio * 0.8
        position.y *= 0.6
      } else {
        // Portrait: stretch vertically (taller ellipsoid)
        position.x *= 0.6
        position.y *= (1 / aspectRatio) * 0.8
      }
      
      const word = generateWord()
      
      // Create text geometry
      const textGeometry = new TextGeometry(word, {
        font: font,
        size: 2.5,
        depth: 0.2,
        curveSegments: 12,
        bevelEnabled: false
      })
      
      textGeometry.center()
      textGeometry.computeBoundingBox()
      const bb = textGeometry.boundingBox!
      const w = (bb.max.x - bb.min.x) * 1.05
      const h = (bb.max.y - bb.min.y) * 1.15
      const d = Math.max(0.4, (bb.max.z - bb.min.z) + 0.2)
      
      const textMaterial = new THREE.MeshBasicMaterial({
        color: 0xffffff,
        toneMapped: false,
        transparent: false,  // opaque by default
        depthWrite: true     // write depth so it occludes others
      })
      
      const mesh = new THREE.Mesh(textGeometry, textMaterial)
      mesh.position.copy(position)
      mesh.layers.set(0)         // scene pass (with DoF)
      
      // Create a proxy box that covers the word's area for hover detection
      const proxyGeom = new THREE.BoxGeometry(w, h, d)
      const proxyMat = new THREE.MeshBasicMaterial({ color: 0x00ff00 })
      const hoverProxy = new THREE.Mesh(proxyGeom, proxyMat)
      hoverProxy.layers.set(2)        // picking only
      hoverProxy.userData.word = mesh // backref
      mesh.add(hoverProxy)
      
      // Make text face the camera (billboard effect will be done in animation)
      const wordData: WordData = {
        mesh,
        targetColor: new THREE.Color(0xffffff),
        occlusionValue: 0,
        sphericalPosition: storedSpherical,
        baseRadius: radius,
        hoverProxy,
        word
      }
      
      words.push(wordData)
      scene.add(mesh)
      
      // Add interactivity
      mesh.userData = { wordData }
    }
  }
}

const onMouseMove = (event: MouseEvent) => {
  if (!canvasRef.value) return
  lastInteractionTime = Date.now()
  // also gently re-center drift toward Y when the user interacts
  targetAxis.set(0, 1, 0)
  
  // keep transforms fresh for accurate picking
  scene.updateMatrixWorld(true)
  camera.updateMatrixWorld(true)
  controlCamera.updateMatrixWorld(true)
  
  const rect = canvasRef.value.getBoundingClientRect()
  const mouse = new THREE.Vector2(
    ((event.clientX - rect.left) / rect.width) * 2 - 1,
    -((event.clientY - rect.top) / rect.height) * 2 + 1
  )
  
  const raycaster = new THREE.Raycaster()
  raycaster.setFromCamera(mouse, camera)
  raycaster.layers.set(2) // pick proxies only
  
  const hits = raycaster.intersectObjects(words.map(w => w.hoverProxy), false)
  
  // reset color + hovered reference
  words.forEach(w => w.targetColor.setHex(0xffffff))
  let newHovered: WordData | null = null
  
  if (hits.length > 0) {
    const proxy = hits[0].object as THREE.Mesh
    const wordMesh = proxy.userData.word as THREE.Mesh
    if (wordMesh?.userData?.wordData) {
      newHovered = wordMesh.userData.wordData as WordData
      newHovered.targetColor.setHex(0x2196f3)
      canvasRef.value!.style.cursor = 'pointer'
    }
  } else {
    canvasRef.value!.style.cursor = 'auto'
  }
  
  // move hovered word to overlay layer 3; others back to layer 0
  if (newHovered !== hoveredWord) {
    if (hoveredWord) hoveredWord.mesh.layers.set(0)
    hoveredWord = newHovered
    if (hoveredWord) hoveredWord.mesh.layers.set(3)
  }
}

const onMouseDown = (event: MouseEvent) => {
  mouseDownPos = { x: event.clientX, y: event.clientY }
  // Reset interaction timer
  lastInteractionTime = Date.now()
  // also gently re-center drift toward Y when the user interacts
  targetAxis.set(0, 1, 0)
}

const onClick = (event: MouseEvent) => {
  if (!canvasRef.value) return
  
  // Check if this was a drag or a click
  mouseUpPos = { x: event.clientX, y: event.clientY }
  const distance = Math.sqrt(
    Math.pow(mouseUpPos.x - mouseDownPos.x, 2) + 
    Math.pow(mouseUpPos.y - mouseDownPos.y, 2)
  )
  
  // If mouse moved more than threshold, it was a drag, not a click
  if (distance > CLICK_THRESHOLD) {
    return
  }
  
  const rect = canvasRef.value.getBoundingClientRect()
  const mouse = new THREE.Vector2(
    ((event.clientX - rect.left) / rect.width) * 2 - 1,
    -((event.clientY - rect.top) / rect.height) * 2 + 1
  )
  
  const raycaster = new THREE.Raycaster()
  raycaster.setFromCamera(mouse, camera)
  raycaster.layers.set(2)
  const hits = raycaster.intersectObjects(words.map(w => w.hoverProxy), false)
  
  if (hits.length > 0) {
    const proxy = hits[0].object as THREE.Mesh
    const wordMesh = proxy.userData.word as THREE.Mesh
    const wordData = wordMesh.userData.wordData as WordData
    
    // Get the full topic from the word
    const fullTopic = wordToTopicMap[wordData.word]
    if (fullTopic) {
      console.log('Clicked word:', wordData.word, '-> Topic:', fullTopic)
      emit('topicSelected', fullTopic)
    }
  }
}

const animate = () => {
  animationId = requestAnimationFrame(animate)
  
  // 1) Let controls apply any user input
  controls.update()
  
  // 2) Wandering auto-rotate after 5s of inactivity
  const dt = clock.getDelta()
  const timeSinceInteraction = Date.now() - lastInteractionTime
  
  if (timeSinceInteraction > AUTO_ROTATE_DELAY) {
    // periodically choose new drift targets
    driftTimer += dt
    if (driftTimer >= DRIFT_UPDATE_INTERVAL) {
      pickNewDriftTargets()
      driftTimer = 0
    }
    
    // ease current axis/speed toward targets (time-based)
    currentAxis.lerp(targetAxis, 1 - Math.exp(-DRIFT_AXIS_LERP * dt)).normalize()
    currentSpeed = THREE.MathUtils.lerp(currentSpeed, targetSpeed, 1 - Math.exp(-DRIFT_SPEED_LERP * dt))
    
    // rotate camera position around controls.target using the smoothed axis & speed
    const offset = controlCamera.position.clone().sub(controls.target)
    const angle = currentSpeed * dt // radians this frame
    offset.applyAxisAngle(currentAxis, angle)
    controlCamera.position.copy(controls.target.clone().add(offset))
    controlCamera.lookAt(controls.target)
  }
  
  // 3) Now use the updated control camera to compute the rotation applied to words
  controlCamera.updateMatrixWorld(true)
  const inverseQuaternion = controlCamera.quaternion.clone().invert()
  rotationQuaternion.copy(inverseQuaternion)
  
  // Get aspect ratio for ellipsoid
  const aspectRatio = window.innerWidth / window.innerHeight
  
  // Update each word to stay on ellipsoid surface after rotation
  words.forEach(wordData => {
    // Start with original spherical position and convert to cartesian
    const originalVector = new THREE.Vector3()
    originalVector.setFromSpherical(wordData.sphericalPosition)
    originalVector.multiplyScalar(wordData.baseRadius)
    
    // Apply rotation to this position (rotates in spherical space)
    const rotatedVector = originalVector.clone()
    rotatedVector.applyQuaternion(rotationQuaternion)
    
    // Convert back to spherical to get the new position on sphere
    const spherical = new THREE.Spherical()
    spherical.setFromVector3(rotatedVector)
    
    // Convert to cartesian at base radius (normalized sphere)
    const position = new THREE.Vector3().setFromSpherical(spherical)
    position.normalize().multiplyScalar(wordData.baseRadius)
    
    // Now apply ellipsoid transformation (this stays fixed)
    if (aspectRatio > 1) {
      // Landscape: stretch horizontally
      position.x *= aspectRatio * 0.8
      position.y *= 0.6
    } else {
      // Portrait: stretch vertically
      position.x *= 0.6
      position.y *= (1 / aspectRatio) * 0.8
    }
    
    // Update mesh position - words slide on fixed ellipsoid surface
    wordData.mesh.position.copy(position)
    
    // Update orientation - billboard effect
    wordData.mesh.quaternion.copy(camera.quaternion)
  })
  
  // Depth-based fading + DoF focus
  scene.updateMatrixWorld(true)
  camera.updateMatrixWorld(true)
  
  // 1) Find nearest distance
  let minDist = Infinity
  const tmp = new THREE.Vector3()
  
  for (const w of words) {
    w.mesh.getWorldPosition(tmp)
    const d = camera.position.distanceTo(tmp)
    if (d < minDist) minDist = d
  }
  
  // 2) Update DoF focus to lock sharpness on the nearest band
  const focusValue = minDist + DOF.focusOffset
  // some versions expose .uniforms directly
  ;(bokehPass as any).uniforms?.focus
    ? ((bokehPass as any).uniforms.focus.value = focusValue)
    : (bokehPass.materialBokeh.uniforms.focus.value = focusValue)
  
  // 3) Apply quick opacity falloff with cap
  for (const w of words) {
    const mat = w.mesh.material as THREE.MeshBasicMaterial
    w.mesh.getWorldPosition(tmp)
    const d = camera.position.distanceTo(tmp)
    
    const tRaw = (d - minDist) / FADE_FALLOFF
    const t = THREE.MathUtils.clamp(tRaw, 0, 1)
    
    const isHovered = hoveredWord && (w.mesh === hoveredWord.mesh)
    
    const targetOpacity = isHovered ? 1 : (1 - t * (1 - MIN_OPACITY))
    const newOpacity = THREE.MathUtils.lerp(mat.opacity ?? 1, targetOpacity, 0.25)
    
    // bucket switch (opaque vs transparent), but keep hovered strictly opaque
    if (isHovered || newOpacity >= 0.999) {
      if (mat.transparent) { mat.transparent = false; mat.needsUpdate = true }
      if (!mat.depthWrite) { mat.depthWrite = true; mat.needsUpdate = true }
      mat.opacity = 1
    } else {
      if (!mat.transparent) { mat.transparent = true; mat.needsUpdate = true }
      if (mat.depthWrite) { mat.depthWrite = false; mat.needsUpdate = true }
      mat.opacity = newOpacity
    }
    
    // keep color + scale effects
    mat.color.lerp(w.targetColor, 0.1)
    const isForeground = isHovered || newOpacity >= 0.999
    const targetScale = isForeground ? 1.15 : 1.0
    const s = THREE.MathUtils.lerp(w.mesh.scale.x, targetScale, 0.1)
    w.mesh.scale.set(s, s, s)
    
    w.occlusionValue = isForeground ? 0 : 1
  }
  
  // 4) Postprocessed render (layer 0 only)
  camera.layers.set(0)
  composer.render()
  
  // 5) Overlay render: draw only hovered on layer 3, no postprocessing
  if (hoveredWord) {
    // make sure hovered draws on top of the post FX result
    const mat = hoveredWord.mesh.material as THREE.MeshBasicMaterial
    mat.depthTest = false  // ignore screen depth, always on top in overlay
    mat.needsUpdate = true
    
    renderer.autoClear = false    // don't clear composer output
    camera.layers.set(3)          // render only layer 3
    renderer.render(scene, camera)
    camera.layers.set(0)
    renderer.autoClear = true
    
    // restore depth test for next frame
    mat.depthTest = true
    mat.needsUpdate = true
  }
}

const onWindowResize = () => {
  if (!canvasRef.value) return
  
  const aspect = window.innerWidth / window.innerHeight
  
  camera.aspect = aspect
  camera.updateProjectionMatrix()
  
  controlCamera.aspect = aspect
  controlCamera.updateProjectionMatrix()
  
  renderer.setSize(window.innerWidth, window.innerHeight)
  composer.setSize(window.innerWidth, window.innerHeight)
  
  // Update gradient size to match new viewport
  ;(window as any)._resizeGradient?.()
  
  // Update word positions to match new aspect ratio
  updateWordPositions()
}

onMounted(() => {
  if (!canvasRef.value) return
  
  // Scene setup with techy green gradient background
  scene = new THREE.Scene()
  
  // Camera setup (rendering camera - stays fixed)
  camera = new THREE.PerspectiveCamera(
    90,
    window.innerWidth / window.innerHeight,
    0.1,
    1000
  )
  camera.position.set(0, 0, 35)
  
  // Create full-screen gradient background shader (after camera is created)
  {
    const vertexShader = `
      varying vec2 vUv;
      void main() {
        vUv = uv;
        gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
      }
    `
    const fragmentShader = `
      varying vec2 vUv;
      void main() {
        vec3 color1 = vec3(0.0, 0.2, 0.05);
        vec3 color2 = vec3(0.05, 0.5, 0.15);
        vec3 color3 = vec3(0.0, 0.35, 0.1);
        vec2 center = vec2(0.5, 0.5);
        float dist = length(vUv - center);
        vec3 color = mix(color2, color1, dist * 1.5);
        color = mix(color, color3, vUv.y * 0.3);
        gl_FragColor = vec4(color, 1.0);
      }
    `
    const gradientMat = new THREE.ShaderMaterial({
      vertexShader, fragmentShader,
      depthTest: false, depthWrite: false
    })
    gradientMesh = new THREE.Mesh(new THREE.PlaneGeometry(1, 1), gradientMat)
    gradientMesh.renderOrder = -9999 // ensure it draws first
    gradientMesh.layers.set(0) // gradient on main scene layer
    scene.add(gradientMesh)

    // size to fill the view at GRADIENT_Z
    const resizeGradient = () => {
      const dist = camera.position.z - GRADIENT_Z
      const height = 2 * dist * Math.tan(THREE.MathUtils.degToRad(camera.fov * 0.5))
      const width = height * camera.aspect
      gradientMesh.position.set(0, 0, GRADIENT_Z)
      gradientMesh.scale.set(width, height, 1)
    }
    resizeGradient()
    // call this on resize too
    ;(window as any)._resizeGradient = resizeGradient
  }
  
  // Control camera (for trackball controls - rotates the view)
  controlCamera = new THREE.PerspectiveCamera(
    90,
    window.innerWidth / window.innerHeight,
    0.1,
    1000
  )
  controlCamera.position.set(0, 0, 35)
  
  // Renderer setup
  renderer = new THREE.WebGLRenderer({
    canvas: canvasRef.value,
    antialias: true
  })
  renderer.setSize(window.innerWidth, window.innerHeight)
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
  
  // Composer setup for post-processing (DoF blur)
  composer = new EffectComposer(renderer)
  renderPass = new RenderPass(scene, camera)
  composer.addPass(renderPass)
  
  bokehPass = new BokehPass(scene, camera, {
    focus: 35,                // temp value; we set it every frame
    aperture: DOF.aperture,   // typical range ~0.0001..0.002
    maxblur: DOF.maxblur      // small cap so blur stays subtle
  })
  composer.addPass(bokehPass)
  
  // Controls setup - controls the control camera
  controls = new TrackballControls(controlCamera, renderer.domElement)
  controls.rotateSpeed = 3.0
  controls.zoomSpeed = 0
  controls.panSpeed = 0
  controls.noPan = true
  controls.noZoom = true
  
  // Load font and create word cloud
  const loader = new FontLoader()
  loader.load(
    'https://threejs.org/examples/fonts/helvetiker_bold.typeface.json',
    (font) => {
      // Create word cloud directly in scene (no rotated group)
      // Words will be positioned spherically but always face camera
      createWordCloud(font, 6, 20)
      
      animate()
    }
  )
  
  // Event listeners
  window.addEventListener('resize', onWindowResize)
  canvasRef.value.addEventListener('mousemove', onMouseMove)
  canvasRef.value.addEventListener('mousedown', onMouseDown)
  canvasRef.value.addEventListener('click', onClick)
})

onBeforeUnmount(() => {
  if (animationId) {
    cancelAnimationFrame(animationId)
  }
  
  window.removeEventListener('resize', onWindowResize)
  
  if (canvasRef.value) {
    canvasRef.value.removeEventListener('mousemove', onMouseMove)
    canvasRef.value.removeEventListener('mousedown', onMouseDown)
    canvasRef.value.removeEventListener('click', onClick)
  }
  
  // Cleanup Three.js resources
  words.forEach(wordData => {
    wordData.mesh.geometry.dispose()
    ;(wordData.mesh.material as THREE.Material).dispose()
    wordData.hoverProxy.geometry.dispose()
    ;(wordData.hoverProxy.material as THREE.Material).dispose()
  })
  
  if (gradientMesh) {
    gradientMesh.geometry.dispose()
    ;(gradientMesh.material as THREE.Material).dispose()
  }
  
  if (renderer) {
    renderer.dispose()
  }
  
  // Clean up window helper
  delete (window as any)._resizeGradient
})
</script>

<style scoped>
.word-cloud-container {
  width: 100vw;
  height: 100vh;
  overflow: hidden;
  position: fixed;
  top: 0;
  left: 0;
}

canvas {
  display: block;
  width: 100%;
  height: 100%;
}
</style>

