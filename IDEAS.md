# In-browser model app ideas

Apps and games that run a small model entirely in the browser (WebGPU, with a CPU fallback). Nothing is sent to a server. Most combine three pieces:

- **Speech to text:** Whisper via Transformers.js, about 80 to 150 MB.
- **Reasoning and tool calls:** a small instruct LLM. Qwen2.5 at 0.5B to 1.5B is about 0.5 to 1 GB.
- **Speaking back** (optional): Kokoro TTS in the browser, about 80 MB, or the browser's built-in speech synthesis.

Audience: AI/ML engineers, product managers and other technical folks.

## Status

| # | Idea | Category | Status |
|---|---|---|---|
| — | Prompt Golf | Game | Built: `prompt-golf/` |
| 1 | AI Telephone | Game | Built: `ai-telephone/` |
| 2 | Jargon Bingo | Game | Idea |
| 3 | Robot by voice | Game | Idea |
| 4 | The Nervous Narrator | Experiment | Built: `nervous-narrator/` |
| 5 | Any page, voice-controlled | Experiment | Built: `page-by-voice/` |
| 6 | A rubber duck that interrupts | Experiment | Built: `rubber-duck/` |
| 7 | Slides that follow you | Tool | Built: `follow-slides/` |
| 8 | Ask your data out loud | Tool | Built: `ask-your-data/` |
| 9 | Voice sound designer | Tool | Idea |
| — | Voice architecture sketcher | Tool | Idea (earlier pick) |
| — | Standup facilitator | Tool | Idea |
| — | Fool the Decider | Game (decision model) | Parked |
| — | Calibration Duel | Game (decision model) | Parked |
| 10 | AI Debate Club | Game | Built: `debate-club/` |
| 11 | Grounded text adventure | Game | Built: `outage-adventure/` (“Outage at 3 A.M.”) |
| 12 | Page tone-shifter | Tool | Idea |
| 13 | Plain-English highlighter | Tool | Idea |
| 14 | Roast my PR | Game | Idea |
| 15 | Comment-section filter | Tool | Idea (low priority) |
| 16 | Model X-ray | Experiment | Parked (per-layer states may not be exposed) |
| 17 | Telephone checkpoint | Game (extend Telephone) | Built: in `ai-telephone/` |
| 18 | How fast is your laptop? | Tool | Built: `laptop-bench/` |
| 19 | Local privacy filter for cloud AI | Tool | Idea |
| 20 | A model that knows when to ask for help | Experiment | Idea |
| 21 | Private image descriptions | Tool | Idea |
| 22 | Built-in model vs. your own | Experiment | Idea |

All ten built apps run end to end in Chrome; the recorded demos are in `docs/demo/`.

## Next up

The theme for the next round, from the lessons post: how far can a small model get with a well-defined job? Each build gets one narrow job, an honest test, and a visible point where it stops working. That point is the post.

