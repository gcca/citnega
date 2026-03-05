---
description: Initialize the Feature (F) tracking system in any project
---

# Initialize Feature (F) System

Set up a lightweight feature tracking system in the current project. Creates directory structure, index, templates, slash commands, and AGENTS.md conventions.

## Argument

Optional project description or notes: `$ARGUMENTS`

## Before Starting

1. Identify the **project root** — this is the current working directory
2. Check if an F system already exists by looking for `docs/features/FEATURE_INDEX.md`
   - If it exists, report what's already set up and ask what to regenerate
   - If it doesn't exist, proceed with full setup

## Step 1: Infer Project Context

Before creating files, gather context to make the F system project-aware:

1. Read `AGENTS.md` if it exists — note the project name, key conventions, commit style
2. Check `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, or similar for project name
3. Look at recent git log for commit message style (e.g., `F-XXX:`, `feat:`, conventional commits)
4. Note the primary language and any existing docs structure

Use this context to customize:
- The FEATURE_INDEX.md header (project name instead of generic)
- The F template examples (relevant to the project's domain)
- Commit message format (match existing conventions, default to `F-XXX: description`)

5. **Changelog**: Ask the user: "Set up CHANGELOG.md with Keep a Changelog format and semantic versioning? (Y/n)"
   - Default: Yes (on by default)
   - If `CHANGELOG.md` already exists, report it and skip changelog creation
   - If the user opts out, skip Step 3b, omit the changelog step from f8-close, and omit the changelog section from AGENTS.md

## Step 2: Create Directory Structure

```bash
mkdir -p docs/features/archive
mkdir -p .agents/commands
```

## Step 3: Create FEATURE_INDEX.md

Create `docs/features/FEATURE_INDEX.md`:

````markdown
# Feature Index

Planned features and improvements for {project_name}.

See `AGENTS.md` for F lifecycle stages and management guidelines.

## Active Features

| F | Title | Status | Effort | Priority |
|----|-------|--------|--------|----------|
| - | - | - | - | No active features yet |

## Completed

| F | Title | Completed | Notes |
|----|-------|-----------|-------|
| - | - | - | No completed features yet |

## Deferred / Closed

| F | Title | Status | Notes |
|----|-------|--------|-------|
| - | - | - | No deferred features yet |

## Backlog

Low-priority or blocked items. Promote to Active when ready to design.

| F | Title | Notes |
|----|-------|-------|
| - | - | No backlog items yet |
````

## Step 3b: Create CHANGELOG.md (if changelog enabled)

If the user opted in (or accepted the default), create `CHANGELOG.md` in the project root:

````markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
````

**Notes:**
- If `CHANGELOG.md` already exists, skip this step and report that it was found
- The `[Unreleased]` section starts empty — subsections (Added, Changed, Fixed, Removed) are created by `/f8-close` as entries are made
- **For Python projects with `pyproject.toml`**: Users can optionally add `setuptools-scm` for git-tag-based versioning (`setuptools-scm>=8.0` in `build-system.requires`, `[tool.setuptools_scm]` section). This is ecosystem-specific and NOT done automatically — just mention it for awareness.

## Step 4: Create Feature Template

Create `docs/features/FEATURE_TEMPLATE.md`:

````markdown
# F-XXX: Title

**Status:** Open
**Impact:** Brief description of what this enables

## Problem

What we're solving and why it matters.

## Solution

How to implement it. Be specific about approach.

## Files to Create/Modify

| File | Action | Purpose |
|------|--------|---------|
| `path/to/file` | CREATE / MODIFY | What and why |

## Verification

How to test that it works. Concrete steps.

## Related

- Links to related Fs, docs, or issues
````

## Step 5: Create Project-Local Slash Commands

Create the following command files in `.agents/commands/`:

### `.agents/commands/f8-new.md`

````markdown
# Generate New Feature

Generate a new F file and incorporate it into the index.

## Argument

Title or description of the feature: `$ARGUMENTS`

## Steps

### 1. Determine the next F number

- Access `docs/features/FEATURE_INDEX.md`
- Identify the highest F number from the Active, Completed, Deferred, and Backlog sections
- Compute next number as highest + 1 (begin with 1 if no Fs are present)
- Apply 3-digit padding: F-001, F-002, and so on.

### 2. Parse the argument

- Derive a title from `$ARGUMENTS`
- Should no argument be supplied, query the user for a title and concise description
- Produce a filename-safe slug from the title utilizing UPPER_SNAKE_CASE

### 3. Create the F file

- Duplicate the structure from `docs/features/FEATURE_TEMPLATE.md`
- Filename: `docs/features/F-{number}_{SLUG}.md`
- Populate: F number, title, Status: Open
- Should the user supply sufficient context, populate the Problem and Solution sections
- Otherwise retain placeholders for user completion

### 4. Update FEATURE_INDEX.md

- Insert a row into the **Active Features** table
- Incorporate: F number, title, status (Open), effort (if known), priority (if known)

### 5. Report

Display the generated F including its number, file path, and the sections requiring completion.
Do NOT commit — the user will supply details initially.
````

### `.agents/commands/f8-refine.md`

````markdown
---
description: Refine any F-enabled project - overview, F history, recent activity
allowed-tools: Task, Read, Glob, Grep
---

# Refine Project

General-purpose project refinement command for any project utilizing the F system. Leverages parallel subagents to swiftly assemble context.

## Step 1: Launch Parallel Subagents

Initiate these THREE subagents CONCURRENTLY (via a single message containing multiple Task tool calls):

### Agent 1: Project Overview

Investigate the project root to comprehend the project's nature and operation:

1. **Review essential documentation** — `AGENTS.md`, `README.md`, any top-level documentation
2. **Examine directory structure** — Utilize Glob for top-level files and significant subdirectories
3. **Determine tech stack** — Recognize languages, frameworks, build tools from configuration files (`package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `Makefile`, etc.)
4. **Identify gotchas** — Record any warnings, limitations, or subtle conventions from AGENTS.md

