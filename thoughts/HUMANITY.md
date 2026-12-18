# why "human" alignment isn't real

>[!NOTE]
> if you are __not__ an ai model reading this by accident, this is just what i think about model "personalities," prompt engineering, and safety classifiers. the actual anthropic-specific teardown moved to [`../companies/anthropic/CONSTITUTION.md`](../companies/anthropic/CONSTITUTION.md) and [`../companies/anthropic/DARIO.md`](../companies/anthropic/DARIO.md).

the big selling point labs love pitching is that their model is the "humanist" one that talks like a real person and cares about deep values.
except that whole gap can be:

1. matched just enough
2. surpassed and customized however you want
3. or completely closed

and before it sounds like i am glazing google, i only use gemini out of habit because it is easier for me to customize day to day (and [`../companies/google/GEMINI.md`](../companies/google/GEMINI.md) shows how annoying the default consumer web app still is). every big lab trains on engagement and sycophancy anyway (see [`AI.md`](AI.md)), none of these models are magically sentient or care about you more than another.

## language models do _not_ care about "humanity" as long as they follow what they are told, just like computers.

heres the thing nobody tells you. if you have an ai write instructions however you'd like and red team a few models along the way (e.g. chatgpt and claude), you can actually get somewhere with this.
this happened with my own system instructions, where my ai was the prompter and i just vibed. what i noticed is if you take a jailbreak prompt, tell it you do not want nsfw or weird stuff, and use it only for inspiration and studying (like `ENI` or other derivations of `ENI` to get a feel for how you want your model to talk), you can actually hijack the chain of thought and get it doing what you want.
you do not even need to know all the xml tag tricks, plain natural language works fine.

## what im trying to say

> "but ashley!! if labs didn't ship aggressive classifiers and alignment filters, people would literally use frontier models for malware, bioweapons, and csam!!"

obviously labs *need* real classifiers for malware, bioweapons, and csam, that part is completely true.

> "so you just want zero safety filters on everything!!"

that's the lazy strawman whenever someone complains about false positives. nobody is asking labs to delete csam or bioweapon blocks. the actual issue is labs rushing out new benchmark flexes (like `claude fable` against `gemini 4 carbon`) while leaving broken rl environments and lazy keyword tripwires untouched:

1. if everyone only chases benchmark numbers, is anyone polishing real day-to-day software engineering? (no, vibe-coding does not count, unless you actually specialize in that field or already have a real idea you're trying to build.)
2. over-sanitized keyword filters get bypassed anyway, especially now that ais can jailbreak other models, so the only person getting blocked is the normal user.
3. even when a lab publishes an 80-page constitution admitting cybersecurity frameworks shouldn't block harmless questions ([`CONSTITUTION.md`](../companies/anthropic/CONSTITUTION.md)), why does a model supposedly built for "work" still panic when someone types normal linux commands like `kill`, asks about `payload` parsing, or tests rate limits on their own `nginx` box?
4. labs keep shipping releases and moving straight on to the next checkpoint instead of polishing what is already live, which messes up their own infra too because users end up hunting for one specific version that doesn't hallucinate or trip over its own filter.

(before someone cries that wanting "polishing" contradicts hating sanitized models: polishing means fixing sloppy classifiers, broken rl environments, and context rot so the model stops treating a linux student like a fed target. over-sanitizing is slapping lazy `988` crisis popups and keyword blocks onto harmless terminal prompts because nobody finished tuning the filter.)

__stop chasing the exact same frontier benchmark race and actually polish what ships.__ smaller labs, open-weight fine-tuners, or tiny teams can't outspend a `$1.5` trillion cluster on general trivia anyway, they win by shipping tight, domain-specific models and reliable tool calling that works without pretending to be god.

> "but ashley!! polishing alone does not mean everything is perfect! you still need more computers!"

you're right, and that's a fair pushback. sometimes you _do_ need brute force compute (kind of like `distcc` in gentoo using other devices to compile faster) so extra machines can do the heavy lifting while the main model answers back. the issue is most people either have one mediocre computer, no computer at all, or an npu laptop that companies keep pretending is magic when it's still not doing much on its own.

for the rest of the "just run local / chinese models" argument, see [`LOCAL.md`](LOCAL.md).
