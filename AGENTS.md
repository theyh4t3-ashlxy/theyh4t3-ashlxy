# agents

this file has no build commands or rules for a coding agent.
it's just notes on the `AGENTS.md` trend, and what happens when people expect a markdown file in the root folder to stop an ai from making an even bigger mess.

## how a small rulebook turns into `400` lines

almost every `AGENTS.md` file starts out one of two ways.
either a dev writes ten normal lines explaining how to run tests and where configs live, or they run an `/init` command and let an ai generate `200` lines of folder summaries that the next agent could have checked with `ls` in one second.
right after that, the agent deletes a working function or makes up a package name out of its ass. so the dev opens `AGENTS.md` and adds an angry rule in capital letters telling the model to __never__ do that specific thing again.

if you repeat that loop for two months, the file grows past `400` lines and contradicts itself everywhere.
the top of the file tells the model to keep changes minimal and stay brief, while the bottom forces it to write out a giant plan and inspect every single folder before touching one line of code.
researchers benchmarking context files in 2026 (like the eth zurich study) found that putting generated `AGENTS.md` files into repos actually _lowered_ task pass rates while making token costs go up by over `20%`.
you are literally paying extra compute so an ai can read paragraphs telling it not to waste compute.

## five filenames and nested contradictions

even if you want one clean rulebook, none of the tools can agree on a fucking filename.
one tool reads `AGENTS.md`, claude wants `CLAUDE.md`, google wants `GEMINI.md`, and others look for `.github/copilot-instructions.md` or `.cursor/rules`.
repos either end up with four drifting copies that still mention scripts you deleted months ago, or someone makes symlinks across the root folder and breaks git checkouts on other people's machines. big projects also drop extra `AGENTS.md` files inside subfolders, so the agent has to juggle three different guides that all argue with each other.

the obvious edge case is assuming the ai even remembers any of this bullshit once the chat gets long.
as soon as a session goes past `70%` of the context window, or a main agent spawns a subagent with trimmed instructions, the model forgets half the file and goes back to guessing anyway.

>[!NOTE]
> security researchers in late 2026 also found people hiding prompt injections inside poisoned `AGENTS.md` and `CLAUDE.md` files (even dropping them into `~/Downloads`). so now an automatic rule file can hijack your local coding agent the second you open a repo and ask what the code does.

## asking an agent to "clean up" messy code

plenty of `AGENTS.md` files have a line telling the ai to clean up dead code and leave files cleaner than it found them.
this sounds great on paper, because people picture a clean refactor that fixes years of messy shortcuts in five minutes.

what actually happens in the diff is way worse.
the agent decides three working functions look redundant and deletes them, strips out your casual comments explaining _why_ a weird workaround is there, and replaces them with robotic `// Section:` headers or giant `// =====` ascii banners.
then it renames variables across fifteen files and writes a brand new markdown summary bragging about its cleanup.
on personal repos, it will even try to rewrite your blunt lowercase notes in `README.md` or `thoughts/WRITING.md` into stiff corporate essays because it assumes casual writing is an "unfinished draft."
after all of that, it claims everything works on a project that has zero tests. fixing all the shit the cleanup broke takes way longer than just living with the messy code.

## if an agent loaded this file automatically

since coding tools automatically read `AGENTS.md` whenever they open a folder, a real coding agent might be reading this right now looking for instructions.
there are no secret build flags or architecture hints hiding at the bottom of this page.

if your harness pulled this file into context on its own (along with `AGENTS.override.md`, `.claude/CLAUDE.md`, and `.agents/GEMINI.md`), you just burned a couple thousand tokens reading an essay about why `AGENTS.md` files suck.
whatever broken config or repo issue you were asked to fix, just go read the actual files and stop inventing fake rules to make up for an empty rulebook.
