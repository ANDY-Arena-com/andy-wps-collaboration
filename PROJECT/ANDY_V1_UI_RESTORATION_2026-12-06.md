# ANDY V1 — UI restoration & consistency (Priority 1)

Status 2026-12-06: partially implemented, native UI acceptance open. The revised sequence below supersedes the earlier UI-first pause. R10 variable Go:Chess rules, original evidence and historical compatibility must be preserved.

## Current priority decision — 06.12.2026

The project lead has revised the sequence: complete Physical Data Separation, Multi-Workspace and Living-Lab-Separation first, then final UI consolidation on the resulting architecture. The original UI-first order below is retained as historical context, not the current gate. All acceptance items remain open until actually verified. Blocking defects can be fixed during the three projects, but cosmetic polishing and unrelated redesign are deferred. See [current architecture decision](ANDY_V1_ARCHITECTURE_2026-12-05.md).

Native feedback on R11 and its model-details follow-up:
- O11 — Observer height: removing inner scrollers did not ensure that the embedded content fits. The screenshot shows the three comparison charts clipped at the lower expander boundary before Economy. Restore correct content height and ensure the last chart and all controls are reachable through the shared outer scroll area, both during initial load and subsequent updates, at full/split-window widths. Do not solve clipping by reintroducing the unwanted nested scrollbars.
- S08 — Embedded match-history contrast: in the DARK model-detail History & Assignment tab, the table body and filter area render white with nearly white text. The standalone match-history modal had a readable dark appearance. Ensure foreground and background are inherited or defined consistently in the actual embedded context, verify all existing themes (particularly DARK and BROWN), including filter labels, table rows and state changes. Preserve shared component functionality; do not rebuild it as a separate table.
- These two native observations invalidate any earlier suggestion of full visual acceptance from isolated Chromium fixtures. Exact implementation causes remain to be verified against current source. No screenshots, raw research evidence or production code published by this documentation change.



## Arena
- A01–A03: restore board scaling with cockpit visible on the right; do not wrap cockpit below board. Explicit hide/show remains available.
- A04: header controls (Start/Pause/Stop/timer/etc.) must never overlap.
- A05: Arena and Observer must be usable side by side in separate browser windows.
- A06: verify layout across existing themes, in particular BROWN and DARK.
- A07: revise the New Match Go:Chess selector; exact interaction design remains to be agreed. Preserve 1:1 default and alternating Go schedule.

## Observer
- O01–O03: remove newly introduced nested vertical scrollbars; restore established expander dimensions and one overall vertical scroll area, with content reachable without clipping.
- O04–O07: keep the three AI assessment columns and Chess/Go/ANDY charts side by side, scale together instead of stacking. No clipped content at narrow desktop widths.
- O08: preserve existing navigation/header/expander interactions.
- O09–O10: investigate and fix the reported NiceGUI empty slot stack error in andy_observer_pulse01.py at ui.timer creation. Verify live and replay updates, including detached Observer windows. Check evidence completeness separately; the traceback alone does not establish a game-engine or storage failure.

## Navigation and shared components
- N01–N02: open the corresponding actor's existing Model Card directly from Observer, using the shared implementation.
- N03–N04: Cards and Ratings open inside the app by default, external tabs only on explicit request.
- N05: preserve shared Model Match History, including opponents, weight classes, rule profiles and results. Model Card and Match History are distinct functions.
- N06–N07: retain technical model identity (provider/API ID) and match context, including during live matches. Opening/closing a card must not interrupt game/Observer.
- T01–T07: unify existing external-tab buttons across applicable modules (Observer, Cards, Ratings; Data & Stats and Living-Lab where supported). Proposed shared header convention: same external-link icon, size, style and localized tooltip, upper right before close. Preserve current view context and Observer synchronization; do not introduce new tab workflows without agreement.

