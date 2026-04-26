# AGENTS.md — Life in the UK Test Study Notes

> This file is intended for AI coding agents. It describes the structure and conventions of this repository.

## Project Overview

This is a **documentation-only repository** containing study notes for the *Life in the United Kingdom* official citizenship test (3rd edition). It is **not a software project** — there is no application code, build system, package manager, or runtime.

The project content lives in a single Markdown file and is supplemented by a reference PDF.

## Technology Stack

- **Format:** GitHub-flavoured Markdown (`.md`)
- **Version Control:** Git
- **No build tools, frameworks, or dependencies.**

## Repository Structure

```
life-in-the-uk-test/
├── README.md                  # All study content (Markdown)
├── life in the uk pdf.pdf     # Reference: official handbook PDF (3rd edition)
├── AGENTS.md                  # This file
└── .git/                      # Git history
```

## Content Organisation

`README.md` is divided into thematic sections. Typical sections include:

- **History Dates** — Chronological table of key events (`| When | What | Details |`)
- **History Facts** — Bullet points expanding on historical context
- **Important People** — Tables of historical and cultural figures with achievements and periods
- **Sport / Music / Art / Architecture / Fashion and Design / Literature / Cinema** — Categorical tables of notable individuals
- **Sport Facts / Literature Facts / Cinema Facts** — Bullet points for category-specific trivia
- **Religion** — Population proportions and religious facts in table form
- **Countries Characteristics** — Facts about England, Scotland, Wales, and Northern Ireland (population, national day, patron saint, flower, food, capital)
- **Numbers** — Historical population table
- **Places** — Landmark descriptions
- **National Anthem** — Blockquote with anthem lyrics
- **Government** — Devolved administrations and political facts
- **Judiciary and Courts** — Court systems and procedures

### Content State

The `README.md` file was created as personal study notes and contains numerous **typos, spelling errors, and minor formatting inconsistencies** (e.g., "Kind" instead of "King", "Northen" instead of "Northern", missing or misaligned table separators, inconsistent date formatting). These are part of the current state of the file. Corrections should only be made when explicitly requested or when a factual error contradicts the official handbook.

## Editing Conventions

- Maintain the existing **table formats** when adding or updating rows. Keep column separators (`|`) aligned for readability.
- Use **bold** (`**text**`) to highlight key terms or exam-relevant phrases.
- Prefer **factual brevity** — entries are concise memory aids, not essays.
- Preserve the existing **British English** spelling and terminology.
- When correcting facts, ensure they align with the *Life in the UK* official handbook (3rd edition), which is included in the repository as `life in the uk pdf.pdf`.

## Git Workflow

- **Default branch:** `master`
- **Contribution style:** Open to pull requests from contributors (see Git history).
- There are no CI/CD checks or automated tests.

## Build and Test Commands

There are **no build or test commands**. Changes are validated by rendering the Markdown in a previewer or on GitHub.

## Deployment

There is **no deployment process**. The repository is consumed directly on GitHub or cloned for offline reading.

## Security Considerations

- No secrets, credentials, or executable code are present.
- Do not introduce executable scripts, HTML with active content, or external dependencies.
