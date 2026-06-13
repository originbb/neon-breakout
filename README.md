# 🎮 NEON BREAKOUT

단일 HTML 파일로 만든 네온 스타일 벽돌깨기(Breakout) 브라우저 게임.
빌드 도구나 패키지 매니저 없이 브라우저에서 바로 실행됩니다.

## ▶ 바로 플레이

**https://originbb.github.io/neon-breakout/**

![thumbnail](thumbnail.png)

## 로컬 실행

`index.html` 파일을 브라우저에서 직접 열기만 하면 됩니다. 서버 불필요.

```bash
open index.html
```

## 특징

- Canvas 2D API + `shadowBlur` 기반 네온 글로우 렌더링
- `requestAnimationFrame` 게임 루프
- AABB 충돌 처리, 패들 hit 위치 기반 반사각 조정
- 상태: idle / playing / dead / over / win

## 기술

순수 HTML / CSS / JavaScript (의존성 없음, 단일 파일)
