# 🍎 iOS Implementation

## Overview

iOS 측 구현은 `WKWebView`를 중심으로 구성되며,  
Web에서 전달한 메시지를 수신하고, Native 기능을 실행한 뒤,  
그 결과를 다시 Web으로 반환하는 역할을 담당한다.

핵심 구현 포인트는 다음과 같다.

- `WKWebView` 설정
- `WKScriptMessageHandler` 등록
- request 메시지 수신
- action 기반 Native 기능 실행
- response / event 메시지 반환

---

## WKWebView Setup

iOS에서는 `WKWebViewConfiguration`과 `WKUserContentController`를 사용하여  
브릿지 핸들러를 등록한다.

~~~swift
let contentController = WKUserContentController()
contentController.add(self, name: "bridge")

let configuration = WKWebViewConfiguration()
configuration.userContentController = contentController

let webView = WKWebView(frame: .zero, configuration: configuration)
~~~

이 설정을 통해 Web은 다음 API를 사용할 수 있다.

~~~js
window.webkit.messageHandlers.bridge.postMessage(...)
~~~

---

## Core Responsibilities

iOS 구현의 주요 책임은 다음과 같다.

| Responsibility | Description |
|----------------|-------------|
| WebView Hosting | Web UI를 WKWebView에 로드 |
| Message Receiving | Web request 메시지 수신 |
| Action Handling | action에 따라 Native 기능 실행 |
| Response Sending | 처리 결과를 Web에 반환 |
| Event Sending | Native 상태를 Web에 전달 |
| Logging | 통신 흐름을 추적할 수 있도록 기록 |

---

## Message Receiving

Web에서 전달된 메시지는 `WKScriptMessageHandler`를 통해 수신된다.

~~~swift
extension ViewController: WKScriptMessageHandler {
    func userContentController(_ userContentController: WKUserContentController,
                               didReceive message: WKScriptMessage) {
        guard message.name == "bridge" else { return }
        guard let body = message.body as? [String: Any] else { return }

        handleBridgeMessage(body)
    }
}
~~~

여기서 핵심은 다음과 같다.

- handler 이름이 정확히 `bridge`여야 한다
- 메시지는 JSON 직렬화 가능한 형태여야 한다
- body를 파싱한 뒤 내부 Router로 전달한다

---

## Message Parsing

수신한 메시지는 kind / id / action / payload 기준으로 파싱된다.

~~~swift
func handleBridgeMessage(_ message: [String: Any]) {
    guard let kind = message["kind"] as? String else { return }
    guard let id = message["id"] as? String else { return }
    guard let action = message["action"] as? String else { return }

    let payload = message["payload"] as? [String: Any] ?? [:]

    routeRequest(kind: kind, id: id, action: action, payload: payload)
}
~~~

---

## Action Routing

iOS 측에서는 action 값을 기준으로 기능을 분기한다.

~~~swift
func routeRequest(kind: String, id: String, action: String, payload: [String: Any]) {
    switch action {
    case "native.ui.toast":
        handleToast(id: id, payload: payload)

    case "native.haptic.vibrate":
        handleHaptic(id: id, payload: payload)

    case "native.token.get":
        handleTokenRequest(id: id)

    default:
        sendErrorResponse(id: id, error: "unsupported action: \(action)")
    }
}
~~~

이 구조를 사용하면 다음 장점이 있다.

- action별 책임 분리
- 기능 추가 시 확장 용이
- 디버깅 시 흐름 추적이 쉬움

---

## Native Action Handling

실제 Native 기능은 별도 handler 메서드에서 처리한다.

### Example: Toast

~~~swift
func handleToast(id: String, payload: [String: Any]) {
    let message = payload["message"] as? String ?? ""

    DispatchQueue.main.async {
        self.showToast(message: message)
        self.sendSuccessResponse(id: id, payload: [:])
    }
}
~~~

### Example: Haptic

~~~swift
func handleHaptic(id: String, payload: [String: Any]) {
    DispatchQueue.main.async {
        let generator = UINotificationFeedbackGenerator()
        generator.notificationOccurred(.success)
        self.sendSuccessResponse(id: id, payload: [:])
    }
}
~~~

### Example: Token Request

~~~swift
func handleTokenRequest(id: String) {
    let token = "sample-token"

    sendSuccessResponse(id: id, payload: [
        "token": token
    ])
}
~~~

---

## Response Sending

Native는 처리 결과를 response 메시지로 Web에 반환한다.

~~~swift
func sendSuccessResponse(id: String, payload: [String: Any]) {
    let response: [String: Any] = [
        "kind": "response",
        "id": id,
        "success": true,
        "payload": payload
    ]

    sendToWeb(response)
}
~~~

