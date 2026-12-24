# 시스템 구성과 개발 순서

이 문서는 Phase 4의 대화형 서비스 구성을 다룬다. [Phase 1 분석 연습](phase-1/README.md)은 로컬에서 문서만으로 진행한다.

Windows에서는 FastAPI, OpenCode, Python MCP 서버를 분리해 로컬에서 실행한다. 운영에서는 FastAPI만 조직 내 클라이언트에 노출한다. OpenCode와 MCP는 내부 통신으로 한정하고, 모델 호출은 승인된 조직 내 경로만 허용한다.

```mermaid
flowchart TD
    U["클라이언트"] --> F["FastAPI"]
    F --> H[("대화 이력")]
    F --> O["OpenCode"]
    O --> M["승인된 언어 모델"]
    O --> T["Python MCP"]
    T --> D["문서 검색과 원문"]
    T --> P["과제와 산출물"]
    T --> J["업무 이력"]
```

| 구성 | 담당할 일 | 우선 검증할 내용 |
| --- | --- | --- |
| FastAPI | 인증, 대화방 소유권 확인, 응답 스트리밍, 이력 저장 | 재전송과 동시 요청을 구분하는가 |
| OpenCode | 질문 해석, 도구 선택, 근거 설명 | 설치한 배포판이 서버 모드와 도구 연속 호출을 지원하는가 |
| Python MCP | 사용자 권한 확인, 데이터 조회, 출처 통일 | 모든 도구에서 같은 접근 범위를 지키는가 |
| Python 판정 모듈 | 승인된 기준과 증빙을 항목별로 대조 | 누락, 조회 실패, 예외 승인을 구별하는가 |
| Oracle | 업무 데이터 조회와 별도 대화 이력 관리 | 업무용 읽기 권한과 이력 쓰기 권한이 분리되는가 |

## 서비스 연결 전에 확인할 실행 방식

설치한 배포판의 버전과 제공 API를 기록한다. 더미 데이터로 세션 생성, 질문 전송, 도구 호출, 최종 응답 수신, 세션 재개와 삭제를 한 번씩 확인한다. 전송 성공과 답변 완료를 구분하고, 완료 이벤트나 결과 조회 방식은 설치 버전에 맞춰 선택한다.

기본 후보는 OpenCode 서버다. Python에서는 `AgentClient`에 세션 생성, 메시지 전송, 결과 수신, 취소, 삭제를 묶는다. 사용자별 권한 전달이 불가능하면 격리된 실행 환경을 시험한다. 조직 내 모델 API 직접 사용이 허용되면 Python에서 도구 호출을 제어하는 대안도 비교한다. 어느 쪽도 격리를 보장하지 못하면 다중 사용자 배포를 보류한다.

## API 초안

| 요청 | 동작 |
| --- | --- |
| `POST /v1/chats` | 인증된 사용자 소유로 대화방을 만들고 서비스의 chat_id를 반환한다. |
| `POST /v1/chats/{id}/messages` | request_id와 질문을 받는다. 같은 요청은 기존 실행으로 연결하고 응답은 SSE로 전달한다. |
| `GET /v1/chats/{id}/messages` | 접근 권한을 다시 확인하고 순번 기준으로 이전 대화를 불러온다. |
| `POST /v1/messages/{id}/feedback` | 답변별 평가와 오류 유형을 저장한다. |
| `DELETE /v1/chats/{id}` | 즉시 열람을 차단하고 연결된 세션과 파생 데이터의 삭제 상태를 추적한다. |

## 모듈 경계

- `app/api`에서 사용자 인증과 대화 API를 관리한다.
- `app/agent`에서 런타임별 요청과 응답을 변환한다.
- `app/memory`에서 원문, 요약과 복구를 담당한다.
- `mcp_server/tools`에서 조회 권한을 검사하고 `mcp_server/connectors`에서 실제 시스템과 통신한다.
- `domain`에 판정 함수를 두고 `evaluation`에서 모델 없이도 테스트한다.

## 구현 전 참고할 공개 문서

[OpenCode 서버](https://opencode.ai/docs/cli/web/) · [API](https://opencode.ai/docs/build/api) · [MCP 연결](https://opencode.ai/docs/mcp-servers/) · [도구 권한](https://opencode.ai/docs/permissions/)
