# Paid Ads Control Plane

This directory is the public-safe contract layer for Paid Ads (Claude Ads) v3.
It records what the product is allowed to claim, what it can actually do, which
evidence supports it, how work is coordinated, and what must pass before release.

The design is a clean-room synthesis of source-first research discipline,
capability honesty, progressive disclosure, reversible operations, and
fresh-context verification. It contains no copied private prompts, captured
system text, account exports, credentials, or raw private corpus.

## Contracts

- `PRODUCT_BOUNDARIES.md`: buyer, promise, supported workflows (`/ads` and
  `/paid-ads:ads`), and explicit non-promises.
- `PUBLISHING_POLICY.md`: private/public classification and publication gate.
- `RELEASE_REQUIREMENTS.md`: maturity, testing, security, packaging, and remote
  CI requirements.
- `COCKPIT.md`: optional `ads-cockpit` 0.2.0 local producer and action contract.
- `REQUIREMENT_INDEX.md`: stable requirement IDs tracked across releases.
- `schemas/`: JSON Schema Draft 2020-12 contracts.
- `manifests/`: current product, evidence, capability, safety, orchestration,
  maturity, and scoring state.
- `manifests/data-lifecycle-policy.json`: versioned classification, minimum
  retention, encryption, access, deletion-verification, and incident rules. The
  matching schema is `schemas/data-lifecycle-policy.schema.json`; per-run values
  use `claude_ads_core/schemas/v1/data-lifecycle.schema.json`.
- `manifests/control-registry.json` and `manifests/scoring-profiles.json`: the
  exhaustive typed audit catalog and fail-closed platform health state. A named
  check is not scoreable unless its versioned profile is enabled.

Schema `$id` values use stable `urn:ai-marketing-hub:claude-ads:schema:*`
identifiers. They are identifiers, not network locations. The tracked files in
`plugins/paid-ads/claude_ads_core/schemas/v1/` and
`plugins/paid-ads/control-plane/schemas/` are the canonical validation resources.

## Doctrine

1. No source, no current claim.
2. No implementation, fixture, and test, no capability claim.
3. No approval and rollback, no account mutation.
4. No independent verification path, no release.
5. Staleness, security failures, or broken evaluations demote maturity.

Manifests are release inputs, not marketing copy. A planned capability must be
marked `declared` or `disabled`; only verified behavior may be marked
`fixture-verified` or `live-verified`.

The dependency-free core also validates strict v1 workflow artifacts for setup,
brand, planning, creative/copy, generation, monitoring, experiments, and mutation
plans. These contracts establish structure only; they do not prove source truth,
platform eligibility, provider availability, account authority, or approval.
File-backed orchestration uses immutable run, task, result, and artifact-only gate
packets. Reruns require an explicit `supersedes` chain.

## Scoring state

Tier-1 scoring profiles are enabled in `manifests/scoring-profiles.json` for
**Google Ads** (`google-health-v1`, 10 active controls across measurement,
keywords-and-queries, bidding-and-budgets, and extensions-and-assets) and
**Meta Ads** (`meta-health-v1`, 7 active controls across measurement,
delivery-and-learning, and attribution) with a 60% minimum evidence-coverage
gate. The ten Tier-2/3 platform profiles remain disabled until per-control
source support, severity decisions, typed inputs, weights, and regression
evidence are approved together.

## Verification commands

- Run `python tools/release.py audit` for repository, schema, privacy, and
  hygiene checks.
- Run `python tools/eval_release_smoke.py --dry-run` for the release smoke
  evaluation check.
- Run `python -m claude_ads_core status --root . --as-of YYYY-MM-DD` for the
  repository-artifact status, or replace `status` with `next` for exactly one
  deterministically selected blocker. Both commands are offline and fail closed.

<!-- incomplete-list-open-loop:v1 -->
## Incomplete-List Open Loop (owner order 2026-12-19)
Where a list/table/checklist genuinely fits, consider the empty-table
retention pattern (`skills/incomplete-list-open-loop/SKILL.md`): Frame 0
shows a titled incomplete table/list/scale with named rows, muted-readable
(topic + stakes + open question in 2s, presentation-opening and
process-first compatible); rows fill one by one on beats, strongest/verdict
row last, completed table held at the end. Adaptation here: proof/benefit checklist fills row by row; claims true, product truth veto.
Declare row count + fill times in the brief/plan; every promised row paid
off, no fake/padded rows, safe-zone/168px readability, SFX or deliberate
silence per row fill. Bounded hill-climb tournament on list title, row
order, fill timing; measure stayed/VVSA, APV/completion, rewatch, share/save
vs comparable work, one variable per test. Evidence: Logan Forsyth breakdown
(8.3M -> 43.9M creator-reported repost example, not controlled proof).

<!-- hook-taxonomy-mandatory:v1 -->
## Hooks Mandatory (owner order 2026-12-20)
Every video/output here MUST pass the hook gate
(`skills/hook-taxonomy-mandatory/SKILL.md`, 36 hook types:
anticipation, fake-out, danger, curiosity gap, incomplete list,
process-first, before/after, impossible number, villain, confession,
wrong-answer, countdown, comparison, shock, question, pattern
interrupt, audio/text hooks, and more). No script/render without
declared hook: types, source scene, Frame 0, 0-4 word text, first
line, first sound, open question, stakes, partial/full payoff times.
STORY LAW: open at the MOST EXCITING scene (cold open / in medias
res), withhold its outcome, then rewind/continue and return to that
scene for payoff; never setup/greeting/logo/title/definition first.
Muted 2s: topic+stakes+question. Hill-climb 5-8 hook TYPES -> beam 3
-> blind pairwise; partial payoff ~25%, re-hook 40-60%, full payoff +
callback. Adaptation here: pain/identity/objection-first or fake-out opening, product truth veto, proof payoff. Truth/Arabic veto;
measure VVSA/stayed + APV/completion, predicted vs realised logged.
Evidence: Sam Foundation reel anticipation/fake-out/danger (creator
claim, lead-magnet engagement, not proof); no hook guarantees virality.
