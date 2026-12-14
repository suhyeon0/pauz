---
name: "pauz"
description: >
  pauz의 UI 디자인 원칙, 토큰, 컴포넌트 사용 규칙을 정의합니다.
  UI를 구현하거나 수정할 때 이 문서를 참고합니다.
version: "0.1.0"
platforms: []
frameworks: []
last_updated: "2026-12-15"
---

# pauz Design System

> 상태: 초안. 확정된 규칙과 값을 아래에 기록합니다.

## 목적과 적용 범위

- 대상 제품:
- 적용 플랫폼:
- 디자인 원본 및 코드 경로:

## 디자인 원칙

### 원칙 이름

- 의미:
- 적용 방법:
- 피해야 할 패턴:

## 디자인 토큰

### 색상

출처: [Figma 선택 영역](https://www.figma.com/design/rlvClfoazlW9ZJgkt0r4Zk?node-id=818-2465). 선택 영역에서 조회된 이름과 값을 그대로 기록했습니다. `var(...)` 형식은 CSS 변수 참조입니다.

#### Atomic / black-alpha

| 토큰 | 값 |
| --- | --- |
| `var(--color-atomic-black-alpha-50)` | `#0000000d` |
| `var(--color-atomic-black-alpha-100)` | `#00000014` |
| `var(--color-atomic-black-alpha-200)` | `#0000001f` |
| `var(--color-atomic-black-alpha-300)` | `#0000002e` |
| `var(--color-atomic-black-alpha-400)` | `#0000003d` |
| `var(--color-atomic-black-alpha-500)` | `#00000052` |
| `var(--color-atomic-black-alpha-600)` | `#00000070` |
| `var(--color-atomic-black-alpha-700)` | `#0000008f` |
| `var(--color-atomic-black-alpha-800)` | `#000000b8` |
| `var(--color-atomic-black-alpha-900)` | `#000000e0` |

#### Atomic / common

| 토큰 | 값 |
| --- | --- |
| `var(--color-atomic-common-00)` | `#ffffff` |
| `var(--color-atomic-common-100)` | `#000000` |

#### Atomic / gray

| 토큰 | 값 |
| --- | --- |
| `var(--color-atomic-gray-50)` | `#f7f7f8` |
| `var(--color-atomic-gray-100)` | `#eaeaeb` |
| `var(--color-atomic-gray-200)` | `#ceced0` |
| `var(--color-atomic-gray-300)` | `#afafb1` |
| `var(--color-atomic-gray-400)` | `#8e8e91` |
| `var(--color-atomic-gray-500)` | `#6c6b6f` |
| `var(--color-atomic-gray-600)` | `#4a494d` |
| `var(--color-atomic-gray-700)` | `#2a292e` |
| `var(--color-atomic-gray-800)` | `#212024` |
| `var(--color-atomic-gray-900)` | `#171719` |

#### Atomic / green

| 토큰 | 값 |
| --- | --- |
| `var(--color-atomic-green-50)` | `#e5fcf2` |
| `var(--color-atomic-green-100)` | `#c7f6e2` |
| `var(--color-atomic-green-200)` | `#98ecc9` |
| `var(--color-atomic-green-300)` | `#67ddaa` |
| `var(--color-atomic-green-400)` | `#41ca90` |
| `var(--color-atomic-green-500)` | `#29af76` |
| `var(--color-atomic-green-600)` | `#19875b` |
| `var(--color-atomic-green-700)` | `#156646` |
| `var(--color-atomic-green-800)` | `#124a35` |
| `var(--color-atomic-green-900)` | `#102f25` |

#### Atomic / primary

| 토큰 | 값 |
| --- | --- |
| `var(--color-atomic-primary-50)` | `#f0e9ff` |
| `var(--color-atomic-primary-100)` | `#cfbcff` |
| `var(--color-atomic-primary-200)` | `#b89cff` |
| `var(--color-atomic-primary-300)` | `#976eff` |
| `var(--color-atomic-primary-400)` | `#8352ff` |
| `var(--color-atomic-primary-500)` | `#7933fb` |
| `var(--color-atomic-primary-600)` | `#6523e8` |
| `var(--color-atomic-primary-700)` | `#4c1cb5` |
| `var(--color-atomic-primary-800)` | `#37158c` |
| `var(--color-atomic-primary-900)` | `#2a106b` |

#### Atomic / primary-alpha

| 토큰 | 값 |
| --- | --- |
| `var(--color-atomic-primary-alpha-50)` | `#a18eff0d` |
| `var(--color-atomic-primary-alpha-100)` | `#a18eff14` |
| `var(--color-atomic-primary-alpha-200)` | `#a18eff1f` |
| `var(--color-atomic-primary-alpha-300)` | `#a18eff2e` |
| `var(--color-atomic-primary-alpha-400)` | `#a18eff3d` |
| `var(--color-atomic-primary-alpha-500)` | `#a18eff52` |
| `var(--color-atomic-primary-alpha-600)` | `#a18eff70` |
| `var(--color-atomic-primary-alpha-700)` | `#a18eff8f` |
| `var(--color-atomic-primary-alpha-800)` | `#a18effb8` |
| `var(--color-atomic-primary-alpha-900)` | `#a18effe0` |

#### Atomic / red

| 토큰 | 값 |
| --- | --- |
| `var(--color-atomic-red-50)` | `#fff0f2` |
| `var(--color-atomic-red-100)` | `#ffdfe4` |
| `var(--color-atomic-red-200)` | `#ffc0ca` |
| `var(--color-atomic-red-300)` | `#ff99aa` |
| `var(--color-atomic-red-400)` | `#ff778e` |
| `var(--color-atomic-red-500)` | `#f15472` |
| `var(--color-atomic-red-600)` | `#d53656` |
| `var(--color-atomic-red-700)` | `#a52743` |
| `var(--color-atomic-red-800)` | `#751e33` |
| `var(--color-atomic-red-900)` | `#461521` |

#### Atomic / white-alpha

| 토큰 | 값 |
| --- | --- |
| `var(--color-atomic-white-alpha-50)` | `#ffffff0d` |
| `var(--color-atomic-white-alpha-100)` | `#ffffff14` |
| `var(--color-atomic-white-alpha-200)` | `#ffffff1f` |
| `var(--color-atomic-white-alpha-300)` | `#ffffff2e` |
| `var(--color-atomic-white-alpha-400)` | `#ffffff3d` |
| `var(--color-atomic-white-alpha-500)` | `#ffffff52` |
| `var(--color-atomic-white-alpha-600)` | `#ffffff70` |
| `var(--color-atomic-white-alpha-700)` | `#ffffff8f` |
| `var(--color-atomic-white-alpha-800)` | `#ffffffb8` |
| `var(--color-atomic-white-alpha-900)` | `#ffffffe0` |
| `var(--color-atomic-white-alpha-1000)` | `#fffffff5` |

#### Semantic

| 토큰 | 값 |
| --- | --- |
| `var(--semantic-foreground-neutral-strong)` | `#000000` |
| `var(--semantic-foreground-neutral-tertiary)` | `#37383c9c` |
| `var(--semantic-line-neutral-primary)` | `#70737c38` |

#### 선택 영역의 토큰

| 토큰 | 값 |
| --- | --- |
| `black-alpha/200` | `#0000001f` |
| `black-alpha/300` | `#0000002e` |
| `black-alpha/400` | `#0000003d` |
| `black-alpha/500` | `#00000052` |
| `black-alpha/600` | `#00000070` |
| `color/bg/layer-default` | `#ffffff` |
| `color/palette/gray/800` | `#4c4d4f` |
| `color/palette/gray/900` | `#2a2a2b` |
| `common/white` | `#ffffff` |
| `gray/300` | `#b4b0c3` |
| `gray/50` | `#f6f5fa` |
| `gray/500` | `#79748a` |
| `gray/700` | `#413d50` |
| `gray/800` | `#292634` |
| `gray/900` | `#1a1822` |
| `green/300` | `#67ddaa` |
| `green/50` | `#e5fcf2` |
| `green/500` | `#29af76` |
| `green/600` | `#19875b` |
| `green/700` | `#156646` |
| `primary/300` | `#bcafff` |
| `primary/50` | `#f4f1ff` |
| `primary/500` | `#7963ff` |
| `primary/600` | `#4827ff` |
| `red/300` | `#ff99aa` |
| `red/50` | `#fff0f2` |
| `red/500` | `#f15472` |
| `red/600` | `#d53656` |
| `red/700` | `#a52743` |
| `secondary/300` | `#ffd98d` |
| `secondary/50` | `#fffbf2` |
| `secondary/500` | `#ffb835` |
| `secondary/600` | `#faa70e` |
| `white-alpha/1000` | `#fffffff5` |
| `white-alpha/200` | `#ffffff1f` |
| `white-alpha/300` | `#ffffff2e` |
| `white-alpha/400` | `#ffffff3d` |
| `white-alpha/500` | `#ffffff52` |
| `white-alpha/800` | `#ffffffb8` |

### 타이포그래피

| 토큰 | 크기 / 굵기 / 행간 | 사용 목적 |
| --- | --- | --- |
| `type.heading.large` | 미정 | 페이지 제목 |
| `type.body.default` | 미정 | 본문 |

### 간격과 형태

| 토큰 | 값 | 사용 목적 |
| --- | --- | --- |
| `spacing.1` | 미정 | 요소 간 최소 간격 |
| `radius.medium` | 미정 | 카드 모서리 |

## 컴포넌트

### 버튼

- 용도:
- 유형:
- 상태: 기본, 포커스, 비활성, 로딩
- 배치 및 라벨 규칙:
- 피해야 할 사용:

### 입력 필드

- 구성: 라벨, 입력 영역, 도움말, 오류 메시지
- 상태:
- 검증 및 오류 표시 규칙:

## 레이아웃과 반응형 규칙

- 콘텐츠 최대 너비:
- 그리드와 간격:
- 브레이크포인트:
- 모바일에서 달라지는 규칙:

## 인터랙션 패턴

### 패턴 이름

- 발생 조건:
- 사용자 동작과 화면 반응:
- 예외 상황:

## 접근성

- 키보드 탐색과 포커스 표시:
- 색상 대비:
- 대체 텍스트와 레이블:

## 구현 가이드

- 우선 사용할 컴포넌트:
- 토큰 적용 방법:
- 기존 패턴과 다른 UI가 필요할 때의 기준:
- 디자인 원본과 코드가 다를 때 확인할 기준:

## 피해야 할 패턴

- 임의로 추가하지 않을 토큰과 컴포넌트:
- 일관성을 깨는 예외 처리:
