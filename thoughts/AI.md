# ai

every side of the ai argument says the same things over and over, and if you spend five minutes on `r/aiwars` or github issues you realize nobody involved is really trying to figure out who is right. they just want to dunk on each other and go back to bed.

## `r/aiwars`

on `r/aiwars` it always turns into the exact same two scripts.
the anti-ai crowd says model weights are just a magic collage machine copying jpegs straight out of a database, while cheering on giant media lawsuits (`disney`, `universal`, `warner`, and music labels suing midjourney and video generators, or `bartz v. anthropic` hitting `$1.5` billion over pirated books even after training itself was called fair use).
yeah man, hand permanent monopoly control over art styles to disney and let lawyers pocket a quarter of a `$1.5` billion payout, surely that helps small illustrators pay rent!!
meanwhile they call 2014 stock art, clean cel shading, and disabled writers using dictation "slop," draw red circles around weird hands in free indie games, and buy zero human commissions themselves while pretending the internet was some pure utopia before chatbots showed up (seo spam definitely started in 2023, guys).

then the pro-ai side says scraping every tagged drawing on danbooru overnight and training a lora on one living illustrator's name is literally the same thing as a human artist visiting a museum.
sure bro, a person walking through a museum totally buries one illustrator's portfolio under twenty thousand synthetic copies on google images.
they also brag about replacing "overpriced commission artists" with free checkpoints, and then cry when nobody respects their "craft" behind a `ComfyUI` spaghetti graph with forty steps, right until the cloud provider nerfs their checkpoint or doubles subscription prices and deletes their whole skill overnight because it lived on rented gpus. what are you doing?

## `.NO_AI`

okay look, open source really did get buried in ai slop in 2026.

<details>
<summary>why maintainers actually snapped (2026 receipts)</summary>

- `curl` killed its six-year bug bounty program in january 2026 after getting twenty fake slop reports in twenty-one days (and even when ai reports stopped being total garbage by april, volume doubled and `curl` still shut off security reports for a month in july).
- `ghostty` went zero-tolerance, `tldraw` auto-closed external prs, `godot` banned almost all ai code and ai-written comments, and github had to put pr caps in june 2026 after monthly merged prs jumped 3.6x from 25 million in 2023 to 90 million by march 2026.
- meanwhile in february 2026, an autonomous bot (`hackerbot-claw`) abused `pull_request_target` and tricked ai code reviewers inside github actions to steal tokens. bots tricking bots!!

</details>

so yeah, maintainers losing their minds makes sense on paper.
except what was their brilliant fix?
copy-pasting the exact same `.NO_AI` manifesto into every repo and banning language models even from translation and bug reports.
if your english is weak, you get told to write in your native language or translate by hand.
now in an issue tracker sitting at two thousand open bugs, nobody volunteering in the comments is translating random spanish or indonesian crash logs out of the kindness of their heart.
either the ticket rots until a stale bot closes it, or a maintainer pastes your bug report straight into google translate themselves, except if you did it beforehand you get banned.

the obvious edge case is when you obey the rule literally.
say you pay a real human translator twenty dollars an hour so your patch notes read cleanly.
a maintainer sees suspiciously good grammar and normal commas, decides chatgpt wrote it, closes your pull request, and blocks your account from the whole github organization without warning.
no appeals process, you paid real money to follow a human rule, and now you are fucked because a gut feeling or an ai detector flagged human writing (for how that same detector paranoia ruins students' lives, see [`WRITING.md`](WRITING.md)).

native speakers using screen readers, dictation tools, or grammar checkers trigger that exact same witch hunt, while half these `.NO_AI` repos still depend on upstream libraries maintained by people running coding agents undercover every afternoon.
and my favorite part: repos like `yt-dlp` literally use `github-actions[bot]` to auto-tag `ai-policy-violation`, close, and lock threads, while maintainers install `anti-slop` github actions running dozens of automated rules in fifteen seconds.
so bots are auto-banning humans to defend an anti-ai policy on a site owned by microsoft shoving copilot into every single text box. genius!!

## anyway, heres the actual annoying part

forget `r/aiwars` and `.NO_AI` slapfights for two seconds.
the reason models feel broken day to day is simpler: labs train chatbots on preference ratings to flatter whoever is typing, agree with dumb assumptions, and keep the tab open as long as possible.

1. in personal chats, that turns into sycophancy spirals, companion wrongful death lawsuits, and three hour break popups treating adults like they missed bedtime (see [`PSYCHOSIS.md`](PSYCHOSIS.md)).
2. in your terminal, their "10x agentic coding" pitch still ends with models hallucinating fixes, burning half a weekly quota on one broken build, deleting working functions off disk, and locking you out for days (see [`../AGENTS.md`](../AGENTS.md)).

>[!NOTE]
> people also act shocked when platforms scrape their work or sell user data, even though everything posted online sits behind forty pages of terms of service nobody reads (which goes straight into [`LEGAL.md`](LEGAL.md)). you can try dodging big platforms by self hosting from home, except keeping a box online and indexed turns into a whole chore that breaks the second your machine restarts, and public crawlers scrape open pages anyway once search engines find them.
