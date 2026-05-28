# Prometheus Metrics Reference

## APISIX Metrics (job: apisix, port: 9091)

| Metric | Type | Description |
|--------|------|-------------|
| apisix_http_status | Counter | HTTP responses by status code, route, service |
| apisix_http_latency_bucket | Histogram | Request/upstream latency distribution |
| apisix_bandwidth | Counter | Ingress/egress bytes by route |
| apisix_nginx_http_current_connections | Gauge | Active/reading/writing/waiting connections |

### Useful Queries

```promql
# Request rate by route
sum(rate(apisix_http_status[5m])) by (route)

# Error rate percentage
sum(rate(apisix_http_status{code=~"5.."}[5m])) / sum(rate(apisix_http_status[5m])) * 100

# P99 latency
histogram_quantile(0.99, sum(rate(apisix_http_latency_bucket{type="request"}[5m])) by (le))

# Upstream P99 by route
histogram_quantile(0.99, sum(rate(apisix_http_latency_bucket{type="upstream"}[5m])) by (le, route))
```

## PostgreSQL Metrics (job: postgres, port: 9187)

| Metric | Type | Description |
|--------|------|-------------|
| pg_stat_database_numbackends | Gauge | Active connections per database |
| pg_stat_database_xact_commit | Counter | Committed transactions |
| pg_stat_database_xact_rollback | Counter | Rolled back transactions |
| pg_stat_database_blks_hit | Counter | Buffer cache hits |
| pg_stat_database_blks_read | Counter | Disk reads (cache miss) |
| pg_stat_database_deadlocks | Counter | Deadlock count |
| pg_settings_max_connections | Gauge | Max allowed connections (100) |

### Useful Queries

```promql
# Connection utilization %
sum(pg_stat_database_numbackends) / pg_settings_max_connections * 100

# Cache hit ratio
pg_stat_database_blks_hit / (pg_stat_database_blks_hit + pg_stat_database_blks_read) * 100

# Transaction rate
rate(pg_stat_database_xact_commit{datname=~".*_service"}[5m])

# Rollback rate (indicates errors)
rate(pg_stat_database_xact_rollback{datname=~".*_service"}[5m])
```

## RabbitMQ Metrics (job: rabbitmq, port: 15692)

| Metric | Type | Description |
|--------|------|-------------|
| rabbitmq_connections | Gauge | Total connections (expected: 3) |
| rabbitmq_channels | Gauge | Total channels |
| rabbitmq_queues | Gauge | Total queues |
| rabbitmq_queue_messages | Gauge | Total messages in queues |
| rabbitmq_queue_messages_ready | Gauge | Messages ready for delivery |
| rabbitmq_queue_messages_unacked | Gauge | Delivered but unacknowledged |

### Useful Queries

```promql
# Queue backlog (should be 0 normally)
rabbitmq_queue_messages_ready

# Unacked messages (consumers stuck)
rabbitmq_queue_messages_unacked

# Connection health (should be 3)
rabbitmq_connections
```

## Node Metrics (job: node, port: 9100)

| Instance | Role |
|----------|------|
| 172.31.59.165:9100 | APISIX gateway |
| 172.31.50.12:9100 | App (Go services) |
| 172.31.56.99:9100 | DB (PostgreSQL + RabbitMQ) |
| 172.31.61.15:9100 | Observability |

### Useful Queries

```promql
# CPU usage per host
100 - avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100

# Memory usage per host
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100

# Disk usage
(1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100

# Network throughput
rate(node_network_receive_bytes_total{device!="lo"}[5m])

# System load (saturated when > 2 on 2-vCPU instances)
node_load1
```

## Loki Log Queries

```logql
# APISIX 5xx errors
{job="apisix"} |~ "\" 5[0-9]{2} "

# App errors by service
{job="app", unit="product_service.service"} |~ "error|panic|fatal"

# All app logs
{job="app"}

# APISIX slow requests (>1s)
{job="apisix"} | pattern "<ip> - - [<ts>] <host> \"<method> <path> <proto>\" <status> <size> <latency>" | latency > 1
```
