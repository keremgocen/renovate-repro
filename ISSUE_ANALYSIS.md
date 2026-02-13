# Issue Analysis: PR #188

## Timeline

- **PR Created**: 2026-02-10T02:13:39Z
- **Last Updated**: 2026-02-12T13:55:35Z
- **Status Check Started**: 2026-02-12T13:55:34Z
- **Current Date**: 2026-02-13

## Time Elapsed

From PR creation to now: **~3 days, 12 hours**

This exceeds the configured `minimumReleaseAge: "3 days"`.

## Status Check Details

```json
{
  "__typename": "StatusContext",
  "context": "renovate/stability-days",
  "startedAt": "2026-02-12T13:55:34Z",
  "state": "PENDING",
  "targetUrl": "https://docs.renovatebot.com/configuration-options#minimumreleaseage"
}
```

## Key Observations

1. **Status Check Start Time Mismatch**
   - PR created: Feb 10, 02:13 UTC
   - Status check started: Feb 12, 13:55 UTC
   - **Gap of ~2 days, 11 hours**

2. **Possible Explanation**
   - The status check `startedAt` time suggests Renovate re-evaluated the PR on Feb 12
   - This might have been triggered by a rebase or other PR update
   - The stability-days countdown may have **reset** when the PR was updated

3. **Question: When Does the Clock Start?**
   - Does `minimumReleaseAge` count from the **PR creation time**?
   - Or does it count from the **last update/rebase time**?
   - Or from the **release publication time of the dependency**?

## Update Type: Digest

The PR is updating `actions/checkout` **digest** (pinned commit SHA), not a version:
- From: `8e8c483db84b4bee98b60c0593521ed34d9990e8`
- To: `de0fac2e4500dabe0009e67214ff5f5447ce83dd`

**Question**: How does `minimumReleaseAge` apply to digest updates?
- Digests don't have traditional "release dates"
- The commit could have been created at any time
- Is Renovate checking the commit timestamp?

## Configuration Issue

Your `renovate.json` has:
```json
{
    "automerge": false,
    "minimumReleaseAge": "3 days"
}
```

**This is contradictory**:
- `automerge: false` means PRs will never auto-merge
- `minimumReleaseAge` only matters for automerge (waiting period before merging)

If automerge is disabled, there's no reason to have stability-days checks, as you'll manually merge anyway.

## Recommended Configuration Changes

### Option 1: Enable Automerge for Low-Risk Updates

```json
{
    "automerge": false,
    "platformAutomerge": true,
    "minimumReleaseAge": "3 days",
    "packageRules": [
        {
            "matchUpdateTypes": ["digest", "patch"],
            "automerge": true
        },
        {
            "matchUpdateTypes": ["minor", "major"],
            "automerge": false
        }
    ]
}
```

This would:
- Auto-merge digest and patch updates after 3 days
- Require manual review for minor/major updates

### Option 2: Remove minimumReleaseAge

If you prefer manual merging:
```json
{
    "automerge": false
}
```

Remove `minimumReleaseAge` since it serves no purpose without automerge.

## Questions to Ask Renovate Maintainers

1. **For digest updates**: How is `minimumReleaseAge` calculated? From the commit timestamp?

2. **Clock reset behavior**: Does rebasing/updating a PR reset the stability-days countdown?

3. **Status check purpose**: If `automerge: false`, should the `renovate/stability-days` check even appear?

4. **Manual trigger**: Is there a way to manually mark the stability period as satisfied?

5. **Expected behavior**: For a PR created on Feb 10 with `minimumReleaseAge: "3 days"`, what exact timestamp should cause the check to turn SUCCESS?
