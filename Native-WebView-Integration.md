# 🔗 Native-WebView Integration

## Overview

이 문서는 iOS Native와 WebView 간 통합 방식과  
브릿지 통신이 실제로 연결되는 구조를 설명한다.

이 프로젝트는 단순히 Web을 로드하는 것이 아니라,  
**Web ↔ Native 간 양방향 통신이 가능한 통합 구조**를 구성하는 것을 목표로 한다.

---

## Integration Architecture

iOS와 Web은 `WKWebView`를 통해 연결된다.

~~~text
[iOS Native]
   ↓
WKWebView
   ↓
[Web Module (React)]
~~~

여기에 브릿지 계층이 추가되어 다음과 같은 구조가 된다.

~~~text
Web → Bridge → Native → Bridge → Web
~~~

---

## WebView Initialization

iOS에서는 `WKWebView`를 생성하고,  
브릿지 통신을 위해 message handler를 등록한다.

~~~swift
let contentController = WKUserContentController()
contentController.add(self, name: "bridge")

let configuration = WKWebViewConfiguration()
configuration.userContentController = contentController

let webView = WKWebView(frame: .zero, configuration: configuration)
~~~

이 설정을 통해 Web에서 다음 API를 사용할 수 있다.

~~~js
window.webkit.messageHandlers.bridge.postMessage(...)
~~~

---

## Web Loading Strategy

Web은 개발 서버를 통해 로드된다.

~~~swift
if let url = URL(string: "http://<local-ip>:5173") {
    webView.load(URLRequest(url: url))
}
~~~

### 특징

- Web 코드 변경 즉시 반영
- Native 재빌드 없이 테스트 가능
- 브릿지 통신 디버깅 용이

---

## Communication Entry Points

### 1. Web → Native

Web은 다음 API를 통해 Native로 메시지를 전달한다.

~~~js
window.webkit.messageHandlers.bridge.postMessage(message)
~~~

### 2. Native → Web

Native는 JavaScript 실행을 통해 Web으로 메시지를 전달한다.

~~~swift
webView.evaluateJavaScript("window.onNativeMessage(...)")
~~~

---

## Bridge Binding

Web과 Native는 다음 두 개의 인터페이스로 연결된다.

| Direction | Method |
|----------|--------|
| Web → Native | `postMessage` |
| Native → Web | `evaluateJavaScript` |

이 두 경로가 브릿지 통신의 핵심이다.

---

## Lifecycle Flow

통합 흐름은 다음과 같이 진행된다.

~~~text
1. iOS 앱 실행
2. WKWebView 생성
3. message handler 등록
4. Web 페이지 로드
5. Web 초기화 완료
6. 브릿지 통신 시작
~~~

---

## Communication Timing

브릿지 통신은 Web이 완전히 로드된 이후에만 정상 동작한다.

### 문제 상황

- Web 로드 전에 메시지 전송 → 실패

### 해결 방법

- Web ready 상태 확인
- 초기 event 전달로 sync 처리

---

## Web Ready Handling

Native는 Web이 준비된 시점을 고려해야 한다.

예시 전략:

~~~text
1. Web 로드 완료
2. Native → Web "ready" 이벤트 전달
3. Web에서 브릿지 활성화
~~~

또는

~~~text
Web에서 최초 request를 보내며 연결 확인
~~~

---

## Environment Differences

브릿지 코드는 실행 환경에 따라 다르게 동작한다.

### iOS 환경

~~~js
window.webkit.messageHandlers.bridge 존재
→ Native 호출 가능
~~~

### 일반 브라우저

~~~js
window.webkit 없음
→ fallback 필요
~~~

---

## Fallback Handling

Web에서는 브릿지 미존재 상황을 처리해야 한다.

~~~js
if (window.webkit?.messageHandlers?.bridge) {
  // iOS
} else {
  console.log("Bridge not available");
}
~~~

---

## Debug Integration

이 프로젝트는 통합 디버깅을 위해 다음 구조를 사용한다.

| Component | Purpose |
|----------|---------|
| Web Console | 요청/응답 로그 확인 |
| Native Log | 메시지 흐름 확인 |
| Split UI | Web + Native 동시 확인 |

---

## Common Issues in Integration

### 1. messageHandlers 없음

- 원인: iOS handler 미등록
- 결과: Web → Native 호출 실패

---

### 2. didReceive 호출 안됨

- 원인: handler 이름 불일치
- 결과: 메시지 수신 실패

---

### 3. evaluateJavaScript 실패

- 원인: Web 미로드 상태
- 결과: response 전달 실패

---

## Integration Constraints

다음 조건을 반드시 만족해야 한다.

- handler 이름 일치 (`bridge`)
- Web이 로드된 이후 통신 시작
- 메시지 구조 JSON 유지
- JavaScript 실행 가능한 상태 유지

---

## Why This Integration Matters

이 구조는 단순 WebView 사용을 넘어  
Web과 Native를 하나의 시스템처럼 동작하게 만든다.

이를 통해 다음이 가능하다.

- Web UI + Native 기능 결합
- 빠른 UI 변경 (Web)
- 안정적인 기능 실행 (Native)
- 통합된 사용자 경험 제공

---

## Summary

이 프로젝트의 통합 구조는 다음과 같다.

- WKWebView를 중심으로 Web과 Native 연결
- messageHandlers와 evaluateJavaScript를 통한 양방향 통신
- 개발 서버 기반 Web 로딩
- 디버깅 가능한 통합 UI 구조

즉, 단순한 WebView 앱이 아니라  
**Web과 Native를 하나의 시스템으로 통합한 브릿지 구조**이다.

---

## Related Pages

- [[Overview]]
- [[Architecture]]
- [[Bridge Design]]
- [[Communication Protocol]]
- [[iOS Implementation]]
- [[Troubleshooting]]