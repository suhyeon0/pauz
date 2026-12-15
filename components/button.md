# Button

> Figma 명세 확인일 2026-12-15. 시각 속성은 원본 기준으로 기록하고 사용 규칙은 제안으로 구분합니다.

## 1. Name · Source

- 제품 컴포넌트 이름: Button
- Figma 섹션: [Button](https://www.figma.com/design/rlvClfoazlW9ZJgkt0r4Zk?node-id=845-2609) (Ready for dev)
- 기본 버튼 세트: [default](https://www.figma.com/design/rlvClfoazlW9ZJgkt0r4Zk?node-id=850-8111) (기존 확인 8 Variants, pressed 4개는 사용자 반영 안내 기준)
- CTA 레이아웃 세트: [CTA layout](https://www.figma.com/design/rlvClfoazlW9ZJgkt0r4Zk?node-id=1407-11328)
- 코드 컴포넌트 경로: 미정
- 공통 토큰: [design.md](../design.md)

## 2. Type · 종류

| Figma 값 | 표현 | 권장 사용 |
| --- | --- | --- |
| primary | 보라색 채움 | 주요 행동, 확인, 완료 |
| white | 밝은 채움 | 어두운 화면에서 대비가 필요한 행동 또는 보조 행동 |

## 3. Properties · 변경 가능한 속성

Figma에서 확인한 명칭과 대소문자를 유지합니다. `pressed`의 시각 토큰은 사용자 승인으로 확정했습니다. 사용자가 [Figma Button 원본](https://www.figma.com/design/rlvClfoazlW9ZJgkt0r4Zk/%EC%B9%982%EC%B9%B4%EC%99%80?node-id=845-2609)에 pressed와 `scale: 0.98`을 추가했다고 안내한 내용을 반영했습니다. 이번 변경은 사용자 안내 기준이며 Figma 재조회는 하지 않았습니다.

| Property | 속성 종류 | 값 | 설명 |
| --- | --- | --- | --- |
| type | Variant | primary, white | 버튼 색상 유형 |
| State | Variant | default, pressed, disabled | 활성 및 누름 상태 |
| icon-only | Variant | true, false | 아이콘 전용 / 텍스트 버튼 |
| icon-left | Boolean | true, false | 왼쪽 아이콘 표시. Figma 기본값 true |
| icon-right | Boolean | true, false | 오른쪽 아이콘 표시. Figma 기본값 true |
| Text | Text | 기본값 텍스트 | 라벨 변경 |

텍스트 버튼은 왼쪽과 오른쪽 아이콘 표시 여부를 조합하여 텍스트만, 왼쪽 아이콘, 오른쪽 아이콘, 양쪽 아이콘 구성을 만들 수 있습니다. 아이콘 전용 버튼은 중앙 아이콘 하나로 구성합니다. 별도 Size Variant는 확인되지 않았습니다.

## 4. Size · Layout

| 항목 | 텍스트 버튼 (icon-only=false) | 아이콘 전용 (icon-only=true) |
| --- | --- | --- |
| 높이 | 52px | 52px |
| 너비 | Hug, 양쪽 아이콘과 기본 라벨 예시 132px | 52px 고정 |
| 좌우 패딩 | 16px (base/16) | 0px |
| 상하 패딩 | 0px | 0px |
| 요소 간격 | 8px (gap/element-gap) | 8px (단일 아이콘이라 간격 미적용) |
| 모서리 | 8px (Radius/8) | 8px (Radius/8) |
| 정렬 | 수평 배치, 중앙 정렬 | 중앙 정렬 |
| 라벨 | Body/body1_m (16px, 500, 행간 24px) | 없음 |
| 아이콘 | 좌/우 선택 표시 | 24×24px |

라벨이 변경되면 텍스트 버튼의 너비는 콘텐츠에 맞춰 조정합니다. CTA 레이아웃 안에서는 버튼이 지정된 가용 너비를 채웁니다.

## 5. State · Tokens

현재 Figma Atomic Color 컬렉션 이름을 사용합니다. 같은 이름의 이전 팔레트 값과 혼용하지 않습니다. HEX는 design.md에 기록된 값과 일치합니다.

| Type | State | 배경 토큰 | 라벨·아이콘 토큰 |
| --- | --- | --- | --- |
| primary | default | primary/600 · #6523E8 | primary/50 · #F0E9FF |
| primary | pressed | primary/700 · #4C1CB5 | primary/50 · #F0E9FF |
| primary | disabled | gray/700 · #2A292E | gray/400 · #8E8E91 |
| white | default | white-alpha/1000 · #FFFFFFF5 | gray/800 · #212024 |
| white | pressed | white-alpha/800 · #FFFFFFB8 | gray/800 · #212024 |
| white | disabled | white-alpha/300 · #FFFFFF2E | gray/50 · #F7F7F8 |

- default: 사용자가 실행할 수 있는 상태.
- disabled: 실행 불가 상태. 클릭 및 중복 실행을 차단합니다.
- pressed: 활성 버튼을 포인터 또는 키보드로 누르는 동안의 상태. 누름을 해제하거나 취소하면 default로 돌아갑니다. disabled에서는 pressed로 전환하지 않습니다. 배경은 위 pressed 토큰으로 변경하고 라벨·아이콘 색과 타이포그래피 속성은 default와 동일하게 유지합니다. 버튼 전체에 `scale: 0.98`을 적용하며, 해제·취소 시 배율을 `1`로 복원합니다.
- focus, loading Variant는 현재 원본 세트에 정의되어 있지 않습니다. 필요한 상호작용은 별도 설계로 정의합니다.

## 6. Variant Cases

| Case | type | State | icon-only | 크기 |
| --- | --- | --- | --- | --- |
| 01 | primary | default | false | Hug × 52 |
| 02 | primary | disabled | false | Hug × 52 |
| 03 | white | default | false | Hug × 52 |
| 04 | white | disabled | false | Hug × 52 |
| 05 | primary | default | true | 52 × 52 |
| 06 | primary | disabled | true | 52 × 52 |
| 07 | white | default | true | 52 × 52 |
| 08 | white | disabled | true | 52 × 52 |
| 09 | primary | pressed | false | Hug × 52 |
| 10 | white | pressed | false | Hug × 52 |
| 11 | primary | pressed | true | 52 × 52 |
| 12 | white | pressed | true | 52 × 52 |

09–12의 Figma 반영은 사용자 안내 기준입니다. 표의 크기는 배율 적용 전 기본 크기입니다. pressed에서는 버튼 전체를 98%로 표시합니다. 예: 52×52px → 50.96×50.96px. 기본 레이아웃 크기는 유지하며 표시 배율로 처리합니다.

## 7. CTA layout

기본 Button을 포함하는 별도 컴포넌트 세트입니다. 하단에 주요 행동을 제공하는 CTA 패턴으로 활용합니다.

| Property | 종류 | 값 |
| --- | --- | --- |
| Property 1 | Variant | Long, Variant2 |
| text | Text | 계속 시간 낭비하러 가시겠어요? |

| 케이스 | 구성 | 확인된 규격 |
| --- | --- | --- |
| Long | 주요 버튼 단독 | 레이아웃 360×88px, 좌우 여백 20px (margin/side-margin), 상단 12px, 하단 24px, 버튼 높이 52px |
| Variant2 | 보조 문구 + 주요 버튼 | 버튼 320×52px, 보조 문구 색상 gray/200 (#CECED0) |

공통 CTA 예시 라벨은 확인하기입니다. 버튼 배경은 primary/600, 전경은 primary/50을 사용합니다. 보조 문구 포함 레이아웃의 정확한 전체 높이와 문구 스타일은 추가 확인이 필요합니다.

## 8. Usage · 사용 조건 (권장)

- 화면의 핵심 행동에는 primary를 우선 사용합니다. white는 화면 맥락과 대비에 맞춰 선택합니다.
- 라벨은 사용자가 실행할 행동을 구체적으로 표현합니다. 예: 확인하기, 저장하기, 멈추기.
- 의미 전달에 도움이 되는 아이콘만 표시합니다. 아이콘 전용 버튼은 접근성 레이블을 제공하고 의미가 명확한 행동에 사용합니다.
- 하단에서 주요 행동을 일관되게 제공할 때 CTA layout을 사용합니다. 추가 설명이 필요한 경우 보조 문구 포함 Variant를 사용합니다.
- 비활성 버튼은 실제로 실행이 불가능한 조건에서 사용하고, 활성화에 필요한 조건을 이해할 수 있게 안내합니다.
- 정의된 토큰과 52px 높이, 8px 모서리를 유지합니다. 다른 크기가 필요하면 새 Variant의 필요성을 확인합니다.
- 피해야 할 패턴: 임의의 색상이나 상태 추가, 같은 영역에서 여러 주요 행동의 과도한 강조, 아이콘만으로 불명확한 동작 전달.

## Preview

[브라우저 Preview 열기](../preview/index.html#button) · 확정된 명세로 구현한 Button의 유형·상태·아이콘 조합과 CTA Long을 확인할 수 있습니다.
