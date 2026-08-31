# 🌲 미스틱 포레스트 보크셀 (Mystic Forest Voxel)

로우폴리 보크셀 풍의 신비로운 숲을 탐험할 수 있는 **2.5D 브라우저 게임**입니다. `WASD` 또는 방향키로 주인공을 움직이고, 3명의 동료(`thief` / `swordsman` / `wizard`)가 자동으로 대열을 따라옵니다. 마우스 드래그로 지도를 회전하고 휠로 줌인·줌아웃할 수 있습니다.

[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub%20Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white)](https://sigco3111.github.io/mystic-forest-three/)
[![Three.js](https://img.shields.io/badge/Three.js-0.177-black?style=for-the-badge&logo=three.js&logoColor=white)](https://threejs.org/)
[![Vite](https://img.shields.io/badge/Vite-6.x-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

라이브 데모 : https://sigco3111.github.io/mystic-forest-three/

---

## ✨ 게임 소개

플레이어와 3명의 동료(`companion`)는 **2D 스프라이트**로 표시되고, 이동 방향에 맞춰 8방향歩行 애니메이션이 자동으로 재생됩니다. 3D 배경은 **Three.js**로 렌더링된 로우폴리 보크셀 풍 지형입니다.

### 🗺️ 세계 구성

- **지형 블록** — 잔디(grass) · 흙(dirt) · 바위(rock) · 수면(water) · 석재길(stone path)을 1×1 보크셀 그리드로 자동 생성
- **자연 오브젝트** — 소나무(pine) · 고대 거목(ancient tree, 보라빛 캐노피 포함) · 분홍색 가버섯(mushroom) · 흩어진 돌 56개
- **신비 오브젝트** — 청록색/보라색 **발광 크리스털**(octahedron + 부서진 파편 4개 + 그림자 디스크), **4개의 랜턴**(색상별 PointLight 연결)
- **구조물** — 다리(5개 plank + 양옆 rail), 중심부 **돌 원형**(24개 타일 + 디스크), 시냇물과 연못

### 🎮 조작법

| 키 / 입력 | 동작 |
|---|---|
| `W` / `A` / `S` / `D` | 플레이어 이동 |
| `↑` `↓` `←` `→` (화살표 키) | 플레이어 이동 |
| 마우스 드래그 | 카메라 회전 (`OrbitControls`) |
| 마우스 휠 | 줌 인 / 줌 아웃 |

> 키보드 입력 시 브라우저 기본 스크롤이 막혀, 캔버스 안에서만 자유롭게 이동할 수 있습니다.

### 🤖 동료 시스템

3명의 동료는 **Trail 기반**으로 플레이어를 따라옵니다:

1. 플레이어가 움직일 때마다 `companionTrail`에 위치/방향/누적거리 기록
2. 각 동료의 간격(`thief` 0.78 / `swordsman` 1.56 / `wizard` 2.34)에 맞춰 트레일을 선형 보간해 목표 위치 산출
3. `exp(-delta * 14)` 알파로 부드럽게 보간(lerp) — 즉시 점프 없이 자연스러운 대열 이동
4. 플레이어 이동 중일 때만 보행 애니메이션 재생, 멈춰 있으면 idle 프레임 고정
5. 모든 동료 스프라이트는 카메라 방향으로 항상 정면(face camera)

---

## 🚀 실행 방법

### 로컬 개발 서버

```bash
npm install
npm run dev
```

실행 후 터미널에 출력되는 로컬 URL(기본 `http://127.0.0.1:5173`)을 브라우저에서 여세요.

### 프로덕션 빌드

```bash
npm run build      # tsc && vite build → dist/
npm run preview    # dist/ 로컬 프리뷰
```

빌드 결과물은 `dist/`에 생성되며, `base: '/mystic-forest-three/'`가 적용된 상태로 GitHub Pages에서 그대로 서빙됩니다.

---

## 🧰 사용 기술

| 기술 | 용도 |
|---|---|
| **Three.js** (`^0.177`) | 3D 렌더링 — 지오메트리(BoxGeometry / CylinderGeometry / OctahedronGeometry / DodecahedronGeometry / ConeGeometry / CircleGeometry / PlaneGeometry / BufferGeometry), 머티리얼(MeshStandardMaterial / MeshBasicMaterial / PointsMaterial), 조명(HemisphereLight / DirectionalLight / PointLight), OrthographicCamera, OrbitControls, FogExp2, PCFSoftShadowMap |
| **Vite** (`^6.4`) | 개발 서버 / HMR / 프로덕션 빌드 / `BASE_URL` 자산 경로 처리 |
| **TypeScript** (`^5.8`) | 게임 로직, 입력 처리, 스프라이트 방향 enum(`PlayerDirection`), 동료 타입(`Companion`), 트레일 타입(`TrailPoint`) |
| **HTML Canvas + WebGL** | 브라우저 실시간 렌더링 |

---

## 🖼️ 사용한 Codex 스킬

| 스킬 | 용도 |
|---|---|
| **Image Gen** | 텍스처 아틀라스 이미지 생성 |
| **Generate 2D Sprite** | 8방향 플레이어 + 4방향 동료 3명 캐릭터의 보행 애니메이션 시트 생성, 투명 PNG화, 프레임 분할 |
| **Playwright Interactive** | 동작 검증 / 라이브 데모 캡처 |

## 🎨 생성된 텍스처 / 스프라이트 자산

| 파일 | 용도 |
|---|---|
| `public/textures/mystic-forest-atlas.png` | 잔디 · 흙 · 바위 · 수피 · 솔잎 · 수면 · 석재길을 묶은 3×3 머티리얼 아틀라스 |
| `public/textures/crystal-emissive-atlas.png` | 청록 / 보라 발광 크리스털 전용 emissive 아틀라스 |
| `public/textures/mushroom-cap-pink-v2.png` | 갓버섯 갓 부분 고대비 핑크 텍스처 |
| `public/textures/mushroom-cap-pink.png` | 갓버섯 초기 버전(v2 채택) |
| `public/sprites/player-walk-{down,down-left,left,up-left,up,up-right,right,down-right}/sheet-transparent.png` | 주인공 8방향 보행 시트(2×2 프레임) |
| `public/sprites/companions/{thief,swordsman,wizard}/sheet-transparent.png` | 동료 캐릭터 4방향 보행 시트(4×4 프레임) |

> 캐릭터 시트 디렉토리에는 원본 시트(`raw-sheet.png`), 클린 시트(`raw-sheet-clean.png`), 투명 시트(`sheet-transparent.png`), 프레임 분할본(`walk-1.png` ~ `walk-4.png`), 미리보기 GIF, 그리고 메타데이터(`pipeline-meta.json` / `prompt-used.txt`)가 함께 들어 있습니다.

---

## 🗂️ 프로젝트 구조

```
mystic-forest-three/
├── index.html                  # 진입점 — <html lang="ko"> 한글 메타
├── package.json                # vite / three / typescript
├── tsconfig.json               # strict 모드, ES2022 타깃
├── vite.config.ts              # base: '/mystic-forest-three/'
├── src/
│   ├── main.ts                 # 게임 본체 (945줄)
│   └── style.css               # 캔버스 풀스크린 + 다크 배경
└── public/
    ├── textures/
    │   ├── mystic-forest-atlas.png
    │   ├── crystal-emissive-atlas.png
    │   ├── mushroom-cap-pink.png
    │   └── mushroom-cap-pink-v2.png
    └── sprites/
        ├── player-walk-{8방향}/    # 주인공 8방향 시트
        └── companions/
            ├── thief/             # 도적
            ├── swordsman/         # 검사
            └── wizard/            # 마법사
```

---

## 🏗️ 아키텍처 핵심

### 1) 지형 생성 — `terrainHeight` / `isPath` / `isWater`

`(-8..8, -6..6)` 범위 17×13 = **221개 보크셀**을 한 번에 생성합니다. 각 셀에 대해:

```text
terrainHeight(x, z) = clamp(0.65 + edge * 0.45
                                + 0.35 * sin(x * 0.8)
                                + 0.25 * cos(z * 0.9)
                                + 0.45 * sin((x + z) * 0.42)
                                + (x > 4 && z < -1 ? 0.9 : 0),
                           0.45, 2.8)
```

- **edge** — 맵 가장자리의 단차(테두리가 높아지는 자연스러운 모양)
- **ridge** — 3개의 sin/cos 합으로 구릉과 골짜기
- **plateau** — 우측 후방에 평지 추가
- **isPath** — 시계방향으로 휘어지는 흙길 + 동쪽 직진길 + 중앙 광장
- **isWater** — 시냇물(곡선 분기) + 연못(원형)

### 2) 플레이어 입력 — 카메라 상대 좌표

`cameraGroundBasis()`가 카메라 행렬에서 우측/위쪽 벡터를 추출해 **카메라가 어느 방향을 보든 `WASD`가 직관적으로 작동**하도록 만들어 줍니다. 입력 벡터를 8방향 중 가장 가까운 옥탄트로 매핑(`Math.round(angle / π/4) + 8) % 8`)해 `PlayerDirection` enum에 대입합니다.

### 3) 스프라이트 프레임 — 텍스처 아틀라스 offset

플레이어(2×2)와 동료(4×4) 모두 한 장의 시트 텍스처를 `repeat` + `offset`으로 잘라 사용합니다:

```text
frame (col, row) → offset.set(col / cols, (rows - 1 - row) / rows)
```

오른쪽·우상·우하 방향은 **왼쪽 시트를 좌우 반전**(`sprite.scale.x = -1`)해 재사용 — 8방향 시트를 절반만 생성해도 되는 절약 구조입니다.

### 4) 동료 트레일 — Trail 기반 보간

```text
매 프레임:
  player 이동 → trail.push({ position, direction, distance })
  각 동료 spacing(0.78 / 1.56 / 2.34)에 맞춰 trail 선형 보간
  lerp(sample.position, 1 - exp(-delta * 14))로 부드럽게 추종
```

### 5) 조명 / 분위기

- **HemisphereLight** — 위쪽 차가운 하늘(`0xb7f5ff`) ↔ 아래쪽 어두운 풀(`0x213412`)
- **DirectionalLight × 2** — 달빛(차가운 청백색, 그림자 활성) + 보라색 보조광(fill)
- **PointLight × 4 고정 + 4 랜턴당 1개** — 발광 크리스털과 랜턴이 주변을 푸르게/보라스럽게 물들임
- **FogExp2** — 짙은 남색 안개로 원거리 페이드아웃, 신비로운 분위기 강화
- **별 180개** — `BufferGeometry` + `PointsMaterial`로 박공 위에 박힌 작은 빛 입자

---

## 🎮 게임플레이 팁

1. **카메라 회전** — 마우스 드래그로 지도를 회전시키면, 이후의 `WASD`는 항상 카메라 기준의 직관적인 방향으로 작동합니다
2. **줌 인/아웃** — 휠로 줌인해 크리스털의 파편 디테일을 확인하거나, 줌아웃해 다리·돌 원형·고대 거목의 전체 배치를 감상할 수 있습니다
3. **이동 멈춤** — 입력을 멈추면 주인공과 동료 모두 idle 프레임으로 고정되고, 카메라가 주인공을 부드럽게 따라옵니다
4. **동료 대열** — `wizard`는 가장 뒤, `swordsman`은 중간, `thief`는 가장 가까이에서 플레이어를 호위합니다

---

## 📜 라이선스

원본 저장소 [`miya123123/mystic-forest-three`](https://github.com/miya123123/mystic-forest-three)의 소스를 한글화 + 한국어 README로 다시 배포한 미러입니다. 본 저장소는 포크가 아닌 **원본과 동일한 이름의 한글화 미러**로 운영됩니다.
