# @cavelang/scenario

## 0.41.2

### Patch Changes

- Updated dependencies [6d297b4]
  - @cavelang/core@0.41.2
  - @cavelang/canonical@0.41.2
  - @cavelang/query@0.41.2
  - @cavelang/store@0.41.2
  - @cavelang/solver@0.41.2

## 0.41.1

### Patch Changes

- Updated dependencies [6b28714]
  - @cavelang/core@0.41.1
  - @cavelang/canonical@0.41.1
  - @cavelang/query@0.41.1
  - @cavelang/store@0.41.1
  - @cavelang/solver@0.41.1

## 0.41.0

### Patch Changes

- @cavelang/canonical@0.41.0
  - @cavelang/core@0.41.0
  - @cavelang/query@0.41.0
  - @cavelang/solver@0.41.0
  - @cavelang/store@0.41.0

## 0.40.0

### Patch Changes

- Updated dependencies [b3c28a2]
- Updated dependencies [f3c49d2]
- Updated dependencies [d0bfabf]
  - @cavelang/core@0.40.0
  - @cavelang/canonical@0.40.0
  - @cavelang/query@0.40.0
  - @cavelang/store@0.40.0
  - @cavelang/solver@0.40.0

## 0.39.2

### Patch Changes

- Updated dependencies [45921a0]
  - @cavelang/core@0.39.2
  - @cavelang/canonical@0.39.2
  - @cavelang/query@0.39.2
  - @cavelang/store@0.39.2
  - @cavelang/solver@0.39.2

## 0.39.1

### Patch Changes

- @cavelang/canonical@0.39.1
  - @cavelang/core@0.39.1
  - @cavelang/query@0.39.1
  - @cavelang/solver@0.39.1
  - @cavelang/store@0.39.1

## 0.39.0

### Patch Changes

- Updated dependencies [f5c0505]
  - @cavelang/query@0.39.0
  - @cavelang/canonical@0.39.0
  - @cavelang/core@0.39.0
  - @cavelang/solver@0.39.0
  - @cavelang/store@0.39.0

## 0.38.0

### Patch Changes

- Updated dependencies [ffb447e]
  - @cavelang/core@0.38.0
  - @cavelang/canonical@0.38.0
  - @cavelang/query@0.38.0
  - @cavelang/store@0.38.0
  - @cavelang/solver@0.38.0

## 0.37.0

### Patch Changes

- Updated dependencies [025fd1f]
- Updated dependencies [ac866ae]
  - @cavelang/core@0.37.0
  - @cavelang/canonical@0.37.0
  - @cavelang/query@0.37.0
  - @cavelang/store@0.37.0
  - @cavelang/solver@0.37.0

## 0.36.10

### Patch Changes

- Updated dependencies [6fd3daa]
  - @cavelang/core@0.36.10
  - @cavelang/canonical@0.36.10
  - @cavelang/query@0.36.10
  - @cavelang/store@0.36.10
  - @cavelang/solver@0.36.10

## 0.36.9

### Patch Changes

- Updated dependencies [2b2a585]
  - @cavelang/core@0.36.9
  - @cavelang/canonical@0.36.9
  - @cavelang/query@0.36.9
  - @cavelang/store@0.36.9
  - @cavelang/solver@0.36.9

## 0.36.8

### Patch Changes

- Updated dependencies [be7359c]
  - @cavelang/solver@0.36.8
  - @cavelang/canonical@0.36.8
  - @cavelang/core@0.36.8
  - @cavelang/query@0.36.8
  - @cavelang/store@0.36.8

## 0.36.7

### Patch Changes

- Updated dependencies [500f5bb]
  - @cavelang/store@0.36.7
  - @cavelang/query@0.36.7
  - @cavelang/canonical@0.36.7
  - @cavelang/core@0.36.7
  - @cavelang/solver@0.36.7

## 0.36.6

### Patch Changes

- Updated dependencies [662e98a]
  - @cavelang/core@0.36.6
  - @cavelang/canonical@0.36.6
  - @cavelang/query@0.36.6
  - @cavelang/store@0.36.6
  - @cavelang/solver@0.36.6

## 0.36.5

### Patch Changes

- @cavelang/canonical@0.36.5
  - @cavelang/core@0.36.5
  - @cavelang/query@0.36.5
  - @cavelang/solver@0.36.5
  - @cavelang/store@0.36.5

## 0.36.4

### Patch Changes

- @cavelang/canonical@0.36.4
  - @cavelang/core@0.36.4
  - @cavelang/query@0.36.4
  - @cavelang/solver@0.36.4
  - @cavelang/store@0.36.4

## 0.36.3

