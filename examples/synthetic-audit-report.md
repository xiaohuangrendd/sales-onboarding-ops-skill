# Synthetic audit report

## Onboarding health audit

Scope: Example Region sales onboarding
Evidence window: 2026-01-01 through 2026-01-31
Adapter: customer-private-adapter-v1

## [SEVERE]

- Task: Example readiness gate
- Finding: The configured workflow writes to a broad collection instead of the target onboarding record.
- Evidence: Dry-run target preview shows collection scope.
- Impact: A single approval could affect unrelated new hires.
- Recommended owner action: Replace the target with a stable onboarding record ID and rerun the configuration round.

## [WARNING]

- Task: Example learning reminder
- Finding: The reminder marker is not distinct from the sent marker.
- Evidence: Configuration preview shows the same marker for both actions.
- Recommended owner action: Add a separate reminder marker and test the duplicate check.

## [HEALTHY]

- Task: Example intake
- Finding: Trigger, identity key, owner role, and writeback target agree across policy, configuration, and runtime evidence.

## [UNVERIFIED]

- Task: Example graduation
- Finding: No execution history is available for the selected window.
- Reason: The customer did not provide an authorized history source.
- Next evidence needed: Read-only history export or connector access.

Overall conclusion: The example workflow is not ready for production until the severe target issue is corrected and the missing runtime evidence is supplied.
