# NGINX Ingress Controller 指标

**来源**: nginx-ingress-controller
**标签**: `ingress`, `namespace`, `service`, `host`, `path`, `method`, `status`(HTTP 状态码)

## 请求与延迟 (核心)

| 指标 | 类型 | 说明 |
|------|------|------|
| `nginx_ingress_controller_requests` | Counter | 请求总数 (关键指标) |
| `nginx_ingress_controller_success` | Counter | 推荐用的请求计数 |
| `nginx_ingress_controller_request_duration_seconds_bucket` | Histogram | 请求总耗时分布 (含 response/header/connect) |
| `nginx_ingress_controller_response_duration_seconds_bucket` | Histogram | 响应耗时分布 |
| `nginx_ingress_controller_header_duration_seconds_bucket` | Histogram | Header 耗时分布 |
| `nginx_ingress_controller_connect_duration_seconds_bucket` | Histogram | 连接耗时分布 |
| `nginx_ingress_controller_ingress_upstream_latency_seconds` | Histogram | 上游延迟 |
| `nginx_ingress_controller_request_size_bucket` | Histogram | 请求大小分布 |
| `nginx_ingress_controller_response_size_bucket` | Histogram | 响应大小分布 |
| `nginx_ingress_controller_bytes_sent_bucket` | Histogram | 发送字节数分布 |

## NGINX 进程状态

| 指标 | 类型 | 说明 |
|------|------|------|
| `nginx_ingress_controller_nginx_process_connections` | Gauge | 当前连接数 (active/reading/writing/waiting) |
| `nginx_ingress_controller_nginx_process_connections_total` | Counter | 连接总数 |
| `nginx_ingress_controller_nginx_process_requests_total` | Counter | 请求总数 |
| `nginx_ingress_controller_nginx_process_cpu_seconds_total` | Counter | 进程 CPU 时间 |
| `nginx_ingress_controller_nginx_process_num_procs` | Gauge | 进程数 |
| `nginx_ingress_controller_nginx_process_resident_memory_bytes` | Gauge | 物理内存使用 |
| `nginx_ingress_controller_nginx_process_virtual_memory_bytes` | Gauge | 虚拟内存使用 |
| `nginx_ingress_controller_nginx_process_read_bytes_total` | Counter | 进程读取字节数 |
| `nginx_ingress_controller_nginx_process_write_bytes_total` | Counter | 进程写入字节数 |
| `nginx_ingress_controller_nginx_process_oldest_start_time_seconds` | Gauge | 最老进程启动时间 |

## Controller 状态

| 指标 | 类型 | 说明 |
|------|------|------|
| `nginx_ingress_controller_build_info` | Gauge | 版本信息 |
| `nginx_ingress_controller_leader_election_status` | Gauge | Leader 选举状态 |
| `nginx_ingress_controller_orphan_ingress` | Gauge | 孤儿 Ingress 数 |

## 配置重载

| 指标 | 类型 | 说明 |
|------|------|------|
| `nginx_ingress_controller_config_hash` | Gauge | 配置 Hash |
| `nginx_ingress_controller_config_last_reload_successful` | Gauge | 最后一次重载是否成功 |
| `nginx_ingress_controller_config_last_reload_successful_timestamp_seconds` | Gauge | 最后一次成功重载的时间戳 |

## Admission Webhook

| 指标 | 类型 | 说明 |
|------|------|------|
| `nginx_ingress_controller_admission_config_size` | Gauge | Admission 配置大小 |
| `nginx_ingress_controller_admission_render_duration` | Gauge | Admission 渲染耗时 |
| `nginx_ingress_controller_admission_render_ingresses` | Gauge | Admission 渲染的 Ingress 数 |
| `nginx_ingress_controller_admission_roundtrip_duration` | Gauge | Admission 往返耗时 |
| `nginx_ingress_controller_admission_tested_duration` | Gauge | Admission 测试耗时 |
| `nginx_ingress_controller_admission_tested_ingresses` | Gauge | Admission 测试的 Ingress 数 |

## SSL/TLS

| 指标 | 类型 | 说明 |
|------|------|------|
| `nginx_ingress_controller_ssl_certificate_info` | Gauge | SSL 证书信息 |
| `nginx_ingress_controller_ssl_expire_time_seconds` | Gauge | SSL 证书过期时间 (关键！告警用) |