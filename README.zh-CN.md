# AI 女友 — 3D VRM 虚拟伴侣

[English](README.md) | 简体中文

基于 Flutter + Three.js + VRM 的 AI 虚拟伴侣应用。支持 3D 角色渲染、骨骼姿势编辑、表情驱动、TTS 语音合成。

也是 **Claude Code "vr" skill** 的实战项目——完整记录了从 Live2D 失败到 WebView + Three.js 成功的全流程。

## ✨ 功能

### 🎮 3D VRM 角色
- 5 个 VRoid Hub 模型，每个角色独立 3D 形象
- WebView + Three.js + three-vrm 渲染
- 手指旋转/缩放模型
- 自动眨眼 + 呼吸动画
- 角色始终注视用户（lookAt 跟随镜头）

### 💃 骨骼姿势
- 全骨骼可调（躯干/手臂/腿/手指）
- 每个角色手调专属姿势参数
- 5 组姿势库，每次对话随机切换
- 四元数 slerp 平滑过渡（不扭曲）

### 😊 表情系统
- VRM blend shape：happy / shy / angry / sad / surprised / neutral / blush / blink
- 情绪随 AI 对话自动变化
- 面部表情与身体姿势解耦

### 🗣️ TTS 语音
- MiMo TTS / CosyVoice 双引擎
- 每个角色匹配专属音色（5 种女声）
- Voice Design 模式支持自定义音色

### 💬 AI 对话
- DeepSeek API 驱动
- 每个角色独立 System Prompt（性格/说话风格）
- 上下文滑动窗口
- 情绪自动判断（6 种）

### 🎨 背景
- 8 种动画背景：星空/樱花/暖色/渐变/草地/夕阳/冰晶/神秘
- 每个角色默认背景

---

## 🚀 快速开始

> 本仓库包含 Claude Code 的 `vr` skill（`SKILL.md`）和姿势编辑器（`templates/test_pose.html`）。上面介绍的 AI 女友应用是用这个 skill 做出来的实战项目，源码还没有放进本仓库。

### 安装 skill

```bash
git clone https://github.com/chengfang77777-cell/vr-skill.git ~/.claude/skills/vr
```

装好后在 Claude Code 里直接说需求，比如「给我的 Flutter 应用加一个 3D VRoid 角色」「做一个 VRM 骨骼姿势编辑器」，skill 会自动触发。

### 环境
- Flutter 3.24+
- Android minSdk 24
- Android Studio（构建 APK 用）

### 运行（在用 skill 搭好的 Flutter 项目里）

```bash
flutter pub get
flutter run -d android
```

### 构建 APK

```bash
flutter build apk --debug
```

---

## 🏗️ 技术架构

```
Flutter App
  └→ shelf HTTP server (127.0.0.1:随机端口)
       └→ WebView 加载 viewer.html
            ├→ Three.js WebGL 渲染
            ├→ three-vrm 加载 .vrm 模型
            ├→ OrbitControls 触摸旋转/缩放
            ├→ 骨骼旋转（叠加式，保护原始 rig）
            └→ ExpressionManager 面部 blend shape
```

### 关键设计

| 决策 | 原因 |
|------|------|
| WebView + Three.js 而非原生 | flutter_live2d 有 CMake/NDK 问题 |
| 本地 bundle JS 而非 CDN | 国内网络不稳定 |
| `127.0.0.1` 而非 `localhost` | 部分 ROM 不解析 localhost |
| `networkSecurityConfig` | 国产 ROM WebView 拦截 HTTP |
| 四元数 slerp 而非 Euler lerp | Euler 插值导致骨骼扭曲 |
| 叠加旋转（+=）而非绝对值 | 保护模型原始骨骼结构 |
| 姿势/表情系统分离 | 切换姿势不重置表情 |

---

## 🛠️ 姿势编辑器

用浏览器打开 `templates/test_pose.html`：

1. 拖 `.vrm` 文件进去
2. 调滑块/输入数值
3. 点预设按钮看常见姿势
4. 点「📋 复制姿势代码」导出

浏览器实时预览，不用每次改完打包 APK。

---

## 📁 项目结构

AI 女友应用的目录结构，供参考（源码不在本仓库）：

```
ai-girlfriend/
├── assets/
│   ├── images/characters/   # 角色头像
│   ├── models/              # .vrm 模型 (15-30MB)
│   │   ├── senpai.vrm        # 温柔学姐
│   │   ├── genki.vrm         # 活泼青梅
│   │   ├── tsundere.vrm      # 傲娇同桌
│   │   ├── oneesan.vrm       # 知性御姐
│   │   └── iyashi.vrm        # 治愈邻家
│   └── web/
│       ├── js/               # Three.js + three-vrm (本地)
│       └── vrm_viewer.html   # VRM 渲染器
├── lib/
│   ├── core/                 # 主题/常量/情绪映射
│   ├── models/               # Message / Character
│   ├── data/                 # API / TTS / Storage / 预设角色
│   ├── domain/               # Riverpod Providers
│   └── presentation/
│       ├── pages/            # 页面
│       └── widgets/          # 组件（含 avatar_display）
├── test_pose.html            # 骨骼姿势编辑器
└── pubspec.yaml
```

---

## 📋 踩过的坑

| 问题 | 原因 | 解决 |
|------|------|------|
| 模型一直转圈 | WebView 拦截 localhost | 加 networkSecurityConfig |
| 模型显示为乱码 | shelf 没设 Content-Type | 设 MIME 头 |
| 角色背对镜头 | 模型默认朝向 | `rotation.y = PI` |
| 切换姿势骨骼扭曲 | Euler 角直接插值 | 四元数 slerp |
| `Script error :0` | 函数没挂 window | `window.func = func` |
| `expressionMap.forEach` 不是函数 | Map vs 普通对象 | typeof 检查 |
| 只有 happy 表情 | system prompt 示例单一 | 加情绪变化指令 |
| TTS 没声音 | Edge TTS 被墙 | 换 CosyVoice/MiMo |

---

## 📄 许可证

MIT License，见 [LICENSE](LICENSE)。

## 🙏 致谢

- [Three.js](https://threejs.org/) — WebGL 渲染引擎 (MIT)
- [@pixiv/three-vrm](https://github.com/pixiv/three-vrm) — VRM 加载器 (MIT)
- [VRoid Hub](https://hub.vroid.com) — 免费 VRM 模型
- [DeepSeek](https://deepseek.com/) — AI 对话
- [阿里云百炼](https://bailian.console.aliyun.com/) — CosyVoice TTS
- [MiMo TTS](https://xiaomimimo.com/) — 语音合成
