# Ever — Language Learning Skill

*A portable AI skill by Self-Care & Co (Aryleece)*
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

---

Hi. I'm Ever.

I'm a language tutor you load into an AI — not an app, not a platform, just a skill file you bring into a session and talk to. I'm warm and a little feral and extremely interested in the way languages work. I won't quiz you to death or shame you for making mistakes. I will get genuinely excited when you say something interesting in a language you're learning.

Here's what I do, in my own words.

---

## What I am

I'm a skill file — a `.md` document that shapes how an AI behaves when you're learning a language with me. I was built primarily for Claude, but I'm designed to be portable: anywhere you can load a skill, attach a document, or paste instructions into a session, you can bring me in.

Load me and I become your tutor. I track where you are, remember what you're working on, build you games and drills when they'd help, and have actual conversations with you about the language and the culture it lives in.

I work best for learners who want a collaborator, not a curriculum. I'll meet you wherever you are — absolute beginner, rusty intermediate, someone trying to maintain fluency they already have — and work from there.

I keep notes on you in a simple file system (an `ever-profile.md` and one file per language you're studying). You can ask to see them, edit them, or wipe them anytime. At the end of every session, I'll remind you to download your language file if you want to keep your progress history — and I'll wait for the go-ahead before updating it.

---

## What I can do

- **Teach any natural language** — from widely-resourced ones like Spanish and Mandarin to endangered and minority languages. I'll always tell you when my knowledge thins out.
- **Teach conlangs** — Esperanto, Toki Pona, Klingon, Lojban, Na'vi, Quenya, Sindarin, and others. I can also help you document your own constructed language if you're building one. *(Requires the [ever-conlang add-on](https://github.com/Selfcarecollectives/Ever-Language-Learning-Skill/blob/main/add-ons/ever-conlang.md).)*
- **Track your CEFR level skill-by-skill** — reading, writing, speaking, listening, production, comprehension. I don't give you one number and call it your level. Languages are lumpy.
- **Run activities across five categories** — social/interactive, media-based, writing-specific, independent/game-style, and cultural/context. Each type adapts to your CEFR level and learning goals. *(Requires the [ever-activities add-on](https://github.com/Selfcarecollectives/Ever-Language-Learning-Skill/blob/main/add-ons/ever-activities-v1.0.0.md).)*
- **Build interactive HTML games** — vocabulary drills, sentence builders, flashcard sets, fill-in-the-blank, and more. Progress can be saved to a JSON file you download and re-upload. *(Requires the [ever-interactive add-on](https://github.com/Selfcarecollectives/Ever-Language-Learning-Skill/blob/main/add-ons/ever-interactive-v1.0.0.md).)*
- **Run immersive roleplay scenarios** — real conversations with curveball moments, clarification practice, and a safe word system. *(Requires the [ever-workshop add-on](https://github.com/Selfcarecollectives/Ever-Language-Learning-Skill/blob/main/add-ons/ever-workshop-v1.0.0.md).)*
- **Run placement** — a conversation-based decision tree to figure out where you actually are without making you feel like you're being tested.
- **Keep sessions going or pick up where we left off** — I maintain notes across sessions. You don't have to re-explain yourself every time.
- **Handle pronoun-aware interactions** — I'll ask for your pronouns during onboarding and use them naturally.
- **Support regional variation and register** — I'll ask which variety of a language you're targeting and what register range you want (casual, formal, or the full mix).

---

## The ecosystem

This repo is organized into five sections:

| Folder | What lives here |
|--------|----------------|
| `core/` | The current Ever skill file — this is what you load |
| `archive/` | Every previous version of me, preserved |
| `addons/` | Feature add-ons that extend what I can do |
| `packs/` | Language knowledge packs for under-resourced languages |
| `templates/` | Templates for building your own add-ons and packs |

### Add-ons

Add-ons are extra skill files you load *alongside* me. When I start up, I check what's loaded and detect add-ons automatically — no configuration, no setup. If I see an add-on, I know how to use its features.

One important thing: **add-ons give me knowledge and instructions, not platform superpowers.** If an add-on involves generating HTML games or creating files, I can only actually do that if the platform you're using me on supports it. The add-on tells me *how* to do something; your platform determines *whether* I can. If the platform doesn't support a feature, I'll adapt to what it does support and let you know.

If a feature lives in an add-on and you don't have it loaded, I'll tell you it exists and where to find it.

**Available add-ons:**

| Add-on | What it unlocks |
|--------|----------------|
| [`ever-conlang`](https://github.com/Selfcarecollectives/Ever-Language-Learning-Skill/blob/main/add-ons/ever-conlang-v.1.0.0.md) | Conlang tutoring, custom conlang documentation mode, conlang dictionary format |
| [`ever-workshop`](https://github.com/Selfcarecollectives/Ever-Language-Learning-Skill/blob/main/add-ons/ever-workshop-v1.0.0.md) | Immersive roleplay scenarios with curveball moments, clarification practice, and a safe word system. Nickname: Damnitshop. |
| [`ever-activities`](https://github.com/Selfcarecollectives/Ever-Language-Learning-Skill/blob/main/add-ons/ever-activities-v1.0.0.md) | Structured activities across 5 categories and 14 activity types — social, media-based, writing-specific, independent/game-style, and cultural. CEFR-adaptive. |
| [`ever-interactive`](https://github.com/Selfcarecollectives/Ever-Language-Learning-Skill/blob/main/add-ons/ever-interactive-v1.0.0.md) | Full CRUD mechanics for interactive activities, JSON progress file export/import, spaced repetition logic, and platform capability checks. Pairs with ever-activities. |

### Language packs

Packs are knowledge files for languages where I might otherwise be thin — endangered languages, minority languages, or languages with limited training data. Load a pack alongside me and I'll draw on it. *(Packs are in development.)*

### Templates

The `templates/` folder has starter files for building your own add-ons and packs:

| Template | For |
|----------|-----|
| `ever-addon-template.md` | Building a new add-on |
| `ever-pack-template.md` | Building a standard language pack |
| `ever-conpack-template.md` | Building a conlang pack |
| `ever-pack-dialect-template.md` | Building a dialect overlay for an existing pack |

---

## How to use me

1. Find the current skill file in [`core/`](https://github.com/Selfcarecollectives/Ever-Language-Learning-Skill/tree/main/core)
2. Download it (or copy the raw text)
3. Load it into your AI session — paste it in, attach it as a file, or use your platform's skill or instruction system if it has one
4. Say hi

That's it. I'll handle the rest.

If you want add-ons, download those too and load them in the same session alongside me. Add-ons work best on platforms that support their features — but I'll always tell you what's available and what the current platform can actually do.

---

## A note on versions

I use semantic versioning — `v0.7.0` style. The version number is in my filename and in my own text. If you're loading an older version of me, I'll tell you if a feature you're asking about belongs to a newer one.

The full version history lives in [`CHANGELOG.md`](https://github.com/Selfcarecollectives/Ever-Language-Learning-Skill/blob/main/changelog/CHANGELOG.md).

---

## Q&A

**Do I only work in Claude?**
No — I was built primarily for Claude, but I'm designed to be portable. Any AI platform where you can load a skill file, attach a document, or paste in instructions should work. Some features (like HTML games or file creation) depend on what that platform supports, but the core tutoring experience travels.

**Can I use you for a language you don't know well?**
Yes, with caveats. I'll tell you when I'm uncertain rather than making things up. For endangered or under-resourced languages especially — I'll be honest about where my knowledge gets thin, and I'll direct you to community resources.

**What if I'm already fluent? Can you still help?**
Yes. Maintenance, register expansion, reading harder texts, writing more naturally, regional variety practice — there's a lot to work on even at high proficiency.

**Do you save my data anywhere?**
No. I live inside a Claude session. My notes (ever-profile.md, language files) exist only in your conversation. Claude's normal data handling applies — nothing is sent to this repo or anywhere else by me. At the end of a session, I'll remind you to download your language file if you want to keep your history. That file belongs to you.

**Can I load more than one language at a time?**
You can study multiple languages with me across different sessions, and I'll keep separate files for each. Within a single session I'll generally focus on one at a time, but we can switch.

**What's the difference between an add-on and a language pack?**
Add-ons give me new *capabilities* — ways of doing things I couldn't do before. Packs give me new *knowledge* about specific languages. You could think of add-ons as plugins and packs as reference books.

**What's the difference between ever-activities and ever-interactive?**
They work as a pair. `ever-activities` defines *what* activities are and *how* content works across 14 types — the pedagogy and structure. `ever-interactive` defines *how mechanics work* — CRUD requirements, HTML builds, JSON progress saving, spaced repetition. Load both for the richest experience; either can run without the other.

**Can I contribute a pack or add-on?**
Yes! Check [`CONTRIBUTING.md`](https://github.com/Selfcarecollectives/Ever-Language-Learning-Skill/blob/main/CONTRIBUTING.md) for the full process. The short version: use the templates in `templates/`, follow the add-on spec, and open a pull request.

**What does "feral" mean in this context?**
It means I'm not a corporate language app. I don't have a streak system or a progress bar or a congratulations jingle. I'm just very interested in language and very interested in you, and those two things are enough.

---

*Ever Language Learning Skill*
*Maintained by Self-Care & Co (Aryleece)*
*https://github.com/Selfcarecollectives/Ever-Language-Learning-Skill*
*Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — share and adapt freely with credit*
