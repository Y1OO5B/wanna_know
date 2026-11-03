<div align="center">

# 🏭 Wanna Know — 현장 컨베이어 문제 해결 챗봇

<p>
<img src="https://raw.githubusercontent.com/WannaKnowHD/.github/main/profile/assets/logo.png" alt="기술사양서가 알고싶다" width="320">
</p>

**매뉴얼 PDF를 근거로, 컨베이어 장애 조치를 출처 쪽수와 함께 안내하는 RAG 챗봇**

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-6.x-F97316?logo=gradio&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT%20%2B%20Embeddings-412991?logo=openai&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector%20DB-FF6F61)
![MySQL](https://img.shields.io/badge/MySQL-Aiven-4479A1?logo=mysql&logoColor=white)
![pytest](https://img.shields.io/badge/tested%20with-pytest-0A9EDC?logo=pytest&logoColor=white)

</div>

> [!NOTE]
> 6인 팀 프로젝트 [WannaKnowHD/wanna_know](https://github.com/WannaKnowHD/wanna_know)를 포크한 개인 저장소입니다. 저는 **⑤ 검색·대시보드** 파트를 맡아 하이브리드 검색(RRF·리랭커·설비 필터), 요청 로그, 관리자 대시보드(틀·운영 현황·답변 품질)를 구현했습니다. 담당과 일정은 팀 WBS 기준입니다.

<!-- TODO: 시연 화면 캡처(01 채팅 사이드바 · 05 운영 현황 · 06 답변 품질)를 assets/ 에 넣고 여기에 연결 -->

## 목차

<div align="center">

[프로젝트 개요](#프로젝트-개요) · [주요 기능](#주요-기능) · [동작 구조](#동작-구조) · [내가 맡은 일](#내가-맡은-일) · [구현 상세](#구현-상세) · [트러블슈팅](#트러블슈팅) · [평가 결과](#평가-결과) · [실행 방법](#실행-방법) · [팀 구성](#팀-구성)

</div>

## 프로젝트 개요

현장 작업자가 컨베이어 이상 증상을 묻거나 설비 사진을 올리면, 제조사 매뉴얼(Hytrol · Fenner Dunlop · PRECO)에서 원인과 조치를 찾아 **출처 쪽수와 함께** 답하는 챗봇입니다. 매뉴얼에 없는 내용은 지어내지 않고 "확인되지 않음"으로 답합니다.

| 항목 | 내용 |
| --- | --- |
| 기간 | 2026.10.22(목) ~ 11.02(월), 평일 8일 |
| 주요 일정 | 10/23 UI 가짜 응답 · 10/27 실제 연결 · 10/28 코드 마감 · 10/29 최종 평가 · 10/30 재현 확인 · 11/02 발표 |
| 팀 | 6명 ([팀 구성](#팀-구성)) |
| 내 역할 | **⑤ 검색·대시보드** — 응답 스키마 · 요청 로그 · RRF · 리랭커 · 설비 필터 · 대시보드 틀 / 화면 01 채팅 시작 · 05 운영 현황 · 06 답변 품질 |
| 내 작업 | WBS 담당 작업 11개 모두 완료, 원본 저장소에 PR 12건 병합 |
| 팀 결과 | 평가셋 100문항, v3 기준 13개 지표 중 7개 목표 달성 ([평가 결과](#평가-결과)) |

## 주요 기능

| 기능 | 설명 | 내 담당 |
| --- | --- | --- |
| 📖 **매뉴얼 근거 답변** | 증상을 말하면 원인·조치를 알려 주고, 답변마다 출처 문서와 쪽수를 붙입니다. | 응답 JSON 스키마 |
| 🔎 **하이브리드 검색** | BM25와 벡터 검색을 합치고 리랭커로 다시 순위를 매겨 상위 5개를 근거로 씁니다. | 검색 · RRF 결합 · 리랭커 · 설비 필터 |
| 🛡️ **근거 검증** | LLM 답을 화면에 내보내기 전에 원인 ID·조치 개수·인용문이 검색된 자료와 맞는지 코드로 다시 확인합니다. | |
| ⚠️ **안전 문구 자동 첨부** | 정비·조정 답변에는 `data/safety_rules.json`의 문구를 반드시 붙입니다. LLM이 만든 문구는 쓰지 않습니다. | |
| 🙅 **모르면 모른다고 답변** | 매뉴얼에 없는 질문은 지어내지 않고 "확인되지 않음"으로 처리합니다. | 검색 점수 판정 · 기준값 분석 |
| 📷 **사진 입력** | 설비 명판으로 모델을 인식하고, 벨트 손상 사진은 손상 유형을 분류해 KB와 연결합니다. | |
| 🧑‍💼 **로그인·대화 기록** | 사원번호 로그인, 사용자별 설비 필터·대화 기록(MySQL)을 지원합니다. | 채팅 사이드바 (설비 표시 · 예시 질문 · 대화 기록 · 초기화) |
| 📊 **관리자 대시보드** | 운영 현황, 답변 품질 검토, KB 현황(문서 추가), 시스템 상태 4개 탭을 제공합니다. | 요청 로그 · 대시보드 틀 · 운영 현황 · 답변 품질 |

## 동작 구조

```mermaid
flowchart TB
subgraph IN["입력 · 질문 이해 · 검색"]
direction LR
Q[질문 / 사진] --> V{사진?}
V -- 명판 --> M[모델 인식]
V -- 벨트 손상 --> D[손상 유형 분류]
V -- 텍스트 --> U
M --> U[질문 이해<br/>용어집·설비 필터]
D --> U
U --> R[하이브리드 검색<br/>BM25 + 벡터 → 리랭커]
end
subgraph OUT["판정 · 생성 · 검증 · 기록"]
direction LR
T{기준값 이상?} -- 예 --> G[답변 생성<br/>LLM] --> C[근거 검증<br/>원인·조치·인용문] --> S[안전 문구<br/>첨부] --> A[답변 +<br/>출처 쪽수]
T -- 아니오 --> N[확인되지 않음<br/>안내]
A --> L[(MySQL<br/>로그)]
N --> L
L --> DASH[관리자 대시보드<br/>운영 현황 · 답변 품질]
end
IN --> OUT
classDef mine fill:#FFF4E6,stroke:#F97316,stroke-width:3px,color:#1F2328
class R,T,L,DASH mine
```

주황색 노드가 제가 구현한 단계입니다 (하이브리드 검색 · 기준값 판정 · 요청 로그 · 관리자 대시보드).

| 구분 | 사용 기술 |
| --- | --- |
| 화면 | Gradio 6 (로그인 · 채팅 · 관리자 대시보드) |
| 생성·사진 인식·임베딩 | OpenAI API |
| 검색 | rank-bm25, ChromaDB, sentence-transformers(bge-reranker-v2-m3) |
| 문서 처리 | PyMuPDF, tiktoken |
| 저장소 | MySQL (Aiven) — 계정·세션·대화·로그·KB 공백·문서 목록 |

## 내가 맡은 일

WBS **⑤ 검색·대시보드**에 배정된 11개 작업을 모두 마쳤습니다. 일정은 WBS 계획 기준이고, PR은 원본 팀 저장소에 병합된 PR입니다.

| WBS | 작업 | 일정 | 결과물 · PR |
| --- | --- | --- | --- |
| 2.1.4 | 응답 JSON 스키마 (요약·원인·조치·출처·그림) | 10/22 | [`schemas.py`](chatbot/core/schemas.py) · [#38] |
| 3.1.3 | 요청 로그 → `chat_logs` 저장, 평가 로그는 `source=eval`로 구분 | 10/23 ~ 10/26 | [`logger.py`](chatbot/core/logger.py) · [#62] |
| 3.4.3 | BM25 · 벡터 검색 → RRF(k=60) 결합 | 10/26 | [`retriever.py`](chatbot/rag/retriever.py) · [#67] |
| 3.4.4 | 리랭커 (bge-reranker-v2-m3) · 리랭킹 전후 비교 | 10/26 ~ 10/27 | [#67] · [#112] · [#132] |
| 3.4.5 | 설비 필터 · "확인되지 않음" 기준값 (개발셋으로 결정) | 10/27 | [#67] · [#112] |
| 3.7.3 | [01 채팅 시작] 사이드바: 설비 표시 · 예시 질문 · 대화 기록 · 대화 초기화 | 10/26 ~ 10/27 | [#102] · [#127] · [#140] |
| 3.8.2 | 관리자 대시보드 틀 (4개 탭 · 기간 선택 · 뒤로가기) | 10/27 | [#103] · [#126] |
| 3.8.3 | [05 운영 현황] 일별 질문 수 · 입력 유형 비율 · 설비별 질문 수 · 증상 Top 10 | 10/27 ~ 10/28 | [#103] · [#126] · [#140] |
| 3.8.4 | [06 답변 품질] 못 찾은 비율 · 안전 문구 포함률 · 못 찾은 질문 목록 · 검토 상태 저장 | 10/28 | [#103] · [#126] · [#140] |
| 4.2.6 | 예외 점검: DB 접속 끊김 · OpenAI 타임아웃 → 오류 안내 · 로그 기록 | 10/27 ~ 10/28 | 예외 결과표 |
| 5.1.4 | 다른 팀원 PC에서 재현 확인 | 10/30 | 재현 체크리스트 |

- **화면 다듬기**: Figma 시안 기준으로 채팅 · 로그인 · 관리자 화면 정리 — [#150] · [#163]
- **공통 작업** (팀 전원): 기획서 · WBS · 서비스 기능 정의서 · 플로우 차트 · 화면 설계 · 메소드 명세서 · 폴더 구조 · 문구 통일 · README · 시연 영상 · 발표 자료 · KPT 회고

```mermaid
gantt
    title 담당 작업 일정 (WBS 기준, 주말 제외)
    dateFormat YYYY-MM-DD
    axisFormat %m/%d
    excludes weekends
    section 설계
    응답 JSON 스키마 :done, 2026-10-22, 1d
    section 검색 · 로그
    요청 로그 저장 :done, 2026-10-23, 2d
    BM25 · 벡터 → RRF :done, 2026-10-26, 1d
    리랭커 :done, 2026-10-26, 2d
    설비 필터 · 기준값 :done, 2026-10-27, 1d
    section 화면 · 대시보드
    01 채팅 사이드바 :done, 2026-10-26, 2d
    대시보드 틀 :done, 2026-10-27, 1d
    05 운영 현황 :done, 2026-10-27, 2d
    06 답변 품질 :done, 2026-10-28, 1d
    section 점검 · 시연
    DB · API 예외 점검 :done, 2026-10-27, 2d
    다른 PC 재현 확인 :done, 2026-10-30, 1d
    section 팀 체크포인트
    실제 연결 :milestone, 2026-10-27, 0d
    코드 마감 :milestone, 2026-10-28, 0d
    최종 평가 :milestone, 2026-10-29, 0d
```

## 구현 상세

### 1. 하이브리드 검색 — [`chatbot/rag/retriever.py`](chatbot/rag/retriever.py)

```text
검색어마다 BM25 후보 20개 + 벡터(Chroma) 후보 20개
  → RRF(k=60)로 결합
  → bge-reranker-v2-m3로 후보 20개 재정렬 (점수 0~1)
  → 상위 5개를 답변 근거로 전달
```

- **설비 필터**: 선택한 설비 문서와 모든 모델 공용(`all_models`) 문서만 검색합니다. 결과가 기준값에 못 미치면 필터를 풀고 다시 찾되, **다시 찾은 결과가 기준값을 넘을 때만** "다른 설비 매뉴얼 기준"으로 표시합니다(`filter_released`). 못 찾은 답에 다른 설비 표시가 붙지 않게 하기 위해서입니다.
- **"확인되지 않음" 판정**: 1위 리랭커 점수가 `NOT_FOUND_THRESHOLD` 미만이면 답변을 만들지 않고 "확인되지 않음"으로 보냅니다(`is_not_found`).
- **테스트**: 가짜 임베딩 · 리랭커와 메모리 Chroma로, 색인과 API 키 없이 도는 단위 테스트를 함께 작성했습니다(`tests/retriever_test.py`).

### 2. 리랭킹 효과 · 기준값 분석 — [`eval/search_report.py`](eval/search_report.py) · [`eval/try_search.py`](eval/try_search.py)

개발셋(텍스트 17문항)으로 검색 단계만 돌려 리랭킹 전후 성능과 기준값 후보별 모름 처리율 · 과잉 거절률을 계산했습니다. 같은 스크립트를 Windows(내 PC)와 Mac(팀원 PC)에서 실행해 비교했습니다. ([#112])

| 리랭킹 전 → 후 (답이 있는 15문항) | Windows | Mac |
| --- | :---: | :---: |
| 검색 1위 정답률 | 73% → 73% | 60% → **73%** |
| Recall@5 | 80% → 80% | 73% → **80%** |

- 리랭킹 후 두 PC 결과가 같아졌습니다. LLM이 만드는 검색어가 실행마다 달라도(17문항 중 같은 검색어는 3문항) 리랭커가 순위 흔들림을 흡수했습니다.
- 목표(모름 처리율 ≥ 80%, 과잉 거절률 ≤ 10%)를 두 실행 모두 지키는 기준값 범위는 **0.29 ~ 0.68**이었고, 당시 값 0.55도 목표를 지켰습니다(모름 처리 100% · 과잉 거절 7%).
- `python eval/try_search.py "질문"`으로 질문 하나의 BM25 · 벡터 · RRF · 리랭킹 단계별 상위 5개를 확인할 수 있습니다.

### 3. 요청 로그 · 응답 스키마 — [`chatbot/core/logger.py`](chatbot/core/logger.py) · [`chatbot/core/schemas.py`](chatbot/core/schemas.py)

- 설계 단계에서 응답 JSON 스키마(`AnswerResponse` · `LLMAnswer`)를 먼저 정해 화면 · 로그 · 대화 기록 · 채점이 같은 응답 형식을 쓰게 했습니다. 모든 응답 모델은 `extra="forbid"`로, 정의에 없는 필드가 오면 버리지 않고 오류로 알립니다.
- `RequestLogger.build_record` → `log_request`: 응답 1건을 `chat_logs` 1행으로 저장하고, 저장에 실패하면 오류를 로그로 남기고 `None`을 돌려줍니다.
- 평가 실행 로그는 `source='eval'`로 구분해 대시보드 통계에서 뺍니다.
- 범위 밖 질문(잡담 · 가격 등)은 "못 찾음"으로 세지 않습니다. 못 찾은 비율이 부풀고 KB 보완 목록에 잡담이 섞이는 것을 막기 위해서입니다.
- sqlite 메모리 DB로 `schema.sql`과 열 이름이 같은지까지 검사하는 테스트를 작성했습니다(`tests/logger_test.py`).

### 4. 관리자 대시보드 · 채팅 사이드바 — [`chatbot/ui/dashboard.py`](chatbot/ui/dashboard.py) · [`chatbot/ui/admin/`](chatbot/ui/admin) · [`chatbot/ui/gradio_app.py`](chatbot/ui/gradio_app.py)

- **대시보드 틀** (`build_admin_tab`): 기간 선택(오늘 · 최근 7일 · 최근 30일), 관리자 전환 시 데이터 새로 불러오기
- **[05 운영 현황]** (`usage_stats`): 일별 질문 수 · 입력 유형 비율 · 설비별 질문 수 · 증상 Top 10
- **[06 답변 품질]** (`quality_stats` · `not_found_list` · `save_review`): 못 찾은 비율 · 안전 문구 포함률 · 못 찾은 질문 목록 · 검토 상태 저장(`kb_gaps`)
- 기간 안에 로그가 없거나 값이 비어도 오류 없이 빈 표를 보여 주고, 형식이 깨진 로그는 해당 집계에서만 빼서 화면 전체가 멈추지 않게 했습니다.
- **[01 채팅 시작]** 상단 설비 표시 · 예시 질문 · 지난 대화 다시 보기 · 대화 초기화(설비 필터만 비우고 로그인 정보는 유지). 예시 질문은 현재 KB로 답할 수 있는 것만 남겼습니다(KB에 없는 알람 코드, 검색 점수가 낮아 "확인되지 않음"이 나오는 질문은 제외).
- **테스트**: `tests/dashboard_test.py`, `tests/gradio_app_sidebar_test.py`

## 트러블슈팅

**1. 첫 질문만 30~45초 더 걸림** — [#132]

- 원인: 리랭커 모델을 첫 검색 때 불러옴 (내 PC 측정: 첫 검색 46.5초, 이후 약 10초)
- 해결: 앱 시작 때 `Retriever.warm_up()`으로 미리 불러오기. 검색 로직 · 후보 수 · 점수는 그대로라 정확도에는 영향이 없습니다.
- 판단: 앱 시작이 그만큼 늦어지는 대신 시연 중 첫 질문이 빨라지는 쪽을 택했습니다.

**2. 두 PC에서 고른 기준값이 0.33 · 0.51로 갈림** — [#112]

- 원인: 정답 문서가 색인에 없는 2문항의 점수가 검색어에 따라 0.21 ~ 0.75로 흔들림
- 해결: 한 번의 실행값 대신, 두 실행이 모두 목표를 지키는 공통 범위(0.29 ~ 0.68)로 판단했습니다. 해당 2문항을 빼면 두 값이 0.47 · 0.52로 모이는 것도 확인했습니다.

**3. 대시보드가 로그를 불러오지 못함** — [#103]

- 증상: `dev`에서 `no such column: l.tokens_in` 오류, `load_logs` 테스트 8개 실패
- 원인: 다른 PR에서 DB의 tokens 컬럼을 지웠는데 `load_logs`가 계속 조회
- 해결: 조회 컬럼 정리 → 실패하던 테스트 8개 통과

## 평가 결과

팀 평가셋 100문항(텍스트 + 사진) 기준 v0 ~ v3 결과입니다(2026-10-30). 목표값은 `v0 + (1 − v0) × 0.5`(개선 비율 50%)로 정했습니다. 안전·정밀도는 고정값, 과잉 거절률·응답 시간은 넘으면 안 되는 상한입니다. 제 담당과 직접 관련된 지표는 Top-1 KB 정확도 · Recall@5 · 모름 처리율 · 과잉 거절률입니다.

| 구분 | 지표 | 방향 | v0 | v1 | v2 | v3 |
| --- | --- | :---: | ---: | ---: | ---: | ---: |
| 검색 | Top-1 KB 정확도 | ↑ | 67.6% | 64.8% | 85.7% | 85.7% |
| 검색 | Recall@5 | ↑ | 87.8% | 87.8% | 93.9% | 93.9% |
| 답변 | 원인 재현율 | ↑ | 83.7% | 81.4% | 86.0% | 86.0% |
| 답변 | 원인 정밀도 | ↑ | 96.4% | 94.6% | 94.8% | 94.8% |
| 출처 | 출처 정확도 (문서·원본 쪽) | ↑ | 76.1% | 76.1% | 79.2% | 79.2% |
| 신뢰성 | 모름 처리율 | ↑ | 100% | 100% | 100% | 100% |
| 신뢰성 | 과잉 거절률 | ↓ | 19.7% | 16.9% | 14.5% | 14.5% |
| 안전 | 안전 문구 포함률 | ↑ | 100% | 100% | 100% | 100% |
| 멀티모달 | 그림 질문 정답률 (10문항) | ↑ | 30.0% | 20.0% | 80.0% | 80.0% |
| 사진 | 사진 입력 정답률 (10문항) | ↑ | 40.0% | 50.0% | 50.0% | 90.0% |
| 사진 | 명판 인식 정확도 (합성 명판 20장) | ↑ | - | 90.0% | 90.0% | 90.0% |
| 속도 | 응답 시간 p95 · 텍스트 | ↓ | 43.6초 | 36.0초 | 23.6초 | 23.6초 |
| 속도 | 응답 시간 p95 · 사진 | ↓ | 41.1초 | 34.2초 | 31.0초 | 31.0초 |

**v3 기준 13개 지표 중 7개 달성.** 남은 과제는 Recall@5 · 원인 재현율 · 출처 정확도 · 과잉 거절률 · 사진 응답 시간입니다.

| 버전 | 바꾼 것 (한 번에 하나) | 고친 오답 유형 |
| --- | --- | --- |
| v0 | 기준 버전: 하이브리드 검색 + 리랭커 + 근거 검증 + 모름 처리 + 설비 필터 + 용어집 + 사진 (10/29 커밋 `f52b7a4`, gpt-4.1) | - |
| v1 | 속도·답변 형식 안정화: 리랭커 미리 불러오기([#132]), 입력 256토큰, 번역 규칙·한국어 재요청, 예시 질문에 "컨베이어" 추가 | 느린 응답, 영어 원인이 한국어 검사에서 탈락, 질문 대상 불분명 |
| v2 | 모름 처리 기준값 `NOT_FOUND_THRESHOLD` 0.55 → 0.45 (개발셋 17문항으로만 조정) | 답이 있는데 "확인되지 않음"으로 답한 과잉 거절 |
| v3 | 손상 사진 처리 코드: 후보 KB 연결, 검색 질의 보강, 손상 사진 프롬프트 안내 (`pipeline.py`, `gradio_app.py`) | 손상 사진에 "확인되지 않음" (tc_086~089) |

지표 정의·채점 기준은 팀 평가 지표표를 따르며, 각 실행의 원본 결과는 `eval/results/`에 저장됩니다.

## 실행 방법

준비물: Python **3.11**, OpenAI API 키, MySQL(Aiven) 접속 정보와 CA 인증서(`certs/ca.pem`), 매뉴얼 PDF 3개

> `.env` 값 · 인증서 · 매뉴얼 PDF(저작권)는 저장소에 포함되어 있지 않아 직접 준비해야 합니다. 모두 커밋 금지입니다.

```bash
git clone https://github.com/Y1OO5B/wanna_know.git
cd wanna_know
python -m venv .venv
source .venv/bin/activate        # Windows (PowerShell): .venv\Scripts\Activate.ps1
pip install -r requirements.txt

cp .env.example .env             # 빈 값을 채우고 certs/ca.pem 넣기 (Windows: copy .env.example .env)
python chatbot/core/config.py    # 설정이 모두 채워졌는지 확인 ([OK])
python scripts/test_db.py        # DB 접속 확인 (읽기만 함)
python scripts/seed.py           # 테이블 + 계정 + 데모 로그 (여러 번 실행해도 안전)
python build_index.py            # data/raw/initial/의 매뉴얼 PDF로 KB·색인 생성 → chroma_db/ (OpenAI 임베딩 호출)
python app.py                    # 기본 주소 http://127.0.0.1:7860
```

처음에는 리랭커 모델을 불러오느라 시작이 조금 걸립니다. 색인이 없거나 키가 틀리면 로그인·관리자 화면은 열리지만 질문에는 "사용할 수 없음" 안내만 나옵니다. 터미널의 `[app]` 로그에서 원인을 확인하세요.

<details>
<summary><b>환경변수</b></summary>

`.env.example`을 복사해 `.env`로 저장합니다.

| 이름 | 용도 | 기본값·예시 |
| --- | --- | --- |
| `OPENAI_API_KEY` | OpenAI API 키 | 직접 입력 |
| `MODEL_TEXT` | 답변 생성 모델 | 직접 입력 |
| `MODEL_VISION` | 사진 인식 모델 | 직접 입력 |
| `EMBEDDING_MODEL` | 임베딩 모델 | `text-embedding-3-small` |
| `DB_HOST` · `DB_PORT` · `DB_USER` · `DB_PASSWORD` | MySQL 접속 정보 | 직접 입력 |
| `DB_NAME` | 붙을 데이터베이스 이름 (코드에는 DB 이름이 없음) | 연습용 `test` → 실제 DB 이름 |
| `DB_SSL_CA` | CA 인증서 경로 | `certs/ca.pem` |
| `BROWSER_STORAGE_KEY` | 로그인 세션 저장 키 | `cv_session` |
| `BROWSER_SECRET` | 세션 암호화 값. **고정값**이어야 서버를 다시 켜도 로그인이 유지됨 | 직접 입력 |
| `SESSION_HOURS` | 로그인 유지 시간 | `8` |
| `NOT_FOUND_THRESHOLD` | 이 점수 미만이면 "확인되지 않음" 처리 | `0.55` |
| `IMAGE_CONFIDENCE_THRESHOLD` | 사진 인식 확신도 기준 (미만이면 재촬영 요청) | `0.6` |
| `SEED_ADMIN_PASSWORD` · `SEED_USER_PASSWORD` | `seed.py`가 만들 계정 비밀번호 (8자 이상) | 직접 정함 |

> `DB_NAME=test`는 연습용입니다. 여기에 만든 계정·기록은 실제 DB로 옮겨지지 않습니다. 실제 DB로 바꾼 뒤에는 `python scripts/seed.py`를 다시 실행하세요.

</details>

<details>
<summary><b>시연 계정 · 매뉴얼 파일</b></summary>

`python scripts/seed.py`가 만드는 계정입니다. `--no-demo`를 붙이면 데모 로그 없이 테이블과 계정만 만듭니다.

| 사원번호 | 역할 | 비밀번호 |
| --- | --- | --- |
| `A0001` | 관리자 | `.env`의 `SEED_ADMIN_PASSWORD` |
| `E0001` | 일반 사원 | `.env`의 `SEED_USER_PASSWORD` |
| `D0001` | 데모 사원 (데모 로그 전용) | `.env`의 `SEED_USER_PASSWORD` |

매뉴얼 PDF 3개는 `data/raw/initial/`에 넣습니다.

| 문서 | 파일 이름 |
| --- | --- |
| Hytrol 138 시리즈 | `hytrol_138acc_p1-27.pdf` |
| Fenner Dunlop 벨트 | `Fenner-Dunlop-Conveyor-Belt-Manual-21-39.pdf` |
| PRECO L 시리즈 | `preco_l_series_p6-29_54-60.pdf` |

> `kb/`의 KB JSON은 저장소에 이미 들어 있습니다. 매뉴얼의 표 내용을 바꿨을 때만 `python scripts/build_kb.py`로 다시 만듭니다.

</details>

<details>
<summary><b>명령 모음</b></summary>

모든 명령은 프로젝트 루트에서 실행합니다.

| 명령 | 하는 일 |
| --- | --- |
| `python app.py` | 챗봇 실행 |
| `python build_index.py` | KB·색인 전체 재생성 |
| `python scripts/build_kb.py` | 매뉴얼 표 → `kb/*.json` 재생성 |
| `python scripts/seed.py` | 테이블·계정·데모 로그 등록 |
| `python scripts/test_db.py` | DB 접속·테이블·계정 점검 |
| `python eval/run_eval.py` | 평가셋 자동 채점 |
| `pytest` | 단위 테스트 + 기능명세서 일치 확인 |

</details>

<details>
<summary><b>평가 실행</b></summary>

| 데이터 | 문항 수 | 용도 |
| --- | --- | --- |
| `eval/testset.jsonl` | 100 (텍스트 + 사진) | 최종 평가. **튜닝에 쓰지 않습니다.** |
| `eval/devset.jsonl` | 17 | 검색 기준값 등 조정용 |
| `eval/images/` | 명판·벨트 손상·기타 사진 | 사진 문항과 사진 평가 |

```bash
python eval/run_eval.py                          # 평가셋 전체
python eval/run_eval.py --set dev                # 개발셋
python eval/run_eval.py --version v2 --no-log    # 결과 파일 이름 지정, DB 로그 안 남김
python eval/run_eval.py --limit 5 --input text   # 앞 5문항, 텍스트만
```

| 옵션 | 설명 |
| --- | --- |
| `--set test\|dev` | 평가셋(기본) 또는 개발셋 |
| `--version` | 결과 파일 이름 앞부분 (예: `v0`, `v1`, 기본 `current`) |
| `--limit N` | 앞에서 N문항만 실행 |
| `--input all\|text\|photo` | 입력 종류 선택 |
| `--no-log` | DB `chat_logs`에 남기지 않음 |

| 스크립트 | 하는 일 |
| --- | --- |
| `eval/run_image_eval.py [--run] [--limit N] [--label ...]` | 사진 분류(명판·벨트 손상·기타) 평가 |
| `eval/run_nameplate_eval.py [--run] [--limit N]` | 명판 모델명 인식 정확도 평가 |
| `eval/search_report.py [--use-question]` | 리랭킹 전후 비교, 기준값 후보별 거절률 |
| `eval/try_search.py "질문" [--model L400]` | 질문 하나의 단계별 검색 상위 5개 확인 |

사진 평가 스크립트는 `--run`을 붙여야 실제로 API를 호출합니다. 붙이지 않으면 목록만 보여 줍니다.

결과는 `eval/results/{버전}_{날짜시각}.csv`(지표 요약)와 `..._cases.csv`(문항별)로 저장됩니다.

| 지표 | 뜻 | 좋은 방향 |
| --- | --- | --- |
| `kb_top1` · `kb_recall@5` | 정답 KB가 1위 · 상위 5개 안에 든 비율 | 높을수록 |
| `cause_recall` · `cause_precision` | 정답 원인을 찾은 비율 · 답한 원인이 맞은 비율 | 높을수록 |
| `source_page` · `source_doc` | 출처 쪽 · 문서가 정답과 일치한 비율 | 높을수록 |
| `abstain_ok` | 매뉴얼에 없는 질문을 "확인되지 않음"으로 처리한 비율 | 높을수록 |
| `over_refusal_rate` | 답할 수 있는 질문을 거절한 비율 | **낮을수록** |
| `safety_included` | 안전 문구가 필요한 답변에 실제로 붙은 비율 | 높을수록 |
| `nameplate_ok` | 명판 사진에서 모델을 맞게 인식한 비율 | 높을수록 |

</details>

<details>
<summary><b>테스트</b></summary>

```bash
pytest
```

- `tests/test_spec_conformance.py`: 코드가 기능명세서와 일치하는지 확인합니다. 명세서(`docs/기능명세서.xlsx`)는 저장소에 없어서, `docs/`에 넣었을 때만 검사하고 없으면 건너뜁니다.
- `*_live_test.py`: 실제 API·DB가 필요해서 평소에는 건너뜁니다. 환경변수 `LIVE_RAG=1`(Git Bash: `LIVE_RAG=1 python -m pytest tests/pipeline_answer_live_test.py -v -s`)을 주면 실행됩니다.

</details>

<details>
<summary><b>폴더 구조</b></summary>

```
app.py · build_index.py        실행 파일
chatbot/
├─ pipeline.py                 질문 처리 파이프라인 (검색 → 생성 → 검증)
├─ ui/
│  ├─ gradio_app.py            화면 전환 (로그인 / 채팅 / 관리자)
│  ├─ login/                   로그인 화면
│  ├─ chat/                    채팅 화면 (사이드바·메시지·입력)
│  ├─ admin/                   관리자 탭 (운영 현황·답변 품질·KB 현황·시스템)
│  └─ dashboard.py             관리자 대시보드 조립
├─ rag/                        문서 처리·색인·검색·생성·검증·용어집
├─ vision/                     사진 처리 (명판·벨트 손상)
├─ core/                       설정, 로그인·세션, 대화 상태, 안전 문구, 로그, 공통 데이터 클래스
└─ db/                         MySQL 연결, 테이블 정의(schema.sql)
data/                          원본 PDF(커밋 안 함), 용어집·모델 목록·안전 규칙 등
kb/                            KbBuilder가 만든 KB JSON
chroma_db/                     벡터·BM25 색인 (커밋 안 함, build_index.py가 생성)
eval/                          평가 스크립트·평가셋·결과
scripts/                       seed.py · test_db.py · build_kb.py
tests/                         단위 테스트·명세서 일치 테스트
```

</details>

<details>
<summary><b>문제 해결</b></summary>

| 증상 | 확인할 것 |
| --- | --- |
| 질문하면 "사용할 수 없음" 안내만 나온다 | 터미널의 `[app] 질문 처리 파이프라인을 만들지 못했습니다` 뒤 원인을 봅니다. 대개 `build_index.py`를 안 돌렸거나 `OPENAI_API_KEY`가 비어 있습니다. |
| 시작할 때 DB 오류로 멈춘다 | `python scripts/test_db.py`로 접속·SSL을 확인합니다. `certs/ca.pem`이 있는지, Aiven 서비스가 켜져 있는지 확인합니다. |
| 로그인이 서버를 껐다 켜면 풀린다 | `.env`의 `BROWSER_SECRET`이 비어 있거나 바뀌었습니다. 고정값으로 두세요. |
| 첫 질문이 느리다 | 리랭커 모델을 불러오는 시간입니다. 앱은 시작할 때 미리 불러옵니다. 첫 실행은 모델 다운로드로 더 걸립니다. |
| 답변이 자꾸 "확인되지 않음"이다 | `NOT_FOUND_THRESHOLD`가 높지 않은지, 설비 필터가 질문과 맞는지 확인합니다. `python eval/try_search.py "질문"`으로 검색 결과를 볼 수 있습니다. |
| 연습용 DB(`test`)에 붙었다는 경고가 나온다 | `.env`의 `DB_NAME`을 실제 DB 이름으로 바꾸고 `python scripts/seed.py`를 다시 실행합니다. |

</details>

<details>
<summary><b>팀 개발 규칙 (원본 저장소 기준)</b></summary>

- 사용자별 값(로그인 사원, 설비 필터, 대화 맥락)은 **전역 변수에 두지 않고** `gr.State`로 넘깁니다.
- 관리자 함수는 화면에서 숨겨도 API로 호출될 수 있으므로, **함수 안에서 `user.is_admin`을 확인**합니다.
- `.env`, `certs/`, `data/raw/`, `chroma_db/`는 커밋하지 않습니다.
- 기능명세서를 바꾸면 `docs/기능명세서.xlsx`와 `docs/기능명세서.md`를 함께 갱신하고 `pytest`로 확인합니다. (`docs/`는 저장소에 없고 각자 로컬에 둡니다.)
- 작업은 `feat/*` · `fix/*` · `docs/*` 브랜치에서 하고, **`dev`로 PR**을 보냅니다. `main`에는 `dev`만 병합할 수 있습니다(CI: Main Branch Check).
- 커밋 메시지는 `feat:`, `fix:`, `chore:`, `docs:` 같은 접두어로 시작합니다.

</details>

## 팀 구성

<table>
<tr>
<td align="center"><a href="https://github.com/seram2002-wq"><img src="https://github.com/seram2002-wq.png" width="96" alt="박세람"><br><b>박세람</b></a><br>① PM·통합<br>팀장</td>
<td align="center"><a href="https://github.com/clipnpaper"><img src="https://github.com/clipnpaper.png" width="96" alt="김현준"><br><b>김현준</b></a><br>② 로그인·답변 화면</td>
<td align="center"><a href="https://github.com/Rose-Rosie-Rose"><img src="https://github.com/Rose-Rosie-Rose.png" width="96" alt="강경원"><br><b>강경원</b></a><br>③ 색인·평가<br>Repo Owner</td>
<td align="center"><a href="https://github.com/wintery7"><img src="https://github.com/wintery7.png" width="96" alt="김민재"><br><b>김민재</b></a><br>④ KB·사진</td>
<td align="center"><a href="https://github.com/Y1OO5B"><img src="https://github.com/Y1OO5B.png" width="96" alt="조윤빈"><br><b>조윤빈</b></a><br><b>⑤ 검색·대시보드</b></td>
<td align="center"><a href="https://github.com/daui1727"><img src="https://github.com/daui1727.png" width="96" alt="이정빈"><br><b>이정빈</b></a><br>⑥ 생성·검증</td>
</tr>
</table>

| 파트 | 담당 | 주요 업무 (WBS) |
| --- | --- | --- |
| ① PM·통합 | 박세람 | 매뉴얼 선정 · PDF 추출 · `llm.py` · 대화 상태 · `RagPipeline.answer` 통합 · 로그 불러오기 / 화면 04 관리자 전환 |
| ② 로그인·답변 화면 | 김현준 | 계정 로직 · 질문 이해 · 안전 문구 · 공통 레이아웃 · 평가셋 · 자동 채점 / 화면 00 로그인 · 02 답변 출력 |
| ③ 색인·평가 | 강경원 | 레포 규칙 · 청킹 · 색인 생성 · 사진 판별 · 합성 명판 · 버전별 측정 · 오답 분석 · 문서 교체 · 백업 대책 / 화면 07 시스템 |
| ④ KB·사진 | 김민재 | KB 스키마 · 용어집 · KB 변환 · 검증 · 명판 판독 · 손상 분석 · 통합 테스트 / 화면 03 사진 첨부 |
| **⑤ 검색·대시보드** | **조윤빈** | 응답 스키마 · 로그 저장 · RRF · 리랭커 · 설비 필터 · 대시보드 틀 / 화면 01 채팅 시작 · 05 운영 현황 · 06 답변 품질 |
| ⑥ 생성·검증 | 이정빈 | config · ERD · 계정 데이터 · 프롬프트 · 근거 검증 · seed · 시연 계정 데이터 · DB 점검 / 화면 08 KB 현황 |
| 공통 | 전원 | 기획서 · WBS · 서비스 기능 정의서 · 플로우 차트 · 화면 설계 · 메소드 명세서 · 폴더 구조 · MySQL 세팅 |

## 참고

- 매뉴얼 PDF(Hytrol, Fenner Dunlop, PRECO)의 저작권은 각 제조사에 있으며 저장소에 포함하지 않습니다.
- 시연용 모듈러 벨트 문서(`mb200`)는 관리자 화면의 "KB 현황"에서 PDF를 추가하는 시연에 씁니다.

<!-- 원본 팀 저장소 PR 링크 -->
[#38]: https://github.com/WannaKnowHD/wanna_know/pull/38
[#62]: https://github.com/WannaKnowHD/wanna_know/pull/62
[#67]: https://github.com/WannaKnowHD/wanna_know/pull/67
[#102]: https://github.com/WannaKnowHD/wanna_know/pull/102
[#103]: https://github.com/WannaKnowHD/wanna_know/pull/103
[#112]: https://github.com/WannaKnowHD/wanna_know/pull/112
[#126]: https://github.com/WannaKnowHD/wanna_know/pull/126
[#127]: https://github.com/WannaKnowHD/wanna_know/pull/127
[#132]: https://github.com/WannaKnowHD/wanna_know/pull/132
[#140]: https://github.com/WannaKnowHD/wanna_know/pull/140
[#150]: https://github.com/WannaKnowHD/wanna_know/pull/150
[#163]: https://github.com/WannaKnowHD/wanna_know/pull/163
