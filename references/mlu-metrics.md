# MLU 加速卡指标 (寒武纪 MLU)

**来源**: MLU Exporter (寒武纪自定义采集器)
**标签**: `node`, `instance`, `model`(卡型号), `mlu`(卡序号), `uuid`(卡UUID), `sn`(序列号), `chassis_sn`(机箱序列号)

## 使用率与算力

| 指标 | 类型 | 说明 |
|------|------|------|
| `mlu_utilization` | Gauge | MLU 卡总体使用率 (百分比) |
| `mlu_core_utilization` | Gauge | MLU Core 利用率 |
| `mlu_tiny_core_utilization` | Gauge | Tiny Core 利用率 |
| `mlu_tensor_util` | Gauge | Tensor 单元利用率 |
| `mlu_activity` | Gauge | MLU 活动状态 |
| `mlu_image_codec_utilization` | Gauge | 图像编解码器利用率 |
| `mlu_video_codec_utilization` | Gauge | 视频编解码器利用率 |
| `mlu_video_decoder_utilization` | Gauge | 视频解码器利用率 |
| `mlu_chip_cpu_utilization` | Gauge | MLU 芯片内置 CPU 使用率 |
| `mlu_chip_cpu_user/sys/si/hi/nice` | Gauge | MLU 芯片 CPU user/system/softirq/hardirq/nice 时间 |

## 显存

| 指标 | 类型 | 说明 |
|------|------|------|
| `mlu_memory_total` | Gauge | 显存总量 (Bytes) |
| `mlu_memory_used` | Gauge | 已用显存 (Bytes) |
| `mlu_memory_free` | Gauge | 空闲显存 (Bytes) |
| `mlu_memory_reserved` | Gauge | 预留显存 (Bytes) |
| `mlu_memory_utilization` | Gauge | 显存使用率 (百分比) |
| `mlu_memory_current` | Gauge | 显存电流 |
| `mlu_memory_voltage` | Gauge | 显存电压 |
| `mlu_memory_temperature` | Gauge | 显存温度 |
| `mlu_bar4_memory_total/used/free` | Gauge | BAR4 内存 (用于 PCIe 通信) |
| `mlu_virtual_memory_total/used/free` | Gauge | 虚拟显存 |
| `mlu_virtual_mode` | Gauge | 虚拟模式状态 |
| `mlu_allocated` | Gauge | 已分配的 MLU 数量 (针对某个容器) |

## 温度与功耗

| 指标 | 类型 | 说明 |
|------|------|------|
| `mlu_temperature` | Gauge | MLU 卡温度 (摄氏度) |
| `mlu_chip_temperature` | Gauge | 芯片温度 |
| `mlu_cluster_temperature` | Gauge | 集群温度 |
| `mlu_power_usage` | Gauge | 当前功耗 (Watts) |
| `mlu_power_current_limit` | Gauge | 当前功耗限制 |
| `mlu_power_default_limit` | Gauge | 默认功耗限制 |
| `mlu_power_max_limit` | Gauge | 最大功耗限制 |
| `mlu_power_min_limit` | Gauge | 最小功耗限制 |
| `mlu_fan_speed` | Gauge | 风扇转速 |
| `mlu_over_temp_power_off_threshold` | Gauge | 超温关机阈值 |
| `mlu_over_temp_power_off_total` | Counter | 超温关机次数 |
| `mlu_over_temp_under_clock_threshold` | Gauge | 超温降频阈值 |
| `mlu_over_temp_under_clock_total` | Counter | 超温降频次数 |
| `mlu_thermal_slow_down` | Gauge | 温度降频状态 |

## 频率

| 指标 | 类型 | 说明 |
|------|------|------|
| `mlu_frequency` | Gauge | 当前运行频率 (MHz) |
| `mlu_default_frequency` | Gauge | 默认频率 |
| `mlu_frequency_status` | Gauge | 频率状态 |
| `mlu_ddr_frequency` | Gauge | DDR 内存频率 |
| `mlu_ddr_band_width` | Gauge | DDR 带宽 |
| `mlu_ddr_data_width` | Gauge | DDR 数据位宽 |

## 电气特性

| 指标 | 类型 | 说明 |
|------|------|------|
| `mlu_core_current` | Gauge | Core 电流 |
| `mlu_core_voltage` | Gauge | Core 电压 |
| `mlu_soc_current` | Gauge | SoC 电流 |
| `mlu_soc_voltage` | Gauge | SoC 电压 |

## ECC 与错误

