# Kubernetes 资源状态指标

**来源**: kube-state-metrics (kube-prometheus-stack)
**标签**: 根据资源类型不同，常见标签有 `namespace`, `node`, `pod`, `container`, `deployment`, `daemonset`, `statefulset`, `job`, `persistentvolumeclaim`, `persistentvolume`, `service`, `ingress`, `secret`, `configmap`, `storageclass`, `horizontalpodautoscaler`

## Node (节点)

| 指标 | 类型 | 说明 |
|------|------|------|
| `kube_node_info` | Gauge | 节点信息 (kernel_version, os_image, container_runtime_version, kubelet_version, kubeproxy_version) |
| `kube_node_created` | Gauge | 节点创建时间戳 |
| `kube_node_labels` | Gauge | 节点标签 |
| `kube_node_annotations` | Gauge | 节点注解 |
| `kube_node_role` | Gauge | 节点角色 (master/control-plane/worker) |
| `kube_node_spec_unschedulable` | Gauge | 是否不可调度 (1=不可调度) |
| `kube_node_spec_taint` | Gauge | 节点污点信息 |
| `kube_node_status_condition` | Gauge | 节点状态条件 (Ready/DiskPressure/MemoryPressure/PIDPressure/NetworkUnavailable) |
| `kube_node_status_allocatable` | Gauge | 节点可分配资源 (cpu/memory/ephemeral_storage/hugepages 等) |
| `kube_node_status_capacity` | Gauge | 节点总容量 (cpu/memory/ephemeral_storage/hugepages 等) |
| `kube_node_status_addresses` | Gauge | 节点 IP 地址 |

## Pod

| 指标 | 类型 | 说明 |
|------|------|------|
| `kube_pod_info` | Gauge | Pod 基础信息 (含 node, ip, uid, host_network, created_by_kind/name) |
| `kube_pod_ips` | Gauge | Pod IP 列表 |
| `kube_pod_created` | Gauge | Pod 创建时间戳 |
| `kube_pod_start_time` | Gauge | Pod 启动时间 |
| `kube_pod_completion_time` | Gauge | Pod 完成时间 |
| `kube_pod_deletion_timestamp` | Gauge | Pod 删除时间戳 |
| `kube_pod_status_phase` | Gauge | Pod 状态阶段 (Running/Pending/Succeeded/Failed/Unknown) |
| `kube_pod_status_ready` | Gauge | Pod Ready 状态 (1=Ready) |
| `kube_pod_status_reason` | Gauge | Pod 原因 (Evicted/NodeAffinity 等) |
| `kube_pod_status_scheduled` | Gauge | Pod 已调度状态 |
| `kube_pod_status_unschedulable` | Gauge | Pod 不可调度状态 |
| `kube_pod_status_qos_class` | Gauge | Pod QoS 等级 (Guaranteed/Burstable/BestEffort) |
| `kube_pod_status_ready_time` | Gauge | Pod Ready 时间戳 |
| `kube_pod_status_scheduled_time` | Gauge | Pod 调度时间戳 |
| `kube_pod_status_initialized_time` | Gauge | Pod 初始化完成时间戳 |
| `kube_pod_status_container_ready_time` | Gauge | 容器 Ready 时间 |
| `kube_pod_labels` | Gauge | Pod 标签 |
| `kube_pod_owner` | Gauge | Pod 所属 (ReplicaSet/Job/DaemonSet/StatefulSet) |
| `kube_pod_restart_policy` | Gauge | Pod 重启策略 |
| `kube_pod_service_account` | Gauge | Pod ServiceAccount |
| `kube_pod_scheduler` | Gauge | 调度器名称 |
| `kube_pod_tolerations` | Gauge | Pod 容忍信息 |
| `kube_pod_ephemeral_storage_used_bytes` | Gauge | Pod 临时存储使用量 |

### Pod 容器状态

