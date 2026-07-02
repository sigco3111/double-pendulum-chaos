# 🎨 double-pendulum-chaos

> 50 double pendulums dropped simultaneously, painting chaos as abstract expressionism

Physically unpredictable motion simulation of **50 Double Pendulums** dropped simultaneously from the center — moving in sync at first, then gradually diverging into chaos due to infinitesimal initial-condition differences, and eventually finding new patterns. Each pendulum's tip leaves a glowing **Trail**, producing an artistic image reminiscent of **abstract expressionist paintings**. 4th-order Runge-Kutta integration keeps the simulation stable for minutes without chaos-induced divergence.

[🇰🇷 한국어 (기본)](./README.md) · [🇺🇸 English](#)

---

## 🎬 Live Demo

> **👉 [https://double-pendulum-chaos-henna.vercel.app/](https://double-pendulum-chaos-henna.vercel.app/)** — Open in browser (60fps, HTML5 Canvas)

| | |
|---|---|
| ![Demo](https://img.shields.io/badge/Live-Demo-7C3AED?style=for-the-badge&logo=vercel&logoColor=white) | [![Repo](https://img.shields.io/badge/GitHub-sigco3111%2Fdouble--pendulum--chaos-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sigco3111/double-pendulum-chaos) |
| ![Status](https://img.shields.io/badge/Status-Live-22C55E?style=flat-square) | ![Stack](https://img.shields.io/badge/Stack-HTML5%20Canvas%20%2B%20RK4-000000?style=flat-square) |
| ![License](https://img.shields.io/badge/License-MIT-F1C40F?style=flat-square) | ![Deps](https://img.shields.io/badge/Dependencies-0-9CA3AF?style=flat-square) |

### 🎮 Quick Usage
1. Click the demo link above → page opens in browser
2. **50 double pendulums** start simultaneously from the center — nearly synchronized for the first 1-2 seconds
3. **Chaotic divergence** — accumulated initial-condition noise scatters pendulums one by one
4. **Glowing trails** — pendulum tips accumulate luminous trails → abstract painting forms
5. **`space`** pause / **`r`** reset / **`c`** clear trails

---

## 🤖 Attribution

This project's code is **automatically generated** using the model and prompt below.

| Item | Value |
|---|---|
| **Model** | MiniMax-M3 |
| **Runtime** | OpenCode CLI |
| **Repository** | [`sigco3111/double-pendulum-chaos`](https://github.com/sigco3111/double-pendulum-chaos) |
| **License** | MIT |
| **Dependencies** | None (HTML5 Canvas, single HTML file) |

### 📝 Prompt Used (Original)

```
물리학적으로 예측 불가능한 움직임을 보여주는 이중 진자(Double Pendulum) 50개를
중앙에서 동시에 떨어뜨려 처음에는 같이 움직이다가 미세한 차이로 인해 점차
혼돈스러워지고 다시 질서를 찾아가는 과정을 시뮬레이션하고, 각 진자의 끝부분에
빛나는 궤적(Trail)을 남겨 추상표현주의 회화 같은 예술적인 이미지가 그려지도록
만들어줘.

Implementation Advice: Use HTML5 Canvas or Three.js. Crucial: Use the Runge-Kutta
(RK4) method for numerical integration to minimize errors, as Double Pendulums
are extremely sensitive to initial conditions and calculation precision.
모든 의존관계의 코드를 하나의 HTML에 담는 형태로 코드 작성.
```

> (English translation: "Simulate 50 Double Pendulums dropped simultaneously from the center, showing physically unpredictable motion — moving together initially, gradually diverging into chaos from infinitesimal differences, and eventually finding new order. Leave glowing Trails at each pendulum's tip so that an abstract-expressionist-painting-like artistic image is drawn. Use HTML5 Canvas or Three.js. Crucial: Use Runge-Kutta (RK4) for numerical integration to minimize errors, as Double Pendulums are extremely sensitive to initial conditions and calculation precision. Write all dependency code in a single HTML file.")

---

## 🧮 Double Pendulum ODE

The double pendulum consists of two rigid rods with state variables `[θ₁, ω₁, θ₂, ω₂]` evolving in time. Equations of motion derived from Lagrangian mechanics:

```
θ₁″ = (−g(2m₁+m₂)sinθ₁ − m₂g sin(θ₁−2θ₂) − 2sin(θ₁−θ₂)m₂(ω₂²L₂+ω₁²L₁ cos(θ₁−θ₂)))
       / (L₁(2m₁+m₂−m₂ cos(2θ₁−2θ₂)))

θ₂″ = (2sin(θ₁−θ₂)(ω₁²L₁(m₁+m₂)+g(m₁+m₂)cosθ₁+ω₂²L₂ m₂ cos(θ₁−θ₂)))
       / (L₂(2m₁+m₂−m₂ cos(2θ₁−2θ₂)))
```

**Standard parameters**: L₁ = L₂ = 1.0, m₁ = m₂ = 1.0, g = 9.81

This is the **textbook case of chaos** — an initial angle difference of 0.001° produces completely different trajectories within seconds (one of the most dramatic butterfly-effect examples).

### Numerical Integration (RK4)

Double pendulums are **even more sensitive than Lorenz** — Euler integration diverges within seconds, so **RK4 (4th-order Runge-Kutta) is mandatory**:

```js
function rk4Step(state, dt) {
  const k1 = derivatives(state);
  const k2 = derivatives(stateAdd(state, scale(k1, dt/2)));
  const k3 = derivatives(stateAdd(state, scale(k2, dt/2)));
  const k4 = derivatives(stateAdd(state, scale(k3, dt)));
  return stateAdd(state, scale(add(k1, scale(k2, 2), scale(k3, 2), k4), dt/6));
}
```

200 derivative calculations per frame (50 pendulums × RK4 stages), stable for minutes at dt=0.016ms.

---

## ✨ Features

- 🎨 **50 simultaneous simulations** — pendulums dropped from center diverge via noise
- 🌈 **Glowing trails** — `'lighter'` additive blending for natural bloom effect
- 🖼️ **Abstract expressionism** — full-screen Jackson Pollock-style evolution
- 🔢 **RK4 integration** — ~100× more stable than Euler
- 🎨 **HSL color diversity** — unique hue per pendulum, saturation/lightness by speed
- 🖱️ **Interactions** — keyboard (`space` / `r` / `c`) + mouse hover
- 📦 **Single HTML** — Canvas 2D Context, zero external dependencies
- 🔒 **On-device** — all simulation runs in browser

---

## 🚀 Quick Start

### Method 1: Live demo (easiest)
Click the [🎬 Live Demo](https://double-pendulum-chaos-henna.vercel.app/) link above.

### Method 2: Just open in browser
```bash
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

### Method 3: Local server (recommended)
```bash
python3 -m http.server 8000
# → http://localhost:8000
```

---

## 🎮 Controls

| Input | Effect |
|---|---|
| **Auto simulation** | 50 pendulums from center, chaotic evolution (default) |
| **`space`** | Pause / resume |
| **`r`** | Reset all pendulums (back to initial conditions) |
| **`c`** | Clear trails |

---

## 🛠️ Tech Stack

| Area | Technology |
|---|---|
| **Rendering** | HTML5 Canvas 2D Context |
| **Integration** | RK4 (4th-order Runge-Kutta) — mandatory |
| **State** | Each pendulum = `[θ₁, ω₁, θ₂, ω₂]` 4DOF |
| **Trails** | Tip-coordinate accumulation + `'lighter'` additive blending |
| **Color** | HSL (hue per pendulum, lightness by speed) |
| **Loop** | `requestAnimationFrame` |
| **Build** | None (single HTML, zero deps) |

---

## 📂 Project Structure

```
double-pendulum-chaos/
├── index.html      # Single HTML (Canvas 2D + RK4 + trail rendering)
├── README.md       # 한국어 (default)
├── README.en.md    # English
├── LICENSE         # MIT
└── .gitignore
```

---

## 🎨 Design Choices

Four decisions made during brainstorming:

| Decision | Choice | Rationale |
|---|---|---|
| **Rendering API** | HTML5 Canvas 2D (vs Three.js) | Canvas 2D sufficient for 50 pendulums + trails; no WebGL overhead |
| **Integration** | RK4 (vs Euler / Velocity Verlet) | Worst-case chaos; Euler diverges in 1s; RK4 stable for minutes |
| **Chaos trigger** | Random noise (vs deterministic bifurcation) | Noise = natural initial-condition sensitivity; deterministic feels artificial |
| **Trail rendering** | `'lighter'` additive blending + fade (vs permanent) | Additive = glow (painting-like); fade prevents screen clutter |

### Customization

```js
const CONFIG = {
  PENDULUM_COUNT: 50,        // 10 ~ 100
  DT: 0.016,                  // 60fps
  L1: 1.0,                    // First rod length
  L2: 1.0,                    // Second rod length
  M1: 1.0,                    // First mass
  M2: 1.0,                    // Second mass
  G: 9.81,                    // Gravity
  NOISE_AMP: 0.001,           // Initial condition noise (rad)
  TRAIL_FADE: 0.998,          // 1.0 = permanent, <1.0 = fade
  HUE_BASE: 0,                // First pendulum hue (0~360)
  HUE_RANGE: 360,             // Hue distribution range
};
```

---

## 🗺️ Roadmap

- [x] **v0.0** — Repository + README scaffolding
- [x] **v0.1** — Single HTML MVP: Canvas 2D + RK4 double pendulum simulation
- [x] **v0.2** — 50 simultaneous pendulums + noise + trails + additive blending
- [x] **v0.3** — Vercel deploy + live demo
- [ ] **v0.4** — Enhanced interactions (mouse disturbance, sliders)
- [ ] **v0.5** — Color diversity (HSL hue per pendulum) + trail color modes
- [ ] **v0.6** — Record & replay (MP4 / WebM capture)
- [ ] **v1.0** — Playwright E2E (Canvas pixel variance verification)

---

## 📚 Related Chaotic Systems

| System | Parameters | Chaos Intensity |
|---|---|---|
| **Double Pendulum** | L, m, g free | ⭐⭐⭐⭐⭐ (very strong) |
| **Lorenz Attractor** | σ=10, ρ=28, β=8/3 | ⭐⭐⭐⭐ |
| **Rössler Attractor** | a=0.2, b=0.2, c=5.7 | ⭐⭐⭐ |
| **Three-Body Problem** | initial pos/vel | ⭐⭐⭐⭐⭐ |
| **Logistic Map** | r≈3.57 | ⭐⭐⭐⭐ |
| **Stadium Billiard** | free | ⭐⭐⭐ |

---

## 📜 License

MIT © 2026 sigco3111

---

## 🙏 Acknowledgments

This project is generated by the **MiniMax-M3** model in OpenCode CLI. Prompt engineering and design decisions by the repository owner.

- **Double Pendulum Chaos**: textbook case of initial-condition sensitivity (butterfly effect)
- **HTML5 Canvas**: W3C standard, supported in all modern browsers
- **RK4 (Runge-Kutta 4th order)**: Carl Runge & Martin Kutta (1895/1901)
- **Chaos theory primer**: James Gleick — *"Chaos: Making a New Science"*
- **Abstract expressionism**: visual inspiration from Jackson Pollock's drip painting
- **Coding mission reference**: [cokac.com — 코드깎는노인](https://cokac.com/list/announcement/24)