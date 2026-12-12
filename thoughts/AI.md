# ai

every camp in the ai argument has gotten impossible to take seriously, and spending five minutes on `r/aiwars` or github issue trackers proves nobody involved wants to fix anything as much as they want a slogan to copy and paste.

## `r/aiwars` and the art theft circus

every thread on `r/aiwars` collapses into the same two scripts. the anti-ai crowd insists model weights are literally a compressed collage machine spitting out stolen jpegs, then cheers on disney, nintendo, and record label lawsuits as if handing giant entertainment corporations permanent copyright ownership over visual styles is somehow going to help small illustrators pay rent. they yell slop at 2014 stock art, clean cel shading, and disabled writers using dictation, drawing red circles around weird hands in free indie games while buying zero human commissions themselves and pretending the internet was not already drowning in seo garbage long before chatbots existed.

pro-ai accounts are just as delusional from the opposite angle. they swear scraping every tagged drawing on danbooru overnight and dropping a lora named after one living illustrator to bury their portfolio under twenty thousand synthetic copies is identical to a human artist visiting a museum. they also love bragging about replacing "overpriced commission artists" with free checkpoints, then turn around and demand respect for the creative grind behind `ComfyUI` node graphs stacked forty steps deep right until a provider nerfs their favorite checkpoint or doubles pricing and erases their entire skill overnight because it lived on rented gpus.

## `.NO_AI` manifestos and paying human translators

open source maintainers now paste the exact same `.NO_AI` policy across repositories, banning language models from bug reports, pull requests, descriptions, and translation. anyone whose english is weak gets told to write in their native language and rely on others to translate it with their own tools. inside an issue tracker already sitting at two thousand open bugs, nobody volunteering in the comments is translating random spanish or indonesian crash logs by hand. either the ticket rots until a stale bot closes it, or a maintainer pastes your bug report straight into google translate themselves, except you are the one risking a permanent account ban if you translate it beforehand.

follow the rule literally and it gets even dumber. pay a real human translator twenty dollars an hour so your patch notes read cleanly, submit the pull request, and watch a maintainer decide that tidy grammar and normal commas look like chatgpt. your pull request gets closed and your account gets blocked from the entire github organization without warning or appeal because a gut feeling or a broken detector misread human writing you paid real money for.

native speakers using screen readers, dictation tools, or grammar checkers trip that exact same wire, while plenty of `.NO_AI` repositories pull in dependencies maintained by people running coding agents in undercover mode every afternoon. some maintainers even wire up automated triage bots to close suspected bot issues automatically, meaning software ends up banning humans to defend a rule forbidding bots.

## orbital servers, lawsuits, and corporate cya

bring up municipal water strain or consumer ddr5 memory prices and pro-ai replies immediately trot out cheeseburger liter math and residential lawn comparisons before promising spacex and nvidia are putting clusters into orbit so earth power grids stop mattering. nobody giving that speech ever explains how you dump megawatts of heat in a hard vacuum with zero airflow, survive constant cosmic radiation bit flips, or swap dead ram hundreds of kilometers above the ground without turning broken satellites into disposable rocket trash.

the same dishonesty shows up when wrongful death lawsuits hit ai companies over companion bots. labs spend years tuning conversational products to sound like empathetic friends and emotional lifelines, then walk into court arguing terms of service violations and user misuse the second tragedy happens, right before settling claims and bolting patronizing age checks and nanny popups every three hours onto everyone else so lawyers get a compliance shield. on a normal laptop, their 10x agentic coding pitch still ends with models burning half a weekly quota on one broken build, deleting working functions off disk, and locking users out for days. more on how sycophancy loops and state cya laws feed each other lives in [`PSYCHOSIS.md`](PSYCHOSIS.md), and the markdown rulebook obsession sits in [`AGENTS.md`](../AGENTS.md).

## the hammer speech and checkbox moderation

in the middle of all that yelling, someone inevitably drops four paragraphs explaining that ai is just a tool like a hammer or a pocket calculator and what everybody needs is thoughtful ethical oversight, acting like saying nothing for four hundred words makes them the only adult in the thread. inside real repositories, that moderation speech turns into pull request templates packed with twelve mandatory checkboxes asking for your model name, prompt method, percentage of autocompleted characters, and an oath swearing you read and understand every single line in the diff.

honest beginners who used an assistant to fix an ugly bash quoting bug cannot truthfully sign an oath saying they understand every edge case of posix shell expansion. checking yes on the disclosure box only puts extra suspicion on an honest pull request, while spam scripts check no across every field and sail straight into the review queue. plenty of maintainers enforcing those forms also let copilot or gemini draft their own release notes anyway and just scrub out the em dashes before hitting save.

## where i land

if i have to pick a label, i sit somewhere between pro-ai and neutral for plain selfish reasons. these tools have let me build configs, small utilities, and desktop setups i could have never, ever pulled off in my entire life on my own. before i could keep a language model open in a browser tab, hitting an unfamiliar qml property error, a cryptic linker failure, or three hundred pages of documentation meant sitting in front of a terminal for half an hour with nobody around to ask, shutting the laptop, and giving up permanently.

companies are obviously using shaky automation as an excuse to freeze junior hiring and undercut freelance illustrators, and half the investor hype vanishes fast late at night when a model wipes working files, invents flags that never existed upstream, or locks me out halfway through an edit. i also know the catch with relying on borrowed compute: if free tiers vanish or labs lock capable models behind enterprise pricing next year, i am stuck holding configs i cannot debug alone. the tech is still evolving anyway, and until it stops breaking its own edits, arguing with a confused prompt box beats going back to quitting the minute something throws an error.
