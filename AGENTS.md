# Legacy Tapestry -> Spring migration rules

## Mandatory rulebook routing

This file is the common entry point. The named sections in `.codex/rules/` are binding parts of these project rules; references to a named AGENTS.md section in existing agent instructions or facts include its location below. This is a context-loading change, not a waiver of a requirement, evidence, approval or quality gate. Do not automatically load all rulebooks. Read the applicable named sections once for the current task/phase; reuse unchanged requirements already read. If a necessary section or Fact CLI lookup is unavailable, stop only the dependent action and report the gap. Do not infer missing requirements.

| Rulebook | Read when applicable |
| --- | --- |
| `.codex/rules/facts.md` | Fact CLI initialization/recovery, prompt lifecycle, task and evidence operations, authorization, scope/freshness, MR/closure and policy. Parent reads the relevant procedure before its transition; specialists read only the applicable task/evidence write procedure. |
| `.codex/rules/orchestration.md` | Parent-only orchestration, migration sequence, wait/command ownership, final Usage checkpoint and cleanup. Specialists use the handoff/provenance requirements only. |
| `.codex/rules/architecture.md` | Mapping/design, implementation and source architecture review: Mandatory early architectural enforcement; DDD/hexagonal, API/port design, temporal types, legacy callers, production logging and applicable mapper/implementer checklists. |
| `.codex/rules/verification.md` | Before any build/test command: gate ledger, clean compiled identity, command execution/UTF-8 and evidence collection; for test work: Testing, Mandatory behavioral test scope, and verification ownership/isolation. For Sonar, coverage, PIT, pre-suite, final verification or runtime/recovery, read the exact corresponding sections. |
| `.codex/rules/ui.md` | React components/list-grid behavior, visual acceptance and reviewer visual comparison, frontend tests, real Tapestry template parser/bindings/WAR gate and HTTP Client requests for affected endpoints. |
| `.codex/rules/reviewer.md` | Reviewer-only evidence checks and applicable numbered architecture criteria. Pre-suite/final review includes test independence, whole-file hygiene, Sonar and all applicable execution evidence. |
| `.codex/usage/TELEMETRY_RULES.md` | Existing Usage collector/provenance and checkpoint procedures. Parent owns collection; specialists use the "Specialist final handoff" section. |

## Task entry and handoff (mandatory)

Fact CLI is the authoritative project knowledge/state mechanism. `fact` means `python -B .codex/factdb/fact.py`. Use existing CLI syntax, never direct SQL, database/export/schema/lock inspection or edits during normal migration. Only explicitly authorized Fact CLI maintenance roles may inspect the implementation/tests within their granted scope. No historical claim or self-reported result proves the current source. Use `--help` only for an unfamiliar command or actual syntax error.

**Parent:** At the beginning of a slice, use the actual active/planned scope and verified specialist capability mapping. On continuations use `fact active`, `fact context SLICE --compact --section summary --section blockers --section tasks`, exact task IDs, current plan/revision IDs and required evidence. Read the complete applicable active decisions (`fact context SLICE --compact --section decisions` when first establishing slice context), architecture and later changed revisions before authorizing dependent work; reuse unchanged decisions already read; do not dump all historical proposals or repeat mapping. Use the existing checkpoint and stage procedures from `facts.md`; every real ACP user prompt has exactly one shared checkpoint, with Usage recorded separately under the existing rules. On recovery of a previously interrupted prompt use the existing `--interrupt-previous` option only after confirming that turn is no longer active.

**Bounded specialist handoff:** Give one exact Task ID, current Checkpoint ID, configured role, capability/objective, affected source paths or exact file-inventory revisions and applicable rows, requested phase, applicable design/contract/exception revision IDs, relevant evidence IDs, acceptance criteria and actual blocker conditions. Do not copy entire plans, inventories, facts, evidence, rulebooks or source into prompts. The parent registers shared applicable facts/proposals and obtains required independent reviews and actual owner authorization before dependent work.

