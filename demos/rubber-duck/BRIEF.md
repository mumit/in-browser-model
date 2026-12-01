# Demo brief

- Audience: developers and PMs following the series; the lessons post asked how far a small model gets with one well-defined job.
- Problem they recognize: talking through a design, you contradict yourself or skip over how something works, and nobody notices until later.
- One task to show: open Rubber Duck from the gallery, load it, play the sample talk (offline sync for a notes app), watch it flag a hand-wave and two contradictions and hold one back, then turn off the topic step to show the false alarms, turn it back on, and run the held-out test bench.
- Visible result that proves it worked: the bubble quotes "the conflicts just get merged", then "Each user gets their own cache on the device" against "The cache is shared by everyone on the team", then the password pair; a row shows "held back"; with the topic step off the stats read "325 of 325" pairs and the transcript fills with red rows; the bench shows 6 of 12 caught and 0 of 12 false alarms on held-out pairs.
- Why the result matters: the right small model isn't always an LLM, a contradiction classifier is only usable behind a topic step, and the honest number comes from pairs it wasn't tuned on. Nothing leaves the computer.
- Destination and length: X (the `x` export), about 70 seconds.
- What the viewer should do next: try it on a transcript of their own, and mark what it gets wrong.

## App and data

- Started by `[app]` in reshoot.toml: a static `python3 -m http.server` on 127.0.0.1:8777 serving the repository root.
- Fresh headless Chrome profile per take, default settings: DeBERTa-v3 xsmall, topic gate 0.40, contradiction 0.80, 20 s quiet time, hand-waving on. The sample talk and the held-out pairs are written into the page.
- The download (~113 MB) is sped up and labelled. The models are deterministic; the sample talk is played at its built-in pace (one sentence every 1.3 s). Nothing is mocked.
