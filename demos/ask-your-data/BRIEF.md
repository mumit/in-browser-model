# Demo brief

- Audience: developers and PMs on X and LinkedIn, following the "runs in your browser tab" series.
- Problem they recognize: AI answers about data sound confident, and you can't see how the number was worked out.
- One task to show: open Ask Your Data from the gallery, load Qwen2.5-Coder 1.5B, ask the signups sample a
  question it gets right, then ask the incidents sample one it gets wrong, and fix the SQL by hand.
- Visible result that proves it worked: "Signups by city last week, top five" returns a bar chart
  (Montreal 30, Toronto 30, Vancouver 25, Calgary 20, Ottawa 16) under the SQL the model wrote.
  "What percentage of incidents had customer impact?" returns 100: the SQL filters to impacted incidents
  before dividing, so the denominator shrinks. Editing the query gives 34.7.
- Why the result matters: the numbers can't be invented, because DuckDB computes them from the data in the tab,
  but the model can still misread the question. Showing the SQL is what makes the mistake visible and fixable.
  Nothing leaves the computer.
- Destination and length: X (the `x` export), about 35 seconds.
- What the viewer should do next: try it on their own CSV.

## App and data

- Started by `[app]` in reshoot.toml: a static `python3 -m http.server` on 127.0.0.1:8777 serving the
  repository root.
- No account. Each take runs in a fresh headless Chrome profile: localStorage is empty, so the app starts on
  the signups sample with the 1.5B model selected. The two samples are generated from a seeded PRNG, so the
  rows are the same on every take.
- Model: Qwen2.5-Coder 1.5B, WebGPU q4f16, greedy decoding. Both questions gave the same SQL on every run
  during testing (28-question eval, run twice with identical output).
- The model download is sped up 4x and labelled. Nothing is mocked.
