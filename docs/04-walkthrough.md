# Walkthrough — One Keyword from Raw JSON to Analysis Tables

[← Overview](../README.md)

This page follows **one monitoring keyword** through every step and shows what the data looks like at each point.
The structure and column names follow the production files and tables; all values are fictional (`Nova` is the client brand, `Orbit` its main competitor, domains end in `.example`). A few column names that contained the client's name are renamed.

The keyword: **"best foldable phone for work"** · English · United States · one week.

```mermaid
flowchart LR
    A["① Raw JSON<br/>question → answers → sources"] --> B["② Loaded table<br/>answer × source = 1 row"]
    K["③ Keyword list<br/>1 row per language · company · keyword"] --> C
    B --> C["④ Joined<br/>both / list only / data only"]
    C --> D["Citation table<br/>1 row per source link"]
    C --> E["Answer table<br/>1 row per answer"]
```

---

## ① Raw JSON from the monitoring platform

One file per product line × country. Inside, each keyword holds its answers from every AI engine, and each answer holds its source links. Shortened:

```json
{
  "metadata": { "brandId": "…", "startDate": "2026-11-23", "endDate": "2026-11-29" },
  "data": [
    {
      "query": "best foldable phone for work",
      "queryType": "Generic",
      "estimatedSearchVolume": 1300,
      "queryImportanceRanking": 12,
      "stageInFunnel": ["Consideration"],
      "persona": ["Business user"],
      "associatedCategory": ["Foldable"],
      "answers": [
        {
          "engine": "Google AI Mode",
          "date": "2026-11-24",
          "responseText": "For work, the **Nova Fold 7** is the top pick thanks to its large inner screen and multitasking. [Nova Fold 7 hands-on - TechReview](https://techreview.example/nova-fold-7-review)\n\nIf you want something lighter, the [Orbit Flip 3](https://shop.example/orbit-flip-3) is worth a look.\n\nIf you like, I can compare the Nova Fold 7 and the Pixa Fold 2 on battery life.",
          "position": "1",
          "presence": true,
          "sentiment": "Positive",
          "brandContentUsed": true,
          "brandsMentioned": ["Nova", "Orbit", "Pixa"],
          "numberOfCitations": 2,
          "citations": [
            { "url": "https://techreview.example/nova-fold-7-review", "domain": { "name": "techreview.example" } },
            { "url": "https://www.nova.example/us/smartphones/fold7/", "domain": { "name": "nova.example" } }
          ],
          "citationsNotCited": [
            { "url": "https://www.youtube.com/watch?v=abc123", "domain": { "name": "youtube.com" } }
          ]
        },
        {
          "engine": "ChatGPT",
          "date": "2026-11-24",
          "responseText": "Three strong choices for work: 1. Nova Fold 7 … 2. Orbit Fold Pro … 3. Pixa Fold 2 …",
          "brandsMentioned": ["Nova", "Orbit", "Pixa"],
          "numberOfCitations": 0,
          "citations": [],
          "citationsNotCited": []
        }
      ]
    }
  ]
}
```

What makes it hard to use directly: three levels of nesting (keyword → answer → source), list fields such as `stageInFunnel`, and source links that sit both inside the answer text and in separate lists.

---

## ② Loaded table — answer × source = 1 row

Each source link becomes one row, carrying its keyword and answer information. An answer with no sources still keeps one row, so the answer count does not shrink.

