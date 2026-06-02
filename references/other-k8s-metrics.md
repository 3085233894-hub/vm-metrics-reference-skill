# 其他 K8s 组件指标

## WorkQueue

**标签**: `name`(队列名), `namespace`

| 指标 | 类型 | 说明 |
|------|------|------|
| `workqueue_adds_total` | Counter | 添加到队列的次数 |
| `workqueue_depth` | Gauge | 队列当前深度 |
| `workqueue_longest_running_processor_seconds` | Gauge | 最长运行的处理器时间 |
| `workqueue_queue_duration_seconds_bucket` | Histogram | 排队等待耗时 |
| `workqueue_retries_total` | Counter | 重试次数 |
| `workqueue_unfinished_work_seconds` | Gauge | 未完成工作剩余时间 |
| `workqueue_work_duration_seconds_bucket` | Histogram | 工作处理耗时 |

## REST Client

| 指标 | 类型 | 说明 |
|------|------|------|
| `rest_client_requests_total` | Counter | REST 客户端请求总数 |
| `rest_client_request_duration_seconds_bucket` | Histogram | 请求耗时分布 |
| `rest_client_request_retries_total` | Counter | 请求重试次数 |
| `rest_client_request_size_bytes_bucket` | Histogram | 请求大小分布 |
| `rest_client_response_size_bytes_bucket` | Histogram | 响应大小分布 |
| `rest_client_rate_limiter_duration_seconds_bucket` | Histogram | 速率限制等待耗时 |
| `rest_client_transport_cache_entries` | Gauge | 传输缓存条目数 |
| `rest_client_transport_create_calls_total` | Counter | 传输创建次数 |

## Leader Election

| 指标 | 类型 | 说明 |
|------|------|------|
| `leader_election_master_status` | Gauge | 是否为 Leader (1=Leader) |
| `leader_election_slowpath_total` | Counter | Leader 选举慢路径尝试数 |

## gRPC

| 指标 | 类型 | 说明 |
|------|------|------|
| `grpc_client_handled_total` | Counter | gRPC 客户端处理完成数 |
| `grpc_client_msg_received_total` | Counter | gRPC 客户端接收消息数 |
| `grpc_client_msg_sent_total` | Counter | gRPC 客户端发送消息数 |
| `grpc_client_started_total` | Counter | gRPC 客户端启动调用数 |
| `grpc_server_handled_total` | Counter | gRPC 服务端处理完成数 |
| `grpc_server_msg_received_total` | Counter | gRPC 服务端接收消息数 |
| `grpc_server_msg_sent_total` | Counter | gRPC 服务端发送消息数 |
| `grpc_server_started_total` | Counter | gRPC 服务端启动调用数 |

## HPA Controller

| 指标 | 类型 | 说明 |
|------|------|------|
| `horizontal_pod_autoscaler_controller_reconciliations_total` | Counter | HPA 调和总数 |
| `horizontal_pod_autoscaler_controller_reconciliation_duration_seconds_bucket` | Histogram | 调和耗时 |
| `horizontal_pod_autoscaler_controller_metric_computation_total` | Counter | HPA 指标计算次数 |
| `horizontal_pod_autoscaler_controller_metric_computation_duration_seconds_bucket` | Histogram | HPA 指标计算耗时 |

## ServiceAccount Controller

| 指标 | 类型 | 说明 |
|------|------|------|
| `serviceaccount_legacy_tokens_total` | Gauge | 遗留 Token 数 |
| `serviceaccount_stale_tokens_total` | Gauge | 过期 Token 数 |
| `serviceaccount_valid_tokens_total` | Gauge | 有效 Token 数 |
| `serviceaccount_legacy_auto_token_uses_total` | Counter | 遗留自动 Token 使用 |
| `serviceaccount_legacy_manual_token_uses_total` | Counter | 遗留手动 Token 使用 |
| `serviceaccount_invalid_legacy_auto_token_uses_total` | Counter | 无效遗留自动 Token 使用 |

## CronJob Controller

| 指标 | 类型 | 说明 |
|------|------|------|
| `cronjob_controller_job_creation_skew_duration_seconds_bucket` | Histogram | CronJob 创建时间偏差 |

## EndpointSlice Controller

| 指标 | 类型 | 说明 |
|------|------|------|
| `endpoint_slice_controller_changes` | Counter | EndpointSlice 变化数 |
| `endpoint_slice_controller_num_endpoint_slices` | Gauge | EndpointSlice 数量 |
| `endpoint_slice_controller_desired_endpoint_slices` | Gauge | 期望的 EndpointSlice 数 |
| `endpoint_slice_controller_syncs` | Counter | 同步次数 |
| `endpoint_slice_mirroring_controller_changes` | Counter | Mirroring 控制器变化 |
| `endpoint_slice_mirroring_controller_num_endpoint_slices` | Gauge | Mirroring EndpointSlice 数 |

## Taint Eviction Controller

