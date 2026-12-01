# Page by Voice — rebuild prompt

Paste everything below the line into Claude (or another capable coding model) to recreate the experiment from scratch as a single HTML file. The reference build is `page-by-voice.html` in this folder.

---

Build **Page by Voice**: a single self-contained HTML page with a made-up web app on the left (a support-ticket dashboard in a browser frame) and an assistant on the right. A scanner turns the dashboard's own labelled controls into tool definitions. You type or say a request, a small model running in the browser picks tool calls, the page checks each call against its own controls, shows it, and runs it (after you click Run, by default). A test bench measures accuracy and speed as the tool list grows from 7 to 30. Audience: AI/ML engineers and PMs. The lesson is how browser agents work (a UI turned into a tool list, the idea behind proposals like WebMCP), what more tools cost, and why the page, not the model, should have the last word.

## Hard constraints

- **One `.html` file** with inline CSS and JS (`<script type="module">`), opened from a static server or GitHub Pages. Not a hosted Claude artifact, because those block model weight downloads.
- **Transformers.js 4.3.2** via `import("https://cdn.jsdelivr.net/npm/@huggingface/transformers@4.3.2")`, `AutoTokenizer` + `AutoModelForCausalLM`.
- **Models:** `onnx-community/Qwen2.5-Coder-1.5B-Instruct` (default, ~1.3 GB in q4f16, shared with Ask Your Data) or `onnx-community/Qwen3-0.6B-ONNX` (~570 MB, faster, less accurate). Backend `webgpu/q4f16`, falling back to `wasm/int8`; generate one token after loading so a format that loads but can't run is caught. Pass `enable_thinking: false` to the chat template (Qwen3).
  - Tested and rejected: Qwen2.5 1.5B Instruct in q4f16 outputs "Show!!!!!!…" on Apple GPUs; Qwen3 1.7B fails to create a session (`std::bad_alloc`).
- **Voice (optional):** hold to talk, MediaRecorder, `Xenova/whisper-base.en` loaded on first use; the transcript is submitted as the request.
- **Persistence:** model, tool scope and the confirm toggle in `localStorage` (key `page-by-voice-v1`), every read and write in try/catch.

## The dashboard ("Northwind Support", made up)

- 42 tickets from a seeded PRNG (mulberry32, seed 11): id `T-2400…`, title from 16 support-ticket templates, customer from 15 small-business names, province (Alberta, British Columbia, Manitoba, Nova Scotia, Ontario, Quebec), priority (High, Medium, Low), status (Open, Pending, Closed), opened date within 120 days of 2026-11-30, assigned-to-me flag.
- **Main controls** (`data-tool-scope="main"`): "Search tickets" text box (every word must appear in title or customer, plural "s" ignored); Province, Priority and Sort dropdowns (Sort: Newest first, Oldest first, Highest priority first, Customer A–Z); a "Status" button group (`role="group"`, Open default, Pending, Closed, All); "Reset filters"; and the ticket list (`data-tool-rows="ticket"`) with a numbered "Open" button per row that shows the ticket in a detail box.
- **Actions toolbar** (`data-tool-scope="actions"`): Select all checkbox, Assign to me, Escalate, Archive, Mark as spam, Merge, Export CSV, and an "Opened" date-range dropdown.
- **Settings** (`data-tool-scope="settings"`, a collapsed details): Dark mode switch (themes the dashboard), Row density, Language, Email and Desktop notifications, Rows per page (10 default), Time zone, Keyboard shortcuts, Auto-refresh, "Only tickets assigned to me" switch, Refresh now, Help, Send feedback, Copy link to this view, Print. Buttons that don't change the view show a small "(demo)" toast inside the dashboard.
- The search box has `title="Finds tickets whose title or customer contains these words. For province, priority or status, use those controls instead."` and the status group `title="Which tickets to show by status. All includes closed tickets."`.

## The page describes its own tools