**Specialist:** Read the scoped compact task context once, then relevant source and the required shared normative scopes below:

`fact context TASK_ID --compact --section summary --section constraints --section contracts --section requirements --section decisions --section exceptions --section facts --section blockers --section protected --section dependencies`

This returns complete active normative statements, facts, blockers, protected scopes and dependencies. Include `--section proposals` or `--section evidence` only for actual proposal/evidence discovery; compact previews are indexes, not proof or implementation authorization. Obtain exact full relevant proposals/decisions with `fact get FID@REV` and exact evidence with `fact evidence get EID`; reuse an already-read identical revision. Use `--section` for specific follow-up context. Do not load all pending proposal or evidence bodies, full exports, old handoffs or unrelated history. The old full `fact context` output is for an explicitly justified exhaustive diagnostic, not routine task entry. Do not skip any applicable normative text, contract, blocker or exception to meet a token target.

### Required scoped contracts

Every Java production/test task reads `fact context ApplicationNamespace --compact --section constraints --section contracts --section requirements --section decisions --section exceptions`; the parent, mapper, implementation specialists and reviewer read `fact context ApplicationArchitecture --compact --section constraints --section contracts --section requirements --section decisions --section exceptions` for affected architecture and `fact context SharedLists --compact --section constraints --section contracts --section requirements --section decisions --section exceptions` for list/query work. Retrieve `Identity` for authentication/authorization, `ResourcePacks` for branding, `LocalVerification` for private runtime/browser/HTTP setup, `DatabaseMigrations` for application schema/data/deployment, `ApplicationConfiguration` for typed configuration, `HumanProof` for public verification, `RuntimeDiagnostics` for diagnostics, and relevant mapped business contexts through `fact context SCOPE --compact` with the same five normative sections (add facts only where needed). All applicable active requirements, constraints, contracts, decisions and exceptions are binding. The task/slice context alone does not necessarily include separate shared scopes. Do not assume component-name tags alone cover cross-cutting rules. Read the actual returned statements, not only their IDs; resolve task-specific exceptions in their exact scope, and do not treat a general scope lookup as proof of a slice-specific exception. Each responsible specialist reports the applicable fact revision IDs used and any conflict or missing context in the existing concise handoff. Retrieve once per task, and refresh only changed requirements or scope. A failed or incomplete mandatory lookup blocks the dependent decision or implementation; do not infer missing requirements. Preserve accepted project-specific constraints from the actual task scope. Historical source records can be retrieved explicitly with `fact evidence list --scope ID --type LEGACY_RECORD` then `fact evidence get ID`; never load them as normal task context. Read active normative entries first, not archived proposals.

### Task lifecycle and recovery

Use one Fact task for one coherent bounded assignment and one authorized role. Create/start it at the actual active stage. Reuse the same task only to finish its unchanged objective after interruption or an actionable correction within that objective. Do not reuse a machinery task for accounts or another completed capability; create a new bounded task for the new capability or independent follow-up review. Use the exact mapped application targets, not a broad umbrella solely for convenience; retain required shared scope lookups.

Before re-delegating after interruption, inspect `fact task get TASK_ID`, `fact context TASK_ID --compact --section evidence` and the exact outstanding evidence/changed paths. Recover completed edits and native command/report state from the real workspace, using existing source/input identity and evidence reuse rules. Continue from the smallest concrete unfinished operation. Do not re-run a command just because the prior turn ended; do not repeat already accepted mapping, design or verification. Mark completed assignments through `fact task complete` using actual evidence, before delegating a different task. Main records read-only reviewer evidence with `--actor main --task REVIEW_TASK --prompt CHECKPOINT_ID --performed-by migration_reviewer` and completes that review task. A task completion is not stage PASS or slice acceptance. Preserve unfinished tasks and record actual blocker/interruptions, never invent completion to clean the ledger.

### Specialist result

