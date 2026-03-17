# 🏗 Architecture

## Overview

이 프로젝트는 iOS `WKWebView`를 중심으로  
Web ↔ Native 간 양방향 통신을 구성한 브릿지 아키텍처를 가진다.

구조는 단순한 WebView 렌더링이 아니라,  
**Web / Bridge / Native 3계층으로 분리된 통신 구조**를 기반으로 한다.

---

## System Composition

전체 시스템은 다음 세 계층으로 구성된다.

| Layer | Description |
|------|-------------|
| Web Layer | React UI, 브릿지 요청 생성 |
| Bridge Layer | 메시지 전달, 파싱, 라우팅 |
| Native Layer | iOS 기능 실행 및 응답 처리 |

---

## High-Level Architecture

~~~text
+--------------------------------------------------+
|                  iOS Application                 |
|                                                  |
|  +--------------------------------------------+  |
|  |               Native Layer                 |  |
|  |--------------------------------------------|  |
|  | - WKWebView                                |  |
|  | - Message Handler                          |  |
|  | - Native Action Handler                    |  |
|  +------------------------▲-------------------+  |
|                           |                      |
|                           | Response / Event     |
|                           |                      |
|  +------------------------▼-------------------+  |
|  |               Bridge Layer                 |  |
|  |--------------------------------------------|  |
|  | - Message Parser                           |  |
|  | - Action Router                            |  |
|  | - Response Generator                       |  |
|  +------------------------▲-------------------+  |
|                           |                      |
|                           | Request              |
|                           |                      |
|  +------------------------▼-------------------+  |
|  |                 Web Layer                  |  |
|  |--------------------------------------------|  |
|  | - React UI                                 |  |
|  | - Bridge Wrapper                           |  |
|  | - Pending Request Manager                  |  |
|  +--------------------------------------------+  |
|                                                  |
+--------------------------------------------------+
~~~

---

## UI Architecture

이 프로젝트는 Web과 Native 상태를 동시에 확인하기 위해  
Split 구조를 기반으로 설계되었다.

| 영역 | 역할 |
|------|------|
| WebView | Web UI 및 브릿지 요청 생성 |
| Native 영역 | 메시지 로그 및 상태 확인 |

이 구조를 통해 다음이 가능하다.

- 브릿지 요청 흐름 실시간 확인
- request / response 디버깅
- 이벤트 전달 검증

---

## Layer Responsibilities

### Web Layer

- 사용자 인터페이스 렌더링
- 브릿지 request 생성
- response 처리
- pending 상태 관리

---

### Bridge Layer

- 메시지 수신 및 파싱
- action 기반 라우팅
- response / event 생성
- 메시지 구조 일관성 유지

---

### Native Layer

- WKWebView 관리
- 메시지 수신 (`WKScriptMessageHandler`)
- Native 기능 실행
- Web으로 결과 전달

---

## Request Flow

~~~text
[Web]
  ↓ 사용자 액션
request 생성
  ↓
postMessage
  ↓
[iOS]
messageHandler 수신
  ↓
Bridge Router
  ↓
Native Action 실행
  ↓
response 생성
  ↓
evaluateJavaScript
  ↓
[Web]
pending resolve
~~~

---

## Event Flow

~~~text
[Native]
  ↓ 이벤트 발생
event 생성
  ↓
evaluateJavaScript
  ↓
[Web]
handleNativeEvent
  ↓
UI 상태 업데이트
~~~

---

## Data Flow Characteristics

이 구조는 다음과 같은 특징을 가진다.

- 비동기 통신 기반
- request / response 매칭 (id 기반)
- event는 독립적으로 동작
- Web과 Native는 직접 호출하지 않음

---

## Component Relationship

| Component | Responsibility |
|----------|----------------|
| Web UI | 사용자 인터페이스 |
| Bridge Wrapper | request 생성 |
| WKWebView | 통신 채널 |
| Message Handler | 메시지 수신 |
| Router | action 분기 |
| Native Handler | 기능 실행 |

---

## Design Principles

### Message-Driven Architecture
모든 통신은 메시지 단위로 처리된다.

### Separation of Concerns
UI, 통신, 기능 실행을 계층별로 분리한다.

### Action-Based Routing
기능은 action 단위로 정의된다.

### Async-First Design
모든 흐름은 비동기 처리 기반이다.

### Debug-Friendly Structure
로그와 UI를 통해 흐름을 쉽게 추적할 수 있다.

---

## Directory Perspective

~~~text
iOS Project
├── WebView
├── Bridge
├── NativeActions
└── UI

Web Module
├── Pages
├── Components
├── Bridge
└── Utils
~~~

---

## Why This Architecture

이 구조는 다음을 해결하기 위해 설계되었다.

- Web과 Native의 강한 결합 문제
- 기능 확장 시 코드 영향 최소화
- 비동기 통신 안정성 확보
- 디버깅 어려움 개선

---

## Related Pages

- [[Overview]]
- [[Bridge Design]]
- [[Communication Protocol]]
- [[iOS Implementation]]
- [[Web Implementation]]
- [[Troubleshooting]]