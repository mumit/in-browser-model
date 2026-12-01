# Rubber Duck — rebuild prompt

Paste everything below the line into Claude (or another capable coding model) to recreate the experiment from scratch as a single HTML file. The reference build is `rubber-duck.html` in this folder.

---

Build **Rubber Duck**: a single self-contained HTML page where you explain a design out loud (or type, paste, or play a sample talk) and a duck stays quiet until you contradict yourself ("Two minutes ago you said each user gets their own cache. Now: the cache is shared by everyone. Which is it?") or hand-wave ("You said the conflicts just get merged. How, exactly?"). It uses no chatbot: MiniLM finds earlier sentences on the same topic, and a small natural-language-inference (NLI) model decides whether two of them can both be true. A test bench shows how often it's right on pairs it wasn't tuned on. Audience: AI/ML engineers and PMs. The lessons: the right small model isn't always an LLM; an NLI classifier is useless without a topic step in front of it; and deciding when to stay quiet is part of the design.

## Hard constraints

- **One `.html` file** with inline CSS and JS (`<script type="module">`), opened from a static server or GitHub Pages. Not a hosted Claude artifact, because those block model weight downloads.
- **Transformers.js 4.3.2** via `import("https://cdn.jsdelivr.net/npm/@huggingface/transformers@4.3.2")`, all on the CPU (wasm):
  - Topics: `pipeline("feature-extraction", "Xenova/all-MiniLM-L6-v2")`, mean pooling, normalized.
  - Checker: `AutoTokenizer` + `AutoModelForSequenceClassification`, either `Xenova/nli-deberta-v3-xsmall` in `int8` (~90 MB, default, shared with AI Telephone) or `Xenova/nli-deberta-v3-small` in `fp16` (~280 MB). Read label indices from `config.id2label` (contradiction, entailment, neutral).
  - Tested and rejected: DeBERTa-v3 small in int8 (many more false alarms than fp16); DeBERTa-v3 base in int8 (says "neutral" to everything); RoBERTa base, ModernBERT base and DistilBERT NLI models (caught fewer).
  - Ears: `Xenova/whisper-base.en`, loaded the first time you start talking.
- **Persistence:** checker, the three sliders, the hand-waving toggle and the speak toggle in `localStorage` (key `rubber-duck-v1`), every read and write in try/catch.

## From speech to claims

- Split text into sentences at `.`, `!` or `?` followed by a space and a capital or digit (so "2.5 GB" and "v1." survive).
- Clean each one: drop leading filler repeatedly (`okay`, `so`, `and`, `but`, `um`, `well`, `right`, `now`, `also`, `then`, `anyway`, `yeah`) and capitalize. Questions and sentences under 4 words are shown but not checked.
- Each claim gets a time: the sample talk's own timestamps; typed text gets time since the first sentence, with sentences typed together spaced at 150 words a minute; a pasted transcript is timed at 150 words a minute; speech gets the time of the chunk it started in.

## Checking a new claim

1. **Topic step.** Embed the claim; compare with every earlier checked claim. Only pairs with cosine similarity ≥ the gate (default 0.40) go on. A gate of 0 means every pair, including negative similarities.
2. **Contradiction.** For each pair, run the NLI model as (earlier, new) and (new, earlier), softmax, and keep the lower contradiction probability. Cache by the pair's text. The highest-scoring pair at or above the threshold (default 0.80) makes a contradiction flag.
3. **Hand-waving** (if no contradiction, and the toggle is on): a phrase list, not a model: `just/simply` + `gets/be/works/syncs/happens/merges/handles/figures/knows…`, `somehow…`, `magic(ally)…`, `takes care of itself/themselves`, `should (just) work / be fine`, `figure/work it out later`, `and so on / and stuff / or whatever / the usual way`. Quote back the clause around the phrase (split at commas, semicolons, colons and dashes; drop filler).
4. **When to speak.** A flag is said aloud only if the quiet time (default 20 s of talk) has passed since the duck last spoke. A contradiction waits only for the last *contradiction*, so hand-waving never holds one back; hand-waving waits for anything. Otherwise the flag is held back and listed.
5. Changing a slider or the toggle re-checks the whole talk from cached scores (new pairs are scored as needed), row by row so a long re-check shows progress, and replays the speaking rule.

## Ears

ScriptProcessor at 16 kHz, 5-second chunks, skip chunks with RMS < 0.008, keep at most 3 queued, filter Whisper's silence hallucinations ("Thank you.", "you"). A chunk's last sentence is held until the next chunk: if that starts in lower case, they're one sentence; flush after 7 s or on a quiet chunk. Whisper often joins sentences with commas, so a sentence over 25 words is split at a comma when both sides have at least 6 words and the right side doesn't start with a joiner (`and, but, so, or, which, who, where, because, then, than, that, while, although, though, as, since, unless, until`…). While the duck speaks (browser `speechSynthesis`, rate 1.05, pitch 1.3, off by default), incoming audio is dropped so it doesn't hear itself.

