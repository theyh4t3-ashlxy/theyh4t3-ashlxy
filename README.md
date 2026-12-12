# ashley

high schooler running on borrowed compute and whatever free tiers still have quota left on a tuesday night. i never bothered learning how to program properly. most of what ends up here comes from watching models break their own guardrails for unrelated reasons and telling them to regenerate qml until something compiles or renders without throwing errors.

## what i do

- **no docs:** i have never read an official manual from top to bottom. when a command throws an error or rejects a flag, i screenshot the terminal window, paste the png straight into a chat box, and ask what broke. if the model tells me to read the documentation or links a dead wiki page with no copyable command, i close that tab and start over until another model gives me working code without assigning homework.
- **resource consumer:** anti-ai voters spent the fall blocking data centers on midterm ballots over higher electric bills and water strain, while people on video apps keep saying every prompt boils half a liter of water or burns down a rainforest. consumer ddr5 also went up roughly 500% over the past year, and all of that hardware sits in server farms so i can burn two hundred thousand thinking tokens in forty minutes trying to center one `<div>` on a webpage without breaking the navbar next to it. if you want the rest of my thoughts on `.NO_AI` policies, orbital data centers, and where i land on all of it, check [`thoughts/AI.md`](thoughts/AI.md). the markdown rulebook thing gets its own file in [`AGENTS.md`](AGENTS.md).
- **velocity:** local subagents are supposed to give you 10x engineering speed while executives promise agi within two years. what happens on my screen is twenty minutes of an agent editing the wrong file and inventing hyprland window flags that were deprecated three releases ago. after that it writes a confident summary claiming the desktop reloaded cleanly while my monitor sits blank except for one floating terminal.
- **maintenance:** practically none. when somebody else's tool or package breaks, i blame upstream and start a new thread. the obvious edge case is when one of my own repositories is the upstream someone else cloned or depends on, since blaming upstream would mean blaming myself. when that happens i blame whichever model generated the commit, blame the user's setup, or leave the issue open until someone else fixes it.

## tools

- **[google antigravity](https://antigravity.google):** runs parallel local subagents across my project folders that rename working functions without asking, invent config keys out of nowhere, and leave behind a walkthrough artifact claiming every check passed on a repo with zero test scripts. once a bad loop burns through my weekly compute allowance, it locks me out until the reset window comes back around.
- **[google ai studio](https://aistudio.google.com):** the browser tab where i paste broken files by hand after antigravity hits its weekly cap or wrecks a directory. nothing in the browser can touch my local disk directly, which lets me read what gemini 4 hydrogen prints out before pasting anything back in. the free tier also holds up even when i have been stuck on the same broken layout for three hours.
- **hardware:** a newer thinkpad, and that is all anyone needs to know. why the fuck does anyone need to leak their whole machine fingerprint in a public readme like they are handing out a lumma stealer log for free? strangers do not need to know your thinkpad's bios firmware version, exact laptop sku, operating system build, or local directory tree just to browse a repo. keeping it vague protects basic opsec, even if people on `r/thinkpad` still complain that i did not buy a used 2018 t480 so i could swap two batteries by hand and overpay for 64gb of ddr4 inside an old chassis with a dim 250-nit screen that turns unreadable near a window.

## support

- **if it works:** leave the files alone and do not update dependencies right before anything important.
- **if it breaks:** let your coding agent try to fix it and open a pull request touching forty unrelated files across the repo. i am not reading the diff or the traceback. if i have to respond, i paste the pull request link into another chat to ask whether anything looks broken, which means two separate agents end up reviewing each other while neither human looks at a line of code. if your agent tried to follow [`AGENTS.md`](AGENTS.md) or added a new markdown instruction file, i am closing the pull request on sight.

## stars

if you star a repository, i will open an empty tab, ask gemini to draft a polite thank you note that sounds mildly grateful without looking desperate, skim the first two lines, and close the window without sending anything. even when an automated account stars ten of my repositories in thirty seconds, gemini drafts the exact same generic paragraph anyway and nobody gets a reply.
