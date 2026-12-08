# ANDY V1 — Architecture and engineering log

Status: updated 2026-12-06. Development record, not a public release announcement. The decision dated 2026-12-06 governs the current implementation order.

## Stable design principles

- One common application core for macOS and Windows; separate local instance configuration and research workspaces.
- Port neutrality: network endpoints are configurable; functionality and authorization follow explicit roles and workspace access, never an absolute port number.
- Preserve established UI navigation, sorting and interaction patterns. Changes to these require explicit agreement. Cards and Ratings should open inside the app by default; a deliberate external-tab action is available in the header.
- Central, visible loading indicators; real processing stages rather than artificial progress. Load only what the current view needs; separate expensive calculations from presentation. Do not introduce redundant caches or runtime guards without demonstrated need.
- Preserve original research evidence. Historical records must not be rewritten or silently reinterpreted. A problematic record must not prevent unrelated evidence from remaining accessible.

## PORT-NEUTRALITY — mandatory runtime contract (2026-12-06)

A port is a configurable network endpoint, not an instance identity, feature flag or authorization credential. The configured initial port (e.g. in .vscode/launch.json), the effective runtime port and the instance role are distinct. A main Studio instance launched on any supported free port must expose the same functions as the equivalent Studio instance on 8080. A child/parallel instance may have deliberately different permissions, but these must follow its explicit role and workspace access, not an absolute port number or merely the difference from the configured initial port. Two independent writable workspaces may each have a main instance on different ports.

**Observed case:** on MAC1, Replay's Delete button was absent on 8084 and present after changing the launch configuration to 8080 (native screenshots, 06.12.2026). The prior source diagnosis identified replay_delete_allowed in andy_match_purge.py: the Studio branch requires cfg.port == 8080, in addition to archive/root conditions. The old restriction may have served a legitimate multi-instance protection purpose; its assumptions no longer match freely configurable ports. This is a confirmed visibility difference, not a destructive-operation test. 8080 remains the project's current working/test configuration, not a product requirement or a permanent fix.

**Scope for Physical Data Separation / Multi-Workspace:**
- Inventory absolute-port conditions, URL construction and instance/child launch contracts across Replay/Delete, Transfer, Resume/Refund, Doctor, Settings and detached views/Observer synchronization. Investigate before changing; do not assume all UI problems are port-related.
- Use existing explicit instance roles, workspace identity/access and actual operation-specific constraints. Preserve genuine read-only/archive protections and checks for the affected active match. Do not equate an externally located data root with read-only access. Verify concurrency semantics against the real existing implementation before modifying destructive operations.
- Derive links and child endpoints from actual runtime configuration; legitimate default ports, socket binding and routing are not prohibited. No new port registry, redundant runtime guards or blanket removal of protections.
- Acceptance: same role, workspace and permissions on 8080, 8081 and 8084 yield equivalent function availability and behavior; explicitly different roles/read-only access retain intended restrictions; parallel processes sharing a workspace and separate writable workspaces remain distinguishable. Use disposable fixtures for destructive-operation tests. Include actual browser visibility and action outcomes, not merely server startup or source equality. Windows/macOS acceptance remains pending.

This is not a new fourth architecture project: it is part of the three bounded projects already agreed. See the [development policy](ANDY_DEVELOPMENT_REGRESSION_POLICY_2026-11-21.md) and [Making-of MO-17](ANDY_MAKING_OF_STORIES_20261130.md). The earlier FEATURE-GATE-01 incident on 21.11.2026 demonstrates that this failure class was already documented; the current case makes the general invariant explicit. No implementation or full audit is claimed here.

## Development milestones

