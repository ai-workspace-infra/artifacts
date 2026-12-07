# Observability Stack Chart

This chart deploys the metrics, logs, traces, collector, and Grafana services. It does not create public DNS records or an ingress. `grafana.rootUrl` configures Grafana's externally visible URL and should match the hostname served by the separately managed ingress. `domain` is only a fallback for the in-cluster Grafana URL when `grafana.rootUrl` is unset.

The umbrella `open-platform` chart keeps this subchart independently configurable through `observability-stack.grafana.rootUrl` and `observability-stack.domain`. The Web SaaS Caddy ingress is managed by the independent `distributed-web-saas-fullstack` chart.

## Container resource budgets

The Deployment assigns explicit Kubernetes requests and limits to VictoriaMetrics, VictoriaLogs, VictoriaTraces, the OpenTelemetry Collector, and Grafana. Each component can be tuned independently with `<component>.resources`; the optional plugin installer uses `grafana.pluginInstallerResources`. Review the sum of these per-container values against node allocatable capacity and co-located workloads before rollout.


## Canonical kubelet/cAdvisor ownership

`telemetry.kubernetes.metricGroups` explicitly selects kubeletstats groups. The default remains `[node, pod, container, volume]` for backwards compatibility. Empty, unknown or duplicate groups are rejected when collection is enabled. This parameter does not disable OTLP or span metrics.

When another canonical scraper collects raw `/metrics/cadvisor`, select `[node, pod, volume]` to avoid receiving container metrics twice. In the pinned OTel receiver, `container.memory.working_set` is enabled with byte units and exports as `container_memory_working_set_bytes`, also present in raw cAdvisor. Keep the `node` group and the kubeletstats receiver in the metrics pipeline so existing `k8s_node_*` overview queries retain their source. This configuration contract is not evidence of fresh runtime metrics; confirm series identity/counts and freshness after the separately authorized rollout.

## MCP

This chart serves no MCP endpoints. The MCP servers (VictoriaMetrics/Logs/Traces, SSH) and their
authenticated gateway come from the `platform-mcp` chart; grafana-mcp-server comes from the `grafana` chart.

## OTLP archive delivery

Set `otelCollector.archive.enabled` to add archive pipelines to the existing OTLP receiver. The archive pipelines send logs and traces to `otelCollector.archive.endpoint`, which must be an HTTPS origin. The existing real-time exporters keep their configuration. Each archive exporter retries transient errors and persists pending batches to its own PVC.

Provide `otelCollector.archive.existingSecret` with `username` and `password` keys from the existing secret-management workflow. Set `logsClaim` and `tracesClaim` to separate pre-created PVCs in the release namespace. Their storage class must make the mounts writable by UID and GID `10001`. Limit each PVC's capacity and size `queueSize` in requests to fit the measured traffic and recovery window. The archive configuration uses one replica and the `Recreate` strategy so a second collector cannot open the same queue database during a rollout. Disable HPA for this configuration.

Before enabling archive delivery, confirm the endpoint's TLS and authentication from the receiver and check that replay from object storage works. Check both ingestion paths during a controlled outage and after a collector restart. To stop archive delivery, disable the archive configuration. Retain the PVCs if pending data must be replayed after enabling delivery again.

## Traefik IngressRoute & Middleware Integration

For environments utilizing Traefik (e.g. SIT-K3S-V6, PROD-K3S-V6), the chart can optionally create Traefik `Middleware` (stripPrefix) and `IngressRoute` resources for:
- `/ingest/metrics/api/v1/write`, `/ingest/logs/`, `/ingest/otlp/` (Ingest route with `observability-ingest-prefix`)
- `/api/v1/query`, `/api/v1/query_range` (Metrics query route)
- `/` (Grafana UI root)

To enable Traefik IngressRoutes:
```yaml
traefik:
  ingressRoute:
    enabled: true
    host: observability.svc.plus
```

Reference: [pinned OTel kubeletstats metadata](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.114.0/receiver/kubeletstatsreceiver/metadata.yaml).