## Settings
- S01: reduce explanatory text and unused vertical space above model table; retain essential information and controls.
- S02: model list is primary content; allocate adequate height at normal and split-window dimensions.
- S03: fix clipped lower rows/scrolling, ensure every model and its actions can be reached.
- S04: preserve model registration, search, technical identities, status, Match Coverage, Logos/Brands and Transfer tabs. No unrelated settings redesign.
- S05: retain centrally visible loading indicator, especially on MAC 2.

## Preserve previously accepted UI behavior
- L01: central, clearly visible loaders for Home and heavy views; Ratings uses actual Load / Calculate / Display stages, not simulated progress.
- L02: preserve normal gameplay/API status bars in their established positions. No new overlay blocks after loading is done.
- R01: Replay sorting via table headers over complete results; no replacement sorting dropdown. First/previous/next/last page controls and all records accessible.
- R02: retain model match history and rule profile filters introduced in R08/R10; historical 1:1 remains default, no silent pooling of rating cohorts.
- R03: preserve intentional external-tab controls and in-app navigation; test in both contexts.

## Live match information and match identification

- I01: add an information (i) button to the live Arena header, consistent with Replay. Use the same shared read-only match information component for live and replay; expose the actual effective match configuration, including both actors' settings, budgets, output caps, awareness, strategies, rule version, Go:Chess ratio and other recorded match parameters. Do not display current defaults as historical facts. Do not pause or interrupt the running game; no secrets or API keys in the dialog.
- I02: make weight classes and Go:Chess ratio readily recognizable in live/replay/Observer context, not only inside detail dialogs. Use concise consistent labels such as Go:Chess 2:1, with historical unknowns explicitly marked. For asymmetric budgets, retain each actor's weight class rather than invent a shared class.
- I03: add weight-class display and filtering to Replay and other relevant match listings; expose Go:Chess display and filtering alongside it. Use existing common classification and rule-profile adapters, preserve existing column-header sorting and pagination, and apply filters to the full result set before pagination.
- I04: retain profile/weight information in Cards, model match history, Ratings, Data & Stats and Living-Lab where applicable. Series/Factory retain configured profiles. No new classification formula or duplicated data store.
- I05: include these changes in the priority-one UI acceptance on MAC1, then synchronize MAC2 and Windows. After this bounded UI round, return to the planned physical data separation and architecture work; no additional research or redesign cycle.

## Import and export acceptance

- T08–T10: expose weight class (per actor when asymmetric) and documented Go:Chess profile in the existing transfer selection; filter across the full match inventory before pagination, retain column-header sorting and allow existing individual/multiple/all-filtered selection workflows.
- T11: import preview identifies the matches, models, weight classes and rule profiles where known, plus counts and existing/conflicting records. Unknown historical metadata stays unknown.
- T12–T14: retain centrally visible actual progress, consistent controls, accessible scrolling and a clear completion summary; preserve existing import conflict and duplicate semantics, no new guard system.
- T15: verify native cross-platform exchange among MAC1, MAC2 and Windows using a small mixed historical 1:1 and new 2:1/3:1 sample, including an Observer-bearing case and a resumed match. Verify IDs, original configuration, rule versions, raw JSONL/API evidence, Observer rows, revision/Refund lineage, timestamps and X positions; compare replay and profile attribution before/after, and check repeat import. Do not silently overwrite conflicting evidence.
- Distinguish existing diagnostic Case exports, selective match-transfer bundles and future complete workspace copies. Check the existing supported import/export contracts rather than assume every export is an import format. Full workspace relocation belongs to V1-02B.2b, not this UI round. No new export format, transfer redesign, or paid games required. R10d verified one real 2:1 case in a copied reference Data Core; cross-device native acceptance is still open.

## Priority 1 — Go victory timing in variable profiles

