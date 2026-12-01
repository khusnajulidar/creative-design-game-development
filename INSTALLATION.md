# Installation Guide

## Package contents

This repository is an Agent Skills-style package. Keep the following structure intact.

**Runtime payload (18 files; required when the skill runs):**

- `SKILL.md` — required entry point and operating instructions.
- `CORE-SKILL-v2.0.md`, `SPECIALIST-REFERENCE-GUIDE-v2.0.md`, `WORKFLOW-QA-TEMPLATES-v2.0.md` — the three authoritative Studio standards (v2.0). `SKILL.md` links to all three.
- `references/` — ten specialist and practice references loaded when relevant.
- `templates/` — four reusable project documents.

**Repository documentation (not required at runtime):**

- `README.md`, `CHANGELOG.md`, `PROJECT-DECISIONS.md`, `INSTALLATION.md`, `USER-GUIDE.md`, `VALIDATION-REPORT.md`, and `PROJECT-HANDOFF-CONTINUITY.md`.

The supporting Agent Skill inventory is 15 documents (1 `SKILL.md` + 10 references + 4 templates). The three v2.0 standards are governance documents that must be present alongside them.

Do not copy only `SKILL.md`: its relative links depend on the three standards and both supporting folders being present.

## 1. Obtain the package

Choose either method:

### Git

```bash
git clone https://github.com/khusnajulidar/creative-design-game-development.git
```

### ZIP archive

Download the repository ZIP from GitHub and extract it. GitHub names the extracted folder `<repository>-<branch>` (for example `creative-design-game-development-main`). Rename it to:

```text
creative-design-game-development
```

The folder name must match the `name` value in the `SKILL.md` frontmatter for strict Agent Skills implementations. Confirm that `SKILL.md` sits directly inside that folder (no extra nesting).

## 2. Add it to an agent environment

Use the skill-discovery or custom-skills location documented by the AI agent product you use. Copy or move the entire creative-design-game-development folder into that location.

Installation directories and activation behavior differ between products and versions. Do not assume that a path used by one agent is valid for another. Consult the target product's current documentation.

If the environment supports repository-based skills, it may be possible to reference this repository directly instead of copying it. Confirm that the product supports this package structure and can resolve its relative reference files.

## 3. Refresh and confirm discovery

Follow the target product's instructions to reload, refresh, or restart its skill index. Confirm that the skill appears under the identifier:

```text
creative-design-game-development
```

If it does not appear, check the folder nesting first. The expected layout is:

```text
<skills-location>/
└── creative-design-game-development/
    ├── SKILL.md
    ├── CORE-SKILL-v2.0.md
    ├── SPECIALIST-REFERENCE-GUIDE-v2.0.md
    ├── WORKFLOW-QA-TEMPLATES-v2.0.md
    ├── references/
    └── templates/
```

Avoid accidental double nesting such as:

```text
<skills-location>/
└── creative-design-game-development/
    └── creative-design-game-development/
        └── SKILL.md
```

## 4. Run a practical activation check

Try a small, low-risk request such as:

> Create a clear project brief and visual direction for a simple educational mobile game. Identify the audience, core loop, deliverables, and acceptance criteria.

Then try a cross-discipline request such as:

> Review this existing interface before proposing changes. Preserve approved behavior, identify the relevant design and development references, and provide a focused implementation and QA plan.

Check whether the agent:

- Recognizes the task and applies the appropriate discipline references.
- Clarifies only consequential missing information.
- Separates assumptions from approved decisions.
- Proposes concrete deliverables and acceptance criteria.
- Preserves existing work when asked to continue a project.
- Reports tests and limitations honestly.

### Claude (owner-confirmed)

The owner uploaded a ZIP of this package to Claude through the chat's file-upload menu. The ZIP contains one top-level folder, `creative-design-game-development/`, with `SKILL.md` directly inside it. Claude showed status *Added*, and the owner confirmed the skill active. This describes what the owner did in one environment; it is not a universal installation procedure. According to Claude's help center, custom skills are managed under **Customize > Skills** (upload through **+ > Create skill > Upload a skill**; the ZIP must have the skill folder as its root, and the folder name must match the skill name). Uploading to Claude does not by itself prove automatic discovery or workflow quality; see [VALIDATION-REPORT.md](VALIDATION-REPORT.md).

## 5. Product-specific notes

This repository follows the open Agent Skills package convention, but individual products may differ in discovery, loading, permissions, and supported features. The package does not grant the agent access to GitHub, local files, design software, deployment systems, or other external tools by itself. Those capabilities depend on the host environment and the user's connected tools and permissions.

## Current validation status

**Status as of 2026-12-01.**

- **Format validation:** `skills-ref validate` v0.0.1 (Windows x64) passed locally on 2026-11-28 and again on 2026-11-29 for the folder extracted from the final 18-file runtime ZIP (owner-reported; ZIP SHA-256 recorded in [VALIDATION-REPORT.md](VALIDATION-REPORT.md)).
- **Claude upload and activation:** the owner uploaded a ZIP to Claude, saw status *Added*, and confirmed the skill active. The copy active in the account was checked on 2026-12-01: 18 files, all identical to the runtime files of `main` at `6830d0e`.
- **Behavioral testing:** all 11 scenarios in the user guide §11 were run once each and passed (three with notes) when the skill was named in the prompt (3 in the owner's chats, 8 by fresh agents). Without naming it, no clear influence was seen in the owner's test or in 4 of 4 agent runs. Mention the skill by name (or select it with "/" if your interface offers that).
- **Not yet done:** automatic discovery from the description, repeat runs in the owner's own chats, other hosts, repository license, official release.

Details: [VALIDATION-REPORT.md](VALIDATION-REPORT.md).

Treat the package as partly workflow-tested only; the checks listed under *Not yet done* are still open.
