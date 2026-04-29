# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev       # 개발 서버 실행 (http://localhost:5173)
npm run build     # 프로덕션 빌드 (dist/ 출력)
npm run preview   # 빌드 결과물 미리보기
npm run lint      # ESLint 실행
```

테스트 프레임워크는 현재 설정되어 있지 않음.

## Architecture

- **진입점**: `index.html` → `src/main.jsx` → `src/App.jsx`
- `src/main.jsx`: React 앱을 `#root` DOM 노드에 마운트 (StrictMode 사용)
- `src/App.jsx`: 최상위 컴포넌트. 현재는 Vite 기본 템플릿 상태
- `public/`: 정적 파일 (`favicon.svg`, `icons.svg` — SVG 스프라이트로 아이콘 제공)
- `src/assets/`: 컴포넌트에서 import하는 이미지/SVG

## Tech Stack

- React 19, Vite 8 (`@vitejs/plugin-react` — Oxc 변환기 사용)
- ESM 전용 (`"type": "module"`)
- ESLint: `eslint-plugin-react-hooks`, `eslint-plugin-react-refresh` 포함
- TypeScript 미사용 (필요 시 `template-react-ts`로 전환 권장)