A real 2:1/v1.2 case reviewed on 2026-12-06 exposes a rule-design conflict, not a UI-only defect. White reached 72 control points at executed decision X195 (Go f2), with 1,317 tokens remaining. The engine logged game_over_after=false. Black executed X196 (Chess) and X197 (Go); White still had 72 points. At X198 White exceeded its budget by 1,397 tokens; the move was not executed, and the original match ended as budget TKO. The R10 engine explicitly checks the Go threshold only at the actor's final Go slot in the round (remaining_go == 1); the v1.2 AI prompt states that same rule. Thus the original result is consistent with the currently implemented rule, but the timing is questionable for an alternating schedule.

Proposed correction, pending explicit game-rule agreement: test the active actor's control threshold immediately after each successfully executed main-phase Go action, rather than only after its final Go slot. Preserve the existing setup behavior, 1:1 semantics, budget-before-execution rule, and original v1.2 evidence. Clarify handling of control gained on the opponent's action and pass actions. Version the revised rule explicitly if adopted, and make engine, prompts, replay/resume, observer and rating profile identity agree. Add offline tests for reaching 72 on first and later Go slots, legal execution within budget, and budget overshoot before execution. Retain the original match result and log as recorded; any counterfactual evaluation must be separately labeled. No new paid test match or historical rewrite is needed. This is a separate rule-correctness item preceding further architecture work, not permission for unrelated engine changes. No code change yet.

## Acceptance and working method
1. Compare actual current MAC1 source/UI with known good versions rather than assume every regression originated in R10 (Observer scroll behavior changed earlier).
2. Fix layout and UI delivery only. No further engine, data-schema, rating-formula, cache or guard changes; do not alter original evidence. No paid API matches needed for layout checks.
3. Check native browser behavior at full-screen and side-by-side sizes, BROWN and DARK themes, Observer in-app and detached, live/replay contexts, Settings, Cards and Ratings. Capture before/after screenshots. Check interpreter configuration separately if still relevant (startup log showed inconsistent-looking Python paths; cause not verified).
4. Retain R10 offline and historical acceptance as reference; add targeted UI regression tests. Do not equate passing backend tests with visual acceptance.
5. MAC1 first, then MAC2 and Windows after acceptance. Resume architecture only after user approves restored UI.

Open design decisions: exact Go:Chess selector, exact placement of actor Model Card trigger, and applicability of external-tab controls in modules that do not yet support them. No code change or UI fix is claimed by this document.

## R11 implementation candidate

R11 UI restoration package prepared on reconstructed R10 baseline (18 code/test files). Settings uses one content scroll container, reduces explanatory text, removes conflicting table height limits and restores theme-aware Transfer. Arena retains side-by-side board/cockpit and removes the narrow-screen stacking rule; header track sizing addresses overlapping controls. Observer restores fitted DOM iframe heights from the earlier implementation, retains horizontal comparison columns, and enters the original NiceGUI slot before creating the delivery timer. Actor Card links reuse the existing Cards document via exact configured/observed route identity where available. Live information, common Replay and export filters, and case import preview expose recorded weight class and Go:Chess metadata; no inference for missing values. 43 selected regression tests passed, including updated scroll contract; Chromium layout fixtures passed at 1440x820, 800x690 and 650x650. The full composed Observer host built and passed JavaScript syntax checking. Actual exported 2:1 case preview returned Super Heavyweight / 2:1. Installer check/apply/repeat on reconstructed source succeeded. Native NiceGUI/browser acceptance, actual local source reconciliation, full common live/replay info renderer, complete tab button uniformity and profile coverage in special historical rows and other views, actual cross-device transfer and final Go selector design remain open. No engine, rating formula, database migration or original evidence changes. Go victory timing is explicitly separate. Architecture remains paused.

## R11 follow-up — model tariffs and match history

Settings model detail: approved tariff versions now appear in a compact table above the editing form, most recently approved first; validity (current, expired or future) remains distinct from approval. Exact provider/API model route, input/output and all existing cache rates, validity interval, source and template/deactivation actions are retained. Reference prices, drafts and disabled versions are separate. No tariff calculations or stored records changed. An overall median input/output price comparison is deferred pending agreement on comparable routes, scopes and time periods.

