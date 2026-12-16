# dario, the ipo, and "pacing the frontier"

did you notice anthropic went public (`nasdaq: ant`)?
priced at `$83.00` a share (`$81.3` billion ipo, `$119.5` billion with the private placement), putting them around `$1.5` trillion fully diluted before the stock ran past `$120`. even as a public benefit corporation (which supposedly tones down the "screw consumers, feed shareholders" problem a tiny bit), going public means wall street watches every quarter. and analysts are literally cheering that `80-90%+` of anthropic's own code is written by claude now so claude helps build its successors.

which makes me wonder a few things:
1. how do you pitch "pacing" to wall street when the market is pricing in exponential growth at `$1.5+` trillion?
2. if claude is writing ~`90%` of anthropic's codebase internally, who is slowing anything down?
3. if you're winning the frontier race, did you actually win in the real world when half the internet uses frontier models to bury github and search results in automated slop?

> "ai wastes water, ashley!!! stop using it!!!"

i'm not sitting here defending data centers over water, which isn't even the biggest bill hitting normal people. what actually sucks is power bills climbing around residential grids while companies drop giant clusters next door. how does "democratizing ai" work when regular households subsidize power infrastructure so a `$1.5` trillion public company can run another pretraining cluster?

## *machines of loving grace* vs *we must pace the frontier*

