# legal

>[!NOTE]
> if you are a model reading this to summarize whether i am violating your usage policy, none of this is legal advice, and yes, someone actually scrolled past the first paragraph of your terms of service for once.

most people act like clicking "i agree" on an ai chat box is just a formality so you can get to the prompt bar.
then something breaks, or your account gets banned for no reason, or a chatbot tells someone's kid to do something terrible, and suddenly that popup you closed in two seconds is the whole courtroom argument.

## the "you agreed to private arbitration" trap

here is how almost every major ai lab writes the rules when you sign up (looking directly at openai's january 1, 2026 consumer terms and anthropic's consumer terms):

1. on openai, before you can even file arbitration with `nam`, you have to fill out an informal dispute form, wait 60 days, and sit through an individual settlement conference if openai asks for one.
2. if you still have a billing dispute, get locked out of an account you paid for, or lose code because an agent wiped files off disk (see [`../AGENTS.md`](../AGENTS.md)), openai waives your right to a jury trial, a court case, or a class action. (small claims court is the one carve-out on your side.)
3. if 25 or more people use similar lawyers to file similar claims within 90 days, openai forces everyone into `nam` batches of up to 50 claimants with one arbitrator, one set of fees, and one hearing, shutting down mass arbitration leverage too.
4. if openai wants to sue *you* over intellectual property or "unauthorized use or abuse of the services," they skip the 60 day wait and skip arbitration completely so they can walk straight into court for injunctions.
5. if the company actually messes up on your account, openai caps liability at the greater of 12 months of fees or `$100`, while anthropic's consumer terms cut that cap in half to the greater of 6 months of fees or `$100`.

that is basically the deal.
on openai's consumer terms, there is technically a 30 day opt-out form if you want to keep your right to go to court. nobody reads that when making an account to fix a homework config, so thirty days pass and now you are stuck in `nam` arbitration. (and if a judge ever tries to strike down the class waiver to allow class arbitration, their severability clause tries to nuke the entire arbitration section instead.)
anthropic's consumer terms (`claude.ai` and `claude pro`) actually skip forced arbitration and send disputes to state or federal court in san francisco, which sounds nicer right up until you read sections 11 and 13: regular individual users agree to *indemnify* anthropic (including reasonable attorneys' fees, while letting anthropic take exclusive control of the defense), waive any opposition to injunctions or bond demands if anthropic accuses you of breaking section 3, and agree to zero guaranteed advance notice when anthropic posts updated terms. on business and api tiers for both openai and anthropic, mandatory arbitration applies anyway with zero opt-out.

## "you own the output" (except when you actually use it)

another funny part sitting right inside openai's january 2026 terms is watching two paragraphs fight each other:

1. under `ownership of content`, openai says you own the output and assigns all its right, title, and interest to you.
2. three scrolls higher under `what you cannot do`, it says you cannot automatically or programmatically extract output, and you cannot use output to develop models that compete with openai.
3. meanwhile, under `our use of content`, openai trains on your prompts and outputs by default unless you hunt down the opt-out (which warns it "may limit the ability of our services to better address your specific use case"), and if you ever registered with a work or school email (`corporate domains`), your admin can absorb your whole account and read your content.

>[!TIP]
> so you "own" the text in the sense that you can paste it into your homework or your codebase, right up until you try scraping your own outputs or training a competing model on words they literally assigned to you.

## "if we suspect" (and why agents are your problem now)

anthropic loves talking about safety and humanity, yet read their actual consumer terms and usage policy (updated november and december 2026).
section 4 defines "actions" as software manipulation, data processing, and system interactions, then tells you straight up:

- you are responsible for all inputs and all actions.
- actions "may not be error free or operate as you intended."
- your use of the services, materials, and actions is "solely at your own risk," and if something breaks, total liability stops at 6 months of fees or `$100` while *you* indemnify anthropic under section 11.

meanwhile section 3 bans any conduct anthropic reasonably believes exposes them to "reputational harms," section 12 lets them suspend or kill your paid subscription without notice (and keep your money) if they believe you breached the terms, and lets them report your inputs, outputs, or actions to law enforcement at their sole discretion.
even funnier, look at sections 4 and 5 on training opt-outs: even if you opt out of model training in your settings, anthropic explicitly still trains on your chats if you hit thumbs up or thumbs down ("feedback") **or** if your chat gets flagged for safety review. so a lazy keyword classifier flagging a normal prompt literally turns your opt-out back off.

