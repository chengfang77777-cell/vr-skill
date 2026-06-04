---
name: vr
description: >
  Build 3D virtual character apps with Flutter + WebView + Three.js + VRM models.
  Use this skill whenever the user wants to add 3D anime/VRoid avatars to a Flutter app,
  create interactive character viewers, build AI companion/girlfriend apps with 3D characters,
  set up VRM model loading and rendering, create bone pose editors, implement emotion-driven
  expressions, or integrate VRoid Hub models. Covers the full stack: Flutter → shelf HTTP server →
  WebView → Three.js → three-vrm → VRM bone manipulation → facial blend shapes.
  Triggers on: 3D character, VRM, VRoid, virtual girlfriend, AI companion with avatar,
  three.js avatar, WebView 3D, bone animation, character posing.
---

# VR: 3D Virtual Character Integration

Integrate 3D VRM characters into Flutter apps using WebView + Three.js + three-vrm.
Covers the complete pipeline from model loading to interactive posing and emotion-driven expressions.

## When to use this skill

- Adding 3D anime/VRoid characters to any Flutter app
- Building AI companion apps with interactive 3D avatars
- Creating character viewers with bone manipulation
- Implementing emotion-driven facial expressions
- Setting up VRM model loading with local HTTP server
- Building pose editors for VRM characters

## Architecture Overview

```
Flutter App
  └→ shelf HTTP server (localhost:PORT)
       ├→ serves viewer.html
       ├→ serves /js/three.module.js (bundled locally)
       ├→ serves /js/GLTFLoader.js (bundled locally)
       ├→ serves /js/OrbitControls.js (bundled locally)
       ├→ serves /js/three-vrm.module.js (bundled locally)
       └→ serves .vrm model files (bundled locally)
  └→ WebView (webview_flutter)
       └→ loads http://127.0.0.1:PORT/viewer.html
            ├→ Three.js WebGL renderer
            ├→ GLTFLoader + VRMLoaderPlugin
            ├→ OrbitControls (touch rotate/zoom)
            ├→ VRM Humanoid bone manipulation
            └→ ExpressionManager (blend shapes)
```

## Key Files

### Required JavaScript Libraries

Download these from jsdelivr CDN and bundle as Flutter assets in `assets/web/js/`:

- `three.module.js` — Three.js r170 ES module (~700KB)
- `GLTFLoader.js` — from `three/examples/jsm/loaders/`
- `OrbitControls.js` — from `three/examples/jsm/controls/`
- `BufferGeometryUtils.js` — from `three/examples/jsm/utils/`
- `three-vrm.module.js` — `@pixiv/three-vrm` 3.5.3 (~150KB)

> **IMPORTANT**: After downloading GLTFLoader.js, fix the relative import:
> ```bash
> sed -i "s|from '../utils/BufferGeometryUtils.js'|from '/js/BufferGeometryUtils.js'|g" GLTFLoader.js
> ```

### Flutter pubspec.yaml dependencies

```yaml
dependencies:
  webview_flutter: ^4.8.0
  shelf: ^1.4.1
  path_provider: ^2.1.2
```

### Android Configuration

Two critical settings are REQUIRED for WebView to access localhost:

**1. AndroidManifest.xml:**
```xml
<application
    android:usesCleartextTraffic="true"
    android:networkSecurityConfig="@xml/network_security_config">
```

**2. res/xml/network_security_config.xml:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <base-config cleartextTrafficPermitted="true">
        <trust-anchors><certificates src="system" /></trust-anchors>
    </base-config>
