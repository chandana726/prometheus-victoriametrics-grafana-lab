# Prometheus + VictoriaMetrics + Grafana Observability Dashboard

This repository contains a observability dashboard built using:

- **Prometheus** for metrics scraping
- **node_exporter** for host-level metrics
- **VictoriaMetrics** for scalable storage via `remote_write`
- **Grafana** for visualization

The setup is intentionally done using **plain Docker** to clearly understand
metric flow, networking, and configuration without abstractions.

---

## Architecture

node_exporter → Prometheus → VictoriaMetrics → Grafana

## Key Configuration

The Prometheus configuration (`prometheus.yml`) includes:
- Scraping Prometheus itself
- Scraping `node_exporter`
- Forwarding metrics to VictoriaMetrics using `remote_write`


## Getting Started 

This section walks through installation to CPU dashboard step by step.


### Prerequisites

- Docker Desktop installed and running  
- Basic terminal / PowerShell knowledge


  ---

### Prerequisites

- Docker Desktop installed and running  
- Basic terminal / PowerShell knowledge  

---

```md
### Step 1: Create Docker network

```bash
docker network create observability-net

Step 2: Run VictoriaMetrics
docker run -d \
  --name victoriametrics \
  --network observability-net \
  -p 8428:8428 \
  victoriametrics/victoria-metrics

Verify:
Open http://localhost:8428

Step 3: Configure Prometheus
Create a file named prometheus.yml:

global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["prometheus:9090"]

  - job_name: "node"
    static_configs:
      - targets: ["node_exporter:9100"]

remote_write:
  - url: "http://victoriametrics:8428/api/v1/write"

Step 4: Run Prometheus
docker run -d \
  --name prometheus \
  --network observability-net \
  -p 9090:9090 \
  -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml \
  prom/prometheus

Verify:

Open http://localhost:9090

Go to Status → Targets

Both prometheus and node should be UP

Step 5: Run node_exporter
docker run -d \
  --name node_exporter \
  --network observability-net \
  -p 9100:9100 \
  prom/node-exporter


Verify:
Open http://localhost:9100/metrics

Step 6: Run Grafana
docker run -d \
  --name grafana \
  --network observability-net \
  -p 3000:3000 \
  grafana/grafana


Login:

URL: http://localhost:3000

Username: admin

Password: admin

Step 7: Add VictoriaMetrics as Data Source in GrafanaGo to Settings → Data Sources

Click Add data source

Select Prometheus

URL:http://victoriametrics:8428

Click Save & Test

Step 8: Create CPU Usage Dashboard
Create → Dashboard → Add panel

Switch to Code mode

Use this query:
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100)

Save dashboard as: Node Observability Dashboard