| 指标 | 类型 | 说明 |
|------|------|------|
| `mlu_ecc_current_mode` | Gauge | 当前 ECC 模式 |
| `mlu_ecc_pending_mode` | Gauge | 待生效 ECC 模式 |
| `mlu_ecc_error_total` | Gauge | ECC 错误总数 |
| `mlu_ecc_corrected_error_total` | Gauge | 已纠正 ECC 错误总数 |
| `mlu_ecc_uncorrected_error_total` | Gauge | 不可纠正 ECC 错误总数 |
| `mlu_ecc_address_forbidden_error_total` | Gauge | 地址禁止错误总数 |
| `mlu_ecc_multiple_error_total` | Gauge | 多重 ECC 错误总数 |
| `mlu_ecc_multiple_one_error_total` | Gauge | 多重单比特错误总数 |
| `mlu_ecc_multiple_multiple_error_total` | Gauge | 多重多比特错误总数 |
| `mlu_ecc_one_bit_error_total` | Gauge | 单比特错误 |
| `mlu_dram_ecc_sbe_count` | Gauge | DRAM ECC 单比特错误计数 |
| `mlu_dram_ecc_dbe_count` | Gauge | DRAM ECC 双比特错误计数 |
| `mlu_aggr_dram_ecc_sbe_count` | Gauge | 聚合 DRAM ECC 单比特错误 |
| `mlu_aggr_dram_ecc_dbe_count` | Gauge | 聚合 DRAM ECC 双比特错误 |
| `mlu_sram_ecc_sbe_count` | Gauge | SRAM ECC 单比特错误 |
| `mlu_sram_ecc_dbe_count` | Gauge | SRAM ECC 双比特错误 |
| `mlu_sram_ecc_parity_count` | Gauge | SRAM ECC 奇偶校验错误 |
| `mlu_aggr_sram_ecc_sbe_count` | Gauge | 聚合 SRAM ECC 单比特错误 |
| `mlu_aggr_sram_ecc_dbe_count` | Gauge | 聚合 SRAM ECC 双比特错误 |
| `mlu_aggr_sram_ecc_parity_count` | Gauge | 聚合 SRAM ECC 奇偶校验错误 |
| `mlu_aggr_sram_ecc_threshold_exceed` | Gauge | SRAM ECC 超过阈值 |
| `mlu_parity_error` | Gauge | 奇偶校验错误 |
| `mlu_d2d_crc_error_total` | Counter | D2D CRC 错误总数 |
| `mlu_d2d_crc_error_overflow_total` | Counter | D2D CRC 错误溢出 |

## 退役页

| 指标 | 类型 | 说明 |
|------|------|------|
| `mlu_single_bit_retired_page_count` | Gauge | 单比特退役页数 |
| `mlu_double_bit_retired_page_count` | Gauge | 双比特退役页数 |
| `mlu_retired_pages_operation_status` | Gauge | 退役页操作状态 |
| `mlu_repair_failure` | Gauge | 修复失败页面数 |
| `mlu_repair_pending` | Gauge | 待修复页面数 |
| `mlu_repair_retire_pending` | Gauge | 待退役页面数 |

## PCIe

| 指标 | 类型 | 说明 |
|------|------|------|
| `mlu_pcie_info` | Gauge | PCIe 设备信息 (含 slot/id/subsystem 等标签) |
| `mlu_pcie_current_speed` | Gauge | 当前 PCIe 速度 |
| `mlu_pcie_current_width` | Gauge | 当前 PCIe 通道宽度 |
| `mlu_pcie_max_speed` | Gauge | 最大 PCIe 速度 |
| `mlu_pcie_max_width` | Gauge | 最大 PCIe 通道宽度 |
| `mlu_pcie_read_throughput` | Gauge | PCIe 读吞吐量 |
| `mlu_pcie_write_throughput` | Gauge | PCIe 写吞吐量 |
| `mlu_pcie_replay_count` | Gauge | PCIe 重放次数 |

## MLU-Link (卡间互联)

