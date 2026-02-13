# Renovate Stability Days Reproduction

This repository reproduces an issue where Renovate's `minimumReleaseAge` (stability days) status check remains PENDING indefinitely, preventing automerge even after the configured period has elapsed.

## Issue

**Expected behavior:**
- Renovate creates a PR for an update
- After the configured `minimumReleaseAge` period (3 days), the `renovate/stability-days` status check should transition to SUCCESS
- With automerge enabled and all checks passing, the PR should be automatically merged

**Actual behavior:**
- The `renovate/stability-days` status check remains in PENDING state indefinitely
- Even after more than 3 days have passed, the check never resolves to SUCCESS
- Automerge is blocked waiting for this check

## Configuration

See `renovate.json` for the Renovate configuration:
- `minimumReleaseAge`: "3 days"
- `automerge`: true (for testing)
- `platformAutomerge`: true

## Original Issue

This reproduction is based on an issue observed in the [neo4j/mcp](https://github.com/neo4j/mcp) repository:
- PR: https://github.com/neo4j/mcp/pull/188
- Created: 2026-02-10
- Status after 3+ days: `renovate/stability-days` still PENDING

## Steps to Reproduce

1. Fork this repository
2. Enable Renovate for the forked repository
3. Wait for Renovate to create a PR for `actions/checkout` digest update
4. Observe that after 3 days, the `renovate/stability-days` check remains PENDING
5. Check the status check details at the Renovate documentation link

## Expected Result

The `renovate/stability-days` status check should transition to SUCCESS after 3 days, allowing automerge to proceed (if configured).
