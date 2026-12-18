# local models (and why your laptop is not a datacenter)

chinese open-weight models actually *are* worth giving credit to. being able to inspect weights directly beats trusting a corporate pinky promise ([`HUMANITY.md`](HUMANITY.md)), and on the hardware side, the strongest counterargument is that you don't *have* to buy a `$4,000+` macbook pro: a used `$1,200` `24gb` rtx `3090` rig running quantized `32b` models destroys a `$4k` macbook on price per token with zero telemetry, zero rate limits, and zero cloud nanny popups if you actually need offline access or nda privacy.

the strawman in local-ai threads is telling normal students to `"just run models locally on your laptop instead of paying openai"` as if an average `16gb` laptop runs frontier coding weights without choking. once you want frontier-class weights without heavy quantization rot, a `64gb+` unified-ram macbook pro still runs `$4,000+` (`20` months of `$200/mo` claude ultra or `16.7` years of a `$20/mo` pro sub).

even when people use smaller local models as backup when api limits run out, they hallucinate. __a lot__.
just bumping up parameter count does __not__ magically cure hallucinations either. maybe you get cleaner syntax and slightly smarter guesses on single-file snippets, right until a messy multi-file refactor fills the context window and the model drops half your codebase on the floor. local models still aren't something that remembers your whole repo and does __everything__ on its own, no matter how hard dario amodei or sam altman sell that dream ([`DARIO.md`](../companies/anthropic/DARIO.md)).

>[!WARNING]
> and for everyone screaming about "scraping data without permission," god damn, can y'all take a breath for five seconds? you clicked agree on the big platforms' terms of service ([`LEGAL.md`](LEGAL.md)), and even if you ditch big sites to self host your own stuff from home, you end up spending your whole weekend fighting ai scrapers with rate limits and `anubis`, which is annoying as hell.