| 指标 | 类型 | 说明 |
|------|------|------|
| `mlu_mlulink_status` | Gauge | MLU-Link 链路状态 |
| `mlu_mlulink_speed` | Gauge | MLU-Link 速度 |
| `mlu_mlulink_speed_format` | Gauge | 速度格式 |
| `mlu_mlulink_port_number` | Gauge | 端口号 |
| `mlu_mlulink_port_mode` | Gauge | 端口模式 |
| `mlu_mlulink_version` | Gauge | MLU-Link 版本 |
| `mlu_mlulink_cable_status` | Gauge | 线缆状态 |
| `mlu_mlulink_connect_type` | Gauge | 连接类型 |
| `mlu_mlulink_inbound_state` | Gauge | 入方向状态 |
| `mlu_mlulink_outbound_state` | Gauge | 出方向状态 |
| `mlu_mlulink_serdes_status` | Gauge | SerDes 状态 |
| `mlu_mlulink_interlaken_serdes_capability` | Gauge | Interlaken SerDes 能力 |
| `mlu_mlulink_p2p_transfer_capability` | Gauge | P2P 传输能力 |
| `mlu_mlulink_remote_info` | Gauge | 远程端信息 |
| `mlu_mlulink_illegal_access` | Gauge | 非法访问计数 |
| `mlu_mlulink_link_down_total` | Counter | 链路断开总次数 |
| `mlu_mlulink_optical_status` | Gauge | 光模块状态 |
| **MLU-Link 错误/传输统计** | | |
| `mlu_mlulink_cntr_read_byte_total` | Counter | 读字节总数 |
| `mlu_mlulink_cntr_write_byte_total` | Counter | 写字节总数 |
| `mlu_mlulink_cntr_read_package_total` | Counter | 读包总数 |
| `mlu_mlulink_cntr_write_package_total` | Counter | 写包总数 |
| `mlu_mlulink_cntr_cnp_package_total` | Counter | CNP 包总数 |
| `mlu_mlulink_cntr_pfc_package_total` | Counter | PFC 包总数 |
| `mlu_mlulink_rx_bad_fcs_packet_total` | Counter | 接收 FCS 坏包数 |
| `mlu_mlulink_tx_bad_fcs_packet_total` | Counter | 发送 FCS 坏包数 |
| `mlu_mlulink_err_crc24_total` | Counter | CRC24 错误 |
| `mlu_mlulink_err_crc32_total` | Counter | CRC32 错误 |
| `mlu_mlulink_err_corrected_total` | Counter | 已纠正错误 |
| `mlu_mlulink_err_uncorrected_total` | Counter | 不可纠正错误 |
| `mlu_mlulink_err_ecc_double_total` | Counter | ECC 双比特错误 |
| `mlu_mlulink_err_fatal_total` | Counter | 致命错误 |
| `mlu_mlulink_err_replay_total` | Counter | 重放次数 |
| `mlu_mlulink_err_replay_fail_total` | Counter | 重放失败次数 |

## XID 错误

| 指标 | 类型 | 说明 |
|------|------|------|
| `mlu_xid_error` | Gauge | 最新 XID 错误码 (含 xid、timestamp 等标签) |
| `mlu_xid_error_count` | Gauge | XID 错误累计次数 |
| `mlu_last_xid_error` | Gauge | 最后一次 XID 错误 |
| `mlu:mlu_xid_and_pod_info` | Gauge | XID 错误与 Pod 关联信息 |

## 版本与驱动

| 指标 | 类型 | 说明 |
|------|------|------|
| `mlu_version` | Gauge | MLU 驱动 / 固件版本号 |
| `mlu_driver_state` | Gauge | 驱动状态 |
| `mlu_compute_mode` | Gauge | 计算模式 |
| `mlu_health` | Gauge | 健康状态 (1=正常, 0=异常) |
| `mlu_heartbeat_count` | Gauge | 心跳计数 |
| `mlu_numa_node_id` | Gauge | NUMA 节点归属 |
| `mlu_address_swaps_correct_count` | Gauge | 地址交换正确次数 |
| `mlu_address_swaps_uncorrect_count` | Gauge | 地址交换错误次数 |
| `mlu_address_swaps_max` | Gauge | 最大地址交换数 |
| `mlu_address_swaps_none` | Gauge | 无地址交换 |
| `mlu_address_swaps_partial` | Gauge | 部分地址交换 |

## 容器关联

| 指标 | 类型 | 说明 |
|------|------|------|
| `mlu_container` | Gauge | 容器名-MLU UUID 映射关系 |

## 聚合查询指标

| 指标 | 类型 | 说明 |
|------|------|------|
| `mlu:card_count` | Gauge | 集群 MLU 卡总数 (按节点/model汇总) |
| `cnops_node_mlu_total` | Gauge | 每个节点 MLU 卡总数 (cnops 自定义) |

## 常见查询示例

```promql
# 所有 MLU 使用率
mlu_utilization

# 按节点汇总 MLU 使用率
avg(mlu_utilization) by (node)

# MLU 显存使用率
mlu_memory_utilization

# MLU 卡温度
mlu_temperature > 80

# MLU 功耗 (按节点汇总)
sum(mlu_power_usage) by (node)

# 检测不健康的 MLU
mlu_health == 0

# 检测有 XID 错误的 MLU
mlu_xid_error_count > 0

# 查看 XID 错误详情 (含 Pod 信息)
mlu:mlu_xid_and_pod_info

# MLU-Link 链路断开的卡
mlu_mlulink_link_down_total > 0

# 显存使用率 > 90% 的 MLU
mlu_memory_utilization > 90
```