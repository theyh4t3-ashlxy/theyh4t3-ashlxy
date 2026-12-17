# local models (and why your laptop is not a datacenter)

> "wait ashley!! what about the chinese models!! they keep making headlines matching or beating closed weight models!! what do you have to say about that??"

chinese open-weight models are cool, okay?
being able to actually inspect weights beats trusting a corporate pinky promise ([`HUMANITY.md`](HUMANITY.md)). except none of that changes scaling laws being way too heavy for normal consumer hardware to run comfortably.

> "but ashley!! you don't need a `$4,000` macbook pro!! people run quantized `32b` coding models on a used `$1,200` rtx `3090` rig with zero telemetry and zero rate limits!!"

fair if you actually need offline access, nda privacy, or zero cloud nanny popups, and yeah a used `24gb` `3090` rig destroys a `$4k` macbook on price per token. except once you want frontier-class weights without heavy quantization rot, a `64gb+` unified-ram macbook pro still runs `$4,000+` (`20` months of `$200/mo` claude ultra or `16.7` years of a `$20/mo` pro sub).

> "well people use local models for coding when their api limits run out!!"

yeah, and smaller quantized local models hallucinate. __a lot__.
just bumping up parameter count does __not__ magically cure hallucinations either. maybe you get cleaner syntax and slightly smarter guesses on single-file snippets, right until a messy multi-file refactor fills the context window and the model drops half your codebase on the floor. local models still aren't something that remembers your whole repo and does __everything__ on its own, no matter how hard dario amodei or sam altman sell that dream ([`DARIO.md`](../companies/anthropic/DARIO.md)).

>[!WARNING]
> and for everyone screaming about "scraping data without permission," god damn, can y'all take a breath for five seconds? you clicked agree on the big platforms' terms of service ([`LEGAL.md`](LEGAL.md)), and even if you ditch big sites to self host your own stuff from home, you end up spending your whole weekend fighting ai scrapers with rate limits and `anubis`, which is annoying as hell.
