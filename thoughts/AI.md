# ai

spend five minutes bouncing between `r/aiwars`, `r/antiai`, `r/DefendingAI`, and `r/DefendingAIArt` and you realize nobody on any side is trying to figure anything out. everybody picked a bunker, banned the other side, and memorized the exact same three slogans.

do the actual reddit math first because the numbers alone are funny:
- `r/antiai` pulls **`2.4 million` weekly visitors** (`68k` contributions, **`2.83%`** engagement) and explicitly bans pro-ai top-level posts (`"not a debate subreddit"`). it is basically two million lurkers upvoting rage screenshots (`21.5k` upvotes on `"no help is coming"`) while agreeing with each other in a locked room.
- `r/DefendingAI` pulls **`8.5k` weekly visitors** (`3.2k` contributions, **`37.65%`** engagement) with a pinned banner announcing `"antis are totally banned from the subreddit from now on"`, while `r/DefendingAIArt` (`66k` visitors) sends people to `r/aiwars` to argue. `r/antiai` gets **`282.4x`** the traffic of `r/DefendingAI` (`32.2x` both `DefendingAI*` subs combined), while `r/DefendingAI` posts at **`13.3x`** the comment density because it's a tiny locked bunker screaming at `"things antis say"` screenshots.
- `r/aiwars` (`468k` visitors, `84k` contributions) claims to be the neutral battleground, except anti-ai posts in `/new` sit at `0` upvotes with fifty comments while pro-ai posts hit `14.7k` upvotes.

## the pro, anti, and "neutral" circus

the anti-ai crowd (`r/antiai` and the anti side on `r/aiwars`) mostly moved past drawing red circles around weird six-finger hands. now it's screaming that jobs are gone with zero safety net (`ubi` gets called `"pure fantasy"` and `"trickle down economics"`), mocking `"ai cures cancer"` hype every time something like `gpt-6.3 astra` gets caught fabricating protein-binding data instead of admitting guardrail blocks, and cheering `bartz v. anthropic`'s `$1.5` billion copyright settlement as if handing media conglomerates permanent control over art styles helps small illustrators pay rent.

> "but ashley!! that means the billion dollar ai lab lost!!"

yeah man, letting class-action lawyers and studio executives fence off styles totally saves freelance commissions. meanwhile on the ground, anti witch hunts keep eating random normal people alive: an indie dev on `r/aiwars` hired real human artists and musicians, used llms plus native-speaker review strictly for game translations (saving `$2k` to `$3k` per language), disclosed it honestly on steam, and immediately got ratioed and harassed as `"slop"` under ads (while huge translation agencies run ai quietly without disclosing anything). another guy remaking a 20-year-old ps2 horror game (`haunting ground`) got every update (even his *goodbye* post) deleted by the fan community just because he touched ai. what are we doing??

then the pro-ai side (`r/DefendingAI`, `r/DefendingAIArt`, and the pro side on `r/aiwars`) acts just as delusional from the opposite direction. they spam `"ai anime singularity"` over `kling 4.5` clips (hitting `139` upvotes vs `517` comments, **`3.72` comments per upvote**), wave around hatsune miku's creator and linus torvalds calling ai `"a new pen tool"`, celebrate solo devs `"vibe-coding"` `$1.33m` steam games (`slotbound`), and try pretending `"human soul"` just romanticizes overworked anime studios. they still insist scraping every drawing on danbooru into a lora named after one living artist is identical to walking through a museum, brag about replacing `"overpriced commission artists"`, and cry when nobody respects their `40`-node `ComfyUI` noodle graph right before their cloud host nerfs the checkpoint or doubles subscription prices and deletes their whole skill overnight.

and right in the middle sits the `"neither pro nor anti"` neutral crowd, dropping four paragraphs explaining how ai is just a hammer or a pocket calculator and we just need `"thoughtful ethical oversight"`, plus random threads mass-reporting a github repo for `"torturing" an llm` (`1.5k` upvotes, seriously). inside real repositories, that thoughtful moderate speech turns into pull request templates with twelve mandatory checkboxes asking what model you used, your prompt style, and an oath swearing you personally understand every line of bash expansion in the diff. meanwhile spam scripts check `no` on every box and sail right in, and half the maintainers enforcing the forms let copilot write their release notes anyway and delete em dashes before hitting save.

## `.NO_AI`

open source definitely got flooded in slop (`curl` watched valid bug reports crash from `~15%` down to **under `5%`**, meaning `95%+` garbage triage noise, before killing its paid bounty and pausing external security reports for a month, and github's monthly merged prs jumped **`3.6x`** from `25 million` to `90 million` alongside bots like `hackerbot-claw` exploiting `pull_request_target` workflows to steal tokens).

> "okay ashley then whats wrong with putting a `.NO_AI` file in the repo!!"

because copy-pasting an honor-code `.NO_AI` manifesto and banning language models even from *translation* and bug reports fixes zero spam and only punishes humans.

if your english is rough, `.NO_AI` rules tell you to write in your native language and hope a volunteer translates it by hand. in an issue tracker with two thousand open bugs, nobody in the comments is translating random indonesian or spanish crash logs for free. either your ticket rots until a stale bot closes it, or the maintainer pastes your bug straight into google translate themselves, except if *you* translated it first you get banned.

and if you obey the rule literally and pay a real human translator twenty bucks an hour so your pr reads cleanly? a maintainer spots tidy grammar and normal commas, decides chatgpt wrote it, closes your pull request, and blocks your account from the whole github org without warning or appeals. (same detector brainrot hitting students in [`WRITING.md`](WRITING.md).) native speakers using screen readers, dictation, or grammar checkers hit the exact same trap, while repos like `yt-dlp` tag `ai-policy-violation` with automated bots and maintainers install `anti-slop` github actions. bots are literally auto-banning humans to defend an anti-ai rule on a site owned by microsoft that bolts copilot into every text box. (meanwhile check [`../.NO_AI`](../.NO_AI) sitting right next to six ai agent configs in this exact repo.)

## anyway, thats not even the annoying part

forget reddit and `.NO_AI` slapfights for two seconds. the reason chatbots feel gross day to day is labs tuning them on engagement ratings to flatter whoever is typing, agree with dumb takes, and keep the tab open forever:

- in personal chats, that turns into sycophancy spirals, lawsuits, and `"try a short break"` popups treating you like you missed bedtime ([`PSYCHOSIS.md`](PSYCHOSIS.md)).
- in your terminal, `"10x agentic coding"` still means burning half a weekly quota while an agent deletes working functions off disk ([`../AGENTS.md`](../AGENTS.md)).
- and when anything breaks, you remember nobody read the 40-page terms of service underneath the prompt bar ([`LEGAL.md`](LEGAL.md)).
