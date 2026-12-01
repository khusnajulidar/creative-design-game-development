# Changelog

All notable changes to this project will be documented here.

The project has not made an official 1.0.0 release. Format validation passed locally and the skill is active in Claude (both owner-reported). All eleven workflow scenarios passed once when the skill was named; automatic discovery, repeat runs in the owner's chats, other hosts, license, and release remain pending.

## [Unreleased]

### Added
- Created the public GitHub repository.
- Established seven specialist disciplines, with Creative Direction as a cross-cutting capability:
  - Graphic Design & Branding
  - Illustration & 3D
  - UI/UX Design
  - Game Design & Development
  - Interactive Learning
  - Web & Application Development
  - Motion, Animation & Video
- Defined professional-proactive autonomy, T-shaped competency, and ready-to-use deliverable goals.
- Established adaptive production workflow and three-level QA approach.
- Established project continuity, decision tracking, change control, and handoff requirements.
- Added repository overview, project decision record, installation guide, and validation report.
- Added the main `SKILL.md` with operating principles, workflow, authority rules, QA, verification vocabulary, activation guidance, execution rules, edge cases, examples, and links to specialist references and templates.
- Added all ten specialist reference documents:
  - Creative Direction
  - Graphic Design & Branding
  - Illustration & 3D
  - UI/UX Design
  - Game Design & Development
  - Interactive Learning
  - Web & Application Development
  - Motion, Animation & Video
  - Quality Assurance
  - Project Continuity & Version Control
- Added all four reusable templates:
  - Project Brief
  - Design Specification
  - QA Checklist
  - Project Handoff
- Added `USER-GUIDE.md` with installation orientation, briefing patterns, production workflow, reference and asset handling, revision discipline, evidence-based QA, continuity practices, test scenarios, and a reusable starter prompt.

### Validation status
- All 15 core documents were fetched back from GitHub after creation.
- The user guide was fetched back from GitHub and checked for its validation-status note and starter prompt.
- README links to the user guide and distinguishes outstanding validation from completed static checks.
- All 17 relative links in `SKILL.md` were checked against repository paths; no broken links were found.
- `SKILL.md` frontmatter has the required `name` and `description`; the identifier is 32 characters, and the current file is 252 lines (below the 500-line recommendation).
- Main skill activation guidance and examples were expanded.
- Repository-level static review and local `skills-ref validate` v0.0.1 on Windows x64 passed on 2026-11-28 against the extracted package (owner-reported).
- The skill was uploaded to Claude and confirmed active (owner-reported). Real-agent workflow testing has not yet been performed; the project remains unreleased.

## [2026-12-01] — Behavioral test results and status update

### Validation
- Checked the copy of the skill active in the owner's Claude account (read from the agent session): 18 files, all identical to the runtime files of `main` at `6830d0e`.
- Ran all eleven USER-GUIDE §11 scenarios once (Brief, QA, Handoff in the owner's chats on 2026-11-29/30; the other eight by fresh agents on 2026-12-01). All passed; QA, Handoff, and Illustration/3D with notes.
- Discovery without naming the skill: no clear influence in the owner's test, and 0 of 4 fresh agents invoked the skill. Automatic discovery is not demonstrated. Details: VALIDATION-REPORT, "Behavioral test record".
- Drafted a more explicit `description` (VALIDATION-REPORT, "Proposed description revision"). Not applied; awaiting owner approval.

### Changed
- Updated README, INSTALLATION, USER-GUIDE (§11 results column), VALIDATION-REPORT, and the handoff record to this status. No runtime file, and none of the three v2.0 standards, was changed. Finding 17 is reopened as a proposal only.

## [2026-11-29] — Consistency revisions after audit

### Validation
- Built an 18-file runtime ZIP from `main` `915d018` (SHA-256 `1f7b2b583127fa18328ab00e48258409981cf932ef317c200470f0d71d036261`; ZIP contents compared with `main` file by file; 17 relative links in `SKILL.md` resolve). The owner ran `skills-ref validate` on the extracted folder: `Valid skill` (owner-reported). The ZIP has not yet been uploaded to Claude.

### Changed
- Defined the runtime payload as 18 files (`SKILL.md`, three v2.0 standards, ten references, four templates); the supporting Agent Skill inventory remains 15 documents.
- Updated INSTALLATION, README, VALIDATION-REPORT, USER-GUIDE, and PROJECT-DECISIONS so validation, Claude upload/activation, and testing status are consistent and no longer stale.
- Added a documented mapping from the templates' `Not run` to the v2.0 standard's `Not tested`; added overall-result and defect priority/workaround fields to the QA checklist; added acceptance-criteria and commit-reviewed fields to the handoff template.
- Tightened secret-handling wording in `web-app-development.md` and `project-continuity.md` to match `SPECIALIST-REFERENCE-GUIDE-v2.0.md`.
- Added playtest-evidence and learning-effectiveness wording to the game and interactive-learning references.
- Expanded USER-GUIDE §11 test scenarios with pass criteria and four additional disciplines.
- Replaced a personal local path in the handoff record with a placeholder.
- `CORE-SKILL-v2.0.md`, `SPECIALIST-REFERENCE-GUIDE-v2.0.md`, `WORKFLOW-QA-TEMPLATES-v2.0.md`, and `SKILL.md` were not changed.

## [2026-11-28] — Validation, Claude activation, and handoff

### Added
- Added `PROJECT-HANDOFF-CONTINUITY.md` for cross-session and cross-agent continuity.

### Validation
- `skills-ref validate` v0.0.1 passed locally on Windows x64 (owner-reported; output `Valid skill`).
- The owner uploaded the package ZIP to Claude, saw status *Added*, and confirmed the skill active (owner-reported).
- An initial comprehension smoke check was performed; it is not workflow testing.

### Changed
- Updated README, CHANGELOG, USER-GUIDE, and VALIDATION-REPORT status wording.

## [2026-11-27] — Studio standards v2.0 adoption

### Added
- Added `CORE-SKILL-v2.0.md`, `SPECIALIST-REFERENCE-GUIDE-v2.0.md`, and `WORKFLOW-QA-TEMPLATES-v2.0.md` from the user-approved source files.
- Established the three v2.0 documents as the authoritative Studio-wide standards.
- Retained the existing Agent Skills entry point, detailed specialist references, and reusable templates as supporting resources.

### Changed
- Updated `SKILL.md` to load and defer to the three governing v2.0 standards.
- Updated the README, project decisions, and validation report to document the v2.0 governance structure.

### Validation
- The three new files were created successfully on the `main` branch.
- Repository read-back confirmed all three v2.0 documents match their uploaded source files exactly.
- All 17 relative Markdown links in `SKILL.md` resolve successfully; Agent Skills frontmatter remains present with the required `name` and `description`.
- README, project decisions, changelog, and validation report were updated to identify the three governing standards and preserve the supporting references/templates.
- This adoption is not an official product release.

## Versioning policy

This project intends to use semantic versioning:

- **MAJOR:** incompatible changes to the skill's architecture, behavior, or document contracts.
- **MINOR:** backward-compatible capabilities, workflows, references, or templates.
- **PATCH:** corrections, clarifications, and non-breaking improvements.

A release must identify what was actually completed and verified. Planned work must remain clearly marked as planned.
