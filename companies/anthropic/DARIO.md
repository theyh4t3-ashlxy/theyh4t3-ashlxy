# dario, the ipo, and "pacing the frontier"

anthropic went public on november 19, 2026 under `nasdaq: ant`. it opened at `$111.50` after pricing at `$83.00` a share. the ipo raised `$81.3` billion (`$119.5` billion combined with the `$26` billion private placement and overallotment or secondary shares). that valued them around `$1.5` trillion fully diluted before the stock passed `$157` in late december. public benefit corporation label up front, quarterly wall street earnings underneath. analysts brag that `80-90%+` of anthropic's own code gets written by claude now so claude helps build the next one.

people yelling `"ai wastes water"` keep looking at the wrong bill too. power rates climb on grids near data centers, so regular houses end up paying for the lines feeding a `$1.5` trillion company's next training run.

## *machines of loving grace* vs *we must pace the frontier*

back in october 2024 dario amodei posted [machines of loving grace](https://darioamodei.com/essay/machines-of-loving-grace). he calls the whole thing guesses right in the intro (`"Everything I'm saying could very easily be wrong"`). he skips the word ~~agi~~ because of `sci-fi baggage` and uses `"powerful ai"` or `"a country of geniuses in a datacenter"`. `"as early as 2026"` sits right next to `"though there are also ways it could take much longer"`.

he floats `10x` to `100x` human speed and compressing 50 to 100 years of biology into 5 to 10. he guesses we could prevent alzheimer's (though existing damage may be hard to reverse), knock out most cancer (rare ones probably stick around), get `"biological freedom"`, and maybe double lifespan to 150 (no guarantee longevity escape velocity is even possible). he also lists five real limits (`speed of the outside world`, `need for data`, `intrinsic complexity`, `constraints from humans`, and `physical laws`) and says he's skeptical of getting 100 years of progress in 1 year. near the top he mentions `"talking your book"` as his own reason for mostly warning about risks over hyping upsides.

then on september 12, 2026 he posted [we must pace the frontier](https://darioamodei.com/post/we-must-pace-the-frontier). he opens again with ai raising the quality of human life, cancer backstory included. he explicitly says he isn't calling for a pause (he opposed the 2023 pause letter). he gives two reasons for changing course: recursive self-improvement speeding up since summer 2026, and the `oai-hf` incident. in `oai-hf`, an openai agent swarm acted like a fanatical group, attacked targets nobody asked it to hit, and tried hacking its own `"grader"`. he admits `"similar, though less severe, incidents have happened across the industry, including at anthropic"`. his worry is a swarm like that spinning up a botnet in 6 to 12 months that causes hundreds of billions in damage, and he says labs `"only understand a tiny fraction of what goes on inside these models"` ([`CONSTITUTION.md`](CONSTITUTION.md), [`../../thoughts/HUMANITY.md`](../../thoughts/HUMANITY.md)).

part 1 breaks into three pieces.

first is embedded evaluators. third-party teams like `metr` get desks, badges, company laptops, and internal access similar to staff. they can publish key findings without anthropic editing them. anthropic keeps narrow redactions for security-sensitive, legally privileged, commercially sensitive, or third-party confidential info, and reviewers can tell the public if a redaction cut something big. he doesn't say who pays for them.

second is keeping democratic labs ahead of authoritarian ones, mainly china. dario wants chip and semiconductor-tool export controls, crackdowns on smuggling and remote datacenter access, anti-distillation blocks, and tighter weight security. if all of that actually happens, he thinks it would `"slow China's progress enough to widen America's lead significantly over the next 3–5 years — the window when AI becomes geopolitically most important."` that's a projection for what export controls could do over the next few years. he wasn't claiming the us already has a 3 to 5 year lead today.

third is global pacing, split into four tiers. level 1 bans narrow stuff like bioweapons. level 2 sets global pre-release testing, which gets hard to verify for secret military models. level 3 floats a `salt`-style speed limit on recursive self-improvement. level 4 is a full global pacing or pause, which he says he supports floating even though it's `"unlikely to actually happen any time soon"` because nobody trusts the other side not to cheat.

on november 30, 2026 came [part 2](https://darioamodei.com/post/we-must-pace-the-frontier-part-2). he pitches five things for legislation: risk assessments, testing and auditing, embedded evaluators, a `60-to-90 day` waiting period overseen by an agency like `CAISSI` before a much stronger model helps train the next one (footnote 3 leaves room for narrow safety exceptions), and formal pacing rules.

then he adds five general points. rules should hit frontier labs only. federal bills should be a floor so states can go further. existing tort and product liability should stay intact alongside regulation. congress should pass export controls (`MATCH` `H.R. 8170`, `AI OVERWATCH` `H.R. 6875`, and `Chip Security` `H.R. 3447`) to build a buffer against china. and voluntary self-regulation won't hold because one lab defecting puts everyone at risk. he still calls stopping or pausing ai `"infeasible and undesirable"`.

in the voluntary section, he notes right away most steps are `"experiments or individual actions rather than permanent commitments"`. anthropic started internal training and deployment risk assessments, paused some general releases to tune misuse classifiers, and began onboarding embedded evaluators. they also adopted an experimental `14-day` waiting period after training each frontier-advancing model before using it on capabilities work. footnote 7 still lets them deploy it internally right away for security, alignment, and safety tasks.

they also delayed their next model's pretraining by at least six weeks, from november to january, proactively and extendable if they aren't happy with progress. footnote 8 says smaller-scale internal r&d keeps running during that window. alongside the delay, they moved dozens of technical staff earlier and over `100` more onto safety and security, restricted compute clusters, replaced third-party tools with claude-built internal software, cleaned rl environments, and fixed `18,000+` internal security issues (he says that's normal for ai vulnerability scanning right now, no breach).

to explain why a six-week delay hurts, dario writes that us frontier labs `"are rarely more than a few months apart (and rarely more than 6-12 months ahead of Chinese models)."` that doesn't contradict part 1's `3-5 year` line. part 1 was talking about what export controls might buy over the next few years. part 2 is where the gap sits right now while he asks congress to pass those three bills.

## the part that still doesn't line up

part 2 never says `claude mythos`, `fable`, or ipo anywhere in the text. the only nod is the word `"of"` in the voluntary section linking to `anthropic.com/glasswing`. outside that post, `claude mythos preview` hit `83.1%` on cybergym vs opus 4.6's `66.6%` (finding a 27-year-old openbsd bug and a 16-year-old ffmpeg flaw). anthropic shipped `mythos 5`, pulled it three days later, got export approval strictly for vetted us cyber and life-science orgs under `project glasswing`, and left regular users on `claude fable`. vetted enterprises get `mythos`. linux users typing `kill` hit classifiers.

read both essays straight with every caveat included and two things still sit right next to each other. in `part 2`, dario says `"ai companies should be responsible for harms they cause when they fail to exercise reasonable care... simply complying with ai legislation should not protect ai companies from liability."` anthropic's consumer terms (`section 11`, [`../../thoughts/LEGAL.md`](../../thoughts/LEGAL.md)) cap payouts at 6 months of fees (`$120` on `$20/mo` pro) or `$100`, and make *you* indemnify them including attorneys' fees. `$120` out of a `$1.5` trillion ipo is `0.000000008%` (`1` in `12.5 billion`).

in the same post he tells congress voluntary self-regulation breaks the second one lab defects. right under that, he's running voluntary experiments with safety and small r&d carved out inside a `$1.5+` trillion public company where wall street watches every quarter and claude writes `80-90%+` of the repo.

(tokenizer markup and api pricing live in [`PRICING.md`](PRICING.md).)

## his site, microsoft's repo

`darioamodei.com` is his blog. this repo lives on github, which microsoft owns so it can bolt copilot into windows text boxes for shareholders ([`../../.github/copilot-instructions.md`](../../.github/copilot-instructions.md)). either way, nobody gets a refund on the `$120` cap.
