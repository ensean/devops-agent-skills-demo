---
name: shop-microservices-incident-investigation
description: Investigation procedures for the Shop Golang Microservices platform
  deployed on EC2 with APISIX gateway, Go services, PostgreSQL, and RabbitMQ.
  Use this skill when investigating HTTP 5xx errors, high latency, service
  unavailability, database connection issues, message queue backlog, or
  infrastructure resource exhaustion in the shop-golang-microservices environment.
---
# Shop Microservices Incident Investigation

Use this skill when investigating incidents related to the Shop Golang Microservices platform, including API errors, latency spikes, service outages, database issues, or infrastructure problems.

## Architecture Overview

```
Internet → CloudFront (E3IHUD2HRN3WOJ) → VPC Origin → APISIX (172.31.59.165:9080) → Go Services (172.31.50.12) → PostgreSQL + RabbitMQ (172.31.56.99)
```

| Component                  | Instance                    | IP            | Ports                                             |
| -------------------------- | --------------------------- | ------------- | ------------------------------------------------- |
| APISIX Gateway             | i-01c687bxxxx(c8g.large)    | 172.31.59.165 | 9080 (data), 9180 (admin), 9091 (prometheus)      |
| App (3 Go services)        | i-0cc6cfcc5xxxx (m8g.large) | 172.31.50.12  | 5000 (product), 5002 (identity), 5004 (inventory) |
| DB (PostgreSQL + RabbitMQ) | i-01557e2fdxxxx (m8g.large) | 172.31.56.99  | 5432 (PG), 5672 (AMQP), 15672 (RabbitMQ mgmt)     |
| Observability              | i-01c95234cxxxx (m8g.large) | 172.31.61.15  | 9090 (Prometheus), 3000 (Grafana), 3100 (Loki)    |
| Bastion                    | i-06d1299c3xxxx (t3.medium) | 18.181.xxx.xx | 22 (SSH)                                          |

All application instances are in **private subnet** `subnet-0225ba5d097f9xxxx` (ap-northeast-1a), accessible via SSM or SSH jump through bastion.

## Step 1: Determine Incident Scope

Classify the incident by checking CloudFront and APISIX:

1. **Check CloudFront health**: Query CloudFront error rate metrics or test the endpoint:

   ```
   curl -s -o /dev/null -w "%{http_code}" https://dd2uq1xxxxx.cloudfront.net/health
   ```
2. **Check APISIX status codes** via Prometheus:

   ```
   sum(rate(apisix_http_status{code=~"5.."}[5m])) / sum(rate(apisix_http_status[5m])) * 100
   ```
3. **Classify the issue**:

   - 5xx from APISIX with upstream errors → Go to Step 2 (App layer)
   - 5xx from APISIX without upstream → Go to Step 3 (Gateway layer)
   - High latency but 200s → Go to Step 4 (Database layer)
   - Connection timeouts → Go to Step 5 (Infrastructure layer)
   - Message processing delays → Go to Step 6 (RabbitMQ layer)

## Step 2: Investigate App Layer

The app runs 3 Go microservices as systemd services on 172.31.50.12.

1. **Check service status**:

   ```bash
   systemctl is-active identity_service product_service inventory_service
   ```
2. **Check service logs** via Loki:

   ```
   {job="app", unit="product_service.service"} |~ "error|panic|fatal"
   ```
3. **Check resource usage**:

   - CPU: `100 - avg(rate(node_cpu_seconds_total{instance="172.31.50.12:9100",mode="idle"}[5m])) * 100`
   - Memory: `(1 - node_memory_MemAvailable_bytes{instance="172.31.50.12:9100"} / node_memory_MemTotal_bytes{instance="172.31.50.12:9100"}) * 100`
   - TCP connections: `node_netstat_Tcp_CurrEstab{instance="172.31.50.12:9100"}`
4. **Check upstream latency** from APISIX:

   ```
   histogram_quantile(0.99, sum(rate(apisix_http_latency_bucket{type="upstream"}[5m])) by (le, route))
   ```
5. **Remediation**:

   - If service crashed: `sudo systemctl restart <service_name>`
   - If OOM: Check memory leak, increase instance size
   - If connection exhaustion: Check DB connection pool settings

## Step 3: Investigate Gateway Layer (APISIX)

APISIX runs as Docker container on 172.31.59.165 with host network.

1. **Check APISIX container status**:

   ```bash
   sudo docker ps --filter name=apisix
   sudo docker logs apisix --tail 50
   ```
2. **Check APISIX connections**:

   ```
   apisix_nginx_http_current_connections{state="active"}
   ```
3. **Check etcd connectivity** (APISIX config store):

   ```bash
   etcdctl endpoint health
   ```
