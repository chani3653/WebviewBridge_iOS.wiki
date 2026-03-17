# 🌐 Web Implementation

## Overview

Web 측 구현은 React 기반 UI를 중심으로 구성되며,  
사용자 입력을 받아 Native 기능 호출용 request 메시지를 생성하고,  
Native에서 반환한 response / event를 처리하는 역할을 담당한다.

이 프로젝트에서 Web은 단순한 렌더링 계층이 아니라,  
**브릿지 요청 생성, 상태 관리, 로그 시각화, 데이터 확인**까지 포함하는  
통합 테스트 UI 역할을 가진다.

---

## Core Responsibilities

Web 구현의 주요 책임은 다음과 같다.

| Responsibility | Description |
|----------------|-------------|
| UI Rendering | 테스트용 화면 및 탭 UI 렌더링 |
| Request Creation | Native 호출용 request 메시지 생성 |
| Pending Management | 비동기 요청 상태 저장 및 해제 |
| Response Handling | Native response 처리 |
| Event Handling | Native event 처리 |
| Console Logging | 요청/응답 로그 시각화 |
| Storage Inspection | localStorage 상태 확인 |

---

## Runtime Environment

Web은 일반 브라우저와 iOS `WKWebView` 모두에서 실행될 수 있지만,  
브릿지 기능은 iOS 환경에서만 완전히 동작한다.

### iOS WKWebView

~~~js
window.webkit?.messageHandlers?.bridge
~~~

### Browser

~~~js
window.webkit === undefined
~~~

이 차이 때문에 Web은 환경을 감지하고  
브릿지 가능 여부를 분기 처리해야 한다.

---

## App Structure

Web 모듈은 탭 기반 테스트 UI로 구성된다.

| Screen | Role |
|--------|------|
| Functions | Native 기능 호출 테스트 |
| Console | 요청/응답 로그 확인 |
| Storage | localStorage 상태 확인 |

상위 앱 구조는 다음과 같은 흐름을 가진다.

~~~text
App
 ├── Tabs
 ├── Functions
 ├── Console
 └── Storage
~~~

---

## Bridge Entry Point

Web에서 Native로 메시지를 보내는 진입점은 다음과 같다.

~~~js
window.webkit.messageHandlers.bridge.postMessage(message)
~~~

이 API는 `WKWebView`가 제공하는 JavaScript 브릿지 인터페이스이며,  
Web에서 Native 기능을 호출할 때 반드시 사용된다.

---

## Bridge Wrapper

직접 `postMessage(...)`를 여기저기서 호출하지 않고,  
브릿지 Wrapper를 통해 요청을 추상화한다.

~~~js
const sendToNative = (message) => {
  window.webkit?.messageHandlers?.bridge?.postMessage(message);
};
~~~

이렇게 하면 다음 장점이 있다.

- 브릿지 호출 방식 일원화
- 공통 전처리 / 로깅 가능
- 브라우저 fallback 처리 가능

---

## Unique ID Generation

각 request는 고유한 id를 가진다.

~~~js
const uid = () => `req-${Date.now()}-${Math.random().toString(16).slice(2)}`;
~~~

이 id는 request와 response를 연결하는 핵심 키 역할을 한다.

---

## Request Structure

Web에서 생성하는 request 메시지는 다음 구조를 따른다.

~~~js
{
  kind: "request",
  id: "req-123",
  action: "native.ui.toast",
  payload: {}
}
~~~

필드 의미는 다음과 같다.

| Field | Description |
|------|-------------|
| kind | 메시지 타입 |
| id | 요청 식별자 |
| action | 실행할 Native 기능 |
| payload | 추가 데이터 |

---

## Promise-Based Request Handling

Web에서는 비동기 요청 처리를 위해 Promise 기반 구조를 사용한다.

~~~js
const pendingRequests = {};

function requestNative(action, payload = {}) {
  return new Promise((resolve, reject) => {
    const id = uid();

    pendingRequests[id] = { resolve, reject };

    sendToNative({
      kind: "request",
      id,
      action,
      payload,
    });
  });
}
~~~

이 구조를 사용하면 다음이 가능하다.

- 비동기 응답 처리 단순화
- 병렬 요청 지원
- success / error 분기 명확화

---

## Pending State Management

pending 요청은 id를 key로 저장된다.

~~~js
pendingRequests[id] = { resolve, reject };
~~~

동작 흐름은 다음과 같다.

~~~text
1. request 생성
2. pendingRequests에 저장
3. Native 응답 대기
4. response 수신
5. resolve / reject 실행
6. pendingRequests에서 제거
~~~

---

## Response Receiver

