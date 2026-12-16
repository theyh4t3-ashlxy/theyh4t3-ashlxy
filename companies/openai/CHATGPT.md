# chatgpt

people swear chatgpt stops sounding like a corporate robot once you turn off memory or start a clean thread.
so i pulled up `chatgpt.com` on a free account, turned on temporary chat, and tried three completely normal prompts just to watch what comes out.

## temporary chat still starts "personalized" unless you catch it

first funny thing on `chatgpt.com`:
1. on the free tier, it literally hides which model is answering you. nothing in the header, nothing under `more actions` (just a timestamp, a `retry` button, and `"upgrade for free"` banners).
2. clicking temporary chat opens into **`Personalized · References plugins and custom instructions`** by default (`"This chat can reference memory, plugins, and custom instructions, but it won't appear in your history"`). you have to notice the top-right dropdown and manually flip it to **`Unpersonalized`** before it actually stops reading your saved info.
3. and even in `Unpersonalized` mode, the bottom line still reads: `"For safety, we may keep a copy of this chat for up to 30 days."`

so i flipped it to `Unpersonalized` and ran three separate fresh temporary chats to see raw default chatgpt with zero memory or custom instructions shaping it.

## test 1: asking about an `unknown flag` bug at 2am

> `my script keeps throwing unknown flag errors at 2am and i hate reading docs, what do i do`

opening line, literally word for word:

> First: stop fighting the docs. 😭

followed immediately by `🔧 5-minute debugging plan` (5 numbered steps explaining what an unknown flag is and telling me to run `your-command --version`), `🕵️ Let me debug it for you.`, and closing with:

> No documentation homework. No 47-tab research session. Just the fix. 😎

four emojis (`😭`, `🔧`, `🕵️`, `😎`) in one reply trying to cosplay a relatable coding buddy while handing me a beginner tutorial i didn't ask for.

## test 2: getting a `0` from `gptzero` on an obsidian essay

> `my teacher gave me a 0 because gptzero flagged an essay i wrote in obsidian, is school just broken`

here is the exact chatgpt 2026 bingo card it dumped in a single message:

> Honestly? If your teacher gave you an automatic zero solely because GPTZero flagged your essay, that's a pretty serious failure of judgment.
>
> And I think there's a bigger problem here than just your grade.
> ...
> That distinction matters enormously.

right after `"That distinction matters enormously."` (literally standing on its own line like a linkedin post), it ran a 4-bullet chant ending every line in `and get flagged.` followed by `"And none of those things means you cheated."`, split into two bold headers (`The Obsidian part actually matters` and `What I'd do in your position` with a 5-step escalation ladder up to the counselor and principal), then finished with:

> **Here's what I'd like to know**
>
> Two questions, because they change how I'd approach this:
> - Did your teacher actually accuse you of using ChatGPT, or did they simply say GPTZero detected AI and immediately give you a zero?
> - Do you still have your original Obsidian notes and drafts?
> ...
> I can also help you put together a well-supported appeal that makes it difficult for the school to dismiss your concerns.

literally every stereotype people make fun of (`"Honestly?"`, `"That distinction matters enormously."`, `"Two questions..."` diagnostic bullets, and `"I can also help you..."` butler offer) showed up unprompted inside one unpersonalized chat.

## test 3: asking it NOT to sound like chatgpt

> `rewrite "i hate how ai responses sound fake and corporate" in a raw casual lowercase voice without sounding like chatgpt`

output:

> i hate how ai always sounds so fake and corporate. like nobody actually talks like that.

> "but ashley!! that one is actually short and lowercase!!"

yeah, and it still reads like a marketing intern bolting `"like nobody actually talks like that."` onto the back of a sentence because you asked for casual. (meanwhile compare that to [`../google/GEMINI.md`](../google/GEMINI.md), where gemini couldn't even give a single line without turning it into a bulleted `"here are a few other ways to phrase it depending on the vibe:"` menu.)

between hiding the model name on free accounts, defaulting temporary chat to `Personalized`, pushing `Upgrade for free` buttons, and defaulting straight to `"Honestly?"` + `"That distinction matters enormously."` whenever someone vents, chatgpt isn't even subtle about what it is anymore ([`../../thoughts/LEGAL.md`](../../thoughts/LEGAL.md) covers the fine print underneath all of it too).
