# 应用层指标

## 应用容器指标

**来源**: 应用自定义 Exporter 或 Aggregation Rule
**标签**: `namespace`, `pod`, `container`

| 指标 | 类型 | 说明 |
|------|------|------|
| `application_cpu_utilization` | Gauge | 应用层 CPU 利用率汇总 |
| `application_memory_usage_bytes` | Gauge | 应用内存使用量 |
| `application_memory_cache_usage_bytes` | Gauge | 应用内存缓存使用量 |
| `application_mlu_utilization` | Gauge | 应用 MLU 利用率 |
| `application_mlu_memory_utilization` | Gauge | 应用 MLU 显存利用率 |
| `application_mlu_power_consumption` | Gauge | 应用 MLU 功耗 |
| `application_processes` | Gauge | 应用进程数 |
| `application_container_cpu_usage_seconds_total` | Counter | 应用容器 CPU 累计使用 |
| `application_container_memory_working_set_bytes` | Gauge | 应用容器工作集内存 |
| `application_container_memory_cache_usage_bytes` | Gauge | 应用容器内存缓存 |
| `application_container_mlu_utilization` | Gauge | 应用容器 MLU 利用率 |
| `application_container_mlu_memory_utilization` | Gauge | 应用容器 MLU 显存利用率 |
| `application_container_mlu_power_usage` | Gauge | 应用容器 MLU 功耗 |
| `application_container_processes` | Gauge | 应用容器进程数 |

## CAM (寒武纪 AI 管理器) 任务指标

**来源**: CAM Exporter
**标签**: `taskName`, `jobName`, `namespace`

| 指标 | 类型 | 说明 |
|------|------|------|
| `cam_task_duration` | Gauge | CAM 任务执行时长 |
| `cam_task_waiting_time` | Gauge | CAM 任务等待时长 |
| `cam_task_waiting_mlu` | Gauge | CAM 任务等待 MLU 数量 |
| `cam_task_waiting_multi_cardtype_avgmlu` | Gauge | CAM 任务等待多卡类型 MLU |
| `cam_running_job_mlu_duration` | Gauge | CAM 运行中任务 MLU 占用时长 |

## CNOPS 运维平台自定义指标

**来源**: cnops 自定义采集

| 指标 | 类型 | 说明 |
|------|------|------|
| `cnops_node_mlu_total` | Gauge | 节点 MLU 卡总数 |

## Pipeline/CI 指标

**来源**: Jenkins CI/CD 平台

| 指标 | 类型 | 说明 |
|------|------|------|
| `pipelibExecutingTaskGauge` | Gauge | 当前执行的流水线任务数 |
| `pipelibWaitingTaskGauge` | Gauge | 等待中的流水线任务数 |

## Bazel 远程缓存指标

**来源**: Bazel Remote Cache Proxy

| 指标 | 类型 | 说明 |
|------|------|------|
| `bazel_remote_http_cache_hits` | Counter | HTTP 缓存命中 |
| `bazel_remote_http_cache_misses` | Counter | HTTP 缓存未命中 |
| `bazel_remote_s3_cache_hits` | Counter | S3 缓存命中 |
| `bazel_remote_s3_cache_misses` | Counter | S3 缓存未命中 |
| `bazel_remote_azblob_cache_hits` | Counter | Azure Blob 缓存命中 |
| `bazel_remote_azblob_cache_misses` | Counter | Azure Blob 缓存未命中 |
| `bazel_remote_incoming_requests_total` | Counter | 总请求数 |
| `bazel_remote_disk_cache_size_bytes` | Gauge | 磁盘缓存大小 |
| `bazel_remote_disk_cache_logical_bytes` | Gauge | 磁盘缓存逻辑大小 |

## 固件基线检测

**来源**: Firmware Baseline Exporter

| 指标 | 类型 | 说明 |
|------|------|------|
| `firmware_baseline_exporter_up` | Gauge | 固件基线检测器状态 |
| `firmware_baseline_scrape_duration_seconds` | Gauge | 固件基线检测抓取耗时 |
| `firmware_baseline_status` | Gauge | 固件基线状态 |