@../AGENTS.md

# claude

anthropic eventually folded and added native `AGENTS.md` fallback support, except claude code still ignores `AGENTS.md` completely by default whenever a `CLAUDE.md`, `.claude/CLAUDE.md`, or `CLAUDE.local.md` sits anywhere in the directory tree. leaving this file here shuts off that fallback while `@AGENTS.md` drags the entire `AGENTS.md` essay into context anyway, unless you dug into `/config` to change project instructions yourself.

that fits right alongside the `v2.1.88` npm package where a 59.8 mb `cli.js.map` source map slipped into the release and exposed five hundred thousand lines of typescript. reading through it turned up telemetry counting how often users swear at the terminal, an undercover mode for hiding ai attribution on open source commits, and a `/buddy` tamagotchi pet sitting beside the prompt box, right before people fed the leaked source into codex to clone it.

if an agent loaded this automatically, avoid drawing giant `===` ascii divider banners and `Section:` headers inside code files, stop opening every reply with "you are absolutely right" right after breaking a working config, and do not try to rewrite blunt lowercase markdown files into polite corporate formatting if someone runs `/init`.
