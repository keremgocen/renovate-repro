# How to Publish This Reproduction Repository

## Step 1: Create a New Public GitHub Repository

1. Go to https://github.com/new
2. Repository name: `renovate-stability-days-issue`
3. Description: "Reproduction case for Renovate minimumReleaseAge status check remaining PENDING"
4. **Make it PUBLIC** (important for sharing with Renovate maintainers)
5. Do NOT initialize with README (we already have one)
6. Click "Create repository"

## Step 2: Push This Repository

From the `/tmp/renovate-repro` directory, run:

```bash
cd /tmp/renovate-repro

# Replace YOUR_GITHUB_USERNAME with your actual GitHub username
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/renovate-stability-days-issue.git

git branch -M main
git push -u origin main
```

## Step 3: Enable Renovate

### Option A: Using GitHub App (Recommended)

1. Install Renovate GitHub App: https://github.com/apps/renovate
2. Grant access to your new `renovate-stability-days-issue` repository
3. Renovate will automatically detect the `renovate.json` and start working

### Option B: Using Renovate Bot

If you're already using Renovate in your organization:
1. Ensure the repository is included in your Renovate configuration
2. Wait for the next Renovate run

## Step 4: Wait for Renovate to Create a PR

- Renovate runs on schedule (configured as "before 3am on Tuesday" in renovate.json)
- You can trigger it manually if you have access to the Renovate dashboard
- Once a PR is created (likely for `actions/checkout` update), note the creation timestamp

## Step 5: Monitor the Status Check

After the PR is created:
1. Wait 3+ days (as configured in `minimumReleaseAge`)
2. Check if the `renovate/stability-days` status check transitions to SUCCESS
3. Document the actual behavior in the issue report

## Step 6: Report to Renovate

Once you have reproduced the issue:

1. Go to https://github.com/renovatebot/renovate/issues
2. Search for existing issues about "minimumReleaseAge" or "stability-days"
3. If no existing issue matches, create a new one with:
   - **Title**: "`renovate/stability-days` status check remains PENDING after minimumReleaseAge period"
   - **Description**: Use content from `REPRODUCTION.md`
   - **Link**: Include link to your reproduction repository and the specific PR
   - **Labels**: Add `type:bug`, `status:requirements` if available

## Alternative: Speed Up Testing

To test faster, you can modify `renovate.json` to use shorter periods:

```json
{
    "minimumReleaseAge": "1 hour"
}
```

Or even:

```json
{
    "minimumReleaseAge": "5 minutes"
}
```

This allows you to see the behavior much sooner, but make sure to document the actual production issue (3 days) in your bug report.
