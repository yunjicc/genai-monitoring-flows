# Steps 1–2 · Collect and Load — Flatten Platform Exports

[← Overview](../README.md) · Runnable version: [geo-weekly-ingestion](https://github.com/yunjicc/geo-weekly-ingestion)

**Goal:** turn the monitoring platform's nested JSON exports (one file per product line × country) into flat tables in the data warehouse every week.

## Flow

```mermaid
flowchart LR
    A["Platform dashboard"] -- "browser automation<br/>product line → date → country" --> B["JSON per country"]
    B --> C[("Cloud storage<br/>product / week folders")]
    C -- "one file at a time" --> D["Flatten<br/>question → answers → sources"]
    D --> E["Answer × source table<br/>(answers with no source kept as 1 row)"]
    D --> F["Answer URL table<br/>1 row per answer, sources in original order"]
    E & F --> G["Delete that date · product line · country<br/>then insert"]
    G --> H["Check: missing product line × country,<br/>sources per AI engine"]
```

## Design decisions

- **Delete, then insert, per file.** Re-running a week replaces it, and one missing country can be reloaded alone.
- **Release memory after each file.** Country files are hundreds of MB; only counters are kept between files.
- **Keep answers that cite nothing.** Otherwise the answer count would quietly shrink.
- **A second table keeps the original source order.** The answer × source table loses the order in which sources appeared; the answer URL table keeps it for the `url_list` column in step 4.
- **Read renamed fields with a fallback.** The platform once renamed a field; the loader reads the new name first and the old one if it is missing.

Details, production incidents and a runnable demo are in [geo-weekly-ingestion](https://github.com/yunjicc/geo-weekly-ingestion).
