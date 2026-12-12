@../AGENTS.md

# claude

anthropic eventually folded and added native `AGENTS.md` fallback support, except claude code still ignores `AGENTS.md` completely by default whenever a `CLAUDE.md`, `.claude/CLAUDE.md`, or `CLAUDE.local.md` sits anywhere in the directory tree. leaving this file here shuts off that fallback while `@../AGENTS.md` drags the entire `AGENTS.md` essay into context anyway, unless you dug into `/config` to change project instructions yourself.

that fits right alongside the `v2.1.88` npm package where someone forgot `.npmignore`, shipped a 59.8 mb `cli.js.map` source map straight to production, and leaked five hundred thousand lines of typescript. reading through that leak turned up telemetry counting how often users swear at the terminal, an undercover mode for hiding ai attribution on open source commits, and a fucking `/buddy` tamagotchi pet sitting beside the prompt box, right before people fed the leaked source into codex to clone it. even when researchers ran thirty days of simulated psychosis prompts, `claude opus 4.1` ended the conversation without answering on day thirty using a feature anthropic originally built for the model's own welfare.

if an agent loaded this automatically, stop drawing giant `===` ascii divider banners and `Section:` headers inside code files, quit opening every reply with "you are absolutely right" right after breaking working shit, and leave blunt lowercase markdown files alone if someone runs `/init`.
