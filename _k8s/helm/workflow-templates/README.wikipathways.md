# WikiPathways Workflow

`crawler-wikipathways` is an opt-in Dev workflow that downloads WikiPathways releases to S3 and can import GMT data for one organism into PostgreSQL.

## Setup

Enable the workflow in the Dev Helm values and replace `REVIEWED_COMMIT` with the published image tag. This example also enables GMT import. Use a crawler image with the GMT importer and a GraphQL image with the `wikiPathways` field.

```yaml
wikipathways:
  enabled: true
  crawlerImage: ghcr.io/jvalue/crawler-general:REVIEWED_COMMIT
  downloaderImage: ghcr.io/jvalue/downloader-general:REVIEWED_COMMIT
  gmtImport:
    enabled: true
```

The workflow uses the `argo-workflow` service account and an existing S3 bucket. Configure endpoints and secrets in [values.yaml](values.yaml).

For downloads, create the `rabbitmq-credentials` Secret in the workflow namespace with the AMQP URL under `RABBITMQ_URL`. Set `wikipathways.rabbitmqSecret` to use a different Secret.

The importer defaults to `xml-db` and `xml-db-credentials`. The import role creates the `wikipathways` schema and tables and writes snapshots. The GraphQL role reads those tables.

## Run in Argo

1. Submit the workflow with `action=plan` and review the file list and sizes. The default limits are 1 MiB per file and 20 MiB per run.
2. Submit `action=run` with the plan's `runId`. Set `importOrganism` to an organism such as `Homo sapiens` to import its completed GMT. Leave the field blank for a download-only run.
3. Use `action=resume` with the same `runId` to retry a failed or timed-out harvest. The run keeps its original limits and completed files.

## Validate

Pass your Dev values file to Helm from the repository root.

```sh
helm lint _k8s/helm/workflow-templates --strict -f dev-values.yaml
helm template local _k8s/helm/workflow-templates -f dev-values.yaml --show-only templates/wikipathways.yaml
```
