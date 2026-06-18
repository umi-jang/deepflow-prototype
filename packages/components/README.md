# components — 공용 컴포넌트 라이브러리

화면 여러 곳에서 **반복되는 UI**를 모아 토큰 기반으로 일관되게 관리하는 곳. `/components` 스킬이 확정된 프로토타입(`product/**/*_<날짜>.html`)에서 반복 패턴을 찾아 여기로 추출한다.

## 원칙
- **토큰만 쓴다.** 색·간격·타이포·모서리·그림자는 `packages/design-system`의 `var(--*)` / `t-*` 클래스. 하드코딩 금지.
- **상태를 명시한다.** 컴포넌트마다 해당되는 상태를 토큰으로 정의:
  `default / hover / active(pressed) / focus / selected / disabled / loading / error`.
  - 예: 기본 `--color-accent-blue`, hover `--color-accent-blue-hover`, disabled `--color-interaction-disable` + `--color-label-disable`.
- **단일 파일·자급자족.** 각 컴포넌트는 미리보기 가능한 HTML 조각으로, 모든 상태를 한눈에 보여준다.

## 공통 셸 (이미 있음)
- `gnb/gnb.html` — **GNB / Side Navigation**. 피그마 DDS 기준. 타입 `Expand(240)/Fold(80)/Setting(240)` + 메뉴 상태(`Inactive/Hover/Active`) + 언어·테마 칩. 모든 화면이 재사용.
- `layout/layout.css` — **반응형 앱 셸 + 12컬럼 그리드 + 패널 패턴**. 브레이크포인트(XLarge/Large/Medium/Small), 마진/거터, 컴포넌트 `--comp-min-w`/`--comp-max-w`(min/max-width) 규칙.

## 구조 (예시)
```
components/
├── index.html              ← 전체 컴포넌트 갤러리(상태별 미리보기)
├── gnb/gnb.html            ← GNB 공통 셸
├── layout/layout.css       ← 반응형 레이아웃/그리드
├── button/
│   └── button.html         ← 모든 변형·상태 + 사용법 주석
├── table/
├── badge/
└── ...
```

> 비어 있는 지금은 첫 화면들이 확정된 뒤 `/components`로 채운다. 무엇을 추출했는지·각 상태 토큰 매핑을 주석으로 남긴다.
