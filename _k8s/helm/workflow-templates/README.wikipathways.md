# WikiPathways workflow (opt-in, dev)

The `crawler-wikipathways` template is disabled by default. Enabling it adds one
new template; existing templates and pinned images are unchanged. No CronWorkflow
is created. This integration targets dev only.

After the reviewed application changes have been signed, published, and assigned
immutable image tags or digests, set these Helm values in the dev configuration:

```yaml
wikipathways:
  enabled: true
  crawlerImage: ghcr.io/jvalue/crawler-general:REVIEWED_COMMIT
  downloaderImage: ghcr.io/jvalue/downloader-general:REVIEWED_COMMIT
```

`REVIEWED_COMMIT` is a placeholder to replace with the published signed commit's
image tag. Neither field has a default image, so enabling without specifying
them fails during Helm rendering. Do not use unpublished worktree commit IDs.

The template uses the existing `argo-workflow` service account and database,
MinIO and registry secrets. Endpoints and secret names are configurable under
`wikipathways` in `values.yaml`; defaults match the existing crawler namespace.
The management secret is optional for local checks. The S3 bucket must exist.

Available workflow parameters:

| Parameter | Default | Meaning |
| --- | --- | --- |
| `action` | `plan` | `plan`, `run`, or `resume` |
| `runId` | empty | Existing catalog run UUID; empty `run` creates a new plan |
| `maxFileBytes` | `1048576` | Per-file cap for new plans |
| `maxTotalBytes` | `20971520` | Selected-content cap for new plans |

The first step explicitly initializes the additive harvest catalog. The planning
action lists files and sizes in the workflow logs without downloading payloads.
Copy its run UUID into a `run` invocation to execute that snapshot. Existing
plans keep their stored limits when resumed. `completed_with_skips` in the
manifest indicates a bounded subset, not a complete mirror.

During execution the coordinator publishes jobs to `harvest-downloads.v1` and
waits for terminal results. A worker sidecar processes that queue and is stopped
with the workflow pod. The existing `download-urls` consumers remain separate.
The workflow has a configurable overall deadline (one hour by default); a timed
out run can be resumed after its leases expire. Successful files remain stored.

Rollback consists of returning to the previous pinned images/template or
disabling this new template and stopping its active workflows. Keep the additive
catalog tables and S3 objects; no destructive rollback migration is required.

Local rendering (does not deploy):

```sh
helm lint _k8s/helm/workflow-templates
helm template local _k8s/helm/workflow-templates --set wikipathways.enabled=true --set wikipathways.crawlerImage=biomed-wikipathways-crawler:local --set wikipathways.downloaderImage=biomed-wikipathways-downloader:local
```
