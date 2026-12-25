# local models (and why your laptop is not a datacenter)

chinese open-weight models let you inspect the weights without a corporate pinky promise ([`HUMANITY.md`](HUMANITY.md)), and a used `$1,200` `24gb` rtx `3090` tower handles quantized `32b` models offline with zero telemetry or rate limits.

your `16gb` student laptop still chokes on frontier coding weights. if you want large weights without heavy quantization rot inside one portable machine, a `64gb+` unified-ram macbook pro costs `$4,000+` (`20` months of `$200/mo` claude ultra, or `16.7` years of a `$20/mo` pro sub).

smaller quantized local models hallucinate. __a lot__. adding parameters does not kill hallucinations either. you get cleaner syntax on single-file snippets until a multi-file refactor eats the context window and drops half your repo on the floor. local models don't remember your whole codebase and do __everything__ on their own, whatever dario amodei or sam altman pitch ([`DARIO.md`](../companies/anthropic/DARIO.md)).

>[!WARNING]
> if you're yelling about "scraping data without permission," go reread the terms you clicked agree on ([`LEGAL.md`](LEGAL.md)). ditch big sites to self host from home and you burn weekends fighting ai scrapers with rate limits and `anubis` anyway.
