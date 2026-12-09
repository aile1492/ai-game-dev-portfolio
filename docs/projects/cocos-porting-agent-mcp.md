# Cocos Creator 2.x -> 3.8.8 포팅 Agent & Cocos Creator MCP

## 한 줄 소개

LLM을 일회성 코드 수정 도구로 쓰지 않고, 포팅 작업을 절차적으로 실행하는 독립 TypeScript Agent와 Cocos Creator를 안전하게 조회·빌드·검증하는 MCP를 설계·구현한 프로토타입입니다.

상세 사례 문서: [Notion 상세 페이지](https://aile1492.notion.site/3c913eca6587813197fee72315aa3508)

## 해결하려던 문제

Cocos Creator 2.x에서 3.8.8로 메이저 버전을 올릴 때는 스크립트 API뿐 아니라 Scene, Prefab, 애니메이션, 리소스 연결, 브라우저 런타임 동작이 함께 바뀝니다. AI가 프로젝트 파일을 바로 수정하면 다음 문제가 생깁니다.

- 어떤 기준으로 파일을 바꿨는지 추적하기 어렵습니다.
- 사람이 승인하지 않은 변경이 섞일 수 있습니다.
- 중간에 멈춘 작업을 같은 상태에서 재개하기 어렵습니다.
- 에디터 빌드 성공과 실제 Chrome 실행 성공이 뒤섞입니다.

## 시스템 구조

```mermaid
flowchart LR
    U["개발자\n범위 결정 · 변경 승인"] --> C["LLM / Codex\n원인 분석 · 다음 판단"]
    C --> A["Porting Agent (TypeScript)\n조사 · 변경안 · 승인 검증 · Worklog"]
    A --> M["Cocos Creator MCP\n에디터 조회 · 공식 Web 빌드 · Chrome 검증"]
    M --> R["실행 결과\nConsole 오류 · 검증 로그"]
    R --> C
```

### Porting Agent의 역할
1. 프로젝트의 Scene, Prefab, Script, Resource 연결 조사 (동적 리소스는 자동 삭제 제외)
2. 작은 단위의 코드 변환안 생성
3. 변경안 생성 후 원본 파일 변경 여부와 사용자 승인 상태 재확인 (불일치 시 적용 중단)
4. 승인된 변경만 적용하고 성공·실패·중단 사유를 Worklog로 기록
5. 작업 중단 시 이전 상태에서 재개

### Cocos Creator MCP의 역할
- 에디터 실행 상태, 프로젝트·리소스 상태, Scene·Component 구조 조회
- 공식 Web 빌드 실행 (2.4 중간 변환 -> 3.8.8 공식 Import 결과와 Agent 수정 결과 분리 보관)
- 사용자 확인용 및 자동 검사용 Chrome 미리보기 실행과 Console 오류 수집
- 임의 명령이나 무제한 스크립트 실행 기능은 기본 노출에서 제외

## 핵심 결과

- 판단(LLM), 반복 실행·변경 기록(독립 Agent), 에디터·브라우저 연동(MCP), 최종 승인(사람)의 책임 경계를 명확히 분리했습니다.
- 새 오류가 나타날 때마다 일회성 패치 대신 Agent와 MCP의 기능으로 편입해, 분석 -> 변경안 -> 승인 -> 공식 빌드 -> Chrome 검증의 반복 가능한 프로토타입을 완성했습니다.

## 사용 기술

TypeScript, Node.js, Cocos Creator 2.x / 3.8.8, MCP (Model Context Protocol), Chrome

## 공개 범위

실제 사내 프로젝트 코드, 리소스, 서버 정보, 내부 경로와 기존 작업 이력은 공개하지 않습니다. 공개 목적의 일반화 구조와 합성 설명만 포함합니다.