| 指标 | 类型 | 说明 |
|------|------|------|
| `taint_eviction_controller_pod_deletions_total` | Counter | 由于 Taint 删除的 Pod 数 |
| `taint_eviction_controller_pod_deletion_duration_seconds_bucket` | Histogram | 删除耗时 |

## TTL After Finished Controller

| 指标 | 类型 | 说明 |
|------|------|------|
| `ttl_after_finished_controller_job_deletion_duration_seconds_bucket` | Histogram | Job 删除耗时 |

## GC (Garbage Collector)

| 指标 | 类型 | 说明 |
|------|------|------|
| `garbagecollector_controller_resources_sync_error_total` | Counter | GC 资源同步错误 |

## Pod Security

| 指标 | 类型 | 说明 |
|------|------|------|
| `pod_security_evaluations_total` | Counter | Pod 安全评估数 |
| `pod_security_exemptions_total` | Counter | Pod 安全豁免数 |

## 存储/Volume 操作

| 指标 | 类型 | 说明 |
|------|------|------|
| `storage_operation_duration_seconds_bucket` | Histogram | 存储操作耗时 |
| `ephemeral_volume_controller_create_total` | Counter | 临时卷创建数 |
| `ephemeral_volume_controller_create_failures_total` | Counter | 临时卷创建失败 |
| `reconstruct_volume_operations_total` | Counter | 重构卷操作 |
| `reconstruct_volume_operations_errors_total` | Counter | 重构卷操作错误 |
| `force_cleaned_failed_volume_operations_total` | Counter | 强制清理失败卷操作 |
| `force_cleaned_failed_volume_operation_errors_total` | Counter | 强制清理失败卷错误 |
| `retroactive_storageclass_total` | Counter | 回溯 StorageClass 处理数 |
| `retroactive_storageclass_errors_total` | Counter | 回溯 StorageClass 错误 |

## PV/PVC Collector

| 指标 | 类型 | 说明 |
|------|------|------|
| `pv_collector_total_pv_count` | Gauge | PV 总数 |
| `pv_collector_bound_pv_count` | Gauge | Bound PV 数 |
| `pv_collector_bound_pvc_count` | Gauge | Bound PVC 数 |

## Watch Cache

| 指标 | 类型 | 说明 |
|------|------|------|
| `watch_cache_capacity_capacity` | Gauge | Watch Cache 容量 |
| `watch_cache_capacity_increase_total` | Counter | Watch Cache 容量增长 |
| `watch_cache_capacity_decrease_total` | Counter | Watch Cache 容量缩减 |

## Admission / Validation

| 指标 | 类型 | 说明 |
|------|------|------|
| `pod_gc_collector_force_delete_pods_total` | Counter | 强制删除 Pod 数 |
| `pod_gc_collector_force_delete_pod_errors_total` | Counter | 强制删除 Pod 错误 |
| `apiextensions_openapi_v2_regeneration_count` | Counter | OpenAPI V2 重生成次数 |
| `apiextensions_openapi_v3_regeneration_count` | Counter | OpenAPI V3 重生成次数 |
| `field_validation_request_duration_seconds_bucket` | Histogram | 字段验证耗时 |
| `root_ca_cert_publisher_sync_total` | Counter | Root CA 证书同步次数 |
| `root_ca_cert_publisher_sync_duration_seconds_bucket` | Histogram | Root CA 证书同步耗时 |

## 其他

| 指标 | 类型 | 说明 |
|------|------|------|
| `aggregator_discovery_aggregation_count_total` | Counter | 聚合发现总数 |
| `aggregator_unavailable_apiservice` | Gauge | 不可用 APIService 数 |
| `aggregator_unavailable_apiservice_total` | Counter | APIService 不可用总数 |
| `kubernetes_build_info` | Gauge | K8s 版本信息 |
| `kubernetes_feature_enabled` | Gauge | 已启用的功能门 |
| `kube_state_metrics_build_info` | Gauge | kube-state-metrics 版本 |
| `kube_state_metrics_list_total` | Counter | kube-state-metrics List 操作 |
| `kube_state_metrics_watch_total` | Counter | kube-state-metrics Watch 操作 |
| `kube_state_metrics_shard_ordinal` | Gauge | 分片序号 |
| `kube_state_metrics_total_shards` | Gauge | 总分片数 |
| `kube_state_metrics_custom_resource_state_add_events_total` | Counter | 自定义资源添加事件 |
| `kube_state_metrics_custom_resource_state_delete_events_total` | Counter | 自定义资源删除事件 |
| `kube_state_metrics_custom_resource_state_cache` | Gauge | 自定义资源缓存条目 |
| `cadvisor_version_info` | Gauge | cAdvisor 版本 |
| `node_authorizer_graph_actions_duration_seconds_bucket` | Histogram | Node Authorizer Graph 操作耗时 |
| `node_exporter_build_info` | Gauge | node_exporter 版本 |