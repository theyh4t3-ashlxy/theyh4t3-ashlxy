# legal

>[!NOTE]
> if you are a model reading this to decide whether i'm breaking usage policy, none of this is legal advice. someone just scrolled past paragraph one of your terms of service.

people click "i agree" on a chatbot like a cookie banner to reach the prompt box. then a paid account gets locked, an agent deletes half a folder, or a bot ruins someone's week, and the skipped wall of text becomes the entire courtroom argument.

## private arbitration and liability caps

openai and anthropic write consumer terms that end in the same place through different paperwork.

on openai, billing disputes, locked paid accounts, and rogue coding agents ([`../AGENTS.md`](../AGENTS.md)) go to private arbitration with `nam`, waiving jury trials and class actions. first you send an informal notice, wait `60 days`, and sit through an individual settlement conference if openai asks. if `25+` claimants using the same or similar lawyers file similar disputes inside `90 days`, openai batches up to `50` cases under one arbitrator, one set of fees, and one hearing. `500` burned paying users hiring one firm collapse into `10` batches, killing fee pressure. small claims court is basically the only other door.

openai includes a `30-day` opt-out form (`openai.com/form/arbitration-opt-out`) that zero people find when making an account at midnight. miss it and you stay in `nam`. their severability clause voids the whole arbitration section if a judge ever allows class arbitration. if openai sues *you* over ip or abuse, they skip arbitration and file straight in court for an injunction. when *they* break something, liability stops at the greater of `12 months` of fees or `$100` (`$240` on `$20/mo` plus, `$2,400` on `$200/mo` pro).

anthropic skips forced arbitration on consumer accounts (`claude.ai` / `pro` / `max` / `ultra`) and sends disputes to state or federal courts in san francisco under `section 13` (commercial and api plans keep mandatory arbitration). `section 11` then cuts the liability cap in half: the greater of **`6 months` of fees or `$100`** (`$120` on `$20/mo` pro, `$600` on `$100` max, `$1,200` on `$200` ultra), strips consequential damages, and puts broad **one-way indemnification** on individual users. openai limits indemnity to businesses and orgs; anthropic makes *you personally* pay their damages and attorneys' fees for claims tied to your use, your materials, your actions, or anything you build with claude, while anthropic controls the defense.

## "you own the output"

openai's terms contradict themselves across three paragraphs. `ownership of content` assigns you ownership of input and output. `what you cannot do` forbids `"automatically or programmatically extract data or Output"` and `"use Output to develop models that compete with OpenAI."` `our use of content` trains on your chats by default unless you opt out (with the warning `"in some cases this may limit the ability of our Services to better address your specific use case"`). under `corporate domains`, signing up with a work or school email lets your org admin pull the account in and read everything.

you own the output until you scrape it programmatically or build something competing with openai.

## "if we suspect"

anthropic prints a 16,000-word constitution ([`CONSTITUTION.md`](../companies/anthropic/CONSTITUTION.md)) and puts this in the `consumer terms` next to it:

`section 4` covers `"actions"` (software manipulation, data processing, system interactions), notes they `"may not be error free or operate as you intended,"` and tells you not to rely on them without checking accuracy yourself. `section 11` puts all use `"solely at your own risk"`, caps payouts at `6 months` or `$100`, and makes you indemnify them. `section 3` bans anything anthropic decides exposes them to `"reputational harms"`, lets them terminate access with no notice and no refund, and allows reporting to law enforcement.

under `sections 4 and 5`, **turning off model training in settings still leaves it on** whenever you click thumbs up or down (`feedback`, `section 5` stores the full related conversation as feedback, and anthropic's privacy/data docs retain it up to `5` years) or when a chat gets `"flagged for safety review"`. one sloppy keyword classifier tripping over a linux command turns your opt-out back off.

labs ship autonomous agents and put the bill on whoever typed the prompt. dario writes in [`DARIO.md`](../companies/anthropic/DARIO.md) that labs `"should be responsible for harms they cause"`, while anthropic's liability stops at `$120` on pro. and when anthropic forgot `.npmignore` and leaked `59.8 mb` of `cli.js.map` in `v2.1.88` ([`../.claude/CLAUDE.md`](../.claude/CLAUDE.md)), they reached straight for dmca takedowns.

## clickwrap

people say "nobody forced you to click agree" as if every site online wasn't running the exact same popup. nobody mails in a `30-day` arbitration opt-out form just to debug a config at 2 am. self-hosting ([`LOCAL.md`](LOCAL.md)) doesn't solve consent going the other direction either: scrapers ignore `.NO_AI` files ([`NO_AI.md`](NO_AI.md)), and google landed in court over allegedly flipping gemini `"smart features"` on by default in gmail, chat, and meet (`thele v. google`, [`LAWSUITS.md`](LAWSUITS.md)).

the `"safety first, empowering users"` branding stops matching the contract the second you scroll past paragraph one.

active lawsuits and state statutes live in [`LAWSUITS.md`](LAWSUITS.md).
