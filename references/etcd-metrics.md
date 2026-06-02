# etcd 指标

**来源**: etcd (Prometheus 内置指标)
**标签**: `pod`, `node`, `instance`, `endpoint`

## 集群/Leader 状态

| 指标 | 类型 | 说明 |
|------|------|------|
| `etcd_server_has_leader` | Gauge | 是否有 Leader (1=有) |
| `etcd_server_is_leader` | Gauge | 当前节点是否为 Leader |
| `etcd_server_is_learner` | Gauge | 是否为 Learner |
| `etcd_server_leader_changes_seen_total` | Counter | 观察到的 Leader 变更次数 (过多说明集群不稳定) |
| `etcd_server_health_success` | Gauge | 健康检查成功 |
| `etcd_server_health_failures` | Gauge | 健康检查失败 |
| `etcd_cluster_version` | Gauge | etcd 集群版本 |
| `etcd_server_id` | Gauge | etcd 节点 ID |
| `etcd_server_version` | Gauge | etcd 版本号 |
| `etcd_server_go_version` | Gauge | Go 版本 |

## 请求与延迟

| 指标 | 类型 | 说明 |
|------|------|------|
| `etcd_requests_total` | Counter | 请求总数 |
| `etcd_request_duration_seconds_bucket` | Histogram | 请求耗时分布 |
| `etcd_request_errors_total` | Counter | 请求错误总数 |
| `etcd_server_client_requests_total` | Counter | 客户端请求总数 |
| `etcd_server_apply_duration_seconds_bucket` | Histogram | Apply 操作耗时 |
| `etcd_server_slow_apply_total` | Counter | 慢 Apply 操作总数 |

## Raft 提案 (Proposals)

| 指标 | 类型 | 说明 |
|------|------|------|
| `etcd_server_proposals_committed_total` | Gauge | 已提交的提案数 |
| `etcd_server_proposals_applied_total` | Gauge | 已应用的提案数 |
| `etcd_server_proposals_failed_total` | Counter | 已失败的提案数 |
| `etcd_server_proposals_pending` | Gauge | 待处理的提案数 |

## 磁盘后端

| 指标 | 类型 | 说明 |
|------|------|------|
| `etcd_disk_backend_commit_duration_seconds_bucket` | Histogram | 磁盘 Commit 耗时 (关键指标) |
| `etcd_disk_backend_defrag_duration_seconds_bucket` | Histogram | 磁盘碎片整理耗时 |
| `etcd_disk_backend_snapshot_duration_seconds_bucket` | Histogram | 磁盘快照耗时 |
| `etcd_disk_wal_fsync_duration_seconds_bucket` | Histogram | WAL fsync 耗时 (关键指标) |
| `etcd_disk_wal_write_bytes_total` | Counter | WAL 写入字节数 |
| `etcd_server_quota_backend_bytes` | Gauge | 后端存储配额 |
| `etcd_disk_defrag_inflight` | Gauge | 进行中的碎片整理数 |

## 调试/存储

| 指标 | 类型 | 说明 |
|------|------|------|
| `etcd_mvcc_db_total_size_in_bytes` | Gauge | 数据库总大小 |
| `etcd_mvcc_db_total_size_in_use_in_bytes` | Gauge | 数据库使用中的大小 |
| `etcd_debugging_mvcc_keys_total` | Gauge | 存储键总数 |
| `etcd_debugging_mvcc_range_total` | Counter | Range 操作总数 |
| `etcd_debugging_mvcc_put_total` | Counter | Put 操作总数 |
| `etcd_debugging_mvcc_delete_total` | Counter | Delete 操作总数 |
| `etcd_debugging_mvcc_txn_total` | Counter | 事务操作总数 |
| `etcd_debugging_mvcc_current_revision` | Gauge | 当前 revision |
| `etcd_debugging_mvcc_compact_revision` | Gauge | 已 compact 的 revision |
| `etcd_debugging_mvcc_events_total` | Counter | MVCC 事件总数 |
| `etcd_debugging_mvcc_slow_watcher_total` | Counter | 慢 Watcher 总数 |
| `etcd_debugging_mvcc_total_put_size_in_bytes` | Gauge | Put 操作总大小 |
| `etcd_mvcc_hash_duration_seconds_bucket` | Histogram | Hash 操作耗时 |
| `etcd_mvcc_hash_rev_duration_seconds_bucket` | Histogram | Hash Revision 耗时 |

