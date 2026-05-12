 A new UX pattern: **velocity-triggered spatial navigation** for chat interfaces.

Scroll fast → the flat chat transforms into a **3D ring** showing your entire conversation history from above. Stop scrolling → camera smoothly falls back to your position.

---

## ✨ Demo

**[▶ Live Demo](https://OlegNassikanov/ouroboros-chat.github.io/ouroboros-chat/)**

![Ouroboros Chat Preview](assets/preview.gif)

---

## 💡 The Idea

Standard chat scroll is purely linear — you move up or down through time with no spatial sense of the conversation.

**Ouroboros Chat** introduces a second navigation mode triggered by scroll velocity:

```
Normal scrolling          Fast scrolling (trigger)
──────────────────        ──────────────────────────
┌──────────────┐          
│ msg N        │                  · recent ·
│ msg N-1      │              ·               ·
│ msg N-2      │            ·    [msg N-5]      ·
│ msg N-3      │           ·     [msg N-15]      ·
│ msg N-4      │            ·    [msg N-50]      ·
│ ...          │              ·  [beginning]   ·
└──────────────┘                  · · · · · ·
   linear view                   ring view ↑
                              camera above, full history visible
```

**Key insight:** spatial memory is stronger than linear memory. Users remember *"it was somewhere in the long part of the conversation"* better than *"it was on scroll position 3420px"*.

---

## 🎮 How It Works

| Action | Result |
|--------|--------|
| Normal scroll | Standard flat chat |
| **Fast scroll** (velocity > 1800px/s) | Enters Ring Mode |
| Scroll in Ring Mode | Rotates the ring |
| Stop for **1 second** | Camera falls back to flat view |
| Position in flat view | Synced with ring angle |

---

## 🔬 Technical Details

### Velocity Detection
```javascript
// Accumulate scroll delta over 250ms window
const velocity = totalDelta / 0.25; // px/s
if (velocity >= VELOCITY_THRESHOLD) enterRingMode();
```

### Ring Projection
Messages are placed on an ellipse with perspective tilt:
```javascript
// Position on ring
const angle = (i / N) * Math.PI * 2 - ringAngle;
const px = cx + rx * Math.cos(angle);
const py = cy + ry * Math.sin(angle); // ry = rx * sin(tilt)

// Depth-based scaling
const depth = Math.sin(angle);        // -1 (far) to +1 (near)
const scale = 0.5 + (depth + 1) * 0.3;
```

### Transition
Smooth morph between flat and ring view over ~20 frames:
```javascript
transProgress += transDir * TRANS_SPEED;
chatOpacity    = 1 - transProgress * 0.92;
canvasOpacity  = transProgress;
```

---

## 🚀 Use Cases

- **Long conversation navigation** — find context fast without reading
- **Chat history exploration** — visual sense of conversation density
- **Storytelling interfaces** — conversation as a spatial object
- **Game lore / fictional dialogues** — immersive reading experience

---

## 📦 Usage

Just include the single HTML file — no dependencies, no build step:

```html
<!-- Clone and open demo/index.html in any browser -->
git clone https://github.com/YOUR_USERNAME/ouroboros-chat.git
open ouroboros-chat/demo/index.html
```

Integration as a module is coming in `v0.2`.

---

## 🗺 Roadmap

- [x] Velocity detector
- [x] Ring renderer with perspective projection
- [x] Smooth flat ↔ ring transition
- [x] Position sync on return
- [ ] Touch / mobile support
- [ ] Configurable threshold and ring size
- [ ] npm package
- [ ] React / Vue component
- [ ] WebGL renderer for large histories (1000+ messages)

---

## 🧮 Math

The ring uses perspective projection of a circle viewed at a tilt angle:

```
Ring position:    x(θ) = R·cos(θ)    y(θ) = R·sin(θ)·sin(tilt)
Depth:            d(θ) = sin(θ)                    // -1..+1
Scale:            s(θ) = 0.5 + (d + 1)·0.3        // 0.5..1.1
Brightness:       b(θ) = 0.25 + (d + 1)·0.37      // 0.25..0.99
```

Far messages are smaller and dimmer. Near messages are full size and bright.

---

## 📄 License

MIT — use freely, attribution appreciated.

---

## 🙋 Author

Built by **Oleg** — automation engineer, independent developer.  
Exploring unconventional interfaces at the intersection of UX and mathematics.

🌐 [olegnask.top](https://olegnask.top) · 
⭐ Star this repo if the idea resonates

---

*"Spatial memory is stronger than linear memory."*
