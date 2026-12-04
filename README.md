# AI Girlfriend — 3D VRM Virtual Companion

English | [简体中文](README.zh-CN.md)

An AI companion app built with Flutter + Three.js + VRM. It renders 3D characters, supports bone pose editing and emotion-driven expressions, and speaks with TTS.

It is also the real-world project behind the **Claude Code "vr" skill**, and documents the whole journey from a failed Live2D attempt to a working WebView + Three.js setup.

## ✨ Features

### 🎮 3D VRM Characters
- 5 VRoid Hub models, each character with its own 3D look
- Rendered with WebView + Three.js + three-vrm
- Rotate and zoom the model with your fingers
- Automatic blinking and breathing animation
- The character always looks at you (lookAt follows the camera)

### 💃 Bone Posing
- Every bone is adjustable (torso, arms, legs, fingers)
- Hand-tuned pose parameters for each character
- A 5-pose library; the pose changes randomly with each conversation turn
- Smooth transitions with quaternion slerp (no twisting)

### 😊 Expressions
- VRM blend shapes: happy / shy / angry / sad / surprised / neutral / blush / blink
- Emotion follows the AI conversation automatically
- Facial expressions are decoupled from body poses

### 🗣️ TTS Voice
- Two engines: MiMo TTS and CosyVoice
- Each character has a matching voice (5 female voices)
- Voice Design mode for custom voices

### 💬 AI Chat
- Powered by the DeepSeek API
- A separate system prompt for each character (personality and speaking style)
- Sliding context window
- Automatic emotion detection (6 emotions)

### 🎨 Backgrounds
- 8 animated backgrounds: starry sky, cherry blossoms, warm, gradient, meadow, sunset, ice crystal, mystic
- A default background for each character

---

## 🚀 Quick Start

> This repo contains the Claude Code `vr` skill (`SKILL.md`) and a pose editor (`templates/test_pose.html`). The AI girlfriend app described above is the real-world project built with this skill; its source code is not in this repo yet.

### Install the skill

```bash
git clone https://github.com/chengfang77777-cell/vr-skill.git ~/.claude/skills/vr
```

Then just describe what you want in Claude Code, for example "Add a 3D VRoid character to my Flutter app" or "Build a bone pose editor for my VRM model", and the skill triggers automatically.

### Requirements
- Flutter 3.24+
- Android minSdk 24
- Android Studio (for building the APK)

### Run (in the Flutter project you set up with the skill)

```bash
flutter pub get
flutter run -d android
```

### Build the APK

```bash
flutter build apk --debug
```

---

## 🏗️ Architecture

```
Flutter App
  └→ shelf HTTP server (127.0.0.1:random port)
       └→ WebView loads viewer.html
            ├→ Three.js WebGL rendering
            ├→ three-vrm loads the .vrm model
            ├→ OrbitControls for touch rotate/zoom
            ├→ Bone rotation (additive, keeps the original rig)
            └→ ExpressionManager for facial blend shapes
```

### Key Design Decisions

| Decision | Why |
|----------|-----|
| WebView + Three.js instead of native | flutter_live2d has CMake/NDK issues |
| JS bundled locally instead of a CDN | CDN access is unreliable from mainland China |
| `127.0.0.1` instead of `localhost` | Some ROMs don't resolve localhost |
| `networkSecurityConfig` | Chinese ROM WebViews block HTTP |
| Quaternion slerp instead of Euler lerp | Euler interpolation twists the bones |
| Additive rotation (+=) instead of absolute values | Keeps the model's original bone structure |
| Pose and expression systems kept separate | Switching poses doesn't reset the expression |

---

## 🛠️ Pose Editor

Open `templates/test_pose.html` in a browser:

1. Drag a `.vrm` file in
2. Adjust the sliders or type in values
3. Click the preset buttons to see common poses
4. Click "📋 复制姿势代码" (copy pose code) to export

Live preview in the browser, so you don't have to rebuild the APK after every change.

---

## 📁 Project Structure

Structure of the AI girlfriend app, for reference (its source is not in this repo):

```
ai-girlfriend/
├── assets/
│   ├── images/characters/   # Character avatars
│   ├── models/              # .vrm models (15-30MB)
│   │   ├── senpai.vrm        # Gentle senpai
│   │   ├── genki.vrm         # Cheerful childhood friend
│   │   ├── tsundere.vrm      # Tsundere deskmate
│   │   ├── oneesan.vrm       # Intellectual older sister
│   │   └── iyashi.vrm        # Soothing girl next door
│   └── web/
│       ├── js/               # Three.js + three-vrm (local)
│       └── vrm_viewer.html   # VRM renderer
├── lib/
│   ├── core/                 # Theme / constants / emotion mapping
│   ├── models/               # Message / Character
│   ├── data/                 # API / TTS / Storage / preset characters
│   ├── domain/               # Riverpod providers
│   └── presentation/
│       ├── pages/            # Pages
│       └── widgets/          # Widgets (including avatar_display)
├── test_pose.html            # Bone pose editor
└── pubspec.yaml
```

---

## 📋 Lessons Learned

| Problem | Cause | Fix |
|---------|-------|-----|
| Model keeps spinning (never loads) | WebView blocks localhost | Add networkSecurityConfig |
| Model shows up as garbled text | shelf didn't set Content-Type | Set the MIME header |
| Character faces away from the camera | Model's default orientation | `rotation.y = PI` |
| Bones twist when switching poses | Interpolating Euler angles directly | Quaternion slerp |
| `Script error :0` | Function not attached to window | `window.func = func` |
| `expressionMap.forEach` is not a function | Map vs. plain object | Check with typeof |
| Only the happy expression shows up | System prompt examples were too uniform | Add instructions to vary emotions |
| TTS has no sound | Edge TTS is blocked in mainland China | Switch to CosyVoice / MiMo |

---

## 📄 License

MIT License, see [LICENSE](LICENSE).

## 🙏 Credits

- [Three.js](https://threejs.org/) — WebGL rendering engine (MIT)
- [@pixiv/three-vrm](https://github.com/pixiv/three-vrm) — VRM loader (MIT)
- [VRoid Hub](https://hub.vroid.com) — Free VRM models
- [DeepSeek](https://deepseek.com/) — AI chat
- [Alibaba Cloud Model Studio (Bailian)](https://bailian.console.aliyun.com/) — CosyVoice TTS
- [MiMo TTS](https://xiaomimimo.com/) — Speech synthesis
