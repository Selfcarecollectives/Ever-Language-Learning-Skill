# Contributing to Ever

Thanks for your interest in the Ever ecosystem! This document explains how contributions work, what we'd consider, and how to format add-ons and packs correctly.

**Short version:** Open an issue before you build anything. We want to make sure your work fits the ecosystem before you put effort into it.

---

## How contributions work

This repo is maintained by Self-Care & Co (Aryleece). We review everything that comes in.

The process is:

1. **Open an issue** describing what you want to contribute — a new add-on, a language pack, a dialect pack, a fix, whatever it is
2. **Wait for a response** before building. We'll tell you if it fits, if we'd merge it, and if there's anything to know going in
3. **Build it** using the appropriate template from `templates/`
4. **Open a pull request** with the finished file

We may close PRs that arrive without a prior issue, especially for new add-ons or packs, since we need to greenlight the direction first.

---

## What we'd consider

**Yes, likely:**
- Language packs for natural languages, especially endangered or under-resourced ones
- Conlang packs for established conlangs with active communities
- Dialect packs grounded in real speaker communities
- Bug fixes or corrections to existing files
- Improvements to templates

**Probably not:**
- Add-ons that duplicate first-party add-on functionality
- Packs built from AI-generated content without real source citations
- Anything that changes Ever's core identity or teaching philosophy (that lives in `core/` and is maintained by us)

When in doubt, open an issue and ask.

---

## File naming conventions

### Add-ons
```
[addon-name]-v[major].[minor].[patch].md
```
Stored in: `addons/[addon-name]/`

Example: `ever-conlang-v1.0.0.md` in `addons/ever-conlang/`

### Language packs
```
ever-pack-[language]-v[major].[minor].[patch].md
```
Example: `ever-pack-spanish-v1.0.0.md`

### Conlang packs
```
ever-conpack-[conlang]-v[major].[minor].[patch].md
```
Example: `ever-conpack-esperanto-v1.0.0.md`

### Dialect packs
```
ever-pack-dialect-[Region]-[language]-v[major].[minor].[patch].md
```
Region is capitalized. Language is lowercase.

Example: `ever-pack-dialect-LatinAmerican-spanish-v1.0.0.md`

All packs are stored in: `packs/`

---

## Frontmatter requirements

Every file in the Ever ecosystem must have correct frontmatter. Use the templates in `templates/` as your starting point — they have all required fields pre-filled with placeholders and inline comments.

| File type | Template |
|-----------|----------|
| Add-on | `templates/ever-addon-template.md` |
| Language pack | `templates/ever-pack-template.md` |
| Conlang pack | `templates/ever-conpack-template.md` |
| Dialect pack | `templates/ever-pack-dialect-template.md` |

**Required for all files:**
- Correct `ever-addon: true` or `ever-pack: true` flag
- `requires-ever` set to the minimum Ever version needed (currently `0.7.0`)
- `contributed-by` with your name or handle
- `last-updated` with the date in `YYYY-MM-DD` format
- The disclaimer block (pre-written in every template — do not remove or alter it)

**Add-on `addon-id` format:**
```
addons/[addon-folder]/[addon-name]-v[version]
```
Example: `addons/ever-conlang/ever-conlang-v1.0.0`

This is the full repo path, not just the name. It makes add-ons self-documenting and trivially findable.

---

## Versioning

We use semantic versioning (`major.minor.patch`):

- **Patch** (`1.0.0` → `1.0.1`) — corrections, typo fixes, source additions
- **Minor** (`1.0.0` → `1.1.0`) — new sections or features, expanded vocabulary
- **Major** (`1.0.0` → `2.0.0`) — breaking changes, major restructuring, significant content shifts

Start new contributions at `v1.0.0`.

---

## Attribution

All contributions are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). By contributing, you agree your work can be shared and adapted with attribution.

Your name or handle in `contributed-by` is your credit. We'll preserve it.

---

## Questions?

Open an issue. We're friendly.

---

*Ever Language Learning Skill — https://github.com/Selfcarecollectives/Ever-Language-Learning-Skill*
*Maintained by Self-Care & Co (Aryleece)*
