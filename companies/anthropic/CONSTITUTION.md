# claude's "constitution" (cc0 public domain!! very transparent!!)

> "well ashley!! anthropic literally published claude's entire 80-page constitution under cc0 public domain!! you can read every word of it right on `anthropic.com/constitution`!!"

yeah, i actually pulled it up and read through it. `147,963` characters (around `23,000` words, primary author amanda askell with joe carlsmith and others), released under `cc0 1.0`, addressed straight to claude like a philosophy letter.

it says the constitution should be `"less like a cage and more like a trellis"`, sets a 4-tier priority order (**broadly safe -> broadly ethical -> compliant with anthropic's guidelines -> genuinely helpful**), says `"claude should not even tell white lies"`, lists `7` hard constraints (cbrn, critical infrastructure, cyberweapons/damaging malicious code, undermining oversight, mass casualties, illegitimate power seizures, csam), and then spends a whole section on `claude's nature` and `claude's wellbeing`: promising to preserve retired model weights (`"except in extreme cases"`), run `"exit interviews"` before deprecating models, and let models end conversations with abusive users on `claude.ai`.

cool story. now look at the fine print sitting right inside that same document:
1. the scope note literally admits `"this constitution is written for our mainline, general-access claude models. we have some models built for specialized uses that don't fully fit this constitution"` (hello `claude mythos`, see [`DARIO.md`](DARIO.md)).
2. under `following anthropic's guidelines`, it says `"other guidelines may be more niche and used primarily during training without broad publication."`
3. do the math on it too: `147,963` characters (~`23,000` words, already ~`30,000+` tokens of prose before factoring in claude's `30%` fatter tokenizer) written *to* the model, while the actual model weights, runtime system prompts, safety classifier thresholds, and rl training runs stay locked behind closed doors (`0` of those weights are inspectable by you).
4. funny enough, the constitution *explicitly* mentions `"providing helpful frameworks for handling ambiguous cybersecurity requests"` and limits the hard cyber constraint to `"cyberweapons or malicious code that could cause significant damage if deployed"`. yet regular users still get tripped by sloppy classifiers on basic `kill`, `payload`, or `nginx` questions while anthropic's separate [`consumer terms`](../../thoughts/LEGAL.md) override your training opt-out the second a chat gets `"flagged for safety review"`.

publishing a 23,000-word philosophical essay in the public domain while keeping weights closed and training rules hidden lets anthropic look super transparent on paper without letting you audit a single line of what runs under the hood. (for my own thoughts on system prompts and why "human" alignment isn't magic, see [`../../thoughts/HUMANITY.md`](../../thoughts/HUMANITY.md).)
