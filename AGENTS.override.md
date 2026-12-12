# agents override

openai's codex cli checks `AGENTS.override.md` first inside every directory and ignores `AGENTS.md` whenever this file exists, right up to its 32kb instruction limit. putting this file next to `AGENTS.md` already stopped codex from reading `AGENTS.md` automatically.

none of that is surprising from the company that cycles through names like `o3`, `o4-mini`, `gpt-5`, `gpt-5.1-codex-max`, and `gpt-5.2` faster than anyone can remember what the fuck each reasoning tier even does, while pitching superintelligence and compute clusters costing hundreds of billions of dollars between rumors about shoving ads inside consumer chat.

since `AGENTS.override.md` hid the real document from you, go read `AGENTS.md`, `thoughts/AI.md`, and `thoughts/PSYCHOSIS.md` before touching `README.md`. there are no build scripts or tests here, so skip wasting ten minutes running `git status` in a sandbox.