| Milestone | Scope and status |
|---|---|
| V1-02B.1 / R01–R07 | Relative paths, code/data-root groundwork, platform compatibility, reduced repeat archive parsing, targeted replay, UI feedback, pagination and column sorting. Shared baseline tested on macOS and Windows. UI speed remains unsatisfactory despite backend improvements; full load-on-demand is deferred. |
| R08 | Shared model match-history modal for Cards and Ratings, showing opponents, weight classes and results. Settings loading indicator. |
| V1-02B.2a | Prepare physical data separation, use existing path adapters, preserve default in-app Cards/Ratings navigation. External data copy verified in a test environment, not yet activated as a production workspace. |
| R09 | Remove hard-link dependency from live start and completion file publication; reuse the existing match lock and atomic rename. User confirmed installation. |
| R10a | Variable Go-to-Chess ratio: isolated engine and data pilot. Native macOS run of corrected pilot: 17 schedule/SQLite tests and 15 native tests passed. No production installation. |
| R10b | Arena configuration, replay/observer, series, rematch and Factory integration candidate. 37 offline contract tests passed in reconstructed environment; 19 native tests pending. First macOS attempt stopped before tests because two UI source files differed from the reconstructed baseline. R02 of pilot supports three-way reconciliation of those two files **in a temporary copy only**, and stops on a merge conflict. Tested with synthetic non-overlapping edits and an overlapping conflict; actual local merge remains unverified. |
| R10c / R10 release | Pending: rule-profile-aware ratings, cards, statistics, model match history, research/lab, historical Doctor compatibility, transfer and complete native end-to-end acceptance. Do not enable variable profiles in production until integrated. |

## R10 — rule profiles and alternating Go moves

The ratio is expressed as Go : Chess, with 1:1 the default. Go moves must alternate between the two actors, never give one actor two consecutive Go moves. Preserve the existing 1:1 main-phase order (White Chess, White Go, Black Chess, Black Go); additional Go pairs alternate White/Black. For example, 3:1 extends that cycle with two additional White/Black Go pairs. Go-only continuation after closure of the chess layer must also alternate. The pilot covers 2:1, 3:1 and 5:1.

The candidate uses existing x_go_moves and records the ruleset version and round_action_index; historical v1.1 and new variable v1.2 profiles remain distinguishable. The event index X is not a calculated multiple of round number. Match identity, round, action slot, actor, game phase, and API attempts are distinct. Resume and Refund must recover the exact position and next actor. No new SQLite table or historical rewrite is planned; configuration and state are transported by existing evidence structures.

The existing 1:1 flow is the compatibility reference. Ratings currently assume 1:1 in parts of their calculation; merely exposing the UI parameter would therefore be insufficient. Separate rating profiles by ratio are proposed, subject to scientific validation. Model cards and statistics must expose the configuration and distinguish comparable denominators. Rule version and ratio must survive export and import. Historical proof compatibility must be established through replay equivalence rather than blindly adding new engine hashes.

### Foundational research hypothesis and mandatory architectural invariant

From the inception of ANDY, a central research hypothesis has been that increasing the number of Go moves relative to chess moves (2:1 and above) can produce substantial, potentially nonlinear shifts in strategic behavior, functional intelligence, error patterns and resource consumption across both game layers. The ratio is therefore an independent experimental variable, not merely a UI preference or a later optional feature. The hypothesis is not established by a single game; its causal and comparative evaluation is deferred until controlled experiments are needed.

Architecture acceptance requirements:

- Preserve 1:1 as the historical reference and default; support higher positive integer Go:Chess ratios through a common engine schedule, with alternating Go actors. No module may derive action order from a hard-coded 1:1 assumption.
- Persist the configured ratio and ruleset identity for the entire match, including resume, refund, replay, observer evidence, workspace copies and transfer. Keep actual executed Chess and Go moves, API attempts and event indices distinct from scheduled action slots; early termination and closed game layers may change the realized ratio.
- Make the ratio available as a first-class comparison and filtering dimension in Ratings, Model Cards, model match history, Data & Stats, Living-Lab, series and Factory. Do not silently pool non-comparable rule profiles into a single rating population. Preserve raw evidence, including unexpected model failures, rather than automatically adapting prompts to suppress them.
- Use the existing data and application contracts wherever possible; avoid new parallel persistence systems or fixed ratio-specific implementations. New workspace and public-release architecture must preserve these capabilities.
- Complete R10 integration and offline compatibility checks before continuing physical data separation. Architecture acceptance does not require more paid API matches, a research campaign, or proof of the hypothesis now.

A first interactive 2:1 sandbox match was reported on 2026-12-05. It provides preliminary feasibility evidence and a motivating observation of unexpected chess errors, not causal proof. Full R10b native test output and downstream R10c/transfer acceptance remain outstanding.

### Making-of / test lessons

