# K8s API Server 指标

**来源**: kube-apiserver
**标签**: `verb`(GET/LIST/WATCH/POST/PUT/PATCH/DELETE), `resource`, `subresource`, `scope`(cluster/namespace/resource), `group`, `code`(HTTP 状态码), `component`

## 请求与延迟 (核心 API 可用性指标)

| 指标 | 类型 | 说明 |
|------|------|------|
| `apiserver_request_total` | Counter | API 请求总数 (关键指标！按 verb/resource/code 分类) |
| `apiserver_request_duration_seconds_bucket` | Histogram | 请求总耗时分布 |
| `apiserver_request_sli_duration_seconds_bucket` | Histogram | 请求 SLI 耗时分布 (用于 SLO 计算) |
| `apiserver_request_slo_duration_seconds_bucket` | Histogram | 请求 SLO 耗时分布 |
| `apiserver_request_body_size_bytes_bucket` | Histogram | 请求体大小分布 |
| `apiserver_response_sizes_bucket` | Histogram | 响应大小分布 |
| `apiserver_current_inflight_requests` | Gauge | 当前正在处理的请求数 |
| `apiserver_current_inqueue_requests` | Gauge | 当前排队的请求数 |
| `apiserver_longrunning_requests` | Gauge | 长连接请求数 (主要是 WATCH) |
| `apiserver_request_terminations_total` | Counter | 请求异常终止数 |
| `apiserver_request_aborts_total` | Counter | 请求中止数 |
| `apiserver_request_post_timeout_total` | Counter | 请求超时后处理完成数 |
| `apiserver_request_filter_duration_seconds_bucket` | Histogram | 请求过滤器耗时 |
| `apiserver_selfrequest_total` | Counter | 自请求总数 (API Server 自己发出的) |

## 请求 SLO/Burn Rate

| 指标 | 类型 | 说明 |
|------|------|------|
| `apiserver_request:availability30d` | Gauge | 30 天可用性 (预计算) |
| `apiserver_request:burnrate1h` | Gauge | 1 小时错误燃烧率 (预计算) |
| `apiserver_request:burnrate2h` | Gauge | 2 小时错误燃烧率 (预计算) |
| `apiserver_request:burnrate30m` | Gauge | 30 分钟错误燃烧率 (预计算) |
| `apiserver_request:burnrate5m` | Gauge | 5 分钟错误燃烧率 (预计算) |
| `apiserver_request:burnrate6h` | Gauge | 6 小时错误燃烧率 (预计算) |
| `apiserver_request:burnrate1d` | Gauge | 1 天错误燃烧率 (预计算) |
| `apiserver_request:burnrate3d` | Gauge | 3 天错误燃烧率 (预计算) |

## Admission Webhook

| 指标 | 类型 | 说明 |
|------|------|------|
| `apiserver_admission_controller_admission_duration_seconds_bucket` | Histogram | Admission Controller 耗时 |
| `apiserver_admission_step_admission_duration_seconds_bucket` | Histogram | Admission Step 耗时 |
| `apiserver_admission_webhook_admission_duration_seconds_bucket` | Histogram | Webhook Admission 耗时 |
| `apiserver_admission_webhook_rejection_count` | Counter | Webhook 拒绝次数 |
| `apiserver_admission_webhook_request_total` | Counter | Webhook 请求总数 |
| `apiserver_admission_step_admission_duration_seconds_summary` | Summary | Admission Step 耗时 Summary |

## 认证 (Authentication)

| 指标 | 类型 | 说明 |
|------|------|------|
| `authenticated_user_requests` | Counter | 已认证用户请求数 |
| `authentication_attempts` | Counter | 认证尝试次数 |
| `authentication_duration_seconds_bucket` | Histogram | 认证耗时分布 |
| `authentication_token_cache_active_fetch_count` | Gauge | Token 缓存活跃获取数 |
| `authentication_token_cache_fetch_total` | Counter | Token 缓存获取总数 |
| `authentication_token_cache_request_total` | Counter | Token 缓存请求总数 |
| `apiserver_delegated_authn_request_total` | Counter | 委托认证请求数 |
| `apiserver_delegated_authn_request_duration_seconds_bucket` | Histogram | 委托认证耗时 |

## 授权 (Authorization)

| 指标 | 类型 | 说明 |
|------|------|------|
| `apiserver_authorization_decisions_total` | Counter | 授权决策总数 |
| `authorization_attempts_total` | Counter | 授权尝试次数 |
| `authorization_duration_seconds_bucket` | Histogram | 授权耗时分布 |
| `apiserver_delegated_authz_request_total` | Counter | 委托授权请求总数 |
| `apiserver_delegated_authz_request_duration_seconds_bucket` | Histogram | 委托授权耗时 |