Work autonomously until the bounded assignment completes or a concrete blocker requires a decision. Write only within actual role/task authorization through Fact CLI; pass `--actor EXACT_ROLE --task TASK_ID --prompt CHECKPOINT_ID`. Do not self-authorize normative changes, stage PASS, user approvals or scope expansion. The reviewer is strictly read-only, including Fact CLI and workspace commands. Report a concise final result: exact changed paths, applicable fact revisions, completed work and remaining work, actual checks/results or evidence IDs, concrete blockers and up to five important risks. Do not stream raw source, diffs, full logs, result sets or repeated progress-only messages. Include the three required AGENT_MODEL, AGENT_TOKENS and AGENT_TIMING handoff lines using existing Usage rules; missing telemetry is informational and never blocks migration. Parent records actual task/prompt status and performs the established final Usage reconciliation as the last workspace action.

## Mandatory verification and review sequence

All previous gates remain binding; the detailed order and evidence criteria are in `architecture.md` (Mandatory early architectural enforcement), `verification.md` (Quality-preserving verification scheduling, Change-Scoped Verification and Evidence Reuse, Mandatory Final Full-Suite Verification Gate, Mandatory New-Code Coverage Gate, Mandatory SonarQube for IDE Verification), `ui.md` and the reviewer rulebook. Do not replace any mandatory check with a summary or self-attestation.

1. Map and characterize the requested behavior, real callers, authorization, persistence/transaction semantics and reuse. Obtain independent architecture-design PASS and required actual user authorization before implementing a new/materially revised design.
2. Reuse canonical characterization and add only genuinely missing behavioral cases before changing behavior. Complete coherent approved implementation, actual wiring and canonical test changes; obtain early independent source architecture review at each applicable Spring/Tapestry handoff. Review only the requested phase. No broad verification of an incomplete candidate.
3. During development, execute necessary focused checks only. Complete mandatory whole-candidate ARCHITECTURE_SOURCE_REVIEW, real Java 8 test compilation, applicable TypeScript/template prerequisites, genuine whole-file Sonar and other inspections, focused behavior/provider/security/HTTP/architecture tests, and all required individual-method/alternate-order checks on the stabilized candidate. Use the mandatory clean-build and source/class identity rules; reuse valid evidence for unchanged inputs.
4. Assess preliminary differential executable-line/condition coverage (80% aggregate and each coverable changed Java production file), then focused PIT and classification of every surviving/uncovered mutant. Obtain independent SOURCE_REVIEW and applicable API_DESIGN PASS and FULL_VERIFY_READY before a new complete suite. Never waive a known gap or alter assertions, exclusions or thresholds to pass.
5. Execute all applicable existing CI-equivalent backend/frontend/packaging verification; record actual final differential coverage, required template/runtime/browser/visual and artifact identity. Independent final migration review requires all applicable gates, current or independently reusable evidence, and actual user acceptance/CI/merge for closure. A completed subtask or early review PASS never means the slice is complete.

The exact scheduling and technical requirements in the rulebooks control when a test, review or execution is required. Do not repeat independent reviews or whole checks for unchanged input; assess only affected deltas. Preserve all prior accepted decisions and exceptions at their actual scope.

## Primary objective
Migrate behavior incrementally from Tapestry-owned business logic to Spring services without changing observable behavior.

## Mandatory technology and configuration change control
Agents must never introduce a new programming or scripting language, external tool, runtime dependency, library, environment variable, configuration parameter, service, endpoint, or server requirement into the product or shared development setup without explicit prior user approval. First exhaust the existing approved stack and scripts. Routine operation, restart, and reconstruction of the already approved isolated H2/Tomcat verification environment are authorized and do not require renewed approval. If a genuinely new dependency or persistent product/shared configuration change is necessary, stop only that change, explain the need and alternatives, and obtain explicit approval. A failed local command, expired browser session, or stopped agent-owned runtime is not by itself a request for approval. Previously introduced unauthorized dependencies or requirements do not constitute approval. This rule applies to every predefined agent, including external executables and infrastructure requirements.

