# Kubelet 指标

**来源**: kubelet (每个节点的 kubelet 内置 Prometheus metrics)
**标签**: `node`, `instance`

## Pod 生命周期

| 指标 | 类型 | 说明 |
|------|------|------|
| `kubelet_active_pods` | Gauge | 活跃 Pod 数 |
| `kubelet_desired_pods` | Gauge | 期望 Pod 数 |
| `kubelet_mirror_pods` | Gauge | 镜像 Pod 数 |
| `kubelet_running_pods` | Gauge | 运行中 Pod 数 |
| `kubelet_running_containers` | Gauge | 运行中容器数 |
| `kubelet_working_pods` | Gauge | 工作 Pod 数 |
| `kubelet_started_pods_total` | Counter | 已启动 Pod 总数 |
| `kubelet_started_pods_errors_total` | Counter | 启动 Pod 错误数 |
| `kubelet_started_containers_total` | Counter | 已启动容器总数 |
| `kubelet_started_containers_errors_total` | Counter | 启动容器错误数 |
| `kubelet_restarted_pods_total` | Counter | 重启的 Pod 总数 |
| `kubelet_pod_worker_duration_seconds_bucket` | Histogram | Pod Worker 处理耗时 |
| `kubelet_pod_worker_start_duration_seconds_bucket` | Histogram | Pod Worker 启动耗时 |
| `kubelet_pod_start_duration_seconds_bucket` | Histogram | Pod 启动耗时 |
| `kubelet_pod_start_sli_duration_seconds_bucket` | Histogram | Pod 启动 SLI 耗时 |
| `kubelet_pod_start_total_duration_seconds_bucket` | Histogram | Pod 启动总耗时 |
| `kubelet_first_network_pod_start_sli_duration_seconds` | Gauge | 第一个网络 Pod 启动 SLI 耗时 |

## PLEG (Pod Lifecycle Event Generator)

| 指标 | 类型 | 说明 |
|------|------|------|
| `kubelet_pleg_relist_duration_seconds_bucket` | Histogram | PLEG Relist 耗时 (关键指标) |
| `kubelet_pleg_relist_interval_seconds_bucket` | Histogram | PLEG Relist 间隔 |
| `kubelet_pleg_last_seen_seconds` | Gauge | PLEG 最后一次看到的时间 |
| `kubelet_pleg_discard_events` | Counter | PLEG 丢弃的事件数 |
| `kubelet_evented_pleg_connection_error_count` | Counter | Evented PLEG 连接错误 |
| `kubelet_evented_pleg_connection_success_count` | Counter | Evented PLEG 连接成功 |
| `kubelet_evented_pleg_connection_latency_seconds_bucket` | Histogram | Evented PLEG 连接延迟 |

## 容器/Pod 运行时操作

| 指标 | 类型 | 说明 |
|------|------|------|
| `kubelet_runtime_operations_total` | Counter | 运行时操作总数 |
| `kubelet_runtime_operations_duration_seconds_bucket` | Histogram | 运行时操作耗时 |
| `kubelet_runtime_operations_errors_total` | Counter | 运行时操作错误 |
| `kubelet_run_podsandbox_duration_seconds_bucket` | Histogram | Pod Sandbox 创建耗时 |
| `kubelet_run_podsandbox_errors_total` | Counter | Pod Sandbox 创建错误 |
| `kubelet_containers_per_pod_count_bucket` | Histogram | 每个 Pod 容器数量分布 |

## 镜像

| 指标 | 类型 | 说明 |
|------|------|------|
| `kubelet_image_pull_duration_seconds_bucket` | Histogram | 镜像拉取耗时 |
| `kubelet_image_garbage_collected_total` | Counter | 镜像 GC 清理总数 |
| `kubelet_container_log_filesystem_used_bytes` | Gauge | 容器日志文件系统使用量 |

## 驱逐 (Eviction)

| 指标 | 类型 | 说明 |
|------|------|------|
| `kubelet_evictions` | Counter | 驱逐事件总数 (按 eviction_signal 分类) |
| `kubelet_eviction_stats_age_seconds_bucket` | Histogram | 驱逐统计年龄 |

