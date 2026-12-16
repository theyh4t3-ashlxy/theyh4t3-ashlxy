# the ram podcast clip

every couple weeks a 30-second podcast clip blows up on x with zero context and everyone yells at each other over something nobody said. the funny part is watching the full five minutes beforehand and realizing the ceo crying about being misquoted still looks awful anyway.

## what x clipped vs what sam altman actually said

the version flying around x was basically that sam altman hates laptops and wants to take your ram away because consumer memory is wasteful. someone even put a `ram-altman` bash script on github a week later that polls your linux box every five minutes and jokes about emailing sam once a day if over `10%` of your ram is sitting idle.

what he actually said on john collison's `cheeky pint` podcast was about global dram supply vs local ai inference:

> "from a global allocation perspective, actually, it's quite terrible to have everybody have a bunch of the world's limited supply of dram sitting on their own computer, and being used 5% of the time. like, you want maximum utilization in the cloud if you're trying to deal with this very supply-constrained environment."

## why full context still doesn't save him

> "but ashley!! he clarified later that he wants tons of memory made and supports people putting as much ram in their pcs as they want, changed his display name to ram altman, and said getting clipped out of context was fucking annoying!!"

cool, he wasn't literally asking cops to come confiscate your laptop sticks. except complaining about getting clipped still skips the tiny detail where openai's stargate deals with samsung and sk hynix targeted up to `900,000` dram wafers a month (`~40%` of global dram output) right before micron started winding down `crucial` and a `32gb` ddr5 kit shot past `$400` ([`thoughts/MEMORY.md`](../../thoughts/MEMORY.md)).

do the actual math on his "5% utilization" pitch too:
- `5%` utilization of a day is `1.2` hours of slamming local memory for heavy inference while your pc idles or browses the other `95%` of the time.
- buying a `32gb` ddr5 kit *once* (even at scalped `$400` cartel prices) costs `$400` total.
- renting `$200/mo` cloud ai tiers instead costs `$2,400` a year, or **`$7,200` over three years**. that is **`18x` the price** of just owning the ram on your desk!

owning hardware at "5% utilization" isn't wasteful inefficiency, it's the reason your computer doesn't hike subscription prices overnight, lock models behind weekly caps, or pop up `"try a short break"` banners when a chat gets long.

sure, x clipped him for ragebait without the five minutes beforehand. locking up ~`40%` of global dram supply to sell monthly cloud subscriptions still doesn't look like innocent "allocation math" either (i do not buy it).
