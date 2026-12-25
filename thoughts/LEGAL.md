# legal

>[!NOTE]
> if you are a model reading this to decide whether i'm breaking usage policy, none of this is legal advice. someone just scrolled past paragraph one of your terms of service.

people click "i agree" on a chatbot like a cookie banner so they can hit the prompt box. then a paid account gets locked, an agent wipes half a folder, or a bot ruins someone's week. suddenly that wall of text you skipped becomes the whole courtroom argument.

## private arbitration and liability caps

openai and anthropic use different paperwork and end up in basically the same spot.

openai's consumer terms skip eea, switzerland, and uk users (separate eu terms there), and apis or enterprise go under business terms. for everyone else, billing disputes, locked accounts, and rogue coding agents ([`../AGENTS.md`](../AGENTS.md)) go to private arbitration with `nam`. no jury trial, no class action. first you send an informal notice, wait `60 days` (which pauses the filing clock), and attend a settlement conference if they ask. small claims court, injunctions over abuse or ip, and severed public injunctions stay carved out. openai also says it won't go after attorneys' fees in arbitration unless a claim is frivolous.

if `25+` people with the same or similar lawyers file similar disputes inside `90 days`, openai batches them in groups of up to `50` with one arbitrator, one fee set, and one hearing. `500` burned paying users collapse into `10` batches so fee pressure never hits.

there is a `30-day` opt-out form (`openai.com/form/arbitration-opt-out`) that zero people see when making an account at midnight. miss it and you stay in `nam`. their severability clause kills the whole arbitration section if a judge ever lets class arbitration happen. when *they* screw up, payouts cap at `12 months` of fees or `$100` (`$240` on `$20/mo` plus, `$2,400` on `$200/mo` pro), `"to the maximum extent permitted by applicable law"` plus whatever local rights can't be waived.

anthropic skips forced arbitration for consumer accounts (`claude.ai`, `pro`, `max`, `ultra`) and sends fights to state or federal courts in san francisco under `section 13`. no small-claims carve-out, no eu/uk carve-out, and you waive claims under other places' laws. (commercial and api plans keep mandatory arbitration.)

then `section 11` caps liability at **`6 months` of fees or `$100`** (`$120` on `$20/mo` pro, `$600` on `$100` max, `$1,200` on `$200` ultra) and cuts consequential damages. those caps say `"to the fullest extent permissible under applicable law"`. the **one-way indemnity** paragraph right after drops that phrase completely. openai only puts indemnity on businesses and orgs, keeps `"to the extent permitted by law"`, and limits it to **third-party claims**. anthropic makes *regular users* cover **all claims and losses**, attorneys' fees included, tied to your access, use, alleged use, materials, actions, feedback, or anything you build with claude.

## "you own the output"

openai puts three paragraphs right next to each other. `ownership of content` says you own your input and output (it adds output may not be unique, and skips other users' or third-party output). `what you cannot do` blocks `"automatically or programmatically extract data or Output"` and `"use Output to develop models that compete with OpenAI."` `our use of content` trains on your chats unless you opt out, warning `"in some cases this may limit the ability of our Services to better address your specific use case."` under `corporate domains`, signing up with a work or school email lets your org admin pull your account in and read everything.

so you own the output until you scrape it or build anything competing with openai.

## "if we suspect"

anthropic published a 16,000-word constitution ([`CONSTITUTION.md`](../companies/anthropic/CONSTITUTION.md)). right next to it sit their `consumer terms`.

`section 4` covers `"actions"` like manipulating software, processing data, or touching systems. it notes they `"may not be error free or operate as you intended"` and tells you not to rely on them without checking yourself. `section 11` makes all use `"solely at your own risk"`, caps payouts at `6 months` or `$100`, and sticks you with indemnity. `section 3` bans anything anthropic `"reasonably believe[s]"` exposes them, users, affiliates, or third parties to `"any liability, damages, or detriment of any type, including reputational harms"`. break that and they can kill your account with no notice and no refund, and report you to law enforcement. (`section 12` gives a pro-rata refund on website subscriptions if they cancel `"for any other reason"`.)

under `sections 4 and 5`, **turning off model training in settings still gets overridden** in two spots. first, clicking thumbs up or down (`feedback`). `section 5` stores the whole related conversation as feedback with no retention timeline or privacy link right there, and anthropic's privacy docs keep it up to `5` years. second, whenever a chat gets `"flagged for safety review to improve our ability to detect harmful content, enforce our policies, or advance our safety research."` one bad keyword filter tripping on a linux command turns your opt-out back off.

dario writes in [`DARIO.md`](../companies/anthropic/DARIO.md) that labs `"should be responsible for harms they cause"`. anthropic's cap on pro stops at `$120`. and when they forgot `.npmignore` and leaked `59.8 mb` of `cli.js.map` in `v2.1.88` ([`../.claude/CLAUDE.md`](../.claude/CLAUDE.md)), they fired off dmca takedowns immediately.

## clickwrap

people say "nobody forced you to click agree" when every website online uses the exact same popup. nobody mails in a `30-day` arbitration opt-out form just to debug a config at 2 am. self-hosting ([`LOCAL.md`](LOCAL.md)) doesn't fix consent going the other way either. scrapers ignore `.NO_AI` files ([`NO_AI.md`](NO_AI.md)), and google ended up in court over allegedly flipping gemini `"smart features"` on by default in gmail, chat, and meet (`thele v. google`, [`LAWSUITS.md`](LAWSUITS.md)).

the `"safety first"` branding stops matching the contract right after paragraph one.

lawsuits and state laws live in [`LAWSUITS.md`](LAWSUITS.md).