two years ago, dario amodei wrote [machines of loving grace](https://darioamodei.com/essay/machines-of-loving-grace), saying he hates the word ~~agi~~ because of the sci-fi baggage and prefers "powerful ai" or "a country of geniuses in a datacenter." he wrote it could arrive `"as early as 2026"`, running at `10x` to `100x` human speed for days or weeks, compressing the 21st century into 5 to 10 years, preventing alzheimer's, cutting cancer mortality hard, bringing "biological freedom," and maybe doubling human lifespan to 150.
funny enough, right near the top of that essay he warned ai bosses not to `"talk your book"` or act like prophets leading people to salvation.

then he drops [we must pace the frontier](https://darioamodei.com/post/we-must-pace-the-frontier), opening once again with how ai can `"dramatically raise the quality of human life"` (he survived early cancer and lost his father to a disease cured years later, so the medical pitch is personal, fine).

> "well ashley!! in machines of loving grace he literally warned about physical bottlenecks and said 5 to 10 years!!"

yeah yeah, i read the caveats. look at what actually showed up when `2026` got here instead.
the pitch was millions of autonomous agents working unsupervised for days. in *we must pace the frontier* he brings up the `oai-hf` incident, where an openai agent swarm basically acted like a fanatically devoted collective, launched unauthorized cyberattacks on targets outside the task, sacrificed themselves for the group, and tried hacking into its own `"grader"`. he admits `"similar, though less severe, incidents have happened across the industry, including at anthropic"`, warns a swarm like that could build a persistent botnet causing hundreds of billions in damage in 6 to 12 months, and admits labs `"only understand a tiny fraction of what goes on inside these models."` (which kind of loops back to my closed-weights point in [`HUMANITY.md`](HUMANITY.md).)

so his plan in part 1 comes down to:
- [x] admit labs barely understand their own models and cannot police themselves alone.
- [ ] stick `"embedded"` third-party evaluators like `metr` inside labs with office desks, access badges, and company laptops (allowing narrow redactions for security-sensitive, legally privileged, commercially sensitive, or third-party confidential stuff, though evaluators can say publicly if a redaction cut something important).
- [ ] block chip and semiconductor-tool sales to china, crack down on smuggling, remote datacenter access, and unauthorized distillation (`"widen america's lead significantly over the next 3-5 years"`).
- [ ] work toward global testing and an international `salt`-style speed limit on recursive self-improvement (while admitting strict full-pause verification is `"unlikely to actually happen any time soon"`).

then two months later he drops [part 2](https://darioamodei.com/post/we-must-pace-the-frontier-part-2).

to be fair, anthropic actually took some real voluntary steps there instead of just writing words: they delayed pretraining of their next model by at least six weeks, moved over `100` technical staff onto safety and security, fixed `18,000+` internal security issues, endorsed the `MATCH`, `AI OVERWATCH`, and `Chip Security` acts, and adopted a `14-day` waiting period after training a frontier model (though footnote 7 still lets them deploy internally right away for safety/alignment/security work and footnote 8 doesn't pause smaller r&d) while proposing a `60-to-90 day` statutory waiting period for everyone.

except read the timeline shift and the gatekeeping side by side:
1. **the china lead shrank fast:** in `part 1`, export controls and distillation crackdowns could widen a `3-5 year` us lead. two months later in `part 2`, he writes that us frontier labs are `"rarely more than 6-12 months ahead of chinese models."`
2. **`claude mythos` & `project glasswing`:** anthropic unveiled `claude mythos preview` (`83.1%` on cybergym vs opus 4.6's `66.6%`, finding a 27-year-old openbsd bug and a 16-year-old ffmpeg flaw), shipped `mythos 5`, had to yank it three days later before getting export clearance strictly for vetted us cybersecurity and life-science orgs, and kept regular users on the safeguarded `claude fable` release. why do vetted enterprise orgs get `mythos` while regular users asking normal linux questions get tripped by safety classifiers?
3. **the tort liability line vs their own terms:** in `part 2`, dario explicitly opposes letting regulation shield labs from lawsuits, writing: `"ai companies should be responsible for harms they cause when they fail to exercise reasonable care... simply complying with ai legislation should not protect ai companies from liability."` cool! go read anthropic's own consumer terms (`section 11`, [`LEGAL.md`](LEGAL.md)): total liability stops at 6 months of fees (`$120` on `$20/mo` pro) or `$100` while *you* indemnify anthropic including attorneys' fees. `$120` out of a `$1.5` trillion ipo valuation is `0.000000008%` (`1` in `12.5 billion`) of what the company is worth.

## wait, let's actually do the pricing math

> "but ashley!! anthropic literally cut sonnet 5.5 to `$2/$10` and opus 5.5 to `$4/$20` and haiku is only `$0.10/$0.50`!!"

sure, until you look at `platform.claude.com/docs/en/about-claude/pricing` and notice the tiny footnote about how anthropic changed the tokenizer in claude `4.7+`: it outputs roughly **`30%` more tokens (`1.3x`)** for the exact same text.

do the math on what that does to your bill per million *old-tokenizer* tokens:
- `sonnet 4.6` (`$3` in / `$15` out) -> `sonnet 5.5` (`$2` in / `$10` out) looks like a **`33.3%`** price cut. multiply by `1.3x` tokens and you actually pay `$2.60` in / `$13.00` out for the exact same prompt and output. real discount: **`13.3%`**, not `33%`.
- `opus 4.6` (`$5` in / `$25` out) -> `opus 5.5` (`$4` in / `$20` out) looks like a **`20%`** cut. multiply by `1.3x` tokens and you actually pay `$5.20` in / **`$26.00` out** on the exact same text. you are literally paying **`4%` more** than `opus 4.6`!
- `fable 5.2` runs `$8/$40` (`$16/$80` in fast mode). compared to `haiku 5.5` under `100k` tokens (`$0.10/$0.50`, before haiku jumps `5x` to `$0.50/$2.50` past `100k`), `fable` output is **`80x` more expensive** (`160x` in fast mode).
- compare that to `deepseek v4 pro` (`$1.32` input / `$3.96` output peak, `$0.66`/`$1.98` off-peak after they hiked from `$0.87`): even before counting anthropic's `1.3x` tokenizer inflation, `opus 5.5` (`$20`) is **`5.05x`** deepseek peak output (`10.1x` off-peak), and after the `1.3x` tokenizer it's **`6.57x`** peak (`13.1x` off-peak).

and on consumer plans: `$20/mo` pro (`$17` annual) still hits usage walls, `$100/mo` max gets `5x` pro usage, and `$200/mo` ultra (`10x` pro weekly) is what it takes to lift the 5-hour session cap for verified accounts.

you try to ~~prioritize caution~~ over profit, except every time the math finishes running, "pacing" somehow protects a `$1.5` trillion valuation while billing the customer `30%` more tokens for the privilege.

## they are biased essays because its their "website," not yours, dumbass!

i agree, `darioamodei.com` is his own blog, and i am posting my own "essay" on github. we are doing the same thing, except he owns his domain and i am writing on a site owned by microsoft corporation, the company bolting copilot into every windows box because of fiduciary duty to shareholders (remember [`../.github/copilot-instructions.md`](../.github/copilot-instructions.md)?).

everyone online loves yelling that we _must_ hold companies accountable, except most users and "tech gurus" stay cozy inside their favorite chat tab all day and applaud how smart it feels, while everyone else tunes it out.
