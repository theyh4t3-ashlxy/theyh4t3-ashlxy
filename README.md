# ashley

high schooler running on borrowed compute and whatever free tiers still have quota left on a tuesday night.
i never bothered learning how to program properly. most of what ends up here comes from watching models break their own guardrails and telling them to regenerate qml until something compiles or renders without throwing errors.

## how i "code"

i have __never__ read an official manual from top to bottom.
when a command throws an error or rejects a flag, i screenshot the terminal, paste the png straight into a chat box, and ask what broke. if the model tells me to "read the documentation" or links a dead wiki page with no copyable command, i close the tab and start over until another model gives me working code without assigning homework.

local subagents are supposed to give you `10x` speed while executives promise agi in two years.
what actually happens on my screen is `20` minutes of an agent editing the wrong file and inventing hyprland window flags that were deprecated three releases ago. after that, it writes a confident summary claiming the desktop reloaded cleanly while my monitor sits blank except for one floating terminal.

for maintenance, there is basically none. when somebody else's tool or package breaks, i blame upstream and open a new chat.
the obvious edge case is when one of my own repos _is_ the upstream someone else cloned or depends on, since blaming upstream would mean blaming myself. when that happens, i just blame whichever model wrote the commit or leave the issue open until someone else fixes it.

## tools

most of the time i use [google antigravity](https://antigravity.google), which runs local subagents across my folders that rename working functions without asking and leave behind a walkthrough claiming every check passed on a repo with zero tests. once a bad loop burns through my weekly quota, i'm locked out until the reset timer comes back around.

after antigravity hits its weekly cap or bricks a folder, i switch to [google ai studio](https://aistudio.google.com) in the browser and paste broken files in by hand. nothing in the browser can touch my disk directly, so i can actually read what gemini prints out before pasting anything back in, and the free tier holds up even when i've been stuck on the same broken layout for three hours.

for hardware, i use a newer thinkpad, and that's all anyone needs to know.
why the fuck do people leak their whole machine fingerprint in a public readme like they're handing out a lumma stealer log for free? strangers do not need your bios version, exact laptop sku, or local folder tree just to look at a repo. keeping it vague is basic opsec, even if people on `r/thinkpad` still cry that i didn't buy a used 2018 `t480` so i could swap two batteries by hand and overpay for `64gb` of ddr4 in an old frame with a dim `250-nit` screen that turns unreadable near a window.

## thoughts

if you want my actual rants instead of a bio, they live in [`thoughts/`](thoughts):

- [`thoughts/AI.md`](thoughts/AI.md) for `r/aiwars`, `.NO_AI` repo bans, orbital data centers, and forced arbitration in terms of service
- [`thoughts/WRITING.md`](thoughts/WRITING.md) for ai detectors in schools and why the schooling model already failed
- [`thoughts/MEMORY.md`](thoughts/MEMORY.md) for the samsung, sk hynix, and micron ram price fixing class action (plus [`.openai/PODCAST.md`](.openai/PODCAST.md) for the "ram altman" clip)
- [`thoughts/PSYCHOSIS.md`](thoughts/PSYCHOSIS.md) for companion bots and ai delusions
- [`AGENTS.md`](AGENTS.md) (and [`AGENTS.override.md`](AGENTS.override.md)) for why `400` line markdown rulebooks make coding agents worse

## support & stars

if something here works, leave the files alone and don't update dependencies right before anything important.
if it breaks, let your coding agent try to fix it and open a pr touching `40` unrelated files. i am not reading the diff or the traceback. if i have to reply, i just paste the pr link into another chat and ask if anything looks broken, which means two separate agents end up reviewing each other while neither human reads a line of code. (if your agent tried to follow [`AGENTS.md`](AGENTS.md) or added a new markdown instruction file, i am closing the pr on sight.)

>[!NOTE]
> if you star a repo, i will open an empty tab, ask gemini to draft a polite thank you note that sounds mildly grateful without looking desperate, skim the first two lines, and close the window without sending anything. even when a bot stars `10` of my repos in `30` seconds, gemini drafts the exact same paragraph anyway and nobody gets a reply.
