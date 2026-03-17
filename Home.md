# 📱 iOS WebView Bridge Test App

iOS `WKWebView` 기반으로  
Web ↔ Native 간 양방향 통신을 테스트하기 위한 브릿지 데모 프로젝트이다.

---

## 🎯 Purpose

이 프로젝트는 다음을 검증하기 위해 제작되었다.

- Web에서 Native 기능 호출
- Native에서 Web으로 응답 및 이벤트 전달
- 메시지 기반 브릿지 구조 설계
- 통신 흐름 시각화 및 디버깅

---

## 🧩 System Overview

이 프로젝트는 두 개의 영역으로 구성된다.

| Layer | Description |
|------|-------------|
| iOS Native | WKWebView, 브릿지 처리, Native 기능 실행 |
| Web Module | React 기반 UI, 브릿지 요청 생성 및 로그 확인 |

---

## 🏗 Architecture Snapshot

Web → Bridge → Native → Bridge → Web 구조로 동작한다.

- Web에서 request 생성
- WKWebView를 통해 Native 전달
- Native에서 action 처리
- response / event를 Web으로 반환

---

## 📺 Key Features

- Native 기능 테스트 UI (Toast, Haptic, Token 등)
- Promise 기반 브릿지 요청 처리
- request / response 매칭 구조
- 로그 시각화 (Console)
- LocalStorage 확인 UI

---

## 🖥 UI Structure

앱은 다음과 같은 구조로 구성된다.

| 영역 | 설명 |
|------|------|
| WebView | 브릿지 테스트 UI |
| Native 영역 | 로그 및 상태 확인 |

또한 Web UI는 탭 기반으로 구성된다.

- 기능 테스트
- 콘솔 로그
- 데이터 확인

---

## 🔄 Communication Model

브릿지는 메시지 기반으로 동작한다.

| Type | Direction | Description |
|------|----------|-------------|
| request | Web → Native | 기능 요청 |
| response | Native → Web | 결과 반환 |
| event | Native → Web | 비동기 이벤트 |

---

## 📚 Wiki Structure

### Architecture & Design
- [[Architecture]]
- [[Bridge Design]]
- [[Communication Protocol]]

### Implementation
- [[iOS Implementation]]
- [[Web Implementation]]
- [[Native-WebView Integration]]

### Debugging
- [[Troubleshooting]]
- [[Console Logging]]

### Demo
- [[Demo Scenario]]

### Future
- [[Future Improvements]]

---

## 🚀 Recommended Reading Order

1. Architecture
2. Bridge Design
3. Communication Protocol
4. Demo Scenario
5. Implementation (iOS / Web)
6. Troubleshooting

---

## 💡 Summary

이 프로젝트는 단순한 WebView 앱이 아니라  
iOS 환경에서 Web ↔ Native 통신 구조를 설계하고 검증하기 위한 테스트 플랫폼이다.

- 메시지 기반 브릿지 구조
- 비동기 요청 처리
- 디버깅 가능한 UI 구조

즉, **브릿지 설계 + 구현 + 검증까지 포함된 통합 데모 프로젝트**이다.