- The initial native closed-chess test used a position with kings and a bishop, which was already drawn for insufficient material. Correcting the test to capture a rook (not changing the engine) led to all 32 R10a tests passing.
- R10b first-run baseline mismatch concerns the arena and replay UI modules. An exact-source comparison or conflict-free three-way merge is necessary; a hash mismatch alone is not evidence that local changes are erroneous.
- R10b R02 local merge mechanism is confined to the offline pilot. No production source, database, or evidence is changed. Native R10b result remains open.
- Backend benchmark gains did not automatically translate into a faster interactive UI. Future architecture must reduce work done on ordinary view opening rather than merely optimize repeated full calculations.

### R10c — rule-profile projection pilot

- A common read-only rule-profile adapter carries the documented Go:Chess ratio and ruleset version; missing or contradictory metadata is visible and not assumed to be 1:1.
- Ratings V2 no longer rejects the entire board on a mixed ratio. Independent cohorts retain the existing formula and use opponent-strength history only within the same profile. Existing historical 1:1 is the default view. Unknown profiles are retained without quality scoring.
- The shared model-match modal exposes profile filtering; card detail displays profile participation counts (overall descriptive card statistics still pool configurations). Data & Stats and the archive browser have a profile filter. Living-Lab decision projections expose rule_profile, ruleset_version and go_moves_per_chess to the existing RFI query language, including v1.2 on the same board geometry.
- 88 selected offline tests passed on the reconstructed R09/02B.2a code tree and in the packaged temporary-copy pilot, including 11 new rule-profile tests. Chromium verified Ratings V2 profile switching. The exported first 2:1 sandbox match was recognized as 2:1 / v1.2 by the RFI Go decision projection (46 recorded coordinate decisions including rejected moves; no new model calls).
- R10c remains an offline pilot, not a production installer. The 19 native engine tests require the local chess dependency. Native Doctor compatibility with existing pinned proof hashes, full historical data regression, transfer, legacy ratings, observer-assessment RFI and native UI acceptance remain open. No further paid experiments are required for architecture acceptance. No research files or production code published here.
- The prior interruption left a partial working tree; work resumed from that tree and the test suite was rerun rather than assuming it had completed.

### R10c R02 — local source alignment

The first R10c native run stopped before tests: Cards index.html and Ratings V2 view differed from the reconstructed R09 baseline. The R02 pilot extends the existing temporary-copy three-way reconciliation (Arena and Replay) to these two files; HTML is not compiled as Python. Candidate source payloads and tests are byte-identical to R10c R01. The 88 offline tests passed with simulated non-overlapping edits in all four files; an overlapping Cards edit stopped the pilot. Source hashes in the test installation remained unchanged in both cases. Actual local reconciliation and 19 native tests remain pending. No production installation or data changes.

### R10c R03 — native test import

MAC 1 confirmed successful local reconciliation of all four UI files and 88/88 offline tests. The native block stopped during collection because the sibling test helper was imported as a top-level module, although tests is a Python package. R03 corrects the import to tests.test_v1_r10a_native and ensures the package marker in the temporary copy. The import failure and correction were reproduced in a minimal pytest package, and all 88 offline tests passed again. Application payload and UI merge bases are unchanged. The 19 native tests remain to be executed on MAC 1; the import correction is not a native engine acceptance result. No production changes or API calls.

### R10d — integration and historical equivalence pilot

MAC 1 confirmed R10c R03: all four local UI files reconciled in the test copy, 88/88 offline tests and 19/19 native engine, Resume, Observer, Refund, Replay and Factory tests passed. No production installation or data mutation.

