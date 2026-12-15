# the ai writing epidemic

everyone swears ai detectors are accurate right up until they flag articles from the 1990s as chatgpt.
meanwhile, feed an ai your own draft first so it locks onto your voice, tell it to skip the corporate polish so your teacher does not think you cheated (or hand you a `0%` in states like texas), and suddenly `gptzero` swears a human wrote every word.

## schools

the loudest echo chamber right now is schools.
everyone repeats that "ai has ruined students' thinking!!" because kids dump their homework straight into a chatbot.

<details>
<summary>the actual "ai rots your brain" studies people keep waving around (2025 and 2026 receipts)</summary>

- **mit media lab (june 2025, 54 people):** hooked writers up to eeg sensors and found the chatgpt group had weaker brain connectivity than search or brain-only writers. except it was a tiny preprint where only 18 people finished session 4, and the people who wrote on their own *first* and used chatgpt *second* (`brain-to-llm`) kept high brain activity and memory recall.
- **china secondary school study (june 2026, 26,811 students):** over 30 months, students using ai got 18% higher homework scores in 30% less time, then watched their closed-book exam scores drop 20% because they offloaded the practice work.
- **microsoft and cmu (2025, 319 workers):** 62% admitted doing less critical thinking on routine, low-stakes tasks when they trusted ai, while workers confident in their own skills questioned ai output 27% more.
- **gerlich (2025, 666 people) & rand (march 2026):** younger users offloaded the most, while students told rand they worry about critical thinking mostly because schools give zero clear rules on what is even allowed.

</details>

> "well, ashley!! that mit study literally proved chatgpt melts your brain!!"

did you read past the headline?
even in that 54 person preprint, people who thought through a draft first and touched chatgpt second kept normal brain activity.
and nobody ever asks *why* 26,811 kids or 62% of office workers are offloading routine tasks in the first place.
hand out recycled worksheets and dead five paragraph templates from 2012 (while half the teachers run ai rubric graders on their end), and students treat it like a factory chore and dump it in a prompt box.
worse, plenty of kids *do* spend weeks writing an essay themselves, turn it in, and get flagged by `turnitin` or `gptzero` anyway.

> "well, ashley!! cant you just turn on 'version history' in google docs and prove you worked on it?!"

sure, on paper that fixes everything. until you look at how people actually write:

1. **the offline markdown writer:** you wrote your whole draft in obsidian, neovim, or a plain `.md` file and pasted it into google docs at the end, so your revision history looks like one giant chatgpt dump.
2. **the honest brainstormer:** you used ai for an outline, rewrote every paragraph in your own voice, and pasted chunks over. congratulations, you still tripped a keystroke extension and now you are fucked under a blanket "no ai" rule.
3. **the autistic, esl, or grammar-checker writer:** structured phrasing, dictation tools, screen readers, or cleaning up weak english with grammar tools lowers perplexity, so probability models assume a robot typed it (same reason real human translators get auto-banned in [`AI.md`](AI.md)).
4. **the 1990s / template false positive:** detectors routinely flag old essays, legal text, or teachers' own rigid prompt templates because stiff school rubric writing already sounds like an llm.
5. **the second-monitor retyper:** anyone who actually wants to cheat just leaves chatgpt open on another screen and types it out at 65 words a minute, sailing straight past `draftback` and `brisk` while offline writers take the hit.

>[!WARNING]
> so if you write offline, edit too cleanly, or brainstorm honestly, surveillance tools catch you. if you type robot words manually at human speed, you pass. great system guys!!

# learning needs friction!

ai models (and teachers) love repeating that:
> "learning needs friction, because worksheets build memory," or you make "synthesis." (even i do not know what that ai slop word means.) or "structured thinking."

sure, struggling through hard material helps you learn.
except what happens when the student has a learning disability, down syndrome, or autism?
or when the classroom is hostile, asking "why?" gets mocked, or you have the "new kid effect" where everybody clowns on you and follows you with social fallout for months?
when nobody in the building answers a question without laughing in your face, an autocomplete tab at 11pm is literally the only tutor around that stays patient.

> "well, ashley!! just record every keystroke with a browser extension so teachers know nobody cheated!!"

