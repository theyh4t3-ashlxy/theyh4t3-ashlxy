# the ram price fixing lawsuit

everyone just blames normal ai demand for ram prices shooting up, which is only half of what happened. samsung, sk hynix, and micron control over `90%` of the global dram market, and in *garciaguirre v. samsung electronics* (case no. `5:26-cv-06345`, northern district of california), consumers and small businesses are suing all three of them over conventional dram price spikes across an 18-month squeeze.

openai isn't even a defendant in the lawsuit, even though their stargate deal is sitting right in the middle of it (for sam altman's podcast meltdown over that, see [`PODCAST.md`](../companies/openai/PODCAST.md)).

## "it's just normal ai demand!!" (no it isn't)

> "but ashley!! hbm literally takes `~3x` the wafer silicon per gigabyte of ddr5 and cleanroom dram fabs take years to build, so isn't that just hardware physics??"

to be fair, hardware physics *is* real: wafer area and fab lead times are actual constraints, and nobody is pretending you can spawn a cleanroom fab overnight (that's the strawman fabs love implying anyone criticizing them believes).
except physics does not explain why all three companies phased out ddr3 and ddr4 lines together, walked away from normal buyer contracts, started vetting customers with the exact same checklist questions, and refused to ramp conventional dram back up while prices exploded. then samsung and sk hynix signed preliminary deals tied to openai's stargate buildout right before micron wound down `crucial`, its consumer retail brand. think about how dumb that looks if it were pure free-market demand: micron was the __only__ one of the three still selling straight to normal retail consumers while ddr5 prices hit record highs, and instead of cashing in on retail buyers they walked away from consumer channels right as the other two locked in openai.

>[!NOTE]
> back in `2005` samsung pleaded guilty and paid a `$300` million criminal fine and hynix paid `$185` million for fixing dram prices, while micron dodged criminal fines in the same cartel investigation by flipping as the doj whistleblower. acting like these three would never coordinate to starve supply is comedy.

## "hawks flying in formation"

when the three tried getting `garciaguirre` dismissed, their lawyers invoked judge posner's *text messaging* line arguing that companies in tight oligopolies naturally watch each other `"like hawks"` (conscious parallelism, not a cartel).

on november 14, 2026, u.s. district judge noël wise denied their joint motion to dismiss completely, writing that the synchronized production cuts and identical customer-vetting questions looked `"more akin to hawks flying in formation – an activity that hawks ordinarily do not do."`

## so does ram get cheap again or what

no :/

> "wait ashley!! i saw a youtube thumbnail saying THE RAM CRISIS IS OVER because the judge didn't dismiss it!!"

classic hardware-youtube strawman off court orders nobody read. surviving a motion to dismiss does not mean the companies lost or that prices drop next tuesday. it just moves the case into discovery, where plaintiffs finally get internal emails and margin data instead of earnings-call pr.

do the actual math on what you're losing today vs what a class action pays:
- a `32gb` ddr5 kit jumping `4x` from `~$100` to `$400+` costs you **`$300+` extra out of pocket right now** (the complaint tracks far steeper spot hikes over 18 months).
- there is no settlement and no claim form yet. even if buyers win or settle four years from now, lawyers take their cut and you get maybe a `$20` check in 2030. `$20 / $300` recovers **`6.7%`** of the markup, leaving you **`-$280` net in the hole**.

meanwhile micron has been locking hyperscalers into multi-year take-or-pay `strategic customer agreements` stretching through `2030` and `2031`, and analysts don't expect retail memory supply to normalize before then either. surviving one motion to dismiss is not saving your pc build anytime soon.