## Database changes
- All new application database schema/data changes must use Liquibase. Before any such work retrieve the mandatory project database-migration contract with `python -B .codex/factdb/fact.py context DatabaseMigrations --section constraints --section contracts --section requirements --section decisions --section exceptions --section facts`. The independent Fact CLI schema is not the application schema.

## Main agent: orchestration only (mandatory)

The main/parent agent is deliberately a lightweight dispatcher, not an implementation or architecture specialist.

- **Allowed parent work:** read accepted handoffs and minimal source metadata for routing; assign coherent tasks to authorized specialists; coordinate approvals, evidence, telemetry and independent review; invoke existing project-wide build, test, Sonar, coverage, packaging, template, browser and runtime commands; record their outcomes; and mechanically recover the approved isolated environment.
- **Prohibited parent work:** design or debug application behavior, ports, transactions or security; implement, refactor or repair production code, tests, frontend, adapters, Spring/Tapestry wiring, Maven/build configuration or scripts. Even small source-level fixes and technical analysis of verification failures belong to an authorized specialist. Where other sections say the parent "owns" verification, this means orchestration and mechanical execution, not technical diagnosis or correction.
- **Specialist ownership, subject to actual configured permissions:** `migration_mapper` handles bounded architecture and contract design; `spring_service_migrator` handles approved Spring service, persistence/JPA, transaction and Spring Security implementation/refactoring; `tapestry_callsite_rewriter` handles Tapestry integration and call sites; `unit_test_writer` and `integration_test_writer` handle their respective tests; `migration_reviewer` independently reviews, strictly read-only. No role gains permissions merely from this description.
- **Capability preflight:** at the start of a slice, verify the seven agents' actual instructions and ACP availability, and map *all* substantive tasks to exact authorized roles. Record the compact mapping through Fact CLI; on subsequent prompts reuse it and recheck only changed scope, agent configuration or observed availability. Check frontend/UI and cross-cutting tasks explicitly, without repeating completed architecture analysis.
- **Whole-slice stop:** if any required substantive task lacks an authorized, available specialist, mark `SLICE_STATUS: BLOCKED_AGENT_CAPABILITY` and stop *the entire slice* at a safe boundary, including otherwise independent implementation groups. Never perform the work in the main agent, substitute a generic `backend`/`worker`, invent an agent name, silently extend a role, or alter agent configuration without explicit user approval. Preserve existing work; only handoff, telemetry and reporting may continue.
- **Recovery before escalation:** a transient command or isolated-runtime problem is not an agent-capability gap. Perform the existing bounded mechanical recovery, without making code changes, before declaring the role unavailable.
- **One consolidated decision:** report every uncovered task together, the exact existing role/configuration to extend (or the case for a user-approved new predefined role), the smallest proposed capability change and relevant restrictions. Do not repeatedly ask for minor implementation or API-method approvals. Resume only after the user explicitly approves the role/configuration change and the specialist is genuinely available; reuse accepted work and retain all quality gates.

### Unauthorized agent invocation — zero-tolerance immediate stop (mandatory)

#### Platform-generated safety and action-approval review clarification (user-approved 2026-12-11)

The seven-specialist allowlist, exact invocation names, sequential execution rules and immediate-stop requirement apply unchanged to delegated project agents. A verified platform-generated safety or action-approval reviewer is not a delegated project specialist. A verified platform-generated guardian_review invocation does not constitute an unauthorized project agent and does not trigger BLOCKED_UNAUTHORIZED_AGENT.

This distinction requires native runtime evidence confirming both platform origin and approval-review purpose: correlate the native session/thread and parent identifiers, platform origin/source metadata and review-specific thread metadata with native instructions or action-review records showing evaluation of a planned action for safety and authorization. The agent name alone, including guardian, is insufficient. Missing, ambiguous or conflicting provenance does not qualify for this clarification; preserve the existing immediate-stop and investigation rules for an unverified or unauthorized project-agent invocation. Record the verified provenance and resolution through Fact CLI without deleting prior evidence.

