---
run: 000-factory
stage: frame
status: approved
approved_by: CJ
date: 2026-12-12
---
# Brief: build the software factory (run 000)

## Problem

I want to lead an organization toward agentic product development, and to do that credibly I need to have built a factory myself. This repo gets its own factory: a loop that takes an intent to a running app, with me approving only at gates. The factory's design is the deliverable. The app it builds (a newsletter service, after *Zero to Production in Rust*) matters less.

Building v0 of the factory is the factory's own first run. This brief is its Frame artifact.

## Principles

- **Per-repo factory.** The factory lives in this repo's `.claude/`. In v1, nothing goes into a shared harness: generalize only once a second repo exists.
- **Each stage ends with an artifact**, and that artifact triggers the next stage.
- **Standards, constraints and policies are captured as skills** in the repo.
- **Human attention goes to gates.** I set policy; I am not a proxy pasting text between agents.
- **Deterministic checks are decided by scripts**, not agents.

## Scope

Two loops:

1. **Delivery loop**, end to end (stages below).
2. **Continuous improvement loop.** It scans code health (clippy, flaky or slow tests, coverage gaps, dependencies, security checks) and context health (docs, `CLAUDE.md`, skills, glossary, ADRs), then files improvement intents into the delivery loop. Those intents start at Spec. In v1 I trigger it by hand.

## Delivery loop stages

All artifacts live in `factory/runs/<run-id>/`.

| # | Stage | Artifact |
|---|-------|----------|
| 1 | **Frame**: I get grilled on the intent | `brief.md`: problem, users, out of scope |
| 2 | **Spec** | `spec.md`: behavior, acceptance criteria, the verification signals that prove the change correct (chosen before any code exists), and which bounded context it touches |
| 3 | **Plan** | `plan.md`: thin vertical slices, each with its own tests and acceptance criteria |
| 4 | **Build**: one slice at a time, test-first | commits or a PR per slice, plus a decision log of key choices |
| 5 | **Verify** | `verify.md`: evidence for each acceptance criterion (test output, signals, a check from the user's point of view) and adversarial review findings with citations |
| 6 | **Ship** | merge and deploy; smoke test and health check against the live app, compared with the last good deploy |
| 7 | **Learn** | `learn.md` and proposed edits to skills, context and gates |

## Gates

| Transition | Gate | Decided by |
|------------|------|------------|
| Frame → Spec | The brief is approved when I end the grilling | Me (implicit) |
| **Spec → Plan** | **Approve the spec**: acceptance criteria and verification signals | **Me** |
| Plan → Build | Notify only; I can veto | Agent |
| Build → Verify | `cargo fmt`, `cargo clippy`, tests, build | Script |
| Verify → Ship | Every acceptance criterion has evidence; the adversarial review finds no blockers | Agent + script |
| **Ship** | **Risk-tiered.** Low risk ships automatically with a notification. High risk (schema migration, auth, a change across bounded contexts, a new dependency) waits for me | **Me** (high risk only) |
| **Learn** | **Approve edits to policy**: skills, `CLAUDE.md`, gates | **Me** |

## Context

In v1, all context lives in this repo: `CLAUDE.md`, the stage skills, a glossary per bounded context, ADRs, invariants, and the factory's rules (risk tiers, gate checklists). Learn and the continuous improvement loop edit only these files.

Design for later: split context into a repo tier (domain and factory context) and a shared tier (general engineering skills) once a second repo exists.

## Recording

- Each run has an append-only `run.md`. Hooks and stage skills add raw entries: stage start and end, every gate decision (approve, reject or edit, with my reason), and every intervention I make outside a gate (when, and why).
- Lead time comes from the commit timestamps of artifacts.
- Rework is counted when artifact n−1 changes after artifact n exists (from `git log`).
- Learn reads `run.md`, the artifact diffs and the session transcripts.
- A small script rolls all runs up into one table. No dashboards.

## Test app

A newsletter service with two bounded contexts:

- **Subscriptions**: sign-up, email confirmation and the subscriber lifecycle. **I write it by hand**, following *Zero to Production* chapters 3–7.
- **Delivery**: writing an issue and sending it reliably to confirmed subscribers (idempotency, retries). **The factory builds it** as a separate context, with its own module boundary and a published interface to Subscriptions.

## Success criteria

1. **Two complete delivery runs** take an intent to a running app. At least one of them builds or extends the Delivery context.
2. **One continuous improvement run**, triggered by hand, files an intent that ships through the delivery loop.
3. **Compounding is visible:** an edit that a Learn stage proposed and I approved changes how a later run behaves.
4. **My attention is measured:** gate time and interventions per run, plus lead time and rework.
5. **The write-up exists:** a design doc of the factory and a published blog post.

The app's features and polish, multiple repos, and production-grade hosting are not part of the bar.

## Out of scope for v1 (parked)

- Which cloud host to deploy to (decide before the first deploy)
- Orchestration through GitHub (issues, labels, Actions)
- A scheduled trigger for continuous improvement
- A shared harness tier for skills and context
- A holistic learn loop across all runs, and security as its own loop
- A custom orchestrator in Rust

## Next stage

Spec for run 000: turn the stages and gates above into concrete skill, hook and artifact formats, and turn the success criteria into testable acceptance criteria for factory v0.
