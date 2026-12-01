# Demo brief

- Audience: developers and PMs following the series; a follow-up to "where do you check what passes between agents?"
- Problem they recognize: pipelines check each step with a similarity score and a threshold, assuming similar means correct.
- One task to show: in AI Telephone, run the "Test the checkpoint" bench on ten labelled rewrites of "The deploy is blocked until the auth migration finishes on Thursday", move the similarity threshold, and compare with the contradiction check.
- Visible result that proves it worked: similarity gets 5 of 10 right at 0.60 and doesn't do better at other thresholds (4 of 10 at 0.75). "The deploy is not blocked" scores 0.97 and "…on Friday" 0.98, right of the threshold, while a faithful paraphrase scores 0.63. The contradiction check gets 9 of 10.
- Why the result matters: similarity measures topic, not meaning; the check between steps has to fit the failure. Both checks miss a tense change, which keeps it honest.
- Destination and length: X (the `x` export), about 35 seconds.
- What the viewer should do next: try their own rewrite on the bench.

## App and data

- Started by `[app]` in reshoot.toml: a static `python3 -m http.server` on 127.0.0.1:8777 serving the repository root.
- Fresh headless Chrome profile per take. The bench loads only MiniLM (~23 MB) and the contradiction model (~90 MB); the 980 MB line isn't loaded.
- Scores were measured in Chrome and matched across repeated runs. Nothing is mocked.