### Patch Changes

- @cavelang/canonical@0.36.3
  - @cavelang/core@0.36.3
  - @cavelang/query@0.36.3
  - @cavelang/solver@0.36.3
  - @cavelang/store@0.36.3

## 0.36.2

### Patch Changes

- Updated dependencies [9207b82]
- Updated dependencies [9e9d967]
  - @cavelang/core@0.36.2
  - @cavelang/canonical@0.36.2
  - @cavelang/query@0.36.2
  - @cavelang/store@0.36.2
  - @cavelang/solver@0.36.2

## 0.36.1

### Patch Changes

- Updated dependencies [7a3cad1]
  - @cavelang/core@0.36.1
  - @cavelang/canonical@0.36.1
  - @cavelang/query@0.36.1
  - @cavelang/store@0.36.1
  - @cavelang/solver@0.36.1

## 0.36.0

### Minor Changes

- b3f5de7: Guard scenario materialization against concurrent changes, including backdated imports, and report a retryable snapshot-changed error before invoking evaluators.
- b3f5de7: Reject overlapping or non-string scenario Boolean mappings before database access, including collisions with default values.
- b3f5de7: Deeply freeze bound scenario input records before evaluator handoff, preserving digest integrity without freezing caller-owned definitions.
- b3f5de7: Require scenario IDs, binding IDs and model digests to be strings before database access, preventing coercible binding IDs from sharing an input slot.
- b3f5de7: Reject duplicate directed unit conversions and malformed conversion definitions before scenario reads, preventing order-dependent numeric inputs.
- b3f5de7: Validate scenario transaction and valid-time boundaries before database access, including scenarios with no bindings, and clarify their distinct period semantics.
- b3f5de7: Require governance record payloads and identities and validate action/effect statuses before appending audit records.
- b3f5de7: Require scenario enum domains to be non-empty dense arrays of unique strings, preventing accidental substring membership and malformed empty-result definitions.
- b3f5de7: Reject mismatched, missing and unknown artifact schemas before recording transactions so callers cannot bypass predecessor checks through another recording entry point.
- b3f5de7: Validate supplied scenario selections as strings naming variables bound by their CAVE-Q patterns before reading the store. Optional inputs with no rows now reject misspelled selections as invalid definitions instead of silently omitting the input. Subject, verb, object and attribute value variables remain selectable, and Boolean existence inputs may still omit select.
- b3f5de7: Require evaluator identity, explicit output and a matching input content digest before persisting external evaluation records.
- b3f5de7: Add a definition digest to frozen scenario inputs and verify both definition and input content before producing explanation provenance. Legacy records require rebinding for verified explanation conversion.

### Patch Changes

