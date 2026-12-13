<p align="center">
  <img src="assets/banner.svg" alt="Awesome Container &amp; Microservices Monitoring Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/Kubernetes-Observability-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes Observability" />
  <img src="https://img.shields.io/badge/OpenTelemetry-Native-F5A800?style=flat-square&logo=opentelemetry&logoColor=white" alt="OpenTelemetry Native" />
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Container & Microservices Monitoring

**A Curated Guide to Kubernetes Observability, Distributed Tracing, APM, Log Aggregation & Self-Hosted Telemetry Pipelines**  
*Last updated: December 2026*

This repository tracks notable **SaaS observability platforms** and **open-source container monitoring projects** for **Kubernetes, Docker, and microservices architectures**. Whether you are an SRE, DevOps engineer, or platform architect, these tools help you monitor distributed systems—covering metrics collection, log aggregation, eBPF instrumentation, distributed tracing, and full-stack MELT (Metrics, Events, Logs, Traces) observability.

---

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The **Container Monitoring** market is valued at approximately **$1.82 billion in 2026** (up from ~$1.4B in 2025) and is projected to surpass **$5 billion by 2031** (~22.5% CAGR), while the broader **Cloud-Native Observability** tools market spans **$10.5B–$11.7B** (12%–14% CAGR). The sector is **moderately concentrated**—a top cohort of commercial vendors (Datadog, Dynatrace, Cisco/Splunk, New Relic, Grafana Labs) captures roughly **48%–53%** of commercial market share, while **OpenTelemetry** and **Prometheus** have standardized instrumentation underneath, enabling a vibrant, fragmented long tail of open-source and eBPF-native challengers.

---

## ☁️ SaaS/Hosted Platforms

Commercial SaaS platforms build on cloud-native telemetry primitives to offer managed APM, infrastructure monitoring, and AI-assisted root cause analysis. Sorted descending by **Revenue / Valuation**:

| Platform | Description | Starting Pricing | Free Tier / Trial Limits | Revenue / Valuation |
| :--- | :--- | :--- | :--- | :--- |
| **[Datadog](https://www.datadoghq.com/)** | Full-stack observability with APM, infrastructure, and log management with 1,000+ integrations. | Infrastructure Pro from **$15/host/mo** (annual) or $18/host/mo (on-demand); APM from **$31/host/mo**; Logs from **$0.10/GB** ingested | **Permanent free tier:** up to **5 basic hosts** with **1-day metric retention** (excludes APM, logs, RUM, and security); plus a **14-day full-platform free trial** | **~$3.43B** (FY25 revenue) / **~$4.0B+** TTM (FY26) |
| **[Dynatrace](https://www.dynatrace.com/)** | Enterprise observability with Grail, Smartscape, and Davis AI root cause analysis. | Foundation & Discovery from **$7/host/mo** ($0.01/host-hr); Infrastructure from **$29/host/mo**; Full-Stack from **$58/8 GiB host/mo** ($0.01/memory-GiB-hr); Logs ~$0.20/GiB | **15-day free trial** with full-featured access and sandbox allowances on host hours, logs, and synthetic checks (data retained 30 days post-trial; no permanent free tier) | **~$2.02B** (FY26 revenue) / **~$11.5B–$13.6B** EV |
| **[New Relic](https://newrelic.com/)** | Usage-based full-stack observability platform with APM, infrastructure, logs, and digital experience monitoring. | **$0.40/GB** data ingest beyond free 100 GB ($0.60/GB Data Plus); Standard edition from **$10/first full platform user** (Core users $49/mo) | **Permanent free tier:** **100 GB/month** data ingest, **1 full platform user**, unlimited basic users, **500 synthetic checks/month**, and 8-day retention | **~$950M–$1.0B** (est. revenue) / **$6.5B** (PE acquisition) |
| **[Sysdig](https://sysdig.com/)** | Cloud-native security and monitoring with runtime threat detection, CNAPP, and CSPM in one agent. | AWS Marketplace from **$72/host/mo** (20-host minimum); entry estimates from **~$20/mo** | **14-day to 30-day free trial** for evaluating Sysdig Secure/Monitor (no permanent free tier) | **~$250M–$283M+** (est. revenue) / **$2.5B** valuation |
| **[Groundcover](https://www.groundcover.com/)** | eBPF-based, Bring-Your-Own-Cloud (BYOC) observability platform as a lightweight alternative to agent-heavy platforms. | Pro plan from **$30/host/mo** (annual); Enterprise from **$35+/host/mo** | **Permanent free tier:** **unlimited hosts and team seats**, **12-hour data retention**, and community Slack support (starts with a **14-day full-feature trial**) | **Early-stage** ($15M+ raised in Series A/B) |

---

## 🔓 Open-Source GitHub Projects

Open-source container monitoring and telemetry projects give SREs and platform teams full data sovereignty and predictable infrastructure costs. Sorted descending by **GitHub_Stars**:

- **[Netdata](https://github.com/netdata/netdata)** <a href="https://github.com/netdata/netdata/stargazers"><img src="https://img.shields.io/github/stars/netdata/netdata?style=social&color=white" alt="Netdata Stars"/></a>  
  **Real-time, distributed full-stack observability with built-in ML.** **GPL v3+** for the Agent. Collects per-second metrics, logs, and OpenTelemetry traces at the edge with ML anomaly detection on every metric and extreme cardinality protection. Scales to 100,000+ nodes without centralizing data.

- **[Grafana](https://github.com/grafana/grafana)** <a href="https://github.com/grafana/grafana/stargazers"><img src="https://img.shields.io/github/stars/grafana/grafana?style=social&color=white" alt="Grafana Stars"/></a>  
  **The universal visualization layer for metrics, logs, and traces.** **AGPL-3.0**. Connects to Prometheus, Loki, Tempo, Elasticsearch, InfluxDB, and Postgres to provide unified dashboards, alerting, and analytics.

- **[Prometheus](https://github.com/prometheus/prometheus)** <a href="https://github.com/prometheus/prometheus/stargazers"><img src="https://img.shields.io/github/stars/prometheus/prometheus?style=social&color=white" alt="Prometheus Stars"/></a>  
  **The de facto standard for Kubernetes metrics collection.** **Apache 2.0**, written in Go as a single binary with pull-based HTTP scraping, a dimensional data model, and Alertmanager deduplication.

- **[SigNoz](https://github.com/SigNoz/signoz)** <a href="https://github.com/SigNoz/signoz/stargazers"><img src="https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white" alt="SigNoz Stars"/></a>  
  **OpenTelemetry-native full-stack MELT platform.** **MIT + Apache 2.0**. Combines APM, distributed tracing, log management, and infrastructure metrics in one ClickHouse + Go backend with a built-in React UI.

- **[Grafana Loki](https://github.com/grafana/loki)** <a href="https://github.com/grafana/loki/stargazers"><img src="https://img.shields.io/github/stars/grafana/loki?style=social&color=white" alt="Loki Stars"/></a>  
  **Horizontally scalable, label-indexed log aggregation.** **AGPL-3.0**. Designed like Prometheus for logs—indexes only metadata labels rather than full text, making it cost-effective at Kubernetes scale.

- **[Cilium](https://github.com/cilium/cilium)** <a href="https://github.com/cilium/cilium/stargazers"><img src="https://img.shields.io/github/stars/cilium/cilium?style=social&color=white" alt="Cilium Stars"/></a>  
  **eBPF-based networking, observability, and security for Kubernetes.** **Apache 2.0**. Provides deep kernel-level service maps, DNS/HTTP/gRPC visibility, and network flow monitoring via Hubble without sidecar overhead.

- **[Jaeger](https://github.com/jaegertracing/jaeger)** <a href="https://github.com/jaegertracing/jaeger/stargazers"><img src="https://img.shields.io/github/stars/jaegertracing/jaeger?style=social&color=white" alt="Jaeger Stars"/></a>  
  **CNCF-graduated distributed tracing platform.** **Apache 2.0**. Built for monitoring and troubleshooting complex microservices architectures, root cause analysis, and service dependency graphs.

- **[VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics)** <a href="https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers"><img src="https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white" alt="VictoriaMetrics Stars"/></a>  
  **High-performance, resource-efficient time-series database.** **Apache 2.0**. Features a stateless architecture (`vminsert`, `vmselect`) uniquely suited to Kubernetes HPA and drop-in Prometheus compatibility.

- **[Thanos](https://github.com/thanos-io/thanos)** <a href="https://github.com/thanos-io/thanos/stargazers"><img src="https://img.shields.io/github/stars/thanos-io/thanos?style=social&color=white" alt="Thanos Stars"/></a>  
  **Highly available Prometheus setup with long-term storage.** **Apache 2.0**. Enables global querying across multiple Prometheus clusters, deduplication, and object-storage retention.

- **[OpenSearch](https://github.com/opensearch-project/OpenSearch)** <a href="https://github.com/opensearch-project/OpenSearch/stargazers"><img src="https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social&color=white" alt="OpenSearch Stars"/></a>  
  **Community-driven search and log analytics suite.** **Apache 2.0**. Provides full-text log search, observability dashboards, and anomaly detection for teams migrating from Elasticsearch.

- **[OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector)** <a href="https://github.com/open-telemetry/opentelemetry-collector/stargazers"><img src="https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white" alt="OpenTelemetry Collector Stars"/></a>  
  **Vendor-agnostic telemetry pipeline.** **Apache 2.0**. Receives, processes, and exports metrics, logs, and traces across any backend, eliminating vendor lock-in.

- **[Pixie](https://github.com/pixie-io/pixie)** <a href="https://github.com/pixie-io/pixie/stargazers"><img src="https://img.shields.io/github/stars/pixie-io/pixie?style=social&color=white" alt="Pixie Stars"/></a>  
  **Instant Kubernetes observability using eBPF.** **Apache 2.0**. Automatically captures telemetry (HTTP/gRPC/SQL traces, CPU flamegraphs, network metrics) with zero manual instrumentation.

> 💡 **Tip:** For a one-command Kubernetes monitoring stack, check out **[kube-prometheus-stack](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack)**, which bundles Prometheus Operator, Grafana, `kube-state-metrics`, and `node-exporter` into a single Helm chart.

---

## 🤝 How to Contribute

1. Fork the repository.
2. Add or update entries in `README.md` (follow the existing table/list format).
3. Include: name, link, concise description, and pricing/Stars_Badge details.
4. Submit a Pull Request with a short explanation.

⭐ **Star the repo if you find it useful!**

---

## 💖 Support

Thank you for checking out **Awesome Container & Microservices Monitoring**! If this curated list helped you evaluate observability tools or build a better monitoring stack, please consider:

- ⭐ **Starring** this repository to help others discover it
- 🍴 **Forking** and contributing new projects or pricing updates
- 📢 **Sharing** it with your SRE, DevOps, and platform engineering peers
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and updates

---

## ⭐ Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Container-Microservices-Monitoring&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Container-Microservices-Monitoring&type=date&legend=top-left)

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Container monitoring platforms collect telemetry that may include sensitive application data; enforce PII redaction in pipelines and access controls on dashboards.
- **Tool choice depends on your architecture:** **Prometheus** is the de facto Kubernetes metrics standard, **Grafana** is the universal visualization layer, **SigNoz** offers a permissively-licensed OpenTelemetry-native MELT platform, **Netdata** excels at real-time edge ML monitoring, and **VictoriaMetrics** is ideal for HPA-driven Kubernetes metrics.

---

**Made for SREs, platform engineers, and organizations building observable distributed systems.**  
Let's make container and microservices monitoring more open, scalable, and cost-predictable.
