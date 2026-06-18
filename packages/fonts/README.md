# fonts — 제품 폰트 (Pretendard)

프로토타입의 기본 폰트. 타이포 토큰(`typography.css`)이 `font-family: Pretendard`를 쓴다.

## 업로드 방법 (PM)
아래 파일을 `packages/fonts/pretendard/`에 넣어주세요.

- **권장(파일 1개):** `PretendardVariable.woff2` ← variable 폰트. weight 400~700 한 번에 커버. `pretendard.css` 그대로 동작.
- **static만 있을 경우:** `Pretendard-Regular.woff2` / `-Medium` / `-SemiBold` / `-Bold` (.woff2). 이 경우 `pretendard.css`에서 variable 블록을 지우고 하단 static 블록을 활성화(주석 해제)하면 됩니다 — 말씀해 주시면 제가 바꿔둘게요.

> `.woff2`가 가장 가볍습니다. `.woff`/`.otf`/`.ttf`만 있으면 그대로 올려주셔도 되고, 제가 `pretendard.css`의 `format`을 맞춰 드립니다.

## 프로토타입에서 쓰는 법
`<head>`에 link (기능 폴더 기준 상대경로):
```html
<link rel="stylesheet" href="../../../packages/fonts/pretendard/pretendard.css">
```
이후 텍스트는 자동으로 Pretendard. 폰트 파일이 없으면 system 폰트로 fallback된다.
