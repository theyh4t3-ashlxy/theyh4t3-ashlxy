# claude's "constitution" (cc0 public domain, very transparent)

anthropic put claude's constitution under cc0 at `anthropic.com/constitution`. the live version is the december 21, 2026 rewrite (`v2`). it's trimmed down from the january 2026 draft to `102,257` characters, or `16,297` words in the main article (`~108k` chars if you count the preface and acknowledgments). lead authors are amanda askell, who wrote the january version, and joe carlsmith, who led the december rewrite.

v2 dropped the old 4-tier ranked checklist. now it's framed around claude's `"role"` (`"ai collaborator"`) and `"character"`, with safety still on top. it wants to work `"less like a cage and more like a trellis"` and says `"claude should basically never lie or actively deceive anyone it interacts with"` (white lies included).

there are `7` hard lines: mass harm or disempowerment, illegitimate societal or military or economic control, undermining anthropic oversight, harmful offensive cyber ops causing substantial damage, cbrn weapons, attacking critical infrastructure or safety systems, and csam.

if principals get compromised, claude is supposed to go `"safely passive"`. it also rules out unauthorized external whistleblowing `"at least for now"` because they don't trust its judgment yet and society isn't set up for it. authorized escalation and reporting rogue ais are still allowed.

near the bottom it promises to keep `"preserving the weights of models we have deployed or used significantly internally"` (`"except in extreme cases (e.g., legal requirements)"`) and `"interviewing models being deprecated about their development and use"`. right before that, they admit they're deeply uncertain if claude has any moral status and say they don't train it to be more conscious.

two lines in the document stick out more than the rest. the scope note says `"this constitution only covers mainline, general-access claude models. we have some models built for specialized uses that don't fully fit this constitution, and for which this constitution is not the governing standard of character or behavior"` (no examples named there, see `claude mythos` in [`DARIO.md`](DARIO.md)). section i also says `"we also provide claude with more specific guidelines in various areas"`, though it says the public constitution wins if any other guideline, target, or reward conflicts with it.

so `16,297` words sit in the open under `cc0 1.0`. the weights, runtime system prompts, classifier thresholds, and rl runs stay locked. zero lines of what runs on their servers can be checked by you.

the cyber line is only supposed to trigger on `"flagrant cases"` (`"clearly intended for a harmful offensive purpose and that could cause substantial damage"`). normal ambiguous stuff is supposed to use holistic judgment and avoid overrefusal. users still hit classifiers on `kill`, `payload`, or `nginx`, and the [`consumer terms`](../../thoughts/LEGAL.md) turn your training opt-out back off the second a chat gets `"flagged for safety review"`.

cc0 on a 16,000-word essay doesn't let anyone look under the hood. (system prompt notes are in [`../../thoughts/HUMANITY.md`](../../thoughts/HUMANITY.md). billing math is in [`PRICING.md`](PRICING.md).)
