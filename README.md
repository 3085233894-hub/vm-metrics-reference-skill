# vm-metrics-reference-skill

Claude Code skill for querying and understanding metrics from VictoriaMetrics instances.

## Overview

This skill provides a comprehensive reference manual for 800+ metrics across a Kubernetes cluster, documented in 14 categorized reference files. It helps answer questions like:

- "What does this metric mean?"
- "How do I query MLU utilization?"
- "What Kubernetes metrics are available?"
- "What node_exporter metrics should I monitor?"

## Metric Categories

| Category | Prefix | Count | Reference |
|----------|--------|-------|-----------|
| MLU Accelerator | `mlu_*` | ~100+ | [mlu-metrics.md](references/mlu-metrics.md) |
| Kubernetes Resources | `kube_*` | ~200+ | [kubernetes-metrics.md](references/kubernetes-metrics.md) |
| Container (cAdvisor) | `container_*` | ~50+ | [container-metrics.md](references/container-metrics.md) |
| Node/Host (node_exporter) | `node_*` | ~160+ | [node-metrics.md](references/node-metrics.md) |
| K8s API Server | `apiserver_*` | ~100+ | [apiserver-metrics.md](references/apiserver-metrics.md) |
| etcd | `etcd_*` | ~100+ | [etcd-metrics.md](references/etcd-metrics.md) |
| Kubelet | `kubelet_*` | ~70+ | [kubelet-metrics.md](references/kubelet-metrics.md) |
| Scheduler & CoreDNS | `scheduler_*`, `coredns_*` | ~50+ | [scheduler-metrics.md](references/scheduler-metrics.md) |
| NGINX Ingress | `nginx_ingress_*` | ~40+ | [nginx-ingress-metrics.md](references/nginx-ingress-metrics.md) |
| AlertManager & Blackbox | `alertmanager_*`, `probe_*` | ~55+ | [alertmanager-metrics.md](references/alertmanager-metrics.md) |
| VictoriaMetrics Internal | `vm_*` | ~180+ | [vm-metrics.md](references/vm-metrics.md) |
| Application & CAM | `application_*`, `cam_*` | ~15+ | [application-metrics.md](references/application-metrics.md) |
| Scrape & Go Runtime | `scrape_*`, `go_*` | ~90+ | [scrape-metrics.md](references/scrape-metrics.md) |
| Other K8s Components | `workqueue_*`, etc. | ~30+ | [other-k8s-metrics.md](references/other-k8s-metrics.md) |

## Installation

Clone this repository into your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/3085233894-hub/vm-metrics-reference-skill.git \
  ~/.claude/skills/vm-metrics-reference
```

Then restart Claude Code or run `/skills` to verify it's loaded.

## Usage

Once installed, the skill activates automatically when you ask questions like:

- "What does `mlu_temperature` mean?"
- "How to query etcd metrics?"
- "Show me all Kubernetes pod metrics"
- "What are the node_exporter disk metrics?"

Each reference file includes metric names, types (Counter/Gauge/Histogram), descriptions, and key labels.

## File Structure

```
vm-metrics-reference/
├── SKILL.md                          # Skill entry point with overview & query examples
└── references/
    ├── mlu-metrics.md                # Cambricon MLU accelerator metrics
    ├── kubernetes-metrics.md         # kube-state-metrics (Pod, Node, Deployment, etc.)
    ├── container-metrics.md          # cAdvisor container resource metrics
    ├── node-metrics.md               # node_exporter host metrics
    ├── apiserver-metrics.md          # kube-apiserver metrics
    ├── etcd-metrics.md               # etcd database metrics
    ├── kubelet-metrics.md            # kubelet metrics
    ├── scheduler-metrics.md          # kube-scheduler & CoreDNS metrics
    ├── nginx-ingress-metrics.md      # NGINX Ingress Controller metrics
    ├── alertmanager-metrics.md       # AlertManager & Blackbox exporter metrics
    ├── vm-metrics.md                 # VictoriaMetrics internal metrics
    ├── application-metrics.md        # CAM, CNOPS, Jenkins, Bazel metrics
    ├── scrape-metrics.md             # Scrape, Go runtime, process metrics
    └── other-k8s-metrics.md          # WorkQueue, gRPC, HPA, GC, etc.
```

## Reference

See [SKILL.md](SKILL.md) for the full skill definition with PromQL query examples.