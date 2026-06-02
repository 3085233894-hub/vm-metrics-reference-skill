# Node/宿主机指标

**来源**: node_exporter
**标签**: `node`, `instance`, `device`(磁盘/网卡), `fstype`(文件系统类型), `mountpoint`(挂载点), `cpu`(CPU 编号)

## CPU

| 指标 | 类型 | 说明 |
|------|------|------|
| `node_cpu_seconds_total` | Counter | CPU 各模式时间 (mode: idle/user/system/iowait/irq/softirq/steal/nice/guest) |
| `node_cpu_frequency_max_hertz` | Gauge | CPU 最大频率 |
| `node_cpu_frequency_min_hertz` | Gauge | CPU 最小频率 |
| `node_cpu_scaling_frequency_hertz` | Gauge | CPU 当前频率 |
| `node_cpu_scaling_frequency_max_hertz` | Gauge | CPU 可调节最大值 |
| `node_cpu_scaling_frequency_min_hertz` | Gauge | CPU 可调节最小值 |
| `node_cpu_scaling_governor` | Gauge | CPU 频率调节策略 |
| `node_cpu_core_throttles_total` | Counter | CPU Core 节流次数 |
| `node_cpu_package_throttles_total` | Counter | CPU Package 节流次数 |
| `node_cpu_guest_seconds_total` | Counter | Guest OS CPU 时间 |
| `machine_cpu_cores` | Gauge | 物理 CPU 逻辑核数 |
| `machine_cpu_physical_cores` | Gauge | 物理 CPU 物理核数 |
| `machine_cpu_sockets` | Gauge | 物理 CPU 插槽数 |

## 内存

| 指标 | 类型 | 说明 |
|------|------|------|
| `node_memory_MemTotal_bytes` | Gauge | 总内存 |
| `node_memory_MemFree_bytes` | Gauge | 空闲内存 |
| `node_memory_MemAvailable_bytes` | Gauge | 可用内存 (含可回收) |
| `node_memory_Buffers_bytes` | Gauge | 缓冲区内存 |
| `node_memory_Cached_bytes` | Gauge | 缓存内存 |
| `node_memory_SwapTotal_bytes` | Gauge | Swap 总量 |
| `node_memory_SwapFree_bytes` | Gauge | Swap 空闲量 |
| `node_memory_SwapCached_bytes` | Gauge | Swap 缓存 |
| `node_memory_Active_bytes` | Gauge | 活跃内存 |
| `node_memory_Active_anon_bytes` | Gauge | 活跃匿名页 |
| `node_memory_Active_file_bytes` | Gauge | 活跃文件页 |
| `node_memory_Inactive_bytes` | Gauge | 不活跃内存 |
| `node_memory_Inactive_anon_bytes` | Gauge | 不活跃匿名页 |
| `node_memory_Inactive_file_bytes` | Gauge | 不活跃文件页 |
| `node_memory_Dirty_bytes` | Gauge | 脏页 |
| `node_memory_Writeback_bytes` | Gauge | 回写页 |
| `node_memory_Slab_bytes` | Gauge | Slab 总量 |
| `node_memory_SReclaimable_bytes` | Gauge | Slab 可回收 |
| `node_memory_SUnreclaim_bytes` | Gauge | Slab 不可回收 |
| `node_memory_KernelStack_bytes` | Gauge | 内核栈 |
| `node_memory_PageTables_bytes` | Gauge | 页表 |
| `node_memory_Mapped_bytes` | Gauge | 映射文件 |
| `node_memory_AnonPages_bytes` | Gauge | 匿名页 |
| `node_memory_AnonHugePages_bytes` | Gauge | 匿名大页 |
| `node_memory_Shmem_bytes` | Gauge | 共享内存 |
| `node_memory_Hugetlb_bytes` | Gauge | 预留大页 |
| `node_memory_HugePages_Total` | Gauge | 大页总数 |
| `node_memory_HugePages_Free` | Gauge | 空闲大页数 |
| `node_memory_Hugepagesize_bytes` | Gauge | 大页大小 |
| `node_memory_HardwareCorrupted_bytes` | Gauge | 硬件损坏内存 |
| `node_memory_NFS_Unstable_bytes` | Gauge | NFS 未刷页 |
| `node_memory_VmallocTotal_bytes` | Gauge | Vmalloc 总量 |
| `node_memory_VmallocUsed_bytes` | Gauge | Vmalloc 已用 |
| `node_memory_CommitLimit_bytes` | Gauge | 提交限制 |
| `node_memory_Committed_AS_bytes` | Gauge | 已提交地址空间 |
| `machine_memory_bytes` | Gauge | 物理机总内存 |
| `machine_swap_bytes` | Gauge | 物理机 Swap 总量 |

