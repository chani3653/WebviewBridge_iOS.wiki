# 🛠 Troubleshooting

## Overview

이 문서는 iOS WebView 브릿지 개발 과정에서 발생한 문제와  
그 원인 및 해결 방법을 정리한 것이다.

브릿지 구조는 Web과 Native가 동시에 관여하기 때문에  
문제가 발생했을 때 원인을 빠르게 파악하는 것이 중요하다.

---

## Issue 1. Web → Native 호출이 동작하지 않음

### Symptom

- 버튼 클릭 시 아무 반응 없음
- Native 로그에도 아무 출력 없음

---

### Cause

Web 코드에 브릿지 호출 코드가 존재하지 않음

~~~js
window.webkit.messageHandlers.bridge.postMessage(...)
~~~

이 코드가 없으면 Native로 메시지가 전달되지 않는다.

---

### Fix

브릿지 Wrapper 또는 버튼 이벤트 내부에 호출 추가

~~~js
window.webkit?.messageHandlers?.bridge?.postMessage({
  kind: "request",
  id: "test",
  action: "native.ui.toast",
  payload: { message: "HELLO" }
});
~~~

---

## Issue 2. didReceive가 호출되지 않음

### Symptom

- Web에서 postMessage 호출됨
- Native에서 아무 반응 없음

---

### Cause

message handler 이름 불일치

~~~swift
contentController.add(self, name: "bridge")
~~~

Web과 Native의 이름이 반드시 동일해야 한다.

---

### Fix

Web

~~~js
window.webkit.messageHandlers.bridge.postMessage(...)
~~~

Native

~~~swift
contentController.add(self, name: "bridge")
~~~

---

## Issue 3. Native → Web 응답이 전달되지 않음

### Symptom

- Native에서 처리 완료됨
- Web에서 response가 오지 않음

---

### Cause

`evaluateJavaScript` 실행 시점 문제

- Web이 아직 로드되지 않음
- JS 함수가 정의되지 않음

---

### Fix

Web에서 반드시 수신 함수 정의

~~~js
window.onNativeMessage = (message) => {
  console.log("received:", message);
};
~~~

또한 WebView 로드 완료 이후에만 호출하도록 보장

---

## Issue 4. Promise가 resolve되지 않음

### Symptom

- request 호출됨
- Native 응답도 정상
- UI는 계속 pending 상태

---

### Cause

response id와 request id 불일치

~~~text
request.id !== response.id
~~~

---

### Fix

Native에서 동일 id 반환

~~~swift
"id": id
~~~

---

## Issue 5. 브라우저에서는 정상인데 iOS에서만 안됨

### Symptom

- Chrome에서는 정상 동작
- iOS WebView에서는 오류 발생

---

### Cause

`window.webkit` 객체는 iOS에서만 존재

---

### Fix

환경 분기 처리

~~~js
if (window.webkit?.messageHandlers?.bridge) {
  sendToNative(message);
} else {
  console.log("Bridge not available");
}
~~~

---

## Issue 6. action이 실행되지 않음

### Symptom

- request는 전달됨
- Native에서 아무 처리 안됨

---

### Cause

Router에 action이 등록되지 않음

---

### Fix

switch문에 action 추가

~~~swift
case "native.ui.toast":
    handleToast(...)
~~~

---

## Issue 7. JSON 파싱 실패

### Symptom

- 메시지 수신은 됨
- 내부 값 접근 시 crash

---

### Cause

message.body 타입 불일치

---

### Fix

타입 안전 처리

~~~swift
guard let body = message.body as? [String: Any] else { return }
~~~

---

## Issue 8. UI 업데이트가 안됨

### Symptom

- Native 기능 실행됨
- UI 반영 안됨

---

### Cause

main thread 미사용

---

### Fix

~~~swift
DispatchQueue.main.async {
    // UI update
}
~~~

---

## Issue 9. evaluateJavaScript 실패

### Symptom

- Native에서 JS 실행 시 오류 발생

---

### Cause

- JSON 직렬화 실패
- 문자열 escaping 문제

---

### Fix

~~~swift
let data = try JSONSerialization.data(withJSONObject: message)
let json = String(data: data, encoding: .utf8)
~~~

---

## Issue 10. 로그가 안보임

### Symptom

- 브릿지 동작은 함
- Console UI에는 아무것도 없음

---

### Cause

로그 저장 로직 누락 또는 상태 업데이트 미반영

---

### Fix

로그 추가 함수 확인

~~~js
addLog({
  type: "request",
  action,
  id
});
~~~

---

## Debug Strategy

브릿지 문제 해결은 다음 순서로 접근하는 것이 가장 효율적이다.

~~~text
1. Web → postMessage 호출 여부 확인
2. Native → didReceive 호출 확인
3. action 분기 확인
4. Native 기능 실행 여부 확인
5. response 생성 확인
6. evaluateJavaScript 실행 확인
7. Web 수신 함수 호출 확인
8. pending resolve 여부 확인
~~~

---

## Key Lessons

이 프로젝트를 통해 얻은 핵심 인사이트는 다음과 같다.

- 브릿지는 “연결”보다 “흐름”이 중요하다
- request / response id 매칭이 핵심이다
- Web과 Native는 항상 분리해서 생각해야 한다
- 로그가 없으면 디버깅은 거의 불가능하다
- 브릿지는 반드시 표준 구조로 설계해야 한다

---

## Summary

브릿지 문제는 대부분 다음에서 발생한다.

- 연결 문제 (postMessage / handler)
- 구조 문제 (message format)
- 타이밍 문제 (Web load)
- 매칭 문제 (id 불일치)

이 문서에 정리된 패턴을 통해  
브릿지 통신 문제를 빠르게 해결할 수 있다.

---

## Related Pages

- [[Overview]]
- [[Architecture]]
- [[Bridge Design]]
- [[Communication Protocol]]
- [[iOS Implementation]]
- [[Web Implementation]]