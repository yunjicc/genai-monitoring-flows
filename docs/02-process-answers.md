# Step 4 · Process — From Raw Answers to Two Analysis Tables

[← Overview](../README.md)

**Goal:** every week, join the collected answers to the keyword list and produce two tables in the data warehouse:

- **Citation table** — one row per source link an AI answer cited: domain and path, whether the link is the brand's own site or official channel, and which kind of channel it is.
- **Answer table** — one row per answer: the answer text without citations, and which brands and models were mentioned and recommended, in what order, and which one was the top pick.

Scale for one product line in one week: about 130,000 answers across 22 countries and several AI engines.

## Flow

```mermaid
flowchart TD
    CFG["Run settings<br/>dates · keyword list version · source<br/>countries and engines (or detect from data)"] --> S
    S{"Source"} -- "monitoring platform" --> L1["Flattened platform table"]
    S -- "own collection" --> L2["Raw link + answer tables"]
    L1 & L2 --> V["Checks on load<br/>rows per country × engine<br/>keywords per language × company<br/>duplicate links"]
    KW[("Keyword list<br/>from step 3")] --> X
    V --> X["Outer join with keyword list<br/>keywords normalised first"]
    X --> U["Review sheet<br/>keyword only in list = not collected<br/>keyword only in data = not in list"]

    X --> C1["Citation branch"]
    C1 --> C2["Link columns<br/>link count · AI Overview shown or not<br/>domain · URL without parameters · path levels"]
    C2 --> C3["YouTube link → channel<br/>channel table + manual fixes<br/>official channel or not"]
    C3 --> C4["Own asset or not<br/>1 own site or official channel<br/>0 external · 9999 no link"]
    C4 --> C5["Channel type<br/>own-site sections by URL rules<br/>external domains by mapping table → LLM for unknown"]
    C5 --> G1{"Column gate"}
    G1 --> W1[("Citation table")]

    X --> A1["Answer branch"]
    A1 --> A2["One answer per question<br/>duplicates logged, first kept"]
    A2 --> A3["Remove citations<br/>platform rules → LLM for ambiguous links"]
    A3 --> A4["Answer analysis (LLM)<br/>see below"]
    A4 --> A5["url_list<br/>sources in original order"]
    A5 --> G2{"Column gate"}
    G2 --> W2[("Answer table")]
```

The source switch only changes how data is read and joined. Everything after the join is shared code, so a fix applies to both sources.

## Checks built into this step