- b3f5de7: Add task-based scenario-guide navigation and direct recording/retry and replay anchors for repository and website readers.
- b3f5de7: Avoid unnecessary scenario comparison products for reinforcing fraction orders and verify ordering with an exact integer reference.
- b3f5de7: Avoid denominator products in equal-denominator scenario sums and comparisons, and compute other comparison products once while preserving exact arithmetic.
- b3f5de7: Capture scenario definitions before explanation validation so returned provenance queries always match the definition whose digest was checked.
- b3f5de7: Copy scenario input records before explanation validation so changing getters and later caller mutations cannot replace the values associated with a checked input digest.
- b3f5de7: Capture scenario definition data before validation so materialization and frozen record digests use the same values.
- b3f5de7: Capture scenario definitions iteratively so deeply nested malformed values reach classified field validation without a JavaScript stack overflow, preserving shared references and getter traversal order.
- b3f5de7: Capture scenario artifacts once so validation, predecessor checks, identity, storage and returned outcomes agree.
- b3f5de7: Capture replay compatibility expectations once so changing getters cannot crash backend checks or produce diagnostics that disagree with the compared values.
- b3f5de7: Reject scenario artifact identities that introduce additional claims or change the intended stored subject, including predecessor lookups.
- b3f5de7: Clarify evaluator result ownership and verify that mutations to returned recording snapshots leave stored history and idempotent retries unchanged.
- b3f5de7: Reject malformed scenario definition containers and non-string query or overlay text with invalid-definition before database access.
- b3f5de7: Reject mixed units in numeric sum, min and max reductions instead of adding or comparing raw magnitudes and reporting a misleading unit. Check units after explicit conversions; all continues to preserve individual values and units.
- b3f5de7: Document and verify atomic recording of prepared result, recommendation and decision artifacts in a caller transaction, including rollback and corrected retries with the same IDs.
- b3f5de7: Reject unknown scenario snapshot and binding policies before database access instead of silently selecting fallback behavior.
- b3f5de7: Correct internal exact-fraction comparison when exactly one denominator is negative, preserving normal scenario input normalization.
- b3f5de7: Honor the selected query variable for numeric scenario inputs instead of replacing it with the matching row's attribute value. Retain interpolation for selected attribute values and attach attribute uncertainty only when that value slot is selected. Apply the same behavior to stored and overlay claims.
- b3f5de7: Move detailed scenario benchmark commands and measurements into a linked performance section, keeping binding contracts easier to follow while retaining the evidence and resource limits.
- b3f5de7: Serialize scenario artifact arrays by numeric index so custom iterators cannot replace values or hide sparse entries.
- b3f5de7: Reject malformed UTF-8 in stored scenario artifacts instead of silently altering audit data during reads.
- b3f5de7: Reject imported artifact JSON numbers that overflow to infinity, including nested payload values, while retaining large finite numbers and null.
- b3f5de7: Reserve scenario artifact identities across retractions by checking their complete history before writes; permit explicit restoration only for identical content.
- b3f5de7: Reuse normalized exact scalar values when no K/M/B/T multiplier applies, avoiding a second bigint normalization without changing units or approximation metadata.
- b3f5de7: Record the scenario identifier-serialization review against current capture, injection-rejection and immutable-history regressions on both supported runtimes.
- b3f5de7: Record the scenario overlay and evaluator-handoff review against current dual-runtime rollback, failure and recovery evidence.
- b3f5de7: Add a complete executable documentation example for exact mixed-unit reduction, including target-unit selection, directed conversion factors, evidence retention and store cleanup.
- b3f5de7: Separate scenario explanation validation and recovery guidance into readable paragraphs for the documentation website.
- b3f5de7: Record deeply nested scenario artifacts without call-stack overflow while preserving canonical payload identity and invalid-JSON rejection.
- b3f5de7: Expose Exact.fromBigInts for exact normalization of integer intermediates and reuse it in scenario arithmetic, replacing duplicate Euclidean reduction without intermediate decimal serialization.
- b3f5de7: Align scenario snapshot boundaries with CAVE-Q period and UUID semantics, reject invalid dates, and allow valid binding names without inherited overlay lookup.
- b3f5de7: Avoid querying unused unresolved candidates for winner-mode scenario bindings while preserving contested-candidate detection in coexisting mode.
- b3f5de7: Validate imported artifact numbers with an iterative walk so deeply nested finite JSON remains readable while overflowing numbers are rejected.
- b3f5de7: Validate predecessor identifier fields in stored governance artifacts as non-empty strings before returning them. Preserve deferred predecessor existence checks for imported records.
- b3f5de7: Share governance artifact field validation between reads and writes, rejecting imported recommendations, decisions, actions and external effects with missing required values or invalid statuses.
- b3f5de7: Validate optional governance text fields consistently during recording and imported reads, rejecting non-string values without writes while preserving omitted and empty-string fields.
- b3f5de7: Require the portable coreMinimal: false marker when recording, reading, replaying, or referencing unsatisfied solver results, which do not certify core minimality.
- b3f5de7: Validate recorded explanation entry structure, provenance, evaluation fields, and declared flags while retaining raw backend values for inspection.
- b3f5de7: Reject unsupported solver outcomes and missing or false proof markers when recording, reading, replaying, or referencing scenario solver results.
- b3f5de7: Require non-empty solver model digests, backend names and versions when recording, reading or replaying solver results. Reject malformed imported identities without changing history.
- b3f5de7: Validate stored scenario artifact base64url encoding before decoding, accepting unpadded and correctly padded forms.
- b3f5de7: Validate definition serialization before scenario database access and classify unsupported metadata as invalid definitions without changing accepted digest bytes.
- b3f5de7: Reject unsupported scenario input schemas before producing solver explanation metadata, even when an imported record has a matching content digest.
- b3f5de7: Require exactly one result for every declared binding before producing scenario explanation metadata. Reject missing and duplicate imported binding results even when their content digests match.
- b3f5de7: Validate expected replay identities before store reads, distinguishing malformed caller inputs from valid model/backend incompatibility while retaining single-capture getter behavior.
- b3f5de7: Reuse result recording validation when reading stored scenario results or resolving predecessors. Reject incomplete external evaluations and mismatched input digests instead of returning or linking malformed imported results.
- b3f5de7: Validate numeric target unit types before scenario reads, including optional bindings without candidates.
- b3f5de7: Reject missing and malformed solver explanation collections before recording, replay, or predecessor use.
- b3f5de7: Reject lossy non-JSON scenario artifact values and cycles before recording, while preserving canonical ordinary JSON and shared non-cyclic objects.
- b3f5de7: Verify and document stored/overlay parity for confidence, tag, context and numeric query filters, scenario-only evidence IDs, and rollback before failed typed conversion.
- b3f5de7: Verify that asynchronously pending evaluators retain no overlay transaction and cannot roll back subsequent store writes on success or rejection. Clarify that evaluator deadlines and cancellation are caller-owned.
- b3f5de7: Verify exact min/max ordering of negative values through scenario unit conversion, including repeatability and unchanged store history.
- b3f5de7: Verify captured explanation budgets, fresh-run recovery and immutable recorded results through canonical import and replay.
- b3f5de7: Check installed artifact readers against direct and deeply nested numeric overflow, corrected finite imports and unchanged history.
- b3f5de7: Verify installed scenario explanation replay rejects unsupported schemas and missing or duplicate bindings with recomputed digests, while preserving history and valid JSON replay.
- b3f5de7: Verify that installed governance artifact readers reject malformed predecessor identifiers without changing history and recover after corrected imports.
- b3f5de7: Verify installed scenario reads reject malformed imported result and governance payloads, preserve history on failure and accept corrected artifacts.
- b3f5de7: Exercise solver record identity validation through installed packages, including rejected writes, imported reads, replay and corrected-import recovery.
- b3f5de7: Verify captured scenario artifacts, strict payload decoding and recovery through the installed public package.
- b3f5de7: Preserve real database execution in scenario query measurement tests so they
  exercise query read snapshots while retaining candidate-query count checks.
