# Deepflow 프로토타입 (열람용 미러)

Deepflow 리뉴얼(phase 1)의 **프로토타입 HTML**과 **공통 디자인 시스템**을 웹에서 바로 열람하기 위한 공개 미러입니다.
기획서·기능명세서 등 기획 문서는 포함하지 않습니다 — 정본 소스는 비공개 저장소 `deepflow-making`에서 관리합니다.

## 바로 열기 (GitHub Pages)

- 랜딩: `https://umi-jang.github.io/deepflow-prototype/`
- 수요예측 리스트: `…/product/demand/demand-forecast/demand-forecast-list_260618.html`
- 디자인 시스템 쇼케이스: `…/packages/components/index.html`

## 구성

```
index.html                         ← 랜딩(두 화면으로 이동)
product/demand/demand-forecast/    ← 프로토타입 HTML
packages/
├── design-system/                 ← 디자인 토큰(tokens.css / typography.css)
├── fonts/pretendard/              ← Pretendard 폰트
├── components/                    ← 공통 컴포넌트 CSS + 쇼케이스(index.html)
└── bi/                            ← 브랜드 로고
```

> 이 저장소는 자동 미러가 아니라 수동 동기화입니다. 변경 시 정본 저장소에서 다시 복사·푸시합니다.
