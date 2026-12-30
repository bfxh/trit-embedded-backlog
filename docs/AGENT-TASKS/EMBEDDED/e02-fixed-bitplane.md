# E02 · 定点与位平面（25 卡）

在 32 位 MCU 上比较 `u64` 查表、位平面和 popcount，报告每次 MAC 的周期数、误差界和复测方法。

## 开始前

[选定起点和提交方式](README.md#开始前) · [任务索引](README.md)
- 环境：thumbv7em-none-eabihf（有 DSP）与 thumbv6m-none-eabi（无 DSP）各一块；QEMU 可选
- 整体验证：`cargo test -p trit-dot` 与 `cargo bench -p trit-bench --no-run` 全部通过

## 相关文件

- `crates/trit-dot/src`
- `crates/trit-simd/src/lib.rs`
- `crates/trit-data/src/bits.rs`
- `crates/trit-bench/src/lib.rs`
- `docs/DEVICE-ADAPT.md`

## 注意事项

- 不改三值判据；不用「约」代替读数；不把宿主 x86 的 popcnt 结论搬到 MCU

## 卡片

### E02-01 · u64 tryte 内核的 i16 饱和累加

- **级别**：A
- **目标**：输出累加改 i16 饱和，给出溢出边界与与 i32 版的精度差。
- **验收**：`cargo test -p trit-dot fixed_acc` → 期望：溢出用例可复现；差 ≤ 1 LSB

### E02-02 · 5 trit/byte 在 32 位核上的解包

- **级别**：A
- **目标**：按 32 位字对齐读取，给出每 tryte 周期数。
- **验收**：`cargo test -p trit-codec` + 目标侧 cycle 用例 → 期望：逐 trit 一致；周期数入报告

### E02-03 · 无 POPCNT 的软件 popcount

- **级别**：B
- **目标**：SWAR popcount，与硬件路径一致并给周期比。
- **验收**：`cargo test -p trit-simd popcount` → 期望：结果一致；周期比有数字

### E02-04 · 2-popc vs 3-popc 在小 cache 重测

- **级别**：A
- **目标**：32 KB D-cache 目标上重跑两条路径，给反超点。
- **验收**：`cargo bench -p trit-bench`（目标侧） → 期望：反超行数与区间有数字

### E02-05 · 非对齐访问（M0 不支持）

- **级别**：A
- **目标**：跨字访问改对齐拷贝，M0 上不触发 HardFault。
- **验收**：`cargo build --target thumbv6m-none-eabi` + QEMU → 期望：无 fault；结果与宿主一致

### E02-06 · tryte 打包的字节序约定

- **级别**：B
- **目标**：写清大小端，跨端 round-trip 通过。
- **验收**：`cargo test -p trit-codec endian` → 期望：两端序逐字节一致

### E02-07 · Helium/MVE 的 3-popc 映射

- **级别**：A
- **目标**：M55 上映射到 MVE，给加速比与尺寸代价。
- **验收**：目标侧 benchmark → 期望：两个读数同时给，缺一判负

### E02-08 · RISC-V V 扩展的可行性结论

- **级别**：A
- **目标**：能编就给读数，不能编就给原因与替代路径。
- **验收**：`cargo build --target riscv32imac-unknown-none-elf` + 文档 → 期望：结论二选一且可复算

### E02-09 · 定点 scale 选取与误差界

- **级别**：A
- **目标**：给 scale 规则与端到端误差上界，覆盖 3 个形状。
- **验收**：新增 `accuracy_bound` 用例 → 期望：三个形状各有数值

### E02-10 · 饱和 vs wrapping 的语义

- **级别**：B
- **目标**：定饱和，并用反例证明 wrapping 在何处出错。
- **验收**：`cargo test -p trit-dot saturate` → 期望：反例可复现

### E02-11 · tryte LUT 的 D-cache 行为

- **级别**：B
- **目标**：量命中率与每 MAC stall，给 cache 行影响。
- **验收**：目标侧 cycle 计数 → 期望：命中率与 stall 有数字

### E02-12 · 常量表压缩进 `.rodata`

- **级别**：B
- **目标**：243 项表压到可接受尺寸，给压缩率与解压开销。
- **验收**：`cargo size` + 解压用例 → 期望：两个数同时给

### E02-13 · 位平面转置的 SWAR

- **级别**：A
- **目标**：64 位 SWAR 替代逐位循环，结果逐位一致。
- **验收**：`cargo test -p trit-data transpose` → 期望：逐位一致；周期入报告

### E02-14 · 三值点积的溢出证明

- **级别**：A
- **目标**：给累加上界推导与最大安全 K。
- **验收**：新增 `overflow_bound` 用例 → 期望：K 上界有推导与数值

### E02-15 · 定点 vs f32 精度对拍

- **级别**：B
- **目标**：同输入下差落进文档上界。
- **验收**：`cargo test -p trit-dot accuracy` → 期望：最大差 ≤ 上界

### E02-16 · 每 MAC 周期数（CPI）

- **级别**：B
- **目标**：DWT/SysTick 测 CPI，给测量误差。
- **验收**：目标侧测量程序 → 期望：CPI 与误差有数值

### E02-17 · 中断上下文的内核重入

- **级别**：A
- **目标**：给可重入结论与锁策略。
- **验收**：QEMU 中断注入用例 → 期望：通过或明确拒绝并给原因

### E02-18 · DMA 与内核流水

- **级别**：A
- **目标**：权重搬移与计算重叠，给重叠率与端到端时延。
- **验收**：目标侧时延测量 → 期望：重叠率有数字；与串行版对比

### E02-19 · `trit-dot` benchmark 的 MCU 版

- **级别**：B
- **目标**：迁到目标侧，输出与宿主同字段 JSON。
- **验收**：目标侧运行 benchmark → 期望：JSON 字段一致

### E02-20 · 负结果：MCU 上 tryte 何时不如掩码

- **级别**：B
- **目标**：给反超点与原因（cache/指令集）。
- **验收**：benchmark + 文档 → 期望：反超点有行数与周期

### E02-21 · 位平面 backward 的定点化

- **级别**：A
- **目标**：反向路径定点化，梯度误差落进上界。
- **验收**：`cargo test -p trit-train` 相关用例 → 期望：通过数与误差同时满足

### E02-22 · 量化训练的定点 STE

- **级别**：A
- **目标**：STE 在定点下不失真，给与浮点的收敛差。
- **验收**：训练小用例 + 曲线 → 期望：收敛差有数值

### E02-23 · 定点 softmax/归一化

- **级别**：B
- **目标**：极端输入不溢出，数值稳定。
- **验收**：极端输入用例 → 期望：无 NaN/溢出；差 ≤ 上界

### E02-24 · 端到端 tiny 模型定点推理

- **级别**：A
- **目标**：小模型端到端跑通，输出与宿主差 ≤ 上界。
- **验收**：QEMU/真板运行 → 期望：打印 PASS；最大差有数值

### E02-25 · 文档：定点误差与预算

- **级别**：C
- **目标**：scale、误差、CPI 汇成一张表。
- **验收**：`docs/` 新增表 → 期望：每格有命令
