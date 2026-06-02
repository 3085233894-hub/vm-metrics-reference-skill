# AlertManager 指标

**来源**: AlertManager
**标签**: `instance`

## 告警状态 (核心)

| 指标 | 类型 | 说明 |
|------|------|------|
| `alertmanager_alerts` | Gauge | 当前告警数 (按 state=active|suppressed 分类) |
| `alertmanager_alerts_received_total` | Counter | 收到的告警总数 (按 status=firing|resolved 分类) |
| `alertmanager_alerts_invalid_total` | Counter | 无效告警总数 |
| `alertmanager_marked_alerts` | Gauge | 被标记的告警数 |
| `alertmanager_silences` | Gauge | 当前沉默规则数 (按 state=active|pending|expired 分类) |

## 通知 (Notification)

| 指标 | 类型 | 说明 |
|------|------|------|
| `alertmanager_notifications_total` | Counter | 通知总数 |
| `alertmanager_notifications_failed_total` | Counter | 通知失败总数 (关键指标) |
| `alertmanager_notifications_suppressed_total` | Counter | 被抑制的通知总数 |
| `alertmanager_notification_latency_seconds_bucket` | Histogram | 通知延迟分布 |
| `alertmanager_notification_requests_total` | Counter | 通知请求总数 |
| `alertmanager_notification_requests_failed_total` | Counter | 通知请求失败数 |

## 调度 (Dispatcher)

| 指标 | 类型 | 说明 |
|------|------|------|
| `alertmanager_dispatcher_aggregation_groups` | Gauge | 聚合组数量 |
| `alertmanager_dispatcher_alert_processing_duration_seconds` | Histogram | 告警处理耗时 |
| `alertmanager_inhibition_rules` | Gauge | 抑制规则数量 |
| `alertmanager_integrations` | Gauge | 集成的通知渠道数 |
| `alertmanager_receivers` | Gauge | 接收者数量 |
| `alertmanager_cluster_enabled` | Gauge | 集群模式是否启用 |

## 静默 (Silence)

| 指标 | 类型 | 说明 |
|------|------|------|
| `alertmanager_silences_queries_total` | Counter | Silences 查询总数 |
| `alertmanager_silences_query_duration_seconds_bucket` | Histogram | Silences 查询耗时 |
| `alertmanager_silences_query_errors_total` | Counter | Silences 查询错误 |
| `alertmanager_silences_gc_duration_seconds` | Histogram | Silences GC 耗时 |
| `alertmanager_silences_maintenance_total` | Counter | Silences 维护操作数 |
| `alertmanager_silences_maintenance_errors_total` | Counter | Silences 维护错误 |
| `alertmanager_silences_snapshot_size_bytes` | Gauge | Silences 快照大小 |
| `alertmanager_silences_snapshot_duration_seconds` | Histogram | Silences 快照耗时 |
| `alertmanager_silences_gossip_messages_propagated_total` | Counter | Silences Gossip 传播消息数 |

## 通知日志 (Nflog)

| 指标 | 类型 | 说明 |
|------|------|------|
| `alertmanager_nflog_gc_duration_seconds` | Histogram | Nflog GC 耗时 |
| `alertmanager_nflog_maintenance_total` | Counter | Nflog 维护操作数 |
| `alertmanager_nflog_maintenance_errors_total` | Counter | Nflog 维护错误 |
| `alertmanager_nflog_queries_total` | Counter | Nflog 查询总数 |
| `alertmanager_nflog_query_duration_seconds_bucket` | Histogram | Nflog 查询耗时 |
| `alertmanager_nflog_query_errors_total` | Counter | Nflog 查询错误 |
| `alertmanager_nflog_snapshot_size_bytes` | Gauge | Nflog 快照大小 |
| `alertmanager_nflog_snapshot_duration_seconds` | Histogram | Nflog 快照耗时 |
| `alertmanager_nflog_gossip_messages_propagated_total` | Counter | Nflog Gossip 传播消息数 |

## HTTP

| 指标 | 类型 | 说明 |
|------|------|------|
| `alertmanager_http_request_duration_seconds_bucket` | Histogram | HTTP 请求耗时 |
| `alertmanager_http_requests_in_flight` | Gauge | 当前 HTTP 请求 |
| `alertmanager_http_concurrency_limit_exceeded_total` | Counter | HTTP 并发超出限制 |
| `alertmanager_http_response_size_bytes_bucket` | Histogram | HTTP 响应大小 |

## 版本/配置

| 指标 | 类型 | 说明 |
|------|------|------|
| `alertmanager_build_info` | Gauge | 版本信息 |
| `alertmanager_config_hash` | Gauge | 配置 Hash |
| `alertmanager_config_last_reload_successful` | Gauge | 最后重载是否成功 |
| `alertmanager_config_last_reload_success_timestamp_seconds` | Gauge | 最后成功重载时间 |

## 黑盒探测指标

**来源**: blackbox_exporter

| 指标 | 类型 | 说明 |
|------|------|------|
| `probe_success` | Gauge | 探测是否成功 (1=成功, 0=失败) |
| `probe_duration_seconds` | Gauge | 探测总耗时 |
| `probe_http_status_code` | Gauge | HTTP 状态码 |
| `probe_http_version` | Gauge | HTTP 版本 |
| `probe_http_duration_seconds` | Gauge | HTTP 请求耗时 |
| `probe_http_content_length` | Gauge | HTTP 内容长度 |
| `probe_http_uncompressed_body_length` | Gauge | HTTP 未压缩体长度 |
| `probe_http_redirects` | Gauge | HTTP 重定向次数 |
| `probe_http_ssl` | Gauge | 是否使用 SSL |
| `probe_http_last_modified_timestamp_seconds` | Gauge | Last-Modified 时间 |
| `probe_failed_due_to_regex` | Gauge | 是否因正则匹配失败 |
| `probe_ip_protocol` | Gauge | IP 协议版本 (4/6) |
| `probe_ip_addr_hash` | Gauge | IP 地址 Hash |
| `probe_ssl_earliest_cert_expiry` | Gauge | SSL 证书最早过期时间 (关键！) |
| `probe_ssl_last_chain_expiry_timestamp_seconds` | Gauge | SSL 链最后过期时间 |
| `probe_ssl_last_chain_info` | Gauge | SSL 链信息 |
| `probe_tls_version_info` | Gauge | TLS 版本 |
| `probe_dns_lookup_time_seconds` | Gauge | DNS 查找耗时 |
| `blackbox_exporter_build_info` | Gauge | Blackbox Exporter 版本 |
| `blackbox_exporter_config_last_reload_successful` | Gauge | 配置重载是否成功 |
| `blackbox_exporter_config_last_reload_success_timestamp_seconds` | Gauge | 配置重载成功时间 |
| `blackbox_module_unknown_total` | Counter | 未知模块请求总数 |
| `prober_probe_total` | Counter | 探测总数 |
| `prober_probe_duration_seconds_bucket` | Histogram | 探测耗时分布 |