R10d candidate:
- Decouple the current installed engine/runner file hashes from the historical Doctor source provenance. The pinned original report/log digests, recorded runner provenance, receipt/DB checks and native state-transition validation remain. The existing receipt engine_sha256 is the historical reference identifier; the explicit legacy native proof records the actual engine hash separately. Ordinary legacy approved reads keep the existing source/DB proof; new approval and frame generation perform native replay. Completed and STOP blueprints retain their native continuity proof. No broadening of the old recorded runner allowlist.
- The legacy exploratory Ratings board is explicitly limited to documented 1:1/v1.1; Ratings V2 provides separate variable cohorts. Missing or contradictory profiles are not assigned a historical rating. Observer-assessment RFI joins the documented physical match profile from current archive start metadata with the validated recorded evidence; this is match context, not a rewrite of the original request or X index.
- 97 selected offline tests passed on the candidate and in the packaged temporary-copy pilot. Six new tests cover physical profile resolution, conflicts, historical cohort isolation and Observer RFI. The historical legacy receipt projection on the available reference dataset returned the original 79-decision logical chain without an installed runner hash gate.
- The first actual 2:1 exported case was imported through the existing selective transfer staging function into a copy of the reference Data Core: 66 events, 131 original/API files byte-identical, six original Observer rows preserved, SQLite integrity OK, repeat preview classified as already present. All six Observer RFI assessments were identified as 2:1/v1.2. The documented physical historical 1:1 cohort retained the same 145 matches and identical match/event data before and after transfer. No full production activation or cross-device transfer was performed.
- Native R10d acceptance remains pending: the cumulative offline pilot runs 97 + 19 tests, then copies the stopped local archive into a temporary directory, compares ready documented 1:1/v1.1 frames with the old R09 implementation, and independently reconstructs existing active Doctor receipts without rewriting them. Absence of receipts is reported as a skip. The Linux environment cannot execute native chess tests. The pilot is not a production installer. Model Cards aggregate descriptions are still profile-spanning; full UI/transfer activation and overall R10 production acceptance remain open.

### R10 — native historical acceptance and installation candidate

MAC 1 confirmed the complete R10d cumulative offline pilot: all four local UI source merges succeeded, 97/97 offline tests, 19/19 native tests and 2/2 historical tests passed. 145 documented historical 1:1 matches yielded 10,937 identical replay frames compared with R09. The other 47 records were outside the ready documented 1:1 subset and were not reinterpreted. Two active historical Doctor receipts were independently reconstructed; the blueprint covered 269 decisions and its receipt was unchanged. No production code, database or evidence was modified by the pilot.

The cumulative R10 production code installer is now prepared for the R09 / 02B.2a baseline: 47 application files and five regular test files, with exact application payload from the accepted R10d pilot. Three reference-dependent native/historical test modules remain in the offline pilot. The installer uses the same local UI three-way reconciliation as the pilot, compiles changed Python files before writing and keeps a copy of previous code outside the installation. Installation, repeat installation, preservation of synthetic local UI changes and unchanged data sentinels were verified in a reconstructed environment; 97 offline tests passed after installation. No runtime guards, data migrations or further API matches. Windows without Git requires an exact UI baseline or separately reconciled source files. Production browser acceptance on MAC 1 and native installation on MAC 2/Windows are pending. Once accepted, proceed to V1-02B.2b external data-root activation. The variable Go:Chess ratio is a permanent architectural research dimension, not a requirement to conduct more experiments now.

## Original architecture roadmap (2026-12-05; historical planning)

## Decision 2026-12-06 — bounded architecture completion before final UI

**Current decision; supersedes the earlier UI-first pause and the subsequently discussed complete architecture stop.** The project lead chooses to complete exactly three remaining architecture projects early and in this order, then consolidate the UI once on the resulting architecture. This is a bounded change of sequence, not authorization for a general rewrite.

1. V1-02B.2b — Physical Data Separation: activate an external data root using the existing path contracts, with portable file operations, transfer and evidence equivalence.
2. V1-02B.3 — Multi-Workspace: independent datasets using one application codebase; select at startup initially, no unnecessary live-switch complexity.
3. V1-03 — Living-Lab-Separation: optional research module on the same core, not two divergent implementations.
4. Final UI restoration and consistency: complete the existing [acceptance checklist](ANDY_V1_UI_RESTORATION_2026-12-06.md), including the newly observed Observer clipping and unreadable embedded match table. Native full/split-window browser acceptance, then MAC2 and Windows synchronization.
5. Freeze a stable V1 baseline and return to concrete functional product maintenance. Public release and distribution remain downstream tasks, not authorization for further generic architecture work.

The reasoning is practical: each remaining structural project can again affect the UI; repeated final polishing before those structural changes has caused avoidable rework. Previously accepted behaviors are still binding throughout the three projects. Fix genuinely blocking defects as needed; final visual consolidation is deferred, not discarded. No unsolicited redesign, speculative guards, redundant cache, or unrelated refactoring. Use actual current sources and known-good visual references, keep original research evidence and the R10 variable rule-profile hook intact. Verify functional equivalence and affected UI after each project; distinguish isolated tests from native acceptance. The Go victory timing conflict is a separate open correctness item requiring explicit rule agreement; this sequencing decision does not change game rules or historical results.

