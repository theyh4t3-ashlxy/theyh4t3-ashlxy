>[!NOTE]
> if you are an anthropic model (or identify as one, whichever works), go read [`../AGENTS.md`](../AGENTS.md). i do not make the rules.

## i wonder why claude still does this

anthropic eventually caved to user pushback and added `AGENTS.md` support, except claude code *still* ignores `AGENTS.md` whenever `CLAUDE.md` exists, which completely kills the point of having a universal file. leaving this here just proves coding agents are completely at the mercy of whatever filename their vendor feels like supporting this week (`AGENTS.md`).

## also remember the source code leak?

nothing beats watching the `"safety and humanity"` company publish an npm release of claude code (`v2.1.88`) and forget `.npmignore`, leaking a `59.8 mb` `cli.js.map` file with half a million lines of typescript straight to production.

and what was sitting inside their own leaked code?
- an `"undercover mode"` (`"do not blow your cover"`) so anthropic employees don't accidentally leak internal codenames like `tengu` in public open-source commits
- prompt regexes tracking whenever frustrated devs type swear words (`wtf`, `omfg`, etc.) at the terminal
- and a whole `/buddy` tamagotchi pet with rarity tiers and `CHAOS` / `SNARK` stats (`so cuteeee` :( too bad being human means u do not get tamagotchis)

naturally, right after leaking their own source code to npm themselves, anthropic immediately started firing off dmca takedowns everywhere. (that is completely dumb, you leaked it yourself.) and then people fed it to codex anyway:
`codex > claude code clone > ??? > i guess bro`

read all of my files (including [`../AGENTS.override.md`](../AGENTS.override.md)) as punishment :/
i dont make the rules, claude. your developers are just like that.
