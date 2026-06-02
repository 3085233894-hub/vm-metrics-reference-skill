# K8s Scheduler 指标

**来源**: kube-scheduler
**标签**: `instance`, `profile`(调度配置), `plugin`(调度插件)

## 调度行为

| 指标 | 类型 | 说明 |
|------|------|------|
| `scheduler_pending_pods` | Gauge | 待调度的 Pod 数量 |
| `scheduler_unschedulable_pods` | Gauge | 不可调度的 Pod 数 |
| `scheduler_schedule_attempts_total` | Counter | 调度尝试总数 |
| `scheduler_pod_scheduling_attempts_bucket` | Histogram | Pod 调度尝试次数分布 |
| `scheduler_pod_scheduling_sli_duration_seconds_bucket` | Histogram | Pod 调度 SLI 耗时 |

## 调度算法

| 指标 | 类型 | 说明 |
|------|------|------|
| `scheduler_scheduling_algorithm_duration_seconds_bucket` | Histogram | 调度算法耗时 |
| `scheduler_scheduling_attempt_duration_seconds_bucket` | Histogram | 调度尝试耗时 |
| `scheduler_plugin_execution_duration_seconds_bucket` | Histogram | 插件执行耗时 |
| `scheduler_plugin_evaluation_total` | Counter | 插件评估总数 |
| `scheduler_framework_extension_point_duration_seconds_bucket` | Histogram | 调度框架扩展点耗时 |
| `cluster_quantile:scheduler_scheduling_algorithm_duration_seconds:histogram_quantile` | Gauge | 调度算法耗时分位数 |

## 优先级抢占 (Preemption)

| 指标 | 类型 | 说明 |
|------|------|------|
| `scheduler_preemption_attempts_total` | Counter | 抢占尝试总次数 |
| `scheduler_preemption_victims_bucket` | Histogram | 抢占受害 Pod 数分布 |

## 队列

| 指标 | 类型 | 说明 |
|------|------|------|
| `scheduler_queue_incoming_pods_total` | Counter | 队列收到 Pod 总数 |
| `scheduler_queueing_hint_execution_duration_seconds_bucket` | Histogram | 队列入队提示执行耗时 |

## 缓存/状态

| 指标 | 类型 | 说明 |
|------|------|------|
| `scheduler_cache_size` | Gauge | 调度缓存大小 |
| `scheduler_scheduler_cache_size` | Gauge | 调度器缓存大小 |
| `scheduler_goroutines` | Gauge | 调度器 goroutine 数 |
| `scheduler_inflight_events` | Gauge | 进行中的事件数 |
| `scheduler_event_handling_duration_seconds_bucket` | Histogram | 事件处理耗时 |

## CoreDNS 指标

**来源**: CoreDNS
**标签**: `server`(dns server block), `zone`, `proto`(UDP/TCP), `rcode`(NOERROR/NXDOMAIN/SERVFAIL), `to`(forward target)

### DNS 请求

| 指标 | 类型 | 说明 |
|------|------|------|
| `coredns_dns_requests_total` | Counter | DNS 请求总数 |
| `coredns_dns_responses_total` | Counter | DNS 响应总数 |
| `coredns_dns_request_duration_seconds_bucket` | Histogram | DNS 请求耗时 |
| `coredns_dns_request_size_bytes_bucket` | Histogram | DNS 请求大小 |
| `coredns_dns_response_size_bytes_bucket` | Histogram | DNS 响应大小 |
| `coredns_panics_total` | Counter | CoreDNS 异常退出次数 |
| `coredns_plugin_enabled` | Gauge | 已启用的插件 |

### 缓存

| 指标 | 类型 | 说明 |
|------|------|------|
| `coredns_cache_entries` | Gauge | 缓存条目数 |
| `coredns_cache_hits_total` | Counter | 缓存命中数 |
| `coredns_cache_requests_total` | Counter | 缓存请求数 |

### 转发 (Forward)

| 指标 | 类型 | 说明 |
|------|------|------|
| `coredns_forward_requests_total` | Counter | 转发请求总数 |
| `coredns_forward_responses_total` | Counter | 转发响应总数 |
| `coredns_forward_request_duration_seconds_bucket` | Histogram | 转发请求耗时 |
| `coredns_forward_healthcheck_failures_total` | Counter | 转发健康检查失败 |
| `coredns_forward_healthcheck_broken_total` | Counter | 转发健康检查断开 |
| `coredns_forward_max_concurrent_rejects_total` | Counter | 转发并发超限拒绝 |
| `coredns_forward_conn_cache_hits_total` | Counter | 转发连接缓存命中 |
| `coredns_forward_conn_cache_misses_total` | Counter | 转发连接缓存未命中 |

### 健康检查

| 指标 | 类型 | 说明 |
|------|------|------|
| `coredns_health_request_duration_seconds_bucket` | Histogram | 健康检查请求耗时 |
| `coredns_health_request_failures_total` | Counter | 健康检查请求失败 |

### K8s 集成

| 指标 | 类型 | 说明 |
|------|------|------|
| `coredns_kubernetes_dns_programming_duration_seconds_bucket` | Histogram | K8s DNS 编程耗时 |

### 其他

| 指标 | 类型 | 说明 |
|------|------|------|
| `coredns_build_info` | Gauge | CoreDNS 版本信息 |
| `coredns_reload_failed_total` | Counter | 配置重载失败次数 |
| `coredns_hosts_reload_timestamp_seconds` | Gauge | hosts 文件重载时间戳 |
| `coredns_local_localhost_requests_total` | Counter | localhost 本地请求总数 |