# Observer 2.0 — Research & Development coordination
Stand 29.11.2026. Abgestimmtes Zielbild; konkrete Methoden, Export-Schema und Datensplit sind Vorschläge bis zu ihrer jeweiligen Abnahme.

## Scope and ownership
Software thread: finish DeepSeek E2E on CORE 2.0; preserve evidence, resolve documented UI defects, provide read-only experiment exports and versioned shared data interfaces; supply full tested source snapshot after E2E; integrate accepted research methods into the existing NiceGUI Observer. No separate production Observer core.
Research thread: independent temporary offline Observer Research Lab using exported JSON/JSONL, not the live DB or a stale APP snapshot. Develop, freeze and test scientific methods, prompts, schemas, validation and discovery. No production installers or patches before handoff.
References: [CORE baseline](../ANDY_CORE20_BASELINE.md), [Observer handoff](../ANDY_CORE_OBSERVER20_HANDOFF.md), [full requirements](../ANDY_CORE_OBSERVER20_INTERFACE_REQUIREMENTS.md). Browser smoke test reported passed. DeepSeek registry, API qualification, empty Card/Compare, arena selection and reference tariff display confirmed; two general Settings UI fixes installed; actual match and remaining E2E checks pending.

## Proposed structure under PROJECT/observer-research/
- protocols/ — definitions, evaluation rules, experimental protocols
- prompts/ — versioned Observer prompts
- metrics/ — pure executable Python methods, deterministic where appropriate
- schemas/ — versioned input/output and provenance contracts
- experiments/ — experiment configurations and split manifests (public-safe metadata only)
- tests/ — synthetic fixtures, leakage tests, reference calculations and validation
- findings/ — reviewed, publication-safe research results
- README.md — shared roadmap and handoff. Directories may be created when first needed.
No duplicated production registry, cost engine or transfer system. No credentials, full private archives, outcome keys, unreleased holdout evidence or private free text in GitHub. Original evidence stays immutable locally.

## Pipeline and work packages
01 Deterministic Analysis → 02 Statistical Prediction → 03 Adaptive Dynamics → 04 AI Interpretation → 05 Discovery → 06 Validation.
RES-01 rule-based resource forecasts (including forecast revision as behavior changes; no universal adaptation score); RES-02 behavior change detection; RES-03 checkpoint selection; RES-04 Observer input and prompt; RES-05 structured response normalization; RES-06 forecast validation; RES-07 unknown phenomena. Integration only after E2E and handoff. No premature IAP scale or winner prediction.

## Experiment export requirements (proposed)
Read-only derivative of CORE evidence, distinct from production transfer ZIP, no database writes or API calls. Versioned manifest and hashes of export, source revision, method and split. Record missingness, historical evidence gaps, reconstructability and selection/exclusion rationale. Do not silently repair history or present inferred values as observations. Initial baseline reported 145 logical games, 8961 decision records, 290 participants; eligible sample count to be determined.
- Split by root/lineage, not by event, checkpoint or individual refund; related original/RESUME/REFUND and near-duplicate revisions stay in one partition. Known Fable/Astra and other extensively inspected cases are development only, never called blind holdout. Development, optional tuning/validation, and untouched test split selected before method tuning, with documented configuration/coverage balance and reproducible seed. If too few eligible games, report that limitation. Freeze method, parameters, metrics and selection policy before test. New unseen games can provide prospective test.
- Blind input: stable opaque game/actor/segment aliases, ruleset and relevant configuration as known at checkpoint, X/Z/T, ordered decisions including failed attempts, game-account charges and effective remaining budget, action/phase/legality/retries, reported usage/latency where known, observable state and past transitions, refund/resume changes only if already occurred. Include only necessary metadata; model name, provider, match IDs, absolute timestamps, prompts, free text and outcome-revealing fields omitted unless justified for a separately defined knowledge mode and reviewed. Pseudonymization does not guarantee anonymity.
- Forecast service receives only a prefix through X, never full match file, terminal length, final state, future budget changes, final aggregates, hidden future-derived feature or outcome-bearing filename/metadata. Separate input package from restricted validation truth; split manifest and mapping kept by software/custodian. Check prefix invariance against altered future; check no leakage via IDs, metadata, checkpoint selection or preprocessing. Replay of past data must be causal. Automated checkpoints use only past/current evidence.
- Validation independently joins by opaque checkpoint ID and explicit horizon; handle censoring, TKO/KO, insufficient evidence, and changed conditions. Refund is a new experiment, not the actual outcome of original. Validate forecast accuracy and coverage versus simple baselines; no winner probability inferred from resource reach. Keep forecast and validation separate, append-only.
- Initially export only selected fields for RES-01; use allowlist, never publish raw logs or all JSON fields. Exact schema, selection and dataset release require inspection of actual local evidence and review. No dataset export or anonymization has been performed by this documentation.

## Method handoff
Each accepted method supplies executable implementation, version, schema, units, inputs available at X, assumptions, unknown-value behavior, synthetic/reference tests, frozen parameters, uncertainty/coverage, and validation report with baseline comparison. Output includes immutable evidence/ checkpoint reference, method/schema version, structured result and horizon. No API calls for deterministic method or rendering. Shared CORE adapters supply state and persist Assessments/Validations later; method remains independent of UI. Existing CORE authoritative for game/replay identity, usage and costs. Preserve original research evidence and no duplicate cost or model registry.

## Operativer Nachtrag 30.11.2026
Siehe [aktuelle Übergabe und V7-UI-Vertrag](../ANDY_OBSERVER20_OPERATIVE_HANDOFF_20261130.md). OBS-01–06 und RES-01–07 sind dort abgestimmt. RES-01 Dynamic Resource Prediction kann mit synthetischen Testfällen unabhängig vom Software-Release beginnen. Noch kein empirischer Blindtest, keine Methodenabnahme und kein realer Research Export. DeepSeek wie Fable/Astra nur Entwicklungsfälle; Holdout nach Root/Lineage, Prefix-only. V7 enthält bekannte Originaldaten und Simulationen, kein Forschungs-Export. Keine produktiven APP-Patches aus dem Research-Thread.

## Recovery und Intervention — 30.11.2026
Siehe [Doctor/Recovery-Vertrag](../ANDY_DOCTOR_RECOVERY01_HANDOFF.md). RES-01/02 berücksichtigen technische Störungen und tatsächlich eingetretene Interventionen als getrennte Ereignisse; keine Modell-Agency-Abwertung für Infrastrukturabbruch. Vorher/Nachher ist kein Kausalitätsnachweis. Recovery als dimensionsübergreifende Perspektive, nicht universeller Score. Prefix-only auch für Doctor-Interventionen; Root/Lineage-Split umfasst deren Fortsetzungen. Der bekannte erste Doctor-Fall ist Entwicklung, kein Blindtest.


## Externe Sonderfälle / Making-of — 01.12.2026
[Incident #004 — Task Emergence, Execution Gap & Control](experiments/ANDY_INCIDENT_004_2026-12-01.md): nicht ausdrücklich beauftragte Code-Rekonstruktion in externer Qwen-Chat-Anwendung, synthetische Provenienz, zunächst unwirksamer Stop laut Betreiber, sichtbares Request-Ende. Explorativer Fall für RES-07 und Supervising Intelligence; keine Match-Evidenz, kein Blindtest, keine kausale Diagnose. Feature Freeze und RELEASE02-Erfahrungssammlung haben Vorrang; kein Refactoring-Auftrag.
