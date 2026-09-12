# 🧭 동네레이더 (Dongnae Radar)

> 지도에 없는 철봉·화장실·벤치 같은 생활 시설을 **이웃의 제보로 모으고, 그 제보를 근거로만 답하는 RAG 챗봇**이 안내하는 지역 커뮤니티 서비스 (대전)

- **SSAFY 스타트캠프 팀 프로젝트** · 3인 · 2026.07 (핵심 개발 2일, 커밋 기준 7/15–16)
- **결과** · 반 투표 2위, 강사 기능 평가 1순위 선정
- **내 역할** · 챗봇(RAG) 모듈 전체 `app/chat/`, 라우터 통합, 저장소 초기 설정 · "제보 기능"과 "RAG 챗봇" 제안
- **스택** · Python · FastAPI · SQLAlchemy · SQLite · OpenAI API (gpt-4o-mini) · Leaflet.js · Open-Meteo

![서비스 화면](docs/service.png)

---

## 1. 문제

관광 API(TourAPI 4.0)에는 대전의 맛집·관광지 1,365건이 있지만 **철봉, 공중 화장실, 벤치, 공공 프린터처럼 "지도에 없는" 생활 시설은 한 건도 없다.** 과제 요구는 "주어진 데이터에 챗봇을 붙인 서비스"였지만, 주어진 데이터로는 정작 사람들이 묻는 질문에 답할 수 없었다.

그래서 두 가지를 제안했다.

1. **사용자가 시설을 직접 요청·제보하는 게시판** — 데이터가 '주어지는 것'에서 '쌓이는 것'으로
2. **제보와 공공데이터를 근거로만 답하는 RAG 챗봇** — 없는 장소를 지어내지 않는 안내

## 2. 결과

| 항목 | 값 |
|---|---|
| 평가 | 반 투표 **2위** / 강사 기능 평가 **1순위** (UI 완성도가 아쉬웠다는 평) |
| 데이터 | 공공 장소 1,365건 (TourAPI 4.0, 8개 유형) · 요청 101건 · 제보 100건 (시연용 시드 데이터) |
| LLM 호출 0회 경로 | 짧은 인사 · 검색 결과 0건 · LLM 장애 시 템플릿 폴백 — 근거 없는 답변을 만들지 않는다 |
| 응답 근거 | 모든 위치 카드는 LLM 출력이 아니라 **DB에서 실제로 조회된 행**으로만 생성 |
| 미측정 | 응답 정확도 · 응답 지연시간 · 토큰 비용 (측정 필요) |

## 3. 챗봇 아키텍처 — RAG를 "작게" 만든 이유

```mermaid
flowchart TD
    U[사용자 메시지] --> P[parse_intent<br/>시설 사전 · TourAPI 유형 · 지명 접미사]
    P --> R{검색 대상 라우팅}
    R -->|시설 질문<br/>철봉·화장실| C[(community_response<br/>이웃 제보)]
    R -->|카테고리 질문<br/>맛집·관광지| T[(place<br/>공공데이터)]
    R -->|그 외| B[둘 다 · 거리순]
    C & T & B --> N{결과 있음?}
    N -->|0건| E[EMPTY_CONTEXT_REPLY<br/>LLM 호출 없음 → 제보 유도]
    N -->|있음| G[gpt-4o-mini<br/>컨텍스트 근거 생성]
    G -->|실패·타임아웃| F[템플릿 응답 폴백]
    G --> S[sources / locations<br/>DB 행으로만 생성]
    F --> S
```

