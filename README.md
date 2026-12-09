<div align="center">

# <img src="assets/logo-mark.png" alt="기술사양서가 알고싶다 로고" height="44" align="absmiddle"> Wanna Know — 현장 컨베이어 문제 해결 chatbot

**매뉴얼 PDF를 근거로 컨베이어 장애 조치를 출처 쪽수와 함께 안내하는 Retrieval-Augmented Generation(RAG) chatbot**

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-6.x-F97316?logo=gradio&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT%20%2B%20Embeddings-412991?logo=openai&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector%20DB-FF6F61)
![MySQL](https://img.shields.io/badge/MySQL-Aiven-4479A1?logo=mysql&logoColor=white)
![pytest](https://img.shields.io/badge/tested%20with-pytest-0A9EDC?logo=pytest&logoColor=white)

</div>

<div align="center">

<a href="https://youtu.be/E57DrFpDTl0"><img src="assets/demo-thumbnail.jpg" alt="Wanna Know 시연 영상" width="720"></a>

<sub>▲ 사진을 누르면 YouTube 시연 영상으로 이동합니다.</sub>

</div>
<!-- TODO: 시연 화면 캡처(01 채팅 sidebar, 05 운영 현황, 06 답변 품질) -->

## 요약

- **기능**
    - 현장 작업자가 컨베이어 이상 증상을 질문하면 제조사 매뉴얼(Hytrol, Fenner Dunlop, PRECO)에서 원인과 조치를 검색해 **출처 쪽수와 함께** 답변합니다.
    - 매뉴얼에 없는 내용은 임의로 생성하지 않고 "확인되지 않음"으로 답변합니다.
- **담당 업무**
    - 6인 팀 프로젝트 [WannaKnowHD/wanna_know](https://github.com/WannaKnowHD/wanna_know)에서 **⑤ 검색·dashboard** 파트를 담당했습니다.
        - 하이브리드 검색, 기준값 판정, 요청 로그, 관리자 dashboard를 구현했습니다.
    - 프로젝트 기간은 2026.10.22(목) ~ 11.02(월), 평일 8일입니다.
- **주요 판단**
    - 기준값은 1회 실행값 대신 두 PC 실행 결과의 공통 범위로 판단했습니다.
    - 설비 필터를 해제하고 재검색한 결과는 기준값 이상일 때만 표시했습니다.
    - 범위 밖 질문은 "못 찾음"으로 집계하지 않았습니다.
- **주요 수치**
    - Work Breakdown Structure(WBS) 담당 작업 11개 모두 완료
    - 원본 저장소에 Pull Request(PR) 12건 병합
    - 팀 평가셋 100문항에서 Top-1 Knowledge Base(KB) 정확도 67.6% → 85.7%, 모름 처리율 100% 유지 (v0 → v3)

## 동작 구조

```mermaid
flowchart TB
subgraph IN["입력, 질문 이해, 검색"]
direction LR
Q["질문 / 사진"] --> V{"사진?"}
V -->|"명판"| M["모델 인식"]
V -->|"벨트 손상"| D["손상 유형 분류"]
V -->|"text"| U
M --> U["질문 이해<br/>용어집과<br/>설비 필터"]
D --> U
U --> R["하이브리드 검색<br/>BM25 + vector<br/>→ reranker"]
end
subgraph OUT["판정, 생성, 검증, 기록"]
direction LR
T{"기준값 이상?"} -->|"예"| G["답변 생성<br/>LLM"] --> C["근거 검증<br/>원인, 조치,<br/>인용문"] --> S["안전 문구<br/>첨부"] --> A["답변 +<br/>출처 쪽수"]
T -->|"아니오"| N["확인되지 않음<br/>안내"]
A -.-> L[("MySQL<br/>로그")]
N -.-> L
L -.-> DASH["관리자<br/>dashboard<br/>운영 현황과<br/>답변 품질"]
end
IN --> OUT
classDef default fill:transparent,stroke:#5b6b63,stroke-width:1px
classDef mine fill:transparent,stroke:#229962,stroke-width:3px,font-weight:bold
class R,T,L,DASH mine
style IN fill:transparent,stroke:#5b6b63,stroke-dasharray:4 4
style OUT fill:transparent,stroke:#5b6b63,stroke-dasharray:4 4
```

- 굵은 초록색 테두리 node: 제가 구현한 단계 (하이브리드 검색, 기준값 판정, 요청 로그, 관리자 dashboard)
- 회색 테두리 node: 다른 팀원의 파트 (질문 이해, 답변 생성, 근거 검증, 사진 처리)
- 점선: MySQL 로그 저장과 조회

| 구분 | 사용 기술 |
| --- | --- |
| 화면 | Gradio 6 (로그인, 채팅, 관리자 dashboard) |
| 생성, 사진 인식, embedding | OpenAI API |
| 검색 | rank-bm25, ChromaDB, sentence-transformers(bge-reranker-v2-m3) |
| 문서 처리 | PyMuPDF, tiktoken |
| 데이터 저장 | Aiven cloud의 MySQL: 계정, session, 대화, 로그, KB 공백, 문서 목록 |

### 저장소 지도

- 팀 WBS와 기능명세서로 제가 만든 저장소 지도입니다.
- 팀 WBS 과업, 파일, method와 각 항목 사이의 호출 관계, 담당자를 한 화면에서 확인할 수 있습니다.

<div align="center">

<a href="https://y1oo5b.github.io/wanna_know/architecture/"><img src="assets/architecture.png" alt="Wanna Know 저장소 지도" width="720"></a>

<sub>▲ 사진을 누르면 저장소 지도(GitHub Pages)로 이동합니다.</sub>

</div>

## 설계 판단과 구현

### 1. 근거를 찾지 못한 질문을 판별하는 기준값 — [#112]

- **문제**
    - 1위 reranker 점수가 `NOT_FOUND_THRESHOLD` 미만이면 답변을 생성하지 않고 "확인되지 않음"으로 응답합니다(`is_not_found`).
    - 개발셋(text 17문항)으로 같은 script를 Windows(제 PC)와 Mac(팀원 PC)에서 실행하자 선택된 기준값이 0.33과 0.51로 달랐습니다.
    - 정답 문서가 색인에 없는 2문항의 점수가 검색어에 따라 0.21 ~ 0.75로 변동했기 때문입니다.
- **선택한 방법**
    - 1회 실행값 대신 목표(모름 처리율 ≥ 80%, 과잉 거절률 ≤ 10%)를 두 실행 결과가 모두 충족하는 공통 범위로 판단했습니다.
    - 평가셋은 튜닝에 사용하지 않고 개발셋으로만 조정했습니다.
- **검증 결과**
    - 공통 범위는 **0.29 ~ 0.68**이었고, 당시 값 0.55도 목표를 충족했습니다(모름 처리 100%, 과잉 거절 7%).
    - 변동한 2문항을 제외하면 두 값이 0.47과 0.52로 수렴하는 것도 확인했습니다.
    - 이후 평가 v2에서 팀이 기준값을 0.55 → 0.45로 변경했습니다.

### 2. 하이브리드 검색과 reranker — [`retriever.py`](chatbot/rag/retriever.py), [#67], [#112], [#132]

- **문제**
    - 매뉴얼 질문에는 부품명 같은 정확한 용어와 증상 설명 같은 의미 정보가 함께 포함됩니다.
- **선택한 방법**
    - 검색어마다 BM25 후보 20개와 vector(Chroma) 후보 20개를 `k=60`인 Reciprocal Rank Fusion(RRF)으로 결합했습니다.
    - bge-reranker-v2-m3로 후보 20개를 재정렬해 상위 5개를 답변 근거로 전달했습니다.
- **검증 결과**
    - 개발셋 중 답이 있는 15문항으로 reranking 전후를 비교했습니다.

| reranking 전 → 후 (답이 있는 15문항) | Windows | Mac |
| --- | :---: | :---: |
| 검색 1위 정답률 | 73% → 73% | 60% → **73%** |
| Recall@5(정답 문서가 상위 5개 안에 든 비율) | 80% → 80% | 73% → **80%** |

- reranking 후 두 PC의 결과가 일치했습니다.
- Large Language Model(LLM)이 생성하는 검색어가 실행마다 달라도(17문항 중 같은 검색어는 3문항) reranker가 순위 변동을 흡수했습니다.
- `python eval/try_search.py "질문"`으로 질문 하나의 BM25, vector, RRF, reranking 단계별 상위 5개를 확인할 수 있습니다.

### 3. 설비 필터 — [#67], [#112]

- **문제**
    - 사용자가 선택한 설비 문서에서 답을 찾지 못하면 다른 설비 매뉴얼에서라도 검색해야 합니다.
    - 다만 근거를 찾지 못한 답변에는 "다른 설비 매뉴얼 기준"을 표시하지 않아야 합니다.
- **선택한 방법**
    - 선택한 설비 문서와 모든 모델 공용(`all_models`) 문서만 검색합니다.
    - 결과가 기준값 미만이면 필터를 해제하고 재검색합니다.
    - **재검색 결과가 기준값 이상일 때만** "다른 설비 매뉴얼 기준"으로 표시합니다(`filter_released`).
- **검증 결과**
    - fake embedding, fake reranker, memory Chroma를 사용해 색인과 API 키 없이 실행되는 단위 테스트(`tests/retriever_test.py`)를 함께 작성했습니다.

### 4. 요청 로그와 관리자 dashboard — [`logger.py`](chatbot/core/logger.py), [`dashboard.py`](chatbot/ui/dashboard.py), [#62], [#103], [#126], [#140]

- **문제**
    - 근거를 찾지 못한 질문을 모아 KB 보완 목록으로 사용해야 합니다.
    - 잡담이나 평가 실행 로그가 섞이면 비율과 목록이 과대 집계됩니다.
- **선택한 방법**
    - 설계 단계에서 응답 JSON schema(`AnswerResponse`, `LLMAnswer`)를 먼저 정의해 화면, 로그, 대화 기록, 채점이 같은 형식을 사용하도록 했습니다([#38]).
    - 응답 1건은 `chat_logs` 1행으로 저장합니다.
    - 평가 실행 로그는 `source='eval'`로 구분해 dashboard 통계에서 제외합니다.
    - 범위 밖 질문(잡담, 가격 등)은 "못 찾음"으로 집계하지 않습니다.
    - 「05 운영 현황」 화면: 일별 질문 수, 입력 유형 비율, 설비별 질문 수, 증상 Top 10
    - 「06 답변 품질」 화면: 못 찾은 비율, 안전 문구 포함률, 못 찾은 질문 목록, 검토 상태 저장(`kb_gaps`)
- **검증 결과**
    - 조회 기간에 로그가 없거나 형식이 손상된 로그가 있어도 화면 전체가 중단되지 않습니다.
    - sqlite memory database(DB)를 사용해 `schema.sql`과 column 이름이 일치하는지까지 검증하는 테스트(`tests/logger_test.py`, `tests/dashboard_test.py`)를 작성했습니다.

## 문제 해결

**1. 첫 질문의 응답만 30~45초 지연됨** — [#132]

- **원인**
    - `Retriever`가 reranker 모델을 첫 검색 시점에 불러왔습니다(제 PC 측정: 첫 검색 46.5초, 이후 약 10초).
- **해결**
    - 앱 시작 시 `Retriever.warm_up()`으로 모델을 미리 불러오도록 변경했습니다.
    - 검색 로직, 후보 수, 점수는 변경하지 않아 정확도에는 영향이 없습니다.
- **판단**
    - 앱 시작 시간이 그만큼 늘어나는 대신 시연 중 첫 질문의 응답 시간을 줄이는 방향을 선택했습니다.

**2. 두 PC에서 선택된 기준값이 0.33과 0.51로 다름** — [#112]

- [1. 근거를 찾지 못한 질문을 판별하는 기준값](#1-근거를-찾지-못한-질문을-판별하는-기준값--112)에 통합했습니다.

**3. dashboard가 로그를 불러오지 못함** — [#103]

- **증상**
    - `dev`에서 `no such column: l.tokens_in` 오류가 발생하고 `load_logs` 테스트 8개가 실패했습니다.
- **원인**
    - 다른 PR에서 DB의 `tokens` column을 삭제했는데 `load_logs`가 삭제된 column을 계속 조회했습니다.
- **해결**
    - 조회 대상 column을 현재 schema에 맞게 수정했고, 실패하던 테스트 8개가 통과했습니다.

## 평가 결과

- 팀 평가셋 100문항(text + 사진) 기준 결과입니다(2026-10-30).
- 제 담당 업무와 직접 관련된 지표는 넷입니다.
- 과잉 거절률의 목표값은 초과하면 안 되는 상한입니다.

| 지표 | 방향 | v0 | v1 | v2 | v3 |
| --- | :---: | ---: | ---: | ---: | ---: |
| Top-1 KB 정확도 | ↑ | 67.6% | 64.8% | 85.7% | 85.7% |
| Recall@5 | ↑ | 87.8% | 87.8% | 93.9% | 93.9% |
| 모름 처리율 | ↑ | 100% | 100% | 100% | 100% |
| 과잉 거절률 | ↓ | 19.7% | 16.9% | 14.5% | 14.5% |

<details>
<summary><b>팀 전체 지표와 버전별 변경</b></summary>

- 목표값은 `v0 + (1 − v0) × 0.5`(개선 비율 50%)로 설정했습니다.
- 안전과 정밀도의 목표는 고정값이고, 과잉 거절률과 응답 시간의 목표는 초과하면 안 되는 상한입니다.

| 구분 | 지표 | 방향 | v0 | v1 | v2 | v3 |
| --- | --- | :---: | ---: | ---: | ---: | ---: |
| 검색 | Top-1 KB 정확도 | ↑ | 67.6% | 64.8% | 85.7% | 85.7% |
| 검색 | Recall@5 | ↑ | 87.8% | 87.8% | 93.9% | 93.9% |
| 답변 | 원인 재현율 | ↑ | 83.7% | 81.4% | 86.0% | 86.0% |
| 답변 | 원인 정밀도 | ↑ | 96.4% | 94.6% | 94.8% | 94.8% |
| 출처 | 출처 정확도 (문서와 원본 쪽) | ↑ | 76.1% | 76.1% | 79.2% | 79.2% |
| 신뢰성 | 모름 처리율 | ↑ | 100% | 100% | 100% | 100% |
| 신뢰성 | 과잉 거절률 | ↓ | 19.7% | 16.9% | 14.5% | 14.5% |
| 안전 | 안전 문구 포함률 | ↑ | 100% | 100% | 100% | 100% |
| 멀티모달 | 그림 질문 정답률 (10문항) | ↑ | 30.0% | 20.0% | 80.0% | 80.0% |
| 사진 | 사진 입력 정답률 (10문항) | ↑ | 40.0% | 50.0% | 50.0% | 90.0% |
| 사진 | 명판 인식 정확도 (합성 명판 20장) | ↑ | - | 90.0% | 90.0% | 90.0% |
| 속도 | 응답 시간 p95(응답 시간을 짧은 순으로 줄 세웠을 때 95% 지점의 값), text | ↓ | 43.6초 | 36.0초 | 23.6초 | 23.6초 |
| 속도 | 응답 시간 p95, 사진 | ↓ | 41.1초 | 34.2초 | 31.0초 | 31.0초 |

**v3 기준 13개 지표 중 7개 달성.**

| 버전 | 변경 사항 (버전마다 1건) | 개선한 오답 유형 |
| --- | --- | --- |
| v0 | 기준 버전: 하이브리드 검색 + reranker + 근거 검증 + 모름 처리 + 설비 필터 + 용어집 + 사진 (10/29 commit `f52b7a4`, gpt-4.1) | - |
| v1 | 속도와 답변 형식 안정화: reranker 미리 불러오기([#132]), 입력 256 token, 번역 규칙과 한국어 재요청, 예시 질문에 "컨베이어" 추가 | 느린 응답, 영어 원인이 한국어 검사에서 탈락, 질문 대상 불분명 |
| v2 | 모름 처리 기준값 `NOT_FOUND_THRESHOLD` 0.55 → 0.45 (개발셋 17문항으로만 조정) | 답이 있는데도 "확인되지 않음"으로 응답한 과잉 거절 |
| v3 | 손상 사진 처리 코드: 후보 KB 연결, 검색 질의 보강, 손상 사진 프롬프트 안내 (`pipeline.py`, `gradio_app.py`) | 손상 사진에 "확인되지 않음" (평가셋 손상 사진 문항 4개) |

- 지표 정의와 채점 기준은 팀 평가 지표표를 따릅니다.
- 각 실행의 원본 결과는 `eval/results/`에 저장되어 있습니다.

</details>

## 한계와 향후 과제

- 과잉 거절률은 v3에서 14.5%로, 상한 10%를 초과했습니다.
- 기준값은 개발셋 17문항으로만 조정했습니다.
    - 문항 수가 적어 2문항의 점수 변동만으로 선택된 기준값이 0.33과 0.51로 달라졌습니다.
- v3 기준 남은 과제는 Recall@5, 원인 재현율, 출처 정확도, 과잉 거절률, 사진 응답 시간입니다.

<!-- TODO: 회고 (나중에 채움) -->

## 담당 작업 목록

<details>
<summary><b>WBS ⑤ 검색·dashboard 담당 작업 11개와 PR</b></summary>

- 일정은 WBS 계획 기준입니다.
- PR은 원본 팀 저장소에 병합된 PR입니다.

| WBS | 작업 | 일정 | 결과물과 PR |
| --- | --- | --- | --- |
| 2.1.4 | 응답 JSON schema (요약, 원인, 조치, 출처, 그림) | 10/22 | [`schemas.py`](chatbot/core/schemas.py), [#38] |
| 3.1.3 | 요청 로그 → `chat_logs` 저장, 평가 로그는 `source=eval`로 구분 | 10/23 ~ 10/26 | [`logger.py`](chatbot/core/logger.py), [#62] |
| 3.4.3 | BM25와 vector 검색 → RRF(`k=60`) 결합 | 10/26 | [`retriever.py`](chatbot/rag/retriever.py), [#67] |
| 3.4.4 | reranker(bge-reranker-v2-m3)와 reranking 전후 비교 | 10/26 ~ 10/27 | [#67], [#112], [#132] |
| 3.4.5 | 설비 필터와 "확인되지 않음" 기준값 (개발셋으로 결정) | 10/27 | [#67], [#112] |
| 3.7.3 | 「01 채팅 시작」 화면 sidebar: 설비 표시, 예시 질문, 대화 기록, 대화 초기화 | 10/26 ~ 10/27 | [#102], [#127], [#140] |
| 3.8.2 | 관리자 dashboard 기본 구조 (4개 tab, 기간 선택, 뒤로가기) | 10/27 | [#103], [#126] |
| 3.8.3 | 「05 운영 현황」 화면: 일별 질문 수, 입력 유형 비율, 설비별 질문 수, 증상 Top 10 | 10/27 ~ 10/28 | [#103], [#126], [#140] |
| 3.8.4 | 「06 답변 품질」 화면: 못 찾은 비율, 안전 문구 포함률, 못 찾은 질문 목록, 검토 상태 저장 | 10/28 | [#103], [#126], [#140] |
| 4.2.6 | 예외 점검: DB 접속 끊김, OpenAI timeout(시간 경과) → 오류 안내, 로그 기록 | 10/27 ~ 10/28 | 예외 결과표 |
| 5.1.4 | 다른 팀원 PC에서 재현 확인 | 10/30 | 재현 체크리스트 |

- **화면 개선**: Figma 시안 기준으로 채팅, 로그인, 관리자 화면 수정 ([#150], [#163])
- **공통 작업** (팀 전원): 기획서, WBS, 서비스 기능 정의서, 플로우 차트, 화면 설계, method 명세서, 폴더 구조, 문구 통일, README, 시연 영상, 발표 자료, Keep/Problem/Try(KPT) 회고

</details>

## 실행 방법

- **준비물**: Python **3.11**, OpenAI API 키, MySQL(Aiven) 접속 정보와 Certificate Authority(CA) 인증서(`certs/ca.pem`), 매뉴얼 PDF 3개
- `.env` 값, 인증서, 매뉴얼 PDF(저작권)는 저장소에 포함되어 있지 않아 직접 준비해야 합니다.

```bash
git clone https://github.com/Y1OO5B/wanna_know.git
cd wanna_know
python -m venv .venv
source .venv/bin/activate        # Windows (PowerShell): .venv\Scripts\Activate.ps1
pip install -r requirements.txt
cp .env.example .env             # 빈 값을 채우고 certs/ca.pem 넣기 (Windows: copy .env.example .env)
python scripts/seed.py           # 테이블 + 계정 + 데모 로그
python build_index.py            # data/raw/initial/의 매뉴얼 PDF로 KB·색인 생성
python app.py                    # 기본 주소 http://127.0.0.1:7860
```

- 환경변수, 시연 계정, 명령 모음, 평가 실행, 테스트, 문제 해결, 팀 개발 규칙은 원본 저장소 README를 참고합니다.
    - [빠른 시작](https://github.com/WannaKnowHD/wanna_know#빠른-시작), [환경변수](https://github.com/WannaKnowHD/wanna_know#환경변수), [평가 방법](https://github.com/WannaKnowHD/wanna_know#평가-방법), [테스트](https://github.com/WannaKnowHD/wanna_know#테스트), [문제 해결](https://github.com/WannaKnowHD/wanna_know#문제-해결), [개발 규칙](https://github.com/WannaKnowHD/wanna_know#개발-규칙)

## 팀 구성

| 파트 | GitHub |
| --- | --- |
| ① Project Manager(PM)·통합 (팀장) | [@seram2002-wq](https://github.com/seram2002-wq) |
| ② 로그인·답변 화면 | [@clipnpaper](https://github.com/clipnpaper) |
| ③ 색인·평가 | [@Rose-Rosie-Rose](https://github.com/Rose-Rosie-Rose) |
| ④ KB·사진 | [@wintery7](https://github.com/wintery7) |
| **⑤ 검색·dashboard (본인)** | [@Y1OO5B](https://github.com/Y1OO5B) |
| ⑥ 생성·검증 | [@daui1727](https://github.com/daui1727) |

- 파트별 업무는 원본 저장소 README의 [담당](https://github.com/WannaKnowHD/wanna_know#담당) 절에 정리되어 있습니다.
- 매뉴얼 PDF(Hytrol, Fenner Dunlop, PRECO)의 저작권은 각 제조사에 있으며 저장소에 포함하지 않습니다.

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
