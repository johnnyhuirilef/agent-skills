# Agent Skills

A curated collection of high-quality, production-ready AI agent skills for software architecture, domain-driven design, testing excellence, and code review.

These skills are compatible with:
- ✅ **Claude Code** / **Claude.ai**
- ✅ **Cursor** / **Windsurf**
- ✅ **skills.sh ecosystem**

## Installation

### All skills at once
```bash
npx skills add johnnyhuirilef/agent-skills
```

### Individual skills
```bash
npx skills add johnnyhuirilef/agent-skills --skill ddd-canvas-generator
npx skills add johnnyhuirilef/agent-skills --skill unit-test-declarative-architect
npx skills add johnnyhuirilef/agent-skills --skill secure-coding-architect
npx skills add johnnyhuirilef/agent-skills --skill ddd-typescript-architect
npx skills add johnnyhuirilef/agent-skills --skill code-quality-gate
```

---

## Available Skills

### [ddd-canvas-generator](skills/ddd-canvas-generator/)
Generate and critique Domain-Driven Design canvases — Bounded Context Canvas v5 and Aggregate Design Canvas v1.1. Includes C4 diagrams, state transitions, and strategic classification.

**Triggers:** DDD design, bounded context, aggregate modeling, domain canvas

---

### [unit-test-declarative-architect](skills/unit-test-declarative-architect/)
Generate high-quality declarative unit tests with AAA structure, Fishery factories, and In-Memory Fakes. Auto-detects Jest or Vitest. Rules cover deterministic time and randomness, async, parameterized cases, edge cases, and proving each test can fail.

**Triggers:** unit tests, test suite, Fishery factory, In-Memory repository, mock service, fake timers, it.each

---

### [secure-coding-architect](skills/secure-coding-architect/)
Write and refactor secure TypeScript/JavaScript with ID-tagged rules mapped to OWASP Top 10 (2025). Self-contained: rule references cover injection, auth/sessions, access control, SSRF/uploads/deserialization, config/supply chain/logging, resource limits, tenant isolation, business logic and concurrency, and LLM/agent tools. Also checks existing code: each candidate is confirmed with a source-to-sink trace, left as needs-validation, or rejected with the control that stops it, and only confirmed findings get a severity.

**Triggers:** secure code, user input, authentication, API endpoint, database query, file upload, outbound request, multi-tenant, LLM tools, is this code vulnerable

---

### [ddd-typescript-architect](skills/ddd-typescript-architect/)
Implement and review the DDD tactical patterns in TypeScript: Value Object, Entity, Domain Service, Domain Event, Aggregate, Module, Domain Errors and ports. A compact `SKILL.md` picks the mode (review, implementation or question) and loads only the references that mode needs: ID-tagged hard rules, one severity scale with a merged anti-pattern table, and a deterministic verdict (any BLOCKER = REDESIGN, any CRITICAL or more than 2 WARNING = REFACTOR, otherwise APPROVE).

**Triggers:** domain, entity, aggregate, value-object, domain-service, domain-event, module structure, domain errors, ports/adapters, DDD review

---

### [code-quality-gate](skills/code-quality-gate/)
A quality gate for TypeScript/JavaScript changes, built from rules that each came from a defect that shipped. Write rules apply while coding; before a work unit or PR closes, an audit answers every rule with PASS, FINDING or N/A plus evidence, one rule at a time across all changed files. Repo conventions win in foreign repos, and a false-positive list keeps findings credible.

**Triggers:** quality gate, audit a diff rule by rule, close a work unit or PR, write TS/JS code

---

## Repository Structure

```
skills/
├── ddd-canvas-generator/
│   ├── SKILL.md
│   └── references/
├── unit-test-declarative-architect/
│   ├── SKILL.md
│   ├── references/
│   └── evals/
├── secure-coding-architect/
│   ├── SKILL.md
│   ├── references/
│   └── evals/
├── ddd-typescript-architect/
│   ├── SKILL.md
│   ├── references/        # hard-rules, anti-patterns, base-classes, review/implementation modes, per-pattern guides
│   └── evals/
│       └── evals.json
└── code-quality-gate/
    ├── SKILL.md
    ├── references/        # write and audit rules, naming audit, false positives, report format, adding a rule
    └── evals/
        └── evals.json
```

## Benchmarks

`benchmarks/` holds the tools used to measure skill changes before they are merged: a mutation test for unit-test skills, a scorer for DDD review and implementation answers, and a typecheck of the TypeScript examples inside a skill. See [benchmarks/README.md](benchmarks/README.md) for how to run them and the recorded baselines.

## Deprecated skills

Retired skills live in [`deprecated/`](deprecated/), outside `skills/`, so the installer skips them. See [`deprecated/README.md`](deprecated/README.md) for why each one was retired and what to use instead.

## Philosophy

- **Deterministic** — consistent output regardless of phrasing
- **Declarative** — describe what, not how
- **Low entropy** — minimal complexity, maximum clarity
- **Non-negotiable quality** — skills actively challenge poor design decisions

---

**Latest Update:** December 2026
