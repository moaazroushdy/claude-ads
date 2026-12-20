# Paid Ads (`paid-ads` v3.0.0)

Portable paid-media audit and operations plugin for Google, Meta, YouTube, LinkedIn, TikTok, Microsoft, Apple, Amazon, Reddit, Pinterest, Snapchat, and X.

## Capabilities

- Forgiving UI-CSV, Google Ads GAQL, and API export ingestion
- Deterministic waste diagnostics, attribution checks, and MER math
- Tier-1 scored health checks for Google Ads and Meta Ads
- Versioned JSON reports and capability-gated account change workflows

## Installation

Install directly in Claude Code:

```text
/plugin install paid-ads --marketplace agricidaniel/claude-ads
```

If you already added this marketplace, run `claude plugin marketplace update ai-marketing-hub-claude-ads` first; a stale cached copy otherwise reports the marketplace as already added and then `Plugin paid-ads not found`.

Plugin commands are namespaced: `/paid-ads:ads ...` (for example `/paid-ads:ads audit google`). Standalone installs use `/ads ...`. Upgrading from the v2 `claude-ads` plugin? Follow [Upgrading from v2](https://github.com/AgriciDaniel/claude-ads#upgrading-from-v2).

To add the optional local Python runtime for deterministic CLI scoring and PDF reporting, run:

```bash
bash install.sh --deps-only
```

For `claude.ai`, upload the single-root `paid-ads-3.0.0-claude-ai-skill.zip` archive from the release assets (`ads/SKILL.md` at the root with nested `ads/references/*` and `ads/skills/ads-*/SKILL.md`, portable Markdown skills and references only, with no Python files). `claude.ai` registers the root `ads` skill only; the nested skills are reached through it, not triggered separately. In `claude.ai` chat, use `<=25`-row inline arithmetic with explicit totals, or upload `diagnose_portable.py` into Code Execution. That script is not in the Skill ZIP: take it from the full release archive `paid-ads-3.0.0.zip` at `plugins/paid-ads/scripts/diagnose_portable.py`. Local `--no-deps` or checkout users can run `scripts/diagnose_portable.py` directly. It mirrors the package's core checks, fails closed on mixed currencies, abstains on keyword exports, and a parity test enforces the outputs it shares with `claude-ads-core`.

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
