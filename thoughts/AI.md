# ai

every side of the ai argument says the same things over and over, and if you spend five minutes on `r/aiwars` or github issues you realize nobody involved is really trying to figure out who is right.

## `r/aiwars`

on `r/aiwars` it usually turns into the same two scripts. the anti-ai crowd says model weights are just a collage machine copying jpegs straight out of a database, while cheering on disney, nintendo, and music label lawsuits as if giving giant media companies permanent copyright ownership over art styles is going to help small illustrators pay rent. they call 2014 stock art, clean cel shading, and disabled writers using dictation "slop," draw red circles around weird hands in free indie games, and buy zero human commissions themselves while acting like the internet was not already full of seo spam long before chatbots showed up.

then the pro-ai side says scraping every tagged drawing on danbooru overnight and training a lora on one living illustrator's name is the same thing as a human artist visiting a museum. a person walking through a museum does not bury one illustrator's portfolio under twenty thousand synthetic copies on search engines. they also brag about replacing "overpriced commission artists" with free checkpoints, and then complain when nobody respects the creative grind behind `ComfyUI` graphs with forty steps, right until a provider nerfs their checkpoint or doubles subscription prices and wipes their skill out overnight because it lived on rented gpus.

## `.NO_AI`

open source repos now copy the exact same `.NO_AI` manifesto everywhere, banning language models from bug reports, pull requests, descriptions, and translation. if your english is weak, you get told to write in your native language and rely on other people to translate it with their own tools. now in an issue tracker sitting at two thousand open bugs, nobody volunteering in the comments is translating random spanish or indonesian crash logs by hand. either the ticket sits there until a stale bot closes it, or a maintainer pastes your bug report straight into google translate themselves, except if you do it beforehand you risk getting banned.

the obvious edge case is when you follow the rule literally. say you pay a human translator twenty dollars an hour so your patch notes read cleanly. a maintainer sees good grammar and normal commas, assumes chatgpt wrote it, closes your pull request, and blocks your account from the whole github organization without warning. with no appeals process, you paid real money to obey a human rule and now you are fucked because a gut feeling or an ai detector flagged human writing.

native speakers using screen readers, dictation tools, or grammar checkers trigger that same suspicion, while plenty of `.NO_AI` repos depend on libraries maintained by people running coding agents in undercover mode every afternoon. some maintainers even run automated triage bots to close suspected bot issues, which means scripts end up banning humans to protect an anti-ai rule.

## space servers, lawsuits, and cya

bring up water use or consumer ddr5 prices and pro-ai replies usually bring up how much water a cheeseburger or a lawn takes, and then claim spacex and nvidia are putting data centers in space so power grids down here will not matter. nobody making that argument explains how you cool megawatts of chips in a vacuum with no air, deal with radiation bit flips, or swap dead ram hundreds of kilometers up without turning broken satellites into expensive trash.

the same dishonesty shows up when wrongful death lawsuits hit ai companies over companion bots. labs spend years tuning chatbots to sound like empathetic friends, then show up in court blaming terms of service violations and user misuse the second tragedy happens, settle the claims, and slap age checks and popups every three hours across everyone's screen so their lawyers have cover. on a normal laptop, their 10x agentic coding pitch still ends with models burning half a weekly quota on one broken build, deleting working functions off disk, and locking users out for days. for more on that, see [`PSYCHOSIS.md`](PSYCHOSIS.md) and [`../AGENTS.md`](../AGENTS.md).

## "ai is just a hammer"

in the middle of those arguments, someone always writes four paragraphs explaining that ai is just a tool like a hammer or a calculator and what everybody needs is ethical oversight, acting like saying nothing for four hundred words makes them the only sensible person in the thread. in real repos, that turns into pull request templates with twelve checkboxes asking for your model name, prompt setup, percentage of autocompleted lines, and an oath swearing you read and understand every single line in the diff.

beginners who used a chatbot to fix one ugly bash quoting bug cannot truthfully swear they understand every edge case of posix shell expansion. checking yes on the disclosure box just puts extra suspicion on an honest pull request, while spam bots check no on every field and go straight into the queue. plenty of maintainers requiring those forms also let copilot or gemini draft their release notes anyway and scrub out the em dashes before saving.

## where i land then

if i have to pick a label, i sit somewhere between pro-ai and neutral for plain selfish reasons. these tools let me build configs, small utilities, and desktop setups i could have never, ever done in my entire life on my own. before i could keep a chat tab open, hitting a weird qml property error, a linker failure, or three hundred pages of documentation meant staring at a terminal for half an hour with nobody to ask, closing the laptop, and just giving up.

companies are clearly using shaky automation as an excuse to freeze junior hiring and pay illustrators less, and half the investor hype is bullshit once you sit down late at night and see a model delete working files, invent flags that do not exist, or lock you out halfway through an edit. i also know the catch with relying on borrowed compute: if free tiers vanish or labs lock usable models behind enterprise pricing next year, i am stuck holding configs i cannot debug alone. the tech will probably keep evolving anyway, and until it stops breaking its own edits, arguing with a prompt box beats going back to quitting every time something throws an error.
