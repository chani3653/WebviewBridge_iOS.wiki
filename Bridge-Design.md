# 🔌 Bridge Design

## Overview

Bridge Layer는 Web과 Native 간 통신을 담당하는 핵심 계층이다.

Web과 Native는 직접적으로 호출하지 않으며,  
모든 상호작용은 메시지 기반으로 이루어진다.

이 구조를 통해 다음을 달성한다.

- 플랫폼 간 결합도 감소
- 확장 가능한 구조
- 일관된 통신 규칙
- 디버깅 용이성 확보

---

## Communication Model

브릿지는 세 가지 메시지 타입으로 동작한다.

| Type | Direction | Description |
|------|----------|-------------|
| request | Web → Native | 기능 실행 요청 |
| response | Native → Web | 요청 결과 반환 |
| event | Native → Web | 비동기 이벤트 전달 |

---

## Message Structure

모든 메시지는 동일한 기본 구조를 가진다.

~~~json
{
  "kind": "request",
  "id": "req-123",
  "action": "native.ui.toast",
  "payload": {}
}
~~~

---

## Message Fields

| Field | Description |
|------|-------------|
| kind | 메시지 타입 (request / response / event) |
| id | 요청 식별자 |
| action | 실행할 기능 |
| payload | 전달 데이터 |

---

## Action Naming Convention

action은 다음 규칙을 따른다.

~~~text
<target>.<domain>.<action>
~~~

### Example

~~~text
native.ui.toast
native.haptic.vibrate
native.storage.set
native.token.get
~~~

이 규칙을 통해 기능을 체계적으로 분리할 수 있다.

---

## Bridge Flow

~~~text
[Web]
  ↓ request 생성
Bridge Wrapper
  ↓
window.webkit.messageHandlers.bridge.postMessage
  ↓
[iOS Native]
WKScriptMessageHandler
  ↓
Message Parser
  ↓
Action Router
  ↓
Native Handler
  ↓
Response 생성
  ↓
evaluateJavaScript
  ↓
[Web]
Response 처리
~~~

---

## Request Handling

Web에서 request는 다음 단계로 처리된다.

~~~text
1. request 객체 생성
2. unique id 생성
3. pending 상태 저장
4. postMessage 호출
~~~

---

## Response Handling

Native는 request 처리 후 response를 생성한다.

~~~json
{
  "kind": "response",
  "id": "req-123",
  "success": true,
  "payload": {}
}
~~~

### Rules

- id는 request와 동일해야 한다
- success는 실행 결과를 나타낸다
- payload는 결과 데이터

---

## Event Handling

Native는 Web으로 비동기 이벤트를 전달할 수 있다.

~~~json
{
  "kind": "event",
  "action": "native.storage.updated",
  "payload": {}
}
~~~

### Characteristics

- request와 독립적으로 동작
- UI 상태 동기화에 사용

---

## Routing Strategy

Bridge는 action 값을 기준으로 분기한다.

~~~text
switch(action)
  ├─ native.ui.toast
  ├─ native.haptic.vibrate
  ├─ native.token.get
  └─ default → error
~~~

---

## Request-Response Matching

Web에서는 id를 기준으로 request와 response를 매칭한다.

~~~text
request.id === response.id
~~~

이를 통해 다음을 보장한다.

- 비동기 처리 안정성
- 병렬 요청 처리 가능
- 순서와 무관한 응답 처리

---

## Pending State Management

~~~text
pendingRequests = {
  "req-123": { resolve, reject }
}
~~~

동작 방식:

1. request 생성 시 저장
2. response 수신 시 resolve/reject
3. 처리 후 삭제

---

## Error Handling

에러는 response 형태로 전달된다.

~~~json
{
  "kind": "response",
  "id": "req-123",
  "success": false,
  "error": "unsupported action"
}
~~~

---

## Bridge Responsibilities

| Layer | Responsibility |
|------|----------------|
| Web Bridge | request 생성, 상태 관리 |
| Native Bridge | 메시지 수신, 라우팅, 실행 |
| Shared Protocol | 메시지 구조 정의 |

---

## Extensibility

새로운 기능 추가는 다음으로 가능하다.

1. action 정의
2. Native Handler 구현
3. Router에 등록

기존 코드 변경 없이 확장 가능하다.

---

## Design Principles

### Loose Coupling
Web과 Native를 직접 연결하지 않는다.

### Message Standardization
모든 통신을 동일한 구조로 처리한다.

### Single Entry Point
모든 요청은 하나의 브릿지 경로를 사용한다.

### Scalability
action 기반으로 기능 확장이 가능하다.

### Observability
로그 및 UI를 통해 흐름을 확인할 수 있다.

---

## Why This Design

이 설계는 다음 문제를 해결한다.

- Web ↔ Native 강결합 문제
- 비동기 처리 복잡성
- 기능 확장 시 코드 수정 증가
- 디버깅 어려움

---

## Related Pages

- [[Overview]]
- [[Architecture]]
- [[Communication Protocol]]
- [[iOS Implementation]]
- [[Web Implementation]]
- [[Troubleshooting]]