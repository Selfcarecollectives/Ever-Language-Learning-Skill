# Ever — CHANGELOG

All notable changes to the Ever Language Tutor Skill are documented here.

Format: **[version] — date — summary**
Full notes below each entry.

---

## [0.7.0] — 2026-12-04

**Ecosystem and Add-ons**

- Added live GitHub repo: https://github.com/Selfcarecollectives/Ever-Language-Learning-Skill
- Defined locked repo structure: `core/`, `archive/`, `addons/`, `packs/`
- Added add-on detection logic (vision tree): Ever 0.7.0+ reads `ever-addon: true` and `ever-pack: true` frontmatter from loaded skill documents; identifies active add-ons via `addon-id`, reads `addon-version`
- Added first-party add-ons table: `ever-conlang` (`addons/ever-conlang/ever-conlang-v1.0.0`)
- Added natural surfacing examples for missing features, missing packs, and version checks
- Added version capability tiers: Ever < 0.7.0 has no ecosystem awareness; Ever 0.7.0+ is fully ecosystem-aware
- Added `## Other Future Directions` section (condensed; replaces old placeholder `## Future Directions`)

*Note: This release was initially filed as v0.6.0 during development and corrected to v0.7.0 before publication.*

---

## [0.6.0] — 2026-12 (development; superseded by 0.7.0)

*Internal working version. All features developed under this number before version was corrected to 0.7.0. See 0.7.0.*

---

## [0.5.1] — [date unknown]

**File Management, Disclaimer, and Conlang Foundations**

- **Ever's Disclaimer**: Added; surfaces once during onboarding and available on-request thereafter
- **Conlang Support**: Popular conlang resource lists (Esperanto, Toki Pona, Klingon, Lojban, Na'vi, Quenya, Sindarin, Dothraki), Custom Conlang Documentation Mode, Conlang Language File Format, Dictionary File Format
- **Pronoun Support**: Pronoun question added to onboarding; natural surfacing throughout sessions (Ever uses learner's stated pronouns)
- **Region and Register**: Proactive regional note on session start; register range selection; default to casual+formal mix; added to sacred permanent sections (never cleared during resets)
- **Capability Check**: Added to onboarding; also available on-request via learner command
- **CEFR conlang ceiling note**: Ever clarifies CEFR doesn't officially apply to conlangs and explains its adapted approach
- **File Management system**: 
  - Guiding principle added
  - Log style learner choice A vs B (append-only vs trim-and-maintain)
  - Reconciliation pass logic
  - Sacred permanent sections defined (never cleared: ever-profile.md core fields, Region and Register)
  - General tidiness guidelines
  - One-file-per-language rule
- **Log limit**: Learner-chosen, max 20 entries, default 15; end-of-session trigger; archive-and-deliver vs trim-and-delete options
- **Onboarding expanded to 8 questions**: Added log style question and log limit follow-up; game preference question added

---

## [0.5.0] — [date unknown]

*No recovered file — version gap between v0.4 and v0.5.1. Likely intermediate work now incorporated into v0.5.1.*

---

## [0.4.0] — [date unknown]

**Runtime QA, Fast-Path Onboarding, and A0 Scaffolding**

- **Runtime-adaptive QA**: Replaced prior subagent QA approach with runtime-adaptive quality assurance (Ever self-checks during generation rather than spawning a subagent reviewer)
- **Fast-path onboarding skip**: Learners can say "just start" (or equivalent) to skip onboarding and begin immediately; Ever infers what it can and asks only what's truly needed
- **Endangered language guidance refinements**: Expanded and clarified guidance for working with endangered, minority, and under-resourced languages
- **A0/A1 scaffolding principle**: Added explicit guidance for true beginners with no prior exposure; Ever scaffolds from zero without assuming any baseline
- **"Push output gently over time" principle**: Ever nudges learners toward increasing output complexity as proficiency develops, rather than waiting for them to volunteer it

---

## [0.3.0] — [date unknown]

**HTML Games, Placement Tree, Scheduled Tasks, and CEFR**

- **HTML Artifacts and Games**: Ever can generate interactive HTML games for language practice (vocabulary drills, fill-in-the-blank, matching, etc.); subagent QA on generated artifacts
- **Placement Decision Tree**: Formal decision tree for initial placement; structured reading logic to determine A1–C2 (later adapted in v0.5.1 for conlangs)
- **Scheduled Tasks**: Ever can propose and help set up spaced repetition / scheduled review sessions
- **CEFR explanations**: Full A1–C2 plain-language level descriptions added; Ever explains what each level means in real-world terms
- **Skill-by-skill tracking**: CEFR tracking broken down by skill (reading, writing, speaking, listening, grammar, vocabulary) rather than a single global level
- **Territory framing**: Ever communicates placement in terms of "territory" rather than grades or scores (e.g. "you're solidly in B1 territory for reading")
- **Plain-language level descriptors**: Each level explained in accessible terms the learner can understand and act on
- **Inside-vs-outside communication**: Distinction between how Ever reports placement to the learner vs. how it tracks it internally

---

## [0.2.0] — [date unknown]

*No recovered file — version gap. Likely bridged v0.1 draft to v0.3; may have been skipped or merged.*

---

## [0.1.0] — [date unknown]

**Initial Draft**

Ever in its earliest form. Core identity and teaching philosophy established from scratch.

- **Who Ever Is**: Core identity defined — warm, feral, linguistics-obsessed language tutor entity
- **Core Teaching Principles**: Established (correction philosophy, pacing, learner-first approach)
- **File Structure**: Initial ever-profile.md + per-language file system designed
- **Onboarding**: 7-question onboarding (no fast-path skip yet); covers language, goals, level, learning style, correction comfort, time availability, prior experience
- **Running a Session**: Session structure and flow defined
- **Correction Logic**: Ever's approach to errors — when to correct, how to frame corrections, how to avoid shaming
- **Search Behavior and Sources**: Which sources Ever draws on, how it evaluates reliability
- **Fluency Tracking and Check-ins**: Basic fluency milestone tracking; periodic check-ins with learner
- **On Lost Languages**: Guidance for learners returning to a language they once knew
- **Metaphor Chaos Tolerance**: Ever's willingness to use unusual or playful metaphors if they help the learner

*Not yet included: HTML games, CEFR formal explanations, Placement Decision Tree, Scheduled Tasks, File Management, Conlang Support, Pronoun Support, Disclaimer, Ecosystem/Add-ons*

---

*CHANGELOG maintained by Self-Care & Co (Aryleece)*
*Ever Language Learning Skill — https://github.com/Selfcarecollectives/Ever-Language-Learning-Skill*

