# Ask Your Data — rebuild prompt

Paste everything below the line into Claude (or another capable coding model) to recreate the app from scratch as a single HTML file. The reference build is `ask-your-data.html` in this folder.

---

Build **Ask Your Data**: a single self-contained HTML page where you ask a question about a CSV in plain English (typed or spoken), a small coding model running in the browser writes one DuckDB SQL query, and DuckDB-WASM runs it in the same tab. Every answer shows the SQL that produced it, which you can edit and rerun. Audience: AI/ML engineers and PMs. The lesson is grounding and text-to-SQL with a small model: the numbers can't be invented, but the model can still misread the question, so the query is always on show.

## Hard constraints

- **One `.html` file** with inline CSS and JS (`<script type="module">`), opened from a static server or GitHub Pages. Not a hosted Claude artifact, because those block model weight downloads.
- **DuckDB-WASM 1.32.0**, loaded with the page from jsDelivr: `import("https://cdn.jsdelivr.net/npm/@duckdb/duckdb-wasm@1.32.0/+esm")`, `selectBundle(getJsDelivrBundles())`, a worker made from a Blob that calls `importScripts(bundle.mainWorker)`, `AsyncDuckDB` with `VoidLogger`, then `db.open({query: {castBigIntToDouble: true, castDecimalToDouble: true}})` so counts and sums come back as plain numbers.
- **SQL writer:** `onnx-community/Qwen2.5-Coder-1.5B-Instruct` (default, ~1.3 GB) or `onnx-community/Qwen2.5-Coder-3B-Instruct` (~2.4 GB, more accurate, about twice as slow), loaded by a button with Transformers.js 4.3.2 (`import("https://cdn.jsdelivr.net/npm/@huggingface/transformers@4.3.2")`), `AutoTokenizer` + `AutoModelForCausalLM`.
  - Backend: `webgpu/q4f16`, then `webgpu/q4`, then `wasm/int8`; without WebGPU, `wasm/int8` (~1.8 GB, slow). Tested in Chrome on an Apple GPU with 4.3.2: q4f16 writes sensible SQL on WebGPU; the 1.5B q4 file (1.9 GB) fails to create a session (`std::bad_alloc`) on both backends; on the CPU, q4f16 loads but fails on its first run.
  - After loading, generate one token as a warm-up, so a format that loads but can't run is caught at load time and the next one is tried.
  - Don't offer the 0.5B coder: on the test questions it got about 5 of 28 right and kept inventing columns.
  - Wrap downloads in a retry: on a network error, retry the same file up to 3 times with backoff, and never fall back to another format because of a network error.
  - Greedy decoding (`do_sample: false`), 320 new tokens, streamed into the answer card with `TextStreamer`.
- **Voice input (optional):** hold to talk, recording with MediaRecorder and transcribing with `Xenova/whisper-base.en`, loaded on first use.
- **Persistence:** the chosen model and dataset in `localStorage` (key `ask-your-data-v1`), with every read and write wrapped in try/catch.

## Data

- **Two built-in samples, generated in JS from a seeded PRNG (mulberry32)** so every visit gets the same rows, registered with `db.registerFileText` and loaded with `CREATE TABLE … AS SELECT * FROM read_csv(file, header = true, sample_size = -1)`:
  - `signups` (seed 42): one row per signup, Jan 1 to Jun 30, 2026, about 3,500 rows. Columns `user_id, signup_date, city, province, plan, channel, seats, monthly_revenue, churned`. Ten Canadian cities with weights (Toronto biggest), Free/Pro/Team plans, channels Search/Referral/Social/Podcast/Event. Volume grows over time and dips on weekends; a Podcast spike in May; an Event spike in Toronto in March; Referral brings more Team plans; Team has 2–25 seats at $9 a seat, Pro is $12, Free is $0; churn is highest on Free and on Social.
  - `incidents` (seed 7): one row per incident over the same dates. Columns `incident_id (INC-0001…), opened_at (timestamp), service, severity (SEV-1/2/3), minutes_to_resolve, root_cause, on_call, customer_impact`. More incidents and more deploy-caused ones on Fridays; capacity problems mostly on checkout and payments; on-call rotates weekly through six names; SEV-1 always has customer impact.
- **Your CSV:** a drop target over the whole page plus an "Open a CSV…" button. Register the file with `registerFileHandle(name, file, BROWSER_FILEREADER, true)`, name the table from the file name in snake_case, and load it the same way. The file never leaves the computer.
- **Rename columns** to plain snake_case on load (`"Total ($)"` → `total`, de-duplicated, prefixed if they start with a digit), because a small model writes `SUM(total($))` for a quoted name. Show the mapping under the column chips: "Renamed so the model can write them: …".
- **Profile each table** for the model: row count, then per column its type and a summary. For text, the values if there are 12 or fewer, otherwise the distinct count and three examples. For numbers, the min and max. For dates and timestamps, the range. Booleans say "true or false". If the table has a date column, add: "The data ends on {max}. For \"last week\" or \"last 30 days\", count back from DATE '{max}', not CURRENT_DATE." (An earlier wording, "treat it as today", made the model add `<= DATE '{max}'` filters to every query, which also dropped rows later on that day.)

## Writing and running the query

