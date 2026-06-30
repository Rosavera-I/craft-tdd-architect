# Behavior Contract Validator

Validates that a behavior contract is well-formed before implementation starts.

check has_explicit_subject — "When [subject], [action/behavior]" is named clearly enough to search for later.
check has_preconditions — Given context is explicit: state, fixture, actor, permissions, clock, persisted data, or external dependency.
check has_trigger — When clause names the single user action, command, event, request, or function call under test.
check has_expected_outcome — Then clause names observable output, state change, emitted event, response, file, or error.
check covers_happy_path — Main success case is represented with concrete example data.
check covers_edge_cases — Null, empty, boundary, duplicate, first/last, overflow, timezone, ordering, or concurrency cases are considered where relevant.
check covers_error_cases — Failure modes, validation errors, dependency failures, and permission failures are named.
check has_test_layer — Unit, integration, contract, property, snapshot, e2e, golden, browser, scene, or manual layer is named.
check has_fixture_strategy — Test data setup is described through builders, factories, providers, seeds, snapshots, golden files, or local literals.
check has_teardown — Cleanup or reset strategy is named for filesystem, database, environment, network, clock, and global state changes.
check distinguishes_from_implementation — Contract avoids private methods, internal class names, call ordering, or storage details unless those are public API.
check names_verification_command — Targeted and broad commands are listed before completion is claimed.
check names_residual_risk — Known untested behavior, automation blockers, or deferred non-goals are explicit.

forbid implementation_details_as_contract — The contract asserts internals instead of observable behavior.
forbid multiple_triggers_in_one_contract — One contract tries to cover several unrelated actions.
forbid vague_expected_result — Outcome uses words like "works", "handles", or "properly" without concrete evidence.
forbid missing_failure_mode — User-facing behavior includes only the happy path.
