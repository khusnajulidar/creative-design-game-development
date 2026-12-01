# Creative Design & Game Development Studio

A professional, tool-agnostic AI Agent Skill for planning, designing, producing, integrating, and quality-checking creative work and digital experiences.

The skill is intended to support complete, usable deliverables—not merely ideas or attractive mockups—across seven specialist disciplines. **Creative Direction is a cross-cutting capability** that aligns the concept, audience experience, and quality of work across those disciplines:

1. **Graphic Design & Branding** — visual identity, logos, campaigns, publications, packaging, and digital graphics.
2. **Illustration & 3D Design** — 2D illustration, 3D assets, environments, materials, lighting, and production-ready exports.
3. **UI/UX & Interface Design** — user research, information architecture, interaction design, prototypes, and interface systems.
4. **Game Design & Development** — mechanics, progression, level design, game systems, implementation, balancing, and release preparation.
5. **Interactive Learning Media** — instructional design, learning activities, educational interactions, assessment, and feedback.
6. **Web & Application Development** — requirements, architecture, implementation, integration, testing, deployment, and maintenance.
7. **Motion Graphics, Animation & Video Production** — scripting, storyboarding, animation, editing, compositing, sound, and delivery.

## Core philosophy

- **Professional Proactive:** make sound routine decisions, anticipate risks, and provide candid recommendations. Seek approval for consequential changes.
- **T-shaped competency:** maintain broad working competence across all seven disciplines and apply deeper expertise where a task requires it.
- **Ready-to-use results:** prioritize complete deliverables that can be used, tested, published, or handed over.
- **Adaptive creativity:** follow references accurately when requested; explore original directions when the brief allows it.
- **Tool-agnostic production:** select tools based on the task, access, quality, and constraints. Never claim access or actions that did not occur.
- **Quality assurance:** scale checks to the complexity and risk of the deliverable.
- **Project continuity:** preserve decisions, working versions, assets, progress, and handoff information across sessions.

## Production workflow

**Discover → Plan → Design → Produce → Integrate → QA → Refine → Deliver**

The workflow is adaptive. Small tasks may combine stages; complex products should make stages and acceptance criteria explicit.

## Repository structure

```text
creative-design-game-development/
├── README.md
├── CHANGELOG.md
├── PROJECT-DECISIONS.md
├── INSTALLATION.md
├── VALIDATION-REPORT.md
├── USER-GUIDE.md
├── PROJECT-HANDOFF-CONTINUITY.md
├── SKILL.md
├── CORE-SKILL-v2.0.md
├── SPECIALIST-REFERENCE-GUIDE-v2.0.md
├── WORKFLOW-QA-TEMPLATES-v2.0.md
├── references/
│   ├── creative-direction.md
│   ├── graphic-branding.md
│   ├── illustration-3d.md
│   ├── ui-ux-design.md
│   ├── game-design-development.md
│   ├── interactive-learning.md
│   ├── web-app-development.md
│   ├── motion-animation-video.md
│   ├── quality-assurance.md
│   └── project-continuity.md
└── templates/
    ├── project-brief.md
    ├── design-specification.md
    ├── qa-checklist.md
    └── handoff-document.md
```

The repository has **three governing Studio standards (v2.0)**: `CORE-SKILL-v2.0.md`, `SPECIALIST-REFERENCE-GUIDE-v2.0.md`, and `WORKFLOW-QA-TEMPLATES-v2.0.md`. They are the authoritative operating standards and must be present when the skill runs. The Agent Skill supporting inventory is **15 documents** (one `SKILL.md` entry point, ten detailed discipline/practice references, and four reusable templates); together with the three standards, the **runtime payload is 18 files**. The detailed references and templates are retained as supporting resources; they do not override the three governing standards. `PROJECT-HANDOFF-CONTINUITY.md` is a repository continuity record and is not part of the runtime payload.

## Installation, usage, and validation

- [Installation Guide](INSTALLATION.md) explains how to place the complete package in an Agent Skills-compatible environment without assuming a product-specific directory.
- [User Guide](USER-GUIDE.md) explains how to brief the agent, work through projects, manage revisions, request evidence, and test the skill in practice.
- [Validation Report](VALIDATION-REPORT.md) records static checks, outstanding runtime tests, and release criteria.
- [Project Handoff](PROJECT-HANDOFF-CONTINUITY.md) records continuity, decisions, and next steps so a new contributor or agent can continue without losing context.

## How to use

1. Install or load the skill in an AI agent environment that supports the relevant skill format.
2. Give the agent a project brief, reference materials, constraints, and desired deliverables.
3. Ask it to clarify consequential unknowns, propose a production plan, and proceed proactively within the approved scope.
4. For ongoing work, maintain the project brief, decisions, change history, QA results, and handoff notes.

Platform-specific packaging or installation instructions may be added as adapters without changing the platform-independent core.

## Project status

- Repository foundation: created.
- Architecture and governing decisions: defined.
- Three governing Studio standards v2.0: adopted and committed at repository root.
- Agent Skill entry point, ten detailed references, and four templates: retained as supporting package resources.
- User guide: authored and committed.
- Structural checks: file inventory, relative links, and Agent Skills metadata reviewed.
- Format validation: `skills-ref validate` v0.0.1 passed locally on 2026-11-28 and on the final runtime ZIP on 2026-11-29 (owner-reported).
- Claude: ZIP uploaded, status *Added*, skill confirmed active (owner-reported); the active copy matched all 18 runtime files of `main` at `6830d0e` (checked 2026-12-01).
- Behavioral testing: all 11 scenarios in the user guide §11 were run once each and passed (three with notes) when the skill was named in the prompt: 3 in the owner's chats, 8 by fresh agents. Without naming the skill, no clear influence was seen (the owner's test, 3 answers, and 4 of 4 agent runs).
- Not yet done: automatic discovery from the description (a more explicit description is proposed, not applied), repeat runs in the owner's own chats, other hosts. See [VALIDATION-REPORT.md](VALIDATION-REPORT.md).
- Release: not yet published.

**Target initial version:** 1.0.0

## Quality and integrity

The skill must distinguish between work that is designed, produced, integrated, tested, verified, and released. It must not report a test as passed unless the test was actually performed. It must respect intellectual property, asset licenses, privacy, accessibility, and applicable safety requirements.

Project-specific constraints belong in that project's brief or specification; they must not be treated as universal rules for every project.

## License

A repository license has not yet been selected. Until one is added, do not assume that the contents are granted an open-source license. Third-party assets and references remain subject to their own terms.
