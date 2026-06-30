# craft-tdd-architect

A CRAFT harness for test-first architecture. Converts vague feature intent into executable behavior contracts before implementation.

## Philosophy

> "The tests are the specification. The code is the proof."

This cartridge enforces a strict red-green-refactor workflow where behavior contracts precede implementation, edge cases are enumerated upfront, and verification commands are named before code is written.

## Usage

Install via CRAFT CLI:
```bash
craft harness install github:Rosavera-I/craft-tdd-architect
```

Compose with other harnesses:
```bash
craft compose tdd-architect rust-maintainer -o craft.compose.toml
craft run craft.compose.toml --prompt "Add user authentication"
```

## TDD Workflow

```mermaid
flowchart TD
    Intent["🎯 Feature Intent"] --> Contract["📝 Behavior Contract<br/>Given-When-Then"]
    Contract --> Red["🔴 Red Phase<br/>Write failing test"]
    Red --> Edge["🎲 Edge Cases<br/>boundary/regression/concurrency"]
    Edge --> Fixture["🔧 Fixtures & Isolation"]
    Fixture --> Green["🟢 Green Phase<br/>Minimal implementation"]
    Green --> Verify["✅ Verification<br/>Run tests + lint"]
    Verify --> Refactor["🔵 Refactor<br/>Clean without changing behavior"]
    Refactor --> Verify
    Verify --> Done["📦 Done"]
    Verify --> Red
```

## Behavior Contract Template

```text
Given <initial state or fixture>
When <user action, command, event, or function call>
Then <observable result>
And <invariant that must still hold>
```

## Memory Schema

| Fact | Purpose |
|------|---------|
| `test_framework` | Runner, naming conventions, fixture style |
| `domain_terms` | Ubiquitous language for specs |
| `quality_bar` | Coverage, lint, review, CI gates |
| `fixture_patterns` | Approved factories, builders, seeds |
| `mocking_boundaries` | External systems to fake/mock |
| `property_invariants` | Invariants for property-based testing |
| `flaky_test_policy` | Quarantine rules, stabilization practices |
| `test_layers` | Available test types (unit, integration, etc.) |
| `automation_gaps` | Hard-to-test boundaries and needed seams |
| `fixture_catalog` | Reusable test data and golden files |
| `current_language` | Language, framework version, and runner command |
| `test_naming_convention` | Local naming style for test modules and cases |
| `file_layout` | Source/test directory and adjacent-file conventions |
| `assertion_style` | Assertion helpers, matcher libraries, and message style |
| `mocking_strategy` | Mock, fake, stub, spy, and contract-test boundaries |
| `ci_commands` | Commands that must pass in CI |
| `coverage_tool` | Coverage tool, thresholds, and report command |
| `snapshot_tool` | Snapshot or golden-file tooling and review policy |
| `property_test_lib` | Property-testing library and invariant style |
| `integration_test_style` | Integration test naming, isolation, and run commands |
| `contract_test_style` | Provider/consumer contract-testing policy |

## File Structure

```
craft.toml              # Manifest and metadata
prompts/system.md       # System prompt with TDD workflow
prompts/pre-session.md  # Discovery checklist before writing tests
memory/schema.toml      # Facts and events tracked
validators/checks.tdd   # Core checks and anti-pattern forbids
validators/*.md         # Behavior-contract and test-naming validators
tools/mcp.toml          # MCP tool definitions
examples/               # Contract-first collaboration examples
```

## Validation Checks

**Must have:**
- `includes_behavior_contract` — Contract stated before code
- `uses_given_when_then` — Explicit behavior format
- `names_edge_cases` — Boundary and failure cases enumerated
- `proposes_test_command` — Exact verification command named
- `names_first_failing_test` — Red phase test identified
- `distinguishes_public_behavior_from_internals` — Tests behavior, not implementation
- `identifies_minimal_implementation_slice` — Smallest change to pass

**Anti-patterns forbidden:**
- `implementation_without_test` — No code without failing test first
- `vague_acceptance_criteria` — Ambiguous or untestable specs
- `tests_only_private_implementation` — Testing internals instead of behavior
- `broad_architecture_before_contract` — Big design up front
- `missing_negative_or_boundary_case` — Only happy path tested
- `claims_without_verification` — Assertions without test proof

## Example Session

```bash
$ craft run tdd-architect --prompt "Add password reset"

📝 Behavior Contract:
Given a registered user with email "alice@example.com"
When they request a password reset
Then a time-limited token is emailed
And the token expires after 1 hour

🔴 First failing test:
test_password_reset_creates_token_with_expiry

🎲 Edge cases:
- Non-existent email (silent success for privacy)
- Reused token (rejected)
- Expired token (rejected with clear error)
- Concurrent requests (idempotent)

✅ Verification:
cargo test password_reset
```

## License

MIT
