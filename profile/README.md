<div align="center">
  <img src="https://raw.githubusercontent.com/Qmento/.github/main/logo.png" width="78" alt="Qmento 로고">
  <h1>Qmento</h1>
  <h3>제안 발표의 마지막 관문, 질의응답까지 연습하세요.</h3>
  <p>내 제안서를 읽은 AI 심사위원 5명과 함께하는 실시간 모의 심사</p>
  <p>🏆 <strong>SKALA 4기 최종 프로젝트 우수상</strong></p>
  <p><strong>SKALA 4기 · 판교캠퍼스 9반 · Team Qrew</strong><br>2026.11.02 – 2026.12.11　|　6주</p>
  <p><a href="#intro">서비스 소개</a> · <a href="#stack">기술 스택</a> · <a href="#features">주요 기능</a> · <a href="#architecture">아키텍처</a> · <a href="#demo">서비스 화면</a> · <a href="#team">팀원</a> · <a href="#docs">기술 문서</a></p>
</div>

[![실전 모드에서 산업 심사위원이 협력사에 관한 꼬리질문을 하는 장면](https://raw.githubusercontent.com/Qmento/.github/main/intro.jpg)](#demo)

<a name="intro"></a>
## ✨ 서비스 소개

> **발표자**　“협력사에 1년에 한 번 설문을 보내 받고 있습니다.”  
> **심사위원**　“제출을 거부하는 협력사가 나오면, 감축 목표는 어떻게 지키실 겁니까?”

예상 질문에 대한 답은 미리 준비할 수 있습니다. 그 답을 들은 심사위원이 어디를 파고들지는 예측하기 어렵습니다.

**Qmento**는 공공 입찰 제안 발표를 준비하는 팀을 위한 AI 질의응답 시뮬레이터입니다. 제안서와 예상 Q&A를 등록하고 마이크로 답하면, 심사위원이 방금 한 말에서 빠진 근거를 묻습니다. 연습이 끝나면 가장 아쉬웠던 순간으로 돌아가 같은 질문에 다시 답할 수 있습니다.

<a name="stack"></a>
## 🛠️ 기술 스택

| 영역 | 사용 기술 |
| :--- | :--- |
| Frontend | <img src="https://raw.githubusercontent.com/Qmento/.github/main/frontend.png" width="500" alt="Nuxt 4, Vue 3, TypeScript"> |
| Backend | <img src="https://raw.githubusercontent.com/Qmento/.github/main/backend.png" width="500" alt="Spring Boot, Java 21, PostgreSQL, pgvector, Redis"> |
| AI · Voice | <img src="https://raw.githubusercontent.com/Qmento/.github/main/ai.png" width="500" alt="FastAPI, LangGraph, Whisper, Supertonic 3"> |
| Infra | <img src="https://raw.githubusercontent.com/Qmento/.github/main/infra.png" width="500" alt="Docker, Amazon EKS, Kustomize, GitHub Actions"> |

<a name="features"></a>
## 💡 주요 기능

| 기능 | 사용 방법 |
| --- | --- |
| **제안서 기반 질문 생성** | PDF·PPTX와 예상 Q&A를 등록하면 기술·사업·산업·도메인 위원이 각자의 관점에서 질문을 준비합니다. |
| **연습 모드** | 원하는 질문을 고르고, 답변이 막히면 제안서의 관련 페이지와 빠뜨린 내용을 힌트로 확인합니다. |
| **실전 모드** | 위원이 말을 끊고 논점을 되짚는 돌발질문과, 답변의 근거를 파고드는 꼬리질문에 대응합니다. |
| **분석 리포트** | 정확성·논리성·설득력·대응 태도에 걸친 13개 항목의 평가를 확인하고 PDF로 저장합니다. |
| **타임머신** | 다시 답하고 싶은 질문을 선택합니다. 이전 기록을 보존한 채 회차별 변화를 비교할 수 있습니다. |

<a name="architecture"></a>
## 🏗️ 시스템 아키텍처

![제안서 관리 API, 실시간 세션 서버, AI 워커 및 음성 처리 구조](https://github.com/user-attachments/assets/fac08f73-0f7d-4f49-9527-d9909c15796a)


제안서와 리포트는 REST API로 조회하고, 실시간 음성과 세션 이벤트는 WebSocket으로 주고받습니다. 질문을 주고받는 동안 다른 회차의 채점이 겹쳐도 영향을 줄이도록 실시간 판단과 사후 채점 워커를 분리했습니다.

<details>
<summary><strong>AI 심사위원 5명은 어떻게 질문을 고를까요?</strong></summary>

![LangGraph 위원별 병렬 심사와 질문 후보 수집 및 검증 과정](https://raw.githubusercontent.com/Qmento/.github/main/panel.png)

세션 서버는 문장이 확정될 때마다 위원별 메모와 대화 기록을 전달합니다. 위원은 필요할 때 제안서를 검색하고, **발표자의 말을 인용할 때는 코드가 원문과 숫자를 대조**합니다. 확인이 어려우면 요약이나 주제만 언급합니다.

</details>

<details>
<summary><strong>돌발질문과 꼬리질문은 언제 달라질까요?</strong></summary>

![답변 중 개입과 답변 종료 후 추가 질문 또는 다음 본질문으로 분기하는 과정](https://raw.githubusercontent.com/Qmento/.github/main/decision.png)

제안서와 다른 수치가 나오면 끝까지 듣고 그 차이를 꼬리질문 후보로 남깁니다. 답변 종료 시 기본 설정에서는 **첫 후보가 품질 기준을 통과한 뒤 0.3초만 더 기다려** 남은 위원의 응답을 수집합니다. 이후 규칙 기반 후보와 준비한 질문까지 비교합니다.

</details>

<details>
<summary><strong>답변 한 문장이 어떻게 점수에 반영될까요?</strong></summary>

![답변에서 주장을 추출하고 제안서 근거를 검색해 4개 영역 13개 항목으로 채점하는 과정](https://raw.githubusercontent.com/Qmento/.github/main/scoring.png)

본질문과 그에 딸린 꼬리질문을 한 묶음으로 평가합니다. 첫 답변에서 빠뜨린 내용을 뒤에서 보완했는지 확인하고, 앞선 답변과 모순되는 주장도 살핍니다.

</details>

<a name="demo"></a>
## 🖥️ 서비스 화면

최종 발표에서 예시 데이터로 시연한 화면입니다. 각 장면을 클릭하면 크게 볼 수 있습니다.

| 01　심사위원 구성 | 02　연습 모드 |
| :--- | :--- |
| [![제안서별 추천 심사위원과 성향](https://raw.githubusercontent.com/Qmento/.github/main/judges.gif)](https://github.com/Qmento/.github/blob/main/judges.gif) | [![답변에서 놓친 내용과 근거 페이지를 안내하는 힌트](https://raw.githubusercontent.com/Qmento/.github/main/practice.gif)](https://github.com/Qmento/.github/blob/main/practice.gif) |
| 위원별 전문 분야와 질문 성향을 확인합니다. | 답변이 막히면 힌트를 보고 근거를 보완합니다. |

| 03　실전 모드 | 04　결과 리포트 |
| :--- | :--- |
| [![실전 모드의 꼬리질문과 끼어들기](https://raw.githubusercontent.com/Qmento/.github/main/live.gif)](https://github.com/Qmento/.github/blob/main/live.gif) | [![결과에서 다시 답할 질문을 선택하는 장면](https://raw.githubusercontent.com/Qmento/.github/main/review.gif)](https://github.com/Qmento/.github/blob/main/review.gif) |
| 답변 내용에 따라 위원이 추가로 묻거나 중간에 개입합니다. | 회차를 돌아보고 다시 도전할 질문을 고릅니다. |

<details>
<summary><strong>05　타임머신으로 다시 답하고 회차 비교하기</strong></summary>

![타임머신에서 이전 기록과 재도전 결과를 비교하는 화면](https://raw.githubusercontent.com/Qmento/.github/main/timemachine.jpg)

</details>

<a name="team"></a>
## 👥 개발 팀 소개

**Team Qrew**　|　SKALA 4기 판교캠퍼스 9반

| [<img src="https://github.com/jisooookimm.png?size=160" width="84" alt="김지수">](https://github.com/jisooookimm) | [<img src="https://github.com/DevDAN09.png?size=160" width="84" alt="윤영민">](https://github.com/DevDAN09) | [<img src="https://github.com/vordabred-k.png?size=160" width="84" alt="강건호">](https://github.com/vordabred-k) | [<img src="https://github.com/skfl0282.png?size=160" width="84" alt="장나리">](https://github.com/skfl0282) | [<img src="https://github.com/codemillss.png?size=160" width="84" alt="전진만">](https://github.com/codemillss) | [<img src="https://github.com/jinuklee777.png?size=160" width="84" alt="이진욱">](https://github.com/jinuklee777) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| [김지수](https://github.com/jisooookimm) | [윤영민](https://github.com/DevDAN09) | [강건호](https://github.com/vordabred-k) | [장나리](https://github.com/skfl0282) | [전진만](https://github.com/codemillss) | [이진욱](https://github.com/jinuklee777) |
| PM · FE | BE · PM | FE · BE | AI · Infra | Data · Infra | Infra · DevOps |

<a name="docs"></a>
## 📚 기술 문서

| 문서 | 내용 |
| --- | --- |
| [AI 평가 결과](https://github.com/Qmento/.github/blob/main/EVALUATION.md) | 두 제안서에서 꼬리질문의 적절성과 채점 일관성을 검증한 방법 |
| [인프라 개발 기록](https://github.com/Qmento/.github/blob/main/ENGINEERING.md) | 서버를 두 대로 늘렸을 때 음성 재생이 끊긴 원인과 해결 과정 |
