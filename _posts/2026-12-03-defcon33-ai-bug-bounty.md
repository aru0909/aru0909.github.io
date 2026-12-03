---
title: "[DEF CON 33] AI 시스템은 어떻게 해킹되는가? — AI Security와 Bug Bounty의 변화"
date: 2026-12-03 22:50:00 +0900
categories: [paper]
tags: [DEFCON, AI Security, Bug Bounty, LLM, Prompt Injection, 나이츠프론티어]
image: /assets/img/defcon33-ai-bug-bounty/02-ai-system.png
---

> HSPACE Knights Frontier Mission #21 — 해외 컨퍼런스 영상 리뷰
>
> 이 글은 발표의 공개 소개와 행사 프로그램을 바탕으로 작성한 리뷰 초안이며, 세부 기술 설명은 OWASP 등 별도의 자료를 참고해 확장하였다. 영상의 구체적인 발언이나 시연은 전체 시청 후 확인할 예정이다.

## 0. Introduction

최근 GPT-2의 내부 동작 원리와 AI 에이전트 구조를 공부하면서 AI를 이용해 취약점을 탐색하는 것뿐 아니라, AI 시스템 자체를 안전하게 설계하는 것에도 관심이 생겼다. 특히 AI가 외부 문서를 읽고 여러 도구를 실행하는 구조라면, 모델이 내리는 판단 하나가 실제 시스템의 상태를 바꿀 수 있다는 점이 궁금했다.

이번 Frontier 미션에서는 기존 웹 보안과 AI 보안이 어떻게 연결되는지 알아보기 위해 DEF CON 33의 발표를 선정했다. 단순히 공격 기법을 나열하기보다는 취약점이 발생하는 구조와 이를 평가하고 방어하는 방법을 함께 정리하고자 한다.

## 1. 해외 보안 컨퍼런스 조사

DEF CON은 해커와 보안 연구자들이 취약점 연구, 실습, CTF 등을 공유하는 대표적인 보안 컨퍼런스이다. 다양한 분야별 Village에서는 특정 기술에 대한 발표와 실습도 진행된다. Black Hat은 기술 브리핑과 전문 교육을 중심으로 실무적인 보안 연구를 공유하는 행사이다. USENIX Security, NDSS, IEEE S&P, ACM CCS 등은 학술 논문을 중심으로 연구 성과를 발표한다.

| 컨퍼런스 | 특징 |
| --- | --- |
| DEF CON | 해커 커뮤니티, 실전 연구 및 CTF |
| Black Hat | 기술 브리핑, 보안 연구 및 전문 교육 |
| USENIX Security / NDSS | 시스템·네트워크 보안 학술 연구 |
| IEEE S&P / ACM CCS | 보안과 개인정보보호 관련 학술 연구 |

## 2. 선정한 발표