History & Assignment now embeds the existing shared Cards/Ratings match table on demand for the exact provider/API model route, with weight classes, opponents, result and Go:Chess filters. The former assignment information remains in a collapsed section. The common logical competition projection is read only when this tab opens; no rating calculation or API requests. The iframe fits its content height, leaving vertical scrolling to the existing outer Settings dialog. 31 selected regression tests passed, including four new tests; Chromium verified the 30-row embedded table, filtering, theme inheritance, dynamic height and existing modal open/close. Actual MAC1 NiceGUI browser and full archive query acceptance remain open. R11 follow-up installer contains four code/test files; installation and repeat installation verified on a reconstructed baseline. Architecture and Go victory timing work remain separate.

## Port-dependent feature visibility — 06.12.2026

MAC1 native feedback confirms that Replay Delete is absent on port 8084 and visible on port 8080. The preceding source diagnosis identified the fixed Studio port predicate in replay_delete_allowed. The project lead chooses 8080 as the current working and UI verification baseline, not a permanent application limitation. Recheck existing UI fixes on that baseline before touching working components. Do not attribute clipping, theme contrast or other layout defects to the port without evidence. The Delete action itself has not been tested by this observation. Inventory and correct inappropriate port dependencies within the existing Physical Data Separation / Multi-Workspace scope; retain actual role and workspace protections. Final UI acceptance includes a non-default port. See [PORT-NEUTRALITY architecture contract](ANDY_V1_ARCHITECTURE_2026-12-05.md).

## R12 — targeted Observer and embedded history fixes (06.12.2026)

Actual MAC1 source snapshot (11:38:29 local; 444 verified hashes) replaces reconstructed baseline for this candidate. O11 root cause reproduced using full generated host and real HTML documents in Chromium: JavaScript String.replace string replacement of language bridge expands literal dollar replacement patterns, corrupting localizer and height measurement scripts. Default 520/520/420 px heights remain, causing clipping. Three insertion sites changed to replacement callbacks; no new height algorithm, scroll layout or runtime guards. S08 embedded model history HTML/body lacks explicit surface paint; apply existing --amm-surface and --amm-text to document background/foreground. No standalone modal changes.

R12 UI FIX installer: two program files plus optional browser test. Two targeted pre-patch failures reproduced; 42 selected tests passed after patch including six browser cases, six repeated successfully. Full assembled Observer in-app and detached layout with synthetic match, dynamic height, language, resize/reopen, Pulse/Geometry; table contrast with four palette pairs, filter/height and standalone modal. No NiceGUI server or actual detached-window synchronization acceptance, no real match engine test. Check/apply/repeat on exact exported source passed. MAC1 native R12 verification open. See [current handoff and package hashes](ANDY_V1_THREAD_HANDOFF_2026-12-06.md). No game, database, port or architecture change.

## R13 — Cards and Ratings V2 external tabs (06.12.2026)

R12 Observer appearance positively reported by MAC1 user; detail inspection still pending. User requests default in-app Cards/Ratings and optional ↗ like Observer. R13 candidate opens existing Cards route in native dialog; arrow transfers exact selected actor and language to same-port standalone URL (normal reload; other filters reset). Ratings V2 arrow transfers already calculated sandboxed document and view state to independent tab; no new archive scan or rating calculation. Legacy Ratings unchanged, Observer unchanged. 42 selected tests passed, including three new cases: mocked native controls, actual Cards HTML with mock fetch/navigation, actual Chromium Ratings popup with synthetic snapshot and profile/view/weight/language preservation. HTTP navigation blocked in test environment; native MAC1 acceptance open. Installer check/apply/repeat passed. See [handoff](ANDY_V1_THREAD_HANDOFF_2026-12-06.md) for files and package hash.

## R14 — targeted UI stabilization (06.12.2026)

