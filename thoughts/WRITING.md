# the ai writing epidemic (and why detectors suck)

everyone swears ai detectors are reliable right up until `gptzero` or `zerogpt` flags parts of the u.s. constitution or the bible at `90%` to `100%` ai.
meanwhile, feed a current model three paragraphs of your own draft first so it locks onto your voice, tell it to drop the corporate stiffness so a professor enforcing a strict `0%` rule doesn't fail you, and suddenly detectors swear a human typed every word.

## the "ai rots your brain" studies

the loudest echo chamber right now is schools screaming that ai ruined students' brains because kids dump homework into a prompt box.

> "but ashley!! that mit study and the `26,811`-student paper actually showed kids who lean on llms tank memory recall and closed-book exams!!"

the strongest version of their point *is* backed by real data, except nobody reads past the headline on the methods. the mit media lab preprint (*"your brain on chatgpt"*, kosmyna et al., 2025) hooked `54` writers up to 32-electrode eeg caps across three timed sat-style essay sessions, and only `18` (`33.3%`) finished the fourth crossover session. yes, the llm-only group showed weaker neural connectivity and ~`83%` struggled to quote their own essays right after, EXCEPT the group that wrote on their own *first* and used chatgpt *second* kept strong brain activity and memory recall (and the authors themselves noted the `n=18` crossover sample was small).

look at the other numbers people keep waving around without reading the methods too:
- **the `26,811`-student homework paper (*"the generative ai learning penalty"*, stockholm university & university of hong kong cepr working paper, `30` months):** kids using ai got `+18%` higher homework scores in `30%` less time, then watched monthly closed-book exam scores drop `-20%` (with college entrance scores down `18%` to `24%`) because roughly `80%` of the drop came from outsourcing effort, while students who used ai as a supplement without cutting study time avoided the penalty.
- **the `319` knowledge-worker survey (microsoft research & cmu, lee et al., acm chi 2025, `936` tasks):** higher trust in ai correlated with *less* critical thinking, while higher confidence in your *own* skills correlated with *more* critical checking (`~27%` more likely to evaluate outputs, though the data is self-reported).
- **the national youth homework survey (rand corporation american youth panel, may to dec 2025):** `62%` of middle/high/college students reported using ai for homework (up from `48%`), and `67%` agreed relying on ai hurts critical thinking (up from `54%`). students already know it's a crutch, they just treat repetitive five-paragraph worksheets like factory busywork (especially when teachers use ai rubric graders on their end).

worse, students who actually spend weeks writing essays themselves still get flagged by `turnitin` or `gptzero` anyway.

## "just turn on google docs version history!!"

> "wait ashley!! only people cheating write offline and paste text into google docs, normal students just type in docs so revision history proves it!!"

that's the lazy strawman every time someone brings up false positives. on paper, checking revision history sounds simple, right up until you look at how normal people actually write:

1. **offline markdown writers:** you draft the whole thing in obsidian, neovim, or a plain `.md` file and paste it into google docs at the end, so your revision history looks like one giant chatgpt paste.
2. **honest brainstormers:** you used ai for an outline, rewrote every paragraph yourself, and pasted chunks over. congrats, you tripped a keystroke extension and failed under a blanket "no ai" rule anyway.
3. **esl, autistic, or grammar-tool writers:** detectors measure perplexity (how predictable your wording is), so simpler syntax, screen readers, dictation, or grammar checkers tank perplexity. a stanford study (liang et al., *patterns*, 2023) tested seven commercial detectors on `91` human-authored toefl essays and found a **`61.22%` false-positive rate** (exact same witch hunt hitting human translators on github in [`AI.md`](AI.md)).
4. **old text / rigid templates:** detectors routinely flag the u.s. constitution, legal text, or teachers' own stiff rubric templates because formal predictable prose already looks like an llm.
5. **second-monitor retypers:** anybody actually trying to cheat just leaves chatgpt open on a second monitor and types it out at `65` words a minute, walking straight past `draftback` and `brisk` while offline writers take the hit.

>[!WARNING]
> do the false-positive math too: even if a detector were somehow `99%` accurate (`1%` false-positive rate), running it across `10,000` essays falsely accuses **`100` completely innocent students** every semester. that's why schools like ut austin and texas a&m (especially after the 2023 texas a&m-commerce fiasco where an instructor accused an entire class using chatgpt itself) warn faculty not to treat detectors as standalone proof, even while individual profs still set chaotic `0%` vs `20%` rules.

## and using markdown does not mean ai

plenty of people just like markdown because it is fast, clean, and takes two days to learn before word processors feel bloated. ironically, clean headings and consistent punctuation lower perplexity, so probability scanners punish organized humans for the exact same reason `.NO_AI` repos ban real human translators ([`AI.md`](AI.md)).

## so what do you do about detectors?

> "but ashley!! `62%` of students admit using ai on homework, so if detectors are banned what else are teachers supposed to check?!"

that's the genuine dilemma for teachers, and grading essay-heavy classes with `62%` ai usage really is a mess.

> "so you just want kids to cheat with zero checks??"

and that's the strawman response whenever anyone points out a `61.22%` false-positive rate. refusing to use a broken coin-flip tool isn't defending plagiarism.

whatever the solution is, it isn't a probability bar that even `gptzero` admits isn't proof while ai companies disclaim output accuracy in their own terms ([`LEGAL.md`](LEGAL.md)).
if you actually write in markdown or offline editors under a strict `0%` syllabus, keep local git commit history, timestamped draft folders, or offer a two-minute oral walkthrough of your sources so you have receipts outside google docs. everyone still shouting `"look for em dashes and the word myriad"` is stuck in 2022 anyway; give a current model a couple samples of how you talk and it sails right under detector thresholds ([`HUMANITY.md`](HUMANITY.md)).

(if you came for the rant on why schools themselves are broken and why homeschooling hits a wall, i moved all that to [`SCHOOLS.md`](SCHOOLS.md).)

>[!NOTE]
> i wrote the core of this with my own hands, no corporate polish. (and yes, models try to inject swearing into every sentence when you tell them not to sound sanitized, which makes it look comical. informal naming stays too, deal with it.)

## ai detector example

<p align="center">
  <img width="769" height="1150" alt="gptzero screenshot" src="https://github.com/user-attachments/assets/e31318b0-1167-4f88-b127-797aed072f3a"/>
  <br />
  <sub> this "correctly" identifies that it is a human (and when a rewrite of <a href="HUMANITY.md">HUMANITY.md</a> in my voice ran through gptzero 5.0b, it scored 98% human), yet screenshots are trivial to fake and detectors still prove nothing. </sub>
</p>
