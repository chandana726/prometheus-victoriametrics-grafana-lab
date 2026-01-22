# Prometheus + VictoriaMetrics + Grafana Observability Lab

This repository contains a hands-on observability lab built using:

- Prometheus for metrics scraping
- node_exporter for host-level metrics
- VictoriaMetrics for scalable storage via remote_write
- Grafana for visualization

The setup is intentionally done using plain Docker to understand
metric flow, networking, and configuration clearly.

-----

## Architecture

node_exporter → Prometheus → VictoriaMetrics → Grafana

------

## Key Configuration

The Prometheus configuration (`prometheus.yml`) includes:
- Scraping Prometheus itself
- Scraping node_exporter
- Forwarding metrics to VictoriaMetrics using remote_write

-----

## Example PromQL

### CPU Usage (%)
```promql
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100)

---------


## Screenshots

### Prometheus Targets
![Prometheus Targets](screenshots/prometheus-targets.png)

### Grafana CPU Usage
![Grafana CPU](screenshots/grafana-cpu-usage.png)

### VictoriaMetrics Query
![VictoriaMetrics](screenshots/victoriametrics-query.png)