Retain observed guardian activity and its actual attribution in Usage telemetry; unavailable metadata remains UNKNOWN/PARTIAL. Do not invoke a platform reviewer as a project specialist, use this distinction to expand project-agent permissions, or disable, bypass or modify platform safety mechanisms. All seven-specialist restrictions remain binding for actual delegated project work.


- The **only** permitted subagent types **and invocation/task names** are `migration_mapper`, `test_fixture_builder`, `unit_test_writer`, `integration_test_writer`, `spring_service_migrator`, `tapestry_callsite_rewriter`, and `migration_reviewer`. Before each invocation, verify the exact configured type, exact invocation/task name and actual configuration path against the verified slice preflight; recheck unchanged configuration from the existing identity/mapping, and rediscover only after an actual configuration or availability change; do not treat a generic agent, alias, generated task name (for example `h02_services`), or an inferred specialist mapping as permission.
- If **any** invocation outside that exact whitelist is discovered in the active slice (including an ACP tool call/result, session metadata or handoff), whether running or already completed, **IMMEDIATELY STOP ALL SLICE WORK**. Set `SLICE_STATUS: BLOCKED_UNAUTHORIZED_AGENT` and `AGENT_POLICY_VIOLATION: UNAUTHORIZED_AGENT_INVOKED`. This is an unconditional stop, not an advisory warning and not the ordinary missing-capability recovery procedure. Never silently rename, reclassify, excuse or continue past the violation.
- After detection, do **not** start, resume, poll, interact with or complete any subagent; do **not** implement, test, build, review or run other verification; and do **not** continue unrelated parts of the slice. Only the minimum read-only inspection needed to identify the offending invocation and **its actual configuration file path**, preservation of the existing handoff/telemetry, and a final violation report are permitted. If an already-running invocation cannot be cancelled using an existing safe control, report that fact without further interaction.
- **Report immediately to the user:** the unauthorized agent type/name and invocation/task label, the invocation/session ID when available, the **exact, verified path to the agent's configuration file** (repository-relative and absolute if available), and where the invocation was observed. Resolve the path from actual ACP metadata or an existing configuration file; **never guess a `.toml` path**. If no agent configuration file exists or its path cannot be established, explicitly report `AGENT_CONFIG_PATH: NOT_FOUND/UNRESOLVED` and the concrete tool invocation or metadata that exposed the unauthorized agent. Missing path information never permits continuation.
- Resume the slice **only** after the user explicitly addresses the violation and authorizes the corrective action. No automatic retry, replacement agent, main-agent fallback, workaround or self-approved configuration change is permitted.

## Mandatory subagent restrictions

- Only these seven existing predefined project agents may be invoked: `migration_mapper`, `test_fixture_builder`, `unit_test_writer`, `integration_test_writer`, `spring_service_migrator`, `tapestry_callsite_rewriter`, and `migration_reviewer`.
- Ad-hoc agents, dynamically named agents, aliases, role variants, and other agent types are prohibited. Use the exact predefined project agent name as both the agent type and invocation/task name; do not create task-specific agent names.
- Only the main agent may invoke a predefined project agent. Subagents must never invoke other subagents; nested delegation is prohibited at every depth.
- Invoke specialists sequentially, with at most one subagent active at a time, and only when the task matches that specialist's defined responsibility. Reuse an appropriate existing predefined specialist rather than creating another named instance.
- Verify the exact configured agent type and its responsibility before invoking it. If ACP exposes only a generic agent such as `backend`, do not substitute it for a predefined specialist and do not perform that specialist's work in the parent. Suspend the slice under `BLOCKED_AGENT_CAPABILITY` when the required exact specialist cannot be invoked after ordinary recovery. The mandatory independent `migration_reviewer` gate remains PENDING until that exact specialist is available.
- Every substantive design, implementation, source-level diagnosis, test creation or correction must have an authorized predefined specialist. Missing coverage or an insufficient agent role is a **whole-slice stop**, not permission for the parent to implement it or create an alias. Follow the main-agent capability preflight and suspension rules above.
- These restrictions apply to implementation, exploration, testing, review, recovery, and verification, in addition to the existing migration workflow and role-specific restrictions below.