## The sample talk (26 sentences, offline sync for a notes app)

With timestamps 0:00–3:52. Five planted contradictions: each user has their own cache (0:08) vs the cache is shared by everyone on the team (2:26); sync every five minutes (0:26) vs sync the moment you stop typing (3:25); never store passwords, login through single sign-on (0:44) vs the app saves your password to log in offline (2:47); notes capped at five megabytes (0:55) vs paste videos up to two gigabytes (3:06); deleted notes stay in the trash thirty days (1:13) vs deleting removes it from the server right away (3:34). Three hand-waves: "the conflicts just get merged", "the server somehow knows which version is newer", "the rest should basically take care of itself". The rest are same-topic statements that don't contradict (encrypted cache, retries, one region in Montreal with nightly backups to a second, a versioned API, on-device search, a week-long login token, emptying the trash, old versions for rollback, metrics on our own dashboard). Play it at one sentence every 1.3 s, pausing 3.5 s after the duck speaks up (and until it finishes, when speaking aloud).

## Test bench

- **Held-out pairs:** 24 from a food-delivery design, written separately: 12 that contradict (e.g. "Refunds go back to the original card." / "Refunds are paid out as store credit."; "The app works without an account." / "You have to sign up before you can order."; "Tips go entirely to the driver." / "We keep ten percent of every tip.") and 12 compatible refinements on the same topics (e.g. "Refunds take three to five business days.").
- **The sample talk, every pair** (325), with planted pairs as the real contradictions.
- **The sample talk, no topic step** (shown when the gate is above 0).
- Table: Test, Caught (with "missed N: x by the topic step, y by the checker"), False alarms. It follows the sliders live. A collapsible table of the 24 pairs shows topic score, clash score and the result (caught, missed: topic, missed: checker, false alarm, quiet, correctly).

Reference result (Chrome, M3 Pro, defaults):

| Checker | Held-out: caught | Held-out: false alarms | Talk: caught | Talk: false alarms | Talk, no topic step |
|---|---|---|---|---|---|
| xsmall int8 | 6 of 12 (3 by topic, 3 by checker) | 0 of 12 | 4 of 5 | 1 of 320 | 27 false alarms |
| small fp16 | 6 of 12 | 1 of 12 | 5 of 5 | 2 of 320 | 36 false alarms |

On the sample talk with xsmall, the duck speaks up 6 times and holds back 1 (the trash contradiction, 9 s after the sync one).

## UI

- Header: a duck icon and "Rubber Duck", with the one-paragraph explanation.
- Left: "What you said" card (Play the sample talk, Start talking, Clear; a type box; a "Paste a whole transcript" details; the transcript, a scrolling list of rows with time, sentence and a mono note: "checked against N earlier sentences on the same topic", "clashes with 0:08 · clash 1.00 · topic 0.57", "hand-waving: …", "held back (spoke 9 s ago)"); contradiction rows red, hand-waving rows yellow with the phrase marked, held-back rows dashed, and the earlier half of the current contradiction outlined). Below it, "Everything the duck noticed": each flag with both sentences, whether it was said or held back, its scores, and "Fair point" / "Not a contradiction" buttons with a tally.
- Right: checker card (select, Load the duck, progress, status); the duck (SVG) with a speech bubble that holds its latest line plus the times and scores, a stats line ("26 claims · 28 of 325 pairs on the same topic, checked · spoke up 6 times, held back 1") and the "Say it out loud" toggle; "When it speaks up" (topic gate 0–0.7, contradiction 0.5–0.99, quiet time 0–60 s, hand-waving toggle); the test bench; How it works.
- Design: `--bg #f4f1e8`, `--card #fff`, `--ink #1d1a12`, `--muted #6a6352`, `--line #e2dccb`, `--duck #f2b705` (dark ink on it), `--beak #f08c00`, `--ok #1c7c4a`, `--warn #a8660a`, `--bad #c2362f`, pale red and yellow row backgrounds, and a dark override. Fonts: Sora (display, the bubble), Inter (body), IBM Plex Mono (scores). Two columns, stacking below 1000px in the order checker, duck, talk, notes, settings, bench, how. The duck hops when it speaks (off with reduced motion).

## Verify before handing over

- Without a model: sentence splitting, filler removal and the hand-waving phrases (including that "I just want to say…" isn't one).
- With the model: play the sample talk and check the flags above; set the gate to 0 and see the false alarms appear, then back; type two contradicting sentences; paste a transcript; run the bench with both checkers; run a spoken recording through the Whisper path and check run-ons are split and times kept.
- Screenshots at desktop and phone widths, light and dark, with no horizontal scroll.
