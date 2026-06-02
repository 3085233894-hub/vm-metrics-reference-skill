---
name: vm-metrics-reference
description: "VictoriaMetrics 指标查询参考手册。当用户询问以下内容时使用此skill：'这个指标是什么意思'、'怎么查 MLU 指标'、'有哪些 K8s 指标'、'node_exporter 指标'、'监控指标说明'、'metrics 含义'、'查询什么指标'、'VictoriaMetrics 指标列表'、'vm metrics'"
version: 1.0.0
---

# VictoriaMetrics 指标参考手册

针对 cnops 测试集群 VictoriaMetrics 实例 (`http://cnops.cambricon.com:30902/select/0/vmui/`) 的完整指标参考。

## 如何发现指标

```
# 列出所有指标名称
/api/v1/label/__name__/values

# 查看某个指标的所有标签
/api/v1/labels?match[]={__name__="metric_name"}

# 查看某个标签的所有值
/api/v1/label/<label_name>/values

# 查看指标元数据（如果有 HELP 描述）
/api/v1/metadata
```

使用 vmui 界面时，在查询框输入 `{}` 即可浏览所有可用标签和指标。

## 指标分类总览

该实例共有 **800+** 个指标，分为以下大类：

| 类别 | 前缀/Source | 数量 | 参考文档 |
|------|-------------|------|----------|
| Kubernetes 资源状态 | `kube_*` | ~200+ | [references/kubernetes-metrics.md](references/kubernetes-metrics.md) |
| 容器资源 (cAdvisor) | `container_*` | ~50+ | [references/container-metrics.md](references/container-metrics.md) |
| K8s API Server | `apiserver_*` | ~100+ | [references/apiserver-metrics.md](references/apiserver-metrics.md) |
| etcd 数据库 | `etcd_*` | ~100+ | [references/etcd-metrics.md](references/etcd-metrics.md) |
| Kubelet | `kubelet_*` | ~70+ | [references/kubelet-metrics.md](references/kubelet-metrics.md) |
| K8s Scheduler | `scheduler_*` | ~30+ | [references/scheduler-metrics.md](references/scheduler-metrics.md) |
| CoreDNS | `coredns_*` | ~25+ | [references/coredns-metrics.md](references/coredns-metrics.md) |
| Node/宿主机 | `node_*` | ~160+ | [references/node-metrics.md](references/node-metrics.md) |
| MLU 加速卡 | `mlu_*` | ~100+ | [references/mlu-metrics.md](references/mlu-metrics.md) |
| VictoriaMetrics 内部 | `vm_*`, `vmagent_*`, `vmalert_*` | ~180+ | [references/vm-metrics.md](references/vm-metrics.md) |
| 应用层 | `application_*`, `cam_*`, `cnops_*` | ~15+ | [references/application-metrics.md](references/application-metrics.md) |
| NGINX Ingress | `nginx_ingress_*` | ~40+ | [references/nginx-ingress-metrics.md](references/nginx-ingress-metrics.md) |
| AlertManager | `alertmanager_*` | ~40+ | [references/alertmanager-metrics.md](references/alertmanager-metrics.md) |
| 黑盒探测 | `probe_*`, `blackbox_*` | ~15+ | [references/blackbox-metrics.md](references/blackbox-metrics.md) |
| Go 运行时 | `go_*` | ~80+ | [references/go-runtime-metrics.md](references/go-runtime-metrics.md) |
| Prometheus/抓取 | `scrape_*`, `promhttp_*`, `up` | ~10+ | [references/scrape-metrics.md](references/scrape-metrics.md) |
| 其他 (Workqueue/Taint等) | `workqueue_*`, `volume_*` 等 | ~30+ | [references/other-k8s-metrics.md](references/other-k8s-metrics.md) |

## 常用查询示例

### 集群资源总览
```promql
# CPU 总核数
sum(kube_node_status_capacity{resource="cpu"})

# 内存总量 (GB)
sum(kube_node_status_capacity{resource="memory"}) / 1024 / 1024 / 1024

# 集群 Pod 总数
sum(kube_pod_info)

# 各节点可分配资源
kube_node_status_allocatable{resource="cpu"}
```

### MLU 加速卡
```promql
# MLU 使用率 (按节点)
mlu_utilization

# MLU 显存使用率
mlu_memory_utilization

# MLU 温度
mlu_temperature

# MLU 功耗
mlu_power_usage

# 查看 MLU 健康状态
mlu_health

# 查看 XID 错误
mlu_xid_error_count
```

### Pod/容器资源
```promql
# 按 namespace 统计 CPU 使用
sum(rate(container_cpu_usage_seconds_total{container!=""}[5m])) by (namespace)

# 容器内存使用 (working set)
container_memory_working_set_bytes{container!=""}

# 容器重启次数
kube_pod_container_status_restarts_total
```

### 节点资源
```promql
# CPU 利用率
100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) by (node) * 100)

# 内存可用百分比
(node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100

# 磁盘使用百分比
(1 - node_filesystem_avail_bytes{fstype!=""} / node_filesystem_size_bytes) * 100
```