에러의 경우에는 실패 응답으로 전달한다.

~~~swift
func sendErrorResponse(id: String, error: String) {
    let response: [String: Any] = [
        "kind": "response",
        "id": id,
        "success": false,
        "error": error
    ]

    sendToWeb(response)
}
~~~

---

## Sending Data Back to Web

응답과 이벤트는 `evaluateJavaScript`를 통해 Web으로 전달한다.

~~~swift
func sendToWeb(_ message: [String: Any]) {
    guard let data = try? JSONSerialization.data(withJSONObject: message),
          let jsonString = String(data: data, encoding: .utf8) else {
        return
    }

    let script = "window.onNativeMessage(\(jsonString))"
    webView.evaluateJavaScript(script, completionHandler: nil)
}
~~~

이 방식은 다음을 의미한다.

- Web은 전역 수신 함수 `window.onNativeMessage(...)`를 제공해야 한다
- Native는 메시지를 JSON 문자열로 직렬화해서 전달한다

---

## Event Sending

response 외에도 Native는 독립적인 event 메시지를 보낼 수 있다.

~~~swift
func sendEvent(action: String, payload: [String: Any]) {
    let event: [String: Any] = [
        "kind": "event",
        "action": action,
        "payload": payload
    ]

    sendToWeb(event)
}
~~~

예를 들어 다음과 같은 상황에서 사용할 수 있다.

- Native 상태 변경
- 초기화 완료 알림
- 저장소 변경 알림

---

## UI Thread Handling

Native UI 작업은 반드시 main thread에서 처리해야 한다.

~~~swift
DispatchQueue.main.async {
    // UI update
}
~~~

해당 원칙이 필요한 이유는 다음과 같다.

- 토스트, 알럿, 햅틱 등 UI 관련 작업 안전성 확보
- WebView와 연동되는 일부 작업의 일관성 확보

---

## WebView Loading Strategy

이 프로젝트는 개발 단계에서 Web을 개발 서버로 로드하는 구조를 사용한다.

~~~swift
if let url = URL(string: "http://<local-ip>:5173") {
    webView.load(URLRequest(url: url))
}
~~~

이 구조를 사용하면 다음이 가능하다.

- Web 코드 수정 즉시 반영
- Native 재빌드 없이 UI 테스트 가능
- 브릿지 연동 테스트 반복 속도 향상

---

## Logging Strategy

메시지 흐름을 추적하기 위해 요청/응답/에러를 로그로 기록할 수 있다.

~~~swift
func log(_ message: String) {
    print("[Bridge] \(message)")
}
~~~

예시 로그:

~~~text
[Bridge] request received: native.ui.toast
[Bridge] response sent: req-123
[Bridge] error: unsupported action
~~~

로그는 다음 확인에 유용하다.

- didReceive 호출 여부
- action 분기 결과
- response 전송 여부
- 에러 원인 파악

---

## Error Handling Considerations

iOS 측에서는 다음과 같은 오류를 처리해야 한다.

| Error Case | Handling Strategy |
|------------|-------------------|
| invalid message body | 메시지 무시 또는 에러 반환 |
| missing required field | 에러 response 반환 |
| unsupported action | 에러 response 반환 |
| JavaScript evaluation failure | 로그 기록 및 재시도 검토 |

---

## Security Considerations

브릿지 메시지는 외부 입력이므로 항상 검증해야 한다.

주요 고려사항:

- `action` whitelist 사용
- `payload` 타입 검증
- 예기치 않은 JavaScript 실행 방지
- 민감한 Native 기능 직접 노출 금지

---

## Key Implementation Points

- `WKWebViewConfiguration`에서 message handler 등록
- `WKScriptMessageHandler`로 request 수신
- action 기반 라우팅으로 Native 기능 분기
- `evaluateJavaScript`로 Web에 response/event 전달
- main thread에서 UI 관련 작업 수행

---

## Why This Implementation Matters

이 구현은 단순히 WebView를 띄우는 수준이 아니라,  
iOS 환경에서 Web ↔ Native 통신을 실제 서비스 구조처럼 설계하고 다루는 방법을 보여준다.

특히 다음 역량을 보여줄 수 있다.

- `WKWebView` 이해
- 브릿지 구조 설계
- 비동기 요청 처리
- Native 기능 통합
- 디버깅 가능한 구조 구현

---

## Related Pages

- [[Overview]]
- [[Architecture]]
- [[Bridge Design]]
- [[Communication Protocol]]
- [[Native-WebView Integration]]
- [[Troubleshooting]]