## 流控 (APF - API Priority and Fairness)

| 指标 | 类型 | 说明 |
|------|------|------|
| `apiserver_flowcontrol_current_executing_requests` | Gauge | 当前执行的请求数 |
| `apiserver_flowcontrol_current_inqueue_requests` | Gauge | 当前排队的请求数 |
| `apiserver_flowcontrol_current_limit_seats` | Gauge | 当前限制座位数 |
| `apiserver_flowcontrol_dispatched_requests_total` | Counter | 已分派的请求总数 |
| `apiserver_flowcontrol_request_execution_seconds_bucket` | Histogram | 请求执行耗时 |
| `apiserver_flowcontrol_request_wait_duration_seconds_bucket` | Histogram | 请求排队等待时长 |
| `apiserver_flowcontrol_request_queue_length_after_enqueue_bucket` | Histogram | 入队后队列长度分布 |

## 审计 (Audit)

| 指标 | 类型 | 说明 |
|------|------|------|
| `apiserver_audit_event_total` | Counter | 审计事件总数 |
| `apiserver_audit_requests_rejected_total` | Counter | 审计请求被拒绝数 |

## Watch / Cache

| 指标 | 类型 | 说明 |
|------|------|------|
| `apiserver_watch_events_total` | Counter | Watch 事件总数 |
| `apiserver_watch_events_sizes_bucket` | Histogram | Watch 事件大小分布 |
| `apiserver_watch_cache_events_received_total` | Counter | Watch Cache 收到的事件数 |
| `apiserver_watch_cache_events_dispatched_total` | Counter | Watch Cache 分派的事件数 |
| `apiserver_watch_cache_initializations_total` | Counter | Watch Cache 初始化次数 |
| `apiserver_watch_cache_read_wait_seconds_bucket` | Histogram | Watch Cache 读取等待时长 |
| `apiserver_terminated_watchers_total` | Counter | 已终止的 Watch 连接数 |
| `apiserver_cache_list_total` | Counter | 缓存 List 请求总数 |

## 存储

| 指标 | 类型 | 说明 |
|------|------|------|
| `apiserver_storage_objects` | Gauge | 存储的对象数 |
| `apiserver_storage_size_bytes` | Gauge | 存储大小 |
| `apiserver_storage_list_total` | Counter | List 操作总数 |
| `apiserver_storage_list_fetched_objects_total` | Counter | List 获取的对象总数 |
| `apiserver_storage_list_returned_objects_total` | Counter | List 返回的对象总数 |
| `apiserver_storage_data_key_generation_duration_seconds_bucket` | Histogram | 数据密钥生成耗时 |
| `apiserver_storage_data_key_generation_failures_total` | Counter | 数据密钥生成失败数 |
| `apiserver_storage_envelope_transformation_cache_misses_total` | Counter | 信封转换缓存未命中 |
| `apiserver_envelope_encryption_dek_cache_fill_percent` | Gauge | DEK 缓存填充率 |

## TLS / 安全

| 指标 | 类型 | 说明 |
|------|------|------|
| `apiserver_tls_handshake_errors_total` | Counter | TLS 握手错误 |
| `apiserver_client_certificate_expiration_seconds_bucket` | Histogram | 客户端证书到期时间 |
| `apiserver_kube_aggregator_x509_insecure_sha1_total` | Counter | 使用不安全 SHA1 的聚合器请求 |
| `apiserver_kube_aggregator_x509_missing_san_total` | Counter | 缺少 SAN 的聚合器请求 |
| `apiserver_webhooks_x509_insecure_sha1_total` | Counter | Webhook SHA1 不安全请求 |
| `apiserver_webhooks_x509_missing_san_total` | Counter | Webhook 缺少 SAN 请求 |

## 弃用 API

| 指标 | 类型 | 说明 |
|------|------|------|
| `apiserver_requested_deprecated_apis` | Gauge | 请求使用的已弃用 API |

## 聚合 Recording Rules (预计算)

| 指标 | 说明 |
|------|------|
| `cluster_quantile:apiserver_request_sli_duration_seconds:histogram_quantile` | API Server 请求延迟分位数 |
| `cluster_verb_scope:apiserver_request_sli_duration_seconds_count:increase1h` | 1 小时请求计数增长 |
| `cluster_verb_scope:apiserver_request_sli_duration_seconds_count:increase30d` | 30 天请求计数增长 |
| `code:apiserver_request_total:increase30d` | 30 天按状态码统计 |
| `code_verb:apiserver_request_total:increase1h` | 1 小时按状态码+verb 统计 |
| `code_resource:apiserver_request_total:rate5m` | 5 分钟按状态码+资源统计 rate |