# Prometheus & Grafana Monitoring Stack

This repository provides a complete monitoring solution for PostgreSQL clusters with Prometheus and Grafana, designed for deployment on Railway.

## 🚀 Quick Start

### Local Development

1. Clone the repository:
```bash
git clone <your-repo-url>
cd grafana-prometheus-railway
```

2. Copy and configure environment variables:
```bash
cp .env.example .env
# Edit .env with your actual service URLs
```

3. Start the monitoring stack:
```bash
docker-compose up -d
```

4. Access services:
- Prometheus: http://localhost:9090
- Grafana: http://localhost:3001 (default login: admin/admin)

### Railway Deployment

1. Push to GitHub:
```bash
git add .
git commit -m "Add monitoring stack"
git push origin main
```

2. In Railway:
   - Create a new project
   - Connect your GitHub repository
   - Railway will detect the `railway.json` and deploy both services

3. Configure environment variables in Railway:
   - Set all URLs to internal Railway service addresses
   - Use format: `service-name.railway.internal:port`

## 📊 Architecture

```
PostgreSQL Nodes → postgres-exporter → Prometheus → Grafana
                                      ↑
                            API Service /metrics
```

## 🔧 Configuration

### Prometheus Targets

Edit `prometheus/prometheus.yml` to configure scrape targets:
- PostgreSQL exporters (port 9187)
- API service metrics endpoint
- PGPool metrics (if available)

### Grafana Dashboards

Pre-configured dashboards in `grafana/dashboards/`:
- PostgreSQL Cluster Overview
- Connection pool statistics
- Replication monitoring

### Environment Variables

Required environment variables:
- `POSTGRES_PRIMARY_EXPORTER_URL` - Primary PostgreSQL exporter
- `POSTGRES_REPLICA1_EXPORTER_URL` - Replica 1 exporter
- `POSTGRES_REPLICA2_EXPORTER_URL` - Replica 2 exporter
- `FASTIFY_API_URL` - API service metrics endpoint
- `GF_SECURITY_ADMIN_PASSWORD` - Grafana admin password

## 📈 Available Metrics

### PostgreSQL Metrics
- Active connections per database
- Transaction rates (commits/rollbacks)
- Cache hit ratios
- Database sizes
- Replication lag
- Lock statistics

### API Metrics
- Request rates and latencies
- Connection pool utilization
- Error rates
- Resource usage

## 🛠️ Troubleshooting

### Check Prometheus Targets
```bash
curl http://localhost:9090/api/v1/targets
```

### Verify Exporter Metrics
```bash
# PostgreSQL exporter
curl http://localhost:9187/metrics

# API metrics
curl http://localhost:3000/metrics
```

### View Prometheus Logs
```bash
docker-compose logs prometheus
```

### View Grafana Logs
```bash
docker-compose logs grafana
```

## 📝 Adding Custom Dashboards

1. Create dashboard in Grafana UI
2. Export as JSON
3. Save to `grafana/dashboards/`
4. Rebuild and redeploy

## 🔐 Security Notes

- Change default Grafana password immediately
- Use strong passwords for all services
- Configure firewall rules for production
- Enable HTTPS for external access

## 📚 Resources

- [Prometheus Documentation](https://prometheus.io/docs/)
- [Grafana Documentation](https://grafana.com/docs/)
- [postgres_exporter](https://github.com/prometheus-community/postgres_exporter)
- [Railway Documentation](https://docs.railway.app/)