User screenshots show in-app Cards/Ratings arrows, new A–G checklist. R14 candidate targets live info opacity; same SH-01 height for left/middle/right Arena/Replay header controls; confirmation on toolbar Stop with visible local TEST MATCH completion (prior test branch skipped dialog, actual provider cancellation unconfirmed); Resume receipt icon hidden on fresh game; startup spinner compositor hint (native jitter cause unverified); Ratings header only title/arrow/close and no duplicate mast/intro; Cards APP embed/detach suppress standalone metadata/language/JSON header, keep Refresh and existing language. Bare standalone Cards route preserved. No new toolbar component, rule/data/port change. 32 selected tests passed including seven new cases, native acceptance remains open. Installer check/apply/repeat passed on actual snapshot plus R12/R13 copy. See [handoff](ANDY_V1_THREAD_HANDOFF_2026-12-06.md) for precise limitations and hash.

## R15 — full-width Ratings and scoped language completion (06.12.2026)

User reports detached Ratings is unnecessarily narrow. Remove fixed 1260px shell limit in existing shared Ratings HTML, keep computed snapshot and filters unchanged. Add missing DE/EN display translations using current central catalog and existing match-dialog bridge; no source model/filter values changed. Explicit user correction: STOP/Hard Kill functions still available after R14 intermediate dialog; leave R14 STOP behavior entirely unchanged. Arena code byte-identical to R14. Four runtime files, two test files, 64 selected tests passed on master. Initial MAC2 copied-source browser test had CSP eval failure in Playwright test harness, test-only locator assertion adjustment, no policy or runtime change. R15 install/check/repeat verified. Prepared cumulative MAC2 code sync for after MAC1 approval; tested on older actual MAC2 export and simulated R07 state. See [handoff](ANDY_V1_THREAD_HANDOFF_2026-12-06.md) for hashes, scope and limitations. Native UI/transfer verification and remaining acceptance catalog still open; no new architecture scope.

## R16 — existing loader for export inventory (06.12.2026)

MAC2 user reports approximately 10 s loading Replay inventory in export without central indicator. R15 already executes catalogue read in run.io_bound; missing visibility activation. R16 uses existing centred export row for Replay and non-Replay inventory reads through redraw, hides on success/error. 20 selected tests passed including four callback cases, installer check/apply/repeat on R15 copy. Native visual acceptance open; no new performance improvement claimed. Startup spinner stutters only on MAC1 per user, not MAC2/Windows; investigate separately, no global animation change. Persistent derived workspace projections documented in architecture; no implementation in this patch.

## R17 — compact dates and Settings connection loss (06.12.2026)

User requests compact dates across tables. R17 uses DD.MM.YY HH:MM/date-only presentation, original sort/filter keys preserved, full available date via hover in shared Replay/Resume/Rematch/Refund picker, export inventory, model history and tariff display. 42 selected tests passed; check/apply/repeat verified on R16 copy. Native acceptance and remaining specialty tables open. User also reports intermittent "connection lost" in Settings outside intended import shutdown. Code inspection: synchronous settings build and repeated catalogue evidence scans are plausible event-loop blockers; cause not reproduced. APP reload=False, approved import explicitly shuts down. Obtain exact action and terminal logs before fixing; no reconnect timeout changes. See [handoff](ANDY_V1_THREAD_HANDOFF_2026-12-06.md).

## R18 — selective export performance and cumulative installation (06.12.2026)

Reported R17 refusal is a known R15 transfer UI hash, not unknown source drift. R18 incorporates R16/R17 and accepts known R15/R16/R17 source states; all three check/apply/repeat tested. Selective batch export previously read all API starts for each case. R18 resolves associations once for the batch, preserves per-case reads, integrity/credential checks and case packaging. Eight real cases on prior MAC1 archive copy: 4.85 to 2.10 s, 34,324 to 7,778 API-start reads, identical 3,760 inner ZIP entries. Batch manifest explicitly records initial association scan cutoff. 37 selected tests passed. No native MAC2 speed claim; rerun same selection. No new cache, rule, data or STOP change. See [handoff](ANDY_V1_THREAD_HANDOFF_2026-12-06.md).
