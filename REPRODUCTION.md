# How to Report This Issue

## Quick Summary

The `renovate/stability-days` status check remains PENDING indefinitely, never transitioning to SUCCESS even after the configured `minimumReleaseAge` period has elapsed.

## Environment

- **Renovate Version**: (check from PR body or Renovate dashboard)
- **Platform**: GitHub
- **Repository**: https://github.com/neo4j/mcp/pull/188

## Minimal Configuration

```json
{
    "$schema": "https://docs.renovatebot.com/renovate-schema.json",
    "minimumReleaseAge": "3 days"
}
```

## Actual PR Example

- **PR**: https://github.com/neo4j/mcp/pull/188
- **Created**: 2026-02-10T02:13:39Z
- **Current Date**: 2026-02-13 (3+ days later)
- **Status**: `renovate/stability-days` check is PENDING
- **Expected**: Should be SUCCESS after 3 days

## Status Check Details

The status check shows:
```json
{
  "__typename": "StatusContext",
  "context": "renovate/stability-days",
  "startedAt": "2026-02-12T13:55:34Z",
  "state": "PENDING",
  "targetUrl": "https://docs.renovatebot.com/configuration-options#minimumreleaseage"
}
```

## Questions for Renovate Maintainers

1. When exactly should the `renovate/stability-days` check transition from PENDING to SUCCESS?
2. Is it based on the PR creation time, or the time when Renovate last processed the PR?
3. Does Renovate need to run again after the stability period to update the check status?
4. Is there a way to manually trigger Renovate to re-evaluate the stability-days check?

## Additional Context

- All other CI checks are passing (SUCCESS)
- PR is mergeable
- The update is for `actions/checkout` digest
- The `startedAt` time for the status check (2026-02-12) is different from PR creation time (2026-02-10), suggesting Renovate updated the check during a rebase

## Where to Report

File an issue at: https://github.com/renovatebot/renovate/issues

Include:
- Link to this reproduction repository (once published)
- Link to the actual PR experiencing the issue
- Renovate version from the PR body
- Full renovate.json configuration
