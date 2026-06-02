# VictoriaMetrics 自身指标

**来源**: VictoriaMetrics 单机版 / 集群版各组件
**场景**: 监控 VictoriaMetrics 自身的健康状况和性能

## 核心运行状态

| 指标 | 类型 | 说明 |
|------|------|------|
| `vm_app_version` | Gauge | VM 版本号 |
| `vm_app_uptime_seconds` | Gauge | VM 运行时长 |
| `vm_app_start_timestamp` | Gauge | VM 启动时间戳 |
| `vm_available_memory_bytes` | Gauge | 可用内存 |
| `vm_allowed_memory_bytes` | Gauge | 允许使用的最大内存 |
| `vm_available_cpu_cores` | Gauge | 可用 CPU 核数 |
| `vm_gogc` | Gauge | GOGC 设置值 |

## 存储相关

| 指标 | 类型 | 说明 |
|------|------|------|
| `vm_data_size_bytes` | Gauge | 数据目录占用磁盘空间 |
| `vm_free_disk_space_bytes` | Gauge | 磁盘剩余空间 |
| `vm_free_disk_space_limit_bytes` | Gauge | 磁盘剩余空间限制 |
| `vm_storage_is_read_only` | Gauge | 存储是否为只读模式 (1=只读, 0=正常) |
| `vm_next_retention_seconds` | Gauge | 下一次数据保留清理剩余时间 |
| `vm_snapshots` | Gauge | 快照数量 |
| `vm_new_timeseries_created_total` | Counter | 新创建的时间序列数 |
| `vm_timeseries_precreated_total` | Counter | 预创建的时间序列数 |
| `vm_timeseries_repopulated_total` | Counter | 重新填充的时间序列数 |
| `vm_deleted_metrics_total` | Counter | 删除的指标对应时间序列数 |

## 数据写入 (Insert)

| 指标 | 类型 | 说明 |
|------|------|------|
| `vm_rows_inserted_total` | Counter | 已插入数据行数 |
| `vm_rows_added_to_storage_total` | Counter | 写入存储的数据行数 |
| `vm_rows_received_by_storage_total` | Counter | 存储模块收到的数据行数 |
| `vm_rows_ignored_total` | Counter | 被忽略的数据行数 |
| `vm_rows_deleted_total` | Counter | 被删除的数据行数 |
| `vm_rows_invalid_total` | Counter | 无效数据行数 |
| `vm_rows_merged_total` | Counter | 被合并的数据行数 |
| `vm_pending_rows` | Gauge | 待处理的数据行数 |
| `vm_concurrent_insert_current` | Gauge | 当前并发插入数 |
| `vm_concurrent_insert_capacity` | Gauge | 并发插入容量 |
| `vm_concurrent_insert_limit_reached_total` | Counter | 达到并发插入限制次数 |
| `vm_concurrent_insert_limit_timeout_total` | Counter | 并发插入超时次数 |
| `vm_slow_row_inserts_total` | Counter | 慢行插入次数 |
| `vm_vminsert_conns` | Gauge | vminsert 连接数 (集群版) |
| `vm_vminsert_conn_errors_total` | Counter | vminsert 连接错误数 |
| `vm_vminsert_metrics_read_total` | Counter | vminsert 读取指标数 |

## 数据查询 (Select)

| 指标 | 类型 | 说明 |
|------|------|------|
| `vm_requests_total` | Counter | 请求总数 |
| `vm_request_duration_seconds` | Histogram | 请求耗时分布 |
| `vm_request_errors_total` | Counter | 请求错误总数 |
| `vm_http_requests_total` | Counter | HTTP 请求总数 |
| `vm_http_requests_all_total` | Counter | 所有 HTTP 请求 |
| `vm_concurrent_queries` | Gauge | 当前并发查询数 |
| `vm_concurrent_select_current` | Gauge | 当前并发 Select |
| `vm_concurrent_select_capacity` | Gauge | 并发 Select 容量 |
| `vm_concurrent_select_limit_reached_total` | Counter | 达到并发 Select 限制次数 |
| `vm_concurrent_select_limit_timeout_total` | Counter | 并发 Select 超时次数 |
| `vm_slow_queries_total` | Counter | 慢查询次数 |
| `vm_memory_intensive_queries_total` | Counter | 内存密集型查询次数 |
| `vm_partial_results_total` | Counter | 返回部分结果次数 |
| `vm_too_big_rollup_results_total` | Counter | Rollup 结果过大的次数 |
| `vm_rows_read_per_query` | Histogram | 每次查询读取行数分布 |
| `vm_series_read_per_query` | Histogram | 每次查询读取时间序列数分布 |
| `vm_rows_scanned_per_query` | Histogram | 每次查询扫描行数分布 |
| `vm_vmselect_concurrent_requests_capacity` | Gauge | vmselect 并发请求容量 |
| `vm_vmselect_concurrent_requests_current` | Gauge | vmselect 当前并发请求数 |
| `vm_vmselect_concurrent_requests_limit_reached_total` | Counter | vmselect 达到并发限制次数 |
| `vm_vmselect_conns` | Gauge | vmselect 连接数 |
| `vm_vmselect_conn_errors_total` | Counter | vmselect 连接错误数 |
| `vm_vmselect_metric_blocks_read_total` | Counter | vmselect 读取指标块数 |
| `vm_vmselect_metric_rows_read_total` | Counter | vmselect 读取指标行数 |
| `vm_vmselect_rpc_requests_total` | Counter | vmselect RPC 请求数 |