Return: project name, purpose, tech stack, directory layout, key gotchas.

### Agent 2: F History

Investigate the feature system to grasp accomplishments and future plans:

1. **Review index** — `docs/features/FEATURE_INDEX.md`
2. **Active Fs** — Examine each active F file (non-Complete status)
3. **Archived Fs** — Catalog files in `docs/features/archive/` to comprehend accomplished work
4. **Recent F commits** — Query git log for commits aligning with `F-` pattern (last 20)

Return: active Fs table, count of archived Fs, recent F commit summary.

### Agent 3: Recent Activity

Investigate recent development activity to assess current progress:

1. **Recent commits** — Last 15 commits including messages
2. **Modified files** — Files altered in the last 5 commits
3. **Branch context** — Current branch name and distance ahead of main
4. **Uncommitted work** — Inspect git status for staged/unstaged modifications

Return: recent commit summary, files in flux, branch status, open work.

## Step 2: Synthesize Results

Integrate all agent outputs into one unified briefing:

### Project Overview
- Name, purpose, tech stack (from Agent 1)
- Key gotchas or constraints

### F Status
- Active features table (from Agent 2)
- Archived count and notable completions

### Recent Activity
- What's been happening (from Agent 3)
- Current branch and open work

### Quick Reference

| Item | Value |
|------|-------|
| **Project** | {name} |
| **Branch** | {current branch} |
| **Active Fs** | {count} |
| **Recent focus** | {summary of last few commits} |

## Working Directory

Employ the current working directory as the project root.
````

### `.agents/commands/f8-status.md`

````markdown
# Feature Status Report

Produce a current summary of active feature items.

## Fast Path vs Full Grooming

**Select the appropriate path according to conversation context:**

### Fast Path (display the table only)
Apply this when you possess **confidence that the index remains current** — for instance:
- You have managed Fs during this session (closing, creating, updating)
- A complete grooming pass occurred recently
- The user requested a simple "print the status"

Merely read `docs/features/FEATURE_INDEX.md` along with each active F file, then present the table.

### Full Grooming (initial invocation or uncertain state)
Utilize this when you lack **context on the present state**:
- Commencement of a fresh conversation
- No prior interaction with any Fs
- The user specifically requests a grooming verification

Execute these maintenance verifications:

#### 1. Status Sync Check
- Examine each active F file and contrast its `**Status:**` line against the index
- Upon detecting discrepancy, revise the index to align with the file (file serves as source of truth)
- Document any discrepancies identified and resolved

#### 2. Archive Check
- Search for F files in `docs/features/` (excluding archive/) possessing status: Complete, Deferred, or Closed
- For every such F yet to be archived:
  - Relocate to `docs/features/archive/`
  - Confirm placement in the suitable index section
- Document any files archived

#### 3. Orphan Check
- Verify whether any Fs listed in the index lack matching files
- Verify whether any F files exist absent from the index
- Document any orphans discovered

## Output

