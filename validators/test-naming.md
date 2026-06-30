# Test Naming Validator

Validates that test names follow project conventions and describe behavior.

check uses_consistent_naming — Name matches the project's existing describe/it, test_method, should_when, or Scenario_Given_When_Then pattern.
check describes_behavior_not_implementation — Name avoids private method names, internal classes, call ordering, and storage mechanics.
check includes_given_context — Preconditions or scenario context are nameable from the test or surrounding describe block.
check includes_when_action — Triggering action, command, request, event, or function call is clear.
check includes_then_outcome — Expected result is inferable from the test name without reading the assertion.
check handles_plural_correctly — Singular names describe one thing; plural names describe collections or repeated cases.
check includes_scenario — Parameterized, table-driven, generated, or snapshot tests label each meaningful case.
check failure_reads_well_in_ci — A failing test name gives enough behavior context in CI logs.
check avoids_noise_words — Name avoids vague words like "properly", "correctly", "works", and "handles" unless qualified by an outcome.
check groups_shared_behavior — Shared-behavior names identify the contract that applies across implementations.

forbid implementation_leak_in_name — Name exposes private helper details instead of public behavior.
forbid ambiguous_parameterized_case — Table row or generated case cannot explain why it failed.
forbid duplicated_context_noise — Name repeats context already supplied by module, describe block, or fixture names.
