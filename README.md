# Prometheus + Grafana System Metrics Client

This repository provides a ready-to-use Docker-based monitoring stack for collecting and visualizing system metrics using Prometheus and Grafana. It is ideal for monitoring Linux servers and containers with minimal setup.

## Features
- **Prometheus**: Collects metrics from itself and Node Exporter.
- **Node Exporter**: Exposes system metrics (CPU, memory, disk, network) for Prometheus.
- **Grafana**: Visualizes metrics with a pre-configured dashboard.
- **Docker Compose**: One-command setup for all services.

## Directory Structure
```
├── docker-compose.yml
├── grafana
│   ├── dashboards
│   │   └── system-metrics.json
│   └── provisioning
│       ├── dashboards
│       │   └── dashboard.yml
│       └── datasources
│           └── datasource.yml
└── prometheus
    └── prometheus.yml
```

## Quick Start
1. **Clone the repository**
   ```bash
   git clone <repo-url>
   cd prometheus-grafana-sys-client
   ```
2. **Set environment variables** (optional, defaults provided)
   - `PROMETHEUS_PORT` (default: 9090)
   - `NODE_EXPORTER_PORT` (default: 9100)
   - `GRAFANA_PORT` (default: 3000)
3. **Start the stack**
   ```bash
   docker-compose up -d
   ```
4. **Access Grafana**
   - URL: `http://localhost:3000`
   - Default login: `admin` / `admin`
   - Dashboard: "system-metrics"

## Configuration Details
### Prometheus
- Configured via `prometheus/prometheus.yml` to scrape itself and Node Exporter.

### Node Exporter
- Exposes system metrics at `${NODE_EXPORTER_PORT}:9100`.

### Grafana
- Provisioned with Prometheus datasource (`grafana/provisioning/datasources/datasource.yml`).
- Loads dashboard from `grafana/dashboards/system-metrics.json` via provisioning config (`grafana/provisioning/dashboards/dashboard.yml`).

## Customization
- **Add dashboards**: Place JSON files in `grafana/dashboards/` and update provisioning configs.
- **Modify Prometheus targets**: Edit `prometheus/prometheus.yml`.

## Stopping & Removing
```bash
docker-compose down
```