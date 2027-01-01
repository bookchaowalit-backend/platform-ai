# 001: Baseline contract

This spec records what the repository already promises and how each promise is
proved. It covers the contract ([`contract.json`](../../contract.json)), its
vendored schema ([`schema/`](../../schema/)) and the check scripts in
[`scripts/`](../../scripts/). It adds no new behaviour.

`platform-ai` is a contract boundary with status `scaffolded`. Nothing here is
evidence of a running service, a deployment or a cutover.

## Acceptance criteria

Each criterion names the requirement it belongs to (`R1` to `R9` in
[`04-traceability.md`](../../docs/diagrams/04-traceability.md)) and the tests that
prove it. All of these tests run offline through `bash scripts/check.sh`.

### Contract and schema

Checked by [`scripts/check.py`](../../scripts/check.py); tests are in
[`tests/test_contract_check.py`](../../tests/test_contract_check.py), class
`ContractCheckTests`.

- **AC-1 (R1)**: The committed `contract.json` passes the check, and the command
  exits 0.
  - `test_repository_contract_is_valid`
  - `test_main_succeeds_for_repository`
- **AC-2 (R1)**: A contract that breaks the schema is rejected: a missing
  required key, an unknown top-level key, an unknown dependency, a duplicate
  capability, a source path that climbs out with `..`, or a status outside the
  schema's list. The command exits 1 and prints the reason.
  - `test_missing_required_key_fails`
  - `test_unknown_top_level_key_fails`
  - `test_unknown_dependency_fails`
  - `test_duplicate_capability_fails`
  - `test_parent_traversal_in_source_paths_fails`
  - `test_main_reports_failures_with_exit_code`
- **AC-3 (R1)**: A contract that is not valid JSON, or a missing schema file, is
  reported as an error.
  - `test_invalid_json_is_reported`
  - `test_missing_schema_is_reported`
- **AC-4 (R1)**: Rules the schema cannot express also hold: the platform does not
  depend on itself, the implementation repository is on the allowed list,
  `source_path` equals the first entry when `source_paths` has entries, and
  interface ids are unique. (The script skips the path rule when `source_paths`
  is omitted and expects `none` when it is empty; no test covers those two cases.)
  - `test_self_dependency_fails`
  - `test_unregistered_adjacent_implementation_is_rejected`
  - `test_source_path_must_match_first_source_path`
  - `test_duplicate_interface_id_fails`
- **AC-5 (R3)**: The documents agree with the contract: the README status
  matches, every interface is listed in
  [`docs/CONTRACT-SURFACE.md`](../../docs/CONTRACT-SURFACE.md), and a leftover
  scaffold placeholder in the README fails.
  - `test_readme_status_must_match_contract`
  - `test_undocumented_interface_fails`
  - `test_scaffold_placeholder_fails`

### Drift

Tests are in [`tests/test_drift_checks.py`](../../tests/test_drift_checks.py).

- **AC-6 (R2)**: The vendored schema matches its pinned SHA-256. An edited
  schema, or a pin that is missing, malformed or for another file, fails
  [`scripts/check_schema_pin.py`](../../scripts/check_schema_pin.py).
  - `SchemaPinTests.test_repository_schema_matches_pin`
  - `SchemaPinTests.test_edited_schema_fails`
  - `SchemaPinTests.test_missing_pin_fails`
  - `SchemaPinTests.test_malformed_pin_fails`
  - `SchemaPinTests.test_pin_for_other_file_fails`
- **AC-7 (R2)**: When a canonical schema is supplied, a matching copy passes and
  a changed copy is reported as drift with a stale pin.
  - `SchemaPinTests.test_matching_canonical_passes`
  - `SchemaPinTests.test_changed_canonical_reports_drift_and_stale_pin`
- **AC-8 (R4)**: [`scripts/check_registry_alignment.py`](../../scripts/check_registry_alignment.py)
  accepts an aligned registry entry and reports drift in capabilities,
  dependencies and source paths. The tests use a made-up registry; comparing with
  the real one is a local step, not run in CI.
  - `RegistryAlignmentTests.test_aligned_contract_passes`
  - `RegistryAlignmentTests.test_capability_and_dependency_drift_fail`
  - `RegistryAlignmentTests.test_source_path_drift_fails`

### Migration gate evidence

Checked by [`scripts/ai_parity.py`](../../scripts/ai_parity.py) against
[`fixtures/gates/provider-neutral-parity.json`](../../fixtures/gates/provider-neutral-parity.json);
tests are in [`tests/test_ai_parity.py`](../../tests/test_ai_parity.py). These
criteria cover the recorded fixture, not the live gateway.

- **AC-9 (R5)**: The parity fixture is valid, its routing cases follow its own
  rules, and every evaluation scenario has a parity case or a recorded gap.
  - `FixtureIntegrityTests.test_fixture_is_valid`
  - `FixtureIntegrityTests.test_uncovered_scenario_needs_a_gap`
  - `OracleTests.test_routing_cases_match_fixture_rules`
  - `OracleTests.test_mutated_threshold_breaks_a_case`
- **AC-10 (R6)**: Under the fixture rules, secrets are redacted as recorded,
  prompt content cannot be an allowed telemetry key, a leaked canary is reported,
  and blocked privacy classes route to the local lane, not a hosted one, when a
  local adapter is available.
  - `OracleTests.test_redaction_cases_match_fixture_patterns`
  - `OracleTests.test_synthetic_secret_canary_is_redacted`
  - `OracleTests.test_private_data_never_selects_a_hosted_lane`
  - `FixtureIntegrityTests.test_content_key_cannot_be_allowed_in_telemetry`
  - `ExtractorTests.test_gateway_case_comparison_flags_leaks`
- **AC-11 (R7)**: The fixture is rejected if its `pre_provider_denial` record
  allows a provider call, or if a monthly-guard denial reason is also classified
  as allowed. The provider calls expected by individual gateway cases are not
  checked offline.
  - `FixtureIntegrityTests.test_budget_denial_must_not_spend`
  - `FixtureIntegrityTests.test_budget_reason_classified_as_allow_fails`
- **AC-12 (R9)**: The recorded decision is "accept parity evidence; no cutover".
  Removing it or marking a cutover as approved fails, and the
  [gate document](../../docs/gates/BOO-145-provider-neutral-parity.md) states the
  same decision.
  - `FixtureIntegrityTests.test_owner_decision_is_accepted_on_2026_10_16`
  - `FixtureIntegrityTests.test_owner_decision_marker_or_date_removed_fails`
  - `FixtureIntegrityTests.test_owner_decision_cannot_approve_cutover`
  - `GateDocumentTests.test_doc_quotes_gate_and_records_accepted_decision`

## Not covered by these criteria

- **R8, rollback adapter**: no code or test exists. It remains an open migration
  gate.
- **R10, request and response schemas with error fixtures**: planned in
  [`docs/UPGRADE-PLAN.md`](../../docs/UPGRADE-PLAN.md), not built.
- **Parity with real code (part of R5 to R7)**: `CurrentGatewayParityTests` and
  `CurrentAgentRoutingParityTests` skip when their source checkouts are absent, so
  they are not used as proof above. The `gateway-parity` job in
  [`check.yml`](../../.github/workflows/check.yml) requires the gateway tests to
  run; agent routing parity is local only.

## How to verify

From the repository root (Python 3.11+, no third-party packages):

```bash
bash scripts/check.sh
```

The baseline is accepted when the command exits 0 and none of the tests named
above is skipped.
