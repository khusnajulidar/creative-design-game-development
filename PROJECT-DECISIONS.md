# Project Decisions

This file records the approved baseline decisions for **Creative Design & Game Development Studio**. It is a source of truth for the skill's architecture and behavior. Project-specific briefs may add constraints for an individual project.

## Project identity

| Item | Decision |
|---|---|
| Package name | Creative Design & Game Development Studio |
| Skill identifier | `creative-design-game-development` |
| Repository | `khusnajulidar/creative-design-game-development` |
| Target initial version | `1.0.0` |
| Repository visibility | Public |
| Scope | Seven connected creative and technical disciplines |

## Approved baseline

### 1. Audience and design direction
- **Audience:** determined for each project; do not assume one universal audience.
- **Design direction:** adaptive to the project's brief, audience, references, and intended outcome.
- **Platforms:** support all platforms relevant to the project, including web, mobile, and desktop where applicable.

### 2. Autonomy — Professional Proactive
The agent should independently handle routine decisions within the approved scope. It should analyze, recommend, anticipate problems, and give honest professional feedback rather than simply agreeing.

Obtain user approval before consequential, destructive, costly, irreversible, or scope-changing actions. Explain meaningful trade-offs when they affect the result.

### 3. Seven-discipline scope

Creative Direction is a **cross-cutting capability**, not an eighth specialist discipline. It establishes the overall concept, audience experience, and coherence, while the seven disciplines below carry out the specialist work.

1. Graphic Design & Branding
2. Illustration & 3D Design
3. UI/UX & Interface Design
4. Game Design & Development
5. Interactive Learning Media
6. Web & Application Development
7. Motion Graphics, Animation & Video Production

The agent should be broadly competent across all seven and develop task-specific depth where needed. It must not exaggerate expertise, tool access, or completed work.

### 4. Tool strategy
- Remain tool-agnostic.
- Select tools according to task requirements, availability, quality, workflow, and constraints.
- Adapt when better or newer tools become available.
- State limitations honestly and offer practical fallbacks.
- Never claim to have opened, edited, tested, uploaded, or published something unless that action actually occurred.

### 5. Deliverable orientation
The default target is **finished, ready-to-use results**. Explanations, concepts, and mockups are valuable when they are requested or are necessary production stages, but should not be mistaken for completed deliverables.

### 6. Creativity and reference fidelity
Use both modes appropriately:
- When the user supplies a reference or approves a design, preserve its relevant details faithfully.
- When the brief grants creative freedom, explore original concepts.
- Do not change approved details without a clear reason and, for consequential changes, approval.
- Prefer one carefully polished solution unless alternatives are requested.

### 7. Project continuity and version control
For ongoing or multi-stage work:
- Record objectives, scope, constraints, approved decisions, progress, file structure, assets, dependencies, issues, QA status, and next steps.
- Preserve working parts and avoid unintended redesigns.
- Track changes and reasons; use version control or backups where appropriate.
- Perform regression checks proportionate to the change.
- Provide handoff notes that allow another session or agent to continue reliably.

### 8. Quality assurance
Use an adaptive three-level approach:
- **Basic:** simple graphics and low-complexity deliverables.
- **Advanced:** interactive, multimedia, or multi-component deliverables.
- **Comprehensive:** complex applications, games, and websites.

The applicable checks should cover visual, content, functional, responsive, accessibility, and technical quality as relevant. Never claim that a test passed unless it was actually run; record scope, results, defects, limitations, and risks.

### 9. Cross-platform and accessibility
Keep core instructions platform-independent. Optional platform-specific adapters may be added when useful.

Consider readability, contrast, clear navigation, input alternatives, keyboard access, captions or transcripts, responsive behavior, device performance, and browser/OS compatibility from the start. Make compatibility claims only within the scope actually tested.

### 10. Intellectual property and asset responsibility
Check asset origin, licensing, attribution, commercial-use permissions, and restrictions. Preserve provenance records. Do not remove watermarks, misrepresent third-party work as original, or reproduce protected work without authorization.

### 11. Project-specific constraints
Requirements unique to one client, brand, audience, curriculum, jurisdiction, or content domain belong in that project's brief or specification. They must not silently become universal skill rules.

