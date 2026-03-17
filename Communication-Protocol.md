# 🔄 Communication Protocol

## Overview

이 문서는 Web ↔ Native 간 브릿지 통신에서 사용되는  
메시지 규칙과 실제 동작 흐름을 정의한다.

브릿지는 메시지 기반으로 동작하며,  
request / response / event 세 가지 타입을 중심으로 구성된다.

---

## Communication Types

| Type | Direction | Description |
|------|----------|-------------|
| request | Web → Native | 기능 실행 요청 |
| response | Native → Web | 요청 결과 반환 |
| event | Native → Web | 비동기 상태 전달 |

---

## Message Lifecycle

전체 통신 흐름은 다음과 같다.

~~~text
Web → request → Native
Native → response → Web
Native → event → Web (optional)
~~~

---

## Request Protocol

Web에서 Native로 기능을 요청할 때 사용된다.

### Structure

~~~json
{
  "kind": "request",
  "id": "req-123",
  "action": "native.ui.toast",
  "payload": {}
}
~~~

### Rules

- 모든 request는 고유한 id를 가진다
- action은 실행할 기능을 정의한다
- payload는 JSON 형태로 전달된다

---

## Response Protocol

Native에서 Web으로 request 결과를 반환할 때 사용된다.

### Structure

~~~json
{
  "kind": "response",
  "id": "req-123",
  "success": true,
  "payload": {}
}
~~~

### Rules

- response는 request와 동일한 id를 가진다
- success는 실행 결과를 나타낸다
- 실패 시 error 필드를 포함할 수 있다

---

## Event Protocol

Native에서 Web으로 비동기 이벤트를 전달할 때 사용된다.

### Structure

~~~json
{
  "kind": "event",
  "action": "native.storage.updated",
  "payload": {}
}
~~~

### Rules

- event는 특정 request와 연결되지 않는다
- id를 포함하지 않는다
- 상태 변화 전달에 사용된다

---

## Full Communication Flow

~~~text
[Web]
  ↓ request 생성
postMessage
  ↓
[iOS]
WKScriptMessageHandler
  ↓
Router 분기
  ↓
Native 기능 실행
  ↓
response 생성
  ↓
evaluateJavaScript
  ↓
[Web]
pending resolve
~~~

---

## Request-Response Matching

Web에서는 request와 response를 id 기준으로 매칭한다.

~~~text
request.id === response.id
~~~

이를 통해 다음을 보장한다.

- 비동기 처리 안정성
- 병렬 요청 처리 가능
- 순서와 무관한 응답 처리

---

## State Management Flow

~~~text
1. request 생성
2. pendingRequests에 저장
3. Native 응답 대기
4. response 수신
5. resolve 또는 reject 실행
6. pending 제거
~~~

---

## Error Handling Protocol

에러는 response 형태로 전달된다.

### Example

~~~json
{
  "kind": "response",
  "id": "req-123",
  "success": false,
  "error": "unsupported action"
}
~~~

---

## Error Cases

| Case | Description |
|------|-------------|
| invalid action | 정의되지 않은 action |
| invalid payload | payload 구조 오류 |
| native failure | Native 실행 실패 |
| timeout | 응답 지연 |

---

## Event Use Cases

event는 다음 상황에서 사용된다.

| Scenario | Description |
|----------|-------------|
| storage update | 데이터 변경 알림 |
| app state change | 앱 상태 변화 |
| initialization | 초기화 완료 |

---

## Timing Considerations

브릿지 통신은 비동기적으로 동작한다.

주의사항:

- request 순서 ≠ response 순서
- UI는 반드시 비동기 기반으로 처리해야 한다
- timeout 처리를 고려해야 한다

---

## Protocol Constraints

다음 규칙을 반드시 준수해야 한다.

- 모든 request는 response를 가져야 한다
- id는 반드시 unique 해야 한다
- action은 명확하게 정의되어야 한다
- payload는 JSON 직렬화 가능해야 한다

---

## Why This Protocol

이 프로토콜은 다음을 보장한다.

- 플랫폼 간 통신 표준화
- 안정적인 비동기 처리
- 확장 가능한 구조
- 디버깅 용이성

---

## Related Pages

- [[Overview]]
- [[Architecture]]
- [[Bridge Design]]
- [[iOS Implementation]]
- [[Web Implementation]]
- [[Troubleshooting]]