- b3f5de7: Verify classified conversion failures preserve full store history, allow corrected overlay bindings, and do not hide later committed facts.
- b3f5de7: Verify scenario parsing retains exact multipliers, approximation flags and unit conversions for decimal inputs with long zero suffixes.
- b3f5de7: Verify fresh scenario bindings after caller rollbacks and clarify the lifetime of returned input records.
- b3f5de7: Verify optional-text validation rejects malformed immediate predecessors without appending dependent records and permits same-ID retry after correction.
- b3f5de7: Document and verify overlay insertion failure recovery, including rollback of temporary vocabulary, suppression of evaluation and stable inputs on retry.
- b3f5de7: Verify and document that missing-predecessor rejection preserves history and allows the same scenario artifact ID to be recorded after its predecessor exists.
- b3f5de7: Record full Node 24 and 26 integration, packed-package verification and production documentation links after scenario validation improvements.
- b3f5de7: Verify stored long decimal spellings retain exact scenario conversion values, uncertainty, confidence, source evidence and repeatable binding without changing history.
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b723c48]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [0b1f150]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
- Updated dependencies [b3f5de7]
  - @cavelang/canonical@0.36.0
  - @cavelang/core@0.36.0
  - @cavelang/store@0.36.0
  - @cavelang/solver@0.36.0
  - @cavelang/query@0.36.0

## 0.35.0

### Patch Changes

- Updated dependencies [d64cad8]
- Updated dependencies [15c38bf]
  - @cavelang/core@0.35.0
  - @cavelang/canonical@0.35.0
  - @cavelang/query@0.35.0
  - @cavelang/store@0.35.0
  - @cavelang/solver@0.35.0

## 0.34.0

### Patch Changes

- Updated dependencies [0e502f1]
  - @cavelang/store@0.34.0
  - @cavelang/query@0.34.0
  - @cavelang/core@0.34.0
  - @cavelang/canonical@0.34.0
  - @cavelang/solver@0.34.0

## 0.33.0

### Patch Changes

- Updated dependencies [cdf4ed9]
- Updated dependencies [1320911]
- Updated dependencies [0adc7d2]
  - @cavelang/core@0.33.0
  - @cavelang/canonical@0.33.0
  - @cavelang/query@0.33.0
  - @cavelang/store@0.33.0
  - @cavelang/solver@0.33.0

## 0.32.3

### Patch Changes

- Updated dependencies [7c1950a]
- Updated dependencies [9c28743]
  - @cavelang/core@0.32.3
  - @cavelang/canonical@0.32.3
  - @cavelang/query@0.32.3
  - @cavelang/store@0.32.3
  - @cavelang/solver@0.32.3

## 0.32.2

### Patch Changes

- Updated dependencies [a7397de]
- Updated dependencies [a1f05bc]
  - @cavelang/core@0.32.2
  - @cavelang/canonical@0.32.2
  - @cavelang/query@0.32.2
  - @cavelang/store@0.32.2
  - @cavelang/solver@0.32.2

## 0.32.1

### Patch Changes

