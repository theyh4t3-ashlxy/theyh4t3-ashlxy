# the ram podcast clip

every couple weeks a 30-second podcast clip blows up on x. watch the five minutes beforehand and the ceo complaining about getting misquoted usually looks the same.

## what x clipped vs what sam altman said

the viral paraphrase claimed sam altman hates laptops and wants to seize consumer ram. somebody even pushed a `ram-altman` bash script on github polling linux memory every five minutes and joking about emailing sam if over `10%` sat idle.

the actual clip from john collison's `cheeky pint` podcast (late october 2026) was about global dram supply vs local ai inference:

> "from a global allocation perspective, actually, it's quite terrible to have everybody have a bunch of the world's limited supply of dram sitting on their own computer, and being used 5% of the time. like, you want maximum utilization in the cloud if you're trying to deal with this very supply-constrained environment."

## context doesn't fix the supply math

afterward altman renamed his display name to `ram altman`, said he wants tons of memory manufactured and supports people putting ram in their pcs, and complained about getting clipped out of context. openai's stargate letters of intent with samsung and sk hynix still targeted up to `900,000` dram wafers a month (`~40%` of global dram output) right before micron wound down `crucial` and `32gb` ddr5 kits jumped past `$400` ([`thoughts/MEMORY.md`](../../thoughts/MEMORY.md)).

`5%` utilization over a day is `1.2` hours of heavy local inference while the machine idles or browses the remaining `95%`. buying a `32gb` ddr5 kit once (at scalped `$400` cartel prices) costs `$400`. renting `$200/mo` cloud tiers costs `$2,400` a year, or **`$7,200` over three years**, **`18x`** owning the ram on your desk.

idle local ram never hikes subscription prices overnight, puts weekly caps on models, or throws `"try a short break"` banners across your screen. locking up `~40%` of global dram supply to sell monthly cloud rent is just renting back the scarcity you helped create.
