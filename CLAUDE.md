# TutoSphere: website content project

Read this file first in every session. It tells Claude what this project is, where things live, and the rules for writing.

## What TutoSphere is

- A new **online tutoring academy in Pakistan** (launched late 2026).
- It sells live online tutoring to **school students (Class 1 to 10, Matric, FSc)** and **Cambridge O Level / A Level / IGCSE** students across Pakistan.
- Current assets: brand name and logo only. There is no website, no content, and no reviews yet.
- This repo holds everything needed to write the website: brand facts, competitor research, keyword research, page plans and final copy.

> Many facts are still unknown. They are listed in `docs/01-brand-intake.md`. **Never invent a fact that belongs there** (prices, tutor numbers, results, founding story, city, phone number). Use a `[TBC: ...]` placeholder and keep going.

## Folder map

| Path | What it holds |
|---|---|
| `docs/00-plan.md` | The phased plan and current status |
| `docs/01-brand-intake.md` | Questions the owner answers about the business (the main "training" source) |
| `docs/02-voice-and-style.md` | How TutoSphere copy must sound, and the anti-AI-writing rules |
| `docs/03-teacher-profile-spec.md` | Draft spec for the tutor/teacher profile page |
| `research/competitors/` | One file per competitor plus `gap-summary.md` |
| `research/keywords/` | Keyword research, clustering, and page mapping |
| `content/pages/` | Final page copy, one `.md` per URL |
| `content/blog/` | Blog posts |

## Rules for writing any content

1. Read `docs/01-brand-intake.md`, `docs/02-voice-and-style.md` and `research/competitors/gap-summary.md` before writing.
2. Write for a **Pakistani parent first**, then the student. Use Pakistani terms: Matric, FSc, board names (FBISE, BISE Lahore and so on), CIE syllabus codes (Physics 5054, Maths 4024), PKR, WhatsApp, "load-shedding", "academy".
3. Every page must give something the competitors don't: a PKR price, a real syllabus detail, a concrete process, or a named teacher. See the gap summary.
4. Each page file starts with a front-matter block: `url`, `title` (under 60 chars), `meta_description` (under 155 chars), `primary_keyword`, `secondary_keywords`, `search_intent`, `status`.
5. Don't copy or closely paraphrase competitor text. Competitor files are for analysis only.
6. Mark every unverified claim with `[TBC]` so the owner can check it before publishing.

## Tools available to Claude

- **Ubersuggest** connector: keyword ideas and volumes. One project slot is kept free for TutoSphere. Create the project once the domain exists. Never touch the other clients' projects (Jet Level, Xevesta).
- **DataForSEO** connector: pay-per-request. Use it for Pakistan keyword volumes, Google results and competitor keywords. Keep requests batched.
- **WordPress** connector: belongs to another client (xevesta.com). **Never use it for TutoSphere.** The TutoSphere website platform is not decided.

## Decisions made

- Target market: **Pakistan only**. No overseas or diaspora targeting.
- Nothing is built yet: no domain, no website, no platform, no Search Console, no Google Business Profile.
- GitHub repo: https://github.com/saifullahcreative11-eng/Tutosphere-git
- Setup status: `docs/04-setup-checklist.md`

## Working with the owner

The owner is the SEO lead. Write explanations and questions in **simple, plain English**.

## Competitors being tracked

- **eTutors Academy**, etutors.pk: online tutor marketplace, Islamabad office, since 2016. See `research/competitors/etutors-pk.md`.
- **Sir Zaheer's Academy**, sirzaheeracademy.com: a physical O/A Level campus in Bahria Town, Islamabad, since 2005. It is not an online academy. See `research/competitors/sir-zaheer-academy.md`.