- Updated dependencies [af53c4c]
  - @cavelang/core@0.32.1
  - @cavelang/canonical@0.32.1
  - @cavelang/query@0.32.1
  - @cavelang/store@0.32.1
  - @cavelang/solver@0.32.1

## 0.32.0

### Patch Changes

- Updated dependencies [377758f]
  - @cavelang/canonical@0.32.0
  - @cavelang/query@0.32.0
  - @cavelang/store@0.32.0
  - @cavelang/core@0.32.0
  - @cavelang/solver@0.32.0

## 0.31.1

### Patch Changes

- @cavelang/core@0.31.1
- @cavelang/canonical@0.31.1
- @cavelang/store@0.31.1
- @cavelang/query@0.31.1
- @cavelang/solver@0.31.1

## 0.31.0

### Patch Changes

- @cavelang/core@0.31.0
- @cavelang/canonical@0.31.0
- @cavelang/store@0.31.0
- @cavelang/query@0.31.0
- @cavelang/solver@0.31.0

## 0.30.0

### Patch Changes

- Updated dependencies [afce4f3]
- Updated dependencies [6035063]
- Updated dependencies [26b23cf]
  - @cavelang/core@0.30.0
  - @cavelang/canonical@0.30.0
  - @cavelang/query@0.30.0
  - @cavelang/store@0.30.0
  - @cavelang/solver@0.30.0

## 0.29.1

### Patch Changes

- Updated dependencies [3d2f5b9]
  - @cavelang/core@0.29.1
  - @cavelang/canonical@0.29.1
  - @cavelang/query@0.29.1
  - @cavelang/store@0.29.1
  - @cavelang/solver@0.29.1

## 0.29.0

### Minor Changes

- 7d2d992: Add versioned solver explanations mapped to model declarations, CAVE evidence,
  scenario inputs, frozen snapshots, objective values, and unsatisfiable cores.
- 38a275d: Add explicit immutable solver-result recording and separate MCP permissions for evaluation, recording, and action execution.
- 079ec70: Add a versioned ordinary-evaluator result contract over frozen scenario inputs
  and demonstrate a complete deterministic evaluation, recommendation, and human
  decision workflow without solver or implicit store mutation.

### Patch Changes

- Updated dependencies [9022a00]
- Updated dependencies [7d2d992]
- Updated dependencies [75ed4cf]
- Updated dependencies [8003648]
- Updated dependencies [9d3c617]
- Updated dependencies [a606db4]
- Updated dependencies [03373de]
- Updated dependencies [662e6aa]
- Updated dependencies [1f5ae77]
- Updated dependencies [adb88b0]
- Updated dependencies [6f04273]
- Updated dependencies [c73479a]
- Updated dependencies [4c009e9]
- Updated dependencies [387edea]
- Updated dependencies [4d3cadc]
- Updated dependencies [364dce7]
- Updated dependencies [3feae4f]
- Updated dependencies [5cd786d]
- Updated dependencies [27b1dc7]
- Updated dependencies [2f31c8f]
- Updated dependencies [f13c698]
- Updated dependencies [a4b41b9]
- Updated dependencies [1ad5401]
- Updated dependencies [5a96c95]
- Updated dependencies [0fe8dfa]
- Updated dependencies [8906d6a]
- Updated dependencies [35a8c61]
- Updated dependencies [fe2706b]
- Updated dependencies [1b0fd3c]
- Updated dependencies [f4461c2]
- Updated dependencies [01ca7dc]
- Updated dependencies [0ac44fd]
- Updated dependencies [0021db8]
- Updated dependencies [0f986d1]
- Updated dependencies [3526b49]
  - @cavelang/core@0.29.0
  - @cavelang/solver@0.29.0
  - @cavelang/query@0.29.0
  - @cavelang/store@0.29.0
  - @cavelang/canonical@0.29.0

## 0.28.1

### Patch Changes

- Updated dependencies [16344ea]
  - @cavelang/core@0.28.1
  - @cavelang/canonical@0.28.1
  - @cavelang/query@0.28.1
  - @cavelang/store@0.28.1
  - @cavelang/solver@0.28.1

## 0.28.0

### Minor Changes

- e55bdcf: Add typed, replayable snapshot and ephemeral-overlay bindings for decision and
  formal solver inputs, with exact unit-aware values and evidence metadata.

### Patch Changes

- Updated dependencies [e2a4fd7]
- Updated dependencies [a0a4dd1]
- Updated dependencies [dda4cc9]
  - @cavelang/core@0.28.0
  - @cavelang/solver@0.28.0
  - @cavelang/canonical@0.28.0
  - @cavelang/query@0.28.0
  - @cavelang/store@0.28.0