| Order | Build | The job | Where it stops working |
|---|---|---|---|
| ✓ | Ask your data out loud (#8) | Turn a question into SQL for one table | Built. The 1.5B model got 22 of 28 test questions right; misses include a percentage that came out as 100% because its filter shrank the denominator. |
| ✓ | Telephone checkpoint (#17) | Stop the chain when the meaning drifts too far | Built. Similarity can't separate good relays from bad ones (5 of 10 on the bench at any threshold: "not blocked" scores 0.97); a 90 MB contradiction model gets 9 of 10. Both miss a tense change. |
| ✓ | How fast is your laptop? (#18) | Run a fixed prompt and compare against a reference | Built. With the same q4 file, GPU and CPU wrote identical words on the reference machine (168 vs 8 tokens/s for SmolLM2). The GPU's "faster" q4f16 file matched for SmolLM2 but sent Qwen2.5 0.5B into a loop from token 1. |
| ✓ | Any page, voice-controlled (#5) | Choose one of the page's own buttons or fields | Built. From 7 to 30 tools, accuracy on its own fell only slightly (11 → 9 of 16) but each request got 3.4× slower and the model made up more tools (0 → 5). The page's own checks plus one retry brought it to 13–14 of 16. |
| ✓ | A rubber duck that interrupts (#6) | Decide whether two statements contradict each other | Built. On 24 held-out pairs it catches 6 of 12 contradictions with no false alarms; the topic step drops 3 (“works without an account” vs “you have to sign up” scores only 0.37) and the checker misses 3 (“we keep ten percent of every tip”). Without the topic step, the checker raises 27 false alarms on a 26-sentence talk. |

Why this order:

- #5, #6 and #8 were named publicly in the lessons post, so they come first among the ideas.
- #8 is the most useful, small models handle it, and typed questions make it easy to record.
- #17 is small and answers the lessons post's own question: where do you check what passes between models?
- #18 comes from the lesson that one laptop isn't enough of a test, and invites people to reply with their results.
- #6 came last because it needed the redesign below, which doesn't rely on a small LLM to spot contradictions.

Ideas suggested in replies to the posts can jump the queue: build a small version and credit the person who suggested it.

---

## Second batch (inspired by a "fun ideas for in-browser LLMs" search)

### 10. AI Debate Club

**What it is:** Two models argue a topic on a split screen, each with a ridiculous persona (a Victorian ghost against a crypto bro).

**The hook:**
- The two sides can run on different models, so a small model really debates a bigger one.
- Each side has its own Kokoro voice.
- After the debate, a judge model gives its verdict with probabilities, and the room votes by applause, measured with an applause meter on the mic.
- A league table tracks which model wins the room most often.

**What it teaches:** Persona prompting, sampling temperature, model size versus fluency, and whether a model judge agrees with humans.

**Building blocks:** Two small LLMs (or one shared), Kokoro, mic loudness only (no speech recognition), and the same logits hook as the Narrator for the judge's probabilities.

### 11. Grounded text adventure

**What it is:** A voice or text adventure where a small game engine holds the real world state (rooms, items, locks). The model only narrates and interprets commands as tool calls.

**The hook:** The model can't cheat, forget your inventory, or let you walk through a locked door. A side panel shows the parsed command and the state change.

**What it teaches:** Grounding, tool calling, and separating "what is true" from "how it's described".

**Building blocks:** A small LLM with tools (`go`, `take`, `use`, `look`), a JSON world, Whisper and Kokoro (optional).

### 12. Page tone-shifter

**What it is:** Rewrite a page, or a selection, as a nature documentary, a pirate shanty or a sports commentary.

**Notes:** Best as a bookmarklet or browser extension. Small models do better on short selections than on whole pages.

### 13. Plain-English highlighter

**What it is:** Select jargon on any page and get an instant, private explanation, optionally from a persona (a medieval peasant, a sentient tree).

**Notes:** Same delivery as #12. It works offline on internal docs.

### 14. Roast my PR

**What it is:** Paste a PR description, slide outline or status update and get a playful roast plus one real suggestion.

**Notes:** A work-safe take on the "roast bot" idea. Keep the subject the work, not the person. It's private because it's local.

### 15. Comment-section filter

**What it is:** Sentiment-classify comments and hide toxic ones, or rewrite them absurdly politely.

**Notes:** Useful, but low on wow.

### 16. Model X-ray

**What it is:** Extend the Nervous Narrator with a view of what the model "thinks" at each layer (a logit lens).

**Notes:** It needs hidden states from each layer, which the standard ONNX exports may not expose. Check before promising it.

---

## Games your team will play

### 1. AI Telephone

**What it is:** Say a sentence, and it goes around a loop: speech recognition → the LLM paraphrases it → it's spoken aloud → recognized again, for 8 to 10 rounds. You hear "the deploy is blocked on the auth migration" turn into something about migrating birds.

**The hook:** A chart shows how far each round drifts in meaning from the original, measured by embedding similarity. Teams compete to say sentences that survive the longest, or that fall apart the fastest.

**What it teaches:** How errors compound in multi-step agent pipelines. Each step is "pretty good", but the chain isn't.

**Building blocks:** Whisper, a small LLM to paraphrase, TTS, and an embedding model (e.g. MiniLM, about 25 MB).

**Open questions:**
- Should each round use the model's own TTS audio as the next input, or add noise to make it harder?
- A difficulty setting could use a smaller Whisper, a higher paraphrase temperature, or a "translate to French and back" step.

### 2. Jargon Bingo

**What it is:** It listens during a meeting, privately and offline, and marks bingo squares when someone says "circle back", "low-hanging fruit" or "let's take this offline".

**The hook:** It matches by meaning, using embeddings rather than keywords, so "let's discuss that separately" still counts. Everyone gets a card, and the first to finish a row wins.

**What it teaches:** Semantic similarity and thresholds, including false positives that are funny on their own.

**Building blocks:** Whisper running in chunks and an embedding model. It needs no LLM.

**Open questions:**
- Sharing cards across phones needs a shared backend. Simplest option: one screen, with players on teams.
- Always-on transcription drains the battery.

### 3. Robot by voice

**What it is:** Talk a robot through a grid maze ("go forward until the wall, turn left, grab the key"). Fewest spoken words wins.

**The hook:** It's Prompt Golf for agents. You watch plans break when the model misunderstands "until".

**What it teaches:** Planning, tool calling, and the gap between instructions and execution.

**Building blocks:** Whisper, an LLM with tools (`move(n)`, `turn(dir)`, `until_wall()`, `pick_up()`) and a canvas maze.

---

## Experiments engineers will want to dig into

### 4. The Nervous Narrator

**What it is:** The model answers out loud, and its voice tracks how sure it is of each word. Confident words come out steady; uncertain ones come out slower, quieter and slightly wobbly.

**The hook:** Ask it the capital of France, then ask about Canada's 14th prime minister, and you'll hear the difference. A transcript is also shaded by confidence.

**What it teaches:** Uncertainty in language models (token probabilities and entropy), and why "confident-sounding" doesn't mean "correct".

**Building blocks:**
- Whisper for the question (typing also works).
- A small LLM with per-token scores.
- TTS that can change speed and volume per chunk of words.

**Risks:**
- Getting per-token probabilities out of Transformers.js generation needs verifying.
- Per-word voice changes sound choppy, so group words into chunks of similar confidence.

### 5. Any page, voice-controlled

**What it is:** A drop-in script reads the buttons and fields on a web page and turns each into a tool the model can call ("filter to Ontario, sort by date, open the third one").

**The hook:** The page describes its own tools.

**What it teaches:** The core of how browser agents work: turning a UI into a tool list, plus the limits of small models on long tool lists.

**Building blocks:** A DOM scanner that builds tool schemas, an LLM with tool calling, and Whisper.

**Scope:** Keep it small and make the limit the experiment: one demo page with 5 tools works; chart accuracy as the list grows to 30. Show each tool call before running it. Pages exposing their own tools to agents (the WebMCP proposal) are a live topic, so a local, private version stands out.

**What we found building it:** Qwen2.5-Coder 1.5B (q4f16) was the only small model that worked well; Qwen2.5 1.5B's q4f16 file produced garbage on the Apple GPU, Qwen3 1.7B didn't load, and Qwen3 0.6B was faster but less accurate (11 → 10 of 16). The Coder model often ignores the `<tool_call>` format and replies with a ```json block, so the parser accepts any JSON object with a "name". Its main mistake was typing filter values into the search box ("Ontario", "low priority alberta"); a page-level check that refuses another control's option typed into a text box, naming the right tool, fixed most of those on retry. More tools mostly cost time (the prompt grows from about 670 to 1,900 tokens) and invite invented tool names (`get_pending_tickets`, `show_all`), which the page refuses.

### 6. A rubber duck that interrupts

**What it is:** Explain your design out loud, and it stays quiet until you contradict yourself ("Two minutes ago you said the cache is per-user, now it's shared") or skip over something ("you said 'then it just syncs'; how?").

**The hook:** It's useful, and safe for talking through internal code because it's local.

**What it teaches:** Long-context reasoning on a running transcript, and when an assistant should stay quiet.

**Building blocks:** Whisper in chunks, an LLM that reviews the transcript periodically, and TTS or a visual nudge.

**Risks:** A small model may miss real contradictions or flag false ones. That needs tuning.

**Redesign:** Don't ask a 0.5–1.5B LLM to review a long transcript. Pull out short claims as you talk, embed them, and run a small contradiction classifier (an NLI cross-encoder) on pairs about the same topic. That's a well-defined job, and "the right small model isn't always an LLM" is a lesson in itself.

**What we found building it:** the contradiction checker (DeBERTa-v3 xsmall, ~90 MB, fine-tuned for natural-language inference) is only usable behind a topic step. Given two unrelated sentences from the same talk ("deleted notes stay in the trash for thirty days" and "the cache is shared by everyone"), it says "contradiction" with near certainty, because it was trained on pairs about the same scene: with every pair of a 26-sentence talk checked, it raised 27 false alarms; with MiniLM similarity ≥ 0.4 first, it raised 1 and caught 4 of 5 planted contradictions. Scoring each pair in both orders and keeping the lower helps, because a refinement ("each user's cache is cleared when they log out") often scores high one way only. The fair test is 24 held-out pairs from a different design: 6 of 12 contradictions caught, 0 false alarms, with the misses split evenly between the topic step (similarity too low: "receipts are sent by email" vs "we don't collect email addresses") and the checker. The larger DeBERTa-v3 small (fp16, ~280 MB) caught all 5 in the talk but scored the same on the held-out pairs, with one more false alarm; DeBERTa-v3 base in int8 said "neutral" to everything, and three other browser-ready NLI models (RoBERTa base, ModernBERT base, DistilBERT) caught 2 to 5 of the 12. The int8 version of the small model was much worse than fp16, so quantization matters. Deciding *when to speak* needed its own rule: a hand-wave must not hold back a contradiction that follows a few seconds later. Whisper's 5-second chunks join sentences with commas, so long run-ons are split at commas that start a new clause.

---

## Tools that would get used again

### 7. Slides that follow you

**What it is:** Present without a clicker. It matches what you're saying to the slide content and advances when you get there.

**The hook:** Afterwards it gives you notes of what you actually said on each slide.

**What it teaches:** Embeddings and retrieval in real time, and how to set thresholds so slides don't flip at the wrong moment.

**Building blocks:**
- Whisper in chunks.
- An embedding model over the slide text.
- A small LLM for the after-talk notes (optional).
- A simple deck format, such as Markdown separated by `---`.

**Open questions:**
- Only move forward, never back, unless asked?
- Require a short dwell or confidence margin before advancing?

### 8. Ask your data out loud

**What it is:** Drop in a CSV and ask "Signups by city last week, top five?" The model writes SQL that runs on the laptop (via DuckDB-WASM) and shows you the query.

**The hook:** It can't invent numbers. The answers come from the data, not the model.

**What it teaches:** Grounding, and text-to-SQL with a small model.

**Building blocks:** Whisper, an LLM for SQL, DuckDB-WASM and a chart library.

### 9. Voice sound designer

**What it is:** "Make it warmer, add a slow wobble, more reverb like a cathedral." Vague words become precise audio settings.

**The hook:** It's a fun stage demo of mapping language to continuous controls.

**Building blocks:** Whisper, an LLM with a `set_params` tool, and the Web Audio API.

---

## Third batch (from building and recording the first six)

### 17. Telephone checkpoint

**What it is:** Add a check to AI Telephone: after each relay, compare the meaning with the original and stop the chain when it drifts past a threshold.

**The hook:** Rerun "the deploy is blocked until Thursday", the chain that ended in "successfully initiated", and watch the check catch it at relay 1.

**What it teaches:** Where to put verification in a multi-step pipeline, and what thresholds miss.

**Building blocks:** The existing app; the MiniLM drift score already computed there.

**What we found building it:** a similarity threshold is the wrong check. "The deploy is *not* blocked" scores 0.97 against the original, "…on Friday" 0.98, while a faithful paraphrase scores 0.64, so no threshold separates them (5 of 10 on the test bench). A small natural-language-inference model (DeBERTa-v3 xsmall, ~90 MB) gets 9 of 10 and catches "successfully initiated" at relay 1. Both miss "was blocked until the migration finished" (a tense change). The NLI check also needed one fix: the brain sometimes prefixes "The message I heard was that…", which the original never implies, so the check strips reporting frames first. This is groundwork for the rubber duck (#6), which needs the same contradiction model.

### 18. How fast is your laptop?

**What it is:** One page runs a fixed prompt with greedy decoding and reports the backend (WebGPU or CPU), tokens per second, and whether the output matches a reference answer.

**The hook:** "Post your tokens/sec and whether you got the reference answer." The replies show how much devices differ.

**What it teaches:** That the user's device is part of the product: speed, and whether the same prompt gives the same answer.

**Building blocks:** One small LLM, a timer, and a hash of the reference output.

**What we found building it:** on the reference machine (M3 Pro, Chrome), the GPU and CPU wrote exactly the same 128 tokens when they loaded the same q4 file, for both SmolLM2 135M and Qwen2.5 0.5B, and each was repeatable. So the "different answers on the CPU" seen in Prompt Golf and Ask Your Data most likely came from those apps loading a different quantized file on each backend, not from the hardware. Loading the GPU's usual q4f16 file changed nothing for SmolLM2 (and was 17% faster), but sent Qwen2.5 0.5B into "long long long…" from the first token. A "faster" file can quietly produce nonsense, and only comparing against a reference shows it.

### 19. Local privacy filter for cloud AI

**What it is:** A small named-entity model replaces names, emails and account numbers with placeholders before you paste text into a cloud assistant, then swaps the real values back into the reply on your machine.

**The hook:** The local model isn't a smaller ChatGPT; it's the part that protects what you send to the big one.

**What it teaches:** Hybrid local and cloud designs, and what entity recognition misses.

**Building blocks:** A BERT-style NER model via Transformers.js, a placeholder map, and copy and paste. No API key needed.

### 20. A model that knows when to ask for help

**What it is:** A small model answers when its token probabilities are high and flags "would send this to a bigger model" when they're low.

**The hook:** The Nervous Narrator's 9% "Justin", turned into a decision.

**What it teaches:** Confidence-based routing to save cost and keep data local, and where token probabilities mislead.

**Building blocks:** The Narrator's per-token scores and a threshold, scored against a small set of questions with known answers.

### 21. Private image descriptions

**What it is:** A small vision model writes alt text for images or describes screenshots, entirely in the browser.

**The hook:** Adds images to a series that's so far all text and audio, and works on screenshots you wouldn't upload.

**Building blocks:** SmolVLM or Florence-2 via Transformers.js.

### 22. Built-in model vs. your own

**What it is:** Run the same tasks on Chrome's built-in model (Gemini Nano, no download) and on a Qwen model you ship yourself, comparing speed, quality and control.

**The hook:** A decision guide for engineers choosing between the two.

**Notes:** Check that the built-in AI APIs are available on your Chrome channel first.

---

## Earlier ideas

- **Voice architecture sketcher:** talk, and a system diagram builds itself (`add_node`, `connect`, `style`, `rename`), with a panel showing each tool call. "Actually, rename that" tests how well the model tracks state.
- **Standup facilitator:** "next speaker", "two-minute timer", "note a blocker for Priya". It reads back a summary of blockers at the end.
- **Talk to your CSV:** charts from voice. This became #8.
- **Fool the Decider** (parked): write the shortest message that's clearly a refund request to a human but that a decision model (e.g. Laya) scores under 10%.
- **Calibration Duel** (parked): you and a decision model both give probabilities for the same questions, and both are scored with a Brier score.

## General notes

- **Hosting:** Claude-published artifacts block model weight downloads, so these ship as single local HTML files, or on any static host.
- **First load:** about 1 GB for tool-calling models, cached after that. Show a progress bar.
- **Microphone:** works from a local file in Chrome. Use push-to-talk unless the idea needs always-on listening.
- **Reproducibility:** use greedy decoding where scores or comparisons matter.
