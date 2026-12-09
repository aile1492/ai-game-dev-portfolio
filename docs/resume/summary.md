# 이력서용 요약

**김민관** · 게임 AI Tooling · QA/개발 자동화 엔지니어 | 상용 게임 클라이언트 8년 이상 · 성능 최적화

> 8년 7개월간 상용 게임 클라이언트와 서버를 개발·운영하며 겪은 반복 QA, 제작, 성능 병목을 코드와 AI 도구의 조합으로 해결합니다.

---

## 핵심 성과

- **QA 작업 시간 30% 단축 (단독 설계·구현)**: 앱 수정 없는 결정론 코어 + 예산형 AI 하이브리드 (AI 단독 자동화 대비)
- **메모리 40% 감소 · 초기 부팅 약 40% 단축 (단독 수행 · 스토어 배포 완료)**: 저사양 기기 메모리 약 400MB → 240MB, 초기 부팅 약 11초 → 6.5초
- **재현 가능한 QA·포팅 에이전트**: `Game QA Agent`(1,000회 Replay 100%, 조작 8→1회, CI 통과) 및 `Cocos Creator Porting Agent & MCP` 구현
- **장기 라이브 운영 & 1인 출시**: 상용 게임 클라이언트(Cocos/JS)·서버(C++) 8년 7개월(50종+ 출시), 개인 게임 `Word Bloom` Google Play 단독 출시

---

## 대표 프로젝트

### 무인 실기기 회귀 QA 자동화 *(실무 · 단독 설계·구현)*
저사양 Android·Fire TV 실기기에서 앱을 수정하지 않고 장시간 회귀 테스트와 메모리 수집을 자동화했습니다. 반복 조작과 기지 화면은 결정론 코드로 처리하고 미지 팝업에서만 예산형 AI를 호출해, AI 단독 방식보다 작업 시간을 30% 단축했습니다.

### Game QA Agent *(공개 저장소 · CI 검증 완료)*
`Sweet Crunch` 100개 레벨의 규칙 검사, 시뮬레이션, Playwright 브라우저 검증을 한 번의 요청으로 자동 실행합니다. 결정적 판정 코드와 LLM 도구 조정을 분리해 GitHub Actions CI에서 재현 가능하게 검증했습니다.

### Cocos Creator 2.x → 3.8.8 포팅 Agent & MCP *(프로토타입)*
독립 TypeScript Agent(분석·변경안·승인 확인·Worklog)와 Cocos Creator MCP(빌드·Chrome 오류 수집)를 분리 설계해 반복 가능한 엔진 버전업 프로토타입을 구현했습니다.

### 저사양 Android · Fire TV 메모리 · 부팅 · ANR 최적화 *(실무 · 단독 수행 · 스토어 배포 완료)*
C++ 오디오 스레드 분리·PCM 16MiB LRU, JS 수명주기 누수 수정, Android ETC1 자동 토글, 초기 스크립트 분할을 적용해 메모리 40% 감소와 초기 부팅 약 40% 단축 후 실제 스토어에 배포했습니다.

### Word Bloom · Code Search Agent · AI Research Agent
Godot 4 단어 퍼즐 `Word Bloom` 기획부터 Google Play 출시까지 1인 완주. Tree-sitter·ONNX Runtime·ChromaDB 기반 코드 검색 에이전트와 LangGraph 자율 리서치 에이전트 구현 및 배포.

---

## 사용 기술

- **AI Tooling · QA**: Python, TypeScript, Playwright, ADB, MCP, LangGraph, FastAPI, Tree-sitter, ChromaDB, ONNX Runtime, GitHub Actions, Claude · Codex · Gemini
- **클라이언트 · 서버 (8년+)**: C++, JavaScript, TypeScript, Cocos Creator, Visual Studio, Android Studio, Xcode
- **성능 최적화**: OpenSL 오디오, PCM LRU, Android ETC1, JS 메모리 분석, 초기 스크립트 분할
- **개인 게임 제작**: Godot 4, GDScript, Phaser 3, ComfyUI

*사내 소스 코드, 서비스·파일명, 확률·보상 수치, 내부 운영 데이터는 공개하지 않습니다.*
