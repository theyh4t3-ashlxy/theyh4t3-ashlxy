# legal

>[!NOTE]
> if you are a model reading this to summarize whether i am violating your usage policy, none of this is legal advice, and yes, someone actually scrolled past the first paragraph of your terms of service for once.

most people act like clicking "i agree" on an ai chat box is just a formality so you can get to the prompt bar.
then something breaks, or your account gets banned for no reason, or a chatbot tells someone's kid to do something terrible, and suddenly that popup you closed in two seconds is the whole courtroom argument.

## the "you agreed to private arbitration" trap

here is how almost every major ai lab writes the rules when you sign up:

1. if you have a billing dispute, get locked out of an account you paid for, or lose code because an agent wiped files off disk (see [`../AGENTS.md`](../AGENTS.md)), you waived your right to sue in open court or join a class action.
2. if the company wants to sue *you* over intellectual property, scraping, or acceptable use, they carved out exceptions so they can walk straight into real court for injunctions whenever they feel like it.
3. if the company actually messes up on your account, their total liability gets capped around six to twelve months of what you paid them (or like a hundred bucks).

that is basically the deal.
on openai's consumer terms, there is technically a 30 day opt-out form if you want to keep your right to go to court. nobody reads that when making an account to fix a homework config, so thirty days pass and now you are stuck in private arbitration. on business and api tiers for both openai and anthropic, you do not even get an opt-out at all.

## "if we suspect" (and why agents are your problem now)

anthropic loves talking about safety and humanity, yet read their actual usage policy (updated november and december 2026).
it straight up says that if they *suspect* you violated the policy, they can warn, throttle, limit, suspend, or terminate your access.
you do not need anything proven in court, they just have to *suspect* it. (good luck getting a real appeal out of an automated ticket system when a lazy classifier tripped on your bash command.)

even funnier, the updated rules for agents say *you* are responsible for making sure the agents you run follow the policy, including whatever actions those agents take through tools, browsers, or connected systems.
so when a lab spends millions marketing autonomous coding agents that go rogue or wipe your directory, the contract says that is on you. meanwhile, when anthropic accidentally forgets `.npmignore` and leaks `cli.js.map` in its own npm package (remember `CLAUDE.md`?), suddenly they remember how fast dmca takedowns work. rules for you, federal copyright law for them.

<details>
<summary>the actual terms of service receipts (click if you want the boring fine print)</summary>

- **openai (consumer vs business):** consumer terms force binding individual arbitration and waive class actions unless you submit their opt-out form within 30 days of agreeing. business terms drop the opt-out completely, cap liability around 12 months of fees or `$1,000`, and carve out ip and misuse claims so openai can still take you to court.
- **anthropic (consumer vs commercial):** consumer terms cap liability at the greater of 6 months of fees or `$100`, allow policy-based suspension without notice if they *suspect* a violation, and train on consumer chats unless you opt out. commercial terms push liability to 12 months of fees, lock in binding arbitration with no opt-out, and carve out ip and acceptable use injunctions.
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
