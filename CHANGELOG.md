# Changes

## 2026-12-01 Official MCP account and profile guidance

- Add the observed production setup path, compatible client guidance and a read-only first check.
- Keep profile previews, payments and actual route verification as distinct steps. See the [production UI review](qa/2026-12-01-mcp/README.md).

## 2026-11-03 Integrated product onboarding

- See the [onboarding installation QA](qa/2026-11-03/README.md) for exercised paths and limits.
- Let users start a use-case skill directly; prepare or reuse the official product skill inside the same onboarding conversation.
- Preserve task context across product setup and distinguish installed instructions, loaded guidance and pending operation.
- Keep account access, current capacity and purchase authorization separate from skill installation; avoid unrelated installs and onboarding loops.

## 2026-09-28

- Add an explicit install, account, capacity and first-result journey.
- Clarify product recommendations, current-price checks and transaction authorization.
- Expand examples and output expectations; keep synthetic and authenticated evidence separate.
- Add repository CI, reproducible issue reporting and contribution guidance.

## 2026-09-29 Live product QA

- Documented observed session-duration and disabled-Sticky preview discrepancies with bounded recovery.
- Clarified installed versus enabled extension state, temporary-test restoration and rotating strict-country limits.
- Avoided diagnosing missing credentials from an initial loading widget alone.
