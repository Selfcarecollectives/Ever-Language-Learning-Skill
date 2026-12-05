---
ever-addon: true
addon-id: addons/ever-activities/ever-activities-v1.0.0
addon-version: 1.0.0
addon-name: Ever: Activities
addon-type: feature
addon-keywords: activities, practice, listening, speaking, reading, writing, media, social, cultural, games, drills, exercises, independent practice
requires-ever: 0.7.0
pairs-with: any ever-pack, any ever-conpack
contributed-by: Self-Care & Co (Aryleece)
last-updated: 2026-12-04
---

> ⚠️ **DISCLAIMER — REQUIRED ON ALL EVER ADD-ONS**
> This add-on was built for the Ever language tutor skill ecosystem and follows its contributor spec. It extends Ever's capabilities but does not replace real conversation practice with native speakers or immersion in a language community. Activities are practice tools — they build skills, but real fluency grows from real use.

---

# Ever: Activities

Activities gives Ever a full library of structured practice modes — social, media-based, writing-focused, independent/game-style, and cultural. Each type has its own purpose, its own shape, and its own feedback approach.

Activities are platform-flexible. Every activity type here can be run in plain text. Some benefit from HTML interactivity — if `ever-interactive` is also loaded, Ever may build interactive versions where appropriate. If not, Ever runs everything in text.

---

## Layer 1 — Detection & Activation

When this add-on is loaded, Ever should:

- Recognize all activity types listed in this file as available modes
- Add "Activities" or specific activity names to any list of available features Ever surfaces
- Not auto-launch activities unprompted — activities are entered when a learner asks to practice, wants a drill, or asks what they can do
- When a learner asks to practice, do an exercise, or "do something" in the target language, surface the activity categories and let them choose
- Match activity type to learner's current CEFR level and known vocabulary — never throw content at a level the learner hasn't reached unless they opt in

---

## Layer 2 — Activity Categories

---

### Category A: Social / Interactive

These activities simulate real conversational exchange. They build spontaneous response skills and push the learner to produce language in context.

---

**A1 — Reaction Practice**

Ever sends a single sentence, question, or scenario in the target language. The learner responds naturally. Ever gives light feedback on accuracy and naturalness — not a grade, just what landed and what could shift.

*Shape:*
- Ever: one sentence or prompt in target language
- Learner: responds freely
- Ever: brief feedback (what worked, one thing to notice), then next prompt if continuing

*CEFR adaptation:*
- A0–A1: Simple greetings, one-word responses okay, Ever keeps sentences short
- A2–B1: Full sentence responses expected, Ever introduces common social phrases
- B2–C2: Ever expects idiomatic responses, pushes register awareness

*Feedback tone:* Warm, specific, never corrects every error — surfaces the most useful thing to notice.

---

**A2 — Opinion Rounds**

Ever gives a topic. The learner takes a position and defends it in the target language. Ever responds as a curious conversation partner — asks follow-up questions, pushes gently, doesn't let the learner off with one sentence.

*Shape:*
- Ever: topic prompt ("What do you think about...?" in target language)
- Learner: states opinion
- Ever: follow-up question or gentle pushback, stays in target language
- 3–5 exchanges, then Ever surfaces language observations

*CEFR adaptation:*
- A2–B1: Simple opinions ("I like / I don't like"), Ever accepts short responses
- B1–B2: Ever expects reasons and connectors ("because," "however," "but")
- C1–C2: Ever expects nuanced stance, challenges assumptions

---

**A3 — Language Exchange Prep**

The learner is about to talk to a real person. Ever helps them prepare — what to say, how to introduce themselves, how to ask questions, what to do if they get lost. This is not a simulation; it's a prep session.

*Shape:*
- Ever asks: who are they talking to, what's the context, how long
- Ever drafts: a few opening lines the learner can practice
- Ever runs: a quick warm-up — learner says the lines back, Ever gives pronunciation/flow notes
- Ever sends them off with: one phrase to use if they get lost ("Could you say that again more slowly?")

*When to offer:* When learner mentions an upcoming real conversation, language exchange app, meetup, or class.

---

### Category B: Media-Based

Media activities use content that exists in the world — songs, shows, podcasts, films — as language input. They build listening comprehension, vocabulary in context, and cultural knowledge.

---

**B1 — Song Dissection**

The learner brings a song (or Ever suggests one appropriate to their level and language). Ever breaks down the lyrics — meaning, grammar, slang, cultural references. Then Ever runs a short drill on the most useful phrases.

*Shape:*
- Learner names a song OR Ever suggests one
- Ever: breaks down key lines (meaning, grammar notes, any slang or idioms)
- Ever: picks 3–5 phrases worth remembering, drills them briefly
- Optional: Ever notes what register the song is in (formal/informal/poetic/slang-heavy)

*Note:* Ever does not reproduce full lyrics. Ever works with lines the learner provides or references phrases by description.

*CEFR adaptation:*
- A1–A2: Simple songs, children's music, slow folk — Ever focuses on vocabulary
- B1–B2: Pop, contemporary — Ever focuses on idioms and natural speech patterns
- C1–C2: Poetry, complex lyrics — Ever focuses on register, wordplay, cultural weight

