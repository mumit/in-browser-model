# Demo brief

- Audience: developers and PMs following the series; browser agents and pages exposing their own tools (WebMCP) are a live topic.
- Problem they recognize: an AI agent clicking around a web page is hard to trust; you can't see what it's about to do or stop it doing the wrong thing.
- One task to show: open Page by Voice from the gallery, load Qwen2.5-Coder 1.5B, ask "Show high priority tickets from Ontario", watch the page refuse the first attempt (it typed the filters into search) and the retry produce two filter calls, run them one by one, then "Open the first one".
- Visible result that proves it worked: the first try is refused with ""Ontario" is an option of set_province and "High" is an option of set_priority"; the retry shows set_province("Ontario") and set_priority("High"), each checked against the page and waiting for Run; after both, the dashboard shows Ontario and High; "Open the first one" becomes open_ticket(row: 1) and the ticket opens.
- Why the result matters: the page turns its own controls into tools, the model picks calls, and the page, not the model, has the last word. Nothing leaves the computer.
- Destination and length: X (the `x` export), about 45 seconds.
- What the viewer should do next: try it, and look at the tool list the page built from itself.

## App and data

- Started by `[app]` in reshoot.toml: a static `python3 -m http.server` on 127.0.0.1:8777 serving the repository root.
- Fresh headless Chrome profile per take: Qwen2.5-Coder 1.5B, 7 tools, "Ask before running each action" on. The dashboard's tickets are seeded and made up.
- The model download (~1.3 GB) is sped up and labelled. Greedy decoding; these requests gave the same calls on every test run. Nothing is mocked.