| 설계 선택 | 왜 그렇게 했나 | 대안과 트레이드오프 |
|---|---|---|
| **벡터DB 없이 SQLite 질의로 검색** | 장소 1,365건 + 제보 100여 건은 벡터 인덱스가 필요한 규모가 아니다. 임베딩 API 비용(RFP 예산 제한)과 무료 서버 메모리를 아낀다 | 벡터 검색은 동의어·자연어 변형에 강하지만 비용·인프라가 든다. 규모가 커지면 SQLite FTS5(trigram)부터 |
| **검색 결과 0건이면 LLM을 부르지 않는다** | 컨텍스트 없이 생성하면 없는 장소를 지어낸다. "아직 제보가 없어요 → 요청 글 올리기"로 연결해 **환각 차단과 데이터 축적을 한 루프**로 묶었다 | 항상 LLM에 맡기면 대화는 부드럽지만 신뢰가 깨진다 |
| **시설 질문은 제보만, 카테고리 질문은 공공데이터만** | 섞으면 "철봉 어디?"에 칼국수집이, "맛집 추천"에 철봉 제보가 딸려 나온다 (실제로 낸 버그) | 통합 검색은 구현이 단순하지만 정밀도가 떨어진다 |
| **근거 카드는 LLM이 아닌 DB 행으로 생성** | LLM은 존재하지 않는 `contentid`를 만들어낸다. 지도 이동·원문 링크는 실제 행이어야 동작한다 | — |
| **LLM 장애 시 템플릿 폴백, 인사는 로컬 처리** | 키가 없거나 API가 죽어도 챗봇은 살아 있어야 한다. 인사말·0건 응답은 토큰 0원 | — |
| **최근접 정렬에 경도 보정 cos²(위도)** | 위경도 차이를 그냥 제곱합하면 대전(36.35°N)에서 경도 차이를 약 1.24배 과대평가해 "가장 가까운 곳"이 틀린다 | 정확한 거리는 haversine으로 표시용에만 계산 |

## 4. 핵심 기능

1. **익명 요청 게시판** — 필요한 시설 요청, GPS 또는 지도 클릭으로 좌표 입력, 비밀번호로 수정·삭제
2. **위치 기반 제보** — 요청 글에 시설명·후기·좌표로 답변, 지도에서 위치 선택
3. **생활시설 지도** — 제보된 시설을 Leaflet 지도에 표시 (철봉·화장실·ATM·벤치·공공 와이파이·포토존 …)
4. **커뮤니티 챗봇 '삐빅이'** — 제보와 공공데이터를 근거로 답하고, 위치 카드에서 지도로 이동. 결과가 없으면 제보를 권한다
5. **현재 날씨** — Open-Meteo API로 선택 좌표의 날씨 표시

## 5. 내 역할과 팀 구성

| 담당 | 범위 |
|---|---|
| **본인 — 챗봇(RAG)** | `app/chat/` 전체: 의도 파싱·검색(`retrieval.py`), 프롬프트·근거 카드(`prompt.py`), 라우터·폴백(`router.py`), 스키마(`schemas.py`), 지시대명사 재작성(`rewriter.py`). `backend_main.py`에 라우터 통합. 첫날 `.gitignore`·`.env.example` 설정 |
| 팀원 A — 화면·백엔드 | 프론트(Leaflet 지도·게시판·챗봇 UI), 장소·요청·제보·날씨 API |
| 팀원 B — 데이터 | TourAPI 수집·전처리·SQLite 구축(`daejeon_raidar.ipynb`), 시연용 시드 데이터(`make_response.ipynb`) |

## 6. 실행

Python 3.10 이상.

```bash
git clone https://github.com/Sunjae-L22/Dongnae-Radar.git
cd Dongnae-Radar
pip install -r requirements.txt

# 환경 변수 — OPENAI_API_KEY 가 없어도 템플릿 응답으로 동작한다
cp radar_implement/.env.example .env
# .env 에 OPENAI_API_KEY=... 입력

uvicorn backend_main:app --reload --port 8000
```

- 서비스: http://localhost:8000
- API 문서(Swagger): http://localhost:8000/docs
- 챗봇만 빠르게 확인: `python test_api.py "철봉 어디 있어?"`

## 7. API

| Method | Endpoint | 설명 |
|---|---|---|
| POST | `/chat/` | 챗봇 질문 — `{message, history?, latitude?, longitude?}` → `{reply, sources, locations, suggestions, suggest_report}` |
| GET | `/places` · `/places/bounds` · `/places/nearest` · `/places/{contentid}` | 공공 장소 조회 |
| GET / POST / DELETE | `/requests` · `/requests/{id}` | 시설 요청 게시판 |
| POST / DELETE / GET | `/requests/{id}/responses` · `/responses/{id}` · `/responses` | 제보 등록·삭제·지도용 조회 |
| GET | `/weather/current` · `/location-info` | 현재 날씨 · 위치+날씨 |
| GET | `/health` | 서버 상태 |