</network-security-config>
```

Without both of these, Chinese ROM WebViews (MIUI/ColorOS/HarmonyOS) will silently block HTTP connections to 127.0.0.1.

## Loading Flow

### 1. Dart: Start shelf server + copy assets

```dart
// Start server once, reuse across all instances
_server = await io.serve(
  (request) async {
    final p = '$dirPath/${request.url.pathSegments.join('/')}';
    final f = File(p);
    if (await f.exists()) {
      final bytes = await f.readAsBytes();
      final mime = p.endsWith('.vrm') ? 'application/octet-stream'
          : p.endsWith('.js') ? 'application/javascript'
          : p.endsWith('.html') ? 'text/html; charset=utf-8'
          : 'text/plain';
      return shelf.Response.ok(bytes, headers: {
        'Content-Type': mime,
        'Access-Control-Allow-Origin': '*',
      });
    }
    return shelf.Response.notFound('');
  },
  InternetAddress('127.0.0.1'), 0, shared: true,
);
```

> **CRITICAL**: Always use `127.0.0.1` not `localhost`. Some Android devices don't resolve `localhost`.
> Also always set Content-Type headers — without them, WebView displays binary VRM data as text.

### 2. Dart: Create WebView

```dart
_ctrl = WebViewController()
  ..setJavaScriptMode(JavaScriptMode.unrestricted)
  ..setBackgroundColor(Colors.transparent)
  ..addJavaScriptChannel('flutter', onMessageReceived: (msg) { ... })
  ..loadRequest(Uri.parse('http://127.0.0.1:$port/viewer.html'));
```

### 3. HTML: Import map for local modules

```html
<script type="importmap">
{"imports":{"three":"/js/three.module.js"}}
</script>
<script type="module">
import * as THREE from 'three';
import {OrbitControls} from '/js/OrbitControls.js';
import {GLTFLoader} from '/js/GLTFLoader.js';
import {VRMLoaderPlugin} from '/js/three-vrm.module.js';
```

### 4. JS: Load VRM model

```javascript
const loader = new GLTFLoader();
loader.register(p => new VRMLoaderPlugin(p));

async function loadModel(path) {
  const res = await fetch(path);               // http://127.0.0.1:PORT/model.vrm
  const buf = await res.arrayBuffer();
  const gltf = await loader.parseAsync(buf, path);
  currentVrm = gltf.userData.vrm;
  scene.add(currentVrm.scene);
  // Models may face backwards — rotate 180°:
  currentVrm.scene.rotation.y = Math.PI;
}
```

## Bone Posing

### VRM Humanoid Bone Names

Standard bones available via `getNormalizedBoneNode()`:

| Body Part | Bones |
|-----------|-------|
| Torso | `hips`, `spine`, `chest`, `upperChest`, `neck`, `head` |
| Left Arm | `leftShoulder`, `leftUpperArm`, `leftLowerArm`, `leftHand` |
| Right Arm | `rightShoulder`, `rightUpperArm`, `rightLowerArm`, `rightHand` |
| Left Leg | `leftUpperLeg`, `leftLowerLeg`, `leftFoot` |
| Right Leg | `rightUpperLeg`, `rightLowerLeg`, `rightFoot` |

### How to pose bones correctly

VRoid models load in **A-pose** (arms angled ~40° from body). To bring arms to a natural hanging position, you need ~0.5-0.6 radians of X-axis (pitch) rotation on upper arms.

```
X = pitch (forward=arm moves down, back=arm moves up)
Y = yaw (twist around bone axis)
Z = roll (inward toward body / outward away from body)
```

**Golden rule**: ALWAYS use **additive rotation** (`+=`), not absolute set (`=`).
Setting absolute rotation values destroys the model's original bone rig.

```javascript
function addBone(name, dx, dy, dz) {
  const node = humanoid.getNormalizedBoneNode(name);
  if (!node) return;
  node.rotation.x += dx;
  node.rotation.y += dy;
  node.rotation.z += dz;
}

// Natural standing pose:
addBone('leftUpperArm',  0.55, 0, -0.06);  // arm down, slight inward
addBone('rightUpperArm', 0.55, 0,  0.06);
addBone('leftLowerArm',  0.12, 0, 0);      // slight elbow bend
addBone('rightLowerArm', 0.12, 0, 0);
```

### Per-Character Poses

Define character-specific poses by applying additive adjustments ON TOP of a common base:

```javascript
const c = characterName;
// Base: arms down
addBone('leftUpperArm', 0.55, 0, -0.06);
addBone('rightUpperArm', 0.55, 0, 0.06);

