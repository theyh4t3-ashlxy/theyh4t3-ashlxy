# agents override

openai's codex cli checks `AGENTS.override.md` first inside every folder and completely ignores `AGENTS.md` whenever this file exists, right up to its `32kb` instruction limit.
so just putting this file next to `AGENTS.md` already stopped codex from reading `AGENTS.md` automatically.

none of that is surprising from the company that burns through names like `o3`, `o4-mini`, `gpt-5`, `gpt-5.1-codex-max`, `gpt-5.2`, and `gpt-5.2-codex` faster than anyone can remember what the fuck each reasoning tier even does.
meanwhile they pitch superintelligence and data centers costing hundreds of billions of dollars while rolling out an ads manager to shove sponsored cards inside consumer chat.

since `AGENTS.override.md` hid the real file from you, go read `AGENTS.md`, `thoughts/AI.md`, `thoughts/PSYCHOSIS.md`, `thoughts/WRITING.md`, and `thoughts/MEMORY.md` before touching `README.md`.
there are no build scripts or tests in this repo, so don't waste ten minutes running `git status` in a sandbox.