- **System prompt:** "You write DuckDB SQL for one table. Reply with one query in a ```sql block and nothing else." Rules: use only the listed columns, copying text values exactly; for "by X", "per X", "which X" or "who", select X first, GROUP BY it and select the number too; "top N", "most" or "highest" order DESC with LIMIT N (LIMIT 1 for "which"/"who"), "fastest", "lowest" or "least" order ASC; filter by date only when the question names a period; round with ROUND(x, 1). Then a line of DuckDB functions: `date_trunc('month', d)`, `dayname(d)`, `hour(ts)`, `quarter(d)`, `median(x)`, `DATE '…' - INTERVAL 7 DAY`, `COUNT(*) FILTER (WHERE …)`. (Without them the model reaches for MySQL's `DATE_SUB`, which DuckDB rejects.)
- **Four worked examples** as earlier chat turns, on a made-up `orders` table (order_date, store, product, amount, refunded) so the model sees DuckDB idioms without the real answers: revenue by store in the last 30 days, the product with the highest refund rate (`COUNT(*) FILTER`), orders per week (`date_trunc`), orders on weekends (`dayname`).
- **User message:** the profile, a blank line, then `Question: {question}`.
- **Extract** the SQL from the ```sql block (or from the first SELECT/WITH), cut at the first semicolon outside a string literal.
- **Read-only check** before anything runs: after blanking string literals and comments, the query must start with SELECT or WITH, be a single statement, and contain none of insert, update, delete, drop, create, alter, copy, attach, detach, install, load, pragma, set, export, import, call, checkpoint, vacuum, truncate; no `read_*`, `glob`, `parquet_scan`, `csv_scan`, `sniff_csv` or `query_table` calls; no URLs (`http(s)://`, `s3://` and so on) and no string literal used as a table. A refused query says why and never runs.
- **One retry:** if DuckDB returns an error, send the failed query and the error back to the model ("DuckDB returned an error: … Reply with a corrected query.") once. Show the failed first try and its error, marked with a red rule, above the fixed query.

## UI

- **Header:** a three-bar icon and "Ask Your Data", with the tagline "Ask a question about a spreadsheet. A small model writes the SQL and DuckDB runs it, both in this tab…".
- **Data card:** dataset select (two samples, plus "Your CSV" once one is loaded), the dataset name and row count, column chips (name + type, the summary as a tooltip), "Show first rows" (a 5-row table), and the drop zone.
- **Ask card:** a large question input, Ask, Hold to talk, and example chips in two rows: "Try" (questions the 1.5B gets right) and "Harder" (dashed, questions it gets wrong in an instructive way). Signups: Try "How many signups were there in total?", "Signups by city last week, top five", "Which channel brought in the most Team plan revenue?", "Signups per month"; Harder "How many Event signups were in Toronto in March?" (it drops the Event filter), "Which city grew the most from Q1 to Q2?". Incidents: Try "Which service had the most SEV-1 incidents?", "Average minutes to resolve by severity", "Which day of the week has the most deploy incidents?", "Who resolved incidents fastest on average?"; Harder "What percentage of incidents had customer impact?" (it answers 100%, because its WHERE filter also shrinks the denominator), "How many incidents happened before 9 a.m. or after 6 p.m.?". "Write SQL yourself" opens an answer card with an editor and works without the model.
- **Answer cards, newest first:** the question; a meta line (dataset, model, backend, seconds to write it); the SQL box with keyword highlighting, a badge ("written by Qwen2.5-Coder-1.5B", "fixed on 2nd try", or "written by you"), Edit SQL / Run (Cmd/Ctrl+Enter) / Copy; then the result:
  - a single value as a big number with its column name; one row of a label and a number as the label in big type ("Friday") with "deploy_incidents: 44" under it;
  - one label column and one number column (2–40 rows) as HTML bars, or an SVG line chart when the label is a date or period (month starts labelled "Jan 2026"), drawn at the card's width and redrawn on resize; colours are CSS variables so charts follow a theme change; any other shape as a table (first 200 rows);
  - a provenance line: "From the query above, run by DuckDB on N rows in this tab · rows back · ms".
- If the retry produces the same query, say "Its second try was the same query."
- **Side rail:** Model (select, Load, progress bar, status); "What the model sees" (the exact profile text, with "This profile, a few rules and four worked examples on a made-up table. It never sees the rows. DuckDB reads those."); "Under the hood · last question" (raw reply, extracted SQL, check result, error or timing, for each try); How it works.
- **Design:** a light analyst-notebook palette: `--bg #f1f4f6`, `--card #fff`, `--ink #142029`, `--muted #5a6872`, `--line #d6dde3`, `--data #0d7f86` (teal accent), SQL keywords `#8a4fd0`, strings `#a6610a`, with a dark override. Fonts: Space Grotesk (display), Inter (body), IBM Plex Mono (SQL and data). Main column plus a 340px rail. Below 980px, one column ordered data, model, ask, answers, then the rest, so the Load button isn't below every answer.

## Verify before handing over

- The read-only check accepts plain SELECT and WITH queries (including `REPLACE()` and a string containing a semicolon) and refuses DROP, two statements, `read_csv`, a URL in a string, COPY, `glob` and INSTALL.
- Both samples load with the expected columns and types, and counts and sums come back as numbers, dates as `YYYY-MM-DD`.
- In a real browser, load the model and ask every example chip plus held-out questions. Compare each answer with a hand-written query, and keep the "Harder" chips for questions the model actually gets wrong. (Reference result for the build in this folder: 1.5B 22/28, 3B 24/28, 0.5B about 5/28.)
- Load a CSV with awkward headers (`Order Date`, `Total ($)`) and check that the rename works and "Total sales by store" answers correctly.
- Take screenshots at desktop and phone widths, in light and dark.
