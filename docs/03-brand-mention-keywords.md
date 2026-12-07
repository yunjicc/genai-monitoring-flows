# Reference · Brand Mention Keyword List

[← Overview](../README.md)

**Goal:** build the keyword list that decides whether an AI answer mentions a given brand's product in a given product category, so that mention and visibility counts mean the same thing in every language.

| Scope | |
|---|---|
| Product categories | 6 — regular phones, foldable phones, budget phones, smartwatches, earbuds, tablets |
| Languages | 15 |
| Keyword types | 3 — model patterns, brand names, brand + product nouns |
| Delivered list (v2.5) | 48,172 rows |
| Answer corpus used for checks | up to about 1.7 million answers for one category |

## Inputs

1. **Model list by competitor** — brand, parent brand, product line, model, flagship or mass tier.
2. **Answer corpus** — past AI answers in the warehouse, in two tracks: a large one (many engines and languages) and a small one (few languages, some engines missing).

## Flow

```mermaid
flowchart TD
    M[("Model list")] --> S1["S1 · English patterns<br/>common prefix per product line"]
    Q["Requirement table<br/>brand + product nouns"] --> S1
    S1 --> S2["S2 · 15 languages<br/>transliteration and translation"]
    S2 --> G0{"Corpus load gate"}
    K[("Answer corpus")] --> G0
    G0 --> S3["S3 · Corpus correction<br/>M1: spelling variants missed<br/>M2: new brand + noun combinations"]
    S3 --> V["Measure recall gain<br/>before vs after, same run"]
    V --> S4["S4 · False-positive audit<br/>brand-only keywords, judged by LLM"]
    S4 --> D["Finalise status<br/>active · provisional · excluded"]
    D --> G1{"Delivery gate<br/>12 checks"}
    G1 --> OUT[("Keyword list<br/>+ matcher specification")]
```

## The three keyword types

| Type | Catches | Comes from | How it is decided |
|---|---|---|---|
| A · Model pattern | a specific model family, e.g. `Orbit 10` | model names | keyword match |
| B · Brand name | the brand alone, e.g. `Nova` | brand names | always judged by LLM, then audited |
| C · Brand + product noun | e.g. `Nova watch`, `Orbit tablet` | a requirement table plus corpus mining | keyword match, LLM where the tier is unclear |

Each type has a different source, so the same step cannot be applied to all of them. That was the starting point of the design.

## Design decisions

**① Patterns come from model names, with five known ways to break.** The longest common prefix of a product line's models is the starting pattern. It breaks in predictable ways, each with its own fix:

| Breaks when | Fix |
|---|---|
| the prefix stops in the middle of a word | step back one word |
| the prefix shrinks to the brand name alone | require a number after it |
| it also catches another category's model (`Orbit 10` vs `Orbit 10 Fold`) | words that must not follow, within 1 to 3 words |
| some models are not covered | repeat on the leftovers |
| the tier word sits at the end (`Lite`, `SE`) | words that must follow |

**② Brand names alone are never trusted blindly.** Many brand names are also common words in some language (for example `vivo` means *alive* in Spanish and Portuguese, `poco` means *little*, `nothing` and `final` are English words), or mean more than the category (a brand that sells TVs and chips, a store that sells tablets). Brand-only matches are always judged by an LLM and audited per category, brand and language.

**③ The audit stops early when the answer is already clear.** The question per cell is only whether the false-positive rate is above or below 30%. Samples are read 20 at a time, and a cell stops as soon as the 95% confidence interval (Clopper–Pearson) is entirely on one side of the line.
Result: 841 cells, 60,951 planned judgments reduced to 31,956 (52.4%), 79% of cells stopped early, 0 call errors, 22 minutes.

**④ Small samples are labelled, not excluded.** Brands with fewer than 20 matches are kept as `provisional`, and brands with zero matches are never excluded, because excluding them would hide them forever once they start to appear.

**⑤ Judgments are made per language.** The same brand can be safe in English and unsafe in Spanish, so the unit of decision is category × brand × language (2,805 cells).

**⑥ Recall gains are measured inside one run.** The corpus grows by hundreds of thousands of answers a day, so before/after numbers from different days would mix keyword changes with data growth.

**⑦ The list ships with a specification for the matcher.** Columns such as "words that must not follow" only work if the program that reads the list honours them, so the expected matcher behaviour is part of the deliverable.

**⑧ Two paths for updates.** New models in existing categories are added incrementally in about 4 minutes. A new category or brand goes through the full pipeline, because brand-only keywords need a fresh audit.

## Delivery gate

The list is written only if all checks pass, for example: no missing status, every brand-only row judged by LLM and carrying its audit basis, exclusions only on brand-only rows with a real example of the false positive, every category × language combination present (90/90), and only the current version in the delivery folder.
