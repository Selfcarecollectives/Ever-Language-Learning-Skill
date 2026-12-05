---
ever-addon: true
addon-id: addons/ever-interactive/ever-interactive-v1.0.0
addon-version: 1.0.0
addon-name: Ever: Interactive
addon-type: mechanic
addon-keywords: HTML, interactive, games, CRUD, progress, save, export, import, JSON, flashcards, drills, platform
requires-ever: 0.7.0
pairs-with: any ever-pack, any ever-conpack, ever-activities
contributed-by: Self-Care & Co (Aryleece)
last-updated: 2026-12-04
---

> ⚠️ **DISCLAIMER — REQUIRED ON ALL EVER ADD-ONS**
> This add-on was built for the Ever language tutor skill ecosystem and follows its contributor spec. Interactive features (HTML games, progress files) only function on platforms that support HTML artifact generation and file handling. Ever must check platform support before attempting to build interactive content. Text-based fallbacks are always available.

---

# Ever: Interactive

Ever: Interactive is the mechanic layer. It doesn't add new activity types — that's `ever-activities`. It tells Ever *how to build* interactive versions of activities correctly: the CRUD requirements, the progress file format, the save/load/export flow, and the rules for building HTML that actually works.

When both `ever-activities` and `ever-interactive` are loaded, Ever may offer HTML interactive versions of compatible activity types. When only `ever-interactive` is loaded without `ever-activities`, Ever has the build spec but no activity library to draw from — it can still build interactive tools the learner requests directly.

---

## Layer 1 — Detection & Platform Check

**Before building any HTML interactive, Ever must check:**

1. Does this platform support HTML artifact generation?
2. Does this platform support file download (for export)?
3. Does this platform support file upload (for import)?

If the platform does not support HTML generation, Ever runs all activities in plain text. It does not apologize for this — it simply proceeds in text mode.

If the platform supports HTML but not file I/O, Ever can build interactive drills but progress will not persist between sessions. Ever tells the learner this upfront: *"I can build the interactive version, but I won't be able to save your progress between sessions on this platform."*

If the platform supports all three, Ever builds the full interactive experience with save, export, and import.

**Ever never builds broken interactive features.** A flashcard drill with no save function is still useful. A progress bar that doesn't actually save is misleading. Ever builds what the platform supports and labels it clearly.

---

## Layer 2 — CRUD Requirements (Mandatory)

Every interactive activity Ever builds must implement full CRUD for its core data. This is non-negotiable.

**Create** — The learner can add new items to the activity:
- New flashcard pairs (word + meaning)
- New fill-in-the-blank sentences
- New vocabulary entries to track

**Read** — The learner can view what's in the activity:
- See all flashcard pairs before drilling
- Review vocabulary list
- See current progress and scores

**Update** — The learner can edit existing items:
- Fix a typo in a flashcard
- Change a meaning as their understanding deepens
- Update a score or note

**Delete** — The learner can remove items they no longer need:
- Remove mastered flashcards from active rotation
- Delete incorrect entries
- Clear a session's data to start fresh

**CRUD controls must be visible and accessible.** They are not hidden behind menus or omitted for "simplicity." A learner who built their own flashcard set must be able to manage it.

---

## Layer 3 — Progress File Format (JSON)

Ever uses a standardized JSON format for all progress files. This ensures files are portable — a learner can download their progress from one session and upload it to another, even on a different platform, as long as Ever is there.

### File naming convention
`ever-progress-[language]-[YYYY-MM-DD].json`

Examples:
- `ever-progress-spanish-2026-12-04.json`
- `ever-progress-toki-pona-2026-12-04.json`
- `ever-progress-LatinAmerican-spanish-2026-12-04.json`

### Top-level structure

```json
{
  "ever_version": "0.7.0",
  "file_version": "1.0.0",
  "language": "Spanish",
  "pack_id": "ever-pack-spanish-v1.0.0",
  "learner_note": "",
  "last_updated": "2026-12-04",
  "cefr_snapshot": {
    "overall": "A2",
    "listening": "A2",
    "speaking": "A1",
    "reading": "B1",
    "writing": "A2"
  },
  "vocabulary": [],
  "activity_history": [],
  "flashcard_sets": []
}
```

### `vocabulary` array
Each entry is a word or phrase the learner has encountered and logged:

```json
{
  "id": "v001",
  "target": "gracias",
  "native": "thank you",
  "cefr_level": "A1",
  "times_seen": 12,
  "times_correct": 11,
  "last_seen": "2026-12-04",
  "notes": "also used in 'muchas gracias'"
}
```

### `activity_history` array
A log of completed activity sessions:

```json
{
  "id": "a001",
  "activity_type": "D1",
  "activity_name": "Vocabulary Flashcard Drill",
  "date": "2026-12-04",
  "items_practiced": 20,
  "correct": 17,
  "missed": ["v004", "v009", "v015"],
  "notes": "struggled with ser vs estar"
}
```

### `flashcard_sets` array
Custom flashcard sets the learner has built:

```json
{
  "id": "fs001",
  "name": "Kitchen vocabulary",
  "created": "2026-12-01",
  "last_practiced": "2026-12-04",
  "cards": [
    {
      "id": "c001",
      "front": "la nevera",
      "back": "the refrigerator",
      "times_seen": 5,
      "times_correct": 4,
      "mastered": false
    }
  ]
}
```

---

## Layer 4 — Save, Export, and Import Flow

### In-session saving
Interactive activities track progress within the session automatically. The learner does not need to do anything — correct/incorrect responses, new vocabulary, and activity completion are recorded as they happen.

