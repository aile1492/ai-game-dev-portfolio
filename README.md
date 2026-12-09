# Game AI Tooling & Senior Game Client Portfolio

8년 7개월간 상용 게임 클라이언트·서버 개발과 라이브 운영을 하며 마주한 **성능 병목(메모리·로딩·ANR)**과 **반복 개발·QA 작업**을, 결정론적 검증 코드와 AI 에이전트로 해결한 기록을 정리한 포트폴리오입니다.

이 저장소는 사내 소스 코드, 운영 데이터, 확률·보상·경제 수치, 내부 서비스·파일명을 공개하지 않습니다. 공개 가능한 개인 저장소와 일반화한 아키텍처·검증 사례를 중심으로 구성했습니다.

## 한눈에 보는 핵심 성과

- **무인 실기기 회귀 QA 자동화**: 앱·소스 무수정 ADB raw 캡처(약 4배 가속) + 0-토큰 결정론 코어 + 예산형 AI 게이트로 AI 단독 자동화 대비 작업 시간 **30% 단축**
- **저사양 Android/Fire TV 최적화 (실제 스토어 배포 완료)**: 메모리 **400MB → 240MB(40%↓)**, 초기 부팅(`Displayed`) **10.5~11.6초 → 6.3~7.0초(약 40%↓)**
- **재현 가능한 QA·포팅 에이전트**: `Game QA Agent`(10,000 보드 감사, 1,000 Run/Replay 100%, 조작 8→1회, CI 통과) 및 `Cocos Creator Porting Agent & MCP` 구현
- **장기 라이브 게임 개발 & 단독 출시**: 8년 7개월 상용 클라이언트(Cocos/JS)·서버(C++) 50종+ 출시, 개인 게임 `Word Bloom` Google Play 출시

---

## 1. AI 개발 · QA 자동화 핵심 사례

### 무인 실기기 회귀 QA 자동화 (Tool + AI 하이브리드)
앱과 소스를 수정하지 않고 저사양 Android/Fire TV 기기에서 장시간 회귀 테스트와 메모리·로그 수집을 자동화한 도구입니다.

- ADB `screencap` PNG(3,948.2ms) → raw 캡처(997.8ms, 약 4배 단축)
- 반복 조작·카운터 감시·기지 팝업 판정은 0-토큰 결정론 코어 처리, 미지 화면 3개 게이트만 예산형 AI 호출
- 불확실한 판정 시 입력 중단 및 유료 화면 재투입 차단(Fail-Closed)
- `ai_driver` AI 단독 자동화 대비 작업 시간 **30% 단축**
- [상세 사례 문서](docs/projects/unattended-device-qa-automation.md)

### Game QA Agent
`Sweet Crunch`의 100개 레벨을 대상으로 규칙 검사, Seed 기반 Simulation, Playwright 실제 브라우저 Action과 코드 근거 검색을 단일 요청으로 조정하는 공개 QA 에이전트입니다.