## 磁盘 IO

| 指标 | 类型 | 说明 |
|------|------|------|
| `node_disk_info` | Gauge | 磁盘设备信息 |
| `node_disk_io_now` | Gauge | 当前 IO 请求数 |
| `node_disk_io_time_seconds_total` | Counter | IO 花费时间 |
| `node_disk_io_time_weighted_seconds_total` | Counter | IO 加权时间 |
| `node_disk_read_bytes_total` | Counter | 读取字节数 |
| `node_disk_written_bytes_total` | Counter | 写入字节数 |
| `node_disk_reads_completed_total` | Counter | 读完成次数 |
| `node_disk_writes_completed_total` | Counter | 写完成次数 |
| `node_disk_read_time_seconds_total` | Counter | 读时间 |
| `node_disk_write_time_seconds_total` | Counter | 写时间 |
| `node_disk_flush_requests_total` | Counter | 刷新请求总数 |
| `node_disk_discards_completed_total` | Counter | 丢弃完成次数 |
| `node_disk_discarded_sectors_total` | Counter | 丢弃扇区总数 |
| `node_disk_filesystem_info` | Gauge | 文件系统信息 |
| `machine_dimm_count` | Gauge | DIMM 内存条数量 |
| `machine_dimm_capacity_bytes` | Gauge | DIMM 容量 |

## 文件系统

| 指标 | 类型 | 说明 |
|------|------|------|
| `node_filesystem_size_bytes` | Gauge | 文件系统总大小 |
| `node_filesystem_avail_bytes` | Gauge | 可用空间 (非 root 用户) |
| `node_filesystem_free_bytes` | Gauge | 空闲空间 (含保留) |
| `node_filesystem_files` | Gauge | 文件系统 inode 总数 |
| `node_filesystem_files_free` | Gauge | 空闲 inode |
| `node_filesystem_readonly` | Gauge | 只读状态 |
| `node_filesystem_device_error` | Gauge | 文件系统设备错误 |

## 网络

| 指标 | 类型 | 说明 |
|------|------|------|
| `node_network_info` | Gauge | 网卡信息 (address, broadcast, device, duplex, operstate) |
| `node_network_up` | Gauge | 网卡是否 UP |
| `node_network_carrier` | Gauge | 物理链路是否连接 |
| `node_network_carrier_changes_total` | Counter | 物理链路变化次数 |
| `node_network_mtu_bytes` | Gauge | MTU |
| `node_network_speed_bytes` | Gauge | 网卡速度 |
| `node_network_receive_bytes_total` | Counter | 接收字节数 |
| `node_network_transmit_bytes_total` | Counter | 发送字节数 |
| `node_network_receive_packets_total` | Counter | 接收数据包数 |
| `node_network_transmit_packets_total` | Counter | 发送数据包数 |
| `node_network_receive_drop_total` | Counter | 接收丢包数 (关键指标) |
| `node_network_transmit_drop_total` | Counter | 发送丢包数 (关键指标) |
| `node_network_receive_errs_total` | Counter | 接收错误数 |
| `node_network_transmit_errs_total` | Counter | 发送错误数 |
| `node_network_receive_fifo_total` | Counter | 接收 FIFO 溢出 |
| `node_network_transmit_fifo_total` | Counter | 发送 FIFO 溢出 |
| `node_network_receive_frame_total` | Counter | 接收帧错误 |
| `node_network_transmit_colls_total` | Counter | 碰撞次数 |
| `node_network_transmit_carrier_total` | Counter | 发送载波错误 |
| `node_network_transmit_queue_length` | Gauge | 发送队列长度 |

## TCP/UDP/ICMP 网络协议栈

