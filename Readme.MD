# Documentation Containers

A personal collection of containerized tools — each folder is a self-contained `docker-compose` setup with a readme.

## Streaming / Kafka

| Folder | What it is |
|---|---|
| [kstreams](streaming/kstreams/) | Kafka Streams with stateless + stateful transformations (Scala/Java, Confluent CP) |
| [kstreams_2](streaming/kstreams_2/) | Kafka Streams demo with the Confluent event streaming apps example |
| [kstreams_2_with_opensearch](streaming/kstreams_2_with_opensearch/) | kstreams_2 extended with an OpenSearch sink via Kafka Connect |
| [kstreams_2_with_spring_cloud_stream](streaming/kstreams_2_with_spring_cloud_stream/) | Kafka Streams word-count using Spring Cloud Stream |
| [ksql](streaming/ksql/) | ksqlDB cluster with a custom ARM-compatible ksqldb-cli image |
| [flink](streaming/flink/) | Apache Flink — jobmanager + taskmanager setup |

## Observability

| Folder | What it is |
|---|---|
| [grafana](observability/grafana/) | Full Grafana stack: Prometheus, Loki, Mimir, Tempo, Grafana Agent, fake services |
| [grafana_alloy](observability/grafana_alloy/) | Grafana Alloy tracing pipeline (standalone) |
| [grafana_alloy_for_vscode](observability/grafana_alloy_for_vscode/) | Grafana Alloy tracing pipeline configured for VS Code dev containers |
| [grafana_with_github](observability/grafana_with_github/) | Grafana with the GitHub datasource plugin pre-installed |
| [prometheus](observability/prometheus/) | Bare Prometheus setup |
| [shared](observability/shared/) | Shared Alloy/Tempo/Prometheus/Grafana datasource configs reused across stacks |

## Search

| Folder | What it is |
|---|---|
| [elastic](search/elastic/) | Elasticsearch (single node) |
| [opensearch](search/opensearch/) | OpenSearch (single node) |

## AWS Local

| Folder | What it is |
|---|---|
| [localstack](aws/localstack/) | LocalStack — local AWS cloud emulation |
| [sqs](aws/sqs/) | SQS/SNS via LocalStack with pass4s (Scala) playground |

## AI / Workflow

| Folder | What it is |
|---|---|
| [langfuse](ai/langfuse/) | Langfuse — LLM observability and tracing, self-hosted |
| [n8n](ai/n8n/) | n8n — workflow automation / no-code tool |

## Infrastructure / Other

| Folder | What it is |
|---|---|
| [alpine](infra/alpine/) | Alpine image with kcat for Kafka CLI work |
| [minikube](infra/minikube/) | Minikube — local Kubernetes cluster |
| [swagger](infra/swagger/) | Swagger Editor |
| [valhalla](infra/valhalla/) | Valhalla — open-source routing engine |
| [wasm](infra/wasm/) | WebAssembly notes and tooling |