- 개발용 오류 Benchmark 16개 사례 Precision·Recall 100% (개발 사례 한정)
- 시작 상태 10,000개 감사(문제 0건, 재현율 100%), 전체 Run·Replay 각 1,000개(Replay 100%, 11.076초)
- 동일 결과 Hash를 유지하면서 사용자 조작 단계를 **8회 → 1회(87.5%↓)**로 축소
- README 500개 표기와 실제 100개 레벨 불일치를 탐지해 수정하고 회귀 Benchmark에 편입
- 사용 기술: TypeScript, Playwright, OpenAI Responses API, GitHub Actions
- [상세 문서](docs/projects/game-qa-agent.md) · [GitHub 저장소](https://github.com/aile1492/game-qa-agent) · [CI 실행 결과](https://github.com/aile1492/game-qa-agent/actions/workflows/qa.yml)

### Cocos Creator 2.x → 3.8.8 Porting Agent & MCP
복잡한 엔진 메이저 버전업을 LLM의 일회성 수정이 아니라, 독립 TypeScript Agent(조사·변경안·승인 검증·Worklog)와 Cocos Creator MCP(에디터 조회·공식 Web 빌드·Chrome 오류 수집)로 분리해 반복 검증한 프로토타입입니다.

- 공식 중간 변환(2.4 경유 → 3.8.8 Import) 결과와 Agent 수정 결과 분리
- 변경안 생성 후 원본 파일 변경 감지 시 적용 중단(승인 무결성 보장)
- 사용 기술: TypeScript, Node.js, Cocos Creator 2.x/3.8.8, MCP, Chrome
- [상세 문서](docs/projects/cocos-porting-agent-mcp.md) · [Notion 상세 사례](https://aile1492.notion.site/3c913eca6587813197fee72315aa3508)

### 멀티에이전트 개발 워크플로 & 콘텐츠 제작 자동화
- **멀티에이전트 교차 검증 하네스**: PM(설계·승인) · 구현 · 교차 모델 패밀리 리뷰 역할 분리, AST·그래프 기반 코드 탐색, 런타임 예외 로그 분석 체계화 → [상세 문서](docs/projects/multi-agent-dev-workflow.md)
- **Game Content Automation Factory**: 기획서 파싱 → 클라 XML/JS·서버 C++/H 초안·등록·리스킨 자동화 설계 → [상세 문서](docs/projects/game-content-automation-factory.md)
- **Game Content Knowledge Agent**: 확률·보상·운영 소스 자동 생성을 금지하고 근거와 수동 검토 경계를 분리한 제작 절차 → [상세 문서](docs/projects/game-content-knowledge-agent.md)

---

## 2. 저사양 디바이스 성능 · 안정성 최적화 (실무, 스토어 배포 완료)

### Android · Fire TV 메모리 · 로딩 · ANR 최적화
1~2GB 저사양 기기에서 발생한 메모리 누적, 오디오 종료 ANR, 10.5~11.6초 초기 부팅 지연을 3개 계층에서 개선하고 실제 스토어에 배포했습니다.

- **C++ Android 계층**: OpenSL 오디오 종료를 전용 직렬 teardown 워커로 분리, PCM 캐시 16MiB 바이트 상한 LRU 도입
- **JS 수명주기 계층**: 공용 UI·사운드·노드 풀러 및 200여 개 콘텐츠 스크립트의 누수 패턴 전수 감사·수정
- **에셋·로딩 계층**: Android ETC1 압축 자동 토글·복원, 빈 아틀라스 방지 가드, 초기 스크립트 로딩 분할
- **성과**: 메모리 **400MB → 240MB(40%↓)**, 초기 부팅(`Displayed`) **10.5~11.6초 → 6.3~7.0초(약 40%↓)**, **스토어 배포 완료**
- [상세 사례 문서](docs/projects/low-ram-mobile-tv-optimization.md)

---

## 3. 공개 AI 도구 (코드 검색 · 리서치 · 엔진 로그 점검)

- **Code Search Agent**: Tree-sitter 다언어 구조 청킹 + ChromaDB 의미 검색 + AI Rerank + SSE 스트리밍 → [상세 문서](docs/projects/code-search-agent.md) · [GitHub](https://github.com/aile1492/code-search-agent)
- **AI Research Agent**: LangGraph StateGraph 5단계 자율 조사 + 반복 상한·재시도·폴백 + Vercel/Render 배포 → [상세 문서](docs/projects/ai-research-agent.md) · [라이브 데모](https://ai-research-agent-nine-ashy.vercel.app) · [GitHub](https://github.com/aile1492/ai-research-agent)
- **UE5 Pipeline Health Agent (보조 프로젝트)**: Epic `Stack O Bot` 공식 샘플의 설정·로그 읽기 전용 점검(`ExitCode=1` 탐지, pytest 11개 통과). Unreal Engine 실무 경력이 아닌 개인 학습·도구 제작 경험 → [상세 문서](docs/projects/ue5-pipeline-health-agent.md) · [GitHub](https://github.com/aile1492/ue5-pipeline-health-agent)

---

## 4. 직접 완성한 게임 프로젝트

### Word Bloom (Google Play 출시)
기획, 단어 퍼즐 규칙, 화면 흐름, 저장, ComfyUI 일부 그래픽 흐름, AdMob·Google Play Billing, Android 빌드와 스토어 출시까지 단독 진행한 모바일 퍼즐 게임입니다.

![Word Bloom 게임 화면](https://raw.githubusercontent.com/aile1492/word-bloom/main/screenshots/02_gameplay.png)

- 사용 기술: Godot 4.6, GDScript, ComfyUI, AdMob, Google Play Billing
- [Google Play](https://play.google.com/store/apps/details?id=com.wordbloom.game) · [GitHub 저장소](https://github.com/aile1492/word-bloom)

### Sweet Crunch & 2048 Puzzle
- **Sweet Crunch**: TypeScript, Phaser 3 기반 5단계 규칙 조합 100레벨 매치-3 (`Game QA Agent` 테스트 대상) → [웹에서 실행](https://aile1492.github.io/sweet-crunch/) · [GitHub](https://github.com/aile1492/sweet-crunch)
- **2048 Puzzle**: Godot 4.6 정적 타입 GDScript, 로직·화면 분리 및 단위 테스트 → [웹 실행](https://aile1492.github.io/2048-puzzle-web) · [GitHub](https://github.com/aile1492/2048-puzzle)
- [게임 프로젝트 상세 설명](docs/projects/supporting-game-projects.md)

---

## 사용 기술

- **AI Tooling & QA 자동화**: Python, TypeScript, Playwright, ADB, MCP, LangGraph, FastAPI, Tree-sitter, ChromaDB, GitHub Actions, Claude / Codex / Gemini
- **실무 주력 (8년+)**: C++, JavaScript, TypeScript, Cocos Creator, Visual Studio, Android Studio, Xcode
- **성능 · 릴리즈**: OpenSL/PCM 오디오 최적화, Android ETC1, JS/V8 메모리 누수 분석, 번들 분할, CDN 핫업데이트
- **개인 게임 제작 · 보조**: Godot 4, GDScript, Phaser 3, ComfyUI, Unreal Engine 5 공식 샘플 분석(보조)

## 링크

- [Notion 포트폴리오](https://aile1492.notion.site/AI-Game-Development-Portfolio-33413eca6587815c98e5da909b315272)
- [GitHub 프로필](https://github.com/aile1492)
- [이력서용 요약](docs/resume/summary.md)