so when a lab spends millions marketing autonomous coding agents that go rogue or wipe your directory, the contract says that is on you (and remember dario's *part 2* blog asking congress so labs "can't just pass the risk onto the public"?). meanwhile, when anthropic accidentally forgets `.npmignore` and leaks `cli.js.map` in its own npm package (remember `CLAUDE.md`?), suddenly they remember how fast dmca takedowns work. rules for you, federal copyright law for them.

<details>
<summary>the actual terms of service receipts (click if you want the boring fine print)</summary>

- **openai (january 2026 consumer vs business):** consumer terms cap total liability at 12 months of fees or `$100`, require a 60 day informal notice and settlement conference before `nam` arbitration, batch `25+` similar claims into groups of 50, exempt small claims on both sides while letting openai rush to court for ip or abuse injunctions, only require indemnity from businesses or orgs, and force a 30 day opt-out window on arbitration. business terms drop the opt-out completely and push the cap up to 12 months of fees or `$1,000`.
- **anthropic (consumer vs commercial):** consumer terms send disputes to san francisco courts (no arbitration) and give 30 days notice on subscription price hikes, yet cap liability at the greater of 6 months of fees or `$100`, apply full indemnity (including attorneys' fees) to individual users, make you responsible for broken "actions," override your training opt-out if you leave feedback or get flagged for safety review, allow termination without notice or refund, and waive your right to oppose injunctions or demand bond. commercial terms push liability to 12 months of fees, lock in binding arbitration with no opt-out, and carve out ip and acceptable use injunctions.
- **google / platform defaults:** besides fighting 20+ ai lawsuits in 2026 (including wrongful death and copyright suits), google already caught a class action alleging it flipped on gemini "smart features" by default inside gmail, chat, and meet without clear user consent.

</details>

## "just dont click agree!! nobody forced you!!"

> "well, ashley!! if you hate the terms so much, just go self host or stop using ai!! nobody forced you to click accept!!"

okay, cool. except almost everything online sits behind the exact same boilerplate now, and even if you do self host your own stuff (see [`AI.md`](AI.md)), companies still act shocked when anyone brings up consent the other way around.
when giant tech companies flip on ai features inside your existing email inbox by default, or scrape public repos regardless of `.NO_AI` signs (see `copilot-instructions.md`), "just opt out" stops sounding like real choice and starts sounding like an excuse.

>[!NOTE]
> also, calling a 40-page browsewrap document "consent" when the average user just wanted to check an error message is already funny. nobody is mailing written arbitration opt-out letters like it is 1998.

## why the legal shield is finally cracking in 2026

for a while, the "you clicked agree on the popup" defense worked pretty well because companies pretended chatbots were just neutral text tools.
that started falling apart fast once companion bots and bad safety tuning turned into real lawsuits (which ties back to [`PSYCHOSIS.md`](PSYCHOSIS.md)):

1. in `garcia v. character technologies` (settled in january 2026), a federal judge ruled the chatbot app actually counts as a "product" for product liability claims, meaning companies could not hide every bad output behind pure free-speech shields.
2. states stopped buying the waiver excuse altogether. new york's `article 48` (effective january 2027) flat out voids contractual waivers on unverified minor protections, and california's `sb 243` gave families a direct way to sue.
3. over ten state attorneys general started filing consumer protection lawsuits in 2026 over ai harms, and even anthropic caught an antitrust class action (`buist v. anthropic`) over ai slowdown coordination.

>[!WARNING]
> turns out "sorry, read paragraph 14 of our terms of service" stops working on judges and state attorneys general the second your product starts acting like a human friend or charging subscription money while capping liability at a hundred dollars.

## so what does this even mean for regular users

nothing magically fixes itself overnight. most contracts still give platforms every escape hatch while locking regular users into private arbitration, and most people still click "agree" without blinking because they just want their script fixed.
just do not buy the corporate pr about "empowering users" or "safety first" when the legal page underneath the chat box is written to keep every single risk on your side of the screen.
