# Game AI Tooling & Senior Game Client Portfolio

**김민관** · 게임 AI Tooling · QA/개발 자동화 엔지니어 (상용 게임 개발 8년 이상)

> 8년 7개월간 상용 게임 클라이언트와 서버를 개발·운영하며 겪은 반복 QA, 제작, 성능 병목을 코드와 AI 도구의 조합으로 해결합니다.

[Notion 포트폴리오](https://aile1492.notion.site/AI-Game-Development-Portfolio-33413eca6587815c98e5da909b315272) · [GitHub 프로필](https://github.com/aile1492) · [이력서용 요약](docs/resume/summary.md) · `mingwan1492@naver.com`

---

## 핵심 성과 한눈에 보기

| 지표 | 요약 |
|---|---|
| **QA 작업 시간 30% 단축** | 앱 수정 없는 결정론 도구 + AI 하이브리드 (AI 단독 대비 · 단독 설계·구현) |
| **메모리 40% 감소** | 저사양 기기 약 400MB → 240MB (실제 스토어 배포 완료 · 단독 수행) |
| **초기 부팅 약 40% 단축** | 1GB 저사양 기기 약 11초 → 6.5초 (약 4.5초 단축 · 실제 스토어 배포 완료) |
| **상용 8년 7개월 + 1인 출시** | 라이브 콘텐츠 50종+ 개발·운영 · `Word Bloom` Google Play 단독 출시 |

---

## 1. 실무 핵심 성과 · 성능 최적화 & 라이브 운영

### 저사양 Android · Fire TV 메모리 · 부팅 · ANR 최적화 *(실무 · 단독 수행 · 스토어 배포 완료)*
1–2GB 저사양 기기의 메모리 누적, 오디오 ANR, 초기 부팅 지연을 C++ 오디오·JS 수명주기·에셋 로딩 3개 계층에서 해결해 스토어에 배포했습니다.  
실기기 기준 메모리를 **약 400MB → 240MB(40% 감소)**, 초기 부팅을 **약 11초 → 6.5초(약 40% 단축)**로 개선했습니다.

- [상세 사례 문서](docs/projects/low-ram-mobile-tv-optimization.md) · [Notion 상세](https://aile1492.notion.site/43113eca65878180884ac399a004529c)

### 상용 게임 클라이언트 · 서버 개발 및 운영 *(2018.06 ~ 현재 · 8년 7개월)*
- **서버–클라이언트 풀스택 신규 콘텐츠 50종+ 출시**: C++ 서버 로직·XML/JSON 설정·RTP 시뮬레이터 검증부터 클라이언트 상태머신(릴·보너스·UI 분리)까지 엔드투엔드 구현
- **클라–서버 재화 불일치 결함 15종+ 추적·수정**: 프리스핀·링크 보너스 종료 시점의 서버 결과와 클라이언트 표시 간 싱크 오류를 패킷 계약·상태머신 단위로 재현해 해결
- **라이브 런타임 예외 상위 랭킹 집중 개선**: 실서비스 예외 로그를 고유 유저 영향도·스택 프레임·기기군별로 분류해 상위 반복 결함(JSON 파싱, 씬/프리팹 해제 누락, 네이티브 브리지 오류 등) 순차 수정
- **공용 코어 안정화 & 멀티플랫폼 스토어 운영**: 공용 릴 경계·로딩 진행률·에셋 자동 해제 버그 수정, C++ 서버 메모리 경계 결함 원인 분석, Android·Amazon Fire TV·iOS/tvOS·Web 배포 대응

---

## 2. AI 개발 · QA 자동화 대표 프로젝트

### ① 무인 실기기 회귀 QA 자동화 *(실무 · 단독 설계·구현)*
저사양 Android·Fire TV 실기기에서 앱을 수정하지 않고 장시간 회귀 테스트와 메모리 수집을 자동화했습니다.  
반복 조작과 기지 화면은 코드로 처리하고 미지 팝업에서만 AI를 호출해, AI 단독 방식보다 **작업 시간을 30% 줄였습니다.**

- [상세 사례 문서](docs/projects/unattended-device-qa-automation.md) · [Notion 상세](https://aile1492.notion.site/43113eca6587811e916ed524d7f5178c)

### ② Game QA Agent *(공개 저장소 · CI 검증 완료)*
매치-3 웹 게임(`Sweet Crunch`, 100레벨)의 규칙 검사, 시뮬레이션, 브라우저 검증을 한 번의 요청으로 자동 실행합니다.  
1,000회 리플레이 100% 재현과 GitHub Actions CI 검증을 통과했고, 사용자 조작을 **8회에서 1회로 줄였습니다.**

![Game QA Agent 브라우저 검증](https://raw.githubusercontent.com/aile1492/game-qa-agent/main/docs/images/browser-smoke-level-1-seed-1492.png)

- [GitHub 저장소](https://github.com/aile1492/game-qa-agent) · [상세 문서](docs/projects/game-qa-agent.md) · [Notion 상세](https://aile1492.notion.site/3c513eca658781709d09e16b1645dbf1) · [CI 실행 기록](https://github.com/aile1492/game-qa-agent/actions/workflows/qa.yml)

### ③ Cocos Creator 2.x → 3.8.8 포팅 Agent & MCP *(프로토타입)*
엔진 메이저 버전업을 AI 직접 수정 대신 독립 Agent(분석·변경안·승인)와 전용 MCP(빌드·브라우저 오류 수집)로 분리했습니다.  
승인 후 파일이 바뀌면 적용을 멈추도록 안전 장치를 두어 반복 검증이 가능합니다.

- [상세 문서](docs/projects/cocos-porting-agent-mcp.md) · [Notion 상세](https://aile1492.notion.site/3c913eca6587813197fee72315aa3508)

### ④ 멀티에이전트 개발 워크플로 & 콘텐츠 제작 자동화 *(실무 · 단독 설계·구현)*
기획서 파싱부터 클라이언트·서버 초안 생성과 리스킨까지 자동화하고, 확률·보상과 운영 반영은 사람 승인 단계로 분리했습니다.  
Claude·Codex·Gemini를 설계·구현·교차 리뷰로 나눠 대규모 레거시 코드베이스의 반복 작업을 줄였습니다.

- [멀티에이전트 워크플로](docs/projects/multi-agent-dev-workflow.md) · [자동화 설계 문서](docs/projects/game-content-automation-factory.md) · [운영 규칙](docs/projects/game-content-knowledge-agent.md) · [Notion 상세](https://aile1492.notion.site/43113eca6587818fbcecf3f109d32c11)

---

## 3. 직접 만든 게임 & 추가 AI 도구

### Word Bloom *(Google Play 단독 출시)*
기획, 퍼즐 규칙, UI, 저장, 광고·인앱결제, Android 빌드와 Google Play 출시까지 혼자 완성한 모바일 단어 퍼즐 게임입니다.

![Word Bloom 플레이 화면](https://raw.githubusercontent.com/aile1492/word-bloom/main/screenshots/02_gameplay.png)

- 사용 기술: Godot 4.6, GDScript, AdMob, Google Play Billing, ComfyUI
- [Google Play](https://play.google.com/store/apps/details?id=com.wordbloom.game) · [GitHub](https://github.com/aile1492/word-bloom)

### 그 외 공개 프로젝트
- **Sweet Crunch**: 100레벨 매치-3 웹 게임 (`Game QA Agent` 검증 대상) → [웹에서 실행](https://aile1492.github.io/sweet-crunch/) · [GitHub](https://github.com/aile1492/sweet-crunch)
- **2048 Puzzle**: Godot 4 정적 타입 로직·화면 분리 및 단위 테스트 → [웹에서 실행](https://aile1492.github.io/2048-puzzle-web) · [GitHub](https://github.com/aile1492/2048-puzzle)
- **Code Search Agent**: Tree-sitter 구조 청킹 + ChromaDB 의미 검색 + Next.js SSE 답변 → [상세 문서](docs/projects/code-search-agent.md) · [GitHub](https://github.com/aile1492/code-search-agent)
- **AI Research Agent**: LangGraph 5단계 자율 조사 웹 앱 (Vercel·Render 배포) → [상세 문서](docs/projects/ai-research-agent.md) · [라이브 데모](https://ai-research-agent-nine-ashy.vercel.app) · [GitHub](https://github.com/aile1492/ai-research-agent)

---

## 사용 기술

- **AI Tooling · QA**: Python, TypeScript, Playwright, ADB, MCP, LangGraph, FastAPI, Tree-sitter, ChromaDB, GitHub Actions, Claude · Codex · Gemini
- **클라이언트 · 서버 (8년+)**: C++, JavaScript, TypeScript, Cocos Creator, Visual Studio, Android Studio, Xcode
- **성능 최적화**: OpenSL 오디오, PCM LRU, Android ETC1, JS 메모리 분석, 초기 스크립트 분할
- **개인 게임 제작**: Godot 4, GDScript, Phaser 3, ComfyUI

*사내 소스 코드, 서비스·파일명, 확률·보상 수치, 내부 운영 데이터는 공개하지 않습니다.*
