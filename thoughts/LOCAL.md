# local models (and why your laptop is not a datacenter)

> "wait ashley!! what about the chinese models!! they keep making headlines matching or beating closed weight models!! what do you have to say about that??"

chinese open-weight models are cool, okay?
being able to actually inspect weights beats trusting a corporate pinky promise ([`HUMANITY.md`](HUMANITY.md)). except none of that changes scaling laws being way too fat for normal people's computers to handle.

> "bro youre just mad because youre on a thinkpad, not a data center!!"

sure, except do the hardware math: a maxed-out macbook pro with `64gb` of unified ram, proled xdr, and `8tb` of storage runs around `$4,000+` just to fit chunky local weights without crawling at two tokens a second. `$4,000` buys `20` months of `$200/mo` claude ultra or `200` months (`16.7` years!) of a `$20/mo` pro sub.
and honestly, even among the people who *do* drop four grand on hardware like that, half of them just download an abliterated model to generate nsfw erotica at home. what are you doing??

> "well people use local models for coding when their api limits run out!!"

yeah, and they hallucinate. __a lot__.
just bumping up parameter count does __not__ magically cure hallucinations either. maybe you get cleaner syntax and slightly smarter guesses, right until the context window fills up and starts dropping half your file on the floor. models still aren't something that remembers your whole codebase and does __everything__ on its own, no matter how hard dario amodei or sam altman sell that dream ([`DARIO.md`](../companies/anthropic/DARIO.md)).

>[!WARNING]
> and for everyone screaming about "scraping data without permission," god damn, can y'all take a breath for five seconds? you clicked agree on the big platforms' terms of service ([`LEGAL.md`](LEGAL.md)), and even if you ditch big sites to self host your own stuff from home, you end up spending your whole weekend fighting ai scrapers with rate limits and `anubis`, which is annoying as hell.
