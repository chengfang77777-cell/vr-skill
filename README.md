# 🎮 VR — Claude Code Skill for 3D Virtual Characters

> A Claude Code skill that captures the complete workflow for integrating interactive 3D VRM characters into Flutter applications using WebView + Three.js + three-vrm.

## What This Skill Does

This skill enables Claude Code to:

- ✅ Set up 3D VRM character rendering in Flutter apps via WebView
- ✅ Create local HTTP servers for serving 3D assets
- ✅ Manipulate VRM bone skeletons for character posing
- ✅ Implement emotion-driven facial expressions using VRM blend shapes
- ✅ Build interactive 3D character viewers with touch controls
- ✅ Integrate VRoid Hub models into mobile apps
- ✅ Create pose editors for live bone adjustment
- ✅ Implement smooth pose transitions using quaternion slerp

## Quick Start

### 1. Install the Skill

```bash
# From GitHub
git clone https://github.com/chengfang77777-cell/vr-skill ~/.claude/skills/vr

# Or in Claude Code, just mention 3D characters and it will auto-trigger
```

### 2. Trigger in Conversation

Just ask Claude naturally:

```
"Add a 3D VRoid character to my Flutter app"
"Set up VRM model loading with WebView"
"Create a bone pose editor for my VRM characters"
"Make my 3D character show happy/sad/angry expressions"
"Set up per-character poses with smooth transitions"
```

Claude will automatically detect the VR skill and use the patterns documented here.

## Architecture

```
┌─────────────────────────────────────────────────┐
│                    Flutter App                    │
│                                                   │
│  ┌──────────┐    ┌────────────────────────────┐  │
│  │ Dart Code │◄──►│  WebView (webview_flutter) │  │
│  └──────────┘    └──────────┬─────────────────┘  │
│                             │                     │
│  ┌──────────┐    ┌──────────▼─────────────────┐  │
│  │  shelf   │◄──►│  Three.js + three-vrm      │  │
│  │  HTTP    │    │  (WebGL, local JS)         │  │
│  │  Server  │    └──────────┬─────────────────┘  │
│  └────┬─────┘               │                     │
│       │              ┌──────▼─────┐               │
│       └──────────────►  .vrm files│               │
│                       └────────────┘               │
└─────────────────────────────────────────────────┘
```

### Why WebView + Three.js Instead of Native?

| Approach | Result |
|----------|--------|
| flutter_live2d (native plugin) | ❌ CMake/NDK issues, model loading failures |
| Lottie animations | ❌ No free character models |
| Rive animations | ❌ No free community characters |
| WebView + Three.js | ✅ Works everywhere, well-maintained CDN, MIT license |

### Why 127.0.0.1 Instead of localhost?

Some Android ROMs (MIUI, ColorOS, HarmonyOS) don't resolve "localhost". Always use `127.0.0.1`.

### Why Notification Manager Android Network Security Config?

Without `networkSecurityConfig`, Chinese ROM WebViews silently block all HTTP traffic — even to localhost. The config XML is essential.

## Features

### 🎮 3D Character Rendering
- WebGL rendering via Three.js
- Touch rotation and zoom (OrbitControls)
- Auto-blink and breathing idle animation
- Character faces the camera (lookAt follows viewer)

### 💃 Bone Posing System
- All VRM humanoid bones accessible (arms, legs, spine, head, hands)
- Additive rotation (preserves original skeleton)
- Per-character pose presets
- Smooth transitions via quaternion slerp (no Euler distortion)

### 😊 Emotion System
- VRM blend shapes: happy, shy, angry, sad, surprised, neutral, blush, blink
- Emotion-driven facial expressions
- Separated from pose system (emotion = face only, pose = body only)

### 🔄 Pose Switching
- Random pose selection from a 5-pose library
- Quaternion slerp for smooth ~0.5s transitions
- Snap to exact Euler angles at transition end (guarantees correctness)
- Triggered per AI reply for dynamic interaction

### 🛠️ Pose Editor Tool
- Browser-based HTML tool (`templates/test_pose.html`)
- Drag-drop VRM file to preview
- Sliders + number inputs for every bone
- Preset buttons for common poses
- Copy-paste pose code for Flutter integration
- Real-time visual feedback (no rebuild needed)

## Installation

### Prerequisites
- Flutter SDK (3.24+)
- Android minSdk 24
- 5 JavaScript libraries (bundled locally, no CDN dependency at runtime)

### Step 1: Download JS Libraries

```bash
# From jsdelivr CDN
curl -L "https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.min.js" -o assets/web/js/three.module.js
curl -L "https://cdn.jsdelivr.net/npm/@pixiv/three-vrm@3.5.3/lib/three-vrm.module.min.js" -o assets/web/js/three-vrm.module.js
curl -L "https://cdn.jsdelivr.net/npm/three@0.170.0/examples/jsm/loaders/GLTFLoader.js" -o assets/web/js/GLTFLoader.js
curl -L "https://cdn.jsdelivr.net/npm/three@0.170.0/examples/jsm/controls/OrbitControls.js" -o assets/web/js/OrbitControls.js
curl -L "https://cdn.jsdelivr.net/npm/three@0.170.0/examples/jsm/utils/BufferGeometryUtils.js" -o assets/web/js/BufferGeometryUtils.js

# Fix GLTFLoader relative import
sed -i "s|from '../utils/BufferGeometryUtils.js'|from '/js/BufferGeometryUtils.js'|g" assets/web/js/GLTFLoader.js
```