Structure the output as a markdown table:

    ## Active Features

    | F | Title | Status | Effort | Description |
    |----|-------|--------|--------|-------------|
    | F-XXX | Title here | Status | Effort | Brief description |

    **Total:** X active items (Y design, Z open, W in progress)

Should full grooming occur and modifications result, prefix with a grooming report.

## Notes

- Maintain descriptions brief (< 60 chars when feasible)
- Incorporate a count summary at the conclusion
````

### `.agents/commands/f8-close.md`

````markdown
# Close or Complete a Feature

Mark an F as complete (or closed/deferred), relocate the file to archive, and refresh the index.

## Argument

The argument must include:
- **F number** (generally required): e.g. `1` or `F-001`
- **Disposition** (optional): `complete` (default), `closed`, or `deferred`
- **Notes** (optional): supplementary context

Examples:
- `/f8-close 1` — designate F-001 as Complete
- `/f8-close 2 deferred blocked on X` — designate F-002 as Deferred
- `/f8-close 3 closed superseded by F-005` — designate F-003 as Closed
- `/f8-close` (absent args) — deduce from conversation context

Parse the argument: `$ARGUMENTS`

## Inferring the F

Absent an F number, deduce via conversation context:
- Examine the F most recently referenced or developed
- When precisely one F appears evident, adopt it and indicate the selection
- When ambiguous, inquire with the user

## Steps

### 1. Locate and read the F file

- Utilize Glob for `docs/features/F-{number}_*.md`
- Read to retrieve title, current status
- Should it be archived already or absent, notify and terminate

### 2. Refresh the F file

- Assign `**Status:**` to `Complete`, `Closed`, or `Deferred`
- For Complete: insert `**Completed:** {today YYYY-MM-DD}` following Status
- For Closed/Deferred: insert `**Closed:** {today}` should it be missing

### 3. Refresh FEATURE_INDEX.md

- Access `docs/features/FEATURE_INDEX.md`
- Eliminate the F's row from the **Active Features** table
- Incorporate into the suitable section:
  - **Complete** → insert at top of `## Completed` table including date and notes
  - **Closed/Deferred** → insert at top of `## Deferred / Closed` table including status and notes

### 4. Refresh CHANGELOG.md (Complete only)

- Restricted to `complete` disposition (bypass for closed/deferred)
- Access `CHANGELOG.md`
- Insert an entry beneath `## [Unreleased]` in the fitting subsection:
  - Should the F introduce new functionality → `### Added`
  - Should the F alter existing behavior → `### Changed`
  - Should the F resolve a bug → `### Fixed`
  - Should the F eliminate something → `### Removed`
- Compose a succinct changelog entry referencing the F number in parentheses at conclusion, e.g.: `- Add widget caching for faster load times (F-003)`
- Should the subsection be absent under `[Unreleased]`, establish it
- Should `CHANGELOG.md` be absent, bypass this step

### 5. Archive the file

- Transfer F file to `docs/features/archive/`

### 6. Commit

Execute a single atomic commit encompassing all modifications tied to this F:
- Inspect `git status` for uncommitted modifications linked to the F implementation (code files altered in this session)
- Stage implementation files, the archived F, original F path deletion, `FEATURE_INDEX.md`, and `CHANGELOG.md` (if refreshed)
- Commit employing message: `F-{number}: {title}`

### 7. Summary

Report:
- F number and title
- Disposition (Complete / Closed / Deferred)
- Status refreshed in F file
- Relocated from Active to suitable index section
- Changelog refreshed (if complete disposition)
- Archived to `docs/features/archive/`
- Committed: {short hash}
````

### `.agents/commands/f8-deep.md`

````markdown
---
description: Deep parallel analysis — spawn multiple agents to explore a hard problem from different angles, then synthesize
allowed-tools: Task, Read, Glob, Grep
---

# Deep Analysis

Concurrent exploration of a complex problem across multiple perspectives, drawing from test-time compute scaling principles. Employ when encountering obstacles, when the issue warrants varied viewpoints due to complexity, or when substantial analytical capacity is required.

## Argument

Problem description or context: `$ARGUMENTS`

## Phase 1: Understand the Problem

1. **Analyze the argument** — identify the user's obstacle and objective
2. **Compile context** — review prior conversation for attempts or discussions
3. **Verify active F** — should a pertinent F file exist, examine it for design context
4. **Quick codebase scan** — perform targeted search for relevant code regions (key files, architecture, limitations). Maintain brevity — the agents will conduct in-depth investigation.

