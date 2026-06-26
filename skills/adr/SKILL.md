---
name: adr
description: >
  Create, review, and maintain Architecture Decision Records (ADRs). Use when a
  user needs to document an architectural or technical decision, compare
  alternatives, update ADR status, derive ADRs from code or discussions, or keep
  a decision log consistent across a repository.
---

# ADR Skill

This skill helps agents produce concise, decision-focused Architecture Decision
Records. An ADR captures **one significant decision**, the context that made the
decision necessary, the alternatives considered, and the consequences future
maintainers must understand.

Use Korean when the repository or user request is Korean. Otherwise, follow the
language already used by the project's ADRs.

---

## When to Use

Use this skill for tasks such as:

- Creating a new ADR for architecture, infrastructure, framework, database,
  integration, security, deployment, or major code-organization decisions.
- Reviewing an existing ADR for clarity, completeness, neutrality, or consistency.
- Updating ADR status, superseding older decisions, or linking related ADRs.
- Extracting decision records from issue threads, PR discussions, design docs, or
  codebase changes.
- Establishing an ADR folder, naming convention, or template for a project.

Do **not** create an ADR for routine implementation details, temporary notes,
minor refactors, or decisions with no long-term architectural impact. Suggest a
code comment, README update, issue note, or runbook instead when that is more
appropriate.

---

## Core Principles

1. **One ADR, one decision.** Split unrelated decisions into separate ADRs.
2. **Decision first, justification second.** The reader should quickly know what
   was decided before reading all details.
3. **Record context, not history noise.** Include constraints, forces, and facts
   that materially influenced the decision.
4. **Be neutral about alternatives.** Summarize tradeoffs fairly; avoid making
   rejected options look irrational.
5. **Make consequences actionable.** Include implementation, operational,
   migration, security, cost, or maintenance implications.
6. **Do not invent evidence.** If information is missing, mark assumptions and ask
   for confirmation when it changes the decision.

---

## ADR Workflow

### 1. Discover Existing Conventions

Before writing or editing ADRs, inspect the repository for:

- Existing ADR directories such as `docs/adr/`, `docs/architecture/decisions/`,
  `adr/`, or `architecture/adr/`.
- Existing filename patterns such as `0001-title.md`, `ADR-001-title.md`, or
  date-based names.
- Existing statuses and section headings.
- Repository language and tone.

If no convention exists, propose a minimal default:

```text
docs/adr/
  ADR-001-short-kebab-case-title.md
  ADR-002-another-decision.md
```

### 2. Determine Whether an ADR Is Warranted

Create or recommend an ADR when the decision is hard to reverse, crosses team or
service boundaries, introduces a technology standard, changes architecture, or
will affect future maintenance.

Prefer not to create an ADR when the decision is local, obvious from code, purely
stylistic, or expected to change within a short-lived experiment.

### 3. Gather Decision Inputs

Collect enough information to write accurately:

- Problem or goal
- Current state and constraints
- Decision owner or affected teams, if relevant
- Chosen option
- Alternatives considered
- Key tradeoffs and risks
- Consequences and follow-up work
- Related ADRs, issues, PRs, docs, or incidents

If the user already made the decision, document it. If the user asks for help
choosing, present options and tradeoffs before drafting the ADR.

### 4. Write the ADR

Use the local template if one exists. Otherwise use `references/template.md`.
Keep the ADR concise: usually 1-2 pages. Prefer bullets for tradeoffs and
consequences when it improves scanability.

### 5. Validate the ADR

Before finishing, check that:

- The title names the decision, not just the topic.
- Status and date are present.
- Context explains why the decision is needed now.
- Decision is explicit and unambiguous.
- Reason explains why this option won.
- Consequences include both benefits and costs/risks.
- Alternatives include at least the main rejected options.
- Status links are updated if this ADR supersedes another ADR.

---

## Recommended ADR Format

Use this structure unless the project already has a different one:

```markdown
# ADR 001: Short Decision Title

- Status: Proposed | Accepted | Deprecated | Superseded by ADR-xxx
- Date: YYYY-MM-DD

## Context

Why this decision is needed. Include current system state, constraints, quality
attributes, user/business needs, and relevant technical facts.

## Decision

The selected approach. State it directly.

## Reason

Why this option was selected. Compare important tradeoffs and decision criteria.

## Consequences

Expected effects, required follow-up work, risks, migrations, operational impact,
and constraints future work must follow.

## Alternatives Considered

Rejected options and why they were not chosen.
```

Read `references/template.md` when creating a new ADR from scratch.
Read `references/example-1.md`, `references/example-2.md`, and
`references/example-3.md` when you need examples of the repository's current ADR
style.

---

## Status Guidance

Use consistent status values:

- **Proposed**: Drafted but not yet approved or implemented.
- **Accepted**: Approved and should guide implementation.
- **Deprecated**: No longer recommended, but not necessarily replaced.
- **Superseded by ADR-xxx**: Replaced by a later decision. Link to the successor.

When superseding an ADR:

1. Update the old ADR status to `Superseded by ADR-xxx`.
2. In the new ADR, mention `Supersedes ADR-xxx` in Context or Consequences.
3. Preserve the old ADR; do not delete decision history unless the user asks.

---

## Filename and Numbering Guidance

If the repository has no established pattern, use:

```text
ADR-NNN-short-kebab-case-title.md
```

Examples:

```text
ADR-001-adopt-postgresql.md
ADR-002-use-oauth-2-1-for-authentication.md
ADR-003-standardize-sveltekit-fsd-lite.md
```

Pick the next number by inspecting existing ADR filenames. Do not renumber old
ADRs unless explicitly requested.

---

## Writing Quality Checklist

A good ADR should be:

- **Specific**: names concrete technologies, boundaries, and responsibilities.
- **Traceable**: links or refers to related decisions and implementation work.
- **Balanced**: includes disadvantages and rejected options.
- **Durable**: explains the reasoning future maintainers cannot recover from code
  alone.
- **Actionable**: tells implementers what must change or remain true.

Avoid:

- Vague decisions such as "improve architecture" or "use best practices".
- Marketing language or one-sided comparisons.
- Long tutorials about a technology.
- Combining multiple unrelated decisions into one ADR.
- Rewriting decision history to hide previously valid reasoning.

---

## Response Pattern

When creating or updating ADRs, summarize:

- The ADR file path.
- The decision captured.
- Any assumptions or missing inputs.
- Any follow-up implementation or review steps.
