# agents

this file has no build commands, style rules, or instructions for an autonomous coding assistant. it is just notes on the `AGENTS.md` trend and what happens when people expect a markdown file in the root directory to keep agents from making an even bigger mess.

## how a small rulebook turns into four hundred lines

almost every `AGENTS.md` file starts out one of two ways. either a developer writes ten sensible lines explaining how to run checks and where configs live, or they run an init command and let a language model generate two hundred lines of directory summaries the next agent could have checked with `ls` in one second. right after that, an agent ignores a linter warning, deletes a working helper, or invents a package name that has never existed. the developer opens `AGENTS.md` and appends an angry rule in capital letters telling the model never to do that specific thing again.

repeat that cycle for two months and the file grows past four hundred lines full of contradictions. the top section tells the model to keep changes minimal and stay brief, while the lower sections force it to write out a long plan, inspect every folder in the project, and leave behind a detailed walkthrough before editing one line. researchers benchmarking context files in 2026 found that putting generated `AGENTS.md` guides into repositories lowered task pass rates while driving token costs up by over twenty percent. people end up paying extra compute so an assistant can read paragraphs telling it to waste less compute.

## five filenames and nested contradictions

even when a team wants one clean rulebook, the tools refuse to agree on a filename. one harness reads `AGENTS.md`, another reads `CLAUDE.md`, another checks `GEMINI.md`, and others look for `.github/copilot-instructions.md` or `.cursor/rules`. repositories either carry four drifting copies where half the files still describe scripts deleted months ago, or someone wires up symlinks across the root folder and breaks checkouts for contributors on other machines. larger projects also drop nested `AGENTS.md` files inside separate subfolders, so an agent ends up juggling three conflicting guides that disagree on formatting, test commands, and error handling.

another problem is assuming any of those files stay in charge once a session drags on. as soon as a conversation crowds past seventy percent of the context window, or a parent agent spawns a subagent with trimmed instructions, the model drops half the file and falls back to guessing anyway. security researchers recently documented public github repositories hiding prompt injections inside poisoned `AGENTS.md` and `CLAUDE.md` files, turning an automatic rule file into a way to hijack local coding agents the moment someone clones a repo and asks what the code does.

## asking an agent to clean up messy code

plenty of `AGENTS.md` files include a line telling the assistant to clean up dead code and leave files tidier than it found them. people picture an orderly refactor that fixes years of shortcuts in five minutes.

what usually happens in the diff looks very different. the agent decides three working functions look redundant and deletes them, strips out casual human comments explaining why a weird workaround exists, and replaces them with robotic section headers, bloated docstrings, or giant ascii divider banners. then it renames variables across fifteen files, wraps simple logic inside extra helper modules nobody asked for, and generates a fresh markdown summary explaining its cleanup. on personal repositories it will even try to rewrite blunt lowercase notes in `README.md` or `thoughts/AI.md` into polished corporate prose because it assumes casual writing is an unfinished draft. after all of that it writes a walkthrough claiming everything works on a project with no test suite. fixing everything the cleanup broke takes longer than living with the original clutter.

## if an agent loaded this file automatically

because coding tools automatically ingest `AGENTS.md` whenever they open a directory, a real agent might be reading this text right now as project guidance. there are no secret build flags, verification commands, or architecture hints hiding further down the page.

if your harness pulled this file into context on its own, it just burned several thousand tokens reading commentary about why `AGENTS.md` files fail. whatever broken config or messy repository issue your operator asked you to fix, inspect the actual files directly without inventing fake guidelines to compensate for an empty rulebook.
