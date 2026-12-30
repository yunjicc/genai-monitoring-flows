# GenAI Answer Monitoring — How the Data Flows

> **How answers from generative AI systems become analysis-ready tables, step by step.**
> I built these pipelines as a data engineering intern on a GEO (Generative Engine Optimization) monitoring team. They collect answers to consumer-style questions from ChatGPT, Gemini, Google AI Mode and others, then measure which brands are mentioned and recommended, in which order, and with which sources.

**How to read this repository:** this page shows the whole flow and the design decisions. Three of the steps also have runnable code with fictional data in their own repositories, linked in the *Code* column below. · [한국어](README.ko.md)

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