- 제목: How Hackers Are Breaking Modern AI Systems & How Bug Bounty Programs Can Keep Up
- 행사: DEF CON 33, Bug Bounty Village (2025년 8월)
- 발표자: Dane Sherrets, Shlomie Liberow
- [영상 원본](https://www.youtube.com/watch?v=LDNvqiUnF5I)
- [공식 행사 일정](https://bugbountyvillage.beehiiv.com/p/bug-bounty-village-at-def-con-33-schedule-of-events)

공개 영상 소개에서 확인할 수 있는 핵심 주제는 실제 AI 시스템에서 발생하는 보안 문제와 이를 다루는 버그바운티 프로그램의 변화이다. 아래에서는 이 주제를 이해하기 위해 관련 보안 개념을 별도로 확장하여 정리한다. 아래 그림은 발표 슬라이드가 아니라 이해를 돕기 위해 재구성한 도식이다.

## 3. AI Security와 AI Safety

[![AI Security와 AI Safety](/assets/img/defcon33-ai-bug-bounty/01-security-safety.png)](/assets/img/defcon33-ai-bug-bounty/01-security-safety.png)

*그림 1. AI Security와 AI Safety (이해를 돕기 위해 재구성한 도식)*

AI Security는 비인가 접근이나 공격으로부터 AI 시스템의 데이터, 권한, 동작을 보호하는 데 초점을 맞춘다. AI Safety는 시스템의 동작으로 인해 사용자나 사회에 피해가 발생하지 않도록 하는 문제를 다룬다. 둘은 서로 겹칠 수 있다. 예를 들어 외부 공격으로 AI의 판단이 조작되어 사용자에게 피해가 발생한다면 두 영역 모두 고려해야 한다.

기존 정보보안의 CIA Triad도 AI 시스템에 적용된다. 기밀성은 개인정보나 토큰이 노출되지 않도록 하는 것, 무결성은 데이터나 작업 결과가 허가 없이 변경되지 않도록 하는 것, 가용성은 정상 사용자가 서비스를 계속 사용할 수 있도록 하는 것이다.

## 4. 모델과 시스템은 다르다

[![AI 시스템 구조](/assets/img/defcon33-ai-bug-bounty/02-ai-system.png)](/assets/img/defcon33-ai-bug-bounty/02-ai-system.png)

*그림 2. AI 시스템 구조 (이해를 돕기 위해 재구성한 도식)*

LLM은 입력을 바탕으로 출력을 생성하는 모델이다. 반면 실제 AI 애플리케이션은 인증 서버, 데이터베이스, 검색 시스템, 외부 API, 에이전트 실행기 등 여러 요소를 연결한다. RAG는 외부 자료를 검색해 모델의 문맥에 넣는 구조이고, Tool Calling은 모델의 판단에 따라 외부 기능을 호출할 수 있도록 구성하는 방식이다.

예를 들어 개인 일정 관리 에이전트가 이메일과 캘린더에 접근한다면, 공격 표면은 모델의 답변뿐 아니라 이메일 검색 권한, 캘린더 수정 권한, 외부 문서의 신뢰성까지 확장된다. 따라서 모델이 안전하다는 사실만으로 전체 서비스가 안전하다고 판단할 수 없다. 기존 웹 보안의 인증과 인가, 데이터 검증도 여전히 중요하다.

## 5. 주요 보안 위험 분석

### 5.1 Prompt Injection

[![간접 프롬프트 인젝션과 방어](/assets/img/defcon33-ai-bug-bounty/03-prompt-injection.png)](/assets/img/defcon33-ai-bug-bounty/03-prompt-injection.png)

*그림 3. 간접 프롬프트 인젝션과 방어 (이해를 돕기 위해 재구성한 도식)*

Prompt Injection은 모델이 처리하는 입력이 원래 의도한 작업이나 정책을 벗어나도록 영향을 주는 문제이다. 사용자가 직접 입력을 제공하는 경우와 달리, 간접 프롬프트 인젝션은 AI가 읽는 웹페이지나 이메일, 문서 같은 외부 데이터에서 발생할 수 있다.

가령 문서 요약을 요청했는데 문서에 포함된 지시를 에이전트가 실제 작업 명령으로 해석한다면 신뢰 경계가 무너진다. 특히 외부 도구 호출이 가능할 때는 단순히 답변이 달라지는 수준을 넘어 시스템 상태가 변경될 수 있다. 이를 줄이기 위해 모델의 판단과 실제 실행 권한을 분리하고, 실행기는 사용자 권한과 작업 목적을 독립적으로 확인해야 한다.

### 5.2 Sensitive Information Disclosure와 Credential Leakage

[![Credential 유출과 방어](/assets/img/defcon33-ai-bug-bounty/04-secrets.png)](/assets/img/defcon33-ai-bug-bounty/04-secrets.png)

*그림 4. Credential 유출과 방어 (이해를 돕기 위해 재구성한 도식)*

AI 서비스는 다양한 외부 API를 사용하기 때문에 API Key, 토큰, 개인정보 등 민감한 데이터에 접근할 수 있다. 이런 값이 프롬프트나 검색 문서, 로그에 포함되면 의도하지 않은 출력이나 기록을 통해 노출될 수 있다.

Secret Scanning 프로젝트 ASRA를 진행하면서 소스코드에 포함된 비밀값 탐지에 관심을 가졌는데, AI 환경에서는 검사 범위를 프롬프트 템플릿, 에이전트 설정, 로그 등으로 확장하는 것도 의미가 있을 것 같다. 다만 단순히 비밀값을 탐지하는 것만으로는 부족하다. 실제 비밀값은 서버의 안전한 저장소에 두고 모델에는 필요한 결과만 전달하며, 유출이 의심되면 토큰을 폐기하거나 교체해야 한다.

### 5.3 Excessive Agency

에이전트가 작업을 수행하기 위해 필요한 범위보다 많은 기능이나 권한을 가지고 있다면 모델의 잘못된 판단이 실제 피해로 이어질 수 있다. 예를 들어 일정 조회 기능만 필요한 에이전트에 일정 삭제 권한까지 부여하는 것은 불필요한 위험을 만든다.

최소 권한 원칙을 적용하고 읽기와 쓰기 권한을 구분해야 한다. 중요한 변경이나 외부 전송은 별도의 승인 절차를 두는 것이 좋다. 승인 화면에는 실제 실행 대상과 변경 내용을 보여주어야 한다.

### 5.4 기존 웹 취약점과의 연결

AI 서비스에도 Broken Access Control, 입력 검증 부족, 민감정보 노출 등 기존 취약점이 발생할 수 있다. 예를 들어 RAG 검색 결과에 다른 사용자의 문서가 포함된다면 모델의 답변 필터링만으로 해결할 수 없다. 검색 서버가 사용자별 접근 권한을 확인해야 한다.

이러한 위험은 OWASP LLM Top 10의 Prompt Injection, Sensitive Information Disclosure, Excessive Agency 등과 연결된다. 이 글에서는 발표 당시와의 비교를 위해 2025년판 분류를 참고하였다.

## 6. AI Bug Bounty는 어떻게 달라져야 할까?

[![AI 버그바운티 평가 흐름](/assets/img/defcon33-ai-bug-bounty/05-bounty.png)](/assets/img/defcon33-ai-bug-bounty/05-bounty.png)

*그림 5. AI 버그바운티 평가 흐름 (이해를 돕기 위해 재구성한 도식)*

버그바운티는 허용된 범위 내에서 연구자가 취약점을 찾아 보고하고, 프로그램의 기준에 따라 보상을 받을 수 있는 제도이다. AI 시스템에서는 같은 요청에도 결과가 달라질 수 있으므로 발견한 현상을 재현하고 실제 영향을 설명하는 과정이 중요하다.

| 평가 요소 | 확인할 내용 |
| --- | --- |
| Scope | 테스트가 허용된 시스템과 계정인지 |
| Reproducibility | 모델 버전, 설정, 입력, 반복 시도 결과 |
| Impact | 실제 비인가 데이터 접근이나 상태 변경이 가능한지 |
| Evidence | 민감정보를 보호한 요청·응답과 실험 기록 |
| Remediation | 근본 원인 수정 및 회귀 테스트 방법 |

가령 모델이 내부 프롬프트와 유사한 문자열을 출력했다는 사실만으로 심각한 정보 유출이라고 단정할 수는 없다. 실제 기밀 정보가 노출되었는지, 권한 경계를 넘었는지, 프로그램이 해당 유형을 허용하는지를 구분해야 한다. 반대로 재현율이 낮아도 실제 영향이 크다면 그 위험을 무시해서는 안 된다.

AI를 이용한 자동 테스트는 반복 실험과 기록 정리에 도움이 될 수 있다. 하지만 자동화가 허용 범위를 넓혀 주는 것은 아니다. 테스트는 명시적으로 허가된 환경에서 수행해야 하며, 실제 사용자 정보에 접근하지 않도록 가상의 데이터나 테스트 계정을 우선 사용해야 한다.

## 7. 개인 프로젝트와 연결하기

이번 주제를 공부하면서 앞으로 개발하고 싶은 AI 기반 버그바운티 에이전트에는 공격 탐색 능력만큼 실행 통제가 중요하다고 생각했다. 에이전트가 읽는 웹페이지 역시 신뢰할 수 없는 데이터이며, 페이지에 포함된 텍스트가 에이전트의 행동을 변경할 수 있기 때문이다.

내가 개발한다면 먼저 격리된 실습 환경에서 시작하고, 허용된 대상과 도구를 명시적으로 제한하고 싶다. 에이전트의 요청과 응답을 기록하되 민감한 값은 마스킹하고, 결과를 자동으로 확정하지 않고 사람이 검토할 수 있도록 구성할 것이다.

ASRA의 비밀값 탐지 경험은 이러한 실행 기록과 설정 파일을 검사하는 방향으로도 활용할 수 있을 것 같다. 또한 AI 허니팟을 연구할 때에는 실험용 에이전트가 외부 데이터와 정상 작업 지시를 어떻게 구분하는지를 안전한 환경에서 관찰하는 방향으로 연결해 볼 수 있다.

## 8. 회고

이번 자료 조사에서 가장 중요하게 생각한 부분은 AI 보안이 기존 정보보안을 대체하는 분야가 아니라 그 위에 새로운 신뢰 경계가 추가되는 분야라는 점이다. 모델 자체의 동작을 이해하는 것도 중요하지만, 모델의 출력이 실제 권한과 연결되는 구조를 이해해야 AI 시스템의 위험을 제대로 평가할 수 있다.

앞으로는 단순히 AI가 취약점을 발견할 수 있는지를 넘어, 그 발견을 어떻게 검증하고 에이전트 자체의 안전성을 어떻게 확보할 수 있는지 공부하고 싶다. 특히 동일한 환경에서 반복 테스트를 수행하고 실패 사례까지 기록하는 방법을 익혀 실제 보안 연구와 연결해 보고자 한다.

## References

1. [발표 원본 — Bug Bounty Village, DEF CON 33](https://www.youtube.com/watch?v=LDNvqiUnF5I)
2. [Bug Bounty Village at DEF CON 33 Schedule of Events](https://bugbountyvillage.beehiiv.com/p/bug-bounty-village-at-def-con-33-schedule-of-events)
3. [OWASP GenAI Security Project — LLM Top 10 (2025)](https://genai.owasp.org/llm-top-10/?cat=253)
4. [HackerOne — AI Bug Bounty](https://docs.hackerone.com/en/articles/12570435-ai-bug-bounty)
5. [DEF CON 공식 채널](https://www.youtube.com/@DEFCONConference)
6. [Black Hat 공식 채널](https://www.youtube.com/@BlackHatOfficialYT)