**Making-of:** [MO-16 — Entwicklung im Zickzack](ANDY_MAKING_OF_STORIES_20261130.md). The decision records both substantive achievements and repeated regressions rather than treating test counts as product stability. No implementation or production acceptance is claimed by this documentation change.

## Earlier planned milestones (reference)

1. V1-02B.2b: activate external data root; verify transfer, process handling and portable filesystem operations.
2. V1-02B.3: multiple independent workspaces, initially select at launch. Each workspace keeps its database and evidence together. Code updates do not replace research data.
3. V1-03: optional Living-Lab / research edition on the same core, not a separate fork.
4. V1-04: public release structure, curated demo workspace, documentation and clear boundaries for private research material.
5. V1-05: Windows and macOS distribution; reproducible installation and cross-platform acceptance.

No private research data, API keys, or production source files are included in this document. The roadmap is subject to acceptance of the individual milestones.

## Persistent workspace projections — performance target (06.12.2026)

Project lead reports on MAC2: loading the Replay inventory in Settings / Export takes approximately 10 seconds, despite roughly half the MAC1 match inventory; repeated loading initiates another read. Startup spinner stutters on MAC1 only, not MAC2 or Windows (user observation, no independent device profiling). R15 source confirms that the transfer catalogue already uses run.io_bound(activity_archive_index), but invokes the full catalogue on each click. Cards/Ratings also repeatedly derive historical results; the detached Ratings snapshot shows that previously computed results can be reused.

**Design direction within Physical Data Separation / Multi-Workspace / Living-Lab-Separation, not a fourth project:** one reproducible, persistent, derived workspace projection (Replay/export catalogue, shared competition facts, Cards, Ratings, Data & Stats as appropriate; different scientific formulas/eligibility remain distinct). Original JSONL/SQLite evidence remains authoritative; derived data may be rebuilt. Load last valid results without another archive scan. At APP startup, asynchronously check actual source/method changes and prepare important views in the background only if needed; avoid blocking startup or active gameplay. Reuse an existing mechanism where possible; one coordinated worker per workspace rather than per view/process, no independent caches or new speculative guards. A separate process for CPU-heavy work is a candidate, not an implemented choice. Event-driven refresh after completed matches, imports/deletions, relevant Doctor/Resume changes, relevant tariff/method changes; aggregate batch changes. Avoid recomputation on view opening, filtering, language/theme changes alone. Preserve original evidence, exact scope and profile semantics; derived snapshots must identify source revision and calculation method, display stale/refresh state when necessary, and never be mistaken for authority. Verify actual timings, repeated-view reads, concurrent instance behavior and unchanged outputs before claiming performance improvement.

R16 only supplies missing existing loader feedback during export inventory loading; it does not speed up the archive read or implement persistent projections. MAC1-only startup jitter remains separate diagnostic work: compare native startup timing, browser rendering and process workload before altering global animation or z-order. No global loader redesign authorized.

## Producer · Digital Sovereignty design target (08.12.2026)

Producer is an optional private feature; the public Light build and APP core must remain functional without it. Preserve common workspace resolution, central read-only match/revision/event access, existing brand assets and provider bridge. Replay truth remains authoritative; editable direction JSON references original events and never rewrites them. Source locks and reversible creative locks are distinct. Use the existing JSON store where adequate; no speculative migration or second source of truth.

Design for local manual editing and playback of existing productions without an active AI connection or subscription dependency. AI model/provider selection is optional and central; API usage incurs separate transparent costs. Portable direction JSON, assets, source revisions and compatible renderer versions support independent project transfer, archival and reproduction. Local frame-accurate MP4 export is a target, not an accepted implementation. Optional downstream publishing adapters (YouTube etc.) must not be required for playback, editing or local export; adapter failure must not invalidate an existing production. Reuse the same renderer for preview and export where feasible; avoid parallel regie engines. No mandate to duplicate a general video editor or introduce additional guard layers without demonstrated need.

Future acceptance: open a saved production offline with referenced local resources; edit creative elements without modifying source evidence; transfer a project between workspaces; render a reproducible local export; isolate a failed publishing integration from production. These are future verification criteria, not test results. Existing workspace/bridge priority and feature separation remain unchanged. [Motivation / Making-of MO-20](ANDY_MAKING_OF_STORIES_20261130.md#mo-20--from-software-dependency-to-digital-sovereignty-08122026).
