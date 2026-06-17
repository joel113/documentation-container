# Documentation Containers

A personal collection of containerized tools — each folder is a self-contained `docker-compose` setup with a readme.

## Streaming / Kafka

| Folder | What it is |
|---|---|
| [kstreams](kstreams/) | Kafka Streams with stateless + stateful transformations (Scala/Java, Confluent CP) |
| [kstreams_2](kstreams_2/) | Kafka Streams demo with the Confluent event streaming apps example |
| [kstreams_2_with_opensearch](kstreams_2_with_opensearch/) | kstreams_2 extended with an OpenSearch sink via Kafka Connect |
| [kstreams_2_with_spring_cloud_stream](kstreams_2_with_spring_cloud_stream/) | Kafka Streams word-count using Spring Cloud Stream |
| [ksql](ksql/) | ksqlDB cluster with a custom ARM-compatible ksqldb-cli image |
| [flink](flink/) | Apache Flink — jobmanager + taskmanager setup |

## Observability

| Folder | What it is |
|---|---|
| [grafana](grafana/) | Full Grafana stack: Prometheus, Loki, Mimir, Tempo, Grafana Agent, fake services |
| [grafana_alloy](grafana_alloy/) | Grafana Alloy tracing pipeline (standalone) |
| [grafana_alloy_for_vscode](grafana_alloy_for_vscode/) | Grafana Alloy tracing pipeline configured for VS Code dev containers |
| [grafana_with_github](grafana_with_github/) | Grafana with the GitHub datasource plugin pre-installed |
| [prometheus](prometheus/) | Bare Prometheus setup |
| [shared](shared/) | Shared Alloy/Tempo/Prometheus/Grafana datasource configs reused across stacks |

## Search

| Folder | What it is |
|---|---|
| [elastic](elastic/) | Elasticsearch (single node) |
| [opensearch](opensearch/) | OpenSearch (single node) |

## AWS Local

| Folder | What it is |
|---|---|
| [localstack](localstack/) | LocalStack — local AWS cloud emulation |
| [sqs](sqs/) | SQS/SNS via LocalStack with pass4s (Scala) playground |

## AI / Workflow

| Folder | What it is |
|---|---|
| [langfuse](langfuse/) | Langfuse — LLM observability and tracing, self-hosted |
| [n8n](n8n/) | n8n — workflow automation / no-code tool |

## Infrastructure / Other

| Folder | What it is |
|---|---|
| [alpine](alpine/) | Alpine image with kcat for Kafka CLI work |
| [minikube](minikube/) | Minikube — local Kubernetes cluster |
| [swagger](swagger/) | Swagger Editor |
| [valhalla](valhalla/) | Valhalla — open-source routing engine |
| [wasm](wasm/) | WebAssembly notes and tooling |
