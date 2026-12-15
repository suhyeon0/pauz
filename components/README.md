# Components

Pauz에서 사용하는 컴포넌트의 목록과 상세 문서를 관리합니다. 컴포넌트를 구현하거나 수정할 때 해당 문서를 함께 참고합니다.

## Preview

[컴포넌트 Preview](../preview/index.html)를 브라우저에서 열어 확인합니다. 별도 설치나 서버 실행 없이 `preview/index.html` 파일을 열 수 있습니다.

- Button: primary·white, default·pressed·disabled, 아이콘 조합, CTA Long 구현
- Text Field·Header·GNB: 상세 명세 확인 대기

## 컴포넌트 목록

| 컴포넌트 | 상세 문서 | 상태 |
| --- | --- | --- |
| Button | [button.md](button.md) | 초안 |
| Text Field | [text-field.md](text-field.md) | 초안 |
| Header | [header.md](header.md) | 초안 · 상세 속성 미확인 |
| GNB | [gnb.md](gnb.md) | 초안 · 상세 속성 미확인 |

## 문서 작성 기준

### Button · CTA layout 확인 항목

| 항목 | 확인 내용 |
| --- | --- |
| Name | Button, CTA layout |
| Type | primary, white |
| Size | 높이 52px, 아이콘 전용 52×52px |
| State | default, pressed, disabled (pressed: scale 0.98, 사용자 Figma 반영 안내 기준) |
| Properties | type, State, icon-only, icon-left, icon-right, Text |
| Layout | 패딩, 요소 간격, 정렬, Radius |
| Tokens | 상태별 배경색, 전경색, 타이포그래피 |
| Usage | 사용 조건 및 피해야 할 패턴 |
| Source | Figma 원본 및 컴포넌트 링크 |

각 항목의 상세 값과 CTA layout 고유 속성은 [Button 상세 문서](button.md)에 기록합니다. 위 Properties는 기본 Button 기준입니다.

각 컴포넌트 문서에 사용 목적, 원본 링크, 속성과 상태, 배치와 토큰, 사용 규칙을 기록합니다. Figma에서 확인하지 못한 값은 미정으로 표시합니다.

새 컴포넌트 문서를 추가하면 위 목록에도 연결합니다.
