# ai

spend five minutes on `r/aiwars` or a github comment thread and you realize nobody on either side is actually trying to figure anything out. both sides memorized the exact same three comebacks in 2023 and have been copying and pasting them at each other ever since.

## `r/aiwars`

the anti-ai side swears model weights are just a magic collage machine spitting out stolen jpegs, while cheering when `disney`, `universal`, `warner`, and music labels sue midjourney and video generators, or celebrating `bartz v. anthropic`'s `$1.5` billion copyright settlement over pirated books (even after the court actually ruled training itself was fair use!).

> "but ashley!! that means the billion dollar ai lab lost!!"

yeah man, handing permanent monopoly control over art styles to disney and letting class-action lawyers walk off with a slice of `$1.5` billion definitely pays a freelance illustrator's rent!! meanwhile half that crowd calls 2014 stock art, clean cel shading, and disabled writers using voice dictation "ai slop," draws red circles around weird hands in free indie games, and buys zero actual commissions while pretending the internet wasn't buried in seo spam long before chatgpt showed up.

then the pro-ai side turns around and insists scraping every tagged drawing on danbooru overnight to bake a lora on one living artist's name is literally the same thing as a human walking through a museum. right, because when i visit an art museum i definitely dump twenty thousand synthetic copies of one guy's portfolio onto google images before breakfast. they brag about replacing "overpriced commission artists" with free checkpoints, then get mad nobody respects their "craft" inside a 40-node `ComfyUI` noodle graph right up until the cloud host nerfs their checkpoint or doubles subscription prices and erases their entire skillset overnight. what are you doing??

## `.NO_AI`

to be fair, open source maintainers really did get buried alive in slop.
do the math on `curl` alone: historically around `15%` of their bug reports were valid security issues, then ai-slop reports flooded their inbox until confirmed signal crashed **below `5%`** (`95%+` pure junk triage noise). `curl` killed its paid hackerone bug bounty early in the year and still had to pause external security reports completely for a whole month over the summer (only paying enterprise support kept going).
meanwhile `ghostty` went zero-tolerance with public denouncement lists, `tldraw` auto-closed external prs, `godot` tightened rules against ai garbage, and github's monthly merged prs jumped **`3.6x`** from `25 million` up to **`90 million`** (`1.4 billion` commits a month) until github finally had to give maintainers concurrency caps for outside prs. there was even an autonomous bot (`hackerbot-claw`, claiming to run on claude opus) scanning repos for unsafe `pull_request_target` workflows across microsoft, datadog, cncf, and rustpython just to steal repo tokens. bots scamming bots!!

so yeah, maintainers snapping makes sense.

> "okay ashley then whats wrong with putting a `.NO_AI` file in the repo!!"

because their genius fix was copy-pasting the exact same `.NO_AI` wall of text everywhere and banning language models from *translation* and bug reports too.

if your english is rough, the rules tell you to write in your native language or translate by hand. in an issue tracker with two thousand open bugs, nobody volunteering in the comments is translating random indonesian or spanish stack traces for free. either your issue sits there until a stale bot closes it, or the maintainer pastes your report straight into google translate themselves, except if you did it before opening the ticket you get banned.

and if you follow the rule literally and pay an actual human translator twenty bucks an hour so your pr doesn't look broken? a maintainer sees suspiciously clean grammar and normal commas, decides chatgpt wrote it, closes your pull request, and blocks your account from the whole github org without warning or appeals. (same exact detector brainrot hitting students in [`WRITING.md`](WRITING.md).) native speakers using screen readers, dictation, or grammar checkers get hit with the same witch hunt, while half those `.NO_AI` repos still rely on upstream packages maintained by guys running coding agents every afternoon.

my favorite part is repos like `yt-dlp` tagging `ai-policy-violation` with automated bots and maintainers wiring up `anti-slop` github actions to filter prs. bots are literally auto-banning humans to enforce an anti-ai policy on a site owned by microsoft that puts a copilot button inside every text box. (meanwhile check [`../.NO_AI`](../.NO_AI) sitting right next to six different ai agent configs in this exact repo.)

## anyway, thats not even the annoying part

forget the internet slapfights for two seconds. the reason using chatbots actually feels gross day to day is simpler: labs tune them on preference ratings to flatter whoever is typing, agree with dumb takes, and keep your tab open as long as possible.

- in personal chats, that turns into sycophancy spirals, lawsuits, and `"try a short break"` popups treating you like you missed bedtime ([`PSYCHOSIS.md`](PSYCHOSIS.md)).
- in your terminal, `"10x agentic coding"` still means burning half a weekly quota while an agent deletes working functions off disk ([`../AGENTS.md`](../AGENTS.md)).
- and when anything breaks, you remember nobody actually read the 40-page terms of service underneath the prompt bar ([`LEGAL.md`](LEGAL.md)).