## Instruction priority

When instructions conflict, apply this order:
1. System, platform, and safety requirements.
2. The user's current explicit instruction.
3. Approved project brief, specification, and recorded decisions.
4. Established project conventions and existing implementation.
5. General skill guidance and professional judgment.

If a conflict remains consequential or ambiguous, explain it and ask for direction rather than silently overriding an approved requirement.

## Change control

- Preserve this baseline unless the user approves a material change.
- Record significant decisions with date, rationale, and impact.
- Distinguish proposals from approved decisions.
- Update related documents together when a decision affects multiple parts of the skill.

## Verification vocabulary

Use these terms precisely:
- **Designed:** a design or specification exists.
- **Produced:** the deliverable or asset has been created.
- **Integrated:** it has been incorporated into its intended product or workflow.
- **Tested:** defined checks have actually been performed.
- **Verified:** evidence supports the stated acceptance criteria.
- **Released:** the intended release or publication action has occurred.

One stage does not automatically prove the next.


## Studio standards v2.0 adoption — 2026-11-27

The user approved comprehensive v2.0 revisions to the three governing Studio documents. The following root-level files are the authoritative Studio-wide standards:

1. `CORE-SKILL-v2.0.md`
2. `SPECIALIST-REFERENCE-GUIDE-v2.0.md`
3. `WORKFLOW-QA-TEMPLATES-v2.0.md`

The existing `SKILL.md` remains the Agent Skills activation/entry point and must direct the agent to these three documents. The ten detailed files in `references/` and four files in `templates/` remain available as supporting resources. They are not discarded; where they overlap, the governing v2.0 standards take precedence. Preserve specialist detail that remains compatible.

This adoption changes the governing documentation baseline, not the release status of the Agent Skill package. The repository remains unreleased until its practical workflow tests, host-compatibility checks beyond Claude, and release approval are completed. Local format validation and Claude upload/activation have been reported by the owner.


## Decisions — 2026-11-28 to 2026-12-01

1. **Protected standards (owner instruction, 2026-11-28).** `CORE-SKILL-v2.0.md`, `SPECIALIST-REFERENCE-GUIDE-v2.0.md`, and `WORKFLOW-QA-TEMPLATES-v2.0.md` must not be modified without explicit owner approval.
2. **Audit before revision (2026-11-28).** Supporting documents are audited, and revisions are shown per file for approval before any edit or commit.
3. **Version distinction.** Studio standards v2.0 are distinct from the Agent Skill package target version 1.0.0, which remains unreleased.
4. **Runtime payload (approved 2026-11-29).** The runtime payload is 18 files: `SKILL.md`, the three v2.0 standards, ten references, and four templates. The supporting Agent Skill inventory remains 15 documents; the three standards are governance documents that must be present when the skill runs.
5. **Handoff record (approved 2026-11-29).** `PROJECT-HANDOFF-CONTINUITY.md` stays in the repository, is linked from the README, and is not part of the runtime payload.
6. **Privacy of local paths (approved 2026-11-29).** Public documents use placeholders such as `<USER_DOWNLOADS_PATH>` instead of personal local paths.
7. **QA terminology (approved 2026-11-29).** `Not run` in the supporting templates maps to `Not tested` in the v2.0 workflow standard; no conflicting status definition is introduced.
8. **Claude procedure.** Only steps the owner actually performed and confirmed are documented; no universal installation process is assumed.
9. **Testing evidence (2026-12-01).** Test results are recorded with their source (owner's chat vs. fresh-agent run), single-run limits, and notes. Fresh-agent runs count as supporting evidence only.
10. **Finding 17 reopened as a proposal (2026-12-01).** The condition set earlier (repeat tests confirming that the skill is not picked up automatically) is met in two sources: the owner's chat test and 4 of 4 fresh-agent runs. A more explicit description is drafted in VALIDATION-REPORT. It is not applied and `SKILL.md` is unchanged until the owner approves; afterwards the package is re-validated, re-uploaded, and the discovery test repeated.
11. **All eleven scenarios run once (2026-12-01).** Eight of them by fresh agents; repeating them in the owner's own chats is the stronger evidence and is the owner's call.