| 指标 | 类型 | 说明 |
|------|------|------|
| `kube_pod_container_info` | Gauge | 容器信息 (image, image_id, container_id) |
| `kube_pod_container_resource_limits` | Gauge | 容器资源限制 |
| `kube_pod_container_resource_requests` | Gauge | 容器资源请求 |
| `kube_pod_container_status_running` | Gauge | 容器运行状态 |
| `kube_pod_container_status_ready` | Gauge | 容器 Ready 状态 |
| `kube_pod_container_status_restarts_total` | Counter | 容器重启总次数 |
| `kube_pod_container_status_waiting` | Gauge | 容器等待状态 |
| `kube_pod_container_status_waiting_reason` | Gauge | 容器等待原因 (ImagePullBackOff/CrashLoopBackOff 等) |
| `kube_pod_container_status_terminated` | Gauge | 容器终止状态 |
| `kube_pod_container_status_terminated_reason` | Gauge | 容器终止原因 |
| `kube_pod_container_status_last_terminated_exitcode` | Gauge | 容器上次退出码 |
| `kube_pod_container_status_last_terminated_reason` | Gauge | 容器上次终止原因 |
| `kube_pod_container_status_last_terminated_timestamp` | Gauge | 容器上次终止时间戳 |
| `kube_pod_container_state_started` | Gauge | 容器状态启动时间 |

### Init 容器

| 指标 | 类型 | 说明 |
|------|------|------|
| `kube_pod_init_container_info` | Gauge | Init 容器信息 |
| `kube_pod_init_container_resource_limits` | Gauge | Init 容器资源限制 |
| `kube_pod_init_container_resource_requests` | Gauge | Init 容器资源请求 |
| `kube_pod_init_container_status_running` | Gauge | Init 容器运行状态 |
| `kube_pod_init_container_status_ready` | Gauge | Init 容器 Ready 状态 |
| `kube_pod_init_container_status_restarts_total` | Counter | Init 容器重启次数 |
| `kube_pod_init_container_status_waiting` | Gauge | Init 容器等待 |
| `kube_pod_init_container_status_terminated` | Gauge | Init 容器终止 |
| `kube_pod_init_container_status_terminated_reason` | Gauge | Init 容器终止原因 |

## Deployment

| 指标 | 类型 | 说明 |
|------|------|------|
| `kube_deployment_created` | Gauge | 创建时间戳 |
| `kube_deployment_metadata_generation` | Gauge | 期望生成的版本号 (变更时递增) |
| `kube_deployment_spec_replicas` | Gauge | 期望副本数 |
| `kube_deployment_spec_paused` | Gauge | 是否暂停 |
| `kube_deployment_spec_strategy_rollingupdate_max_surge` | Gauge | 滚动更新最大超出数 |
| `kube_deployment_spec_strategy_rollingupdate_max_unavailable` | Gauge | 滚动更新最大不可用数 |
| `kube_deployment_status_observed_generation` | Gauge | 已观测到的版本号 |
| `kube_deployment_status_condition` | Gauge | 状态条件 (Available/Progressing/ReplicaFailure) |
| `kube_deployment_status_replicas` | Gauge | 当前副本数 |
| `kube_deployment_status_replicas_available` | Gauge | 可用副本数 |
| `kube_deployment_status_replicas_ready` | Gauge | Ready 副本数 |
| `kube_deployment_status_replicas_updated` | Gauge | 已更新副本数 |
| `kube_deployment_status_replicas_unavailable` | Gauge | 不可用副本数 |

## DaemonSet

| 指标 | 类型 | 说明 |
|------|------|------|
| `kube_daemonset_created` | Gauge | 创建时间戳 |
| `kube_daemonset_metadata_generation` | Gauge | 期望生成的版本号 |
| `kube_daemonset_status_observed_generation` | Gauge | 已观测版本号 |
| `kube_daemonset_status_desired_number_scheduled` | Gauge | 期望调度数 |
| `kube_daemonset_status_current_number_scheduled` | Gauge | 当前调度数 |
| `kube_daemonset_status_updated_number_scheduled` | Gauge | 已更新调度数 |
| `kube_daemonset_status_number_available` | Gauge | 可用数 |
| `kube_daemonset_status_number_ready` | Gauge | Ready 数 |
| `kube_daemonset_status_number_unavailable` | Gauge | 不可用数 |
| `kube_daemonset_status_number_misscheduled` | Gauge | 错配调度数 |

## StatefulSet

