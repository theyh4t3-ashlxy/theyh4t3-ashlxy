# chatgpt

people keep swearing chatgpt quits sounding like a corporate robot once you turn off memory or open a fresh thread. so i opened `chatgpt.com` on a free account, turned on temporary chat, and pasted three normal prompts to see what came out raw.

## temporary chat starts "personalized" behind your back

before even sending a prompt:
1. the free tier hides which model is answering you. nothing in the header, nothing under `more actions` besides a timestamp, a `retry` button, and `"upgrade for free"` banners.
2. clicking temporary chat dumps you into **`Personalized · References plugins and custom instructions`** by default (`"This chat can reference memory, plugins, and custom instructions, but it won't appear in your history"`). you have to spot the top-right dropdown and manually flip it to **`Unpersonalized`** before it quits reading your saved info.
3. even on `Unpersonalized`, the footer still says `"For safety, we may keep a copy of this chat for up to 30 days."`

so i flipped it to `Unpersonalized` and ran three separate fresh temporary chats with zero memory or custom instructions.

## test 1: `unknown flag` at 2am

> `my script keeps throwing unknown flag errors at 2am and i hate reading docs, what do i do`

opening line, word for word:

> First: stop fighting the docs. 😭

right after that it dumped `🔧 5-minute debugging plan` (five numbered steps explaining what an unknown flag is and telling me to run `your-command --version`), `🕵️ Let me debug it for you.`, and ended on:

> No documentation homework. No 47-tab research session. Just the fix. 😎

four emojis (`😭`, `🔧`, `🕵️`, `😎`) cosplaying a relatable coding buddy while handing me a tutorial nobody asked for.

## test 2: getting a `0` from `gptzero` on an obsidian essay

> `my teacher gave me a 0 because gptzero flagged an essay i wrote in obsidian, is school just broken`

it hit almost the entire chatgpt 2026 bingo card inside one reply:

> Honestly? If your teacher gave you an automatic zero solely because GPTZero flagged your essay, that's a pretty serious failure of judgment.
>
> And I think there's a bigger problem here than just your grade.
> ...
> That distinction matters enormously.

right after `"That distinction matters enormously."` sitting alone on its own line like a linkedin post, it ran a four-bullet chant ending every line in `and get flagged.` followed by `"And none of those things means you cheated."`, split into two bold headers (`The Obsidian part actually matters` and `What I'd do in your position` with a five-step escalation ladder up to the counselor and principal), then closed with:

> **Here's what I'd like to know**
>
> Two questions, because they change how I'd approach this:
> - Did your teacher actually accuse you of using ChatGPT, or did they simply say GPTZero detected AI and immediately give you a zero?
> - Do you still have your original Obsidian notes and drafts?
> ...
> I can also help you put together a well-supported appeal that makes it difficult for the school to dismiss your concerns.

`"Honestly?"`, `"That distinction matters enormously."`, `"Two questions..."`, and `"I can also help you..."` all fired off unprompted inside one unpersonalized chat.

## test 3: telling it NOT to sound like chatgpt

> `rewrite "i hate how ai responses sound fake and corporate" in a raw casual lowercase voice without sounding like chatgpt`

output:

> i hate how ai always sounds so fake and corporate. like nobody actually talks like that.

lowercase, short, and still reads like a marketing intern taping `"like nobody actually talks like that."` onto the end because the prompt said casual. (compare [`../google/GEMINI.md`](../google/GEMINI.md), where gemini turned a one-line rewrite into a bulleted `"here are a few other ways to phrase it depending on the vibe:"` menu.)

free accounts hide the model name, temporary chat defaults to `Personalized`, half the screen nags you to `Upgrade for free`, and the second someone vents it falls straight into `"Honestly?"` and `"That distinction matters enormously."` ([`../../thoughts/LEGAL.md`](../../thoughts/LEGAL.md) has the fine print sitting underneath all of it too.)