| 指标 | 类型 | 说明 |
|------|------|------|
| `node_netstat_Tcp_CurrEstab` | Gauge | TCP 当前连接数 |
| `node_netstat_Tcp_ActiveOpens` | Counter | TCP 主动打开数 |
| `node_netstat_Tcp_PassiveOpens` | Counter | TCP 被动打开数 |
| `node_netstat_Tcp_InSegs` | Counter | TCP 接收报文数 |
| `node_netstat_Tcp_OutSegs` | Counter | TCP 发送报文数 |
| `node_netstat_Tcp_RetransSegs` | Counter | TCP 重传报文数 (关键指标) |
| `node_netstat_Tcp_InErrs` | Counter | TCP 接收错误 |
| `node_netstat_Tcp_OutRsts` | Counter | TCP 发送 RST |
| `node_netstat_TcpExt_TCPSynRetrans` | Counter | TCP SYN 重传 |
| `node_netstat_TcpExt_TCPTimeouts` | Counter | TCP 超时 |
| `node_netstat_TcpExt_ListenDrops` | Counter | TCP Listen 丢弃 |
| `node_netstat_TcpExt_ListenOverflows` | Counter | TCP Listen 溢出 |
| `node_netstat_TcpExt_SyncookiesSent` | Counter | SYN Cookie 发送 |
| `node_netstat_TcpExt_SyncookiesRecv` | Counter | SYN Cookie 接收 |
| `node_netstat_TcpExt_SyncookiesFailed` | Counter | SYN Cookie 失败 |
| `node_netstat_Udp_InDatagrams` | Counter | UDP 接收 |
| `node_netstat_Udp_OutDatagrams` | Counter | UDP 发送 |
| `node_netstat_Udp_NoPorts` | Counter | UDP 无端口 |
| `node_netstat_Udp_InErrors` | Counter | UDP 接收错误 |
| `node_netstat_Icmp_InMsgs` | Counter | ICMP 接收消息 |
| `node_netstat_Icmp_OutMsgs` | Counter | ICMP 发送消息 |
| `node_netstat_Icmp_InErrors` | Counter | ICMP 接收错误 |
| `node_netstat_Ip_Forwarding` | Gauge | IP 转发状态 |

## 连接跟踪

| 指标 | 类型 | 说明 |
|------|------|------|
| `node_nf_conntrack_entries` | Gauge | 连接跟踪条目数 |
| `node_nf_conntrack_entries_limit` | Gauge | 连接跟踪表大小限制 |
| `node_nf_conntrack_stat_found` | Counter | 连接跟踪查找命中 |
| `node_nf_conntrack_stat_insert` | Counter | 连接跟踪插入 |
| `node_nf_conntrack_stat_insert_failed` | Counter | 连接跟踪插入失败 |
| `node_nf_conntrack_stat_drop` | Counter | 连接跟踪丢弃 (关键) |
| `node_nf_conntrack_stat_invalid` | Counter | 连接跟踪无效包 |
| `node_nf_conntrack_stat_early_drop` | Counter | 连接跟踪提前丢弃 |
| `node_nf_conntrack_stat_ignore` | Counter | 连接跟踪忽略 |
| `node_nf_conntrack_stat_search_restart` | Counter | 连接跟踪搜索重启 |

## 负载

| 指标 | 类型 | 说明 |
|------|------|------|
| `node_load1` | Gauge | 1 分钟平均负载 |
| `node_load5` | Gauge | 5 分钟平均负载 |
| `node_load15` | Gauge | 15 分钟平均负载 |

## 进程 / 上下文 / 中断

| 指标 | 类型 | 说明 |
|------|------|------|
| `node_procs_running` | Gauge | 运行中进程数 |
| `node_procs_blocked` | Gauge | 阻塞进程数 |
| `node_context_switches_total` | Counter | 上下文切换次数 |
| `node_intr_total` | Counter | 中断次数 |
| `node_forks_total` | Counter | fork 调用次数 |
| `node_processes_pids` | Gauge | 当前 PID 数 |
| `node_processes_max_processes` | Gauge | PID 上限 |
| `node_filefd_allocated` | Gauge | 已分配文件描述符 |
| `node_filefd_maximum` | Gauge | 文件描述符上限 |
| `node_sockstat_sockets_used` | Gauge | 已使用 socket 数 |