| 指标 | 类型 | 说明 |
|------|------|------|
| `kube_statefulset_created` | Gauge | 创建时间戳 |
| `kube_statefulset_metadata_generation` | Gauge | 期望生成的版本号 |
| `kube_statefulset_status_observed_generation` | Gauge | 已观测版本号 |
| `kube_statefulset_replicas` | Gauge | 期望副本数 |
| `kube_statefulset_status_replicas` | Gauge | 当前副本数 |
| `kube_statefulset_status_replicas_ready` | Gauge | Ready 副本数 |
| `kube_statefulset_status_replicas_available` | Gauge | 可用副本数 |
| `kube_statefulset_status_replicas_current` | Gauge | 当前版本副本数 |
| `kube_statefulset_status_replicas_updated` | Gauge | 已更新副本数 |
| `kube_statefulset_status_current_revision` | Gauge | 当前版本号 |
| `kube_statefulset_status_update_revision` | Gauge | 更新版本号 |
| `kube_statefulset_persistentvolumeclaim_retention_policy` | Gauge | PVC 保留策略 |

## Job

| 指标 | 类型 | 说明 |
|------|------|------|
| `kube_job_complete` | Gauge | Job 是否完成 |
| `kube_job_created` | Gauge | 创建时间戳 |
| `kube_job_info` | Gauge | Job 信息 |
| `kube_job_owner` | Gauge | Job 所属 (CronJob) |
| `kube_job_spec_completions` | Gauge | 期望完成次数 |
| `kube_job_spec_parallelism` | Gauge | 并行度 |
| `kube_job_status_active` | Gauge | 活跃数 |
| `kube_job_status_failed` | Gauge | 失败数 |
| `kube_job_status_succeeded` | Gauge | 成功数 |
| `kube_job_status_start_time` | Gauge | 开始时间 |
| `kube_job_status_completion_time` | Gauge | 完成时间 |

## ReplicaSet

| 指标 | 类型 | 说明 |
|------|------|------|
| `kube_replicaset_created` | Gauge | 创建时间戳 |
| `kube_replicaset_metadata_generation` | Gauge | 期望生成的版本号 |
| `kube_replicaset_owner` | Gauge | 所属 (Deployment) |
| `kube_replicaset_spec_replicas` | Gauge | 期望副本数 |
| `kube_replicaset_status_replicas` | Gauge | 当前副本数 |
| `kube_replicaset_status_ready_replicas` | Gauge | Ready 副本数 |
| `kube_replicaset_status_fully_labeled_replicas` | Gauge | 完整匹配标签的副本数 |
| `kube_replicaset_status_observed_generation` | Gauge | 已观测版本号 |

## PVC / PV / StorageClass

| 指标 | 类型 | 说明 |
|------|------|------|
| `kube_persistentvolumeclaim_info` | Gauge | PVC 信息 |
| `kube_persistentvolumeclaim_created` | Gauge | PVC 创建时间 |
| `kube_persistentvolumeclaim_labels` | Gauge | PVC 标签 |
| `kube_persistentvolumeclaim_access_mode` | Gauge | 访问模式 (RWO/ROX/RWX) |
| `kube_persistentvolumeclaim_resource_requests_storage_bytes` | Gauge | 请求的存储大小 |
| `kube_persistentvolumeclaim_status_phase` | Gauge | PVC 状态 (Bound/Pending/Lost) |
| `kube_persistentvolume_info` | Gauge | PV 信息 |
| `kube_persistentvolume_created` | Gauge | PV 创建时间 |
| `kube_persistentvolume_deletion_timestamp` | Gauge | PV 删除时间戳 |
| `kube_persistentvolume_status_phase` | Gauge | PV 状态 (Bound/Available/Released/Failed) |
| `kube_persistentvolume_capacity_bytes` | Gauge | PV 容量 |
| `kube_persistentvolume_claim_ref` | Gauge | PV 绑定到的 PVC |
| `kube_persistentvolume_volume_mode` | Gauge | 卷模式 (Filesystem/Block) |
| `kube_storageclass_created` | Gauge | StorageClass 创建时间 |
| `kube_storageclass_info` | Gauge | StorageClass 信息 (provisioner, reclaim_policy, volume_binding_mode) |
| `kube_storageclass_labels` | Gauge | StorageClass 标签 |

## Service / Endpoint / Ingress

| 指标 | 类型 | 说明 |
|------|------|------|
| `kube_service_info` | Gauge | Service 信息 (cluster_ip, type, port 等) |
| `kube_service_created` | Gauge | Service 创建时间 |
| `kube_service_spec_type` | Gauge | Service 类型 (ClusterIP/NodePort/LoadBalancer/ExternalName) |
| `kube_endpoint_info` | Gauge | Endpoint 信息 |
| `kube_endpoint_created` | Gauge | Endpoint 创建时间 |
| `kube_endpoint_ports` | Gauge | Endpoint 端口信息 |
| `kube_endpoint_address` | Gauge | Endpoint 地址 (not_ready 表示未就绪地址数) |
| `kube_ingress_info` | Gauge | Ingress 信息 |
| `kube_ingress_created` | Gauge | Ingress 创建时间 |
| `kube_ingress_path` | Gauge | Ingress 路径规则 |
| `kube_ingress_metadata_resource_version` | Gauge | Ingress 元数据资源版本 |