// Character-specific
if (c.includes('傲娇')) {
  addBone('leftLowerArm', 0.7, -0.2, 0.15);   // arms crossed
  addBone('rightLowerArm', 0.7, 0.2, -0.15);
} else if (c.includes('学姐')) {
  addBone('leftLowerArm', 0.5, 0.08, 0.08);    // hands clasped front
  addBone('rightLowerArm', 0.5, -0.08, -0.08);
}
```

### Pose Switching with Quaternion Slerp

For smooth transitions between poses, use quaternion slerp — NEVER lerp Euler angles directly (causes gimbal lock and bone twisting).

```javascript
function switchPose(targetPose) {
  const b = currentVrm.humanoid;
  // Capture starting quaternions
  Object.keys(targetPose).forEach(name => {
    const n = b.getNormalizedBoneNode(name);
    if (n) _poseFromQ[name] = n.quaternion.clone();
  });
  _poseTo = targetPose;
  _poseT = 0;
}

// In animation loop:
if (_poseT < 1 && _poseTo) {
  _poseT = Math.min(1, _poseT + dt * 1.8);
  const ease = easeInOutQuad(_poseT);
  Object.keys(_poseTo).forEach(name => {
    const n = b.getNormalizedBoneNode(name);
    if (!n || !_poseFromQ[name]) return;
    if (_poseT >= 1) {
      // Snap to exact target Euler values when done
      n.rotation.set(_poseTo[name].x, _poseTo[name].y, _poseTo[name].z);
    } else {
      const tq = new THREE.Quaternion().setFromEuler(
        new THREE.Euler(_poseTo[name].x, _poseTo[name].y, _poseTo[name].z));
      tmp.copy(_poseFromQ[name]).slerp(tq, ease);
      n.quaternion.copy(tmp);
    }
  });
  if (_poseT >= 1) _poseTo = null;
}
```

## Facial Expressions (Blend Shapes)

VRM models have built-in expression blend shapes. Common ones:
`happy`, `angry`, `sad`, `surprised`, `neutral`, `shy`, `blush`, `blink`.

### Emotion-driven expressions

```javascript
function setEmotion(emotion) {
  const em = currentVrm.expressionManager;
  if (!em) return;
  // Reset all expressions
  try {
    const map = em.expressionMap;
    if (map && typeof map.forEach === 'function') {
      map.forEach((_, k) => em.setValue(k, 0));
    } else if (map && typeof map === 'object') {
      Object.keys(map).forEach(k => em.setValue(k, 0));
    }
  } catch (_) {}

  // Set target expression
  switch (emotion) {
    case 'happy': em.setValue('happy', 1.0); break;
    case 'shy': em.setValue('shy', 1.0); em.setValue('blush', 1.0); break;
    case 'angry': em.setValue('angry', 1.0); break;
    case 'sad': em.setValue('sad', 1.0); break;
    case 'surprised': em.setValue('surprised', 1.0); break;
    default: em.setValue('neutral', 1.0); break;
  }
}
```

> **IMPORTANT**: `expressionMap` can be a `Map` or a plain object depending on the model.
> Always check `typeof .forEach` before calling it. Fall back to `Object.keys()`.

### Natural idle animation

```javascript
// In animation loop:
const t = Date.now() * 0.001;
// Double blink every ~4 seconds
const blinkCycle = t % 4;
const blink = blinkCycle < 0.15
  ? Math.sin(blinkCycle / 0.15 * Math.PI)
  : (blinkCycle > 3.8 && blinkCycle < 3.95
      ? Math.sin((blinkCycle - 3.8) / 0.15 * Math.PI) * 0.7 : 0);
currentVrm.expressionManager?.setValue('blink', blink);

// Subtle breathing sway
const breath = Math.sin(t * 1.2) * 0.008;
const spine = currentVrm.humanoid.getNormalizedBoneNode('spine');
if (spine) spine.rotation.x = defaultSpineX + breath;
```

## Camera Setup

Position camera to focus on the character's face at a natural distance:

```javascript
camera = new THREE.PerspectiveCamera(30, w/h, 0.1, 20);
camera.position.set(0, 1.45, 2.5);  // head height, ~2.5m distance

