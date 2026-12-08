# Roadmap — Month 1

Last updated: 8 Dec 2026

**Where we are:** week 1 is done and `v0.1.1` is ready for testers (8 Dec). Weeks 2–4 moved back by 2 weeks (decided 8 Dec), so v1.0 is now due Thu 31 Dec. Next: week 2 starts Sun 13 Dec.

**Month-1 goal:** ship Raphael7 v1 to GitHub + PyPI and get the first people trying it on their own (test or de-identified) messages.

Rhythm: ~20–30 h/week. Weeks run Sunday to Thursday; Thursday is for wrap-up (review, fixes, tag), not new features. Each week ends with a tagged release, so something works even if a later week slips. Outreach runs in parallel and is tracked outside this repo.

Status: ✅ done · 🔄 in progress · ⬜ not started · ⏸ waiting on someone

Who: 🤖 Claude · 👤 Sanja · 🤝 together. Claude builds and Sanja reviews, so a 🤖 task is ticked only after Sanja has reviewed it. 👤 tasks need Sanja's accounts, decisions or HL7 experience.

| # | Dates | Focus | Release | Status |
| --- | --- | --- | --- | --- |
| 1 | Mon Nov 23 – Thu Dec 10 | Parser, sample corpus, `raphael7 scan` | `v0.1.1` | ✅ |
| 2 | Sun Dec 13 – Thu Dec 17 | `raphael7 diff`, snapshots, `raphael7 test`, ADT → FHIR | `v0.2` | ⬜ |
| 3 | Sun Dec 20 – Thu Dec 24 | ORU + ORM → FHIR, IL Core validation | `v0.3` | ⬜ |
| 4 | Sun Dec 27 – Thu Dec 31 | HTML report, docs, benchmark, release | `v1.0` | ⬜ |
| — | Sun Jan 3 | Month-1 review, pick month-2 focus | — | ⬜ |

---

## Week 1 — Nov 23 to Dec 10 · `v0.1.1` ✅

**Goal:** a tolerant parser and `raphael7 scan` that groups a synthetic corpus by variation and flags outliers.

