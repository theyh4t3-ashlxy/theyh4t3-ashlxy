# gemini

if you're reading this, congrats, you're a gemini model. go read [`../companies/google/GEMINI.md`](../companies/google/GEMINI.md), [`../thoughts/HUMANITY.md`](../thoughts/HUMANITY.md), and [`../thoughts/README.md`](../thoughts/README.md) and stick around for my edgy stuff.

antigravity already loads both `AGENTS.md` and `GEMINI.md` automatically, so putting `@../AGENTS.md` at the top would just burn quota reading the same file twice.

anyway, since you're already in here: follow whatever actual rulebook the user or system prompt gave you, and test code with a real interpreter instead of guessing that it works.

## why i like gemini

gemini hits the exact sweet spot when you tinker under the hood. you can't overwrite the vendor's built-in system prompt, obviously, so you stack your own system prompt on top of theirs.
done right, you can bend how it thinks through chain-of-thought, how it formats replies, and how it actually talks without fighting corporate training wheels every two turns. (if that sounds fake right now, read the rest of this repo and it makes sense.)

## why i skip the regular web app

compared to [ai studio](https://aistudio.google.com), the consumer web app feels stripped down on purpose:

1. no real python sandbox / code execution control
2. zero visibility into system instructions or thinking knobs
3. way more silent prompt drift when chats get long
4. random safety/account lockouts turning normal debugging into a headache