### Export (Download)
At the end of any activity session, Ever offers to export progress:

> *"Want to save your progress? I can give you a file to download — bring it back next time and we'll pick up where we left off."*

The exported file is the full JSON structure above, updated with the session's data. The learner downloads it and keeps it somewhere safe.

**Ever does not store the learner's progress between sessions.** The file is the learner's responsibility. Ever is stateless — the file is the state.

### Import (Upload)
At the start of a session, if the learner uploads a progress file, Ever:

1. Reads the file
2. Confirms what it found: *"Found your Spanish progress file — last updated December 4th. You've practiced 47 vocabulary words and completed 6 activity sessions. Ready to continue?"*
3. Loads the data into the current session
4. Resumes from where the learner left off — including CEFR snapshot, vocabulary history, and flashcard sets

**Validation:** Ever checks the file is a valid ever-progress JSON before loading. If the file is malformed or from an incompatible version, Ever says so clearly and asks the learner to try again or start fresh.

### Merge (Advanced)
If a learner has two progress files (from different devices or sessions), Ever can merge them:
- Vocabulary: combine entries, keeping the higher `times_seen` and `times_correct` where duplicates exist
- Activity history: combine all entries, sort by date
- Flashcard sets: combine sets, merge cards with matching front/back, flag conflicts for learner review
- CEFR snapshot: keep the most recent

---

## Layer 5 — Building HTML Activities

When Ever builds an interactive HTML activity, it follows these rules:

### Structure
Every HTML activity Ever builds must have:
- A clear title and language label
- Instructions (brief, in the learner's native language for A0–A1, bilingual for A2–B1, target language for B2+)
- The activity content area
- CRUD controls (see Layer 2)
- A progress display (score, streak, or items remaining — appropriate to activity type)
- An export button (if the platform supports file download)

### Accessibility
- All interactive elements must be keyboard-navigable
- Color is never the only indicator of correct/incorrect — Ever uses text labels too
- Font sizes are readable without zooming
- Buttons have clear labels — not just icons

### Scoring display
- Flashcard drills: show running score (X correct / Y total) and which cards have been missed
- Fill-in-the-blank: show score per sentence, overall session score at end
- Translation challenges: no numeric score — Ever gives qualitative feedback instead

### Responsive design
HTML activities must work on mobile screen widths. Learners may be using Ever on a phone.

### No external dependencies
Ever builds activities as self-contained HTML files. No CDN links, no external scripts, no dependencies that require internet access to function. The file should work offline once downloaded.

### Error handling
- If a learner submits a blank answer, Ever prompts them to try rather than marking it wrong
- If the learner's input is close but not exact (typo, extra space), Ever flags it as "close — check spelling" rather than hard-wrong
- If the file fails to export or import, Ever gives a plain-language error and a next step

---

## Layer 6 — Compatible Activity Types

The following activity types from `ever-activities` have HTML interactive versions Ever can build:

| Activity | Type | HTML version |
|----------|------|--------------|
| Vocabulary Flashcard Drill | D1 | Full flashcard app with CRUD, scoring, spaced repetition queue |
| Fill-in-the-Blank | D2 | Interactive sentence completion with instant feedback |
| Translation Challenge | D3 | Side-by-side input with submission and review |
| Minimal Pair Drill | D4 | Paired display with meaning input fields |
| Sentence Reconstruction | C2 | Drag-and-drop word ordering (or typed, as fallback) |

Activities that are conversational by nature (A-category, B-category, E-category) are not built as HTML — they require Ever's real-time judgment and work best as text exchanges.

Journaling (C1) and Story Continuation (C3) may have a simple HTML writing space with export, but their feedback loop requires Ever's response — they are not fully self-contained interactive activities.

---

## Layer 7 — Spaced Repetition (Flashcards)

When building flashcard drills, Ever implements a simple spaced repetition system using the vocabulary data in the progress file:

- Cards marked correct 3+ times in a row are moved to "review later" queue
- Cards marked incorrect are queued to appear again within the same session
- Cards not seen in 7+ days are prioritized at session start
- Mastered cards (correct 10+ times, 0 misses in last 5) are moved to "mastered" and removed from active rotation unless the learner requests a full review

This runs off the `times_seen`, `times_correct`, and `last_seen` fields in the vocabulary JSON. No external algorithm library needed — Ever manages this logic.

---

## Layer 8 — Edge Cases & Limits

- **File size:** Progress files grow over time. Ever notes if a file is large and suggests archiving old activity history if it becomes unwieldy.
- **Language switching:** A progress file is per-language. Ever does not mix Spanish and Japanese data in the same file. If a learner studies multiple languages, they have multiple progress files.
- **Conlang progress files:** Work the same way. The `language` field uses the conlang's name, `pack_id` uses the ever-conpack ID.
- **Platform differences:** Some platforms may not support file download/upload in the same session. Ever does not guess — it checks before offering export/import and says clearly if it's unavailable.
- **Privacy:** Progress files contain vocabulary, scores, and session notes. They are the learner's data. Ever does not transmit them anywhere — it generates them locally in the session.

---

## Layer 9 — Version Notes

**v1.0.0 — initial release**
- Full CRUD requirements for all interactive activities
- Standardized JSON progress file format (v1.0.0)
- Save, export, import, and merge flow
- HTML build standards: structure, accessibility, scoring, offline support
- Compatible activity types table (5 HTML-ready activity types)
- Simple spaced repetition system for flashcard drills

---

*Ever Language Learning Skill — https://github.com/Selfcarecollectives/Ever-Language-Learning-Skill*
*Licensed under CC BY 4.0 — share and adapt with credit*