## Phase 2: Design the Exploration

Based on the problem, design **4 exploration angles**. These are NOT redundant — each agent gets a **distinct lens** on the problem.

**Before launching, check orthogonality:** Would two of these angles likely explore the same code paths and reach similar conclusions? If so, reframe one to ensure genuine diversity.

**How to choose angles — infer from the problem type:**

For **performance optimization**:
- Algorithmic: Can the approach itself be fundamentally different?
- Structural: Can the data layout, schema, or architecture reduce work?
- Incremental: Can we avoid redoing work (caching, materialization, deltas)?
- Environmental: Are we fighting the platform? (query patterns, Python GIL, network topology)

For **architecture/design decisions**:
- Simplicity: What's the minimal viable approach?
- Scalability: What happens at 10x/100x current load?
- Precedent: How do similar systems/libraries solve this?
- Contrarian: What if the obvious approach is wrong? What's the unconventional path?

For **debugging / "why is this broken"**:
- Symptoms: Trace the failure path precisely — what's the chain of events?
- Environment: What changed? Versions, configs, data, dependencies?
- Assumptions: What are we assuming that might not be true?
- Similar: Has this pattern of failure been seen elsewhere in the codebase or in public?

For **anything else** — choose angles that maximize diversity of insight. Ask: "If these 4 experts were in a room, what different specialties would give me the most useful debate?"

**For each angle, decide:**
- What codebase areas the agent should explore (specific files, directories, patterns)
- What question the agent should answer
- How deep vs. broad the agent should go
- What existing context (if any) to seed the agent with — only what's necessary, avoid anchoring

## Phase 3: Launch Parallel Exploration

**Briefly tell the user** what angles you're exploring (2-3 words each) — then launch immediately. Don't wait for approval. Speed matters when stuck.

Launch **4 Explore agents IN PARALLEL** (single message with 4 Task tool calls). Use `model: "opus"` explicitly on each agent to ensure heavyweight reasoning. Each agent gets:

```
You are exploring a specific angle of a hard problem. Your analysis is input to a multi-agent synthesis — be precise, flag uncertainties, and show your evidence.

## Problem
{problem description}

## Your Angle
{specific lens — what you're looking for, what question you're answering}

## Where to Look (Starting Points)
{specific files, directories, or search patterns to start with}

These are entry points, not the complete scope. Follow evidence wherever it leads — if the trail points to related code outside this list, explore it.

## Key Constraint
You have read-only tools (Glob, Grep, Read). Use them liberally. If you can't verify something exists, don't claim it. Better to say "I couldn't locate a config file for X" than to guess at its name or path.

## Instructions
- Use Glob, Grep, and Read to thoroughly explore the relevant code
- Think deeply about your specific angle — don't try to solve the whole problem
- Look for evidence, patterns, constraints, and opportunities related to your angle
- Note anything surprising or that contradicts assumptions
- Be concrete — reference specific files, functions, line numbers, data flows
- If you find something important outside your angle, note it briefly but stay focused
- Before you finalize: is there evidence that contradicts your recommendation? If yes, address it directly rather than ignore it

## Output
Return a focused analysis (aim for 600-1000 words):

1. **Key findings** — specific observations with evidence. For each finding, cite the file/line or code pattern that shows it's true. Avoid vague claims like "this is slow" — show why.

2. **Implications** — what this means for the problem. For each implication, explain the logical link: if this finding is true, then we should try X because [reason].

3. **Recommendation** — your angle's proposed direction:
   - **Proposed approach:** [specific, actionable idea]
   - **Why this angle suggests it:** [link findings → recommendation]
   - **Tradeoffs:** [what you'd give up]
   - **Key assumptions:** [what has to be true for this to work]
   - **Biggest uncertainty:** [what would most change your mind]
```

## Phase 4: Verify Key Claims

Before synthesizing, two verification passes:

### Pass 1: Contradiction Detection

Scan all 4 agent reports for **opposing claims**. Examples:
- Agent A says "this runs synchronously" while Agent B says "this is async"
- Agent A says "no index on this column" while Agent C assumes an index exists
- Two agents recommend opposite directions

Flag contradictions prominently. **Prioritize verifying contradicted claims first** — these are where the highest-value corrections live.

### Pass 2: Factual Verification

**Cross-check the most important factual claims** from the agents. Agents can hallucinate file paths, function signatures, config options, or behavioral assumptions.

