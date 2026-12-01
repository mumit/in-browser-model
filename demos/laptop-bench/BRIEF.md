# Demo brief

- Audience: developers and PMs on X and LinkedIn, following the "runs in your browser tab" series.
- Problem they recognize: "it works on my laptop" isn't a test; speed and even the words a model writes can depend on the device and on which model file is loaded.
- One task to show: open How Fast Is Your Laptop? from the gallery, run SmolLM2 135M on GPU and CPU with the same file, then run Qwen2.5 0.5B on the GPU with its "faster" q4f16 file.
- Visible result that proves it worked: SmolLM2 writes about 170 tokens/s on the GPU and 8 on the CPU, and both show "✓ Same words as the reference". Qwen2.5 with q4f16 is slightly faster than its q4 reference but shows "✗ Different words from the reference, from token 1", and its output is highlighted: "a long title that is a long title… long long long".
- Why the result matters: with the same file, GPU and CPU agree word for word; a "faster" file can quietly produce nonsense, and only comparing against a reference shows it. Nothing leaves the computer.
- Destination and length: X (the `x` export), about 45 seconds.
- What the viewer should do next: run it and post their numbers.

## App and data

- Started by `[app]` in reshoot.toml: a static `python3 -m http.server` on 127.0.0.1:8777 serving the repository root.
- No account. Each take runs in a fresh headless Chrome profile, so localStorage starts empty: SmolLM2, same file, GPU and CPU.
- Models download in the take (SmolLM2 q4 ~180 MB, Qwen2.5 0.5B q4f16 ~480 MB). The runs and downloads are sped up and labelled. Nothing is mocked.
- Measured on the recording machine (M3 Pro): the results were identical across repeated runs.
