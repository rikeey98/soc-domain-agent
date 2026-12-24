# 대화 기록과 기억 관리

**기록의 기준은 Oracle이다.** 사용자가 읽는 대화 원문과 다음 답변에 필요한 맥락을 구분한다. OpenCode 세션은 이어서 작업할 때 쓰고, 사라지면 서비스의 기록으로 복구한다. 초기에는 Redis와 별도 벡터 저장소를 추가하지 않는다.

| 논리 테이블 | 핵심 필드와 제약 | 사용 목적 |
| --- | --- | --- |
| CHAT_SESSION | chat_id, owner_id, runtime_ref, summary, summary_seq, context_json, status | 대화 소유자와 복구 지점 관리 |
| CHAT_MESSAGE | message_id, chat_id, seq, request_id, role, body, status, sources_json, created_at | 질문과 최종 답변 저장. (chat_id, seq)와 (chat_id, request_id, role) 중복 방지 |
| TOOL_EXECUTION | message_id, tool_name, status, source_ref, as_of, elapsed_ms | 조회 실패와 근거 추적. 원시 응답과 인증값 제외 |
| CHAT_FEEDBACK | message_id, user_id, rating, reason, comment_text | 오답 원인 파악과 회귀 사례 선별 |
| USER_MEMORY · 후속 단계 | user_id, key, value, source_id, expires_at | 사용자가 저장을 요청한 기본값과 표시 선호 |

기본 설계에서 ID는 VARCHAR2, 순번은 NUMBER, 본문·요약은 CLOB, 시각은 TIMESTAMP WITH TIME ZONE을 사용한다. JSON 필드의 저장 형식과 유효성 검증 방식은 대상 Oracle 버전을 확인해 결정한다.

## 메시지 한 건의 처리 순서

1. 인증된 사용자와 대화 소유자를 확인한다. 과제 접근 권한은 매 요청에 다시 검사한다. 같은 방에서는 한 번에 한 요청만 실행하고, 중복된 request_id에는 기존 결과나 진행 상태를 반환한다.
2. 질문을 먼저 저장한다. 같은 권한 범위의 유효한 세션이 있으면 새 질문만 보낸다. 내부 세션 ID는 클라이언트에 노출하지 않는다.
3. 세션이 유실됐으면 새 세션에서 최근 요약과 summary_seq 이후의 대화, 현재 질문을 순서대로 한 번씩 전달한다. 입력이 길면 앞부분을 추가 요약하고 요약문과 반영 순번을 함께 갱신한다.
4. 응답을 스트리밍하고 최종 답변, 근거, 기준 시각을 저장한다. 실패·취소된 답변은 상태를 표시하고 다음 요약에서 확정된 사실로 쓰지 않는다.
5. 응답 완료 뒤 요약을 갱신한다. 이전 작업이 늦게 끝나 최신 요약을 덮지 않도록 순번이 전진할 때만 반영한다.

## 복구할 정보와 다시 조회할 정보

“어제보다 얼마나 좋아졌어?”라는 질문에는 직전 대화의 과제, 단계, IP를 사용한다. 예를 들어 어제와 오늘의 공식 이력이 각각 65%와 70%라면 5%p 상승으로 답한다. 과거 이력이 없으면 현재 수치만 알리고 비교에 필요한 기준일을 명시한다. 이전 답변을 공식 측정값으로 간주하지 않는다.

새 대화는 기본적으로 빈 맥락에서 시작한다. 기존 대화에서 사용자가 대상을 정정하면 이전 필터와 관련 근거를 초기화한다. 권한이 축소되면 세션을 폐기하고 원문, 제목, 요약, 캐시와 출처를 재검사한다. 안전하게 분리할 수 없는 대화는 재사용과 열람을 차단한다.

**보존과 삭제**　실데이터 시범 운영 전에 원문·도구 이력·백업의 보존 기간과 운영자 열람 범위를 정한다. 삭제 요청이 들어오면 열람을 막고 진행 중인 요약 작업을 중단한다. 연결 세션, 요약, 파생 기억, 캐시와 원문을 정책에 맞게 정리하고 실패한 작업은 재시도한다. 인증값과 민감한 원문은 일반 로그에 남기지 않는다.

## 외부 명세와 연결되는 부분

[OpenCode의 대화 압축](https://opencode.ai/docs/compaction/)과 서비스가 저장하는 요약의 역할을 구별한다. 런타임 압축은 입력 길이를 관리하고 서비스 요약은 런타임 유실 시 복구를 돕는다. [MCP 보안 지침](https://modelcontextprotocol.io/specification/latest/basic/security_best_practices)을 참고해 사용자 인증과 세션 소유권 확인을 각각 시험한다.
