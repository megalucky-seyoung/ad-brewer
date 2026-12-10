<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

# 언어

모든 대화는 한글로 한다. 답변, 질문, 커밋 메시지, PR 문안까지 해당된다.

경로, 명령어, 식별자, 라이브러리 이름, 로그 인용은 원문을 유지한다.

# 디자인

- Work that builds or reviews screens reads `DESIGN.md` first.

# 브라우저 검증

- 실행 중인 앱의 런타임 검증은 `next-dev-loop` 스킬(`/_next/mcp` + `agent-browser`)로 한다. 브라우저 확인을 요구하는 다른 스킬(`implement`, `build-prototype` 등)도 같은 도구를 쓴다.
- `agent-browser`를 세션에서 처음 쓰기 전에 `agent-browser skills get core`를 실행해 설치된 버전의 사용법을 읽고 따른다.
- Playwright(`e2e/*.spec.ts`, `bun run test:e2e`)는 반복 실행할 E2E 테스트 코드 전용이다. 런타임 검증을 Playwright 스크립트로 대신하지 않는다.

# 스택 문서

- AI SDK(`ai`, 공식 출처 https://ai-sdk.dev/llms.txt): AI 기능 작업을 시작할 때 `ai-sdk` 스킬을 따르고, 설치된 버전의 `node_modules/ai/docs/`를 기준으로 맞춘다. AI는 `@ai-sdk/google` 공급자로 Gemini API 무료 등급만 부르고(유료 API와 AI Gateway는 쓰지 않음), 모델 ID는 기억으로 쓰지 않고 구현 시점의 무료 등급 모델 목록에서 확인한다.
