# Changelog

All notable changes to `iasi` will be documented in this file.

## [5.8.12] - 2026-12-28

### Changed

- Synced three skills with upstream content drift since 5.8.11: `domain-modeling` (new "Qualify generic nouns" section — qualify a generic noun with the concept that owns it when it would mean two things in one context), `grilling` (the closing line now also requires "every fact looked up" before the session is done), and `improve-codebase-architecture` (dropped `securityLevel: "loose"` from the mermaid init in HTML-REPORT.md, and unified skill references from `/codebase-design` to `codebase-design` in both SKILL.md and HTML-REPORT.md).
- Bumped the published plugin version metadata to `5.8.12` in both the plugin manifest and marketplace entry.

## [5.8.11] - 2026-12-12

### Changed

- Migrated `commands/goal-driven.prompt.md` into a manual-only skill at `skills/goal-driven/SKILL.md` with `disable-model-invocation: true` so it no longer consumes `<available_skills>` prompt budget while remaining invocable via `/goal-driven`.
- Registered `goal-driven` as a local Level II skill (`local: ["goal-driven"]`) in `skills/.your-skill-collection.json` so `update.sh` skips it during upstream syncs.
- Removed the now-empty `commands/` directory and `"commands"` field from `plugin.json`, and updated root/plugin READMEs accordingly.
- Bumped the published plugin version metadata to `5.8.11` in both the plugin manifest and marketplace entry.

## [5.8.10] - 2026-12-08

### Changed

