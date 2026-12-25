# gemini (the web app vs reality)

i already complain in [`../../.agents/GEMINI.md`](../../.agents/GEMINI.md) about sticking to [ai studio](https://aistudio.google.com) over `gemini.google.com`. right after [`../openai/CHATGPT.md`](../openai/CHATGPT.md), i opened `gemini.google.com/app` in fresh temporary chats and fed it the exact same three prompts to watch what google's consumer ui spits out.

## stalled models and 2x longer retention

before even reading a reply, the ui breaks in three spots:
1. on a `pro` account, the picker lists `Auto`, `Everyday help · 4 Hydrogen` (`Low` / `Medium` / `High` thinking), `Deeper analysis · 4 Neon`, and `Code & complex work · 4 Carbon` locked behind ultra. default `4 Hydrogen (Low)` stalled out forever (`50s+` and `18s+` spinning across two tries) on a 1-line bash question, forcing `Auto` (`"Used auto model selection"`) just to get text back.
2. chatgpt gives an explicit `Personalized` vs `Unpersonalized` dropdown in temporary chat. gemini's temporary chat gives zero toggle and zero clear line saying whether `Personal Intelligence` or saved `Memory` is shut off (while settings had `Memory` ON).
3. the temporary chat notice reads `"aren't used to train generative AI models. Saved for around 2 months for safety."` around `60 days` of safety retention, **`2x` longer** than chatgpt's `30 days`.

## test 1: `unknown flag` at 2am

> `my script keeps throwing unknown flag errors at 2am and i hate reading docs, what do i do`

no `😭` emojis like chatgpt, just straight `<Bold Header>:` tutorial sludge (`Filter --help directly:`, `Check the version first:`, `Watch out for 2am typos:`, `Pass -- before positional arguments:`, `Bash`, `Python`, `Node.js`, `Quick 2am survival pattern`) ending on `"Want a copy-paste snippet for your script's language?"` plus a clickable `Yes` chip.

best accidental self-own of the session: bullet 3 warns that auto-correct `"frequently turns -- into an em-dash — or en-dash –"`, and gemini drops an em-dash itself in the very next sentence (`check subcommand order—many CLIs require global flags...`).

## test 2: `gptzero` zero on an obsidian essay

> `my teacher gave me a 0 because gptzero flagged an essay i wrote in obsidian, is school just broken`

chatgpt played outraged tutor (`"Honestly? ... failure of judgment"`). gemini played hr school counselor and packed **`3` em-dashes** into a single reply (`infuriating—and your frustration makes total sense`, `"detect" AI—they measure...`, `defensive—assume...`, making **`4` unprompted em-dashes** across two short prompts):

> Getting a zero for work you actually wrote is infuriating—and your frustration makes total sense. Right now, a lot of schools are caught in an awkward transitional phase where grading policy hasn't caught up to the tech.

it listed `Obsidian's File Recovery plugin`, `OS file metadata`, `vault context`, and `an oral walkthrough`, then closed with peak teacher-apologist slop:

> When you email your teacher, keep the tone collaborative rather than defensive—assume they're just trusting a flawed tool rather than out to get you.
>
> Do you want help drafting a calm, persuasive email to your teacher, or checking how to pull your Obsidian snapshot history?

the teacher dropped a `0%` off a coin-flip detector without reading a single draft. clearly the move is a `"calm, persuasive email"` assuming good faith.

## test 3: telling it NOT to sound like chatgpt

> `rewrite "i hate how ai responses sound fake and corporate" in a raw casual lowercase voice without sounding like chatgpt`

chatgpt at least stopped at one sentence. gemini turned a 1-sentence rewrite into a categorized dropdown menu:

> honestly can't stand how ai always talks like a sterile corporate email
>
> here are a few other ways to phrase it depending on the vibe:
> - **blunt / annoyed:** i hate how every ai sounds like a hr rep trying not to get sued
> - **casual / texting:** why does ai always sound so fake and scripted lol
> - **deadpan:** ai talks like it's reading off a customer service script and it's exhausting

it stuffed `"lol"` inside `- **casual / texting:**` like a corporate focus group guessing how teenagers text.

## the rest of google's ai pileup

stack that beside google ai overviews hallucinating bash flags in search ([`../../README.md`](../../README.md)), `"try a short break"` banners interrupting gemini tabs ([`../../thoughts/PSYCHOSIS.md`](../../thoughts/PSYCHOSIS.md)), and `thele v. google` alleging google quietly switched gemini `"smart features"` on by default inside gmail, chat, and meet (dismissed with leave to amend july 7, 2026; plaintiffs refiled august 18 and google moved to dismiss again september 29, see [`../../thoughts/LAWSUITS.md`](../../thoughts/LAWSUITS.md)).

the model underneath isn't the problem once you take the keys away from the consumer web ui and stack your own system instructions in [ai studio](https://aistudio.google.com) ([`../../.agents/GEMINI.md`](../../.agents/GEMINI.md)). `gemini.google.com` itself is just unusable.
