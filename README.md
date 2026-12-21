<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" alt="Paid Ads (Claude Ads): every ad account, one command line" width="100%">
  </picture>
</p>

# Paid Ads (Claude Ads) v3.0.0

Paid Ads (formerly Claude Ads) is a free, open source paid-media operations plugin for Claude Code, Codex, `claude.ai`, and Agent Skills hosts. Give it your ad account exports or API data and it runs deterministic waste, budget, and MER diagnostics, scores Tier-1 Google and Meta accounts against source-grounded controls, and reports what is working, what is broken, and what to fix first across twelve ad platforms.

It is built for agencies, consultants, and in-house marketing teams. It is read-only by default and never changes your live ad accounts without explicit approval, diff preview, and rollback checks.

> [!NOTE]
> Paid Ads is released at
> [`AgriciDaniel/claude-ads`](https://github.com/AgriciDaniel/claude-ads)
> (MIT licensed, no membership needed).

## Quickstart (One-Step Claude Code Install)

```text
/plugin install paid-ads --marketplace agricidaniel/claude-ads
```

From a terminal, the same install is `claude plugin install paid-ads --marketplace agricidaniel/claude-ads`. The two-step form also works: `claude plugin marketplace add AgriciDaniel/claude-ads`, then `claude plugin install paid-ads@ai-marketing-hub-claude-ads`.

If you already added this marketplace before (for example for v2), run `claude plugin marketplace update ai-marketing-hub-claude-ads` first. Otherwise a stale cached copy makes the one-step install report that the marketplace is already added and then fail with `Plugin paid-ads not found`.

> [!IMPORTANT]
> **Already using Claude Ads v2?** The plugin is now called `paid-ads` and its commands moved from `/claude-ads:*` to `/paid-ads:*`. See [Upgrading from v2](#upgrading-from-v2) for the exact steps, or for how to stay on v2.

**How to invoke Paid Ads on your host:**
- **Claude Code plugin install:** `/paid-ads:ads ...` (for example `/paid-ads:ads audit google`)
- **Standalone install (`bash install.sh`) and other hosts:** `/ads ...` (Codex uses `$ads`)
- **`claude.ai` Skill ZIP upload:** use natural language (for example "Audit this Google Ads CSV export"). The ZIP has one root skill, `ads`; the workflow and platform skills inside it are reached through that root skill, not triggered separately.

The commands below use the plugin form. On a standalone install, drop the `paid-ads:` prefix (`/paid-ads:ads setup` becomes `/ads setup`).

Then run your first audit:

1. Run `/paid-ads:ads setup` and answer a few questions: business model, goal, main conversion, monthly spend, active platforms, and approval rules. Never paste API keys or tokens.
2. Bring evidence: a raw Google Ads or Meta Ads UI CSV export, GAQL JSON, or a structured export with its date range, currency, and timezone.
3. Run `/paid-ads:ads audit google` (or `/paid-ads:ads audit meta` / `/paid-ads:ads audit all`). Deterministic Python diagnostics run before prose synthesis, returning passed, failed, and unknown controls with evidence.
4. Run `/paid-ads:ads report` to render Markdown, HTML, or PDF, and `/paid-ads:ads next` to see the highest-priority blocker.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/how-it-works-dark.svg">
    <img src="assets/how-it-works-light.svg" alt="Three steps: tell it about your business, give it your data, then read the audit" width="100%">
  </picture>
</p>

## Two Runtime Tiers

Paid Ads v3.0.0 runs cleanly across both CLI environments and browser chat:

| Runtime Tier | How You Use It | Deterministic Tooling Included |
| --- | --- | --- |
| **Tier 1: Full CLI-backed (Claude Code, Codex, standalone)** | Install via `/plugin install paid-ads --marketplace agricidaniel/claude-ads` (add local Python helpers with `bash install.sh --deps-only`), or install standalone with `bash install.sh --source=local`. | Full `claude-ads-core` CLI (`ingest-export`, `diagnose`, `math`, `export-editor`, `score`, `validate`, `render`), hash-locked `.venv`, guarded `fetch_page.py`, screenshot/PDF helpers, and optional Cockpit companion. |
| **Tier 2: `claude.ai` Skill ZIP Upload or local `--no-deps`** | Download the Markdown-only `paid-ads-3.0.0-claude-ai-skill.zip` from the GitHub Release and upload it to `claude.ai` Skills (or install locally with `--no-deps`). | `paid-ads-3.0.0-claude-ai-skill.zip` is strictly Markdown-only (no `.py` files, matching Anthropic uploader rules). In `claude.ai` chat, use `<=25`-row inline arithmetic with explicit totals (tagging uncomputed bulk metrics `not_computed_no_runtime` or `manual_calculation_unverified`), or upload the zero-dependency `diagnose_portable.py` into Code Execution. That script is not in the Skill ZIP: take it from the full release archive `paid-ads-3.0.0.zip` at `plugins/paid-ads/scripts/diagnose_portable.py`. Local `--no-deps` or checkout users can run the same script directly for generic campaign/spend or Google/Meta UI CSVs. |

## 12-Platform Coverage Tiers

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/platforms-dark.svg">
    <img src="assets/platforms-light.svg" alt="Google, Meta, YouTube, LinkedIn, TikTok, Microsoft, Apple, Amazon, Reddit, Pinterest, Snapchat and X" width="100%">
  </picture>
</p>

Each platform has its own focused skill, control reference, and capability entry in [`plugins/paid-ads/control-plane/manifests/capability-manifest.json`](plugins/paid-ads/control-plane/manifests/capability-manifest.json).

| Tier | Platforms | Ingestion & Diagnostics | Health Scoring |
| --- | --- | --- | --- |
| **Tier 1 (Active Scoring & Full Diagnostics)** | Google Ads, Meta Ads | Forgiving UI-CSV and GAQL ingestion (`AccountSnapshot v2`), deterministic waste/N-gram/Shopping zombie-SKU/PMax channel-mix/Meta creative-fatigue/Budget-IS/Smart Bidding diagnostics, MER & nCAC math, and reviewed Google Ads Editor bulk-CSV export (`claude-ads-core`). | **Enabled**: 17 active source-grounded controls (10 Google, 7 Meta) with >=60% evidence coverage gate. |
| **Tier 2 (Structured Audits & Native Exports)** | TikTok, LinkedIn, Microsoft, YouTube, Reddit, Pinterest, Snapchat, Apple, Amazon | Structured platform audit references plus fixture-verified native export normalization (including Apple Ads Platform API `v1` and Amazon Unified Reporting `v1`) and generic CSV ingestion. | **Disabled** (discovery findings, unknowns, and coverage only; no unapproved composite score). |
| **Tier 3 (Advisory & Generic CSV)** | X Ads | Structured platform audit guidance and generic CSV export ingestion. | **Disabled** (advisory findings and evidence gaps only). |

## What You Can Do

| You want to | Run | You get |
| --- | --- | --- |
| Find out what is wrong | `/ads audit` | Deterministic diagnostics plus passed, failed, and unchecked controls with evidence |
| Run paid-media math | `/ads math` | MER, nCAC, break-even ROAS, CPA, LTV:CAC, and budget pacing math |
| Decide where to spend | `/ads plan` | Channel, budget, measurement, and competitor plans |
| Make ads | `/ads create` | Campaign concepts, messaging, copy, and creative briefs (image files come from `/ads generate`; no video rendering) |
| Keep watch | `/ads monitor` | Checks on pacing, delivery, tracking, ad fatigue, and policy |
| Improve results | `/ads optimize --draft` | Evidence-backed change drafts without mutating the account |
| Test an idea | `/ads experiment` | Controlled experiment design or readout |

## Commands

Standalone installs use `/ads`. Claude Code plugin installs are namespaced as `/paid-ads:ads`. Both load `plugins/paid-ads/skills/ads/SKILL.md`.

| Command | What it does |
| --- | --- |
| `/ads setup` | Save client, account, goal, privacy, and guardrail profile |
| `/ads audit [all\|platform\|scope]` | Run a full or scoped audit backed by evidence |
| `/ads google`, `/ads meta`, ... | Shortcut to any single platform's read-only audit |
| `/ads math` | Compute MER, nCAC, ROAS, CPA, break-even, and pacing math |
| `/ads plan` | Build channel, campaign, budget, competitor, and measurement plans |
| `/ads create` | Produce campaign concepts, messaging, copy, and creative briefs (concepts and copy only; video stops at the brief) |
| `/ads generate` | Generate image assets from a validated brief through a configured provider |
| `/ads launch --draft` | Draft a campaign change plan without touching the account |
| `/ads monitor` | Review pacing, delivery, tracking, fatigue, policy, and performance |
| `/ads optimize --draft` | Draft evidence-backed improvements |
| `/ads experiment` | Design or read out a controlled test |
| `/ads report` | Render a saved run as Markdown, HTML, or PDF |
| `/ads research refresh` | Refresh platform, policy, API, and benchmark evidence |
| `/ads validate`, `/ads status`, `/ads next` | Check contracts, capabilities, and highest-priority blocker |

## Built to Be Trusted

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/trust-dark.svg">
    <img src="assets/trust-light.svg" alt="Read only by default, evidence for every finding, honest about gaps, and your data stays yours" width="100%">
  </picture>
</p>

Every check ends in one of four results: `pass`, `fail`, `unknown`, or `not_applicable`. Unknown is a real answer: missing data is never guessed, and platform optimization scores are treated as vendor incentives rather than account health.

## Claude Ads Cockpit (Optional)

Cockpit is an optional local companion plugin (`ads-cockpit`, version 0.2.0). `/ads-cockpit` opens a local terminal workbench to inspect a finished audit run, its evidence, operator insights (Top Wasted Spend and Platform vs Blended MER), missing inputs, baseline diffs, report receipts, and formula-safe Google Ads Editor CSV drafts (`export-editor`), with a synthetic demo mode. See the [Cockpit guide](docs/cockpit/user-guide.md) and [compatibility limits](docs/cockpit/compatibility.md).

## Installation

### 1. Claude Code Plugin (Recommended)

```text
/plugin install paid-ads --marketplace agricidaniel/claude-ads
```

If you already added this marketplace, run `claude plugin marketplace update ai-marketing-hub-claude-ads` first (see [Quickstart](#quickstart-one-step-claude-code-install)).

Plugin users who also want the local hash-locked Python `.venv` (for `claude-ads-core`, guarded `fetch_page.py`, and PDF/screenshot helpers) can provision dependencies without touching skill directories:

```bash
git clone https://github.com/AgriciDaniel/claude-ads.git
cd claude-ads
bash install.sh --deps-only
```

### 2. `claude.ai` Skill ZIP Upload

Download `paid-ads-3.0.0-claude-ai-skill.zip` and `SHA256SUMS` from the GitHub Release page, verify the single-file checksum (`grep paid-ads-3.0.0-claude-ai-skill.zip SHA256SUMS | shasum -a 256 -c`), and upload the single-root Markdown-only ZIP (`ads/SKILL.md`, `ads/references/*`, `ads/skills/ads-*/SKILL.md`) directly in `claude.ai` Skills. `claude.ai` registers one skill, `ads`. The workflow and platform skills under `ads/skills/` are reference files that the root skill loads when needed; they do not trigger on their own, so start every request through the root skill.

The archive contains portable Markdown skills and references only (no `.py` files). For bulk CSV math in `claude.ai` Code Execution, upload `diagnose_portable.py` alongside your export, or rely on `<=25`-row inline arithmetic with explicit totals. The script is not in the Skill ZIP; it is in the full release archive `paid-ads-3.0.0.zip` at `plugins/paid-ads/scripts/diagnose_portable.py`.

`diagnose_portable.py` mirrors the package's core checks for Google and Meta UI CSVs and generic campaign/spend exports. Like the package, it fails closed on mixed currencies and on mixed or ambiguous decimal conventions, and it abstains on keyword exports instead of misreading them. A parity test (`tests/core/test_engine_parity.py`) runs the script and `claude-ads-core` on one fixture corpus and enforces that their shared outputs match. It does not replace the package: keyword self-blocking checks, scoring, and Editor export need the full CLI.

### 3. Multi-Host Standalone Installer (Linux, macOS, Windows)

Prefer a host-native plugin install or a tagged release archive verified with `SHA256SUMS`. Never pipe a remote installer directly to a shell.

```bash
git clone https://github.com/AgriciDaniel/claude-ads.git
cd claude-ads
bash install.sh --source=local
```

Supported standalone targets (`--target=<host>`):

- `claude` (`~/.claude/skills`, `~/.claude/agents`, verified, supports managed `.venv`)
- `codex` (`~/.codex/skills`, experimental, supports managed `.venv`)
- `cursor` (`~/.cursor/skills`, experimental)
- `windsurf` (`~/.windsurf/skills`, experimental)
- `gemini` (`~/.gemini/skills`, experimental)
- `goose` (`~/.config/goose/skills`, experimental)
- `agents` (`~/.agents/skills`, shared Agent Skills convention)

Examples:

```bash
bash install.sh --target=codex --source=local
bash install.sh --target=agents --source=local --no-deps
bash install.sh --source=local --dry-run
```

On Windows PowerShell 5.1+ or PowerShell 7+:

```powershell
git clone https://github.com/AgriciDaniel/claude-ads.git
Set-Location claude-ads
.\install.ps1 -Source local
```

Managed dependencies require CPython `3.11` to `3.13` and support Linux (`x86_64`, `arm64`, glibc >= 2.28; musl is unsupported), macOS (`arm64`, macOS 11+), and Windows (`amd64`). The installer automatically probes `$CLAUDE_ADS_PYTHON`, `python3.13`, `python3.12`, `python3.11`, `uv python find --system --no-project`, and `python3` (or `py -3.13`/`3.12`/`3.11` on Windows), and prints a clear message when it finds no supported Python, an old glibc, or musl. Use `--no-deps` (PowerShell: `-NoDeps`) for a skill-only install.

- **Intel (`x86_64`) Macs:** managed wheels are published for Apple silicon only, so run `bash install.sh --source=local --no-deps`. The skills work; the local `claude-ads-core` runtime does not install.
- **Symlinked skills directory:** if a dotfile manager (GNU Stow, chezmoi) makes `~/.claude/skills` a symlink, the installer accepts it when the real directory is inside your home, owned by you, and not world-writable. Other symlinked targets are refused.
- **Windows profile paths** with spaces or parentheses (for example `C:\Users\John (Contoso)`) are supported.

To pin a git install, pass `--ref` (PowerShell: `-Ref`) with `--source=git`:

```bash
bash install.sh --source=git --ref=v3.0.0
```

A git ref is not a checksum-verified release, and nothing here is signed. The verified path is downloading all four checksummed release assets (`paid-ads-3.0.0.zip`, `paid-ads-3.0.0-claude-ai-skill.zip`, `release-manifest.json`, and `sbom.cdx.json`) plus `SHA256SUMS` into an empty directory and checking:

```bash
sha256sum -c SHA256SUMS      # macOS: shasum -a 256 -c SHA256SUMS
```

Every line must report `OK` before you install from the archive:

```bash
unzip paid-ads-3.0.0.zip
cd paid-ads-3.0.0
bash install.sh --source=local
```

To verify only the `claude.ai` Skill ZIP on macOS or Linux without downloading the other assets, run:

```bash
grep paid-ads-3.0.0-claude-ai-skill.zip SHA256SUMS | shasum -a 256 -c
```

## Upgrading from v2

v3.0.0 renames the plugin from `claude-ads` to `paid-ads`. Plugin commands move from `/claude-ads:*` to `/paid-ads:*`, and the 17 `audit-*` workers and 4 creative agents of v2 are replaced by two generic workers (maintainer-only agents no longer ship). Your saved v2 plugin options do not carry over.

**Claude Code plugin users.** Run these in a terminal (the slash forms such as `/plugin marketplace update ...` work the same inside Claude Code):

```bash
claude plugin marketplace update ai-marketing-hub-claude-ads
claude plugin install paid-ads@ai-marketing-hub-claude-ads
claude plugin uninstall claude-ads@ai-marketing-hub-claude-ads
```

Then restart Claude Code. Commands are now `/paid-ads:ads ...`.

**Staying on v2.** Nothing is required until 2027-03-01. Until then the marketplace keeps a temporary legacy entry named `claude-ads` that points at the immutable `v2.1.1` tag (the final v2 release, also the tip of the frozen `v2` branch), so existing v2 installs keep working after a catalog refresh, and `claude plugin update claude-ads@ai-marketing-hub-claude-ads` moves you to 2.1.1. The legacy entry is removed on 2027-03-01. To keep v2 after that, pin the v2 marketplace:

```bash
claude plugin marketplace remove ai-marketing-hub-claude-ads
claude plugin marketplace add AgriciDaniel/claude-ads#v2.1.1
claude plugin install claude-ads@ai-marketing-hub-claude-ads
```

Warning: `marketplace remove` also uninstalls every plugin from that marketplace, including its saved options, so you will re-enter them after the reinstall. The `v2` branch receives no new features.

**Standalone `install.sh` / `install.ps1` users.** Re-run the v3 installer (see [Multi-Host Standalone Installer](#3-multi-host-standalone-installer-linux-macos-windows)). It removes v2 files that you never modified (including the old agents in `~/.claude/agents`). Edited files that v3 no longer ships are kept and listed. If you edited a file that v3 still ships, your copy is saved next to it as `<name>.user-<timestamp>.bak` (the path is printed) and the new file is installed. Uninstall never deletes those backups or any file you changed.

### Uninstall

Uninstall removes only manifest-owned files (supporting the unified v3 JSON v2 manifest `.paid-ads-<target>.manifest.json` as well as legacy v2 Bash TSV and PowerShell JSON v1 manifests):

```bash
bash uninstall.sh --target=claude
```

PowerShell equivalent: `.\uninstall.ps1 -Target claude`.

## For Engineers and Contributors

<details>
<summary>Architecture, scoring rules, safety gates, and local development</summary>

### Architecture

`plugins/paid-ads/` is the single-source shipping plugin root. One conductor (`plugins/paid-ads/skills/ads/SKILL.md`) owns scope, policy, aggregation, and final artifacts. Two generic workers (`agents/audit-platform.md` and `agents/audit-cross-platform.md`) analyze bounded slices and return schema-valid JSON without model pins. Deterministic Python tools (`claude-ads-core ingest-export`, `diagnose`, `math`, `export-editor`, `score`, `validate`, `render`) execute before prose synthesis. `export-editor --kind negatives` refuses to draft negatives without positive keyword evidence (a keyword export, or a search terms report with Keyword and Added/Excluded columns) unless you pass `--allow-missing-keyword-inventory`.

### Scoring and Evidence

- Controls resolve to `pass`, `fail`, `unknown`, or `not_applicable`.
- Tier-1 Google Ads (10 controls) and Meta Ads (7 controls) profiles are active when evidence coverage is at least 60% (`>=80%` graded, `60-79%` provisional, `<60%` insufficient evidence).
- Tier-2 and Tier-3 platforms remain unscored discovery audits until source-grounded severity policies are approved.
- Optional, beta, premium, unavailable, and ineligible features stay unscored.

### Account Safety

All adapters are read-only by default. Applying any live change requires an enabled capability, explicit object IDs, a before/after diff with blast radius, owner approval within ceilings, idempotency, verification, audit logging, and rollback.

### Development

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install --no-deps -e .
.venv/bin/python -m pip install --require-hashes --only-binary=:all: -r plugins/paid-ads/requirements.lock
.venv/bin/python -m pip install --require-hashes --only-binary=:all: -r requirements-dev.lock
.venv/bin/python -m pip check
.venv/bin/python -m pytest -q
```

Focused checks:

```bash
python tools/release.py audit
python tools/eval_release_smoke.py --dry-run
claude plugin validate --strict --profile directory plugins/paid-ads
bash -n install.sh uninstall.sh
```

### Repository Map

```text
plugins/paid-ads/     single-source shipping plugin root (skills, agents, scripts, claude_ads_core, control-plane, requirements.lock)
mods/claude-ads-cockpit/  optional local Cockpit companion plugin
tools/                repository-only release, dependency audit, packaging, and smoke-eval scripts
.claude/agents/       repository-only maintainer agents (not shipped in user plugin)
evals/                routing and behavioral evaluation cases
tests/                deterministic, security, installer, core, and adapter tests
```

</details>

## Contributing

Found a problem or have an idea? See [CONTRIBUTING.md](CONTRIBUTING.md).

Thank you to everyone who has reported issues and proposed fixes, including [@GrzegorzAgree](https://github.com/GrzegorzAgree), [@aleps001](https://github.com/aleps001), [@bq9kpv2h98-max](https://github.com/bq9kpv2h98-max), [@haruntekin89](https://github.com/haruntekin89), [@reikjarloekl](https://github.com/reikjarloekl), [@osilova](https://github.com/osilova), [@Nath24591](https://github.com/Nath24591), [@sistemasond-ux](https://github.com/sistemasond-ux), [@principisimone-sys](https://github.com/principisimone-sys), [@HarKro753](https://github.com/HarKro753), [@plcosta](https://github.com/plcosta), [@ulises2k](https://github.com/ulises2k), [@kutzki](https://github.com/kutzki), [@SamaEducationalCo](https://github.com/SamaEducationalCo), [@Bortlesboat](https://github.com/Bortlesboat), [@gabbyran2026-gif](https://github.com/gabbyran2026-gif), [@AbundantASG](https://github.com/AbundantASG), [@hendrixfreire](https://github.com/hendrixfreire), [@josefresco](https://github.com/josefresco), [@dead-simba](https://github.com/dead-simba), [@c6zks4gssn-droid](https://github.com/c6zks4gssn-droid), [@kershrita](https://github.com/kershrita), [@popey](https://github.com/popey), [@xiaolai](https://github.com/xiaolai), [@seojcarlos](https://github.com/seojcarlos), and [@botbikamordehai2-sketch](https://github.com/botbikamordehai2-sketch). Full credits are listed in [CONTRIBUTING.md](CONTRIBUTING.md#contributors-and-acknowledgments).

## Privacy

Client data, raw private research, captured prompts, credentials, account exports, and agent transcripts never belong in Git history, reports, or release archives. Keep credentials in environment variables, an OS keychain, or an approved secret manager.

## License

Original Paid Ads (Claude Ads) code and documentation are available under the MIT License. Third-party APIs, trademarks, documentation, and cited artifacts remain subject to their own terms. Review the [source ledger](plugins/paid-ads/control-plane/manifests/source-ledger.json) and [third-party notices](THIRD_PARTY_NOTICES.md) before importing external work.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill Climbing — every stage + final whole

Core: [skills/bounded-hill-climbing/SKILL.md](skills/bounded-hill-climbing/SKILL.md). This repo uses bounded
candidate tournaments at every meaningful stage and again on the final whole:
diverse candidates → frozen objective + hard gates → cheap screening → diverse
beam/Pareto → one-lever refinement → keep only measured improvement above noise →
ledger → final-whole climb. Micro budget = 3 candidates/beam 2/1+1 rounds.
Standard = 5–8 screened to beam 3, max 2 refinement rounds/stage + max 3 final
rounds. Deep only by explicit owner order. Stop on target, 2 no-keep rounds,
marginal gain/noise, evaluator disagreement, or cap — never very long loops.

- **Domain:** ads
- **Stage map:** Stage 0 qualified-attention gate → audience → angle/offer → creative/hook → copy/visual → landing/CTA → final whole → bounded test
- **Every existing skill** carries a skill-specific Bounded Hill-Climb Contract.
- **Ledger:** `docs/hill-climb-ledger.md`.

**Stage 0 Viral Front Gate is mandatory before script/render:** seed viewer/persona,
demand evidence, one promise, packaging candidates, presentation/process opening,
hook, retention architecture, share/save/comment triggers, emotion arc, and
calibrated score/gate. No production before pass or logged owner override.

## First-Time-Right Art (owner order 2026-12-19)
Mandatory before any art/visual production in this repo: read and apply
`docs/FIRST_TIME_RIGHT_ART.md` — style bible + proof frame, 5–8 art-direction
candidates screened to beam 3, blind pairwise finalists, beauty rubric
avg>=8/no axis<7, Docker-terminal golden anchor, no full render/build before
proof frame passes, predicted-vs-owner-verdict ledger. Openings: 5–8 candidates,
muted first-2s topic+stakes+open question. Every transition declares intentional
SFX or deliberate silence with reason in the SFX ledger; QC fails missing declarations.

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

## Motion-Graphics Style Clone (owner order 2026-12-19)

Reference-video style extraction lives at `skills/motion-graphics-style-clone/SKILL.md` (forensic Phase 1 -> reusable style package Phase 2 -> validation Phase 3). Pipeline rule: when the owner sends a reference video and asks for its style (انسخ الستايل / اعمل زي الفيديو ده), run this skill first — measure HEX palette, type %H, motion ms+easing/stagger/overshoot, scene table, parameterized templates — then produce inside this repo's pipeline. Viral Stage 0, bounded hill-climbing tournaments, proof frame, captions-artistry, Arabic RTL words-only, SFX per transition. Style only; never copyrighted characters/logos/music.

## Abdo Builds Things skills in this pipeline (owner order 2026-12-19)

Extracted by studying the Abdo Builds Things channel; canonical source: https://github.com/moaazroushdy/abdo-builds-things-skills (money figures there are the creator's claims pre-expenses, never profit promises). Invoke each skill at its pipeline stage, not as parked files:

- `skills/abdo-builds-things/ai-ad-sample-outreach/SKILL.md` — offer/outreach stage: 10s sample for a chosen brand before pitching a full paid ad.
- `skills/abdo-builds-things/revision-pricing-credits/SKILL.md` — quote stage before production, and at every client change request (price what a revision regenerates).
- `skills/abdo-builds-things/guides-lead-magnet/SKILL.md` — publish/distribution stage: every video/experiment becomes a tools page + calculator that captures leads.
- `skills/abdo-builds-things/agent-qc-before-delivery/SKILL.md` — pre-delivery gate: contact sheet, reference comparison, invented-items file before owner sees output.
- `skills/abdo-builds-things/model-benchmark-known-answer/SKILL.md` — model/tool selection before generation spend: known-answer tests + credit measurement.

Hard gates stay: approved start/proof frame before render, agent QC before delivery, break-even math before production spend, no invented numbers.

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

<!-- text-placement-reel-2026-12-21 -->
## Text Placement — أماكن الكتابة (owner order 2026-12-21, reel عبدالرحمن خالد)
Mandatory at plan + QC via `skills/platform-text-safe-zones/SKILL.md` (all video repos EXCEPT explainer;
reel gave positions qualitatively, pixels = measured MASTER 1080x1920):
- TEXT HOOK at TOP: pill/banner x140-760, y300-420; 2-line hook may extend
  to y560 only if pill zone insufficient — declare which; never below eye line.
- EYE-LINE LOCK: eyes y≈640 (band y600-700, face y560-900), eye y within
  ±20px across cuts AND zoom/punch-in; zoom scales around the eye line.
- CAPTIONS lower-middle: x140-760, y990-1240, word-by-word synced.
- GREEN SAFE ZONE: MASTER x120-888, y288-1248 (below y840 x120-780).
- RED ERROR ZONE = HARD VETO / QC hard fail: top y<288, bottom y1248-1920,
  right rail x780-1080 below y840 — no text, no eyes/face-critical, no
  product-critical content there under any circumstances.
Source: https://www.facebook.com/reel/1546305397326050/ (2026-12-14 as shown).
