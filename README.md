# ✋ Air Draw

Air Draw is a gesture-based interactive doodler that lets you draw in the air using hand gestures. Powered by **MediaPipe** hand tracking and computer vision, it transforms your webcam feed into a creative canvas controlled entirely by your hands.

**Tags:** #gesture-recognition #hand-tracking #mediapipe #computer-vision #javascript #html5 #canvas-api #web-audio-api #neon-effects #interactive-art #real-time-drawing #webcam-app #vite #es6 #responsive-design #particle-effects #glass-morphism

## 🌟 Features

- ✋ **Gesture-Based Drawing**: Point your index finger to draw glowing neon strokes in the air
- 🖐️ **Palm Erasing**: Sweep your open palm to erase strokes with a precision eraser
- 🤏 **Pinch & Move**: Grab and reposition strokes with a pinch gesture
- 🎨 **16 Neon Colors**: Choose from a vibrant palette including Cyan, Magenta, Lime, Gold, Hot Pink, Orange, Emerald, Red, and more
- 💡 **Adjustable Glow & Thickness**: Fine-tune stroke glow intensity and brush thickness in real-time
- 📷 **Camera Modes**: Toggle between Camera ON, Camera DIM, and Dark Canvas modes
- ✨ **Particle Effects**: Glowing particles trail your fingertip as you draw
- 🦴 **Hand Skeleton Overlay**: See your hand landmarks rendered in real-time
- ↩️ **Undo & Clear**: Quick undo last stroke or clear the entire canvas
- 💾 **Save as PNG**: Export your artwork with a single click
- 🔊 **Sound Effects**: Subtle audio feedback for drawing, erasing, grabbing, and mode switches
- 📱 **Responsive Design**: Works on desktop and tablet screens
- 🎓 **Onboarding Guide**: Interactive "How to Play" modal for first-time users

## 🛠️ Technology Stack

**Frontend:** Pure HTML5, CSS3, JavaScript (ES6+)  
**UI Design:** Custom CSS with glassmorphism, neon glow effects & dark theme  
**Hand Tracking:** MediaPipe Hand Landmarker (via @mediapipe/tasks-vision)  
**Rendering:** HTML5 Canvas (multi-layer: camera, drawing, UI overlay)  
**Audio:** Web Audio API (procedural sound synthesis)  
**Build Tool:** Vite  
**Deployment:** Static hosting (Vercel, Netlify, GitHub Pages)

## 🚀 Getting Started

### Prerequisites

- **Modern Web Browser** (Chrome, Edge, Firefox recommended)
- **Webcam** (required for hand tracking)
- **Node.js** (for local dev server)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/imsnippet/Air-Draw.git
   cd Air-Draw
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the dev server:**
   ```bash
   npm run dev
   ```

4. **Open in Browser:**
   - Navigate to `http://localhost:5173`
   - Allow camera permissions when prompted
   - Follow the onboarding guide and start drawing!

### Alternative (No Build Step)

```bash
# Simply serve the folder with any static server:
npx serve
# OR
python -m http.server 8000
```

## 🎮 Gesture Guide

| Gesture | Action | Description |
|---------|--------|-------------|
| ☝️ **Index Finger** | Draw | Point with index finger (others curled) to draw |
| ✋ **Open Palm** | Erase | Spread all fingers to erase strokes |
| 🤏 **Pinch** | Move | Pinch thumb & index to grab and reposition strokes |
| ✊ **Fist** | Idle | Close fist to rest (no action) |

## ⚙️ Toolbar Controls

### 🎨 Color Palette
- 16 vibrant neon colors arranged in a 4×4 grid
- Click any swatch to switch drawing color
- Active color is highlighted with a pulsing ring

### 📏 Thickness Slider
- Adjust stroke width from **2px** to **24px**
- Real-time preview of current value

### 💡 Glow Slider
- Control glow intensity from **0%** to **100%**
- Higher values create brighter neon effects

### 🛠️ Action Buttons
- **↩️ Undo** — Remove the last drawn stroke
- **🗑️ Clear** — Erase the entire canvas
- **📷 Camera Toggle** — Cycle through Camera ON → DIM → Dark Canvas
- **💾 Save** — Download your artwork as a PNG image

## 📊 How It Works

### Architecture
Air Draw uses a **multi-layer canvas system**:

1. **Camera Canvas** (z-index 1) — Renders the mirrored webcam feed with adjustable opacity
2. **Drawing Canvas** (z-index 2) — Renders all strokes with neon glow effects
3. **UI Canvas** (z-index 3) — Renders hand skeleton, cursor indicators, particles, and eraser visuals

### Gesture Detection
- **MediaPipe Hand Landmarker** detects 21 hand landmarks in real-time
- Custom gesture classification logic analyzes finger extension states
- Gesture stabilization requires **3–4 consistent frames** before switching modes (prevents flickering)
- 300ms buffer when entering draw mode to avoid trailing lines

### Stroke Rendering
Each stroke is rendered in **3 passes** for the neon glow effect:
1. **Outer Glow** — Wide, soft, low-opacity blur
2. **Mid Glow** — Medium-width semi-transparent layer
3. **Core Line** — Sharp, bright center stroke with quadratic curve interpolation for smoothness

## 🔒 Privacy

- ✅ All processing happens **locally in your browser**
- ✅ No data sent to external servers
- ✅ Webcam feed is never recorded or transmitted
- ✅ MediaPipe model runs via CDN, no API keys required
- ✅ No tracking, cookies, or analytics

## 📦 Testing

> 🧪 **Live Demo**: https://air-draw-tawny.vercel.app/

## 👨‍💻 Developed By

Developed with ❤️ by **Subhan Kashif**.
