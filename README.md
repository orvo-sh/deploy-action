# Orvo Deploy Action

GitHub Action to record deployments in Orvo from any CI/CD workflow, with automatic commit SHA, commit message, repository URL, author name, GitHub avatar, and idempotency handling.

## Usage

```yaml
- name: Record deployment in Orvo
  if: always()
  uses: orvo-sh/deploy-action@v1
  with:
    ingestion-key: ${{ secrets.ORVO_INGESTION_KEY }}
    service: checkout-api
    environment: production
    version: ${{ github.ref_name }}-${{ github.sha }}
    status: ${{ job.status == 'success' && 'success' || 'failed' }}
```

## Tracking `in_progress` to `success` / `failed`

Reuse the same `idempotency-key` before and after your deploy step to update a single deployment record cleanly:

```yaml
- name: Mark deployment started
  uses: orvo-sh/deploy-action@v1
  with:
    ingestion-key: ${{ secrets.ORVO_INGESTION_KEY }}
    service: checkout-api
    environment: production
    version: ${{ github.sha }}
    status: in_progress
    idempotency-key: deploy-${{ github.run_id }}-${{ github.job }}

- name: Deploy service
  run: ./scripts/deploy.sh

- name: Record deployment result
  if: always()
  uses: orvo-sh/deploy-action@v1
  with:
    ingestion-key: ${{ secrets.ORVO_INGESTION_KEY }}
    service: checkout-api
    environment: production
    version: ${{ github.sha }}
    status: ${{ job.status == 'success' && 'success' || 'failed' }}
    idempotency-key: deploy-${{ github.run_id }}-${{ github.job }}
```

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `ingestion-key` | Yes | — | App ingestion key (`ing_...`) |
| `service` | Yes | — | Service name matching your telemetry |
| `environment` | Yes | — | Environment name (e.g., `production`, `staging`) |
| `version` | Yes | — | Release version or build identifier |
| `status` | No | `success` | `in_progress`, `success`, `failed`, or `rolled_back` |
| `ingest-url` | No | `https://ingest.orvo.sh` | Base URL of your Orvo ingest endpoint |
| `commit-sha` | No | `$GITHUB_SHA` | Commit SHA |
| `commit-message` | No | `git log -1 --pretty=%s` | Commit message |
| `repository-url` | No | `${GITHUB_SERVER_URL}/${GITHUB_REPOSITORY}` | Repository URL |
| `author` | No | `git log -1 --pretty=%an` or `$GITHUB_ACTOR` | Author name |
| `author-avatar-url` | No | GitHub event sender avatar | HTTPS avatar URL |
| `idempotency-key` | No | `gha-${GITHUB_RUN_ID}-${GITHUB_JOB}-${service}` | Idempotency key |
| `deployed-at` | No | Server receipt time | RFC3339 timestamp |

## Outputs

| Output | Description |
| --- | --- |
| `deployment-id` | The recorded deployment ID (`dep_...`) |
| `created` | `true` if a new row was inserted, `false` if an existing row was updated |
