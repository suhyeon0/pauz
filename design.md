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

# Pauz Design System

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

출처: [Figma 선택 영역](https://www.figma.com/design/rlvClfoazlW9ZJgkt0r4Zk/%EC%B9%982%EC%B9%B4%EC%99%80?node-id=1-6). 선택 영역에서 조회된 이름과 값을 그대로 기록했습니다. `var(...)` 형식은 CSS 변수 참조입니다.

#### 현재 Figma 컬렉션 확인

출처: [Design System](https://www.figma.com/design/rlvClfoazlW9ZJgkt0r4Zk/%EC%B9%982%EC%B9%B4%EC%99%80?node-id=1-6), 2026-12-15 Figma 앱의 Variables 및 Text styles에서 확인.

- `Color` 컬렉션: 73개 변수. `common` 2개, `gray`, `primary`, `red`, `green`, `black-alpha`, `primary-alpha` 각 10개, `white-alpha` 11개입니다.
- 현재 컬렉션의 common·gray·primary·red·green 값은 아래 Atomic 표와 일치합니다. 예: `primary/500` = `#7933fb`, `gray/500` = `#6c6b6f`.
- 아래 Atomic 표의 `var(...)`는 기존 문서의 CSS 참조 표기입니다. Figma 컬렉션의 실제 이름은 `primary/500`과 같은 경로입니다.
- 뒤의 **이전 선택 영역의 토큰**은 다른 노드에서 수집한 기록입니다. 현재 컬렉션과 같은 경로라도 값이 다를 수 있으므로 서로 덮어쓰거나 혼용하지 않습니다. 해당 영역의 `secondary`와 Semantic 값은 이번 컬렉션에서 확인되지 않았습니다.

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

#### 이전 선택 영역의 토큰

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

출처: [Design System](https://www.figma.com/design/rlvClfoazlW9ZJgkt0r4Zk/%EC%B9%982%EC%B9%B4%EC%99%80?node-id=1-6)의 Text styles 및 `Typography` 변수 컬렉션. 단위는 크기·행간·자간 모두 px입니다.

`Typography` 컬렉션의 변수 45개를 기록했습니다: font-size 11개, font-weight 3개, line-height 16개, letter-spacing 14개, font-family 1개.

#### 기본 변수

- `font-family/default`: `Spoqa Han Sans Neo`
- `font-weight/regular`: `400`, `font-weight/medium`: `500`, `font-weight/bold`: `700`

| 변수 | 값 |
| --- | --- |
| `font-size/t1` | 10 |
| `font-size/t2` | 12 |
| `font-size/t3` | 14 |
| `font-size/t4` | 16 |
| `font-size/t5` | 18 |
| `font-size/t6` | 20 |
| `font-size/t7` | 24 |
| `font-size/t8` | 28 |
| `font-size/t9` | 32 |
| `font-size/t10` | 44 |
| `font-size/t11` | 36 |

#### 텍스트 스타일

Figma에 등록된 이름을 그대로 기록했습니다. `Body/body1_m`과 `Body/body2_r`는 각각 같은 이름으로 두 크기가 등록되어 있으므로 이름과 크기를 함께 확인합니다. 기존 임시 이름 `type.heading.large`, `type.body.default`와의 대응은 정하지 않았습니다.

| 스타일 | 크기 | 굵기 | 행간 |
| --- | --- | --- | --- |
| `Head/head1_b` | 44 | 700 | 57 |
| `Head/head2_b` | 36 | 700 | 47 |
| `Head/head3_b` | 32 | 700 | 42 |
| `Title/title1_b` | 28 | 700 | 39 |
| `Title/title2_b` | 24 | 700 | 34 |
| `Title/title3_b` | 20 | 700 | 28 |
| `Title/title4_b` | 18 | 700 | 25 |
| `Title/title5_b` | 16 | 700 | 22 |
| `Sub/sub1_m` | 24 | 500 | 34 |
| `Sub/sub2_m` | 20 | 500 | 28 |
| `Sub/sub3_m` | 18 | 500 | 25 |
| `Sub/sub4_b` | 14 | 700 | 20 |
| `Body/body1_m` | 16 | 500 | 24 |
| `Body/body1_m` | 14 | 500 | 20 |
| `Body/body2_r` | 16 | 400 | 24 |
| `Body/body2_r` | 14 | 400 | 20 |
| `Caption/caption1_m` | 12 | 500 | 16 |
| `Caption/caption2_r` | 12 | 400 | 16 |
| `Caption/caption1_r` | 10 | 400 | 16 |

#### 행간·자간 변수

다음은 컬렉션의 원본 변수 값입니다. 개별 텍스트 스타일과의 바인딩은 별도로 확인해야 합니다. `—`는 해당 이름의 변수가 확인되지 않았다는 뜻입니다.

| 변수 경로의 접미사 | `line-height/…` | `letter-spacing/…` |
| --- | --- | --- |
| `head-44` | 57 | -0.44 |
| `head-36` | 47 | -0.36 |
| `head-32` | 42 | -0.32 |
| `title-28` | 39 | -0.28 |
| `title-24` | 34 | -0.24 |
| `title-20` | 28 | -0.2 |
| `title-18` | 25 | -0.18 |
| `title-16` | 22 | -0.16 |
| `sub-18` | 25 | -0.18 |
| `sub-14` | 20 | -0.14 |
| `body-16` | 24 | -0.16 |
| `body-15` | 23 | — |
| `body-14` | 20 | -0.14 |
| `caption-13` | 17 | — |
| `caption-12` | 16 | 0 |
| `display-60` | 72 | -0.6 |

### 간격과 형태

출처: [Design System](https://www.figma.com/design/rlvClfoazlW9ZJgkt0r4Zk/%EC%B9%982%EC%B9%B4%EC%99%80?node-id=1-6)의 Variables, 2026-12-15 확인. 아래 이름은 각 컬렉션 안의 원본 변수명이며, 숫자 값의 단위는 px입니다. 참조 변수는 원본 경로와 해석된 값을 함께 기록했습니다.

#### Radius (11개)

| 변수 | 값 |
| --- | --- |
| `4` | 4 |
| `8` | 8 |
| `12` | 12 |
| `16` | 16 |
| `20` | 20 |
| `24` | 24 |
| `28` | 28 |
| `32` | 32 |
| `36` | 36 |
| `40` | 40 |
| `9999` | 9999 |

#### Spacing (19개)

| 변수 | 값 | 참조 변수 |
| --- | --- | --- |
| `base/2` | 2 | — |
| `base/4` | 4 | — |
| `base/6` | 6 | — |
| `base/8` | 8 | — |
| `base/10` | 10 | — |
| `base/12` | 12 | — |
| `base/16` | 16 | — |
| `base/20` | 20 | — |
| `base/24` | 24 | — |
| `base/28` | 28 | — |
| `base/32` | 32 | — |
| `base/40` | 40 | — |
| `base/48` | 48 | — |
| `base/56` | 56 | — |
| `base/64` | 64 | — |
| `margin/side-margin` | 20 | `base/20` |
| `margin/top-margin` | 24 | `base/24` |
| `margin/bottom-margin` | 24 | `base/24` |
| `gap/section-gap` | 32 | `base/32` |

#### Stroke (3개)

| 변수 | 값 |
| --- | --- |
| `1_2` | 1.2 |
| `1_5` | 1.5 |
| `1` | 1 |

## 컴포넌트

[컴포넌트 상위 페이지](components/README.md)에서 목록과 상세 문서를 확인합니다.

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