## 合并且 (Merge/Compaction)

| 指标 | 类型 | 说明 |
|------|------|------|
| `vm_merges_total` | Counter | 合并操作总数 |
| `vm_active_merges` | Gauge | 当前活跃合并数 |
| `vm_active_force_merges` | Gauge | 当前活跃强制合并数 |
| `vm_assisted_merges_total` | Counter | 辅助合并次数 |
| `vm_rows_merged_total` | Counter | 被合并的行数 |
| `vm_rows_per_insert` | Histogram | 每次插入行数分布 |
| `vm_blocks` | Gauge | 数据块总数 |
| `vm_parts` | Gauge | Part 总数 |
| `vm_last_partition_parts` | Gauge | 最后一个 Partition 的 Part 数 |
| `vm_tmp_blocks_files_created_total` | Counter | 临时块文件创建数 |
| `vm_timestamps_blocks_merged_total` | Counter | 时间戳块合并数 |
| `vm_timestamps_bytes_saved_total` | Counter | 时间戳压缩节省字节数 |

## 索引

| 指标 | 类型 | 说明 |
|------|------|------|
| `vm_indexdb_items_added_total` | Counter | 索引条目添加数 |
| `vm_indexdb_items_added_size_bytes_total` | Counter | 索引条目添加大小 |
| `vm_indexdb_items_dropped_total` | Counter | 索引条目删除数 |
| `vm_slow_per_day_index_inserts_total` | Counter | 每天慢索引插入次数 |
| `vm_slow_metric_name_loads_total` | Counter | 慢指标名加载次数 |
| `vm_missing_metric_names_for_metric_id_total` | Counter | 缺失指标名次数 |
| `vm_missing_tsids_for_metric_id_total` | Counter | 缺失 TSID 次数 |
| `vm_composite_index_min_timestamp` | Gauge | 复合索引最小时间戳 |
| `vm_composite_filter_success_conversions_total` | Counter | 复合过滤器成功转换次数 |
| `vm_composite_filter_missing_conversions_total` | Counter | 复合过滤器缺失转换次数 |
| `vm_index_blocks_with_metric_ids_processed_total` | Counter | 索引块处理数 |
| `vm_index_blocks_with_metric_ids_incorrect_order_total` | Counter | 索引块乱序数 |

## 缓存

| 指标 | 类型 | 说明 |
|------|------|------|
| `vm_cache_entries` | Gauge | 缓存条目数 |
| `vm_cache_size_bytes` | Gauge | 缓存当前大小 |
| `vm_cache_size_max_bytes` | Gauge | 缓存最大大小 |
| `vm_cache_requests_total` | Counter | 缓存查找请求总数 |
| `vm_cache_misses_total` | Counter | 缓存未命中次数 |
| `vm_cache_collisions_total` | Counter | 缓存碰撞次数 |
| `vm_cache_resets_total` | Counter | 缓存重置次数 |
| `vm_cache_chars_current` | Gauge | 字符串缓存当前条目数 |
| `vm_cache_chars_max` | Gauge | 字符串缓存最大条目数 |
| `vm_date_metric_id_cache_resets_total` | Counter | 日期-指标ID 缓存重置 |
| `vm_date_metric_id_cache_syncs_total` | Counter | 日期-指标ID 缓存同步 |
| `vm_rollup_result_cache_full_hits_total` | Counter | Rollup 缓存完全命中 |
| `vm_rollup_result_cache_partial_hits_total` | Counter | Rollup 缓存部分命中 |
| `vm_rollup_result_cache_miss_total` | Counter | Rollup 缓存未命中 |
| `vm_reset_rollup_result_cache_calls_total` | Counter | Rollup 缓存重置调用 |
| `vm_reset_rollup_result_cache_errors_total` | Counter | Rollup 缓存重置错误 |

## 文件系统 / IO

| 指标 | 类型 | 说明 |
|------|------|------|
| `vm_fs_readers` | Gauge | 文件系统读 goroutine 数 |
| `vm_fs_read_bytes_total` | Counter | 文件系统读字节数 |
| `vm_fs_read_calls_total` | Counter | 文件系统读操作数 |
| `vm_mmapped_files` | Gauge | mmap 文件数 |
| `vm_filestream_readers` | Gauge | 文件流读 goroutine |
| `vm_filestream_writers` | Gauge | 文件流写 goroutine |
| `vm_filestream_read_duration_seconds_total` | Counter | 文件流读耗时 |
| `vm_filestream_write_duration_seconds_total` | Counter | 文件流写耗时 |

## Downsampling

