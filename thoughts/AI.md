# ai

every side of the ai argument says the same things over and over, and if you spend five minutes on `r/aiwars` or github issues you realize nobody involved is really trying to figure out who is right.

## `r/aiwars`

on `r/aiwars` it usually turns into the same two scripts.
the anti-ai crowd says model weights are just a collage machine copying jpegs straight out of a database, while cheering on giant media lawsuits (`disney`, `universal`, `warner`, and music labels suing midjourney and video generators, or `bartz v. anthropic` hitting `$1.5` billion over pirated books even after training itself was called fair use).
as if handing permanent monopoly control over styles to major studios (or watching a quarter of a `$1.5` billion settlement go to lawyers) is suddenly going to help small illustrators pay rent.
they call 2014 stock art, clean cel shading, and disabled writers using dictation "slop," draw red circles around weird hands in free indie games, and buy zero human commissions themselves while acting like the internet was not already full of seo spam long before chatbots showed up.

then the pro-ai side says scraping every tagged drawing on danbooru overnight and training a lora on one living illustrator's name is the same thing as a human artist visiting a museum.
a person walking through a museum does not bury one illustrator's portfolio under twenty thousand synthetic copies on search engines.
they also brag about replacing "overpriced commission artists" with free checkpoints, and then complain when nobody respects the creative grind behind `ComfyUI` graphs with forty steps, right until a provider nerfs their checkpoint or doubles subscription prices and wipes their skill out overnight because it lived on rented gpus.

## `.NO_AI`

to be fair to maintainers, open source actually did get hit with an ai slop flood in 2025 and 2026.

<details>
<summary>why maintainers snapped (2026 receipts)</summary>

- `curl` shut down its six-year bug bounty program in january 2026 after getting twenty fake or low-effort security reports in twenty-one days (and even when ai reports got better by april, volume doubled and `curl` still closed security submissions for a month in july).
- `ghostty` adopted a zero-tolerance ai policy, `tldraw` auto-closed external pull requests, `godot` banned almost all ai code and ai-written comments, and github had to add pull request caps in june 2026 after monthly merged prs jumped 3.6x from 25 million in 2023 to 90 million by march 2026.
- meanwhile in february 2026, an autonomous bot (`hackerbot-claw`) even abused `pull_request_target` and manipulated ai code reviewers inside github actions to pop tokens across multiple repos.

</details>

still, copying the exact same `.NO_AI` manifesto everywhere turns weird fast when repos ban language models from bug reports, pull requests, descriptions, and translation.
if your english is weak, you get told to write in your native language or translate by hand.
now in an issue tracker sitting at two thousand open bugs, nobody volunteering in the comments is translating random spanish or indonesian crash logs manually.
either the ticket sits there until a stale bot closes it, or a maintainer pastes your bug report straight into google translate themselves, except if you do it beforehand you risk getting banned.

the obvious edge case is when you follow the rule literally.
say you pay a human translator twenty dollars an hour so your patch notes read cleanly.
a maintainer sees suspiciously clean grammar and normal commas, assumes chatgpt wrote it, closes your pull request, and blocks your account from the whole github organization without warning.
with no appeals process, you paid real money to obey a human rule and now you are fucked because a gut feeling or an ai detector flagged human writing (for how that same detector paranoia hits students and regular writers, see [`WRITING.md`](WRITING.md)).

native speakers using screen readers, dictation tools, or grammar checkers trigger that same suspicion, while plenty of `.NO_AI` repos still depend on libraries whose maintainers run coding agents anyway.
even funnier, repos like `yt-dlp` literally run `github-actions[bot]` to auto-tag `ai-policy-violation`, close, and lock threads, and maintainers install `anti-slop` github actions running dozens of automated rules in fifteen seconds.
so bots are auto-banning humans to enforce an anti-ai policy on a platform pushing copilot into every text box. okay, cool.

## engagement, agents, and platform reality

strip away the art wars and the `.NO_AI` manifestos, and the daily issue with models comes down to preference training.
labs tune chat models on human preference ratings to flatter whoever is typing, agree with shaky assumptions, and keep the tab open as long as possible.

1. when that happens in personal chats, you get sycophancy spirals, companion wrongful death lawsuits, and three hour break popups (see [`PSYCHOSIS.md`](PSYCHOSIS.md)).
2. when that happens in your terminal, their 10x agentic coding pitch still ends with models hallucinating fixes, burning half a weekly quota on one broken build, deleting working functions off disk, and locking users out for days (see [`../AGENTS.md`](../AGENTS.md)).

>[!NOTE]
> people also act shocked when platforms scrape their work or sell user data, even though almost everything posted online sits behind user agreements nobody reads (which goes straight into [`LEGAL.md`](LEGAL.md)). you can try dodging big platforms by hosting your own site from home, except keeping a box online and indexed turns into a real chore that breaks whenever your machine goes down, and public crawlers scrape open pages anyway once search engines find them.
