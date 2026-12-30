# GenAI Answer Monitoring — How the Data Flows

> **How answers from generative AI systems become analysis-ready tables, step by step.**
> I built these pipelines as a data engineering intern on a GEO (Generative Engine Optimization) monitoring team. They collect answers to consumer-style questions from ChatGPT, Gemini, Google AI Mode and others, then measure which brands are mentioned and recommended, in which order, and with which sources.

**How to read this repository:** this page shows the whole flow and the design decisions. Three of the steps also have runnable code with fictional data in their own repositories, linked in the *Code* column below. · [한국어 직무 소개](#직무-소개-한국어)

---

## The whole picture

```mermaid
flowchart LR
    subgraph COLLECT["1 · Collect"]
        A1["Monitoring platform<br/>exports"]
    end
    subgraph LOAD["2 · Load"]
        B1["Flatten nested JSON<br/>answer × source = 1 row"]
    end
    subgraph KWL["3 · Keyword list load"]
        K1["Keyword list spreadsheet<br/>→ 1 row per language · company · keyword"]
    end
    subgraph PROCESS["4 · Process"]
        P1["① Load + checks<br/>rows per country × engine<br/>duplicate links"]
        P2["② Join keyword list<br/>not collected / not in list<br/>→ review sheet"]
        subgraph CIT["Citation"]
            C1["③ Link columns<br/>domain · URL · path"]
            C2["④ YouTube → channel<br/>missing → review sheet"]
            C3["⑤ Own asset or not<br/>channel type"]
        end
        subgraph ANS["Answer"]
            N1["③ One answer<br/>per question"]
            N2["④ Remove citations"]
            N3["⑤ Mention · recommendation<br/>order, top pick (LLM)"]
            N4["⑥ url_list"]
        end
        G1{"Column gate"}
        G2{"Column gate"}
    end
    subgraph REF["Reference lists"]
        R1["Brand mention<br/>keyword list"]
        R2["Citation removal<br/>rules"]
    end
    A1 --> B1 --> K1 --> P1 --> P2
    P2 --> C1 --> C2 --> C3 --> G1
    P2 --> N1 --> N2 --> N3 --> N4 --> G2
    R2 --> N2
    R1 --> N3
    G1 --> E1[("Citation table<br/>1 row per source link")]
    G2 --> E2[("Answer table<br/>1 row per answer")]
```

| Step | What it does | Write-up | Code |
|---|---|---|---|
| 1 · Collect | Export one JSON per product line × country from the monitoring platform's dashboard with browser automation, into cloud storage | [docs/01-collect-load.md](docs/01-collect-load.md) | [geo-weekly-ingestion](https://github.com/yunjicc/geo-weekly-ingestion) |
| 2 · Load | Flatten the nested JSON to one row per answer × source and load it by date, product line and country, so re-runs never duplicate | same as above | same as above |
| 3 · Keyword list load | Turn the keyword list spreadsheet into one row per language, company and keyword, link each competitor keyword to the matching client keyword and English keyword, and load it as the reference table for step 4 | Operated with the team's notebook | — |
| 4 · Process | Join answers to the keyword list, flagging keywords that were not collected or are not in the list and YouTube links without a channel. Build a citation table (own asset or not, channel type) and an answer table (mention and recommendation order, top pick), with LLM steps only for what rules cannot decide | [docs/02-process-answers.md](docs/02-process-answers.md) | checks, as a stricter stop-the-run version: [geo-precheck-pipeline](https://github.com/yunjicc/geo-precheck-pipeline) |
| Reference | Keyword list that decides whether an answer mentions a brand's product, in 6 product categories and 15 languages | [docs/03-brand-mention-keywords.md](docs/03-brand-mention-keywords.md) | — |
| Reference | Remove source citations from answers but keep product names inside sentences | (in the code repository) | [llm-citation-cleaner](https://github.com/yunjicc/llm-citation-cleaner) |
| Walkthrough | One keyword followed from raw JSON to the loaded table, the keyword list join, and the citation and answer tables, with what each step adds | [docs/04-walkthrough.md](docs/04-walkthrough.md) | — |

---

## Results

- About **130,000 answers across 22 countries** are processed every week for one product line.
- Citation removal rules: on one day of answers (about 150,000), compared with the previous logic, the share of answers in which at least one product model is detected rose from **64.2% to 71.4%**.

## What changed at each step

| Step | Before | After |
|---|---|---|
| 1–2 · Collect and load | Every step by hand: open the dashboard, filter the data, download each file, flatten it, load it | One run does everything from download to load |
| 4 · Process — answer analysis | No LLM judgment step | As the analysis became more structured and multi-dimensional (mention order, recommendation order, top pick, answer type), I redesigned the step: rules and reference lists decide first, an LLM judges only what rules cannot, and results are cached so a re-run does not pay twice |
| Reference · Brand mention keyword list | The existing logic sometimes missed brand or model names, or matched the wrong ones | Refined the list: model patterns built from the model list with fixes for the cases where a pattern catches the wrong model, coverage in 15 languages, and brand names that are also common words judged by an LLM and checked per language |
| Reference · Citation removal rules | The existing logic had exception cases where text was removed by mistake (a product name inside a link) or a citation was left behind (an article title with escaped brackets) | Collected every exception case and reinforced the existing logic: each link is judged by its position in the sentence, so source citations are removed and product names stay |

## How I worked

- **Me**: mapped the existing manual or notebook workflow, wrote a design spec for each step (inputs, outputs, exception rules, stop conditions), chose where rules end and LLM judgment begins, and defined the checks.
- **AI coding tools**: implementation from the specs.
- **Verification**: tests, full-population before/after comparisons, manual review samples, and gates that must pass before anything is delivered.

---

## 직무 소개 (한국어)

**GEO(생성형 엔진 최적화) 모니터링팀 · 데이터 엔지니어링 인턴 · 2026.02 – 현재**

생성형 AI 검색 결과 속 브랜드 노출을 측정하는 데이터 파이프라인을 설계하고 운영합니다. ChatGPT, Gemini, Google AI Mode 등에 소비자 질문을 던져 얻은 답변을 모아, 어떤 브랜드가 어떤 순서로 언급·추천되고 어떤 출처가 인용되는지 분석할 수 있는 테이블로 만듭니다.

**담당 업무**

- **수집·적재 자동화**: 모니터링 플랫폼에서 제품군 × 국가별 JSON을 내보내고, 중첩 JSON을 답변 × 출처 1행으로 펼쳐 BigQuery에 적재합니다. 날짜·제품군·국가 단위로 지우고 다시 넣어 재실행해도 중복이 생기지 않게 설계했습니다.
- **가공 파이프라인 재설계**: 언급 순서, 추천 순서, Top Pick, 답변 유형으로 분석 항목이 늘어나면서, 규칙과 기준 리스트로 먼저 판단하고 규칙으로 정할 수 없는 부분만 LLM이 판단하도록 단계를 다시 설계했습니다. 결과는 캐시해 재실행 비용을 줄였습니다.
- **데이터 정합성 검증**: 키워드 리스트와 수집 데이터를 양방향으로 대조하고, YouTube 링크의 채널 매핑 누락, 컬럼 순서, 국가 × 플랫폼별 행 분포를 점검해 검수 시트로 남깁니다.
- **기준 데이터 정교화**: 브랜드 언급 판정 키워드 리스트를 6개 제품군 × 15개 언어로 정교화하고, 답변 속 출처 제거 규칙의 예외 케이스를 정리해 기존 로직을 보강했습니다.

**성과**

- 한 제품군 기준 매주 22개국 약 13만 개 답변을 처리합니다.
- 수작업이던 다운로드부터 적재까지를 실행 한 번으로 바꿨습니다.
- 출처 제거 규칙 보강으로, 제품 모델이 하나 이상 잡히는 답변 비율이 64.2%에서 71.4%로 올랐습니다(하루치 약 15만 개 답변 기준).

**일하는 방식**

단계마다 입력, 출력, 예외 규칙, 중단 조건을 담은 설계 스펙을 직접 쓰고, 구현은 AI 코딩 도구로 합니다. 결과는 테스트, 변경 전후 전수 비교, 검수 샘플로 검증합니다.

> 고객사 데이터 보호를 위해 이 저장소의 이름과 예시 데이터는 모두 가상으로 바꿨습니다.