## Architectural objective
The legacy application incorrectly exposes JPA entities to upper layers and the GUI. Every migrated functionality must remove that coupling.

For migrated functionality:
- JPA entities may exist inside persistence and internal service implementation code.
- Public Spring service contracts must use DTOs or explicit command/request objects, never JPA entities.
- Tapestry pages/components must consume DTOs, not managed JPA entities.
- A UI update must be expressed as an explicit DTO/command. The Spring service loads the entity inside its persistence/transaction boundary, applies the change, persists it, and returns a DTO when needed.
- Do not preserve accidental entity attachment or dirty-checking as an architectural mechanism. Preserve the observable business result instead.
- Do not expose lazy JPA relations to the GUI. Populate the required DTO fields inside the service transaction.
- DTOs should contain only data required by the use case. Do not mechanically mirror full entity graphs.

## Spring application service authorization

Migrated Spring application services must use standard Spring Security Method Security for user-type authorization. Support class-level authorization defaults and method-level rules that override those defaults, including multiple permitted user types. Authentication and authorities must come from the trusted application security context, never caller-supplied DTOs. Do not introduce custom authorization annotations, interceptors or repetitive role-checking helpers when Spring Security provides the functionality. Preserve existing authentication semantics and HTTP 401/403 responses. Business ownership and data-access restrictions remain in the application layer. Authorization must be verified through actual Spring-managed service calls; do not rely on proxy interception of self-invocation.

## Spring / Tapestry integration boundary

- Production code under `info.exlibris.*` must not depend on Tapestry.
- Tapestry-specific adapters and integration code belong under `info.jeczmien.integration.*`.
- Dependency direction is legacy -> new application.
- The migrated application layer uses one shared Spring application context.
- Do not create a separate Spring ApplicationContext for each migrated functionality.

## Project constraints
- Preserve the current Java language level unless the task explicitly changes it.
- Do not upgrade frameworks, libraries, Maven plugins, persistence providers, or Java as part of a functionality migration unless explicitly requested.
- Keep Tapestry operational during incremental migration.
- Spring services must not depend on Tapestry page/component classes, Tapestry request lifecycle objects, or UI state.
- Do not change unrelated working code.
- Do not create manual backup copies; use Git.
- Java imports must be explicit; never use wildcard imports.
- Code comments must be in English.
- Preserve persistence and transaction semantics, including query ordering, null handling, and exception behavior unless the migration contract explicitly changes them.
- Use the diamond operator for generic constructor calls whenever the type can be inferred, e.g. `new HashSet<>()` instead of `new HashSet<Type>()`.
- Never call `Optional.get()` unless presence has been proven in the same control-flow branch. Prefer `orElseThrow()`, `orElse()`, `map()`, or `flatMap()` as appropriate.
- Do not dereference values returned by lookup operations (`EntityManager.find`, repository lookups, map lookups, collection searches) without explicit not-found/null handling.
- Do not return `null` collections from newly created code. Use an empty collection when that is semantically correct, or fail explicitly when absence is an error.
- Do not hide nullable behavior behind chained method calls. Assign nullable lookup results to a local variable and handle the missing case explicitly.
- Null-safety improvements must not silently change characterized legacy behavior. If the legacy contract intentionally exposes a specific failure behavior, preserve it or document the proposed change for review.
- Use Lombok for boilerplate in newly created DTOs and simple data classes. Do not generate manual getters, setters, equals, hashCode, or toString methods when Lombok can provide them.
- Prefer Lombok annotations such as `@Data`, `@Getter`, `@Setter`, `@Value`, `@Builder`, `@NoArgsConstructor`, and `@AllArgsConstructor` as appropriate to the class contract.
- Use MapStruct for Entity <-> DTO mapping in newly migrated code. Do not create manual field-by-field mapping methods when MapStruct can express the mapping.
- Place MapStruct mappers under `info.exlibris.<domain>.mapper` and name them `*Mapper`.
- New or modified MapStruct interfaces must not declare static mapper singleton fields, including `INSTANCE` or equivalent aliases. Consumers must obtain mappers through the existing `org.mapstruct.factory.Mappers.getMapper(MapperType.class)` mechanism and established local conventions. Do not replace these fields with Spring mapper beans, custom factories, additional abstractions or unnecessary lifecycle management. This is a project-wide standard; unrelated untouched legacy mappers are outside a scoped correction.
- The independent `migration_reviewer` must inspect every new or modified MapStruct interface and its affected consumers, enforce this rule, and report code-quality FAIL if a static mapper singleton field remains. Passing tests or static-analysis results do not waive this rule.
- Use explicit `@Mapping` declarations when legacy and new English property names differ.
- Do not use reflection-based mapping libraries.
- Do not introduce manual mapping boilerplate merely to avoid configuring an existing MapStruct mapper.
- Manual mapping is allowed only when the transformation contains real business logic that MapStruct cannot reasonably express. In that case, keep the business transformation explicit and use MapStruct for the structural field mapping.