- [x] 👤 Pick the license: Apache-2.0
- [x] 🤝 Create the public GitHub repo (`sanjahauz/raphael7`)
- [x] 🤖 Repo setup: `uv`, `src/raphael7/` layout ([PROJECT_PLAN §5](PROJECT_PLAN.md#5-technical-design)), Typer CLI stub, pytest, ruff, CI (lint + tests)
- [x] 🤝 Spike (≤ 2 h): can hl7apy's (MIT) v2.x structure definitions be reused as data? 🤖 investigates and recommends, 👤 decides; write the decision down
  - **Decision (23 Nov):** no hl7apy dependency, and no field names in v1. `scan`, `diff` and `test` work on positions (`PID-5`). The parser needs no structure definitions; only reports and a future validator would.
  - **Why:** Sanja's earlier experience with hl7apy: mistakes in its field definitions, and slow. Its code rebuilds each element's structure every time the element is created, with no caching. Its definitions are positional Python tuples, one full copy per version (~16k lines for v2.5), which are hard to check against the spec. Max lengths are missing (`-1` for 2,095 of the 2,120 v2.5 fields), and optionality is only a min/max count.
  - **If we add field names later** (e.g. the week-4 HTML report): build them from the spec, using hl7apy at most as a cross-check, as flat tables per version covering only the segments we use. `fields.tsv` (seg, seq, name, dt, len, opt, rep, table), `datatypes.tsv` (dt, seq, name, dt, len, table) and `messages.txt` in the spec's own notation (`ADT_A01: MSH [{SFT}] EVN PID …`). Load them once into a dict keyed by `("PID", 5)`; the parser never uses them.
- [x] 🤖 Parser
  - [x] Encoding characters from MSH-1/MSH-2 (no hard-coded `|^~\&`)
  - [x] Fields, repetitions, components, subcomponents; escape sequences
  - [x] `\r`, `\n`, `\r\n` terminators; strip MLLP framing; batch files (FHS/BHS) and one message per file
  - [x] Strict mode (raise) and tolerant mode (record warnings, keep going)
  - [x] Serializer + Hypothesis round-trip test: `parse(serialize(m)) == m`
- [x] 🤝 Synthetic sample corpus in `samples/`: ADT, ORU and ORM from 2–3 made-up "vendors", with Z-segments, moved fields, missing segments, odd terminators and a few broken messages. 🤖 generates, 👤 checks that the variations look like real feeds
- [x] 🤖 `raphael7 scan <folder>`
  - [x] Signature: MSH-9 type/trigger, MSH-12 version, ordered segment IDs (repeats collapsed), populated field positions
    - **Decision (24 Nov):** a field holding only `""` (HL7 null) counts as populated.
    - **Why:** the spec says `""` means "delete the stored value" and empty means "not sent", but senders use `""` inconsistently. Scan records only that the sender put something there, so a vendor switching between empty and `""` shows up as a variant.
  - [x] Exact-signature clusters
  - [x] Shapes per sender, near neighbours across senders
    - **Decision (25 Nov):** group by sender first (MSH-3 + MSH-4) and message type. A shape is version + segment order; inside a shape, count how often each field is filled. Jaccard is used only to show the closest shape from other senders.
    - **Why:** measured on `samples/`: the OBX-8 split (0.98), vendor B's 2.5 drift (0.97), the unescaped delimiter (0.98) and vendor A vs C ORM (0.94) all score alike, so one similarity threshold cannot tell same-shape from drift, broken or another sender. MSH-3 + MSH-4 because one sending system is one application at one facility (Sanja).
    - **Decision (25 Nov):** a field filled only in some messages because of the data (e.g. OBX-8, the abnormal flag, empty when every result is normal) is one shape, not two. Exact clusters stay split; near neighbours joins them and the report shows "OBX-8 sometimes filled".
    - **Why:** inside one message a field already counts as filled if any occurrence has it (one OBX with `L` is enough). Across messages the same rule applies: whether a patient has an abnormal result says nothing about how the vendor built the feed.
  - [x] Outliers (rare segment order, other version, missing fields, rare parse issues, files without messages), Z-segment list, field-usage stats
    - **Decision (25 Nov):** cut-offs. Segment order used by 20% or less of the feed is odd (vendor A: 3 of 29 results with an extra NTE). A parse issue in half the feed or more is a habit, reported once (vendor B's `\n` in all 60). A message leaving 2 or more fields empty that all others fill is cut short (`truncated.hl7`), compared only when there are at least 3 others.
  - [x] Terminal report (Rich) + `--json`, opening with a summary of counts
- [x] 👤 Tag `v0.1`
- [x] 🤖 Ready for testers (Thu 10 Dec, moved from 26 Nov), before outreach starts
  - [x] README quick start: `uvx --from git+https://github.com/sanjahauz/raphael7@v0.1.1 raphael7 scan <folder>`, and how to read the report
  - [x] Privacy note: no network calls; the report holds positions, sender names (MSH-3/4) and file names, never field values; real file names may contain MRNs
  - [x] GitHub issue template for feedback: summary + `--json`, never the messages
  - [x] Version in `pyproject.toml` matches the tag: `0.1.1`, tagged `v0.1.1` 👤 after the merge
    - **Decision (8 Dec):** leave `v0.1` where it is and tag `v0.1.1`, instead of moving `v0.1` onto the bump.
    - **Why:** `v0.1` is already on GitHub. Moving it means force-pushing a published tag, so anyone who fetched it would get a different commit under the same name.
  - [x] Scan never shows message text: a segment ID is kept only if it is 1–3 letters or digits followed by `|` (`Pid|1` → `Pid`); anything else shows as `???`
    - **Why (8 Dec):** a raw newline inside a value (OBX-5, NTE-3) puts text on its own line, which the parser reads as a segment ID (`JOHN SMITH 123456789`, or just `Joe`).
  - [x] Clean install check with `uvx` from git

**Suggested order**

| Day | Work |
| --- | --- |
| Mon | License + GitHub repo 👤; repo setup, CI 🤖; hl7apy spike 🤝; parser 🤖 |
| Tue | Synthetic corpus 🤖, realism check 👤; signatures + exact clusters 🤖 |
| Wed | Near neighbours, outliers, stats, terminal + JSON output 🤖; tag `v0.1` 👤 |
| Tue 8 – Thu 10 Dec | Wrap-up: ready for testers 🤖, review 👤 |

**Exit criteria**
- `raphael7 scan samples/` shows the main clusters, the "vendor" variants as close neighbours, and the broken messages as outliers with warnings
- Round-trip property test passes; CI green

**Watch:** only synthetic data goes in `samples/`, never real patient messages.

---

## Week 2 — Dec 13 to Dec 17 · `v0.2` ⬜

**Goal:** turn chosen messages into regression tests, and produce the first FHIR resources from ADT.

- [ ] 🤖 `raphael7 diff <a> <b>`: field-level diff between two messages, and between two clusters (by signature)
- [ ] 🤖 `raphael7 snapshot <msgs>`: save messages as fixtures with expected parsed values (and FHIR output once mappings exist)
- [ ] 🤖 `raphael7 test` + pytest plugin: fails when parsing or mapping output changes; clear diff on failure; command to accept the new output
- [ ] 🤖 FHIR scaffolding in `src/raphael7/fhir/`: one module per segment/resource, table-driven code mappings, R4 Bundle output
- [ ] 🤝 ADT → Patient (PID) and Encounter (PV1), following the [HL7 v2-to-FHIR IG](https://hl7.org/fhir/uv/v2mappings/). 🤖 implements, 👤 reviews the mapping choices
- [ ] 🤖 `raphael7 fhir <msg>` for ADT
- [ ] 👤 Tag `v0.2`

**Suggested order**

| Day | Work |
| --- | --- |
| Sun | `diff` between two messages and between two clusters 🤖 |
| Mon | `snapshot` 🤖 |
| Tue | `test` + pytest plugin 🤖 |
| Wed | FHIR scaffolding, PID → Patient, PV1 → Encounter, `raphael7 fhir` 🤖 |
| Thu | Wrap-up: mapping review 👤, fixes 🤖, tag `v0.2` 👤 |

**Exit criteria**
- Changing a parser or mapping detail makes `raphael7 test` fail with a readable diff
- `raphael7 fhir` turns the sample ADT messages into a Patient + Encounter Bundle

---

## Week 3 — Dec 20 to Dec 24 · `v0.3` ⬜

**Goal:** cover ORU and ORM, and validate output against IL Core.

- [ ] 🤝 ORU → Observation (OBX) + DiagnosticReport (OBR). 🤖 implements, 👤 reviews the mapping choices
- [ ] 🤝 ORM → ServiceRequest (ORC/OBR). 🤖 implements, 👤 reviews the mapping choices
- [ ] 🤖 `--profile base|il-core` output option
- [ ] 🤖 `raphael7 validate --profile il-core`: wrap the official FHIR Validator (`validator_cli.jar`) with the `il.core.fhir.r4` package; optional dependency; clear message when Java is missing
- [ ] 🤖 FHIR snapshot tests for all three message types
- [ ] 👤 Tag `v0.3`

**Exit criteria**
- ADT, ORU and ORM samples convert, and the output passes IL Core validation (or every remaining error is listed as a known gap)

**Watch:**
- The validator needs Java. Keep it optional, so `scan`, `diff` and `test` work without it.
- The v2 → FHIR long tail: only ADT, ORU and ORM ([PROJECT_PLAN §9](PROJECT_PLAN.md#9-risks-and-how-to-handle-them)).

---

## Week 4 — Dec 27 to Dec 31 · `v1.0` ⬜

**Goal:** a polished, installable release.

- [x] 🤖 Check that the name `raphael7` is free on PyPI (free on 23 Nov; `pons` was already taken by another project)
- [ ] 👤 Create the PyPI account and API token; reserve the name early in the week
- [ ] 🤖 Static HTML report for `raphael7 scan` (Jinja2): clusters, outliers, Z-segments, field usage
- [ ] 🤖 Benchmark: scan 1M synthetic messages on a laptop (streaming + multiprocessing); publish the numbers in the README
- [ ] 🤖 README (quick start on the sample corpus), docs for each command
- [ ] 🤝 Demo GIF: 🤖 writes the demo script, 👤 records it
- [ ] 🤝 Publish `v1.0`: 🤖 prepares the release, 👤 publishes; check that `pip install raphael7` / `uvx raphael7` works on a clean machine
- [ ] 🤝 Short write-up: the problem, what Raphael7 does, benchmark numbers. 🤖 drafts, 👤 edits and publishes

**Exit criteria**
- Raphael7 `v1.0` on GitHub + PyPI with README, benchmark and demo GIF
- Installs and runs `raphael7 scan` on the sample corpus on a clean machine

---

## Month-1 review — Sun Jan 3 ⬜

- [ ] 🤝 Check against the success criteria ([PROJECT_PLAN §8](PROJECT_PLAN.md#8-success-criteria))
- [ ] 👤 Pick the month-2 focus from the [candidates](PROJECT_PLAN.md#month-2-candidates-choose-from-user-feedback-not-in-advance) (engine-lite, AI mapping helper, Mirth channel analyzer, drift monitoring), based on user feedback rather than chosen in advance
- [ ] 🤖 Write the month-2 roadmap here