Native에서 반환한 response는 전역 함수로 수신한다.

~~~js
window.onNativeMessage = (message) => {
  if (message.kind === "response") {
    const pending = pendingRequests[message.id];
    if (!pending) return;

    if (message.success) {
      pending.resolve(message.payload);
    } else {
      pending.reject(message.error);
    }

    delete pendingRequests[message.id];
  }
};
~~~

핵심은 다음과 같다.

- response는 반드시 id로 매칭
- pending 없으면 무시
- 처리 후 삭제

---

## Event Handling

event는 request와 독립적으로 처리된다.

~~~js
window.onNativeMessage = (message) => {
  if (message.kind === "event") {
    handleNativeEvent(message);
  }
};
~~~

예시:

~~~js
function handleNativeEvent(message) {
  switch (message.action) {
    case "native.storage.updated":
      // 상태 갱신
      break;
    default:
      break;
  }
}
~~~

---

## Functions Screen

Functions 화면은 Native 기능을 직접 테스트하는 용도로 사용된다.

예를 들어 토스트 호출은 다음과 같이 구현할 수 있다.

~~~jsx
<button
  onClick={() => {
    requestNative("native.ui.toast", {
      message: "HELLO FROM WEB",
    });
  }}
>
  Toast Test
</button>
~~~

이와 유사한 방식으로 다음 기능들을 호출할 수 있다.

- 진동
- 푸시 권한 요청
- 토큰 조회
- 외부 링크 열기

---

## Console Logging

브릿지 통신 디버깅을 위해 요청/응답 로그를 기록한다.

예시 전략:

~~~js
console.log("before postMessage");
sendToNative(message);
console.log("after postMessage");
~~~

또는 별도 로그 저장소를 둘 수 있다.

~~~js
const logs = [];

function addLog(entry) {
  logs.unshift(entry);
}
~~~

로그로 확인 가능한 항목:

- request 생성 시점
- response 수신 시점
- success / fail 여부
- elapsed time

---

## Storage Viewer

Storage 화면은 현재 Web 저장소 상태를 확인하기 위해 사용된다.

~~~js
Object.keys(localStorage).forEach((key) => {
  const value = localStorage.getItem(key);
  console.log(key, value);
});
~~~

이 기능은 다음 상황에서 유용하다.

- 브릿지 테스트 중 저장 데이터 확인
- Web 상태 검증
- 초기화/동기화 확인

---

## Environment Fallback

일반 브라우저에서는 브릿지 객체가 없을 수 있으므로  
fallback 처리가 필요하다.

~~~js
if (window.webkit?.messageHandlers?.bridge) {
  sendToNative(message);
} else {
  console.log("Bridge not available");
}
~~~

이 처리를 통해 다음을 확보할 수 있다.

- 브라우저 개발 시 오류 방지
- UI 개발과 브릿지 개발 분리 가능
- 디버깅 편의성 향상

---

## Error Handling

Web은 Promise 기반으로 success / error를 분리 처리한다.

~~~js
requestNative("native.token.get")
  .then((payload) => {
    console.log("success", payload);
  })
  .catch((error) => {
    console.error("error", error);
  });
~~~

에러 발생 가능 사례:

| Case | Description |
|------|-------------|
| Bridge unavailable | iOS 브릿지 미연결 |
| Unsupported action | Native 미지원 action |
| Invalid response | 응답 구조 불일치 |
| Timeout | 응답 지연 |

---

## Timing Considerations

Web 구현은 비동기 통신 특성을 고려해야 한다.

중요 포인트:

- request 순서와 response 순서는 다를 수 있다
- UI는 응답 완료 기준으로 갱신해야 한다
- Web 로드 직후에는 브릿지 준비 여부를 고려해야 한다

---

## Key Implementation Points

- 모든 Native 호출은 Wrapper를 통해 수행
- request는 unique id를 가짐
- response는 id로 매칭됨
- event는 독립적으로 처리됨
- Console / Storage UI로 테스트 편의성을 높임

---

## Why This Implementation Matters

이 구현은 단순한 React 화면이 아니라,  
iOS 브릿지 통신을 테스트하고 검증할 수 있는 Web 모듈이라는 점에서 의미가 있다.

특히 다음을 보여줄 수 있다.

- Web ↔ Native 연동 설계 이해
- Promise 기반 비동기 처리 능력
- 브릿지 디버깅 UI 구성 능력
- 테스트 가능한 프론트엔드 구조 설계

---

## Related Pages

- [[Overview]]
- [[Architecture]]
- [[Bridge Design]]
- [[Communication Protocol]]
- [[iOS Implementation]]
- [[Native-WebView Integration]]
- [[Troubleshooting]]