controls = new OrbitControls(camera, renderer.domElement);
controls.target.set(0, 1.4, 0);     // look at face
controls.minDistance = 1.0;         // closest zoom
controls.maxDistance = 4.0;
```

For "character always looks at you" effect, make the VRM lookAt target follow the camera:

```javascript
// In animation loop:
lookTarget.position.copy(camera.position);
if (currentVrm.lookAt) currentVrm.lookAt.target = lookTarget;
```

## Common Pitfalls

### 1. Model doesn't load → spinner forever
- Network security config not set → WebView blocks localhost
- `localhost` instead of `127.0.0.1` → some phones don't resolve it
- Shelf server not returning Content-Type → binary displayed as text

### 2. Model faces backward
- Add `vrm.scene.rotation.y = Math.PI` after loading

### 3. Bones look twisted
- NEVER lerp Euler angles — use quaternion slerp
- Always use additive rotation (`+=`) not absolute set (`=`)
- `expressionMap` may not have `.forEach()` — check type first

### 4. Expression not changing
- `expressionMap?.forEach` fails on plain objects → add fallback
- The `blush` blend shape name varies per model (may be `embarrassed`)

### 5. "Script error, :0" in WebView
- Check that all `window.someFunction = someFunction` assignments exist
- Functions defined in `<script type="module">` are NOT global

### 6. Shelf server not serving files
- ALWAYS set Content-Type header (especially `application/javascript` for .js files)
- ALWAYS add `Access-Control-Allow-Origin: *` header

## Model Sources

### VRoid Hub
https://hub.vroid.com — largest collection of free VRM models.
Download requires a free account. Filter by "Allow Download: Yes".

Models are `.vrm` files (glTF 2.0 binary with VRM extension) — 15-30MB typical size.

### Recommended Free Models
Search VRoid Hub for "cute girl", "anime girl". Look for models with:
- ✅ Allow Download: Yes
- ✅ Allow Modification
- ✅ Commercial use OK (check per-model license)

## The Pose Editor

The `templates/test_pose.html` is a complete browser-based VRM bone pose editor.
Copy it to the project root and the user can:

1. Open in Chrome
2. Drag-drop a `.vrm` file
3. Adjust every bone with sliders + number inputs
4. Click preset buttons for common poses
5. Export pose code to clipboard

This is THE most valuable tool for iterating on character poses — the user can
see results instantly without rebuilding the APK each time.

## Flutter ↔ JavaScript Communication

### Dart → JS (via WebView runJavaScript)
```dart
_ctrl.runJavaScript('loadModel("http://127.0.0.1:$port/model.vrm")');
_ctrl.runJavaScript('setExpression("_emotion", "happy")');
_ctrl.runJavaScript('randomPose()');
```

### JS → Dart (via JavaScriptChannel)
```javascript
if (window.flutter) window.flutter.postMessage('vrm_loaded');
if (window.flutter) window.flutter.postMessage('vrm_ready');
if (window.flutter) window.flutter.postMessage('vrm_error:' + e.message);
```

**IMPORTANT**: All JS functions called from Flutter MUST be exposed on `window`:
```javascript
window.loadModel = loadModel;
window.randomPose = randomPose;
window.setExpression = setExpression;
```

Functions defined inside `<script type="module">` are module-scoped and NOT accessible from Flutter unless explicitly assigned to `window`.

## Per-Character Config

Map character names to their VRM models and voice settings:

```dart
static const _charModels = {
  '温柔学姐': 'senpai.vrm',
  '活泼青梅': 'genki.vrm',
  '傲娇同桌': 'tsundere.vrm',
  '知性御姐': 'oneesan.vrm',
  '治愈邻家': 'iyashi.vrm',
};
```

Each model gets its own character-specific pose applied via JS `_applyPose()`.
When switching characters, call `_reloadModel()` which copies the new model and calls JS.

## Version Compatibility

| Package | Compatible Version | Notes |
|---------|-------------------|-------|
| Three.js | 0.170.0 | three-vrm 3.5.3 peer dep is ≥0.137 |
| three-vrm | 3.5.3 | pixiv official, MIT license |
| webview_flutter | 4.8.0+ | Requires Android minSdk 24 |
| shelf | 1.4.1+ | Local HTTP server |

Do NOT use Three.js 0.180+ with three-vrm 3.5.3 — API incompatibility.
The `getWorldPosition` method signature changed.
