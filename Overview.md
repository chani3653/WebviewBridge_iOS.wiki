# 📘 Overview

## Introduction

이 프로젝트는 iOS `WKWebView` 환경에서  
Web ↔ Native 간 양방향 통신을 검증하기 위한 브릿지 테스트 애플리케이션이다.

단순히 WebView에 웹 화면을 띄우는 수준이 아니라,  
웹에서 Native 기능을 호출하고, Native가 다시 웹으로 응답과 이벤트를 전달하는  
**메시지 기반 통신 구조**를 실제로 구현하고 검증하는 데 목적이 있다.

---

## Project Goal

이 프로젝트의 핵심 목표는 다음과 같다.

- Web에서 Native 기능을 일관된 방식으로 호출
- Native에서 Web으로 응답 및 이벤트 전달
- 브릿지 메시지 구조 표준화
- 통신 흐름을 시각적으로 검증할 수 있는 테스트 환경 구성
- 디버깅이 쉬운 구조 설계

---

## Background

iOS 앱에서 `WKWebView`를 사용할 때,  
웹 화면과 네이티브 기능을 함께 사용하는 경우가 많다.

예를 들어 다음과 같은 요구사항이 발생할 수 있다.

- 웹 화면에서 진동 호출
- 웹 화면에서 토큰 조회
- 웹 화면에서 네이티브 토스트 표시
- 네이티브 상태 변화를 웹 화면에 반영

이때 Web과 Native가 직접 강하게 결합되면  
기능 추가나 유지보수가 어려워질 수 있다.

이 프로젝트는 이러한 문제를 해결하기 위해  
**브릿지 계층을 중심으로 통신을 분리**하고,  
request / response / event 기반의 메시지 흐름으로 구조를 정리하였다.

---

## Scope

이 프로젝트는 다음 범위를 중심으로 구성된다.

| Area | Description |
|------|-------------|
| iOS Native | WKWebView 구성, 메시지 수신, Native 기능 실행 |
| Web Module | React 기반 UI, 브릿지 요청 생성, 응답 처리 |
| Bridge Layer | 메시지 파싱, action 라우팅, response/event 전달 |
| Debug UI | 로그 확인, 데이터 확인, 통신 흐름 검증 |

---

## What This Project Demonstrates

이 프로젝트를 통해 보여주고자 한 것은 다음과 같다.

### 1. WebView Bridge Design
웹과 네이티브의 통신을 단순 호출이 아니라  
**설계 가능한 브릿지 구조**로 정리하였다.

### 2. Message-Driven Communication
모든 상호작용은 메시지 단위로 이루어진다.

- request
- response
- event

이 구조를 통해 통신 규칙을 일관되게 유지할 수 있다.

### 3. Async Request Handling
Web에서는 Promise 기반으로 요청 상태를 관리하고,  
Native 응답을 id 기준으로 매칭하여 비동기 흐름을 안정적으로 처리한다.

### 4. Debuggable UI Structure
WebView와 Native 로그 영역을 함께 확인할 수 있는 구조를 통해  
통신 문제를 쉽게 추적할 수 있도록 했다.

---

## Core Scenario

이 프로젝트의 대표 시나리오는 다음과 같다.

1. 사용자가 Web UI에서 버튼을 누른다
2. Web이 request 메시지를 생성한다
3. `window.webkit.messageHandlers.bridge.postMessage(...)`로 Native에 전달한다
4. Native가 메시지를 수신하고 action을 분석한다
5. 해당 Native 기능을 실행한다
6. 실행 결과를 response 메시지로 Web에 반환한다
7. Web이 응답을 처리하고 UI를 갱신한다

이 시나리오는 브릿지 구조의 기본 동작을 가장 잘 보여준다.

---

## Main Features

| Feature | Description |
|---------|-------------|
| Native Function Call | Web에서 Native 기능 호출 |
| Response Handling | Native 결과를 Web으로 반환 |
| Event Delivery | Native 상태 변화를 Web에 전달 |
| Console Logging | 요청/응답 로그 시각화 |
| Storage View | Web 저장소 상태 확인 |

---

## Why This Project Matters

이 프로젝트가 가지는 의미는 다음과 같다.

- 단순한 WebView 샘플이 아니라는 점
- Web ↔ Native 통신을 실제 구조로 설계했다는 점
- 비동기 요청 처리와 디버깅 구조까지 포함했다는 점
- iOS와 Web 양쪽 관점을 함께 고려했다는 점

즉, 이 프로젝트는  
**“WKWebView를 사용하는 앱에서 브릿지를 어떻게 설계하고 검증할 것인가”**에 대한  
실전형 데모라고 볼 수 있다.

---

## Expected Benefits

이 구조를 사용하면 다음과 같은 장점이 있다.

| Benefit | Description |
|---------|-------------|
| Maintainability | Web과 Native의 책임 분리 |
| Scalability | action 추가를 통한 기능 확장 용이 |
| Debuggability | 메시지 흐름 추적 가능 |
| Reusability | 브릿지 패턴 재사용 가능 |
| Consistency | 통신 규칙 표준화 |

---

## Intended Audience

이 문서는 다음과 같은 독자를 대상으로 한다.

- iOS WebView 브릿지 구조를 이해하려는 개발자
- Web ↔ Native 통신 설계를 검토하는 면접관
- 프로젝트 구조와 구현 의도를 빠르게 파악하려는 리뷰어

---

## Relationship to Other Pages

이 페이지는 프로젝트의 전체 목적과 범위를 설명하는 시작점이다.

세부 내용은 아래 페이지에서 이어진다.

- [[Architecture]]: 전체 구조 설명
- [[Bridge Design]]: 브릿지 설계 원칙과 메시지 구조
- [[Communication Protocol]]: 실제 통신 규칙과 흐름
- [[iOS Implementation]]: iOS 쪽 구현 상세
- [[Web Implementation]]: Web 쪽 구현 상세
- [[Troubleshooting]]: 개발 중 발생한 문제와 해결 과정

---

## Summary

이 프로젝트는 iOS `WKWebView` 기반 환경에서  
Web ↔ Native 간 양방향 통신을 설계, 구현, 검증하기 위한 브릿지 테스트 애플리케이션이다.

핵심은 다음과 같다.

- 메시지 기반 브릿지 구조
- request / response / event 프로토콜
- Promise 기반 비동기 처리
- 디버깅 가능한 테스트 UI

즉, 단순 WebView 데모가 아니라  
**브릿지 설계와 통합 검증을 위한 실전형 프로젝트**이다.