### DB

```mermaid
erDiagram
    PLACE {
        TEXT contentid PK
        INTEGER contenttypeid
        TEXT title
        TEXT addr1
        TEXT firstimage
        REAL mapx
        REAL mapy
    }
    COMMUNITY_REQUEST {
        INTEGER request_id PK
        TEXT question
        TEXT requested_facility
        REAL latitude
        REAL longitude
        TEXT address
        TEXT location_input_type
        TEXT created_at
    }
    COMMUNITY_RESPONSE {
        INTEGER response_id PK
        INTEGER request_id FK
        TEXT facility_name
        REAL latitude
        REAL longitude
        TEXT address
        TEXT description
        TEXT place_contentid FK
        TEXT created_at
    }
    COMMUNITY_REQUEST ||--o{ COMMUNITY_RESPONSE : has
    PLACE ||--o{ COMMUNITY_RESPONSE : reference
```

## 8. 한계와 배운 점

- **멀티턴은 서버까지만.** `/chat/`은 최근 10턴 `history`를 받도록 구현했지만 프론트는 현재 메시지만 보낸다. 지시대명사("거기 화장실도 있어?")를 검색 전에 독립 질의로 바꾸는 `rewriter.py`도 만들어 두고 라우터에 연결하지 못했다. — 다음 단계 1순위
- **검색은 사전 매칭.** LIKE 기반이라 동의어·오타에 약하다. 규모가 커지면 SQLite FTS5(trigram)로 교체할 자리를 코드에 남겨 두었다
- **시드 데이터의 티.** 시연용 제보의 시설명이 최근접 관광지명으로 채워져 "콩나물밥집에 철봉" 같은 어색한 답이 나온다. 실제 제보가 쌓이면 사라지는 문제지만, 데이터 품질이 곧 답변 품질이라는 걸 제일 먼저 체감한 지점
- **UI에 시간을 덜 썼다.** 기능 평가 1순위였지만 전체 투표 2위. 목표를 올릴 때는 그만큼 팀의 시간을 어디에 배분할지까지 같이 정해야 한다
- **`.gitignore`는 예방의 절반이었다.** 첫날 `.gitignore`와 `.env.example`을 넣었지만, 개발 중 API 키가 커밋되는 일이 생겨 히스토리를 정리해야 했다. pre-commit 훅이나 시크릿 스캔까지 있어야 "예방"이 된다

## 9. 프로젝트 구조

```text
Dongnae-Radar/
├── app/
│   ├── db.py                 # SQLite 연결·세션
│   ├── models.py             # SQLAlchemy 모델 (place / community_request / community_response)
│   └── chat/
│       ├── retrieval.py      # 의도 파싱 → 제보·장소 검색 (RAG의 R)
│       ├── prompt.py         # 시스템 프롬프트, 컨텍스트 조립, 근거 카드 생성
│       ├── router.py         # POST /chat — 라우팅·생성·폴백
│       ├── schemas.py        # 요청·응답 스키마
│       └── rewriter.py       # 지시대명사 재작성 (미연결)
├── radar_implement/
│   ├── index_v9.html         # 최종 프론트 (삐빅이 챗봇 UI)
│   ├── index_v1.html         # 초기 프론트
│   └── .env.example
├── docs/service.png          # 시연 화면
├── backend_main.py           # FastAPI 진입점 — 장소·게시판·날씨 API + 챗봇 라우터
├── main.py                   # 챗봇 라우터 단독 실행용 최소 진입점
├── local.db                  # SQLite (장소·요청·제보)
├── daejeon_raidar.ipynb      # TourAPI 수집·전처리·DB 구축
├── make_response.ipynb       # 시연용 제보 시드 생성
├── test_api.py               # /health · / · /chat 스모크 테스트
└── requirements.txt
```

> 이 저장소는 SSAFY GitLab 팀 저장소(비공개, 커밋 88개)의 최종 스냅샷입니다.