- Synced three skills with upstream content drift since 5.8.9: `domain-modeling` ("single context" now reads "single bounded context, in the DDD sense", linked to Martin Fowler's BoundedContext article), `grilling` (removed the note that a running fact-finding sub-agent only blocks the questions downstream of it — decisions are stated right after the facts rule now), and `retro` (step 1 now reads "style guide to steering files").
- Bumped the published plugin version metadata to `5.8.10` in both the plugin manifest and marketplace entry.

## [5.8.9] - 2026-12-04

### Changed

- Synced the `improve-codebase-architecture` skill (the only one with upstream content drift since 5.8.8): the grilling loop step now calls the Skill tool twice — for `grilling` and `domain-modeling` together — once the user picks a candidate, instead of invoking `domain-modeling` as a separate follow-up call to keep the domain model current.
- Bumped the published plugin version metadata to `5.8.9` in both the plugin manifest and marketplace entry.

## [5.8.8] - 2026-11-30

### Changed

- Adapted the skill sync configuration to the new `iasiv5/skills` repository layout: the upstream moved every skill from root-level directories into a `skills/` subdirectory (commit `df8a7a8`, 479-file rename), so all nine `subdir` entries in `.your-skill-collection.json` now point at `skills/<name>`. Before the fix, `update.sh` skipped every skill with "子目录不存在" and still exited 0.
- Synced the `domain-modeling` skill (the only one with upstream content drift since 5.8.7): ADR-FORMAT.md drops the optional Status frontmatter suggestion and adds a "When a decision changes" section — when code moves on from an ADR, write a new ADR, list the old approach under Considered Options, and delete the old ADR.
- Hardened `update.sh`: any failed skill now makes the run exit non-zero (previously the ✗ lines were printed but the script still exited 0), and the header comment describes the `skills/<name>` upstream layout.
- Corrected the README wording in both the marketplace root and the plugin page: `writing-plans` and `handoff` are upstream-synced like the other seven skills (their `agents/interface.yaml` host adaptations landed upstream long ago), no longer described as "locally adapted".
- Bumped the published plugin version metadata to `5.8.8` in both the plugin manifest and marketplace entry.

## [5.8.7] - 2026-11-26

### Changed

- Synced the `domain-modeling` skill: glossary entry definitions now bold other glossary terms they reference (e.g. an `Invoice` definition mentions an **Order** and its **Customer**), and the format rules gained a matching guideline on bolding cross-referenced terms inside a definition.
- Updated the `writing-plans` skill: the plan-quality criteria now require every code block that lands in the repository to be a self-contained unit — append-style blocks end on a complete statement, replace-style blocks give the original text being replaced right next to the replacement, and fixtures the block depends on (fixed clock, injection, imports) are written into the block itself, so copying the code alone is enough to run it.
- Extended the `writing-plans` self-review reference with two blocking checks — repo-state assertions must carry verification evidence (command output or `file:line`), and each code block must run when copied on its own — plus two matching final-checklist items.
- Bumped the published plugin version metadata to `5.8.7` in both the plugin manifest and marketplace entry.

## [5.8.6] - 2026-11-12

### Changed

- Unified the skill sync upstream: repointed the seven upstream-synced skills (`grill-with-docs`, `writing-for-agents`, `improve-codebase-architecture`, `retro`, `grilling`, `domain-modeling`, `codebase-design`) in `.your-skill-collection.json` from `mattpocock/skills` to their same-named top-level directories in `iasiv5/skills`, so `update.sh` now syncs every skill from a single upstream.
- Updated the `update.sh` header comment and the ATTRIBUTIONS sync note to describe the single-upstream setup; the original-author credits and MIT license notice for `mattpocock/skills` are unchanged.
- Bumped the published plugin version metadata to `5.8.6` in both the plugin manifest and marketplace entry.

## [5.8.5] - 2026-11-11

### Changed

- Synced the `handoff` skill from `iasiv5/skills` (v1.3.1): its front matter now sets `disable-model-invocation: true`, so it is manual-only (Level II) and no longer auto-loads on handoff-related requests.
- Set `handoff` to `level: 2` in `.your-skill-collection.json` so the registry matches its front matter.
- Updated the plugin README's auto-load note to move `handoff` to the manual-only list.
- Bumped the published plugin version metadata to `5.8.5` in both the plugin manifest and marketplace entry.

## [5.8.4] - 2026-11-10

### Removed

- Removed the `brainstorming` skill and its bundled prompts, references, adapter, and attribution.

### Changed

- Updated `writing-plans` fallback routing to use `grill-with-docs` or clarify missing requirements.
- Updated plugin and marketplace metadata, documentation, and sync configuration to reflect nine skills (two locally adapted and seven upstream-synced).
- Bumped the published plugin version metadata to `5.8.4` in both the plugin manifest and marketplace entry.

## [5.8.3] - 2026-11-02

### Changed

- Synced the `brainstorming` skill from `iasiv5/skills` (v1.0.5) and restored `disable-model-invocation: true` in its front matter, so it is manual-only (Level II) again. This reverses the automatic-invocation restoration shipped in 5.8.1. The design-document path priority in the skill now reads `docs/specs/<topic>.md`.
- Set `brainstorming` to `level: 2` in `.your-skill-collection.json` so the registry matches its front matter.
- Corrected the plugin README's auto-load note: `writing-plans`, `handoff`, `writing-for-agents`, `grilling`, `domain-modeling`, and `codebase-design` auto-load (Level I), while `brainstorming`, `grill-with-docs`, `improve-codebase-architecture`, and `retro` are manual-only (Level II).
- Corrected the `update.sh` header comment: each skill entry's `repo` is its sync source, and `brainstorming`, `writing-plans`, and `handoff` are synced from `iasiv5/skills` because the `local` list is empty.
- Bumped the published plugin version metadata to `5.8.3` in both the plugin manifest and marketplace entry.

## [5.8.2] - 2026-10-29

### Changed

- Clarified sub-agent dispatch wording in three skills to state that spawned sub-agents get a fresh context window:
  - `codebase-design`: the design-it-twice sub-agents (`DESIGN-IT-TWICE.md`).
  - `grilling`: the frontier fact-finding sub-agent.
  - `improve-codebase-architecture`: the codebase-walk sub-agent.
- Bumped the published plugin version metadata to `5.8.2` in both the plugin manifest and marketplace entry.

## [5.8.1] - 2026-10-16

### Removed

- Removed the `cleanup` skill (skill directory, references, test prompts, and registry entries), shrinking the plugin from 11 to 10 skills (3 locally adapted + 7 upstream-synced); updated both READMEs, the plugin description and keywords, and the `update.sh` header comment accordingly.

### Changed

- Restored automatic model invocation for the `brainstorming` skill by dropping its `disable-model-invocation: true` front-matter flag.
- Restructured `.your-skill-collection.json` with tiered metadata: added `levels` (Level I auto-invocable / Level II manual-only) and `phases` (IPDD stages `ipdd-1`/`ipdd-2`/`ipdd-3`, plus `misc` and `sub`) dictionaries, and annotated every skill entry with `level`, `phase`, and where applicable `invokes` and `note`; the `local` registry list was emptied after the `cleanup` removal.
- Bumped the published plugin version metadata to `5.8.1` in both the plugin manifest and marketplace entry.

## [5.8.0] - 2026-10-15

### Added

- Synced two upstream skills from `mattpocock/skills`: `retro` and `writing-for-agents`.

### Removed

- Removed the `ask-pro-max` and `plan-pro-max` custom agent modes.

### Changed

- Updated plugin and marketplace documentation and metadata to reflect 11 skills and no custom agents.
- Bumped the plugin version to `5.8.0` in both the plugin manifest and marketplace entry.

## [5.7.5] - 2026-10-08

### Changed

- Renamed the domain terminology document convention from `CONTEXT.md` to `GLOSSARY.md` across multiple skills:
  - `domain-modeling`: renamed reference document `CONTEXT-FORMAT.md` to `GLOSSARY-FORMAT.md`, updated skill prompt, description, and cross-references to use `GLOSSARY.md`.
  - `codebase-design`: updated references in `DESIGN-IT-TWICE.md` from `CONTEXT.md` to `GLOSSARY.md`.
  - `improve-codebase-architecture`: updated domain dictionary references and file citations to `GLOSSARY.md`.
- Updated the `grilling` skill with upstream prompt improvements: clarified question phrasing so that answering "yes" accepts the recommended answer.
- Bumped the published plugin version metadata to `5.7.5` in both the plugin manifest and marketplace entry.

## [5.7.4] - 2026-08-24

### Changed

- Normalized punctuation across the `codebase-design`, `domain-modeling`, and `improve-codebase-architecture` skills (including their sub-documents `DEEPENING.md`, `DESIGN-IT-TWICE.md`, `ADR-FORMAT.md`, `CONTEXT-FORMAT.md`, and `HTML-REPORT.md`): replaced em-dash clauses with colons, semicolons, or commas.
- Expanded the `grilling` skill's round-format template to show multiple questions per round, each with its recommended answer separated by a horizontal rule.
- Bumped the published plugin version metadata to `5.7.4` in both the plugin manifest and marketplace entry.

## [5.7.3] - 2026-08-18

### Changed

- De-slash-commanded cross-skill invocations in the `grill-with-docs` and `improve-codebase-architecture` skills. Replaced phrasing like "run the `/grilling` skill" with "call the Skill tool with \"grilling\"", so skill-to-skill references no longer read as user-facing slash commands.
- Rewrote the `domain-modeling` skill's description to trigger on concrete artifacts — discussing codebase terminology, writing or editing `CONTEXT.md`, or recording or editing an ADR — instead of the vaguer "ubiquitous language" phrasing.
- Normalized punctuation in the `grilling` skill body, replacing em-dash clauses with colons and semicolons.
- Bumped the published plugin version metadata to `5.7.3` in both the plugin manifest and marketplace entry.

## [5.7.2] - 2026-08-07

### Changed

- Genericized sub-agent spawning guidance in the `codebase-design` and `improve-codebase-architecture` skills. Replaced tool-specific references to "the Agent tool" and `subagent_type=Explore` with runtime-agnostic "spawn a sub-agent" phrasing, so the skills read identically across agent runtimes rather than being tied to one tool's API.
- Bumped the published plugin version metadata to `5.7.2` in both the plugin manifest and marketplace entry.

## [5.7.1] - 2026-08-06

### Changed

- Reworked the `grilling` skill from a one-question-at-a-time interview into a design-tree, round-based interrogation model. Each round now asks the full **frontier** — every decision whose prerequisites are already settled — as a numbered set of questions, each with a recommended answer; after the user's answers the frontier is recomputed so questions that depend on still-open decisions roll to a later round. Environment facts are looked up by dispatched sub-agents, so an in-flight lookup only blocks its own downstream questions rather than the rest of the frontier. The session ends when the frontier is empty. ([38befd6](https://github.com/iasiv5/m/commit/38befd64c1eda64570f4c4ccd8e35373ce5c979f))
- Synced the `Grilling` agent's short description to "Stress-test thinking a round of questions at a time" to match the new round-based model.
- Bumped the published plugin version metadata to `5.7.1` in both the plugin manifest and marketplace entry.

## [5.7.0] - 2026-08-04

### Changed

- Replaced the `/ask-pro-max` command prompt with `/goal-driven`, a pure assembler that turns a user-supplied goal and verifiable criteria into a deployable Goal-Driven master/subagent prompt (verifiability gate included; the assembler itself does not run the loop).
- Bumped the published plugin version metadata to `5.7.0` in both the plugin manifest and marketplace entry.

### Removed

- Removed the `/ask-pro-max` command prompt. The `Ask Pro Max` custom agent is unchanged and remains available in the agent mode selector.

## [5.6.2] - 2026-07-06

### Added

- Synced five upstream mattpocock skills into `skills/`: `grilling`, `codebase-design`, `domain-modeling`, `grill-with-docs`, and `improve-codebase-architecture`.
- Added `skills/.your-skill-collection.json` and `skills/update.sh` to keep upstream skill sync reproducible.
- Added benchmark assets for local planning skills: `test-prompts.json` and `results.tsv` under `brainstorming` and `writing-plans`.

### Changed

- Updated `brainstorming` and `writing-plans` skill prompts/rules to improve mixed-intent routing, design-path coverage, and self-review constraints.
- Refreshed plugin and marketplace documentation to match the current published asset inventory.

## [5.6.1] - 2026-07-03

### Changed

- Extended the published `cleanup` skill with conservative repository-rule governance auditing, including safe auto-fix vs. user-decision boundaries.
- Added a GitHub Copilot-specific cleanup governance reference and updated cleanup reference matrices for instruction entrypoints, published asset lists, dead references, and metadata consistency.
- Bumped the published plugin version metadata to `5.6.1`.

## [5.6.0] - 2026-05-18

### Added

- Added the published `cleanup` skill for end-of-task long-term knowledge cleanup and repository-scoped knowledge reconciliation.

### Changed

- Defined `cleanup` as a conservative, final-state knowledge-synchronization skill that stays separate from `handoff` and normal in-flight document updates.
- Updated plugin documentation, marketplace documentation, plugin metadata, and marketplace metadata so they reflect two published agents, four published skills, and one reusable command prompt.
- Bumped the published plugin version metadata to `5.6.0` in both the plugin manifest and marketplace entry.

## [5.5.0] - 2026-05-16

### Added

- Published the `plan-pro-max` custom agent as a user-invocable design-first planning mode.

### Changed

- Reworked `plan-pro-max` from the stock Plan agent body into a design-first workflow with explicit design approval, one-question-at-a-time clarification, option comparison, strongest-counterargument checks, and post-approval implementation planning.
- Updated plugin documentation, marketplace documentation, plugin metadata, and marketplace metadata so they reflect two published agents, three published skills, and one reusable command prompt.
- Bumped the published plugin version metadata to `5.5.0` in both the plugin manifest and marketplace entry.

## [5.4.0] - 2026-05-15

### Removed

- Removed the published `code-review` skill and its bundled review reference files from the plugin package.

### Changed

- Updated plugin metadata, marketplace metadata, README inventories, and installation guidance so they reflect three published skills and one reusable command prompt.
- Bumped the published plugin version metadata to `5.4.0` in both the plugin manifest and marketplace entry.

## [5.3.0] - 2026-05-15

### Added

- Added the published `brainstorming` skill for manual-first requirement clarification and design document generation.
- Added the published `writing-plans` skill for turning approved designs or clear requirements into executable implementation plans.

### Changed

- Adapted the new planning skills for GitHub Copilot packaging with Chinese-first prompts, local interface metadata, and lightweight `references/` templates.
- Explicitly excluded the Superpowers Visual Companion runtime assets and downstream execution/branch-finishing skills from this first published planning workflow.
- Updated plugin metadata, marketplace entry, README inventories, and installation guidance so they reflect four published skills and one reusable command prompt.
- Bumped the published plugin version metadata to `5.3.0` in both the plugin manifest and marketplace entry.

## [5.2.1] - 2026-05-14

### Changed

- Switched the published `handoff` skill to a bilingual Chinese-English fixed output skeleton while keeping handoff body content Chinese-first by default.
- Bumped the published plugin version metadata to `5.2.1` in both the plugin manifest and marketplace entry.

## [5.2.0] - 2026-05-14

### Changed

- Localized the published `handoff` skill body and output skeleton into Chinese while keeping the single-file structure and conservative routing boundary.
- Bumped the published plugin version metadata to `5.2.0` in both the plugin manifest and marketplace entry.

## [5.1.0] - 2026-05-14

### Added

- Added the published `handoff` skill for evidence-backed new-chat handoff summaries.

### Removed

- Removed the published `handoff` command prompt in favor of the `handoff` skill.

### Changed

- Updated marketplace metadata, plugin metadata, and installation documentation to use the new plugin name consistently.

## [5.0.0] - 2026-05-14

### Changed

- Renamed the published plugin to `iasi`.
- Updated marketplace metadata, plugin metadata, and installation documentation to use the new plugin name consistently.
