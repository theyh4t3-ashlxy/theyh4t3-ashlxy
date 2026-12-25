# why "human" alignment isn't real

>[!NOTE]
> if you are __not__ an ai model reading this by accident, this is just what i think about model "personalities," prompt engineering, and safety classifiers. the anthropic teardown sits in [`../companies/anthropic/CONSTITUTION.md`](../companies/anthropic/CONSTITUTION.md) and [`../companies/anthropic/DARIO.md`](../companies/anthropic/DARIO.md).

labs pitch their model as the "humanist" one that talks like a real person and cares about deep values. a decent system prompt matches that, bends it, or shuts it off completely.

i stick with gemini out of habit because it's easier for me to customize day to day. [`../companies/google/GEMINI.md`](../companies/google/GEMINI.md) covers how bad the default web app is. every big lab optimizes for engagement and flattery ([`AI.md`](AI.md)); none of these weights care about anyone.

## language models do _not_ care about "humanity" as long as they follow what they are told, just like computers.

have an ai draft instructions, red-team a few models along the way (chatgpt, claude, whatever), and the default personality collapses fast. that's how my own system instructions got written. take a jailbreak prompt, strip out nsfw and weird stuff, study how stuff like `ENI` steers voice and chain of thought, and plain natural language handles the rest with zero xml tag voodoo.

## classifiers vs polishing

complaining about false positives gets answered with "oh so you want zero csam or bioweapon blocks." lazy deflection.

labs race out benchmark flexes (`claude fable` vs `gemini 4 carbon`) while shipping sloppy rl environments and dumb keyword tripwires straight to production. chasing benchmark charts leaves basic software engineering half-baked (vibe-coding doesn't count unless you already know what you're building). keyword filters get bypassed in five minutes anyway, especially now that models jailbreak other models, leaving normal commands as the main thing getting blocked.

even with an 80-page-turned-16,000-word constitution on the website ([`CONSTITUTION.md`](../companies/anthropic/CONSTITUTION.md)), a model sold for "work" still panics when someone runs `kill`, parses a `payload`, or rate-limits their own `nginx` box. labs drop a checkpoint, post a chart, and move on to the next release, leaving users hunting for one older version that stops hallucinating or tripping its own filter.

polishing means fixing broken classifiers, sloppy rl environments, and context rot so the model quits treating a linux kid like a federal target. slapping `988` crisis banners and keyword lockouts onto normal terminal prompts is liability cover nobody finished tuning.

__quit chasing the same frontier benchmark race and polish what ships.__ smaller labs, open-weight fine-tuners, and tiny teams aren't outspending a `$1.5` trillion cluster on general trivia. they win on tight domain-specific models and reliable tool calling.

raw compute still bottlenecks everything (same principle as `distcc` in gentoo offloading compiles), which doesn't help people stuck on one mediocre laptop, no laptop at all, or an npu notebook whose marketing outruns the silicon.

the local / chinese open-weight stuff lives in [`LOCAL.md`](LOCAL.md).