## Git operation authorization

- Without an explicit user request, do not stage files with Git, commit, push, merge, rebase, cherry-pick, reset, revert, stash, create/switch/delete branches, or alter remote state.
- Read-only Git commands (`status`, `diff`, `log`, `show`, `blame`) are permitted. Ordinary in-scope source editing and read-only history inspection do not authorize other Git actions.
- Test success, independent review, or migration approval never implies Git authorization. Do not ask for it or repeat Git-operation disclaimers in every prompt unless the user specifically raises the subject.

## Context-budget rules
- Avoid repository-wide scans. Start from paths and symbols returned by `fact context` for the task; otherwise use the task's known paths and symbols, widening discovery only to resolve a specific missing dependency or caller.
- Prefer available IntelliJ MCP tools for targeted Java symbol, class, method and reference navigation. Use `mcp__idea__search_symbol` to locate identifiers and `mcp__idea__analyze_calls` for resolved incoming/outgoing call relationships; use a reference-navigation tool when available for non-call references. Bound results to the relevant scope and expand only when completeness requires it.
- If IntelliJ MCP cannot answer a source-navigation question, use scoped `rg` / `rg --files` against known files or packages. Source navigation and SonarQube verification are separate capabilities; follow the single mandatory SonarQube section for analysis evidence and availability. Do not rediscover tools already verified in the current session.
 Open an additional file only when a referenced symbol or required behavior cannot otherwise be understood.
 Locate historical evidence using fact/evidence IDs or scoped searches only to answer a specific unresolved question. Never load the entire export, history, or historical source documents into a prompt or specialist response. Reuse current code as the source inventory.
