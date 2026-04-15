# Skipper — DESIGN.md

> AI 투자 채팅앱 Skipper의 디자인 시스템.
> [Stitch DESIGN.md 포맷](https://github.com/VoltAgent/awesome-design-md) 기반 — 9 Required Sections.
> 테마: **Midnight Signal** — Apple 네이티브 감성의 투자 AI 인터페이스

---

## 1. Visual Theme & Atmosphere

Skipper의 디자인은 **Midnight Signal** — iOS 네이티브 앱처럼 깔끔하고 절제된 다크 인터페이스 위에서, 투자 시그널이 선명하게 드러나는 구조. ChatGPT/Gemini의 미니멀 채팅 UX를 기반으로, Coinbase의 금융 신뢰감을 결합한다.

**핵심 특성:**
- **퓨어 블랙 다크모드**: `#000000` 배경 — OLED 최적화, 깊은 몰입감
- **iOS 네이티브 감성**: `backdrop-filter: blur(20px)` 글라스모피즘, 라운드 버블, safe-area 대응
- **봇 아바타 동반 대화**: 모든 AI 메시지에 그라데이션 아바타 아이콘 동반
- **제로 장식**: 색상은 기능에만 사용 — Blue는 인터랙티브/유저, Gold는 강조/프리미엄
- **부드러운 모션**: `cubic-bezier(0.16, 1, 0.3, 1)` ease-out-expo 기반 전체 애니메이션

**디자인 철학:**
- **Apple 원칙** — 퓨어 블랙 + 블러 글라스 헤더/입력창. 라운드 20px 버블. 15px 본문
- **Coinbase 원칙** — Blue(`#0071E3`)는 인터랙티브 요소 전용. 장식 금지
- **Claude 원칙** — AI 응답 본문 `line-height: 1.6`으로 편안한 읽기 리듬

---

## 2. Color Palette & Roles

### Core Palette

| Semantic Name | Hex | Functional Role |
|---------------|-----|-----------------|
| **Skipper Blue** | `#0071E3` | Primary. 유저 말풍선, 포커스 링, 전송 버튼, 인터랙티브 요소 전용 |
| **Pure Black** | `#000000` | 다크모드 캔버스 배경. OLED 최적화 |
| **Surface Dark** | `#1C1C1E` | 카드, AI 말풍선, 입력창 배경 (다크모드) |
| **Gold** | `#D4A853` | Accent. 프리미엄 요소 — 포트폴리오 아이콘, 강조 텍스트, 인텔리전스 카드 |
| **Gold Bright** | `#F5C563` | Gold의 밝은 변형. 호버/활성 상태 |
| **Cyan** | `#64D2FF` | Secondary. 태그 칩, 하이라이트, 보조 정보 |

### Semantic Colors

| Semantic Name | Hex | Functional Role |
|---------------|-----|-----------------|
| **Success** | `#30D158` | 수익(+%), 온라인 상태 |
| **Error** | `#F5A623` | 경고, 변동성 알림 (빨간색 미사용) |
| **Text Primary** | `#F5F5F7` | 다크모드 기본 텍스트 |
| **Text Secondary** | `#86868B` | 보조 텍스트, 타임스탬프, 플레이스홀더 |
| **Border Dark** | `rgba(255,255,255,0.08)` | 다크모드 구분선 |
| **Border Light** | `rgba(0,0,0,0.08)` | 라이트모드 구분선 |

### Message Category Colors

3종 메시지 카테고리는 담백한 배경 tint + 얇은 좌측 border로 구분:

| Category | Style | Text Align |
|----------|-------|------------|
| **NOTICE** | `rgba(245,166,35,0.04)` tint + `2px` border | 좌측 (봇 아바타 동반) |
| **INSIGHT** | `rgba(174,203,247,0.04)` tint + `2px` border | 좌측 (봇 아바타 동반) |
| **BRIEF** | `rgba(135,165,231,0.04)` tint + `2px` border | 좌측 (봇 아바타 동반) |
| **USER** | `#0071E3` solid fill | **우측** |

### Light Mode Overrides

| Token | Dark Value | Light Value |
|-------|-----------|-------------|
| `body background` | `#000000` | `#F2F2F7` |
| `surface` | `#1C1C1E` | `#FFFFFF` |
| `text-primary` | `#F5F5F7` | `#1D1D1F` |
| `text-secondary` | `#86868B` | `#6E6E73` |
| `border` | `rgba(255,255,255,0.08)` | `rgba(0,0,0,0.08)` |
| `bot bubble shadow` | none | `0 1px 3px rgba(0,0,0,0.06)` |

### CSS Custom Properties

```css
:root {
  --ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);
  --transition-theme: 0.5s cubic-bezier(0.16, 1, 0.3, 1);
}

[data-theme="dark"] {
  --color-bg: #000000;
  --color-surface: #1C1C1E;
  --color-text-primary: #F5F5F7;
  --color-text-secondary: #86868B;
  --color-border: rgba(255,255,255,0.08);
}

[data-theme="light"] {
  --color-bg: #F2F2F7;
  --color-surface: #FFFFFF;
  --color-text-primary: #1D1D1F;
  --color-text-secondary: #6E6E73;
  --color-border: rgba(0,0,0,0.08);
}
```

---

## 3. Typography Rules

### Font Families

| Purpose | Font Family | Weights | Source |
|---------|------------|---------|--------|
| 영문 UI/본문 | **Inter** | 300, 400, 500, 600, 700, 800 | Google Fonts CDN |
| 한글 UI/본문 | **Noto Sans KR** | 300, 400, 500, 600, 700, 800 | Google Fonts CDN |

### Full Type Hierarchy

| Role | Size | Weight | Line Height | Usage |
|------|------|--------|-------------|-------|
| Header Title | 16px | 600 | 1.25 | 앱 헤더 "Skipper" |
| Body (Chat) | 15px | 400 | **1.60** | 말풍선 본문 — 읽기 리듬 확보 |
| Body Bold | 15px | 600 | 1.60 | 강조 텍스트, 종목명, 수치 (Gold 색상) |
| Stat Label | 13px | 400 | 1.30 | 통계 카드 라벨 |
| Stat Value | 13px | 600 | 1.30 | 통계 카드 값 |
| Tag | 12px | 500 | 1.20 | 태그 칩, 날짜 구분선 |
| Caption | 12px | 400 | 1.20 | 부제, 상태 텍스트 |
| Nav Label | 10px | 500 | 1.00 | 하단 네비게이션 라벨 |

### Typography Principles

- **Anti-aliasing 필수**: `-webkit-font-smoothing: antialiased; -moz-osx-font-smoothing: grayscale`
- 채팅 본문은 **15px, line-height 1.6** — iOS 메시지 앱과 동일한 읽기감
- Bold 텍스트(`<strong>`)는 **Gold(`#D4A853`)** 색상 — 다크모드에서 시각적 강조
- 라이트모드에서 Bold는 `#C09530`으로 전환

---

## 4. Component Stylings

### 4.1 Message Bubbles

**AI 메시지 (Bot):**
- 좌측 정렬, `max-width: 85%`
- Border-radius: **`20px 20px 20px 6px`** (좌하단만 작게 — 말꼬리 효과)
- Padding: `12px 16px`
- 다크: `background: #1C1C1E; color: #F5F5F7`
- 라이트: `background: #FFF; box-shadow: 0 1px 3px rgba(0,0,0,0.06)`
- **봇 아바타**: 28px 원형, `linear-gradient(135deg, #0071E3, #64D2FF)`, 별 아이콘
- 입장 애니메이션: `fadeUp 0.3s ease-out-expo`

**USER 메시지:**
- **우측 정렬**, `max-width: 80%`
- Background: `#0071E3`, Color: `#FFFFFF`
- Border-radius: **`20px 20px 6px 20px`** (우하단만 작게)
- Padding: `12px 16px`

### 4.2 Stat Card (메시지 내 데이터)

- 말풍선 안에 인라인 배치
- `border-radius: 12px`, `padding: 12px`
- Background: `rgba(128,128,128,0.08)`
- Stat Row: `display:flex; justify-content:space-between; padding:6px 0`
- Row 간 구분선: `1px solid rgba(255,255,255,0.06)` (다크) / `rgba(0,0,0,0.06)` (라이트)

### 4.3 Tag Chip

- `display: inline-block`, `padding: 3px 10px`, `border-radius: 12px`
- 다크: `background: rgba(0,113,227,0.15); color: #64D2FF`
- 라이트: `background: rgba(0,113,227,0.08); color: #0071E3`
- Font: 12px, weight 500

### 4.4 Input Field

**Chat Input:**
- `border-radius: 24px` (완전 라운드 필)
- Padding: `12px 48px 12px 16px` (우측 전송 버튼 공간)
- 다크: `background: #1C1C1E; border: 1px solid rgba(255,255,255,0.1)`
- 라이트: `background: #FFF; border: 1px solid rgba(0,0,0,0.1)`
- Focus: `border-color: #0071E3; box-shadow: 0 0 0 3px rgba(0,113,227,0.15)`
- Placeholder: `color: #86868B`

**전송 버튼:**
- 32px 원형, `background: #0071E3`
- 입력 없을 때 `opacity: 0.4`, 입력 있을 때 `opacity: 1`
- Active: `scale(0.9)`

### 4.5 Bot Avatar

- 28px 원형
- `background: linear-gradient(135deg, #0071E3, #64D2FF)`
- 내부: 별(star) SVG 아이콘, white stroke
- 매 AI 메시지마다 좌측 하단에 배치

### 4.6 Portfolio Button

- 40px 원형
- 다크: `background: #1C1C1E; color: #D4A853`
- 라이트: `background: #F0F0F5; color: #C09530`
- Hover: `scale(1.08)`, Active: `scale(0.95)`

### 4.7 Navigation

**App Header:**
- `backdrop-filter: blur(20px)`, 반투명 배경
- safe-area 대응: `padding-top: max(env(safe-area-inset-top), 12px)`
- 좌: 봇 아바타 + "Skipper" + 온라인 도트(#30D158)
- 우: 테마 토글 버튼

**Bottom Navigation (4탭):**
- `backdrop-filter: blur(20px)`, 반투명 배경
- 탭: 채팅 / 히스토리 / 포트폴리오 / 설정
- Active: `color: #0071E3`, Inactive: `#86868B` (다크) / `#6E6E73` (라이트)
- 아이콘 22px + 라벨 10px

**Online Indicator:**
- 8px 원형, `background: #30D158`, `box-shadow: 0 0 6px rgba(48,209,88,0.5)`

---

## 5. Layout Principles

### Phone Frame

- `max-width: 430px`, 중앙 정렬
- `height: 100dvh` (dynamic viewport height)
- Flex column 구조: Header → Chat Area (flex:1) → Input → Bottom Nav

### Spacing

- 말풍선 간격: `margin-bottom: 16px`
- Chat area padding: `16px`
- Input area padding: `12px 16px`, `padding-bottom: max(env(safe-area-inset-bottom), 12px)`
- 봇 아바타-말풍선 gap: `8px`

### Overflow

- Chat area: `overflow-y: auto; -webkit-overflow-scrolling: touch`
- 스크롤바 숨김: `::-webkit-scrollbar { width: 0 }`
- `scroll-behavior: smooth`

---

## 6. Depth & Elevation

**글라스모피즘 기반** — box-shadow 대신 `backdrop-filter: blur(20px)` + 반투명 배경:

| Level | Style | Usage |
|-------|-------|-------|
| **Glass** | `backdrop-filter: blur(20px)` + `rgba` bg | 헤더, 입력창, 하단 내비 |
| **Surface** | `#1C1C1E` (다크) / `#FFF` (라이트) | AI 말풍선, 입력 필드, 카드 |
| **Inline** | `rgba(128,128,128,0.08)` | 말풍선 내부 stat 카드 |
| **Shadow** (라이트 전용) | `0 1px 3px rgba(0,0,0,0.06)` | AI 말풍선 (라이트모드만) |

---

## 7. Do's and Don'ts

### Do's
- ✓ 모든 AI 메시지에 **봇 아바타** 동반 (28px, 그라데이션 원형)
- ✓ 말풍선은 **20px 라운드** — iOS 메시지 앱 감성
- ✓ 헤더/입력/내비에 `backdrop-filter: blur(20px)` 글라스 효과
- ✓ `data-theme` 속성으로 다크/라이트 전환 — CSS 변수 기반
- ✓ Bold 텍스트는 Gold(`#D4A853`) — 시각적 강조 포인트
- ✓ 전송 버튼은 입력 유무에 따라 `opacity` 전환
- ✓ 모든 애니메이션 `ease-out-expo` 통일
- ✓ safe-area-inset 대응 필수

### Don'ts
- ✗ 다크모드 배경에 Navy 사용 금지 — **퓨어 블랙(#000)** 전용
- ✗ 말풍선에 좌측 컬러 border 사용 금지 — 라운드 버블만
- ✗ 하단 내비에 텍스트 없는 아이콘 금지 — **아이콘 + 10px 라벨** 세트
- ✗ `box-shadow`를 다크모드에서 사용 금지 — 라이트모드 전용
- ✗ 빨간색 사용 금지 — 경고는 Gold/Amber 톤
- ✗ 메시지 입장 시 애니메이션 생략 금지 — `fadeUp` 필수

---

## 8. Responsive Behavior

### Breakpoints

| Context | Strategy |
|---------|----------|
| Mobile (기본) | `max-width: 430px` phone-frame, 전체 화면 |
| Tablet/Desktop | phone-frame 중앙 정렬, 좌우 여백 자동 |

### Touch Targets
- 전송 버튼: 32px (시각) / 44px (히트 영역)
- 하단 내비 탭: 44px 이상 터치 영역
- 포트폴리오 버튼: 40px
- 테마 토글: 32px (시각) + hover 영역

### Safe Area
- 헤더: `padding-top: max(env(safe-area-inset-top), 12px)`
- 입력창: `padding-bottom: max(env(safe-area-inset-bottom), 12px)`
- 하단 내비: `padding-bottom: max(env(safe-area-inset-bottom), 8px)`

### Theme Transition
- 전체 테마 전환: `0.5s ease-out-expo`
- `localStorage`에 `skipper-theme` 저장

---

## 9. Agent Prompt Guide

### Quick Color Reference

```
Primary:       #0071E3   Skipper Blue — 유저 말풍선, 전송 버튼, 포커스 링, 액티브 탭
Background:    #000000   Pure Black — 다크모드 캔버스 (OLED)
Surface:       #1C1C1E   AI 말풍선, 입력창, 카드 배경
Gold:          #D4A853   프리미엄, 포트폴리오, bold 강조 텍스트
Cyan:          #64D2FF   태그 칩, 보조 하이라이트
Success:       #30D158   수익(+), 온라인 도트
Text Primary:  #F5F5F7   기본 텍스트 (다크)
Text Secondary:#86868B   보조 텍스트, placeholder
```

### Ready-to-Use Prompts

**전체 레이아웃 생성 시:**
> 퓨어 블랙(#000) 다크모드, max-width 430px phone-frame. 상단 헤더(봇아바타+Skipper+온라인도트, 우:테마토글), backdrop-filter blur(20px). 하단 4탭 내비(채팅/히스토리/포트폴리오/설정). 채팅 입력창 24px 라운드 필, 전송버튼 32px 원형 #0071E3.

**채팅 메시지 생성 시:**
> AI 메시지: 좌측 정렬, 28px 봇아바타(blue→cyan 그라데이션) 동반. 배경 #1C1C1E, border-radius 20px 20px 20px 6px. 유저 메시지: 우측 정렬, #0071E3, border-radius 20px 20px 6px 20px. 본문 15px line-height 1.6. Bold=Gold(#D4A853). fadeUp 애니메이션.

**Stat 카드 생성 시:**
> 말풍선 안 인라인 카드, border-radius 12px, background rgba(128,128,128,0.08). stat-row: flex space-between, 13px, 구분선 rgba(255,255,255,0.06). 값에 color #30D158(수익) 적용.

### Core Iteration Rules

1. **퓨어 블랙 + Blue 인터랙티브 전용** — 배경은 #000, Blue는 기능에만
2. **20px 라운드 버블 + 봇 아바타 필수** — iOS 메시지 감성
3. **backdrop-filter blur(20px)** — 헤더, 입력창, 하단 내비 글라스 효과
4. **AI 응답 line-height 1.6** — 읽기 리듬 확보
5. **Bold = Gold** — 강조 텍스트는 #D4A853
6. **fadeUp 애니메이션** — 모든 메시지 입장
7. **safe-area 대응** — env() 함수 필수
8. **다크↔라이트 0.5s 전환** — data-theme 기반
