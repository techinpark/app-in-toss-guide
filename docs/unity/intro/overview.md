# 앱인토스 Unity 적용 가이드

- Source: https://developers-apps-in-toss.toss.im/unity/intro/overview.md

Unity로 만든 게임을 앱인토스 미니앱 환경에 빠르게 전환할 수 있는 가이드예요.\
기존 Unity 프로젝트를 그대로 유지하면서, WebGL을 통해 앱인토스 미니앱 플랫폼에 손쉽게 적용할 수 있어요.

---

## 소개

앱인토스 Unity WebGL 미니앱 가이드는 기존 Unity 게임을 미니앱으로 옮길 때,\
엔진 교체나 핵심 코드 수정 없이도 앱인토스 플랫폼에서 그대로 실행할 수 있도록 돕습니다.

이 가이드의 목표는 개발 리소스를 최소화하고, Unity 프로젝트를 효율적으로 전환하는 거예요.\
기존 빌드 환경과 코드베이스를 그대로 유지하면서 앱인토스 미니앱 런타임에 자연스럽게 통합되도록 설계됐어요.

---

## 문서 구조

### 📚 기본 문서

* [소개](overview.md) - 프로젝트 개요 및 특징

- [입문 가이드](migration-guide.md) - 단계별 개발 가이드

### 🔍 호환성 및 평가

* [기술 원리](../guide/runtime-structure.md) - 기술 아키텍처 개요
* [호환성 평가](../guide/precheck.md) - 게임 적합성 검사
* [권장 Unity 버전](../guide/recommend-engine.md) - 버전별 지원 현황

### ⚡ 성능 최적화

* [성능 최적화 개요](../optimization/perf-optimization.md) - 최적화 전략
* [시작 속도 향상](../optimization/start/startup-speed.md) - 로딩 최적화
* [메모리 최적화](../optimization/runtime/memory.md) - 메모리 관리
* [렌더링 최적화](../optimization/runtime/performance.md) - 그래픽 성능

### 🛠 개발 도구

* [디버깅 가이드](../debug/debug-exception.md) - 오류 해결
* [프로파일링](../optimization/runtime/profile.md) - 성능 분석

---

## 지원 및 도움말

커뮤니티: [앱인토스 개발자 포럼](https://techchat-apps-in-toss.toss.im/)
API 문서: [앱인토스 개발자센터](../../.md)