4. **Check APISIX access logs** via Loki:

   ```
   {job="apisix"} |~ "50[0-9]"
   ```
5. **Remediation**:

   - If container crashed: `sudo docker restart apisix`
   - If etcd down: `sudo systemctl restart etcd`
   - If connection overload: Check `worker_connections` in APISIX config

## Step 4: Investigate Database Layer

PostgreSQL 15 runs on 172.31.56.99 with 3 databases: identity_service, product_service, inventory_service.

1. **Check PostgreSQL connections**:

   ```
   pg_stat_database_numbackends{datname=~"(product|identity|inventory)_service"}
   ```

   Compare against `pg_settings_max_connections` (default: 100).
2. **Check transaction rate and rollbacks**:

   ```
   rate(pg_stat_database_xact_rollback{datname=~".*_service"}[5m])
   ```
3. **Check cache hit ratio** (should be > 99%):

   ```
   pg_stat_database_blks_hit / (pg_stat_database_blks_hit + pg_stat_database_blks_read) * 100
   ```
4. **Check disk I/O saturation**:

   ```
   rate(node_disk_io_time_seconds_total{instance="172.31.56.99:9100"}[5m])
   ```
5. **Check for long-running transactions**:

   ```bash
   sudo -u postgres psql -c "SELECT pid, now() - xact_start AS duration, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY duration DESC LIMIT 10;"
   ```
6. **Remediation**:

   - Connection exhaustion: Kill idle connections, increase max_connections, add PgBouncer
   - Slow queries: Check `pg_stat_statements` for top queries by total_time
   - Disk full: Expand EBS volume or clean WAL files

## Step 5: Investigate Infrastructure Layer

All instances are Graviton (ARM64) in ap-northeast-1a private subnet.

1. **Check instance status**:

   ```bash
   aws ec2 describe-instance-status --instance-ids i-01c687ba3e496xxxx i-0cc6cfcc5cc63xxxx i-01557e2fd415bxxxx
   ```
2. **Check system load across all hosts**:

   ```
   node_load1 > 2  # 2 vCPU instances, load > 2 means saturated
   ```
3. **Check disk space**:

   ```
   (1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100 > 85
   ```
4. **Check network connectivity**:

   - Security group rules blocking traffic
   - NAT Gateway status (nat-059fefc1ada03xxxx)
   - VPC Endpoint health for SSM
5. **Check CloudFront → VPC Origin connectivity**:

   - VPC Origin status: `aws cloudfront get-vpc-origin --id vo_5pHMMo16JLYEmE0kYmK7xQ`
   - CloudFront VPC Origin ENI SG: sg-0a5e1e1edaebcxxxx must allow outbound to nginx-sg
6. **Remediation**:

   - Instance impaired: Stop/start instance
   - Disk full: Expand EBS, clean logs
   - Network issue: Check security groups, route tables, NAT gateway

## Step 6: Investigate RabbitMQ Layer

RabbitMQ runs as Docker container on 172.31.56.99.

1. **Check RabbitMQ status**:

   ```bash
   sudo docker ps --filter name=rabbitmq
   sudo docker exec rabbitmq rabbitmqctl status
   ```
2. **Check queue depth** (messages piling up = consumers not keeping up):

   ```
   rabbitmq_queue_messages_ready > 0
   rabbitmq_queue_messages_unacked > 0
   ```
3. **Check connection count**:

   ```
   rabbitmq_connections
   ```

   Expected: 3 (one per microservice).
4. **Remediation**:

   - If container crashed: `sudo docker restart rabbitmq`
   - If queue backlog: Restart consumer services
   - If connections dropped: Restart app services to reconnect

## Step 7: Summarize Findings

Provide a summary with:

1. **Impact**: Which services/endpoints are affected
2. **Timeline**: When the issue started (correlate with deployment or traffic spike)
3. **Root cause**: Identified bottleneck or failure point
4. **Severity**: Critical / High / Medium / Low
5. **Remediation**: Actions taken or recommended
6. **Prevention**: Long-term fixes (scaling, alerting, architecture changes)

## Key Thresholds

| Metric                 | Warning       | Critical |
| ---------------------- | ------------- | -------- |
| CPU (any host)         | > 70%         | > 90%    |
| Memory (any host)      | > 80%         | > 95%    |
| Disk usage             | > 70%         | > 85%    |
| APISIX P95 latency     | > 500ms       | > 2000ms |
| APISIX 5xx rate        | > 1%          | > 5%     |
| PG connections         | > 70 (of 100) | > 90     |
| PG cache hit ratio     | < 99%         | < 95%    |
| RabbitMQ queue depth   | > 100         | > 1000   |
| System load (per host) | > 1.5         | > 2.0    |

## Access Methods

- **Grafana**: https://d34n1xxxxx.cloudfront.net