## 时间/时钟

| 指标 | 类型 | 说明 |
|------|------|------|
| `node_time_seconds` | Gauge | 系统时间 |
| `node_time_zone_offset_seconds` | Gauge | 时区偏移 |
| `node_timex_offset_seconds` | Gauge | 时间偏差 |
| `node_timex_sync_status` | Gauge | NTP 同步状态 (1=同步) |
| `node_timex_maxerror_seconds` | Gauge | 最大误差 |
| `node_time_clocksource_current_info` | Gauge | 当前时钟源 |
| `node_boot_time_seconds` | Gauge | 系统启动时间 |

## 硬件信息

| 指标 | 类型 | 说明 |
|------|------|------|
| `node_dmi_info` | Gauge | DMI 信息 (bios, board, chassis, system, vendor 等标签) |
| `machine_nvm_capacity` | Gauge | NVM (NVMe) 容量 |
| `machine_nvm_avg_power_budget_watts` | Gauge | NVM 平均功耗预算 |
| `node_nvme_info` | Gauge | NVMe 设备信息 |
| `node_power_supply_info` | Gauge | 电源信息 |
| `node_power_supply_online` | Gauge | 电源是否在线 |
| `node_cooling_device_cur_state` | Gauge | 冷却设备当前状态 |
| `node_cooling_device_max_state` | Gauge | 冷却设备最大状态 |
| `node_thermal_zone_temp` | Gauge | 温度区温度 |
| `node_edac_correctable_errors_total` | Counter | EDAC 可纠正内存错误 |
| `node_edac_uncorrectable_errors_total` | Counter | EDAC 不可纠正内存错误 |

## VM 统计

| 指标 | 类型 | 说明 |
|------|------|------|
| `node_vmstat_oom_kill` | Counter | OOM Kill 次数 |
| `node_vmstat_pgfault` | Counter | 缺页次数 |
| `node_vmstat_pgmajfault` | Counter | 主要缺页次数 |
| `node_vmstat_pgpgin` | Counter | 从磁盘换入页面 |
| `node_vmstat_pgpgout` | Counter | 换出到磁盘页面 |
| `node_vmstat_pswpin` | Counter | Swap in |
| `node_vmstat_pswpout` | Counter | Swap out |

## Pressure Stall Information (PSI)

| 指标 | 类型 | 说明 |
|------|------|------|
| `node_pressure_cpu_waiting_seconds_total` | Counter | CPU 等待压力 |
| `node_pressure_io_stalled_seconds_total` | Counter | IO 停滞压力 |
| `node_pressure_io_waiting_seconds_total` | Counter | IO 等待压力 |
| `node_pressure_memory_stalled_seconds_total` | Counter | 内存停滞压力 |
| `node_pressure_memory_waiting_seconds_total` | Counter | 内存等待压力 |

## 聚合 Recording Rules (预计算指标)

| 指标 | 说明 |
|------|------|
| `node:node_cpu_utilisation:avg5m` | 节点 CPU 5 分钟平均利用率 |
| `node:node_memory_utilisation:` | 节点内存利用率 |
| `node:node_disk_utilisation:avg_irate` | 节点磁盘利用率 |
| `node:node_net_utilisation:sum_irate` | 节点网络利用率 |
| `node:node_num_cpu:sum` | 节点 CPU 核心数 |
| `node:node_cpu_avail:` | 节点可用 CPU |
| `node:node_memory_avail:` | 节点可用内存 |
| `node:node_filesystem_avail:` | 节点文件系统可用 |
| `node:node_mlu_avail:` | 节点可用 MLU 卡数 (关键) |
| `instance:node_cpu:ratio` | 每实例 CPU 使用率 |
| `instance:node_num_cpu:sum` | 每实例 CPU 核心数 |
| `instance:node_load1_per_cpu:ratio` | 每核 1 分钟负载 |
| `instance:node_memory_utilisation:ratio` | 每实例内存使用率 |
| `instance_device:node_disk_io_time_seconds:rate5m` | 磁盘 IO 时间 5 分钟 rate |
| `count:up0` / `count:up1` | 下线/上线目标计数 |