| 指标 | 类型 | 说明 |
|------|------|------|
| `vm_downsampling_partitions_scheduled` | Gauge | 已调度的降采样分区数 |
| `vm_downsampling_partitions_scheduled_size_bytes` | Gauge | 已调度降采样大小 |

## TCP 连接

| 指标 | 类型 | 说明 |
|------|------|------|
| `vm_tcpdialer_conns` | Gauge | TCP 拨号连接总数 |
| `vm_tcpdialer_conns_idle` | Gauge | TCP 空闲连接数 |
| `vm_tcpdialer_dials_total` | Counter | TCP 拨号次数 |
| `vm_tcpdialer_errors_total` | Counter | TCP 拨号错误 |
| `vm_tcpdialer_read_bytes_total` | Counter | TCP 读取字节数 |
| `vm_tcpdialer_written_bytes_total` | Counter | TCP 写入字节数 |
| `vm_tcplistener_conns` | Gauge | TCP 监听连接数 |
| `vm_tcplistener_accepts_total` | Counter | TCP Accept 次数 |
| `vm_tcplistener_errors_total` | Counter | TCP 监听错误 |

## Scrape (Promscrape)

| 指标 | 类型 | 说明 |
|------|------|------|
| `vm_promscrape_active_scrapers` | Gauge | 活跃抓取器数量 |
| `vm_promscrape_targets` | Gauge | 抓取目标总数 |
| `vm_promscrape_scrapes_total` | Counter | 抓取总次数 |
| `vm_promscrape_scrapes_failed_total` | Counter | 抓取失败次数 |
| `vm_promscrape_scrapes_timed_out_total` | Counter | 抓取超时次数 |
| `vm_promscrape_scrapes_skipped_by_sample_limit_total` | Counter | 因样本限制跳过的抓取次数 |
| `vm_promscrape_scrape_duration_seconds` | Histogram | 抓取耗时分布 |
| `vm_promscrape_scrape_response_size_bytes` | Histogram | 抓取响应大小分布 |
| `vm_promscrape_scraped_samples` | Histogram | 每次抓取样本数分布 |
| `vm_promscrape_push_data_duration_seconds` | Histogram | 数据推送耗时分布 |
| `vm_promscrape_max_scrape_size_exceeded_errors_total` | Counter | 超过最大抓取大小错误 |
| `vm_promscrape_stale_samples_created_total` | Counter | 创建的陈旧样本数 |

### Promscrape DNS 发现

| 指标 | 说明 |
|------|------|
| `vm_promscrape_discovery_kubernetes_objects` | 发现的 K8s 对象数 |
| `vm_promscrape_discovery_kubernetes_scrape_works` | K8s 抓取任务数 |
| `vm_promscrape_discovery_kubernetes_subscribers` | K8s 发现订阅者数 |
| `vm_promscrape_discovery_kubernetes_group_watchers` | K8s 发现 Group Watcher 数 |
| `vm_promscrape_discovery_kubernetes_url_watchers` | K8s API URL Watcher 数 |
| `vm_promscrape_discovery_kubernetes_stale_resource_versions_total` | K8s 陈旧资源版本数 |
| `vm_promscrape_discovery_requests_total` | 发现请求总数 |
| `vm_promscrape_discovery_retries_total` | 发现重试总数 |

### Promscrape 配置

| 指标 | 类型 | 说明 |
|------|------|------|
| `vm_promscrape_config_changes_total` | Counter | 配置变更次数 |
| `vm_promscrape_config_reloads_total` | Counter | 配置重载次数 |
| `vm_promscrape_config_reloads_errors_total` | Counter | 配置重载错误 |
| `vm_promscrape_config_last_reload_successful` | Gauge | 最后一次重载是否成功 |
| `vm_promscrape_config_last_reload_success_timestamp_seconds` | Gauge | 最后一次成功重载时间 |

## 协议解析 (Protoparser)

| 指标 | 类型 | 说明 |
|------|------|------|
| `vm_protoparser_rows_read_total` | Counter | 协议解析读取行数 |
| `vm_protoparser_rows_dropped_total` | Counter | 协议解析丢弃行数 |
| `vm_protoparser_parse_errors_total` | Counter | 协议解析错误 |
| `vm_protoparser_process_errors_total` | Counter | 协议处理错误 |
| `vm_protoparser_read_errors_total` | Counter | 协议读取错误 |
| `vm_protoparser_unmarshal_errors_total` | Counter | 协议反序列化错误 |
| `vm_protoparser_write_errors_total` | Counter | 协议写入错误 |
| `vm_protoparser_blocks_read_total` | Counter | 协议读取数据块数 |

## Tenant (多租户)

| 指标 | 类型 | 说明 |
|------|------|------|
| `vm_tenant_inserted_rows_total` | Counter | 每个 tenant 插入行数 |
| `vm_tenant_select_requests_total` | Counter | 每个 tenant 查询请求数 |
| `vm_tenant_select_requests_duration_ms_total` | Counter | 每个 tenant 查询耗时 |

## 日志

| 指标 | 类型 | 说明 |
|------|------|------|
| `vm_log_messages_total` | Counter | 日志消息总数 (按 level 区分) |