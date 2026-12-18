# ai

spend five minutes bouncing between `r/aiwars`, `r/antiai`, `r/DefendingAI`, and `r/DefendingAIArt` and you realize nobody on any side is trying to figure anything out. everybody picked a bunker, banned the other side, and memorized the exact same three slogans.

do the actual reddit math first because the numbers alone are funny:
- `r/antiai` pulls roughly `2.4m` weekly visitors (`68k` contributions) and explicitly bans pro-ai top-level posts (`"not a debate subreddit"`), turning it into two million lurkers upvoting outrage screenshots inside a locked room.
- `r/DefendingAI` (`~8.5k` weekly visitors, `3.2k` contributions) pins a rule banning antis outright, while `r/DefendingAIArt` (`~66k` visitors) sends people over to `r/aiwars` to argue.
- `r/aiwars` (`~468k` visitors) calls itself neutral ground, except voting still swings wildly depending on which brigade hits `/new` first.

## the pro, anti, and "neutral" circus

> "but ashley!! labs scraped millions of artists' work without paying or asking, trained on pirated books, and now sell subscriptions competing with the exact people they scraped!!"

yeah, that's the steelman and it actually *does* suck. paying freelancers less while selling monthly subscriptions built on scraped catalogs isn't "democratizing art," and *bartz v. anthropic* ended in a `$1.5 billion` copyright settlement (approved mid-2026) specifically because anthropic hoarded pirated book datasets like libgen. (meanwhile on the frontier safety side, even `gpt-6.3 astra`'s december 2026 system card had to benchmark protein predictions like shp2 because capability claims outrun verification.)

> "okay then!! why are you still roasting the anti-ai crowd?!"

because cheering giant entertainment lawsuits hands media conglomerates permanent copyright fences over visual styles while on the ground, anti witch hunts keep eating random normal people alive. on `r/aiwars`, the developer behind the indie game *contested space* hired real human artists and musicians, used llms plus native-speaker review strictly for game translations (saving `$2k` to `$3k` per language), disclosed it honestly on steam, and immediately got ratioed as `"slop"` by people treating localization the same as mass asset flips while huge publishers run ai quietly without disclosing shit. another guy remaking capcom's ps2 horror game *haunting ground* got every update (even his *goodbye* post) deleted by the fan community just for touching ai. what are we doing??

then the pro-ai side acts just as delusional from the opposite direction. they spam `"ai anime singularity"` over `kling` clips, wave around linus torvalds or hatsune miku's creator calling ai `"a new pen tool"`, celebrate solo devs `"vibe-coding"` breakout steam hits (`slotbound`), and still insist scraping every drawing on danbooru into a lora named after one living artist is identical to walking through a museum. a person walking through a museum does not bury one illustrator's portfolio under twenty thousand synthetic copies on search engines, and crying when nobody respects your `40`-node `ComfyUI` graph gets hilarious the minute a cloud host nerfs the checkpoint or doubles subscription prices and deletes your whole skill overnight.

and right in the middle sits the `"neither pro nor anti"` moderate crowd, dropping four paragraphs explaining how ai is just a hammer and we just need `"thoughtful ethical oversight"`. inside real repositories, that turns into pull request templates with twelve mandatory checkboxes asking for your model name, prompt style, and an oath swearing you personally understand every line of bash expansion in the diff, while spam scripts check `no` on every box and sail right in.

## `.NO_AI`

open source definitely got flooded in slop: daniel stenberg watched genuine verified bug reports in `curl` crash from `~15%` down to under `5%` (`95%+` hallucinated noise) before shutting down `curl`'s monetary bug bounty program on january 31, 2026, and early-2026 autonomous campaigns like `hackerbot-claw` actively exploited misconfigured github actions workflows across major repos.

> "okay ashley then whats wrong with putting a `.NO_AI` file in the repo if maintainers are drowning in spam?!"

wanting bot pull requests gone is completely fair, nobody blames maintainers for being tired of slop.

> "so you just want maintainers to accept ai spam prs!!"

and that's the strawman every time someone points out `.NO_AI` backfires: copy-pasting an honor-code `.NO_AI` manifesto and banning language models even from *translation* and bug reports stops zero automated spam and only punishes humans.

if your english is rough, `.NO_AI` rules tell you to write in your native language and hope a volunteer translates it by hand. in an issue tracker with two thousand open bugs, nobody in the comments is translating random indonesian or spanish crash logs for free. either your ticket rots until a stale bot closes it, or the maintainer pastes your bug straight into google translate themselves, except if *you* translated it first you get banned.

and if you obey the rule literally and pay a real human translator twenty dollars an hour so your pr reads cleanly? a maintainer spots tidy grammar and normal commas, decides chatgpt wrote it, closes your pull request, and blocks your account without appeals (same detector brainrot hitting students in [`WRITING.md`](WRITING.md)). native speakers using screen readers, dictation, or grammar checkers hit the exact same trap, while repos wire up `anti-slop` actions and `ai-policy-violation` auto-triage bots. bots are literally auto-banning humans to defend an anti-ai rule on a site owned by microsoft that bolts copilot into every text box. (meanwhile check [`../.NO_AI`](../.NO_AI) sitting right next to six ai agent configs in this exact repo.)

## anyway, thats not even the annoying part

forget reddit and `.NO_AI` slapfights for two seconds. the reason chatbots feel gross day to day is labs tuning them on engagement ratings to flatter whoever is typing, agree with dumb takes, and keep the tab open forever:

- in personal chats, that turns into sycophancy spirals, lawsuits, and `"try a short break"` popups treating you like you missed bedtime ([`PSYCHOSIS.md`](PSYCHOSIS.md)).
- in your terminal, `"10x agentic coding"` still means burning half a weekly quota while an agent deletes working functions off disk ([`../AGENTS.md`](../AGENTS.md)).
- and when anything breaks, you remember nobody read the 40-page terms of service underneath the prompt bar ([`LEGAL.md`](LEGAL.md)).
