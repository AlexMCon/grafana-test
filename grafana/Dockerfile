FROM grafana/grafana:latest

# Install useful plugins
ENV GF_INSTALL_PLUGINS=grafana-piechart-panel,grafana-worldmap-panel,grafana-clock-panel

# Copy datasource configuration
COPY datasources/prometheus.yml /etc/grafana/provisioning/datasources/prometheus.yml

# Copy dashboard provisioning configuration
COPY dashboards/*.json /etc/grafana/provisioning/dashboards/
COPY dashboard-config.yml /etc/grafana/provisioning/dashboards/dashboard-config.yml

# Set environment defaults
ENV GF_SECURITY_ADMIN_USER=admin
ENV GF_USERS_ALLOW_SIGN_UP=false
ENV GF_SERVER_ROOT_URL=https://%(domain)s
ENV GF_ANALYTICS_REPORTING_ENABLED=false
ENV GF_ANALYTICS_CHECK_FOR_UPDATES=false

EXPOSE 3000