## Watch

| 指标 | 类型 | 说明 |
|------|------|------|
| `etcd_debugging_mvcc_watch_stream_total` | Counter | Watch 流总数 |
| `etcd_debugging_mvcc_watcher_total` | Gauge | Watcher 总数 |
| `etcd_debugging_store_watchers` | Gauge | 存储层 Watcher 数 |
| `etcd_debugging_store_watch_requests_total` | Counter | Watch 请求总数 |
| `etcd_debugging_store_reads_total` | Counter | 存储读取总数 |
| `etcd_debugging_store_writes_total` | Counter | 存储写入总数 |

## 网络

| 指标 | 类型 | 说明 |
|------|------|------|
| `etcd_network_active_peers` | Gauge | 活跃 peer 数 |
| `etcd_network_disconnected_peers_total` | Counter | 断开的 peer 总数 |
| `etcd_network_client_grpc_received_bytes_total` | Counter | 客户端 gRPC 接收字节 |
| `etcd_network_client_grpc_sent_bytes_total` | Counter | 客户端 gRPC 发送字节 |
| `etcd_network_peer_received_bytes_total` | Counter | Peer 间接收字节 |
| `etcd_network_peer_sent_bytes_total` | Counter | Peer 间发送字节 |
| `etcd_network_peer_sent_failures_total` | Counter | Peer 发送失败 |
| `etcd_network_peer_round_trip_time_seconds_bucket` | Histogram | Peer RTT 耗时 |

## 快照 (Snapshot)

| 指标 | 类型 | 说明 |
|------|------|------|
| `etcd_snap_db_fsync_duration_seconds_bucket` | Histogram | Snapshot fsync 耗时 |
| `etcd_snap_db_save_total_duration_seconds_bucket` | Histogram | Snapshot 保存总耗时 |
| `etcd_snap_fsync_duration_seconds_bucket` | Histogram | Snapshot fsync 耗时 |
| `etcd_server_snapshot_apply_in_progress_total` | Gauge | 进行中的 Snapshot Apply |
| `etcd_debugging_snap_save_total_duration_seconds_bucket` | Histogram | 调试-Snapshot 保存总耗时 |
| `etcd_debugging_snap_save_marshalling_duration_seconds_bucket` | Histogram | 调试-Snapshot 序列化耗时 |

## Lease

| 指标 | 类型 | 说明 |
|------|------|------|
| `etcd_debugging_lease_granted_total` | Counter | 授予的 Lease 总数 |
| `etcd_debugging_lease_renewed_total` | Counter | 续约的 Lease 总数 |
| `etcd_debugging_lease_revoked_total` | Counter | 撤销的 Lease 总数 |
| `etcd_debugging_lease_expired_total` | Counter | 过期的 Lease 总数 |
| `etcd_lease_object_counts_bucket` | Histogram | 每个 Lease 关联的对象数 |
| `etcd_debugging_lease_ttl_total_bucket` | Histogram | Lease TTL 分布 |

## gRPC Proxy

| 指标 | 类型 | 说明 |
|------|------|------|
| `etcd_grpc_proxy_cache_hits_total` | Counter | gRPC Proxy 缓存命中 |
| `etcd_grpc_proxy_cache_misses_total` | Counter | gRPC Proxy 缓存未命中 |
| `etcd_grpc_proxy_cache_keys_total` | Gauge | gRPC Proxy 缓存键数量 |
| `etcd_grpc_proxy_events_coalescing_total` | Counter | gRPC Proxy 事件合并 |
| `etcd_grpc_proxy_watchers_coalescing_total` | Counter | gRPC Proxy Watcher 合并 |