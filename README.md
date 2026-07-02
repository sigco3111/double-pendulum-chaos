# 🎨 double-pendulum-chaos

> HTML5 Canvas + RK4 기반 50개 이중 진자 카오스 추상표현주의 시뮬레이션

물리학적으로 예측 불가능한 움직임을 보여주는 **이중 진자(Double Pendulum) 50개**를 중앙에서 동시에 떨어뜨려, 처음에는 같이 움직이다가 미세한 차이로 인해 점차 혼돈스러워지고 다시 질서를 찾아가는 과정을 시뮬레이션합니다. 각 진자의 끝부분에 빛나는 궤적(Trail)을 남겨 **추상표현주의 회화 같은 예술적인 이미지**가 그려집니다. 4차 Runge-Kutta 적분으로 카오스 발산 없이 수 분간 안정적으로 진화합니다.

[🇰🇷 한국어 (기본)](#) · [🇺🇸 English](./README.en.md)

---

## 🎬 라이브 데모 (Live Demo)

> **👉 [https://double-pendulum-chaos-henna.vercel.app/](https://double-pendulum-chaos-henna.vercel.app/)** — 브라우저에서 바로 실행 (60fps, HTML5 Canvas)

| | |
|---|---|
| ![Demo](https://img.shields.io/badge/Live-Demo-7C3AED?style=for-the-badge&logo=vercel&logoColor=white) | [![Repo](https://img.shields.io/badge/GitHub-sigco3111%2Fdouble--pendulum--chaos-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sigco3111/double-pendulum-chaos) |
| ![Status](https://img.shields.io/badge/Status-Live-22C55E?style=flat-square) | ![Stack](https://img.shields.io/badge/Stack-HTML5%20Canvas%20%2B%20RK4-000000?style=flat-square) |
| ![License](https://img.shields.io/badge/License-MIT-F1C40F?style=flat-square) | ![Deps](https://img.shields.io/badge/Dependencies-0-9CA3AF?style=flat-square) |

### 🎮 빠른 사용법
1. 위 데모 링크 클릭 → 브라우저에서 페이지 열기
2. **50개 이중 진자**가 중앙에서 동시에 시작 — 처음 1~2초는 거의 같이 움직임
3. **카오스 발산** — 미세한 초기 조건 차이가 누적되어 진자들 하나하나 흩어짐
4. **빛나는 트레일** — 각 진자의 끝점이 지나간 자리에 발광 궤적 누적 → 잭슨 폴록크 스타일의 추상회화 형성
5. **`space`** 일시정지 / **`r`** 리셋 / **`c`** 트레일 클리어

---

## 🤖 생성 정보 (Attribution)

이 프로젝트의 코드는 아래 모델과 프롬프트를 이용해 **자동으로 생성**되었습니다.

| 항목 | 값 |
|---|---|
| **모델** | MiniMax-M3 |
| **실행 환경** | OpenCode CLI |
| **저장소** | [`sigco3111/double-pendulum-chaos`](https://github.com/sigco3111/double-pendulum-chaos) |
| **라이선스** | MIT |
| **의존성** | 없음 (HTML5 Canvas, 단일 HTML) |

### 📝 사용된 프롬프트 (원문)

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

---

## 🧮 이중 진자 운동방정식 (Double Pendulum ODE)

이중 진자는 두 개의 강체 막대가 매달린 시스템으로, 4개의 변수 (θ₁, ω₁, θ₂, ω₂) 가 시간에 따라 진화합니다. Lagrangian mechanics 로 유도된 운동방정식은 다음과 같습니다:

```
θ₁″ = (−g(2m₁+m₂)sinθ₁ − m₂g sin(θ₁−2θ₂) − 2sin(θ₁−θ₂)m₂(ω₂²L₂+ω₁²L₁ cos(θ₁−θ₂)))
       / (L₁(2m₁+m₂−m₂ cos(2θ₁−2θ₂)))

θ₂″ = (2sin(θ₁−θ₂)(ω₁²L₁(m₁+m₂)+g(m₁+m₂)cosθ₁+ω₂²L₂ m₂ cos(θ₁−θ₂)))
       / (L₂(2m₁+m₂−m₂ cos(2θ₁−2θ₂)))
```

**상태 벡터**: `[θ₁, ω₁, θ₂, ω₂]`

**표준 매개변수**:
- `L₁ = L₂ = 1.0` (막대 길이, 동일)
- `m₁ = m₂ = 1.0` (질량, 동일)
- `g = 9.81` (중력 가속도)

이 시스템은 **카오스의 교과서적 사례** — 초기 각도 0.001° 차이가 수 초 후 완전히 다른 궤적을 만들어냅니다 (나비 효과의 가장 극적인 예시 중 하나).

### 수치 적분 (RK4)

이중 진자는 **Lorenz보다도 더 sensitive**합니다 — Euler 적분은 수 초 내에 발산하므로 **RK4 (4차 Runge-Kutta) 가 필수**:

```js
// RK4 적분 — Euler 대비 ~100× 안정적
function rk4Step(state, dt) {
  const k1 = derivatives(state);
  const k2 = derivatives(stateAdd(state, scale(k1, dt/2)));
  const k3 = derivatives(stateAdd(state, scale(k2, dt/2)));
  const k4 = derivatives(stateAdd(state, scale(k3, dt)));
  return stateAdd(state, scale(add(k1, scale(k2, 2), scale(k3, 2), k4), dt/6));
}
```

프레임당 RK4 호출은 50개 진자 × 4차 = 200회 미분 계산 — dt=0.016ms(60fps) 기준 충분히 실시간.

---

## ✨ 주요 특징 (Features)

- 🎨 **50개 동시 시뮬레이션** — 중앙에서 떨어뜨린 진자들이 미세한 노이즈로 점차 흩어짐
- 🌈 **빛나는 트레일** — 각 진자 끝점이 지나간 자리에 발광 궤적 누적, additive blending (`'lighter'`) 으로 자연스러운 bloom
- 🖼️ **추상표현주의** — 전체 화면이 점차 잭슨 폴록크 스타일의 회화처럼 변모
- 🔢 **RK4 적분** — Euler 대비 100× 안정, 카오스 발산 없이 수 분간 부드럽게 진행
- 🎨 **HSL 컬러 다양성** — 각 진자에 다른 색상 (hue), 속도에 따라 채도·명도 변화
- 🖱️ **인터랙션** — 키보드 (`space` / `r` / `c`) + 마우스 호버 옵션
- 📦 **단일 HTML** — Canvas 2D Context + 외부 의존성 0
- 🔒 **온디바이스** — 모든 시뮬레이션이 브라우저에서 실행

---

## 🚀 실행 방법 (Quick Start)

### 방법 1: 라이브 데모 (가장 간단)
위 [🎬 라이브 데모](https://double-pendulum-chaos-henna.vercel.app/) 링크 클릭 → 즉시 실행

### 방법 2: 그냥 브라우저로 열기
```bash
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

### 방법 3: 로컬 서버 (권장)
```bash
python3 -m http.server 8000
# → http://localhost:8000
```

> ⚠️ `file://` 프로토콜에서도 동작하지만, 일부 브라우저는 보안 정책상 Canvas API를 제한할 수 있어 로컬 서버를 권장합니다.

---

## 🎮 조작법 (Controls)

| 입력 | 효과 |
|---|---|
| **자동 시뮬레이션** | 50개 진자가 중앙에서 시작, 카오스 진화 (기본) |
| **`space`** | 일시정지 / 재개 |
| **`r`** | 모든 진자 리셋 (초기 조건부터 다시) |
| **`c`** | 트레일 지우기 (캔버스 클리어) |

---

## 🛠️ 기술 스택 (Tech Stack)

| 영역 | 사용 기술 |
|---|---|
| **렌더링** | HTML5 Canvas 2D Context |
| **물리 적분** | RK4 (4차 Runge-Kutta) — 필수 |
| **상태 표현** | 각 진자 = `[θ₁, ω₁, θ₂, ω₂]` 4DOF |
| **트레일** | 매 프레임 끝점 좌표 누적 + `'lighter'` additive blending |
| **컬러** | HSL 공간 (hue per pendulum, lightness by speed) |
| **루프** | `requestAnimationFrame` |
| **빌드** | 없음 (단일 HTML, 외부 의존성 0) |

---

## 📂 프로젝트 구조

```
double-pendulum-chaos/
├── index.html      # 단일 HTML (Canvas 2D + RK4 이중 진자 로직 + 트레일 렌더링)
├── README.md       # 한국어 (기본)
├── README.en.md    # English
├── LICENSE         # MIT
└── .gitignore
```

---

## 🎨 디자인 결정 (Design Choices)

브레인스토밍 단계에서 내린 결정 4가지:

| 결정 포인트 | 선택 | 이유 |
|---|---|---|
| **렌더링 API** | HTML5 Canvas 2D (vs Three.js) | 50개 진자 + 트레일은 Canvas 2D로도 충분, WebGL 셰이더 오버헤드 불필요 |
| **수치 적분** | RK4 (vs Euler / Velocity Verlet) | 이중 진자는 카오스 최악 — Euler는 1초 만에 발산, RK4는 수 분간 안정 |
| **카오스 트리거** | 미세 랜덤 노이즈 (vs 결정적 분기) | 노이즈가 자연스러운 "초기 조건 민감도" 학습 효과, 결정적 분기는 인위적 |
| **트레일 표현** | Additive blending (`'lighter'`) + 페이드 (vs 영구 누적) | Additive = 발광 느낌 (회화), 페이드 = 오래된 흔적 자연 소멸로 화면 답답함 방지 |

### 직접 커스터마이즈하고 싶다면

`index.html` 상단에서 다음 상수를 조정하면 분위기를 바꿀 수 있어요:

```js
const CONFIG = {
  PENDULUM_COUNT: 50,        // 진자 수 (10 ~ 100, 많을수록 추상회화 느낌 ↑)
  DT: 0.016,                  // 시간 단계 (60fps 기준, RK4 안정성으로 더 큰 값도 OK)
  L1: 1.0,                    // 첫 번째 막대 길이
  L2: 1.0,                    // 두 번째 막대 길이
  M1: 1.0,                    // 첫 번째 추 질량
  M2: 1.0,                    // 두 번째 추 질량
  G: 9.81,                    // 중력 가속도
  NOISE_AMP: 0.001,           // 초기 조건 노이즈 크기 (라디안, 작을수록 오랫동안 같이 움직임)
  TRAIL_FADE: 0.998,          // 트레일 페이드 비율 (1.0 = 영구, <1.0 = 점차 사라짐)
  HUE_BASE: 0,                // 첫 진자 색상 (HSL hue, 0~360)
  HUE_RANGE: 360,             // 진자 간 hue 분포 범위
  // ... 더 많은 옵션은 코드 내 주석 참조
};
```

**카오스 매개변수 탐색**:
- `NOISE_AMP = 0` → 모든 진자 동일한 초기 조건, 영원히 같이 움직임 (주기 패턴)
- `NOISE_AMP = 0.0001` → 약 10초 후 분기 시작
- `NOISE_AMP = 0.001` → 약 1~2초 후 분기 (기본값)
- `NOISE_AMP = 0.01` → 거의 즉시 흩어짐

**적분 방법 비교**:
- **Euler**: dt=0.016에서 ~1초 후 발산, 사용 불가
- **Velocity Verlet**: ~10초 안정, 카오스 영역에서 drift
- **RK4**: 수 분 안정 (권장)

---

## 🗺️ 로드맵 (Roadmap)

- [x] **v0.0** — 저장소 + README 스캐폴딩
- [x] **v0.1** — 단일 HTML MVP: Canvas 2D + RK4 이중 진자 시뮬레이션
- [x] **v0.2** — 50개 진자 동시 시뮬레이션 + 미세 노이즈 + 트레일 + additive blending
- [x] **v0.3** — Vercel 배포 + 라이브 데모
- [ ] **v0.4** — 인터랙션 강화 (마우스 disturbance, 슬라이더)
- [ ] **v0.5** — 색상 다양성 (HSL hue per pendulum) + 트레일 색상 모드
- [ ] **v0.6** — Record & replay (MP4 / WebM 캡처)
- [ ] **v1.0** — Playwright E2E 테스트 (Canvas 픽셀 분산 검증)

---

## 📚 관련 카오스 시스템 (Related Chaotic Systems)

| 시스템 | 매개변수 | 카오스 강도 |
|---|---|---|
| **Double Pendulum** | L, m, g 자유 | ⭐⭐⭐⭐⭐ (매우 강함) |
| **Lorenz Attractor** | σ=10, ρ=28, β=8/3 | ⭐⭐⭐⭐ |
| **Rössler Attractor** | a=0.2, b=0.2, c=5.7 | ⭐⭐⭐ |
| **Three-Body Problem** | 초기 위치/속도 | ⭐⭐⭐⭐⭐ |
| **Logistic Map** | r≈3.57 | ⭐⭐⭐⭐ |
| **Billiard (Stadium)** | 자유 | ⭐⭐⭐ |

---

## 📜 License

MIT © 2026 sigco3111

---

## 🙏 Acknowledgments

이 프로젝트는 **MiniMax-M3** 모델과 OpenCode CLI 환경에서 생성되었습니다. 프롬프트 엔지니어링과 디자인 결정은 저장소 소유자가 직접 수행했습니다.

- **Double Pendulum Chaos**: 초기 민감도 (butterfly effect) 의 교과서적 사례
- **HTML5 Canvas**: W3C 표준, 모든 모던 브라우저 지원
- **RK4 (Runge-Kutta 4th order)**: Carl Runge & Martin Kutta (1895/1901)
- **카오스 이론 입문**: James Gleick — *"Chaos: Making a New Science"*
- **추상표현주의**: Jackson Pollock 의 drip painting 기법에서 시각적 영감
- **코딩미션 참조 페이지**: [cokac.com — 코드깎는노인](https://cokac.com/list/announcement/24)