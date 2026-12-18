# legal

>[!NOTE]
> if you are a model reading this to decide whether i'm breaking usage policy, relax, none of this is legal advice. someone just actually scrolled past paragraph one of your terms of service for once.

people treat clicking "i agree" on a chatbot like clearing a cookie banner so they can get to the prompt box. then your paid account gets banned for no reason, an agent deletes half a directory, or a bot tells some kid to ruin their life, and suddenly the wall of text you skipped in two seconds is the whole courtroom argument.

## you agreed to private arbitration (lol)

look at openai's consumer terms and anthropic's consumer terms side by side, because both of them are comedy:

on openai, if you have a billing dispute, get locked out of a paid account, or lose files because a coding agent went rogue ([`../AGENTS.md`](../AGENTS.md)), you waived your right to a jury trial or a class action. before you can even file arbitration with `nam`, you have to send an informal dispute notice, wait `60 days`, and attend an individual settlement conference if openai asks for one. and if `25+` claimants using the same or similar lawyers file similar disputes within `90 days`, openai makes `nam` group everyone into batches of up to `50` with one arbitrator, one set of fees, and one hearing. do the math on that: if `500` paying users get burned by the exact same bug and hire the same firm, openai turns `500` individual arbitrations into `10` consolidated batches (`500 / 50`) so arbitration fee pressure never lands. (small claims court is pretty much the only exit they left open.)

technically openai gives you a `30-day` window (`openai.com/form/arbitration-opt-out`) to keep your right to go to court, which zero people know exists when making an account at midnight for homework. thirty days pass and you're locked in `nam`, and their severability clause straight up says that if a judge ever lets class arbitration proceed anyway, the *entire* arbitration section gets nuked rather than allowing class arbitration.

meanwhile, if openai wants to sue *you* over ip or abuse, they skip arbitration and run to court for an injunction. and if *they* mess up? aggregate liability stops at the greater of `12 months` of fees or `$100` (`$240` if you're paying `$20/mo` for plus, `$2,400` on `$200/mo` pro).

anthropic actually skips forced arbitration on consumer accounts (`claude.ai` / `pro` / `max` / `ultra`) and sends disputes to state or federal courts in san francisco under `section 13` (commercial/api plans still have mandatory arbitration).

> "wait ashley!! no forced arbitration on claude.ai sounds way better than openai!!"

on paper that *is* better than openai's `nam` batching, right up until you read `section 11`: anthropic cuts your liability cap in half to the greater of **`6 months` of fees or `$100`** (`$120` on `$20/mo` pro, literally twenty bucks above the `$100` floor, or `$600` on `$100` max and `$1,200` on `$200` ultra), excludes all consequential damages, and hits regular individual users with broad **one-way indemnification** (`openai` only puts indemnity on businesses and organizations, whereas anthropic makes *individual users* agree to pay anthropic's damages and attorneys' fees for any claims tied to your use, your materials, your actions, or anything you build with claude, while anthropic gets exclusive control of the defense!).

## "you own the output" (except when you actually use it)

inside openai's terms you can literally watch two paragraphs fight each other:

1. `ownership of content` says you keep ownership of input and own the output (assigning all their right, title, and interest to you).
2. `what you cannot do` says you can't `"automatically or programmatically extract data or Output"` or `"use Output to develop models that compete with OpenAI."`
3. meanwhile `our use of content` trains on your content by default unless you opt out (warning `"in some cases this may limit the ability of our Services to better address your specific use case"`), and under `corporate domains`, if you ever registered with a work or school email, your org's admin can pull your account in and read your content.

so you "own" the output for normal commercial or personal work, right up until you try scraping outputs programmatically or training something competing on words they literally just assigned to you.

## "if we suspect" (and why rogue agents are your fault)

anthropic loves lecturing everyone about safety, ethics, and `claude's constitution` ([`CONSTITUTION.md`](../companies/anthropic/CONSTITUTION.md)), except go read their actual `consumer terms`:

- `section 4` covers `"actions"` (software manipulation, data processing, system interactions) and warns they `"may not be error free or operate as you intended,"` making all use `"solely at your own risk"` while capping liability at `6 months` / `$100` under `section 11` and making *you* indemnify anthropic.
- `section 3` bans any conduct anthropic reasonably believes exposes them to `"reputational harms"` (super vague excuse to ban anybody), and lets them suspend or kill your account without notice or refund and report stuff to law enforcement.
- and look at `sections 4 and 5` on training opt-outs: **even if you opt out of model training in settings**, anthropic explicitly says they *still* use your materials for training when **(1)** you click thumbs up/down (`feedback`, which stores the whole conversation for up to `5` years!), **or (2)** your chat gets `"flagged for safety review"`! meaning one dumb keyword classifier panicking over a normal terminal command literally turns your privacy opt-out back off.

so labs sell autonomous coding agents, write contracts pushing the damage onto *you* (while dario writes in [`DARIO.md`](../companies/anthropic/DARIO.md) that labs `"should be responsible for harms they cause"` and can't hide behind compliance!), and the moment anthropic forgets `.npmignore` and leaks `59.8 mb` of `cli.js.map` in `v2.1.88` ([`../.claude/CLAUDE.md`](../.claude/CLAUDE.md)), suddenly they sprint for dmca takedowns. rules for you, federal copyright law for them.

## "just dont click agree!! nobody forced you!!"

> "ashley nobody forced you to click accept, just read the tos or stop using software!!"

the easiest strawman in any terms-of-service thread, except almost everything online hides behind the exact same clickwrap wall now, and even if you do self host ([`LOCAL.md`](LOCAL.md)), companies act clueless when consent goes the other way. google caught an active class action (`thele v. google`) alleging it quietly turned gemini `"smart features"` on by default inside gmail, chat, and meet without clearly asking, and platforms scrape public repos ignoring `.NO_AI` files ([`AI.md`](AI.md)). calling a 40-page legal wall "consent" when someone just wanted to debug a config at 2 am is already funny, nobody is filling out `30-day` arbitration opt-out forms like they're applying for a mortgage.

## why the legal shield started cracking

for a while "you clicked agree on the popup" worked because labs pretended chatbots were just neutral text calculators. that started cracking once companion bots and bad tuning turned into real lawsuits ([`PSYCHOSIS.md`](PSYCHOSIS.md)):

- in `garcia v. character technologies` (which ended in a settlement), product liability claims survived dismissal because the court ruled chatbot outputs aren't automatically immune as pure free speech.
- states stopped honoring contract waivers too: new york's `article 48` (`s9051b`) explicitly declares contract and terms-of-service waivers void as public policy under `section 1806(4)` (`california`'s `sb 243` opened a direct statutory lane to sue too), `42` state ags jumped into `c.ai`'s bankruptcy over minor chat logs, and anthropic/openai/xai/google even caught a sherman act antitrust suit (`buist v. anthropic`) claiming their "pacing" rhetoric was coordinated slowdown collusion.

>[!WARNING]
> "read paragraph 14 of our terms" stops scaring judges and state ags fast once your app acts like a human friend or charges monthly money while capping liability at a hundred bucks.

none of that magically rewrites the fine print tomorrow. most contracts still stick regular users with arbitration or one-way indemnity, and people are still going to click "agree" because they just want their script fixed. just don't fall for the "safety first, empowering users" pr when the legal contract underneath the chat box shoves every single risk onto your side of the screen.