## Volume 管理

| 指标 | 类型 | 说明 |
|------|------|------|
| `kubelet_volume_metric_collection_duration_seconds_bucket` | Histogram | Volume 指标收集耗时 |
| `kubelet_orphan_pod_cleaned_volumes` | Counter | 孤儿 Pod Volume 清理数 |
| `kubelet_orphan_pod_cleaned_volumes_errors` | Counter | 孤儿 Pod Volume 清理错误 |
| `volume_manager_total_volumes` | Gauge | Volume Manager 管理的数据卷总数 |
| `volume_operation_total_seconds_bucket` | Histogram | Volume 操作总耗时 |

## 拓扑/CPU/内存管理

| 指标 | 类型 | 说明 |
|------|------|------|
| `kubelet_topology_manager_admission_duration_ms_bucket` | Histogram | Topology Manager Admission 耗时 |
| `kubelet_topology_manager_admission_errors_total` | Counter | Topology Manager Admission 错误 |
| `kubelet_topology_manager_admission_requests_total` | Counter | Topology Manager Admission 请求 |
| `kubelet_cpu_manager_pinning_requests_total` | Counter | CPU Manager Pinning 请求 |
| `kubelet_cpu_manager_pinning_errors_total` | Counter | CPU Manager Pinning 错误 |
| `kubelet_cpu_manager_shared_pool_size_millicores` | Gauge | CPU Manager 共享池大小 |
| `kubelet_cpu_manager_exclusive_cpu_allocation_count` | Gauge | CPU Manager 独占分配数 |
| `kubelet_memory_manager_pinning_requests_total` | Counter | Memory Manager Pinning 请求 |
| `kubelet_memory_manager_pinning_errors_total` | Counter | Memory Manager Pinning 错误 |

## 设备插件

| 指标 | 类型 | 说明 |
|------|------|------|
| `kubelet_device_plugin_alloc_duration_seconds_bucket` | Histogram | 设备插件分配耗时 |
| `kubelet_device_plugin_registration_total` | Counter | 设备插件注册总数 |

## 优雅关闭

| 指标 | 类型 | 说明 |
|------|------|------|
| `kubelet_graceful_shutdown_start_time_seconds` | Gauge | 优雅关闭开始时间 |
| `kubelet_graceful_shutdown_end_time_seconds` | Gauge | 优雅关闭结束时间 |

## 启动/节点

| 指标 | 类型 | 说明 |
|------|------|------|
| `kubelet_node_startup_duration_seconds` | Gauge | 节点启动总耗时 |
| `kubelet_node_startup_pre_kubelet_duration_seconds` | Gauge | kubelet 启动前耗时 |
| `kubelet_node_startup_pre_registration_duration_seconds` | Gauge | 注册前耗时 |
| `kubelet_node_startup_registration_duration_seconds` | Gauge | 注册耗时 |
| `kubelet_node_startup_post_registration_duration_seconds` | Gauge | 注册后耗时 |
| `kubelet_node_name` | Gauge | Node 名称信息 |

## 证书

| 指标 | 类型 | 说明 |
|------|------|------|
| `kubelet_certificate_manager_client_ttl_seconds` | Gauge | 客户端证书 TTL |
| `kubelet_certificate_manager_client_expiration_renew_errors` | Counter | 证书续签错误 |

## HTTP 请求

| 指标 | 类型 | 说明 |
|------|------|------|
| `kubelet_http_requests_total` | Counter | HTTP 请求总数 |
| `kubelet_http_requests_duration_seconds_bucket` | Histogram | HTTP 请求耗时 |
| `kubelet_http_inflight_requests` | Gauge | 当前 HTTP 请求数 |

## CGroup

| 指标 | 类型 | 说明 |
|------|------|------|
| `kubelet_cgroup_manager_duration_seconds_bucket` | Histogram | CGroup Manager 操作耗时 |
| `kubelet_cgroup_version` | Gauge | CGroup 版本 |