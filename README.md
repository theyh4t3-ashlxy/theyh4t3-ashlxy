# ashley

high schooler running on borrowed compute and whatever free tiers still have quota left on a tuesday night. i never bothered learning how to program properly. most of what ends up here comes from watching models break their own guardrails for random unrelated reasons and telling them to regenerate qml until something compiles or renders without throwing errors.

## what i do

- **no docs:** i have never read an official manual from top to bottom. when a command throws an error or rejects a flag, i screenshot the terminal window, paste the png directly into a chat box, and ask what went wrong. if the model tells me to check the documentation or links to a dead wiki page with no copyable command, i close that tab and start over until another model gives me working code without assigning homework.
- **resource consumption:** voters across the country spent the fall blocking data centers on midterm ballots over higher electric bills and municipal water strain, and consumer ddr5 memory prices climbed roughly 500% over the past year. all of that hardware is sitting in server farms somewhere so i can burn through two hundred thousand thinking tokens in forty minutes asking a model to center one `<div>` on a webpage without breaking the navigation bar next to it. longer thoughts on anti-ai policies, orbital data centers, and my own stance live in [`AI.md`](AI.md), and the markdown rulebook craze gets its own file in [`AGENTS.md`](AGENTS.md).
- **velocity:** local subagents are supposed to deliver 10x engineering speed while executives promise agi within two years. what usually happens on my screen is twenty minutes of an agent editing the wrong config file and inventing hyprland window flags that were deprecated three releases ago. after that it writes a confident summary claiming the desktop reloaded cleanly while my monitor sits completely blank except for one floating terminal.
- **maintenance:** practically none. when somebody else's tool or package breaks, i blame upstream and start a new thread. the obvious edge case is when one of my own repositories happens to be the upstream someone else cloned or depends on, since blaming upstream would mean blaming myself. in that situation i blame whichever language model generated the commit, blame the user's local environment for running an untested setup, or leave the issue open until someone else fixes it.

## tools

- **[google antigravity](https://antigravity.google):** runs parallel local subagents across my project folders that rename working functions without asking, invent configuration keys from thin air, and leave behind a neat walkthrough artifact claiming every check passed on a repository that has zero test scripts. once a bad loop burns through my weekly compute allowance, it locks me out until the reset window comes back around.
- **[google ai studio](https://aistudio.google.com):** the browser tab where i paste broken files by hand after antigravity hits its weekly cap or mangles a directory beyond recovery. nothing in the browser can touch my local disk directly, which lets me read what gemini 4 hydrogen outputs before pasting anything back in. the free tier also holds up even when i have been stuck on the same broken layout for three hours straight.
- **hardware:** a newer thinkpad, and that is all anyone needs to know. people on github love turning their profile readme into a free lumma stealer log by listing their exact laptop sku, bios firmware version, operating system build, and local directory tree right below their bio. strangers browsing a public repository do not need a full hardware fingerprint just to read a readme. keeping it vague protects basic opsec, even if people on `r/thinkpad` still complain that i did not buy a used 2018 t480. apparently i am missing out on swapping two batteries by hand and overpaying for 64gb of ddr4 inside an old chassis with a dim 250-nit screen that turns unreadable near a window.

## support

- **if it works:** leave the files alone and avoid updating dependencies right before anything important.
- **if it breaks:** let your coding agent try to repair it and open a pull request touching forty unrelated files across the repository. i am not reading the diff or the traceback. if i have to respond, i paste the pull request link into a separate chat to ask whether anything looks broken, meaning two separate agents review each other while neither human looks at a line of code. if your agent tried to follow [`AGENTS.md`](AGENTS.md) or added a new markdown instruction file, i am closing the pull request on sight.

## stars

if you star a repository, i will open an empty tab, ask gemini to draft a polite thank you note that sounds mildly grateful without looking desperate, read the first two lines, and close the window without sending anything. even when an automated account stars ten of my repositories in thirty seconds, gemini drafts the exact same generic paragraph anyway and nobody gets a reply.
