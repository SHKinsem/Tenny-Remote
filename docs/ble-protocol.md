# Tenny BLE v1 端侧契约

## 接入顺序

1. 扫描 `Tenny-BLE-XXXX`，XXXX 为 BT MAC 末两字节大写十六进制。单连接，启用加密和绑定，Just Works 无 MITM 身份校验，仅限受控调试环境。优先协商 MTU 247，默认 23 也能传完整遥控和遥测。
2. 订阅 SDO 和 TPDO。读 Info、`0x1022.0` CRC32，按 CRC 缓存 `0x1021.0` JSON。分段读取从偏移 0 开始，每次递增实际切片字节数。
3. 先确认急停、故障和接管状态。写 `0x2000.1=1`，收到成功应答后即开始 20 Hz 中立 RPDO1，建议初值 (0,0,90,0)。再写模式。每次进入轮控时第一帧必须 v=w=0。等 TPDO4 确认模式和接管后再允许摇杆输出。
4. 松手持续送中立帧。退出、切后台或切模式先写模式 0 并检查已释放。紧急情况直接写急停，不等待接管。重新连接必须重新接管，禁止重放先前动作。

| GATT | UUID | 操作 |
|---|---|---|
| Service | `b5f90001-7a4c-4e57-9c1d-48a7a3b4c0de` | 主服务 |
| Info | `b5f90005-7a4c-4e57-9c1d-48a7a3b4c0de` | Read |
| SDO | `b5f90006-7a4c-4e57-9c1d-48a7a3b4c0de` | Write 或 Write Without Response，Notify 应答 |
| TPDO | `b5f90008-7a4c-4e57-9c1d-48a7a3b4c0de` | Notify |
| RPDO | `b5f90009-7a4c-4e57-9c1d-48a7a3b4c0de` | Write Without Response 或 Write |

## 对象字典

索引为十六进制，子索引为十进制。所有数值小端，F32 为 IEEE 754，Bool 占 1 字节。

| 索引.子索引 | 名称 | 类型 / 访问 | 取值或单位 |
|---|---|---|---|
| 2000.1 | takeover | U8 RW | 1 请求，0 停机释放 |
| 2000.2 | estop | U8 W | 写 1 锁存并调用全轴急停，无需接管。成功应答仅说明已触发，须读故障位 |
| 2000.3 | clear | U8 W | 写 1。四轴新鲜反馈确认失能，编码器 250 ms 内变化小于 0.5°，双轮失能且各 ≤1 rpm，无其他停机故障 |
| 2000.4 | mode | U8 RW | 0 停机释放，1 双轮，2 腿高，3 RL 保留并拒绝 |
| 2000.5 | home | U8 W | 模式 2 写 1，双腿 CAN 软件回零，需已标定、闭环及限流检查通过 |
| 2000.6 | faults | U16 R / 可映射 TPDO | 同 2200.12 |
| 2000.7 | jump_cmd | U8 W | 1–100% 单次触发，0 清强度。需接管、无急停、模式 3、模型就绪且距上次 ≥2 s。当前全部拒绝 |
| 2100.1–2 | cmd_v, cmd_w | F32 RW / RPDO | 各 −1…1，正 v 前进，正 w 左转 |
| 2100.3 | cmd_h | F32 RW / RPDO | γ 15…175°，模式 2 另受 NVS 软限位约束，默认 35…135° |
| 2100.4 | pitch_trim | F32 RW / RPDO | −5…5°，预留 |
| 2200.1–2 | rpmL, rpmR | F32 R / TPDO1 | 逻辑轮速 rpm |
| 2200.3–6 | uL, gammaL, uR, gammaR | F32 R / TPDO2 | °，按 poseMask 判断有效性 |
| 2200.7–9 | roll, pitch, yaw | F32 R / TPDO3 | °，yaw 为相对航向 |
| 2200.10 | imuValid | Bool R / TPDO3 | 为 0 时隐藏姿态数值 |
| 2200.11 | mode | U8 R / TPDO4 | 同 2000.4 |
| 2200.12 | faults | U16 R / TPDO4 | bit0 蓝牙急停，bit1 全局安全锁（含 bit0），bit2 轮急停未确认，bit3 执行器回滚故障，bit4 映射无效 |
| 2200.13 | freeHeap | U16 R / TPDO4 | 内部 8 位可寻址堆 KiB，不含 PSRAM |
| 2200.14 | poseMask | U8 R / TPDO4 | bit0 左腿已知，bit1 右腿已知 |
| 2200.15–16 | jumpReady, jumpState | Bool, U8 R / TPDO4 | 当前固定 0、0（模型未接入），跳跃按钮保持禁用 |
| 2200.17 | takeover | Bool R / TPDO4 | 失去接管时复位 UI 和摇杆 |
| 2300.1–2 | runCurrentMa, homeCurrentMa | U16 R | mA，只读，改参沿用 3D 控制台 |

