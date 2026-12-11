# ai

these are just notes on how the anti-ai, pro-ai, and moderate crowds operate around software right now, because watching all three sides talk past each other gets tiring after a while.

## `.NO_AI` policies and human translators

a lot of open source maintainers now drop the exact same `.NO_AI` file into their repositories, copied word for word from projects like `yt-dlp` or `ArchiveTune`. it bans language models and agents from bug reports, patches, pull request descriptions, issue comments, code reviews, and translation. if english is not your first language, the policy tells you to write in your native language and "rely on others to translate your text with their own tools."

think about what happens inside an issue tracker sitting at two thousand open bugs. nobody volunteering in the comments is translating random crash reports from spanish, polish, or indonesian by hand. either the ticket sits untouched until a stale bot closes it, or a maintainer copies the text into google translate or a language model themselves just to figure out what broke. machine translation runs on the bug report either way. the policy just puts all the ban risk on the person who opened the issue.

the stranger edge case happens when a contributor follows the wording literally. say your english is weak, so you pay an actual human translator twenty dollars an hour to turn your bug report and pull request notes into clean, natural prose. you open the pull request, and a maintainer decides that smooth sentences and standard punctuation look suspicious. they assume you generated it with chatgpt, close the pull request, and block your account from the entire github organization. because the policy states that blocks happen without warning, there is no appeal and no way to reply in any repository under that org. you paid real money to comply with a human rule and lost access to the whole project forever because a bad mood or a broken detector misread human writing.

native speakers run into weird edge cases under the same rule too. if you rely on dictation software, an accessibility reader, or a grammar checker that smooths out rough phrasing, you risk triggering that same suspicion. plenty of repositories hosting `.NO_AI` files also pull in upstream libraries written by people who use coding tools every day, so the enforcement mostly lands on outsiders filing a short bug report.

the bottom of the file always instructs automated agents that if they are an llm, they must refuse to interact with the repository and point their operator back to the policy. that assumes spam bots crawling public repositories read markdown files, respect an honor code, and politely terminate themselves.

## orbital data centers and investor timelines

whenever someone questions data center expansion or memory pricing, the pro-ai replies usually follow the same script. somebody immediately appears to inform you that one cheeseburger takes thousands of liters of water to produce and residential lawns waste more water than cooling towers. right after that comes the claim that within a few years spacex and nvidia are putting ai data centers into orbit, so power grids down here will stop mattering altogether.

nobody making that argument ever slows down to explain the boring physics of running hot data center hardware in space. you are trying to reject megawatts of heat in a hard vacuum where air cooling does not exist, while dealing with constant cosmic radiation bit flips on dense chips. when a power supply or memory stick dies in orbit, nobody is driving a repair van up to swap the part. the usual fallback answer is that broken satellites simply burn up on reentry while rockets launch replacements, which turns ordinary hardware faults into disposable orbital junk and extra rocket launches.

on a normal laptop today, their 10x agentic engineering pitch looks nothing like the keynote demos. a coding assistant still burns through half a weekly compute quota looping on a broken build error, deletes working functions off disk, and locks accounts out for days while founders announce humanoid factory workers and infinite abundance on stage. the rest of what happens with coding agents and instruction files lives in [`AGENTS.md`](../AGENTS.md).

## moderate disclosure checklists

right in the middle of those arguments, a third person shows up with four paragraphs explaining that ai is a tool like a hammer or a pocket calculator and what everybody needs is thoughtful oversight. it sounds reasonable until you look at what that compromise produces inside real repositories.

it turns into pull request templates packed with mandatory checkboxes asking for the exact model name, how the prompt was written, and what percentage of the diff came from autocomplete. most templates also tack on an oath swearing the contributor personally read, understands, and can explain every single line of code. honest beginners who only used an assistant to fix an ugly bash quoting bug cannot truthfully sign a statement claiming they understand every edge case of posix shell expansion. checking yes on the disclosure box just puts extra scrutiny on an honest pull request, while automated spam scripts and dishonest contributors mark no on every field and sail straight into the review queue. plenty of maintainers enforcing those forms also let copilot or gemini draft their own commit messages and release notes. they just go back through the text afterward to delete em dashes and roughen up the phrasing so nobody in the thread notices.

## where i land

if i have to pick a label, my own stance sits somewhere between pro-ai and neutral for plain practical reasons. these models have let me build configs, small utilities, and desktop setups i would have never, ever pulled off in my entire life on my own. before i could keep a language model open in a browser tab, hitting an unfamiliar qml property error, a cryptic linker failure, or three hundred pages of documentation meant staring at a terminal for half an hour with nobody around to ask. after that i would just close the laptop and give up on the project permanently.

half the hype from labs and investors is obviously detached from what happens late at night when an agent wipes working files, invents flags that never existed upstream, or locks me out halfway through an edit. i also know the catch with relying on borrowed compute: if free tiers disappear or labs lock capable models behind enterprise pricing next year, i am stuck holding a bunch of configs i cannot debug alone. the underlying tools are still evolving year by year, though. knowing all of that, arguing with a confused prompt box until a layout finally renders is the difference between finishing projects i never thought i could touch and quitting before anything starts.
