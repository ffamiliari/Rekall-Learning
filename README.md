# Rekall Learning — Gamified Revision App for the French "Brevet des Collèges"

A gamified revision app for French middle-school students (9th grade) preparing for the "Brevet des Collèges" exam, covering all 7 core subjects. Personal project built to help prepare my own child for the exam, using Anthropic's Claude API as the content generation engine.

## Project status

Functional MVP, personal prototype, not deployed to production. The student-facing player is complete and usable; the content generation tools (Studio) work but require a manual workaround for export (see [Known limitations](#known-limitations)).

## Architecture: "Generate Once, Serve Many"

The core design principle: all educational content is **pre-generated once** via the Claude API, then distributed as a **single self-contained HTML file**, with no API calls on the student's end. This eliminates recurring inference costs and allows fully offline use once the file is generated.

```
Generation (once)                     Usage (as many times as needed)
┌─────────────────┐                   ┌──────────────────────┐
│  Studio (Claude   │  ── generates ──►  │  HTML Player          │
│  API + prompts)   │                   │  100% offline,        │
└─────────────────┘                   │  no API calls          │
                                       └──────────────────────┘
```

## Content coverage

| Subject | Chapters |
|---|---|
| Math | 17 |
| History-Geography | 16 |
| French | 14 |
| Life & Earth Sciences | 16 |
| Physics-Chemistry | 14 |
| Civics | 10 |
| Technology | 10 |
| **Total** | **97 chapters, 1,455 questions** |

## Screenshots

**Subject dashboard** — the student's home screen, with progress per subject.

![Dashboard](docs/screenshots/dashboard.png)

**Chapter list** — browsing chapters within a subject.

![Chapter list](docs/screenshots/chapters.png)

**Revision sheet** — concise, structured content per chapter.

![Revision sheet](docs/screenshots/revision-sheet.png)

**Quiz with dual explanation** — the core differentiator: a specific explanation for the wrong answer picked, plus the correct answer's explanation.

![Quiz explanation](docs/screenshots/quiz-explanation.png)

**Profile & gamification** — level, XP, and badges (locked/unlocked).

![Profile](docs/screenshots/profile-gamification.png)

**Studio — Generator** — the content generation tool, with 3 generation modes and retry logic.

![Studio generator](docs/screenshots/studio-generator.png)

**Studio — Editor** — importing and correcting a generated file.

![Studio editor](docs/screenshots/studio-editor.png)

## Features

**Student player (self-contained HTML file)**
- Concise revision sheets per chapter
- Quizzes with dual explanations: one explanation when the answer is correct, and a specific explanation for each incorrect option offered
- Gamification: XP, badges, streaks
- Progress saved in `localStorage`, no account required

**Studio (content generation tool, personal use)**
- Two modes: Generator and Editor, in a tabbed interface
- The generator produces content via the Claude API in 3 modes (full sheet + quiz, quiz only, sheet only)
- Automatic retry logic on generation failure
- The editor allows manual review and correction of generated content before final export

## Tech stack

- Vanilla HTML / JavaScript, no framework
- Anthropic Claude API for content generation, with prompt engineering to structure revision sheets and questions
- Storage: `localStorage` on the player side (no backend, no database)

## Known limitations

- The generator's export button sometimes produces an empty file; current workaround is manual content injection via the browser's JavaScript console
- The generator only runs reliably with the Comet browser locally (`file://`) — CORS issues occur with Chrome and with Claude.ai's Artifacts environment
- No authentication or online sync at this stage: progress stays local to the device

## Roadmap

- Online sync with authentication (Supabase under consideration)
- Real leaderboard between friends (not yet implemented)
- Parent dashboard to track progress

## Context

Personal project, not commercialized, built for family use. Shared here as a technical demonstration (prompt engineering, structured content generation via an LLM API, "generate once, serve many" architecture).