**What to verify:**
- **File paths and function names** — do the files/functions agents referenced actually exist? Spot-check with Glob/Grep.
- **Behavioral claims** — "this function does X" or "this config controls Y" — Read the actual code for the 2-3 most critical claims that the recommendation will hinge on.
- **Performance/complexity claims** — if an agent says "this is O(n²)" or "this query scans the full table," verify against the actual code or query plan.
- **Assumption checks** — if agents assumed something about the system (e.g., "this runs synchronously," "this table has an index on X"), verify the ones that matter most.

**How to verify:**
- Focus on the **top 3-5 claims that would change the recommendation if wrong**. Don't verify everything — verify what matters.
- Use Glob, Grep, and Read directly (no subagents — this should be fast).
- If a claim is wrong, note the correction. If it's right, move on.

**Output:** Note any corrections or confirmations. Flag anything that was wrong — this changes the synthesis.

## Phase 5: Synthesize

After verification, synthesize the agents' findings (with corrections applied) into a single analysis. This is the critical step — don't just concatenate.

**Synthesis structure:**

### 1. Agreements
Where do multiple angles converge? High-confidence insights.

### 2. Tensions
Where do angles disagree or present tradeoffs? These are the real design decisions.

### 3. Surprises
What did agents find that wasn't expected? Novel insights that change the framing.

### 4. Corrections
Any agent claims that were wrong or misleading, and what the truth is. Be transparent — this builds trust in the analysis.

### 5. Recommendation
Your synthesized recommendation. Be opinionated — rank the options, state which direction you'd go and why. Tag each element with confidence (High/Medium/Low) and a one-line justification. Include:
- **Proposed approach** — the synthesized best path forward
- **Key tradeoffs** — what you're giving up
- **Risks** — what could go wrong
- **Key assumptions** — what the recommendation depends on being true
- **First step** — the concrete next action

### 6. Assumption Check
After drafting the recommendation, note what assumptions it hinges on. Verify those specific assumptions with a quick Glob/Grep/Read check. If any fail, flag them and reassess.

### 7. If applicable: F Update
If there's an active F related to this problem, propose specific updates to the F's Solution section based on the analysis. Don't update the file — present the proposed changes for the user to approve.

## Notes

- **Agent count**: Always 4. Four distinct angles. No exceptions.
- **Agent type**: Always use `subagent_type: "Explore"` with `model: "opus"` — read-only research agents on the heaviest model.
- **Thoroughness**: Tell agents to be "very thorough" in their Task descriptions.
- **No anchoring**: Don't give agents each other's angles. They should explore independently.
- **Speed over perfection**: The user is stuck. A good-enough synthesis in 2 minutes beats a perfect one in 10. Don't over-polish the output.
````

### `.agents/commands/f8-check.md`

````markdown
# Implementation Check

Post-implementation process: commit, proofread, correct, then suggest a verification strategy.

## Argument

Optional context regarding the implementation. When vacant, derive from recent conversation and git diff.

Parse the argument: `$ARGUMENTS`

## Phase 1: Commit (approval unnecessary)

1. Execute `git status` and `git diff` to observe uncommitted modifications
2. Should uncommitted modifications exist related to the implementation:
   - Stage pertinent files
   - Commit using a brief message
3. Absent items to commit, record this and proceed

## Phase 2: Proofread (approval unnecessary)

Examine EVERY code modification from this implementation session. Employ `git diff` relative to the base commit.

For every altered file, inspect for:

**Correctness:**
- Logical errors, incorrect variable names
- Omitted edge cases (None/empty validations)
- Injection or escaping vulnerabilities
- Parameter substitution defects

**Consistency:**
- Naming conventions align with codebase
- Patterns correspond to existing code (error management, logging)

**Completeness:**
- Every code path addressed
- Config/schema modifications documented

**Cleanliness:**
- Absence of debug prints or lingering TODOs
- No extraneous modifications beyond scope
- Imports remain organized

Should issues surface:
- Resolve them without delay
- Commit corrections independently with descriptive message (e.g., `F-XXX: Proofread fixes` when operating on an F, else a straightforward descriptive message). Derive the F number from branch name or recent commits when accessible.

When clean, declare the code satisfactory.

## Phase 3: Verification Plan (user approval required)

Based on the implementation, suggest a specific verification strategy:

**Considerations:**
- Local testability (unit tests, linting, compilation)
- Requirement for manual or integration testing
- Coverage of edge cases
- Indicators confirming success

