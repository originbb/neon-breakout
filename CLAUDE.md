# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

단일 HTML 파일 브라우저 게임 프로젝트. 빌드 도구나 패키지 매니저 없이 브라우저에서 직접 실행.

## Running

브라우저에서 `neon-breakout.html` 파일을 직접 열면 됨. 서버 불필요.

미리보기/검증 시에는 `.claude/launch.json`에 정의된 로컬 서버 사용 가능: `python3 -m http.server 8123` (포트 8123).

## Architecture

`neon-breakout.html` 한 파일에 모든 코드가 포함됨:

- **상태**: `state` 변수 (`idle` / `playing` / `dead` / `over` / `win`)
- **게임 루프**: `requestAnimationFrame` 기반 `loop()` → `update()` + `draw()`
- **초기화 분리**:
  - `initLevel()` — 벽돌 전체 리셋 + 공/패들 초기화 (새 레벨 또는 새 게임)
  - `resetBall()` — 공·패들만 초기화, 벽돌 상태 유지 (목숨 감소 후 재시작)
- **충돌**: AABB overlap 방식으로 벽돌 충돌 처리, 패들은 hit 위치 기반으로 반사각 조정
- **렌더링**: Canvas 2D API, `shadowBlur`로 네온 글로우 효과
