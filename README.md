# Release Bot

Automates release tracking ticket creation for Rancher observability work.

The bot:
- Finds latest milestones for `v2.12` to `v2.16` in `rancher/rancher`
- Pulls project issues from GitHub project filter: `project:rancher/<number>`
- Builds release tables for chart versions from `rancher/charts`
- Splits chart versions into:
  - `Released Versions` (non-rc)
  - `Un-releaseed Versions` (rc, only shown when rc commit date is newer)
- Generates:
  - `report.md`
  - `report.html`
- Creates one issue in the configured repository (default `rancher/observability-e2e`) when dry-run is disabled

## Repository Structure

- `bot.py` - main bot logic
- `.github/workflows/release-bot.yml` - manual GitHub Actions workflow
- `requirements.txt` - Python dependencies
- `.env` - local runtime variables (not committed)

## Requirements

- Python 3.12+ recommended
- A GitHub token with:
  - `repo`
  - `read:org`
  - Access to the issue repository and permission to create issues there for live runs
    (fine-grained tokens need Issues: read and write, plus any required organization SSO authorization)

## Local Setup

1. Create virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Create `.env` in project root:

```env
GH_TOKEN=ghp_xxx
ACTOR=your-github-username
PROJECT_NUMBER=githubprojectnumber
ISSUE_REPOSITORY=rancher/observability-e2e
DRY_RUN=true
MILESTONE_V216=auto
MILESTONE_V215=v2.15.2
MILESTONE_V214=v2.14.6
MILESTONE_V213=v2.13.10
MILESTONE_V212=v2.12.14
```

You can also set any milestone value to `auto` in `.env` to let the bot pick
the newest milestone automatically for that series.

4. Run with shell-exported env:

```bash
set -a && source .env && set +a && python3 bot.py
```

5. Or run directly with `.env` file loading (no `source` needed):

```bash
python3 bot.py --env-file .env
```

6. Optional CLI overrides (CLI takes precedence over `.env`/env vars):

```bash
python3 bot.py \
  --env-file .env \
  --project-number 101 \
  --issue-repository rancher/observability-e2e \
  --dry-run true \
  --milestone-v216 auto \
  --milestone-v215 v2.15.2 \
  --milestone-v214 v2.14.6 \
  --milestone-v213 v2.13.10 \
  --milestone-v212 v2.12.14
```

## GitHub Actions Usage

Workflow: `Release Bot`

Trigger:
- `workflow_dispatch`
- Inputs:
  - `project_number` (required)
  - `issue_repository` (default: `rancher/observability-e2e`)
  - `dry_run` (default: `true`)
  - `milestone_v216` (text, default: `auto`)
  - `milestone_v215` (text, default: `auto`)
  - `milestone_v214` (text, default: `auto`)
  - `milestone_v213` (text, default: `auto`)
  - `milestone_v212` (text, default: `auto`)

`auto` means the bot will resolve the latest milestone in that series at run
time. If you pick a specific value, that exact milestone is used.

Accepted values in the text box:
- `auto`
- A full milestone string like `v2.16.0`, `v2.15.3`, `v2.14.7`, `v2.13.11`, or `v2.12.18`

The workflow uses secret:
- `RANCHER_BOT_TOKEN` (mapped to `GH_TOKEN`)

After the run completes, the workflow uploads two artifacts:
- `release-bot-report-html` for `report.html`
- `release-bot-report-md` for `report.md`

Add this in repository settings:
- `Settings -> Secrets and variables -> Actions -> New repository secret`

## Dry Run vs Live Run

- `dry_run=true`
  - No issue is created
  - Reports are generated
  - Full output printed in logs

- `dry_run=false`
  - Creates an issue in `issue_repository`

Reports are written before issue creation, so they remain available if posting fails.
Successful live runs update the reports with the issue link.

## Output Format

### Summary
- Milestone
- Open
- Closed
- Total

### Milestone Issues
- Open issues only, grouped by milestone; closed issues remain included in summary totals

### Chart Versions (per release)
Columns:
- Chart
- Released Versions
- Un-releaseed Versions
- Owner
- Done

Notes:
- Checkbox entries are rendered in the `Done` table column for each row.

## Troubleshooting

### `404 Not Found` when creating an issue
Verify the `issue_repository` owner and name. GitHub may also return 404 when
`RANCHER_BOT_TOKEN` cannot access the repository; grant it access and issue-write
permission, and authorize it for the organization if required.

### `422 Unprocessable Entity` on search/issues
Usually token scope/visibility issue.

Check:
- Token has `read:org`
- Token user can access `project:repo/<PROJECT_NUMBER>`

### `RemoteDisconnected` or transient network failure
The bot includes retry + backoff + timeout for API calls. Re-run if GitHub is unstable.


## Safety

Recommended default is `DRY_RUN=true` for manual runs.
