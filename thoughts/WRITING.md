# the ai writing epidemic (and why detectors suck)

`gptzero` and `zerogpt` flag the u.s. constitution and the bible at `90%` to `100%` ai. give a current model three paragraphs of your own draft first, tell it to drop corporate stiffness, and detectors score every word human.

(the research papers people spam without reading the methods moved to [`STUDIES.md`](STUDIES.md).)

## "turn on google docs version history"

that argument assumes everyone drafts inside google docs word by word.

offline writers draft in obsidian, neovim, or plain `.md` files and paste into google docs at the end, leaving one paste event that looks identical to chatgpt output. anyone who brainstorms an outline with ai, rewrites every paragraph, and pastes chunks over trips keystroke extensions and eats a zero under blanket `0%` rules.

detectors score perplexity (how predictable phrasing looks), so simpler syntax, screen readers, dictation, and grammar checkers tank the score. a stanford study (liang et al., *patterns*, 2023) ran seven commercial detectors on `91` human-authored toefl essays and hit a **`61.22%` false-positive rate**, matching the witch hunt hitting human translators on github ([`NO_AI.md`](NO_AI.md)). detectors also flag old legal text, the u.s. constitution, and teachers' own rubric templates. anybody determined to cheat leaves chatgpt on a second monitor and retypes at `65` wpm, passing straight through `draftback` and `brisk` while offline writers get zeroed.

>[!WARNING]
> even a hypothetical `99%` accurate detector (`1%` false-positive rate) running over `10,000` essays falsely accuses **`100` innocent students** every semester. ut austin and texas a&m (after the 2023 texas a&m-commerce mess where a prof accused an entire class using chatgpt itself) warn faculty not to treat detectors as standalone proof while individual profs keep enforcing chaotic `0%` vs `20%` rules.

## markdown does not mean ai

clean markdown headings and consistent punctuation lower perplexity. probability scanners punish organized formatting the same way `.NO_AI` repos ban real human translators ([`NO_AI.md`](NO_AI.md)).

## after the detector fails

`62%` of students report using ai on homework ([`STUDIES.md`](STUDIES.md)). running a coin-flip probability bar that `gptzero` itself admits proves nothing does zero to stop that, while ai labs disclaim output accuracy in their own terms ([`LEGAL.md`](LEGAL.md)).

if you write offline under a `0%` syllabus, keep local git commit history, timestamped draft folders, or offer a two-minute oral walkthrough of your sources so you have receipts outside google docs. people still repeating `"look for em dashes and the word myriad"` are stuck in 2022.

(the school rant lives in [`SCHOOLS.md`](SCHOOLS.md).)

>[!NOTE]
> i wrote the core of this with my own hands, no corporate polish. (and yes, models try to inject swearing into every sentence when you tell them not to sound sanitized, which makes it look comical. informal naming stays too, deal with it.)

## ai detector example

<p align="center">
  <img width="769" height="1150" alt="gptzero screenshot" src="https://github.com/user-attachments/assets/e31318b0-1167-4f88-b127-797aed072f3a"/>
  <br />
  <sub> this "correctly" identifies that it is a human (and when a rewrite of <a href="HUMANITY.md">HUMANITY.md</a> in my voice ran through gptzero 5.0b, it scored 98% human), yet screenshots are trivial to fake and detectors still prove nothing. </sub>
</p>
