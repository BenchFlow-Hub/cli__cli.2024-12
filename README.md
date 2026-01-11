# cli/cli Fixture - December 2024

GitHub API response fixture for the `cli/cli` repository.

## Contents

- `prs.json` - 50 PRs created between 2024-12-01 and 2024-12-31
- `issues.json` - 61 issues created between 2024-12-01 and 2024-12-31

## Usage

This fixture is used by the `gh-repo-analytics` task in SkillsBench to provide deterministic test data.

## Data Snapshot

Captured on 2026-01-11 from:
```bash
gh pr list --repo cli/cli --state all --search "created:2024-12-01..2024-12-31" --json number,state,author,createdAt,mergedAt,closedAt --limit 1000
gh issue list --repo cli/cli --state all --search "created:2024-12-01..2024-12-31" --json number,state,labels,createdAt,closedAt --limit 1000
```