The keyword list and YouTube checks happen here, as part of processing. They write review sheets and warnings so the run can finish, and the sheets are reviewed before the numbers are reported. (A stricter version that stops the run on any mismatch is in [geo-precheck-pipeline](https://github.com/yunjicc/geo-precheck-pipeline).)

| When | Check | Output |
|---|---|---|
| Settings | Countries and engines set to `auto` are read from what was actually collected for that keyword list version; zero rows stops the run and lists the dates that do exist | Printed scope |
| After loading | Rows per country and per country × engine; keyword count per language and company | Printed summary |
| After loading | The same link twice for one question, engine and date | List of affected keywords |
| At the join | The join keeps both sides and labels every row: **in both**, **keyword list only** (not collected) or **data only** (not in the list). Data-only rows are dropped by default | `unmatched_kw` review sheet |
| Citation branch | YouTube links matching none of the 11 known URL shapes; YouTube links with no channel; external domains with no channel mapping | Review sheets and warnings |
| Citation branch | One domain mapped to two channel types in the same week and company; share of external links left as "Others"; own vs external share per country | Printed check |
| Before loading | Duplicate column names stop the load; column order is fixed and checked again; optionally a person types `y` | Load or stop |

It stops outright only on inputs it cannot work with: an empty keyword list, missing join columns, a language that maps to no country, or an unknown setting.

## Citation branch

| Stage | What is added |
|---|---|
| Link columns | Links per answer; whether a Google AI Overview was shown at all (`0` / `1` / `9999`); domain; URL without tracking parameters; first to fifth path segments |
| YouTube | Each YouTube link cleaned to one of 11 URL shapes and joined to a channel table; manual fixes from a mapping file; flag for the brand's official channel |
| Own asset | `1` if the link points to the brand's own site or official channel, `0` if external, `9999` if there was no link or no AI Overview. Where `9999` and `1/0` both appear for the same question, the `9999` row is removed |
| Channel type | Sections of the brand's own site (product pages, store, support, newsroom…) by ordered URL rules. External domains by a mapping table; domains still unknown can be classified by an LLM, which also updates the table. A competitor's own site cited in the client's answers is relabelled as "other hardware brand" |
| Hierarchy | Detailed channel → mapped channel → channel → own or external |

The external-channel mapping is kept as a shared spreadsheet in cloud storage. Each run downloads it first, and when the LLM adds new domains the updated table is uploaded back, so people can review and edit it without touching code.

## Answer analysis (LLM steps)

```mermaid
flowchart LR
    T["Answer text<br/>without citations"] --> X["Extract mentions<br/>in order of first appearance,<br/>each with role and rank"]
    T --> Y["Answer type<br/>structure of the answer,<br/>e.g. a flat list of picks"]
    X --> N["Normalise<br/>brand spellings · sub-brands → parent<br/>model names → model list"]
    N --> R["Reclassify leftovers<br/>model list first, LLM only for the rest<br/>drop off-category products"]
    R --> F["Drop follow-up examples<br/>products only named in the closing offer"]
    F & Y --> M["Merge to 1 row per answer"]
```

| Step | Decided by | Why |
|---|---|---|
| Extract mentions | LLM | Roles like *recommended*, *alternative* or *compared* depend on sentence meaning |
| Answer type | LLM, in parallel with extraction | Looks only at structure, so it does not need the extraction result |
| Normalise brands and models | Rules and reference lists | Same input should always give the same answer; no cost |
| Category of unmatched items | Model list first, LLM only for what is left, one call per answer | Most items are settled without a call |
| Follow-up examples | Candidates by position, LLM only for answers that have candidates | "If you like, I can compare X, Y and Z" names products that were not recommended |
| Top pick | LLM label, with a fixed fallback order if missing | Every answer gets a top pick by the same rule |

Answers with no text (not collected, or keyword-only rows) are not sent to the LLM; they get default values. The same steps run for different product scopes (phones, notebooks, and a reputation and security question set), switched by one setting that changes the prompts and reference lists.

Main output columns: brand recommendation order (overall and per category), top pick brand and model, brands and models in mention order, whether the client or the competitor was recommended first, and the answer type.

## Design decisions

**① One run file, one switch for the source.** The pipeline used to be a notebook of more than a hundred cells. It now runs from one configuration block: dates, keyword list version, tables, and which source to read. Each run writes its files to its own folder named after the keyword list version (and week).

**② Outer join, so gaps stay visible.** Keywords that were not collected stay in the table as rows without data, instead of disappearing, so a missing country or engine shows up as a gap rather than a smaller number.

**③ Output columns are built from the keyword list.** The keyword list's own columns are carried through in their warehouse order, so adding or renaming a keyword list column needs no code change.

**④ A gate before every load, and loads replace exact dates.** The date (and an optional country filter) is deleted and re-inserted, so other weeks are never touched; rate-limited writes are retried.

**⑤ LLM cost is controlled by design.**
- Every LLM step has its own on/off switch, and turning it off still produces a valid table.
- Results are cached by input, shared across runs. A re-run only calls the model for answers whose text changed.
- Failures (rate limits, no credit) are not cached, so fixing the cause and re-running retries only the failed rows.
- Requests ramp up slowly in the first minute, and progress estimates count only real calls.

**⑥ Citation removal is a versioned package.** The rules live in their own repository and are installed as a package. Each run can either update to the latest rules or stay on the installed version, because a rule change can alter most answers on one engine and therefore the LLM cost of the next run. A run can also skip citation removal and analyse the raw text, written to a separate folder for comparison.

**⑦ Duplicate answers are logged, not hidden.** When the platform returns two answers for the same question on the same day, the first is kept and the pairs are written to a sheet for review.

## Tests and reviews

- Unit checks on URL parsing (path segments, removing tracking parameters).
- Regression check after refactoring: the same month's output before and after, compared row for row.
- Review workbooks for the LLM steps (extraction, citation judgments) so a person can check samples.
