# Python Network Performance Monitor

A Python tool that monitors host availability, latency and packet loss using ICMP ping. It records results, triggers threshold-based alerts, and exports metrics to Prometheus for visualisation in Grafana.

## Features

- Monitors five configurable hosts every 60 seconds
- Measures average latency and packet loss
- Alerts on unreachable hosts, latency above 100 ms, or packet loss above 5%
- Saves timestamped measurements to daily CSV reports and alerts to a log
- Exposes availability, latency, packet-loss and alert metrics to Prometheus
- Visualises collected metrics in Grafana

## Architecture

The Python monitor runs on Windows. Prometheus and Grafana run in Docker containers.

```text
Windows host                         Docker
+---------------------+       +------------------+
| Python monitor      | ----> | Prometheus       |
| ICMP checks         |       | scrapes :8000    |
| /metrics :8000      |       +--------+---------+
+---------------------+                |
                                       v
                              +------------------+
                              | Grafana          |
                              | visualises data  |
                              +------------------+
```

## Screenshots

### Grafana Dashboard

The dashboard displays latency by host, packet loss by host and the latest host status.

![Grafana dashboard](screenshots/grafana-dashboard.png)

### Prometheus Metrics Endpoint

The Python monitor exposes per-host availability, latency, packet-loss and alert metrics at `/metrics`.

![Prometheus metrics endpoint](screenshots/prometheus-metrics.png)

### Live Monitoring and Summary Analysis

![Live monitor output](https://github.com/user-attachments/assets/6fd10e5d-b6fd-4141-80cd-b9c413cee0c6)

![Summary analysis output](https://github.com/user-attachments/assets/939bcb95-79b1-4803-bba9-fd25847237c5)

## Project Files

| File | Purpose |
|---|---|
| `monitor.py` | Monitoring loop and Prometheus metrics endpoint |
| `pinger.py` | Runs ping checks and parses results |
| `alerter.py` | Checks thresholds and records alerts |
| `reporter.py` | Writes daily CSV reports |
| `analyser.py` | Summarises report data |
| `config.json` | Hosts and alert thresholds |
| `prometheus.yml` | Prometheus scrape configuration |
| `docker-compose.yml` | Runs Prometheus and Grafana |
| `logs/` | Generated reports and alert logs |

## Requirements

- Windows
- Python 3.8+
- Docker Desktop with Docker Compose
- Python package: `prometheus-client`

Install the dependency:

```bash
pip install prometheus-client
```

## Run

Clone the repository:

```bash
git clone https://github.com/siddharthkm-06/network-performance-monitor.git
cd network-performance-monitor
```

Start Prometheus and Grafana:

```bash
docker compose up -d
```

In a separate terminal, start the Python monitor:

```bash
python monitor.py
```

The metrics endpoint is available at `http://localhost:8000/metrics`.

- Prometheus: `http://localhost:9090`
- Grafana: `http://localhost:3000`

In Grafana, add Prometheus as a data source using `http://prometheus:9090`. Configure the dashboard panels to query the exported metrics.

Stop the containers with:

```bash
docker compose down
```

Stop the Python monitor separately with `Ctrl+C`.

## Configuration

Edit `config.json` to change the monitored hosts, polling interval, ping count and alert thresholds. The default configuration checks five public DNS endpoints every 60 seconds, with four ping requests per host.

Prometheus scrapes the Python metrics endpoint every 10 seconds, as configured in `prometheus.yml`.

## Notes

- The ping implementation uses the Windows `ping -n` command.
- Prometheus collects metrics while the Python monitor is running and its endpoint is reachable.
- ICMP responses may be blocked or rate-limited by networks or destination hosts.
- The analyser's availability figure is a cycle-based estimate, not a formal SLA uptime calculation.
