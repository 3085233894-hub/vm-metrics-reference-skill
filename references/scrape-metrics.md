# Scrape / Prometheus / Go Runtime 指标

## Scrape (Prometheus/VictoriaMetrics 抓取) 指标

| 指标 | 类型 | 说明 |
|------|------|------|
| `up` | Gauge | 目标是否可达 (1=UP, 0=DOWN) |
| `scrape_duration_seconds` | Gauge | 抓取耗时 |
| `scrape_samples_scraped` | Gauge | 抓取到的样本数 |
| `scrape_samples_post_metric_relabeling` | Gauge | 经过 metric relabel 后的样本数 |
| `scrape_series_added` | Gauge | 新增时间序列数 |
| `scrape_errors_total` | Counter | 抓取错误总数 |
| `scrape_interval_seconds` | Gauge | 抓取间隔 |
| `scrape_timeout_seconds` | Gauge | 抓取超时 |
| `scrape_response_size_bytes` | Gauge | 抓取响应大小 |

## Promhttp (Prometheus HTTP Handler)

| 指标 | 类型 | 说明 |
|------|------|------|
| `promhttp_metric_handler_requests_total` | Counter | Metric Handler 请求总数 |
| `promhttp_metric_handler_errors_total` | Counter | Metric Handler 错误总数 |
| `promhttp_metric_handler_requests_in_flight` | Gauge | 当前进行中的请求 |

## Go 运行时指标 (重要)

每个 Go 编写的组件 (VictoriaMetrics, kube-apiserver, etcd, kubelet 等) 都会暴露以下 Go 运行时指标:

### 通用信息

| 指标 | 说明 |
|------|------|
| `go_info` | Go 版本信息 |
| `go_goroutines` | 当前 goroutine 数量 |
| `go_threads` | 当前 OS 线程数 |
| `go_gomaxprocs` | GOMAXPROCS 值 |
| `go_memlimit_bytes` | GOMEMLIMIT 值 |
| `go_cpu_count` | CPU 核数 |
| `go_cgo_calls_count` | CGO 调用次数 |

### GC (垃圾回收)

| 指标 | 说明 |
|------|------|
| `go_gc_duration_seconds` | GC 暂停耗时分布 |
| `go_gc_cycles_automatic_gc_cycles_total` | 自动 GC 次数 |
| `go_gc_cycles_forced_gc_cycles_total` | 强制 GC 次数 |
| `go_gc_cycles_total_gc_cycles_total` | GC 总次数 |
| `go_gc_forced_count` | 强制 GC 计数 |
| `go_gc_gogc_percent` | GOGC 百分比值 |
| `go_gc_gomemlimit_bytes` | GOMEMLIMIT 值 |
| `go_gc_heap_goal_bytes` | 堆目标大小 |
| `go_gc_heap_live_bytes` | 堆存活对象大小 |
| `go_gc_heap_objects_objects` | 堆对象数 |
| `go_gc_heap_allocs_bytes_total` | 堆分配总字节 |
| `go_gc_heap_allocs_objects_total` | 堆分配对象总数 |
| `go_gc_heap_frees_bytes_total` | 堆释放总字节 |
| `go_gc_heap_frees_objects_total` | 堆释放对象总数 |
| `go_gc_heap_tiny_allocs_objects_total` | 微小对象分配数 |
| `go_gc_pauses_seconds` | GC 暂停时间分布 |
| `go_gc_scan_globals_bytes` | 全局变量扫描量 |
| `go_gc_scan_heap_bytes` | 堆扫描量 |
| `go_gc_scan_stack_bytes` | 栈扫描量 |
| `go_gc_scan_total_bytes` | 扫描总量 |

### 内存统计

| 指标 | 说明 |
|------|------|
| `go_memstats_alloc_bytes` | 已分配内存 (活跃对象) |
| `go_memstats_alloc_bytes_total` | 累计分配内存 |
| `go_memstats_heap_alloc_bytes` | 堆分配内存 |
| `go_memstats_heap_idle_bytes` | 堆空闲内存 |
| `go_memstats_heap_inuse_bytes` | 堆使用中内存 |
| `go_memstats_heap_objects` | 堆对象数 |
| `go_memstats_heap_released_bytes` | 堆释放内存 |
| `go_memstats_heap_sys_bytes` | 堆系统内存 |
| `go_memstats_sys_bytes` | 系统内存总量 |
| `go_memstats_stack_inuse_bytes` | 栈使用内存 |
| `go_memstats_stack_sys_bytes` | 栈系统内存 |
| `go_memstats_gc_sys_bytes` | GC 系统内存 |
| `go_memstats_mcache_inuse_bytes` | MCache 使用内存 |
| `go_memstats_mspan_inuse_bytes` | MSpan 使用内存 |
| `go_memstats_next_gc_bytes` | 下次 GC 阈值 |
| `go_memstats_frees_total` | 释放对象总数 |
| `go_memstats_mallocs_total` | 分配对象总数 |
| `go_memstats_last_gc_time_seconds` | 上次 GC 时间 |
| `go_memstats_gc_cpu_fraction` | GC CPU 占用比例 |
| `go_memory_classes_*` | Go 1.22+ 细粒度内存分类 |

### 调度器

| 指标 | 说明 |
|------|------|
| `go_sched_goroutines_goroutines` | 可运行的 goroutine 数 |
| `go_sched_gomaxprocs_threads` | GOMAXPROCS |
| `go_sched_latencies_seconds` | 调度延迟分布 |

### 互斥锁

| 指标 | 说明 |
|------|------|
| `go_mutex_wait_seconds_total` | Mutex 等待总时间 |
| `go_sync_mutex_wait_total_seconds_total` | Sync.Mutex 等待时间 |

## Receiver 指标

| 指标 | 说明 |
|------|------|
| `vmagent_rows_inserted_total` | vmagent 插入行数 |
| `vmagent_rows_per_insert_bucket` | vmagent 每次插入行数分布 |

## 进程指标 (目标)

| 指标 | 说明 |
|------|------|
| `process_cpu_seconds_total` | 进程 CPU 时间 |
| `process_resident_memory_bytes` | 物理内存使用 |
| `process_virtual_memory_bytes` | 虚拟内存使用 |
| `process_open_fds` | 打开的文件描述符数 |
| `process_max_fds` | FD 上限 |
| `process_num_threads` | 线程数 |
| `process_start_time_seconds` | 进程启动时间戳 |
| `process_network_receive_bytes_total` | 进程网络接收量 |
| `process_network_transmit_bytes_total` | 进程网络发送量 |
| `process_io_read_bytes_total` | 进程 IO 读取量 |
| `process_io_written_bytes_total` | 进程 IO 写入量 |
| `process_major_pagefaults_total` | 进程主要缺页 |
| `process_minor_pagefaults_total` | 进程次要缺页 |