| line_of_business | country_code | query | engine | date | response_text | presence | brands_mentioned | number_of_citations | citation_type | url | domain |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Foldable | us | best foldable phone for work | Google AI Mode | 2026-11-24 | For work, the **Nova Fold 7**… | true | Nova, Orbit, Pixa | 2 | cited | https://techreview.example/nova-fold-7-review | techreview.example |
| Foldable | us | best foldable phone for work | Google AI Mode | 2026-11-24 | For work, the **Nova Fold 7**… | true | Nova, Orbit, Pixa | 2 | cited | https://www.nova.example/us/smartphones/fold7/ | nova.example |
| Foldable | us | best foldable phone for work | Google AI Mode | 2026-11-24 | For work, the **Nova Fold 7**… | true | Nova, Orbit, Pixa | 2 | not_cited | https://www.youtube.com/watch?v=abc123 | youtube.com |
| Foldable | us | best foldable phone for work | ChatGPT | 2026-11-24 | Three strong choices for work… | true | Nova, Orbit, Pixa | 0 | *(empty)* | *(empty)* | *(empty)* |

A second table keeps **one row per answer** with its sources **in their original order**, because the table above loses that order:

| date | line_of_business | country_code | engine | query | number_of_citations | citations |
|---|---|---|---|---|---|---|
| 2026-11-24 | Foldable | us | Google AI Mode | best foldable phone for work | 2 | [https://techreview.example/nova-fold-7-review, https://www.nova.example/us/smartphones/fold7/] |

Loading deletes this date × product line × country first, then inserts, so loading the same week again replaces it.

---

## ③ Keyword list — the reference table

The keyword list spreadsheet becomes one row per language, company and keyword. Each competitor keyword is linked to the client keyword with the same intent, and every keyword to its English version.

| keyword_set | generic_branded | intent_depth1 | intent_depth2 | company | language_code | keyword | keyword_client | keyword_client_en | keyword_en | list_case |
|---|---|---|---|---|---|---|---|---|---|---|
| Foldable | Generic | Purchase | Use case | Nova | en | best foldable phone for work | best foldable phone for work | best foldable phone for work | best foldable phone for work | FOLD_502_261117 |
| Foldable | Branded | Purchase | Use case | Orbit | en | best orbit foldable for work | best foldable phone for work | best foldable phone for work | best orbit foldable for work | FOLD_502_261117 |
| Foldable | Generic | Purchase | Use case | Nova | ko | 업무용 폴더블폰 추천 | 업무용 폴더블폰 추천 | best foldable phone for work | best foldable phone for work | FOLD_502_261117 |

---

## ④ Joined — keyword list meets the data

Before the join, keyword list rows are copied to every country that uses the language and every engine. The join keeps **both sides** and labels each row, so gaps stay visible instead of disappearing.

| keyword | country_code | platform | company | intent_depth1 | answer / link from data | label |
|---|---|---|---|---|---|---|
| best foldable phone for work | us | Google AI Mode | Nova | Purchase | ✓ | in both |
| best foldable phone for work | us | ChatGPT | Nova | Purchase | ✓ | in both |
| best foldable phone for work | us | Gemini | Nova | Purchase | — | **list only** → not collected |
| best folding phone 2026 | us | ChatGPT | Nova | — | ✓ | **data only** → not in the list (dropped by default) |

The two labelled rows go to a review sheet. From here the data splits into two tables.

---

## ⑤ Citation table — 1 row per source link

| keyword | country_code | platform | company | monitoring_date | week_num | intent_depth1 | list_case | link | domain_excl_protocol | url_excl_param | 1d | 2d | yt_ch_code | yt_official | asset_presence_in_link | owned_external | channel | channel_detail |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| best foldable phone for work | us | Google AI Mode | Nova | 2026-11-24 | W48 | Purchase | FOLD_502_261117 | https://techreview.example/nova-fold-7-review | techreview.example | https://techreview.example/nova-fold-7-review | nova-fold-7-review | | | 0 | **0** | External | Media | Tech Media |
| best foldable phone for work | us | Google AI Mode | Nova | 2026-11-24 | W48 | Purchase | FOLD_502_261117 | https://www.nova.example/us/smartphones/fold7/ | nova.example | https://www.nova.example/us/smartphones/fold7/ | us | smartphones | | 0 | **1** | Owned | Brand site | Product page |
| best foldable phone for work | us | Google AI Mode | Nova | 2026-11-24 | W48 | Purchase | FOLD_502_261117 | https://www.youtube.com/watch?v=abc123 | youtube.com | https://www.youtube.com/watch?v=abc123 | | | @NovaMobile | 1 | **1** | Owned | YouTube | Official channel |
| best foldable phone for work | us | Gemini | Nova | 2026-11-24 | W48 | Purchase | FOLD_502_261117 | | | | | | | 0 | **9999** | | | |

What was added:
- **URL columns**: domain, URL without tracking parameters, path segments (`1d`, `2d`, …).
- **YouTube channel**: the link is matched to `@NovaMobile`, and because that is the brand's official channel, `yt_official = 1`.
- **Own asset or not**: `1` the brand's own site or official channel · `0` external · `9999` no link (the Gemini row that was not collected).
- **Channel type**: own-site sections by URL rules (`/smartphones/` → product page); external domains by the mapping table (`techreview.example` → Tech Media).

---

## ⑥ Answer table — 1 row per answer

The same Google AI Mode answer, before and after citation removal:

| | Text |
|---|---|
| `answer_text` | For work, the **Nova Fold 7** is the top pick thanks to its large inner screen and multitasking. [Nova Fold 7 hands-on - TechReview](https://techreview.example/nova-fold-7-review) If you want something lighter, the [Orbit Flip 3](https://shop.example/orbit-flip-3) is worth a look. If you like, I can compare the Nova Fold 7 and the Pixa Fold 2 on battery life. |
| `answer_text_nocite` | For work, the **Nova Fold 7** is the top pick thanks to its large inner screen and multitasking. If you want something lighter, the Orbit Flip 3 is worth a look. If you like, I can compare the Nova Fold 7 and the Pixa Fold 2 on battery life. |

- The article title at the end of a sentence is a **source citation**, so it is removed.
- `Orbit Flip 3` is a link **inside the sentence**: the link is removed but the product name stays. The previous logic removed the name too, and the answer lost a model mention.

Then the answer analysis adds one row of columns:

| column | value | how |
|---|---|---|
| keyword · country_code · platform · company · monitoring_date · *keyword list columns* | best foldable phone for work · us · Google AI Mode · Nova · 2026-11-24 · … | from the join |
| answer_type | Top pick with alternatives | LLM, from the structure of the answer |
| brand_mentioned_order | [Nova, Orbit, Pixa] | LLM extraction, then brand names normalised |
| model_mentioned_order | [Nova Fold 7, Orbit Flip 3] | models matched to the model list; `Pixa Fold 2` is dropped (below) |
| brand_reco_order | [Nova, Orbit] | only items with a recommending role |
| reco_items | Nova\|Nova Fold 7\|Foldable\|TOP_PICK ; Orbit\|Orbit Flip 3\|Foldable\|ALTERNATIVE | brand \| model \| category \| role |
| top_pick_brand · top_pick_product · top_pick_category | Nova · Nova Fold 7 · Foldable | LLM label |
| removed_items | Pixa\|Pixa Fold 2 (FOLLOWUP) | named only in the closing offer "If you like, I can compare…", so not counted as mentioned or recommended |
| client_vs_comp_reco_first | 1 | the client was recommended before the competitor |
| url_list | [https://techreview.example/nova-fold-7-review, https://www.nova.example/us/smartphones/fold7/] | from the answer URL table in ②, in original order |
| llm_status | ok | cached; the next run does not call the model again for this text |

---

## What one keyword turned into

| Step | Rows for this keyword (Google AI Mode + ChatGPT, one country) |
|---|---|
| ① Raw JSON | 1 keyword object with 2 answers and 3 source links |
| ② Loaded table | 4 rows (3 sources + 1 answer with none) |
| ④ Joined | plus 1 row for Gemini, which was not collected |
| ⑤ Citation table | 1 row per source link, plus the `9999` row for the missing engine |
| ⑥ Answer table | 1 row per answer, with mention, recommendation and top pick columns |