Walk the controls inside the chosen scopes and build one tool per labelled control, nothing hand-written per tool (append a control's `title` to its description):

- text input → `snake(label)` ("search_tickets"), `{text}`, "Type into the "Search tickets" box."
- select → `set_snake(label)`, one string argument named after the label with `enum` = option texts, "Choose an option in the "…" dropdown."
- `role="group"` → `set_snake(label)` with the buttons' texts as the enum.
- checkbox → `toggle_snake(label)`; button → `click_snake(text)`.
- `data-tool-rows` → `open_ticket({row: integer})`, "Click "Open" on a row… counting from the top (1 is the first row)."

That gives 7 tools (main), 15 (+ actions) and 30 (the whole page). Show the names as chips (dashed for actions, dotted for settings), a scope dropdown, and the JSON definitions in a details block.

## A request

1. Chat template with `tools` (the definitions above) and system prompt: "You control a support-ticket web page by calling its tools. Call the tool or tools that do what the user asks. Use only the tools listed, with argument values copied exactly from their options." Greedy, 160 new tokens.
2. **Parse** every JSON object with a `"name"` (inside `<tool_call>` tags, a ```json block, or bare); arguments from `arguments` or `parameters`. The Coder model often uses a ```json block instead of the tags.
3. **Check each call against the page:**
   - Unknown tool → refuse ("isn't a control on this page").
   - Missing argument → refuse. If the model named the argument differently and gave only one, use it.
   - Enum: exact (case-insensitive) match, or a single option that it clearly means (prefix of 2+ letters, initials like "BC" → British Columbia, or containment of 4+ letters) → accept and note "read "BC" as "British Columbia""; otherwise refuse, listing the options.
   - Row: must be 1 to the number of rows showing.
   - Text: refuse if it contains another control's option as a whole word (ignoring "All …"/"Any …" options), naming it: ""Ontario" is an option of set_province and "High" is an option of set_priority, so use those tools instead of typing it".
4. **One retry** if nothing was called or anything was refused: add the reply and "The page refused that: {reasons}. Call the tools again for everything in my request, using only the tools listed and the exact option values."
5. **Show each call** as `name(arg: "value")` with "✓ Checked against the page" (amber when repaired) or "✗ Refused: … Nothing ran." With "Ask before running each action" on (default), the target control flashes and the call waits for Run or Skip; off, valid calls run at once. Running sets the value and dispatches `change`/`input`, or clicks; the control flashes (yellow outline). Show the retry reason, and the raw reply in a details block.

## Test bench

16 requests with expected calls (e.g. "Show me tickets from Ontario" → `set_province(Ontario)`; "Filter to Quebec and sort oldest first" → two calls; "Just BC please" → British Columbia; "Show everything, including closed" → `set_status(All)`; "Put the most urgent at the top" → `set_sort(Highest priority first)`). Reset the dashboard first (10 rows showing), then for 7, 15 and 30 tools count: right on its own (the first reply's calls match exactly), right after checks (all final calls valid and matching), made-up tool names, and seconds per request. Nothing is clicked. Show a table with columns Tools, On its own, After checks, Made-up tools, Seconds.

Reference result (Qwen2.5-Coder 1.5B, WebGPU q4f16, M3 Pro): 7 tools 11 → 14 of 16, 0 made up, 2.3 s; 15 tools 11 → 14, 3 made up, 3.7 s; 30 tools 9 → 13, 5 made up, 7.9 s. More tools barely change accuracy but make each request about 3.4× slower and invite invented tools.

## UI

- Header: a browser-with-microphone icon and "Page by Voice", with the one-paragraph explanation.
- Left: the browser frame (traffic-light dots, a fake URL `support.northwind.example/tickets`) around the dashboard.
- Right: Model card (select, Load, progress, status); Ask card (input, Do it, Hold to talk, example chips, the confirm toggle); the log of requests, newest first; Tools card; Test bench card; How it works.
- Design: `--bg #eef0f5`, `--card #fff`, `--ink #151a2b`, `--muted #5c6378`, `--line #d9dce6`, `--voice #3b5bdb`, `--ok #1c7c4a`, `--warn #a8660a`, `--bad #c2362f`, a dark override, and the dashboard with its own teal brand palette and dark theme. Fonts: Sora (display), Inter (body), IBM Plex Mono (calls). Two columns, stacking below 1040px; the ticket list drops columns below 600px.

## Verify before handing over

- Without a model: the scanner gives 7, 15 and 30 tools; the checks repair "BC" and "newest", refuse `set_status("Ontario")`, an off-screen row, an unknown tool and a missing argument; the parser handles both reply formats.
- With the model: "Show high priority tickets from Ontario" is refused as a search, then retried into `set_province` and `set_priority`; "Turn on dark mode" works with 30 tools; run the bench.
- Screenshots at desktop and phone widths, light and dark, with no horizontal scroll.
