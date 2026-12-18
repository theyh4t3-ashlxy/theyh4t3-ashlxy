# local models (and why your laptop is not a datacenter)

> "wait ashley!! what about chinese open-weight models!! you can inspect weights directly instead of trusting a corporate pinky promise!!"

chinese open-weight models actually *are* worth giving credit to, and inspecting weights directly beats trusting closed labs ([`HUMANITY.md`](HUMANITY.md)).

> "but ashley!! you don't need a `$4,000+` macbook pro!! a used `$1,200` `24gb` rtx `3090` rig running quantized `32b` coding models destroys a `$4k` macbook on price per token with zero telemetry and zero rate limits!!"

that part is genuinely fair if you need offline access, nda privacy, or zero cloud nanny popups. a used `24gb` `3090` rig really does beat a `$4k` macbook on price per token.

> "well just run a local model on your laptop instead of paying openai!!"

and there's the strawman in local-ai threads, acting like an average `16gb` student laptop runs frontier coding weights without choking. once you want frontier-class weights without heavy quantization rot, a `64gb+` unified-ram macbook pro still runs `$4,000+` (`20` months of `$200/mo` claude ultra or `16.7` years of a `$20/mo` pro sub).

> "okay but people still use smaller local models as backup when api limits run out!!"

yeah, and smaller quantized local models hallucinate. __a lot__.
just bumping up parameter count does __not__ magically cure hallucinations either. maybe you get cleaner syntax and slightly smarter guesses on single-file snippets, right until a messy multi-file refactor fills the context window and the model drops half your codebase on the floor. local models still aren't something that remembers your whole repo and does __everything__ on its own, no matter how hard dario amodei or sam altman sell that dream ([`DARIO.md`](../companies/anthropic/DARIO.md)).

>[!WARNING]
> and for everyone screaming about "scraping data without permission," god damn, can y'all take a breath for five seconds? you clicked agree on the big platforms' terms of service ([`LEGAL.md`](LEGAL.md)), and even if you ditch big sites to self host your own stuff from home, you end up spending your whole weekend fighting ai scrapers with rate limits and `anubis`, which is annoying as hell.
