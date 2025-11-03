# Requisitos Previos

Sistema base: **Linux (Debian o Ubuntu recomendado)**

Instalar Docker y Docker Compose:

```bash
sudo apt update
sudo apt install docker.io docker-compose -y
sudo systemctl enable docker

# Crear estructura de carpetas del stack
sudo mkdir -p /opt/monitoring-stack/{prometheus-data,grafana-data,loki-data,thanos_compact_data}
cd /opt/monitoring-stack
