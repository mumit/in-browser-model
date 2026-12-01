# How Fast Is Your Laptop? — rebuild prompt

Paste everything below the line into Claude (or another capable coding model) to recreate the tool from scratch as a single HTML file. The reference build is `laptop-bench.html` in this folder.

---

Build **How Fast Is Your Laptop?**: a single self-contained HTML page that runs the same small language model, with the same prompt and greedy decoding, on the visitor's GPU (WebGPU) and CPU (WebAssembly). It reports tokens per second and time to first token for each, and checks token by token whether each wrote the same words as a reference machine, and as itself on a second run. Audience: AI/ML engineers and PMs. The lesson is that the user's device is part of the product: speed varies by an order of magnitude, and the model file you load can change the words.

## Hard constraints

- **One `.html` file** with inline CSS and JS (`<script type="module">`), opened from a static server or GitHub Pages. Not a hosted Claude artifact, because those block model weight downloads.
- **Transformers.js 4.3.2** via `import("https://cdn.jsdelivr.net/npm/@huggingface/transformers@4.3.2")`, `AutoTokenizer` + `AutoModelForCausalLM`.
- **Models:** `HuggingFaceTB/SmolLM2-135M-Instruct` (default, ~180 MB in q4) and `onnx-community/Qwen2.5-0.5B-Instruct` (~790 MB in q4). Both are shared with other apps on the site, so they're often cached already.
- **Model file:** "Same file on both (q4)" (default) loads `dtype: "q4"` on both backends, so any difference in the words comes from the hardware and maths library. "GPU uses its faster file (q4f16)" loads q4f16 on WebGPU, q4 on the CPU.
- Wrap downloads in a retry: on a network error, retry the same file up to 3 times with backoff.
- **Persistence:** the chosen model, file and backends, and up to 40 past runs, in `localStorage` (key `laptop-bench-v1`), with every read and write wrapped in try/catch.

## The run

- **Prompt:** one user message through the chat template: "Write a short story about an old laptop that dreams of running a language model. Use simple words."
- **Per backend** (GPU then CPU for "GPU and CPU"; or just one): load the model with `device: "webgpu"` or `"wasm"`, then generate 8 warm-up tokens (the GPU compiles its shaders here). "Load and warm-up" is the time for both.
- Then generate **exactly 128 tokens** (`max_new_tokens: 128, min_new_tokens: 128, do_sample: false`), **twice**. Time each token with a `TextStreamer`'s `token_callback_function`. First token = time from the call to the first token; tokens per second = (n − 1) / (time from the first token to the end). Report the faster run.
- **Same words twice?** Compare the two runs' token ids.
- **Same words as the reference?** Compare the first run's token ids with the reference ids embedded in the page (what the reference machine's GPU wrote with q4). Report the first differing token.
- Dispose of each model after its run.

## Reference data

Embed the reference token ids for each model (128 ints each, measured with q4 on WebGPU) and the reference rows for the results table. Measured on a MacBook Pro (M3 Pro) in Chrome, page not cross-origin isolated (single-threaded CPU):

| Model | Backend | File | Tokens/s | First token | Same words as reference |
|---|---|---|---|---|---|
| SmolLM2 135M | GPU | q4 | 168 | 29 ms | (is the reference) |
| SmolLM2 135M | GPU | q4f16 | 195 | 26 ms | yes |
| SmolLM2 135M | CPU | q4 | 7.8 | 433 ms | yes |
| Qwen2.5 0.5B | GPU | q4 | 54.9 | 72 ms | (is the reference) |
| Qwen2.5 0.5B | GPU | q4f16 | 58.7 | 55 ms | no, from token 1: it loops ("a long title that is a long title… long long long") |
| Qwen2.5 0.5B | CPU | q4 | 2.2 | 1.4 s | yes |

Every run was repeatable. With the same file, GPU and CPU wrote identical tokens.

## UI

- **Header:** a small speedometer icon and "How fast is your laptop?", with "Run the same small language model, with the same prompt, on your graphics card and on your CPU…".
- **Your machine:** browser (from `userAgentData.brands`), platform, WebGPU adapter (`adapter.info` vendor, architecture, description), CPU threads (`hardwareConcurrency`), memory (`deviceMemory`, noting the browser rounds it) and whether WebAssembly is multi-threaded (`crossOriginIsolated`). Without WebGPU, disable the GPU options and select "CPU only".
- **The test:** model select, model-file select, a "GPU and CPU / GPU only / CPU only" segmented control, Run the benchmark, a progress bar and a status line. A short description of the test on the right ("SmolLM2 135M · q4 on both · 128 tokens, greedy").
- **Two gauges** (GPU in violet, CPU in teal, each with a coloured left edge): device and file; tokens per second in big type; a log-scale meter; first token and load time; "✓ Same words as the reference" or "✗ Different words from the reference, from token N of 128"; "✓ Same words twice in a row"; a status line. The gauge that isn't run is dimmed.
- **What it wrote:** the prompt, then the GPU and CPU outputs side by side, highlighted from the first token that differs from the reference (decode the matching prefix and highlight the rest; when token 1 differs, highlight it all). Boxes not run this time say so. A collapsed "The reference answer" shows the reference text.
- **Share your result:** a plain-text card (model, machine, each backend's file, speed, first token and match, and whether GPU and CPU wrote the same words) with Copy result.
- **Results table:** the reference rows first, then the visitor's runs: machine, model, backend and file, tokens/s, first token, matches reference, same twice. "Clear my runs" with a two-click confirm.
- **How it works:** same model, file and prompt; the backends; the run; why words can differ (different summation order and precision tip near-ties, and everything after follows a different path); why repeatability is checked; nothing leaves the computer.
- **Design:** a warm "dyno" palette: `--bg #f3f2ee`, `--card #fff`, `--ink #1b1a17`, `--muted #66625a`, `--line #dcd8cf`, `--volt #d9480f`, `--gpu #6d28d9`, `--cpu #0e7490`, `--ok #1c7c4a`, `--bad #c2362f`, with a dark override. Fonts: Oxanium (display), Inter (body), IBM Plex Mono (data). Machine card plus test card, stacking below 900px; gauges stack below 640px.

## Verify before handing over

- Run both models with "Same file on both" and check both backends match the reference and repeat.
- Run Qwen2.5 0.5B with "GPU uses its faster file" and check the mismatch from token 1 is reported and highlighted without errors.
- With `navigator.gpu` removed, check only "CPU only" is available.
- Take screenshots at desktop and phone widths, in light and dark.