they already built extensions for that, and look at what you are actually doing: punishing students just because you want to police them at every second.
is it about protecting teacher ego? school funding? proving "yes, i actually taught you guys properly" (pure pr)?
i do not believe you.

### ~~"it's not about abandoning school, but changing the model"~~ (it's not x, it's y)

(yes, chatbots literally phrase every school reform slogan like `"it's not X, it's Y"` every single time.)
models pitch process-based grading, oral defenses, and whiteboard check-ins like teachers have infinite hours and get paid six figures.
meanwhile teachers are already underpaid and burned out dealing with kids who are checked out, and high schoolers get paid in "learning" and a `gpa`.

> "well, ashley!! if normal school sucks so much, why dont parents just homeschool or pick private programs where you learn at your own pace?!"

because in the real world, most parents fit into at least one of these:

1. working corporate cubicle jobs with zero time to teach during the day (not everyone, obviously.)
2. treating school as a mandatory "rite of passage" over "socialism" (which loops right back to [`schools`](#schools))
3. needing ap classes, dual credit, sports, college counselor letters, or free daytime supervision while parents are at work
4. immigrant parents locking you in because the opportunities in the "united states" are supposedly "unmatched"
5. generally not caring enough to change anything

>[!CAUTION]
> even in states like texas where homeschooling is legally treated like an unaccredited private school as long as it is bona fide, parents still freeze up over college fears or reject it outright.
> #4 and #5 also hit hard when parents pull the guilt trip about children in rural southwest africa wanting school while _YOU_ "waste" it. guilt tripping your own child and threatening to send them back to the country you sacrificed to leave just because they hate a broken environment is fucking pathetic.

### then you are just fucked in general? because "you cannot tell what is ai, and what is not."

well, pretty much yeah..
everyone yelling "look for em dashes and the word 'myriad'" is still living in 2022 or 2023.
give a modern model three paragraphs of your own writing and it drops right below detector thresholds anyway (see [`HUMANITY.md`](HUMANITY.md)).

## so then what do i do, then?

you do nothing.
running text through an ai detector just runs another probabilistic guess over your words, and even `gptzero` admits it is a probability scale.
yet schools wave a random confidence percentage around like courtroom proof while ai companies disclaim output accuracy in paragraph ten of their terms (see [`LEGAL.md`](LEGAL.md)).
you should ____not trust____ ai detectors, period.

- [x] admit detectors throw false positives on offline, esl, and neurodivergent writers.
- [x] admit ai text written in your voice sails straight past them anyway.
- [ ] stop treating a probability bar like criminal evidence.

>[!NOTE]
> i wrote the core of this with my own hands, no corporate polish. (and yes, models try to inject swearing into every sentence when you tell them not to sound sanitized, which makes it look comical. informal naming stays too, deal with it.)

# note

using markdown does _not_ mean someone used ai.
plenty of people just like markdown because it is fast, clean, and takes two days to learn before regular word processors feel bloated.
and ironically, clean formatting, grammar tools, and consistent punctuation lower perplexity, so probability models flag organized humans for the exact same reason open source repos auto-ban real translators in [`AI.md`](AI.md).

# i've been thinking..

if ai is doing all the grunt work and students are getting "dumb," has the schooling model failed?
yes. it was built to mass produce obedient soldiers first and factory workers second.
so if school mostly grades whether you turned in five compliant paragraphs on a prompt nobody cares about, students using autocomplete to pass a compliance check are just speedrunning the exact factory you built.

>[!TIP]
> look up the prussian education model if you ever wondered why classrooms run on bells, rows, and obedience worksheets.

# ai detector example

<p align="center">
  <img width="769" height="1150" alt="gptzero screenshot" src="https://github.com/user-attachments/assets/5aa76c6e-4a94-4c36-b14f-15ecef0fdb16"/>
  <br />
  <sub> this "correctly" identifies that it is a human (and when a rewrite of <a href="HUMANITY.md">HUMANITY.md</a> in my voice ran through gptzero 5.0b, it scored 98% human), yet screenshots are trivial to fake and detectors still prove nothing. </sub>
</p>
