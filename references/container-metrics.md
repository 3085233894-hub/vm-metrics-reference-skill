# 容器资源指标

**来源**: cAdvisor (kube-prometheus-stack 集成)
**标签**: `node`, `namespace`, `pod`, `container`, `id`(container_id), `image`

## CPU

| 指标 | 类型 | 说明 |
|------|------|------|
| `container_cpu_usage_seconds_total` | Counter | CPU 累计使用时间 |
| `container_cpu_system_seconds_total` | Counter | 内核态 CPU 时间 |
| `container_cpu_user_seconds_total` | Counter | 用户态 CPU 时间 |
| `container_cpu_cfs_periods_total` | Counter | CFS 调度周期总数 |
| `container_cpu_cfs_throttled_periods_total` | Counter | CFS 被节流的周期数 (关键指标) |
| `container_cpu_cfs_throttled_seconds_total` | Counter | CFS 被节流的总秒数 (关键指标) |
| `container_cpu_load_d_average_10s` | Gauge | 容器 CPU 负载 10s 均值 |
| `container_cpu_utilization` | Gauge | 容器 CPU 利用率百分比 |
| `container_spec_cpu_period` | Gauge | CPU CFS 周期 |
| `container_spec_cpu_quota` | Gauge | CPU CFS 配额 |
| `container_spec_cpu_shares` | Gauge | CPU shares (相对权重) |

## 内存

| 指标 | 类型 | 说明 |
|------|------|------|
| `container_memory_usage_bytes` | Gauge | 内存使用量 |
| `container_memory_working_set_bytes` | Gauge | Workingset 内存 (最常用的内存指标) |
| `container_memory_rss` | Gauge | RSS (常驻内存) |
| `container_memory_cache` | Gauge | 缓存内存 |
| `container_memory_swap` | Gauge | Swap 用量 |
| `container_memory_max_usage_bytes` | Gauge | 内存使用峰值 |
| `container_memory_failcnt` | Counter | 内存分配失败次数 |
| `container_memory_failures_total` | Counter | 内存失败事件总数 |
| `container_memory_kernel_usage` | Gauge | 内核内存用量 |
| `container_memory_mapped_file` | Gauge | 映射文件大小 |
| `container_memory_total_active_file_bytes` | Gauge | 活跃文件页总量 |
| `container_memory_total_inactive_file_bytes` | Gauge | 不活跃文件页总量 |
| `container_spec_memory_limit_bytes` | Gauge | 内存 Limit |
| `container_spec_memory_reservation_limit_bytes` | Gauge | 内存预留 Limit |
| `container_spec_memory_swap_limit_bytes` | Gauge | Swap Limit |

## 磁盘 / 文件系统

| 指标 | 类型 | 说明 |
|------|------|------|
| `container_fs_usage_bytes` | Gauge | 文件系统使用量 |
| `container_fs_limit_bytes` | Gauge | 文件系统限制 |
| `container_fs_reads_bytes_total` | Counter | 文件系统读取字节数 |
| `container_fs_writes_bytes_total` | Counter | 文件系统写入字节数 |
| `container_fs_reads_total` | Counter | 文件系统读取次数 |
| `container_fs_writes_total` | Counter | 文件系统写入次数 |
| `container_fs_read_seconds_total` | Counter | 文件系统读时间 |
| `container_fs_write_seconds_total` | Counter | 文件系统写时间 |
| `container_fs_io_current` | Gauge | 当前 IO 操作数 |
| `container_fs_io_time_seconds_total` | Counter | IO 累计时间 |
| `container_fs_io_time_weighted_seconds_total` | Counter | IO 加权累计时间 |
| `container_fs_inodes_free` | Gauge | 空闲 inode 数 |
| `container_fs_inodes_total` | Gauge | inode 总数 |
| `container_blkio_device_usage_total` | Counter | 块设备 IO 使用量 |

## 网络

| 指标 | 类型 | 说明 |
|------|------|------|
| `container_network_receive_bytes_total` | Counter | 网络接收字节数 |
| `container_network_transmit_bytes_total` | Counter | 网络发送字节数 |
| `container_network_receive_packets_total` | Counter | 网络接收包数 |
| `container_network_transmit_packets_total` | Counter | 网络发送包数 |
| `container_network_receive_errors_total` | Counter | 网络接收错误数 |
| `container_network_transmit_errors_total` | Counter | 网络发送错误数 |
| `container_network_receive_packets_dropped_total` | Counter | 接收丢包数 |
| `container_network_transmit_packets_dropped_total` | Counter | 发送丢包数 |

## 进程 / 线程 / FD

| 指标 | 类型 | 说明 |
|------|------|------|
| `container_processes` | Gauge | 容器内进程数 |
| `container_threads` | Gauge | 容器内线程数 |
| `container_threads_max` | Gauge | 容器内最大线程数 |
| `container_file_descriptors` | Gauge | 容器内文件描述符数 |
| `container_sockets` | Gauge | 容器内 socket 数 |
| `container_ulimits_soft` | Gauge | 容器 ulimit 软限制 |

## OOM / 启动

| 指标 | 类型 | 说明 |
|------|------|------|
| `container_oom_events_total` | Counter | OOM 事件次数 |
| `container_start_time_seconds` | Gauge | 容器启动时间 |
| `container_last_seen` | Gauge | 最后观测时间 |
| `container_scrape_error` | Gauge | cAdvisor 抓取错误 |

## Kubelet Volume 状态

| 指标 | 类型 | 说明 |
|------|------|------|
| `kubelet_volume_stats_capacity_bytes` | Gauge | Volume 容量 |
| `kubelet_volume_stats_available_bytes` | Gauge | Volume 可用空间 |
| `kubelet_volume_stats_used_bytes` | Gauge | Volume 已用空间 |
| `kubelet_volume_stats_inodes` | Gauge | Volume inode 总数 |
| `kubelet_volume_stats_inodes_free` | Gauge | Volume 空闲 inode |
| `kubelet_volume_stats_inodes_used` | Gauge | Volume 已用 inode |