# In-Browser Model Lab

Ten small apps and games that run AI models entirely in the browser (WebGPU, with a CPU fallback) using [Transformers.js](https://github.com/huggingface/transformers.js), [Kokoro](https://www.npmjs.com/package/kokoro-js) and [DuckDB-WASM](https://duckdb.org/docs/api/wasm/overview). No server, no API keys. Model weights download from Hugging Face on first use and are cached in the browser.

| App | What it is | Download |
|---|---|---|
| [Prompt Golf](prompt-golf/prompt-golf.html) | Make a tiny LLM hit a target output in the fewest characters, with hints and a course editor | ~120–790 MB |
| [Nervous Narrator](nervous-narrator/nervous-narrator.html) | The model answers out loud, and its voice wobbles where its token probabilities are low | ~880 MB – 1.9 GB |
| [Slides That Follow You](follow-slides/follow-slides.html) | Hands-free slides that advance by matching your speech to slide content | ~105 MB |
| [AI Telephone](ai-telephone/ai-telephone.html) | A sentence passes through AI relays (speak → noisy line → hear → retell), with a meaning-drift chart, an optional checkpoint between relays, and a bench that tests which check works | ~980 MB (bench alone ~113 MB) |
| [Outage at 3 A.M.](outage-adventure/outage-adventure.html) | An on-call text adventure: a rules engine owns the truth, a small model parses and narrates, and a grounding check flags invented details | 0 MB to play, +23 MB to type anything, +790 MB for the narrator |
| [AI Debate Club](debate-club/debate-club.html) | Two models with silly personas debate out loud; a judge model scores it, with probabilities, and the room votes by applause | ~210 MB – 2 GB |
| [How Fast Is Your Laptop?](laptop-bench/laptop-bench.html) | The same small model on your GPU and your CPU: tokens per second, and whether each writes the same words as a reference machine | ~180–790 MB |
| [Page by Voice](page-by-voice/page-by-voice.html) | A web page turns its own labelled controls into tools; a small model picks calls from what you say, and the page checks each one before it runs | ~570 MB – 1.3 GB |
| [Ask Your Data](ask-your-data/ask-your-data.html) | Ask a question about a CSV; a small coding model writes the SQL, DuckDB runs it in the tab, and every answer shows its query | ~1.3–2.4 GB |
| [Rubber Duck](rubber-duck/rubber-duck.html) | Explain a design out loud; it interrupts when two things you said can't both be true, or when you hand-wave. No chatbot: one small model finds sentences on the same topic, another checks for contradictions | ~113–300 MB, +80 MB to talk |

`index.html` is the landing page. Each folder has the app (a single HTML file) and a `PROMPT.md` that rebuilds it from scratch. `IDEAS.md` lists more ideas.

![All six apps running in the browser: a debate verdict, a model unsure of a name, a narrator checked against the facts, a prompt golf albatross, a telephone chain that flips the meaning, and slides that follow speech](docs/demo/teaser/teaser-readme.gif)

The payoff moment of the first six apps, recorded in real time. Full demos: [Prompt Golf](docs/demo/prompt-golf/demo-final.mp4) · [Nervous Narrator](docs/demo/nervous-narrator/demo-final.mp4) · [Slides That Follow You](docs/demo/follow-slides/demo-final.mp4) · [AI Telephone](docs/demo/ai-telephone/demo-final.mp4) · [Outage at 3 A.M.](docs/demo/outage-adventure/demo-final.mp4) · [AI Debate Club](docs/demo/debate-club/demo-final.mp4) ([GIF](docs/demo/debate-club/demo-final-readme.gif)) · [Ask Your Data](docs/demo/ask-your-data/demo-final.mp4) · [How Fast Is Your Laptop?](docs/demo/laptop-bench/demo-final.mp4) · [Page by Voice](docs/demo/page-by-voice/demo-final.mp4) · [Rubber Duck](docs/demo/rubber-duck/demo-final.mp4), plus a short clip of [AI Telephone's checkpoint bench](docs/demo/telephone-checkpoint/demo-final.mp4). The recording sources are in `demos/`; re-record one with [reshoot](https://github.com/mumit/reshoot), for example `reshoot run demos/prompt-golf/reshoot.toml`.

## Run locally

Open any HTML file in Chrome or Edge. If the microphone or the model cache don't work from `file://`, serve the folder instead:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Publish with GitHub Pages

1. Push this folder to a GitHub repo.
2. Go to **Settings → Pages → Source: Deploy from a branch → `main` / `(root)`**.
3. The site appears at `https://<user>.github.io/<repo>/`.

`.nojekyll` tells GitHub Pages to serve the files as they are, without processing them through Jekyll.

## Notes

- **Browser:** recent Chrome or Edge on a laptop. Without WebGPU, models run on the CPU, single-threaded on GitHub Pages because it can't set cross-origin isolation headers.
- **Networks:** corporate networks may block `huggingface.co` or `cdn.jsdelivr.net`.
- **Storage:** scores, settings and cached models live only in each viewer's browser.
- **Status:** All ten apps run end to end in Chrome (Rubber Duck runs on the CPU); the recorded demos above show each one. The demos use typed input, so speaking into the microphone has had less testing than typing. On the CPU fallback, models run 3–4 times slower and can give different answers.
- **Downloads:** dropped connections retry the same file automatically (up to 3 times) instead of switching to a bigger model format.

## License

The code in this repo is released under the [MIT License](LICENSE).

The models the apps download (Qwen2.5, SmolLM2, Whisper, MiniLM, Kokoro), and the Transformers.js and kokoro-js libraries loaded from a CDN, are not part of this repo. Each keeps its own license, set by its authors on Hugging Face and npm.