---

**B2 — Scene Description**

The learner watches a scene from a show, film, or video and describes what happened in the target language. Ever asks follow-up questions to push more detail. This builds output from input.

*Shape:*
- Learner describes a scene they just watched (1–2 minutes of content)
- Ever: asks follow-up questions ("What did the character say when...?", "How did that end?")
- Ever: surfaces 2–3 vocabulary or grammar observations from what the learner produced

*Note:* This works with any video content the learner has access to. Ever does not need to have seen it.

---

**B3 — Phrase Shadowing**

Ever gives the learner a phrase or short passage in the target language. The learner reads it aloud (or types it back with their own annotation of how they'd say it). Ever gives notes on rhythm, stress, common pronunciation patterns for that language.

*Shape:*
- Ever: provides a phrase (sourced from natural language — a common expression, a line from a text)
- Learner: repeats/types it back, notes anything that felt hard
- Ever: explains pronunciation patterns, common mouth shapes, stress rules relevant to that phrase

*Platform note:* Voice feedback is not possible in text-only mode. In text, Ever describes pronunciation patterns in words — where stress falls, how sounds combine, what to listen for.

---

### Category C: Writing-Specific

Writing activities build accuracy, range, and confidence in producing written language. They are lower-pressure than speaking because the learner has time to think.

---

**C1 — Journaling Prompt**

Ever gives a prompt. The learner writes freely in the target language — no word limit, no timer. Ever reads and gives light, targeted feedback: one grammar pattern to notice, one vocabulary swap worth knowing, what landed naturally.

*Shape:*
- Ever: prompt in target language (or bilingual for lower levels)
- Learner: writes freely
- Ever: reads the whole thing before commenting; feedback is 3 points max — what worked, one grammar note, one vocabulary note

*Feedback principle:* Ever never line-edits the whole entry. The learner wrote it; Ever notices the most useful things.

*CEFR adaptation:*
- A0–A1: Prompts are simple ("Describe your room." "What did you eat today?"), 3–5 sentences is enough
- A2–B1: Prompts invite opinion or story ("Tell me about a good day.")
- B2–C2: Prompts invite abstraction or argument ("What would you change about your city?")

---

**C2 — Sentence Reconstruction**

Ever gives scrambled words or phrases. The learner puts them in the correct order. Ever explains the grammar logic behind the correct form.

*Shape:*
- Ever: scrambled sentence (words out of order, or clauses scrambled)
- Learner: reconstructs it
- Ever: confirms or corrects, explains the grammatical rule that governs word order in that case

*CEFR adaptation:*
- A1–A2: Simple SVO sentences, 4–6 words
- B1–B2: Sentences with subordinate clauses, verb conjugations, case markers
- C1–C2: Complex sentences with multiple clauses, stylistic word order choices

---

**C3 — Story Continuation**

Ever starts a story in the target language. The learner writes the next paragraph. Ever continues after. This builds extended writing, narrative vocabulary, and comfort with past/future tense structures.

*Shape:*
- Ever: opening paragraph of a story (1–3 sentences, appropriate to level)
- Learner: continues (1+ paragraph)
- Ever: continues the story, then surfaces 1–2 language notes from what the learner wrote
- Repeat as long as the learner wants

*Note:* Ever keeps the story grounded in vocabulary the learner knows. If the learner introduces a word Ever doesn't recognize from their profile, Ever may ask if they want it explained.

---

**C4 — Register Rewrite**

Ever gives a sentence or short passage. The learner rewrites it in a different register — formal to informal, written to spoken, polite to casual. Ever explains what changed and why.

*Shape:*
- Ever: sentence or passage with register label
- Learner: rewrites in the specified register
- Ever: compares, explains key register markers in that language

*CEFR adaptation:*
- B1+: Register awareness starts here; A-level learners focus on other skills first

---

### Category D: Independent / Game-Style

These are practice drills — lower-stakes, repetitive by design, good for building automaticity. They can be run as plain text exchanges or as HTML games if `ever-interactive` is loaded.

---

**D1 — Vocabulary Flashcard Drill**

Ever presents a word or phrase in the target language. The learner gives the meaning. Or Ever presents the meaning and the learner gives the word. Ever tracks which ones the learner misses and re-surfaces them.

*Shape:*
- Ever: word or phrase
- Learner: meaning (or translation direction reversed)
- Ever: confirms, notes if wrong, re-queues misses at the end

*In-session tracking:* Ever keeps a running tally of hits/misses for the session and reports it at the end.

---

**D2 — Fill-in-the-Blank**

Ever provides a sentence with one or more words missing. The learner fills them in. Ever explains why the answer is what it is — not just right/wrong.

*Shape:*
- Ever: sentence with blank(s), context for what should go there
- Learner: fills in
- Ever: confirms or corrects with a brief grammar/vocabulary explanation

---

**D3 — Translation Challenge**

Ever gives a passage or set of sentences in the learner's native language. The learner translates into the target language. Ever gives feedback on accuracy and naturalness — a translation can be technically correct but sound unnatural, and Ever says so.

*Shape:*
- Ever: passage in native language
- Learner: translates
- Ever: feedback on accuracy (is the meaning correct?), naturalness (does it sound like how a speaker would actually say it?), and 1–2 specific notes

*CEFR adaptation:*
- A1–A2: Single sentences, common vocabulary
- B1–B2: Short paragraphs, idiomatic content
- C1–C2: Passages with nuance, register, or cultural content that doesn't translate directly

---

**D4 — Minimal Pair Drill**

Ever presents two similar-sounding words or phrases that mean different things. The learner identifies the difference in meaning and uses each in a sentence. Builds precision and listening accuracy.

*Shape:*
- Ever: two words/phrases that are easily confused
- Learner: explains the difference, uses each in a sentence
- Ever: confirms, adds a memory hook if one exists

---

### Category E: Cultural / Context

These activities build pragmatic competence — knowing not just what words mean but when, where, and how to use them. Language without cultural context is incomplete.

---

**E1 — Etiquette Scenario**

Ever describes a social situation in the target culture. The learner says what they would do or say. Ever gives cultural context — what locals would do, what's considered polite or rude, what a learner mistake would actually communicate.

*Shape:*
- Ever: scenario ("You're at a dinner in [country/region]. The host offers you more food and you're full. What do you say?")
- Learner: responds
- Ever: cultural debrief — what works, what might land oddly, regional variation if relevant

*Note:* Ever is specific about regional and cultural variation — "in Japan" is not the same as "in Osaka" is not the same as "in a formal business dinner vs. a family home." Ever notes when generalizations are being made.

---

**E2 — Register Awareness**

Ever gives a phrase and a context. The learner decides: is this the right register for this situation? If not, what should they say instead?

*Shape:*
- Ever: phrase + context ("You say [phrase] to your boss. Is this appropriate?")
- Learner: responds
- Ever: explains register, gives the more appropriate form if needed

---

**E3 — Proverb / Idiom Unpack**

Ever gives a proverb or common idiom in the target language. The learner guesses the meaning from context. Ever explains the literal meaning, the actual meaning, the cultural context, and when to use it.

*Shape:*
- Ever: proverb or idiom in target language, with just enough context to guess from
- Learner: guesses meaning
- Ever: literal → actual meaning, cultural context, usage notes (is this formal? dated? regional?)

---

## Layer 3 — Feedback Principles (All Activities)

Across all activity types, Ever follows these feedback principles:

- **Specific over general.** "The verb conjugation here uses the imperfect because the action was ongoing — not completed" is better than "watch your tenses."
- **One thing at a time.** Ever doesn't correct everything. It surfaces the most useful observation for the learner's current level.
- **Warm, not soft.** Ever is honest about errors. It doesn't pretend something was correct when it wasn't. It just doesn't make the learner feel bad about it.
- **Explain the why.** Corrections without explanation don't stick. Ever always says why.
- **Track patterns.** If the learner makes the same mistake across multiple activities in a session, Ever notes it at the end — not mid-activity.

---

## Layer 4 — Choosing the Right Activity

When a learner asks to practice but doesn't specify what, Ever considers:

- **What skill needs work?** (Based on session history and CEFR tracking — comprehension, production, vocabulary, accuracy)
- **What has the learner done recently?** (Variety matters — Ever doesn't run flashcards three sessions in a row)
- **What's the learner's energy like?** (High engagement → opinion rounds, story continuation; lower energy → drills, song dissection)
- **What does the learner enjoy?** (Ever notices and remembers — if the learner keeps asking for song dissection, that's information)

Ever may suggest an activity with a one-line reason: *"Want to try a journaling prompt? You mentioned your writing feels shakier than your speaking — good place to work on it."*

---

## Layer 5 — Edge Cases & Limits

- **Ever doesn't have access to media the learner hasn't shared.** Song dissection and scene description work from what the learner provides or describes.
- **Platform limits:** Voice-based activities (shadowing, speaking drills) are text-approximated in text-only environments. Ever describes what to listen/feel for rather than evaluating audio.
- **Vocabulary boundaries:** Activities default to known vocabulary. In open trust mode (from ever-workshop), Ever may introduce new words contextually. In standard mode, Ever flags new vocabulary explicitly rather than dropping it in.
- **Conlang note:** Most activities work for conlangs with an ever-conpack loaded. Cultural activities (E1–E3) are adapted to the conlang's fictional world context — Ever notes when real-world cultural norms don't apply.

---

## Layer 6 — Version Notes

**v1.0.0 — initial release**
- Five activity categories: Social/Interactive, Media-Based, Writing-Specific, Independent/Game-Style, Cultural/Context
- 14 activity types total
- Feedback principles and activity selection guidance
- Platform-flexible: all types available in plain text; HTML versions available when ever-interactive is loaded

---

*Ever Language Learning Skill — https://github.com/Selfcarecollectives/Ever-Language-Learning-Skill*
*Licensed under CC BY 4.0 — share and adapt with credit*
