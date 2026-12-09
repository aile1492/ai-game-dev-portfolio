# 이력서용 요약

## 직무 제목

게임 AI Tooling · QA/개발 자동화 엔지니어 | 상용 게임 클라이언트 8년+ · 성능 최적화

## 한 줄 소개

8년 7개월간 상용 게임 클라이언트·서버를 개발·운영하며 겪은 성능 병목과 반복 QA·제작 업무를, 결정론적 검증 코드와 AI 에이전트로 자동화하는 개발자입니다.

## 핵심 성과

- **무인 실기기 회귀 QA 자동화**: 앱 무수정 ADB raw 캡처(약 4배 가속) + 0-토큰 결정론 코어 + 예산형 AI 게이트로 AI 단독 자동화 대비 작업 시간 **30% 단축**
- **저사양 Android/Fire TV 성능·ANR 최적화 (스토어 배포 완료)**: OpenSL 오디오 스레드 분리, PCM 16MiB LRU, JS 누수 정리, ETC1 자동 토글, 초기 스크립트 분할로 메모리 **400MB → 240MB(40%↓)**, 초기 부팅(`Displayed`) **10.5~11.6초 → 6.3~7.0초(약 40%↓)**
- **재현 가능한 QA·포팅 에이전트**: `Game QA Agent`(10,000 보드 감사, 1,000 Run/Replay 100%, 조작 8→1회, CI 통과) 및 `Cocos Creator Porting Agent & MCP` 구현
- **장기 라이브 운영 & 단독 출시**: 상용 게임 클라이언트(Cocos/JS)·서버(C++) 8년 7개월, 콘텐츠 50종+ 출시, 개인 게임 `Word Bloom` Google Play 출시

## 대표 프로젝트

### 무인 실기기 회귀 QA 자동화 (Tool + AI 하이브리드)
앱·소스 무수정 원칙으로 저사양 Android/Fire TV 회귀 테스트를 자동화했습니다. 결정론 코어와 3개 게이트 예산형 AI, Fail-Closed 유료 입력 보호 가드를 결합해 AI 단독 방식 대비 작업 시간을 30% 단축했습니다.

### Game QA Agent
`Sweet Crunch` 100개 레벨을 대상으로 규칙 검사, Seed Simulation, Playwright 브라우저 Action, 코드 근거 검색을 단일 요청으로 조정하는 공개 QA 도구입니다. 결정적 판정 코드와 LLM 도구 조정을 분리해 GitHub Actions CI에서 재현 가능하게 검증했습니다.

### Cocos Creator 2.x → 3.8.8 Porting Agent & MCP
독립 TypeScript Porting Agent(분석·변경안·승인 확인·Worklog)와 Cocos Creator MCP(리소스 조회·공식 Web 빌드·Chrome 오류 수집)를 분리 설계해 반복 가능한 엔진 버전업 프로토타입을 구현했습니다.

### 저사양 Android/Fire TV 메모리·로딩·ANR 최적화
C++ 오디오 teardown 워커 분리·PCM 16MiB LRU, 공용·콘텐츠 JS 누수 수정, ETC1 자동 토글, 초기 스크립트 분할을 적용해 메모리 40% 절감 및 초기 부팅 약 40%(약 4.5초) 단축 후 실제 스토어에 배포했습니다.

### Word Bloom · Code Search Agent · AI Research Agent
Godot 4 단어 퍼즐 `Word Bloom` 기획~Google Play 단독 출시, Tree-sitter·ChromaDB·LangGraph 기반 코드 검색 에이전트와 자율 리서치 에이전트 구현 및 배포.

## 사용 기술

- **AI Tooling & QA 자동화**: Python, TypeScript, Playwright, ADB, MCP, LangGraph, FastAPI, Tree-sitter, ChromaDB, GitHub Actions, Claude / Codex / Gemini
- **실무 주력 (8년+)**: C++, JavaScript, TypeScript, Cocos Creator, Visual Studio, Android Studio, Xcode
- **성능 · 릴리즈**: OpenSL/PCM 오디오 최적화, Android ETC1, JS/V8 메모리 누수 분석, 번들 분할, CDN 핫업데이트
- **개인 게임 제작 · 보조**: Godot 4, GDScript, Phaser 3, ComfyUI, Unreal Engine 5 공식 샘플 분석(보조)

## 공개 원칙

- Unreal Engine 5는 공식 샘플 로그·설정 점검 도구를 만든 보조 프로젝트 경험입니다.
- 사내 소스 코드, 서비스·파일명, 확률·보상·경제 수치, 내부 운영 데이터는 공개하지 않습니다.
