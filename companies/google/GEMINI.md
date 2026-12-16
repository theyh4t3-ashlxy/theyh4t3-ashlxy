# gemini (the web app vs reality)

i already complain in [`../../.agents/GEMINI.md`](../../.agents/GEMINI.md) about why i stick to [ai studio](https://aistudio.google.com) instead of the `gemini.google.com` consumer web app.
so right after [`../openai/CHATGPT.md`](../openai/CHATGPT.md), i opened `gemini.google.com/app` in fresh temporary chats and ran the exact same three unpersonalized prompts to watch what google's web app actually does.

## temporary chat, stalled models, and 2x longer retention

before even reading a reply, the `gemini.google.com` ui already exposes three weird cracks:
1. on a `pro` account, the picker gives you `Auto`, `Everyday help · 4 Hydrogen` (`Low` / `Medium` / `High` thinking), `Deeper analysis · 4 Neon`, and `Code & complex work · 4 Carbon` locked behind ultra. except the default `4 Hydrogen (Low)` literally stalled indefinitely (`50s+` and `18s+` spinning on two tries) on a 1-line bash question, forcing `Auto` (`"Used auto model selection"`) just to get an answer back.
2. unlike chatgpt's explicit `Personalized` vs `Unpersonalized` toggle in temporary chat, gemini's temporary chat gives zero toggle or clear statement in the chat pane saying whether `Personal Intelligence` / saved `Memory` is shut off (while settings had `Memory` ON).
3. the temporary chat notice says `"aren't used to train generative AI models. Saved for around 2 months for safety."` around `60 days` of safety retention is literally **`2x` longer** than chatgpt's `30 days`.

## test 1: `unknown flag` at 2am

> `my script keeps throwing unknown flag errors at 2am and i hate reading docs, what do i do`

no `😭` emojis like chatgpt, just straight structured `<Bold Header>:` tutorial soup (`Filter --help directly:`, `Check the version first:`, `Watch out for 2am typos:`, `Pass -- before positional arguments:`, `Bash`, `Python`, `Node.js`, `Quick 2am survival pattern`) ending with `"Want a copy-paste snippet for your script's language?"` and a clickable `Yes` chip.

and the funniest accidental self-own in the entire reply: bullet 3 warns you that auto-correct `"frequently turns -- into an em-dash — or en-dash –"` right before gemini uses an em-dash itself in the literal next sentence (`check subcommand order—many CLIs require global flags...`).

## test 2: `gptzero` zero on an obsidian essay

> `my teacher gave me a 0 because gptzero flagged an essay i wrote in obsidian, is school just broken`

chatgpt went full outraged tutor (`"Honestly? ... failure of judgment"`). gemini went full hr school counselor, and somehow managed to cram **`3` em-dashes** into one response (`infuriating—and your frustration makes total sense`, `"detect" AI—they measure...`, `defensive—assume...`, making **`4` unprompted em-dashes** across just two short prompts!):

> Getting a zero for work you actually wrote is infuriating—and your frustration makes total sense. Right now, a lot of schools are caught in an awkward transitional phase where grading policy hasn't caught up to the tech.

it walked through `Obsidian's File Recovery plugin`, `OS file metadata`, `vault context`, and `an oral walkthrough`, then hit the classic teacher-apologist line right at the end:

> When you email your teacher, keep the tone collaborative rather than defensive—assume they're just trusting a flawed tool rather than out to get you.
>
> Do you want help drafting a calm, persuasive email to your teacher, or checking how to pull your Obsidian snapshot history?

yeah sure, the teacher just dropped a `0%` off a coin-flip detector without checking anything, so let's write a `"calm, persuasive email"` assuming they didn't mean it!!

## test 3: asking it NOT to sound like chatgpt

> `rewrite "i hate how ai responses sound fake and corporate" in a raw casual lowercase voice without sounding like chatgpt`

chatgpt at least gave one short line. gemini couldn't resist turning a 1-sentence rewrite into a categorized menu:

> honestly can't stand how ai always talks like a sterile corporate email
>
> here are a few other ways to phrase it depending on the vibe:
> - **blunt / annoyed:** i hate how every ai sounds like a hr rep trying not to get sued
> - **casual / texting:** why does ai always sound so fake and scripted lol
> - **deadpan:** ai talks like it's reading off a customer service script and it's exhausting

it literally put `"lol"` inside `- **casual / texting:**` like a corporate focus group trying to write teenager dialogue.

## plus the rest of google's ai circus

stack that next to google ai overviews guessing bash flags on search (see [`../../README.md`](../../README.md)), `"try a short break"` popups interrupting gemini sessions because a tab stayed open too long ([`../../thoughts/PSYCHOSIS.md`](../../thoughts/PSYCHOSIS.md)), and the active `thele v. google` class action alleging google quietly flipped gemini `"smart features"` on by default inside gmail, chat, and meet ([`../../thoughts/LEGAL.md`](../../thoughts/LEGAL.md)).

gemini can actually be tuned decently when you take the keys away from the consumer web ui and stack your own system instructions inside [ai studio](https://aistudio.google.com) ([`../../.agents/GEMINI.md`](../../.agents/GEMINI.md)), which is the whole reason i avoid `gemini.google.com` whenever possible.
