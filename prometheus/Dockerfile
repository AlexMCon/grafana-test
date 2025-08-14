FROM prom/prometheus:latest

# Copy configuration
COPY prometheus.yml /etc/prometheus/prometheus.yml

# Create a script to handle environment variable substitution
USER root
RUN apk add --no-cache gettext

# Create entrypoint script
RUN echo '#!/bin/sh' > /docker-entrypoint.sh && \
    echo 'envsubst < /etc/prometheus/prometheus.yml > /tmp/prometheus.yml' >> /docker-entrypoint.sh && \
    echo 'mv /tmp/prometheus.yml /etc/prometheus/prometheus.yml' >> /docker-entrypoint.sh && \
    echo 'exec /bin/prometheus "$@"' >> /docker-entrypoint.sh && \
    chmod +x /docker-entrypoint.sh

USER nobody

EXPOSE 9090

ENTRYPOINT ["/docker-entrypoint.sh"]
CMD ["--config.file=/etc/prometheus/prometheus.yml", \
     "--storage.tsdb.path=/prometheus", \
     "--storage.tsdb.retention.time=15d", \
     "--storage.tsdb.retention.size=50GB", \
     "--web.console.libraries=/usr/share/prometheus/console_libraries", \
     "--web.console.templates=/usr/share/prometheus/consoles", \
     "--web.enable-lifecycle"]