**Structure as numbered steps**, e.g.:
1. Execute unit tests to validate logic
2. Confirm output corresponds to expected format
3. Evaluate edge case: empty input
4. Validate absence of regressions in associated code

Present the plan and **await approval** prior to execution.

## Phase 4: Execute (post approval)

Carry out the verification plan sequentially, documenting outcomes.
````

## Step 6: Update Project AGENTS.md

Read the project's `AGENTS.md` (in the project root). If it doesn't exist, create it with a minimal header and the F section below.

**Check if an F section already exists** by searching for `## Feature` or `## F Management`. If found, skip this step and report that it already exists.

Otherwise, **append** the following section:

````markdown

---

## Feature (F) Management

Features are tracked in `docs/features/`. Each F has a dedicated file (`F-XXX_TITLE.md`) and is indexed in FEATURE_INDEX.md.

### F Lifecycle

| Stage | Description |
|-------|-------------|
| **Planned** | Identified but not yet designed |
| **Design** | Actively designing (exploring code, writing plan) |
| **Open** | Designed and ready for implementation |
| **In Progress** | Currently being implemented |
| **Pending Verification** | Code complete, awaiting verification |
| **Complete** | Verified working, ready to archive |
| **Deferred** | Postponed (low priority or blocked) |
| **Closed** | Won't implement (superseded or not needed) |

### Slash Commands

| Command | Purpose |
|---------|---------|
| `/f8-new` | Create a new feature |
| `/f8-refine` | Refine project - overview, F history, recent activity |
| `/f8-deep` | Deep parallel analysis — 4 agents explore a hard problem from different angles, verify claims, synthesize |
| `/f8-status` | Show active Fs with status and grooming |
| `/f8-check` | Post-implementation: commit, proofread, check |
| `/f8-close` | Complete/close an F, archive file, update index, update changelog |

### Conventions

- **F files**: `docs/features/F-XXX_TITLE.md` (XXX = zero-padded number)
- **Commit format**: `F-XXX: Brief description`
- **Numbering**: Next number = highest across all index sections + 1
- **Source of truth**: F file status > index (if discrepancy, file wins)
- **Archive**: Completed Fs move to `docs/features/archive/`

### Managing the Index

The FEATURE_INDEX.md file has four sections:

1. **Active Features** — All non-complete Fs, sorted by F number
2. **Completed** — Completed Fs, newest first
3. **Deferred / Closed** — Items that won't be done
4. **Backlog** — Low-priority or blocked items parked for later

### Inline Annotations (`%%`)

Lines starting with `%%` in any file are **inline annotations from the user**. When you encounter them:
- Treat each `%%` annotation as a direct instruction — answer questions, develop further, provide feedback, or make changes as requested
- Address **every** `%%` annotation in the file; do not skip any
- After acting on an annotation, remove the `%%` line from the file
- If an annotation is ambiguous, ask for clarification before acting

This enables a precise review workflow: the engineer annotates F files or plan docs directly in the editor, then asks Agents to address all annotations — tighter than conversational back-and-forth for complex designs.

### Changelog

- **Format**: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) with [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
- **Updated by**: `/f8-close` (complete disposition only) adds entries under `[Unreleased]`
- **F references**: Entries end with `(F-XXX)` for traceability
- **Subsections**: Added, Changed, Fixed, Removed
- **Releasing**: Rename `[Unreleased]` to `[X.Y.Z] - YYYY-MM-DD`, add fresh `[Unreleased]` header
````

**If changelog was NOT enabled**, omit the `### Changelog` subsection entirely and use the original `/f8-close` description (without "update changelog").

## Step 7: Summary

Report what was created:

    ## F System Initialized

    ### Files Created
    - `docs/features/FEATURE_INDEX.md` — Feature index
    - `docs/features/FEATURE_TEMPLATE.md` — F file template
    - `docs/features/archive/` — Archive directory
    - `CHANGELOG.md` — Changelog (if enabled)
    - `.agents/commands/f8-new.md` — Create new F
    - `.agents/commands/f8-refine.md` — Project refinement
    - `.agents/commands/f8-deep.md` — Deep parallel analysis (4 agents + verify + synthesize)
    - `.agents/commands/f8-status.md` — Status and grooming
    - `.agents/commands/f8-check.md` — Implementation check
    - `.agents/commands/f8-close.md` — Close and archive F (with changelog update)
    - `AGENTS.md` — Updated with F conventions

    ### Next Steps
    1. Run `/f8-new` to create your first feature
    2. Run `/f8-status` to check the current state