## Namespace / ConfigMap / Secret

| 指标 | 类型 | 说明 |
|------|------|------|
| `kube_namespace_created` | Gauge | Namespace 创建时间 |
| `kube_namespace_labels` | Gauge | Namespace 标签 |
| `kube_namespace_status_phase` | Gauge | Namespace 状态 (Active/Terminating) |
| `kube_configmap_info` | Gauge | ConfigMap 信息 |
| `kube_configmap_created` | Gauge | ConfigMap 创建时间 |
| `kube_secret_info` | Gauge | Secret 信息 |
| `kube_secret_created` | Gauge | Secret 创建时间 |
| `kube_secret_type` | Gauge | Secret 类型 (Opaque/kubernetes.io/tls 等) |
| `kube_secret_owner` | Gauge | Secret 所属 (如 ServiceAccount) |

## HPA / PDB

| 指标 | 类型 | 说明 |
|------|------|------|
| `kube_horizontalpodautoscaler_info` | Gauge | HPA 信息 (target apiVersion/kind/name) |
| `kube_horizontalpodautoscaler_metadata_generation` | Gauge | HPA 期望版本号 |
| `kube_horizontalpodautoscaler_spec_min_replicas` | Gauge | 最小副本数 |
| `kube_horizontalpodautoscaler_spec_max_replicas` | Gauge | 最大副本数 |
| `kube_horizontalpodautoscaler_spec_target_metric` | Gauge | 目标指标 |
| `kube_horizontalpodautoscaler_status_condition` | Gauge | HPA 状态条件 |
| `kube_horizontalpodautoscaler_status_current_replicas` | Gauge | 当前副本数 |
| `kube_horizontalpodautoscaler_status_desired_replicas` | Gauge | 期望副本数 |
| `kube_horizontalpodautoscaler_status_target_metric` | Gauge | 当前指标值 |
| `kube_poddisruptionbudget_created` | Gauge | PDB 创建时间 |
| `kube_poddisruptionbudget_status_current_healthy` | Gauge | 当前健康 Pod |
| `kube_poddisruptionbudget_status_desired_healthy` | Gauge | 期望健康 Pod |
| `kube_poddisruptionbudget_status_expected_pods` | Gauge | 期望 Pod 总数 |
| `kube_poddisruptionbudget_status_observed_generation` | Gauge | 已观测版本号 |
| `kube_poddisruptionbudget_status_pod_disruptions_allowed` | Gauge | 允许中断的 Pod 数 |

## 聚合 Recording Rules (预计算指标)

| 指标 | 说明 |
|------|------|
| `namespace_cpu:kube_pod_container_resource_limits:sum` | 按 namespace 汇总 CPU limits |
| `namespace_cpu:kube_pod_container_resource_requests:sum` | 按 namespace 汇总 CPU requests |
| `namespace_memory:kube_pod_container_resource_limits:sum` | 按 namespace 汇总内存 limits |
| `namespace_memory:kube_pod_container_resource_requests:sum` | 按 namespace 汇总内存 requests |
| `namespace_workload_pod:kube_pod_owner:relabel` | Workload-Pod 映射 |
| `namespace_pod_container:container_cpu_usage_seconds_total:sum_rate` | 按 namespace/pod 汇总 CPU 使用率 |
| `cluster:namespace:pod_cpu:active:kube_pod_container_resource_limits` | 活跃 Pod CPU limits |
| `cluster:namespace:pod_cpu:active:kube_pod_container_resource_requests` | 活跃 Pod CPU requests |
| `cluster:namespace:pod_memory:active:kube_pod_container_resource_limits` | 活跃 Pod 内存 limits |
| `cluster:namespace:pod_memory:active:kube_pod_container_resource_requests` | 活跃 Pod 内存 requests |
| `node_namespace_pod_container:*` | 按节点/命名空间/Pod 汇总容器指标 (CPU/内存缓存/RSS/Swap/WorkingSet) |