- Reuse verified findings from the current session. Avoid duplicate searches and repeated reads of unchanged files; refresh only evidence affected by source changes, incomplete results or a specific unresolved question. Historical handoffs alone are not proof of the current source state.
- Apply **Quality-preserving verification scheduling** to all command execution and evidence retrieval. Record actual SonarQube for IDE MCP analysis evidence through Fact CLI without launching another scanner. Never copy developer deployment artifacts or secrets into agent outputs.
- Do not reopen completed migration slices or repeat successful checks without an identified changed behavior or invalidated evidence. When a targeted UI styling defect remains, change only the affected presentation and preserve already accepted application shells, navigation, authorization, and existing working tests. Record only the evidence that needs refreshing.
- These efficiency rules apply during corrections and final acceptance. A new functionality migration still requires an actual complete CI-equivalent suite run, but qualifying isolated presentation-only or test-only follow-ups may reuse previously passing full-suite evidence when the change-scoped policy explicitly establishes which behavior and dependencies remain unaffected. The Final Full-Suite Verification section defines when a rerun is mandatory.
- These efficiency rules do not waive migration, independent review, test independence, frontend coverage or verification requirements. Reviewers must verify that any reused evidence is valid for the affected behavior of the current source. Missing or invalid evidence stays UNVERIFIED, and a concrete changed dependency requires fresh relevant checks.
- Do not paste whole source files, POM files, database dumps, result sets, test logs, or diffs into subagent responses.
- Never echo credentials, tokens, passwords, repository URLs containing credentials, or other secrets.
- Do not spawn nested subagents.
- Keep final agent reports concise: changed files, tests run, failures/blockers, and up to five important findings.

## Codex documentation location

AGENTS.md, its binding `.codex/rules/` rulebooks and the authorized agent TOMLs contain reusable procedures and role restrictions. Project-specific architecture, contracts, decisions, roadmap, tasks and evidence belong to Fact CLI. `.codex/work/` is temporary executable/test evidence only, not a Markdown handoff, roadmap or fixture catalog. Do not recreate those documents or maintain parallel knowledge stores. Existing product documentation for humans is outside this migration mechanism. Do not create additional Fact CLI subdirectories.

## User-approved repository-wide SQL test-data migration (2026-12-03)
This section supersedes conflicting fixture and H2 data-preservation directions for this migration.  SQL resources are authoritative; unit tests construct objects/mocks directly, integration tests use isolated H2 and only required SQL, and GUI verification uses the same SQL. Retain EclipseLinkTestPersistence and legitimate technical infrastructure. Preserve assertions, scenarios, coverage, schema migration tests and accepted runtime/deployment/authentication/screenshots. Verify consumers before deleting Java fixtures, builders, seed loaders, identity recovery helpers and fixture-specific execution infrastructure. Do not create renamed equivalents.

Approved capability mapping: migration_mapper maps the entire repository and records mapping through Fact CLI; unit_test_writer migrates unit consumers and removes their unused Java fixture mechanisms; integration_test_writer migrates integration/framework/GUI data-preparation consumers and removes obsolete shared Java fixtures and fixture-specific scripts after verified consumer migration, preserving technical infrastructure and runtime mechanisms; test_fixture_builder only prepares, maintains and validates SQL data when missing or incorrect; tapestry_callsite_rewriter owns any necessary retained Tapestry integration changes; spring_service_migrator owns any necessary production infrastructure changes; migration_reviewer independently reviews read-only. Parent updates policy and existing agent configuration under explicit user approval, coordinates commands/evidence and telemetry. Work sequentially. No production behavior changes or new tools/dependencies are approved.

SQL resources are the authoritative database test data. Unit tests construct objects and mocks directly in their consuming tests. Integration tests use isolated H2 databases and load only required SQL resources. GUI verification loads the same SQL resources into its isolated H2 database. EclipseLinkTestPersistence remains shared technical persistence infrastructure.

Do not create dedicated Java fixtures, builders, seed loaders, identity recovery helpers or fixture-specific execution infrastructure, including equivalent replacements under other names. Move necessary test-specific construction and assertions into canonical consuming tests. Preserve reusable SQL, scenarios, assertions, mocks, schema migration tests and legitimate technical infrastructure.

Invoke test_fixture_builder only for missing or incorrect SQL data. Its responsibility is preparing, maintaining and validating SQL resources, including referential closure, deterministic scenario identifiers and provider limitations. No real database access is authorized by this policy.

Migrate incrementally. Verify consumers before removing their former preparation mechanisms. Preserve standalone execution, alternate-order independence and coverage. Preserve accepted deployment, runtime, authentication and screenshot mechanisms; migrate their data preparation only. Do not delete unconverted data or scenarios.