### Step 2: Add Flutter Dependencies

```yaml
dependencies:
  webview_flutter: ^4.8.0
  shelf: ^1.4.1
  path_provider: ^2.1.2
```

### Step 3: Android Configuration

Add to `android/app/src/main/AndroidManifest.xml`:
```xml
<application android:usesCleartextTraffic="true"
             android:networkSecurityConfig="@xml/network_security_config">
```

Create `android/app/src/main/res/xml/network_security_config.xml`:
```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <base-config cleartextTrafficPermitted="true">
        <trust-anchors><certificates src="system" /></trust-anchors>
    </base-config>
</network-security-config>
```

### Step 4: Get VRM Models

Download free VRM models from [VRoid Hub](https://hub.vroid.com). Place them in `assets/models/`.

Recommended search: "cute girl", "anime girl" — filter by "Allow Download: Yes".

## File Structure

```
your_project/
├── assets/
│   ├── models/           # .vrm files (15-30MB each)
│   │   ├── senpai.vrm
│   │   ├── genki.vrm
│   │   ├── tsundere.vrm
│   │   ├── oneesan.vrm
│   │   └── iyashi.vrm
│   └── web/
│       ├── js/            # Bundled JavaScript libraries
│       │   ├── three.module.js (700KB)
│       │   ├── three-vrm.module.js (150KB)
│       │   ├── GLTFLoader.js
│       │   ├── OrbitControls.js
│       │   └── BufferGeometryUtils.js
│       └── vrm_viewer.html
├── lib/
│   └── presentation/
│       └── widgets/
│           └── avatar_display.dart  # Main widget
├── test_pose.html         # Bone pose editor
└── pubspec.yaml
```

## Key Design Decisions

| Decision | Why |
|----------|-----|
| WebView over native plugin | flutter_live2d has CMake/NDK issues on Android |
| Local JS over CDN | No network dependency at runtime, faster loading |
| 127.0.0.1 over localhost | Some ROMs don't resolve "localhost" |
| shelf HTTP server | Clean static file serving, easy MIME type control |
| Quaternion slerp over Euler lerp | Euler interpolation causes bone twisting |
| Additive rotation over absolute | Preserves model's original bone rig |
| Separate emotion/pose systems | Pose switches don't reset facial expressions |

## Common Issues & Solutions

| Issue | Cause | Fix |
|-------|-------|-----|
| Model doesn't load (spinner forever) | WebView blocks localhost | Add networkSecurityConfig |
| Model displayed as text | Missing Content-Type header | Set MIME type in shelf server |
| Character faces backward | Model default orientation | `vrm.scene.rotation.y = Math.PI` |
| Bones look twisted during transition | Euler angle interpolation | Use quaternion slerp |
| "Script error, :0" | Function not on window | `window.funcName = funcName` |
| expressionMap.forEach not a function | Map vs plain object | Check typeof before calling |
| Only one emotion works | AI prompt bias | Add emotion variety instruction to system prompt |

## Tech Stack

- **Flutter** — Cross-platform app framework
- **Three.js** — WebGL 3D rendering engine
- **@pixiv/three-vrm** — VRM model loader for Three.js (MIT license)
- **webview_flutter** — Flutter WebView plugin
- **shelf** — Dart HTTP server
- **VRoid Hub / VRM** — 3D avatar format

## License

This skill (documentation + templates) is MIT licensed.

The bundled JavaScript libraries have their own licenses:
- Three.js: MIT
- three-vrm: MIT (pixiv)
- VRM models from VRoid Hub: Per-model license (check each model's terms)

## Contributing

Found a bug or have an improvement? Open an issue or PR on GitHub.

## Real-World Example: AI Girlfriend App

This skill was battle-tested by building a complete AI companion app with these features:

| Feature | Implementation |
|---------|---------------|
| 5 VRoid characters | Custom models from VRoid Hub (15-30MB each) |
| Per-character poses | Hand-tuned bone rotations, 5 unique poses |
| Pose switching | Random pose from 5-pose library on each AI reply |
| Emotion expressions | 6 blend shapes (happy/shy/angry/sad/surprised/neutral) |
| TTS voice | 5 matching Chinese voices per character |
| AI backend | DeepSeek API with per-character System Prompt |
| Character switching | Hot-reload different VRM files at runtime |
| Pose editor | test_pose.html — real-time visual bone adjustment |

### Lessons Learned (The Hard Way)

1. **flutter_live2d doesn't work on Android** — CMake/NDK compilation issues + model file loading failures
2. **CDN-hosted JS fails in China** — always bundle JS locally
3. **WebView blocks localhost on Chinese ROMs** — needs `networkSecurityConfig` XML
4. **Euler angle lerp twists bones** — must use quaternion slerp
5. **VRM expressionMap type varies per model** — check `typeof .forEach` before calling
6. **Shelf server must set Content-Type** — otherwise binary shows as garbled text
7. **`localhost` doesn't resolve on some phones** — always use `127.0.0.1`

## Credits

This skill was created based on the experience of building a full AI companion app with 3D VRoid characters — from initial Live2D failures through multiple WebView iterations to the final stable architecture documented here.
