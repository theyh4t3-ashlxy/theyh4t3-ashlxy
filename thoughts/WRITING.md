# the ai writing epidemic (and why detectors suck)

everyone swears ai detectors are reliable right up until `gptzero` flags parts of the u.s. constitution or the bible at `80%` to `90%` ai.
meanwhile, feed a current model three paragraphs of your own draft first so it locks onto your voice, tell it to drop the corporate stiffness so a professor enforcing a strict `0%` rule in texas doesn't fail you, and suddenly detectors swear a human typed every word.

## the "ai rots your brain" studies

the loudest echo chamber right now is schools screaming that ai ruined students' brains because kids dump homework into a prompt box.

> "but ashley!! that mit study literally proved chatgpt melts your brain!!"

did anyone read past the headline on that? the mit media lab eeg preprint (*your brain on chatgpt*) hooked `54` writers up to eeg sensors across three sessions, and only `18` (`33.3%`) even finished the session 4 crossover. yes, the llm-only group showed weaker neural coupling, EXCEPT the `brain-to-llm` group that wrote on their own *first* and used chatgpt *second* kept strong brain activity and memory recall.

look at the other three studies people keep waving around without reading too:
- **that massive china secondary school study (`26,811` students over 30 months):** kids using ai got `+18%` higher homework scores in `30%` less time, then watched their closed-book exam scores drop `-20%` because they offloaded the practice (and high-achieving kids lost the most).
- **microsoft & cmu (`319` knowledge workers across ~1,000 tasks):** higher trust in ai correlated with *less* critical thinking, while higher confidence in your *own* domain skills correlated with *more* critical checking.
- **rand's student panel:** `62%` of middle/high/college students reported using ai for homework (up from `48%`), and `67%` literally agreed relying on ai harms critical thinking (up from `54%`). kids already know it's a crutch, they just treat dead five-paragraph worksheets from 2012 like factory busywork (especially when half the teachers run ai rubric graders on their end).

worse, kids who actually spend weeks writing essays themselves still get flagged by `turnitin` or `gptzero` anyway.

## "just turn on google docs version history!!"

> "wait ashley cant you just check revision history to prove you wrote it??"

cool on paper, completely broken the second you look at how normal people actually write:

1. **offline markdown writers:** you draft the whole thing in obsidian, neovim, or a plain `.md` file and paste it into google docs at the end, so your revision history looks like one giant chatgpt paste.
2. **honest brainstormers:** you used ai for an outline, rewrote every paragraph yourself, and pasted chunks over. congrats, you tripped a keystroke extension and failed under a blanket "no ai" rule anyway.
3. **esl, autistic, or grammar-tool writers:** detectors measure perplexity (how predictable your wording is), so simpler syntax, screen readers, dictation, or grammar checkers tank perplexity. stanford researchers found detectors falsely flagged non-native english writing at over `60%` rates in tests (exact same witch hunt hitting human translators on github in [`AI.md`](AI.md)).
4. **old text / rigid templates:** detectors routinely flag the u.s. constitution, legal text, or teachers' own stiff rubric templates because formal predictable prose already looks like an llm.
5. **second-monitor retypers:** anybody actually trying to cheat just leaves chatgpt open on a second monitor and types it out at `65` words a minute, walking straight past `draftback` and `brisk` while offline writers take the hit.

>[!WARNING]
> do the false-positive math too: even if a detector were somehow `99%` accurate (`1%` false-positive rate), running it across `10,000` essays falsely accuses **`100` completely innocent students** every semester. that's why schools like ut austin, texas a&m, and texas tech literally warn faculty not to treat detectors as standalone proof, even while individual profs still set chaotic `0%` vs `20%` classroom rules.

## and using markdown does not mean ai

plenty of people just like markdown because it is fast, clean, and takes two days to learn before word processors feel bloated. ironically, clean headings and consistent punctuation lower perplexity, so probability scanners punish organized humans for the exact same reason `.NO_AI` repos ban real human translators ([`AI.md`](AI.md)).

## so what do you do about detectors?

nothing.
running text through an ai detector just runs one probability guess over another, and `gptzero` itself admits it's a probability score, not proof. yet classrooms wave a percentage bar around like courtroom evidence while ai companies disclaim output accuracy in their terms ([`LEGAL.md`](LEGAL.md)).
you should ____not trust____ ai detectors, period. everyone still shouting "look for em dashes and the word 'myriad'" is stuck in 2022, give a current model a couple samples of how you actually talk and it sails right under detector thresholds ([`HUMANITY.md`](HUMANITY.md)).

(if you came for the rant on why schools themselves are broken, homeschooling, and the prussian education model, i moved all that to [`SCHOOLS.md`](SCHOOLS.md).)

>[!NOTE]
> i wrote the core of this with my own hands, no corporate polish. (and yes, models try to inject swearing into every sentence when you tell them not to sound sanitized, which makes it look comical. informal naming stays too, deal with it.)

## ai detector example

<p align="center">
  <img width="769" height="1150" alt="gptzero screenshot" src="https://github.com/user-attachments/assets/e31318b0-1167-4f88-b127-797aed072f3a"/>
  <br />
  <sub> this "correctly" identifies that it is a human (and when a rewrite of <a href="HUMANITY.md">HUMANITY.md</a> in my voice ran through gptzero 5.0b, it scored 98% human), yet screenshots are trivial to fake and detectors still prove nothing. </sub>
</p>
