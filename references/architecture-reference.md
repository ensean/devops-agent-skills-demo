# Architecture Reference

## Network Topology

```
Region: ap-northeast-1 (Tokyo)
VPC: vpc-0506659974b0axxxx (172.31.0.0/16)

Public Subnets (IGW route):
  - subnet-0103e7a896768xxxx (172.31.32.0/20, AZ-a) ← bastion, NAT GW

Private Subnets (NAT route via rtb-014becdcac45exxxx):
  - subnet-0225ba5d097f9xxxx (172.31.48.0/20, AZ-a) ← all app instances
  - subnet-01df8e4406a9dxxxx (172.31.64.0/20, AZ-c)
  - subnet-0bb187a5d1c64xxxx (172.31.80.0/20, AZ-d)
```

## Security Groups

| SG Name | SG ID | Purpose |
|---------|-------|---------|
| bastion | sg-009d5f396cf1dxxxx | SSH from allowed IPs |
| nginx-sg | sg-037c55b4a11e6xxxx | APISIX: 80, 9080 from VPC; 9091, 9113 from observability; CloudFront VPC Origin |
| app-sg | sg-0bdb5337d759fxxxx | Service ports 5000/5002/5004 from nginx-sg; 9100 from observability |
| db-sg | sg-05765554d9b40xxxx | PG:5432, RMQ:5672/15672/15692 from app-sg/observability |
| observability-sg | sg-05f424af40a05xxxx | Grafana:3000, Prometheus:9090, Loki:3100 from VPC |
| ssm-endpoints-sg | sg-097059b5463ddxxxx | HTTPS:443 from VPC (SSM VPC Endpoints) |
| CloudFront VPC Origin | sg-0a5e1e1edaebcxxxx | Managed by CloudFront |

## Traffic Flow

```
Internet User
    │
    ▼
CloudFront (dd2uq1xxxxx.cloudfront.net)
    │ VPC Origin (vo_5pHMMo16JLYEmE0kYmK7xQ)
    ▼
APISIX (172.31.59.165:9080)
    │ Routes:
    │   /api/v1/products*  → 172.31.50.12:5000
    │   /api/v1/users*     → 172.31.50.12:5002
    │   /api/v1/inventory* → 172.31.50.12:5004
    │   /health            → local 200 OK
    ▼
Go Microservices (172.31.50.12)
    │ PostgreSQL connections + RabbitMQ pub/sub
    ▼
PostgreSQL + RabbitMQ (172.31.56.99)
```

## Service Configuration

### APISIX
- Docker container with host network
- Config: /home/ec2-user/apisix/config.yaml
- Admin API: http://172.31.59.165:9180 (key: ****REDACTED****)
- etcd: native binary on localhost:2379

### Go Microservices
- Systemd services: identity_service, product_service, inventory_service
- Binaries: /home/ec2-user/bin/
- Config: /home/ec2-user/shop-golang-microservices/internal/services/<svc>/config/config.development.json
- Environment: APP_ENV=development

### PostgreSQL
- Version: 15
- Databases: identity_service, product_service, inventory_service
- Credentials: ****REDACTED****
- max_connections: 100
- Extensions: pg_stat_statements

### RabbitMQ
- Docker container: rabbitmq:management
- Ports: 5672 (AMQP), 15672 (management UI), 15692 (prometheus)
- Credentials: ****REDACTED****
- Exchanges: identity (topic), product (topic), inventory (topic)

## Observability Stack

| Component | Port | Purpose |
|-----------|------|---------|
| Prometheus | 9090 | Metrics collection (5s scrape interval) |
| Grafana | 3000 | Dashboards (****REDACTED****) |
| Loki | 3100 | Log aggregation |
| Promtail | 9080/9081 | Log shipping agent (on each instance) |
| node_exporter | 9100 | System metrics (on each instance) |
| postgres_exporter | 9187 | PostgreSQL metrics |
| APISIX prometheus | 9091 | Gateway metrics |
| RabbitMQ prometheus | 15692 | Message queue metrics |

## Known Capacity Limits

Based on load testing (1500 VU spike test):

| Resource | Stable Limit | Burst Limit |
|----------|-------------|-------------|
| APISIX RPS | ~500 req/s | ~800 req/s |
| PG connections | 70 (of 100 max) | 100 (then errors) |
| App P95 latency | < 200ms @ 300 RPS | degrades > 500 RPS |
| Total throughput | ~300 RPS sustained | ~500 RPS with degradation |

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
- **Bastion SSH**: 18.181.xxx.xx (via SSM or direct SSH)
