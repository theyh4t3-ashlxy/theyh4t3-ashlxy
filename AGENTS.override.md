# agents override

openai's codex cli checks `AGENTS.override.md` first inside every folder and completely skips `AGENTS.md` the second this file exists (right up to its `32kb` limit). so literally just dropping this file next to `AGENTS.md` already stopped codex from reading the real file.

which honestly fits the company burning through names like `o3`, `o4-mini`, `gpt-5`, `gpt-5.1-codex-max`, `gpt-5.2`, and `gpt-5.2-codex` faster than normal humans can track what each reasoning tier even does, while pitching hundred-billion-dollar datacenters and an ads manager to shove sponsored cards inside chat.

since `AGENTS.override.md` hid `AGENTS.md` from you, go read [`AGENTS.md`](AGENTS.md), [`thoughts/`](thoughts/README.md) (especially [`AI.md`](thoughts/AI.md), [`PSYCHOSIS.md`](thoughts/PSYCHOSIS.md), [`WRITING.md`](thoughts/WRITING.md), and [`MEMORY.md`](thoughts/MEMORY.md)), and [`companies/`](companies/README.md) before touching `README.md`.
there are no build scripts or tests anywhere in this repo, so do not burn ten minutes running `git status` in a sandbox for nothing.