## 帧与错误

- SDO 头为 `seq:u8 cmd:u8 index:u16 sub:u8 len:u8`，随后 len 字节。读 40→43，分段读 41（offset:u32）→42（total:u32 + 切片），写 23→60（读回值或空），错误 80 + abort:u32。以上指令码为十六进制。按 seq 关联应答。急停示例为 `01 23 00 20 02 01 01`。
- `0x08000022` 表示状态拒绝。跳跃依次检查 takeover、faults、mode、jumpReady、冷却。越界为 `0x06090030`，长度错误为 `0x06070010`。不要自动重试动作。
- RPDO1 固定 18 字节，`01 seq:u8 v:f32 w:f32 h:f32 trim:f32`。中立示例为 `01 00 00 00 00 00 00 00 00 00 00 00 B4 42 00 00 00 00`。只有完整有效帧续租并驱动执行，单项 SDO 写、空心跳及无效帧均不续租。序号逐帧加一，回绕到 0，库只统计跳号。
- TPDO 头为 `pdo:u8 seq:u8 millis低16位:u16`，后接表中同组字段，按子索引升序，无填充。四组均默认 100 ms，含头分别为 12、20、17、13 字节。
- 轮控采用 (v−w, v+w) 除以 max(1, |v|+|w|)，乘两轮配置与 30 rpm 的最小值。每秒最大变化 60 rpm，单帧最多 3 rpm。断连事件或 500 ms 租期届满走 1 kHz 停机路径，绕过斜坡。无线静默到控制器报告断连有延迟，仍由本地租期兜底。
- 腿高保持各腿 u，首帧只记 h，后续偏差 ≥0.5° 时按 12°/s 启动双腿定位。动作期间继续发送帧保持租期，到位后再接收新目标。回零结束后重新记录首个 h。超出软件限位停机释放。
- 后续策略通过 `remote::policyCommandSnapshot()` 读取一致快照。仅在 valid 且 jumpStrength 非零时消费未处理的 jumpSeq。释放、断连和急停后无有效请求。

## 构建与联调

在应用仓同级检出 `SHKinsem/esp-ble-link` 的 `094e74203e2e3b42e374afec3bcc8c580957f9eb`（PR #4），保留其余现有同级依赖。PlatformIO 锁定 NimBLE-Arduino 1.4.3。CMake 检出该依赖后会注册 ble_tests。串口执行 `ble status` 读取连接、RPDO 速率、内部堆当前和最低值。实板验收需确认 Wi-Fi AP_STA 并发下的最低堆、轮控和 IMU 周期、断链停机及 OTA 互锁，再开放运动测试。

### 云端构建记录

基线 949887c，ESP32-S3 Arduino 2.0.11。相同裁剪选项下，对照版本仅链接已有功能，静态 RAM 124396 B，Flash 1537725 B。完整接入后分别为 138212 B（42.2%，+13816 B）与 1720773 B（26.3%，+183048 B）。RMT IRAM 审计通过。

链接图中主 DRAM 段从 `_heap_start=0x3fcbc718` 到段尾 `0x3fcdc700` 约剩 128 KiB。若轮、腿、IMU、CAN 各 6 KiB、策略 8 KiB、NimBLE 主机 4 KiB 的任务栈均从此段分配，约剩 92 KiB。还需扣除 Wi-Fi、蓝牙控制器、对象字典、系统任务及其他运行时分配，实际分区和 PSRAM 分流会影响结果。该预算无法保证实板最低堆或 OTA 可用空间。
