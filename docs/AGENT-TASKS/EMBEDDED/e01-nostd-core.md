# E01 · no_std 内核层（25 卡）

逐个检查依赖链上的 crate 能否脱离 `std`。能改的保留原有语义和测试；暂时离不开 `std` 的，记录依赖原因。

## 开始前

[选定起点和提交方式](README.md#开始前) · [任务索引](README.md)
- 环境：rustup target add thumbv7em-none-eabihf thumbv6m-none-eabi riscv32imac-unknown-none-elf；工具链按目标提交的 `Cargo.toml` 和工具链文件选择
- 整体验证：cargo build --workspace 全部通过；`cargo test -p trit-core` 通过数不降

## 相关文件

- `crates/trit-core/src/lib.rs`
- `crates/trit-num/src/lib.rs`
- `crates/trit-codec/src/lib.rs`
- `crates/trit-dot/src/lib.rs`
- `crates/trit-simd/src/lib.rs`
- `crates/trit-mmap/src/lib.rs`

## 注意事项

- 不引入 `alloc` 到 E01 的验收面；不改三值判据；不碰 `crates/trit-core/tests/**` 的期望值

## 卡片

### E01-01 · trit-core：`#![no_std]` 落地与 std 符号清零

- **级别**：A
- **目标**：`trit-core` 去掉 std 依赖后仍通过全部单测；`extern crate alloc` 不出现。
- **验收**：`cargo build -p trit-core --no-default-features --target thumbv7em-none-eabihf` → 期望：退出 0；`nm -u target/thumbv7em-none-eabihf/debug/libtrit_core.rlib | grep -c std` 为 0

### E01-02 · trit-core：`Debug`/`Display` 的最小实现

- **级别**：B
- **目标**：不依赖 std fmt 的 `core::fmt` 实现，打印格式与现有快照逐字节一致。
- **验收**：`cargo test -p trit-core fmt` → 期望：快照测试全过；新增一条 no_std 编译用例

### E01-03 · trit-core：错误类型去 `std::error::Error`

- **级别**：B
- **目标**：`TernaryError` 只实现 `core::fmt::Display`，宿主侧用 feature 补 `Error`。
- **验收**：`cargo build -p trit-core --no-default-features --target thumbv7em-none-eabihf` → 期望：退出 0；默认 feature 下 `cargo test -p trit-core` 通过数不变

### E01-04 · trit-num：`f64` 路径的定点替代评估

- **级别**：A
- **目标**：`impute`/`ols` 里 f64 的最小可用定点替代，误差上界写进文档；不替换默认路径。
- **验收**：`cargo test -p trit-num` + 新增 `fixed_point_bound` 用例 → 期望：通过数不减；误差上界用例给出具体数值而非「约等于」

### E01-05 · trit-num：`libm` 替换 std 数学函数

- **级别**：B
- **目标**：`sqrt/exp/ln` 走 `libm`，no_std 下可编译，结果与 std 版差在 1 ulp 内。
- **验收**：`cargo build -p trit-num --no-default-features --target thumbv7em-none-eabihf` → 期望：退出 0；差分用例报告最大 ulp 差

### E01-06 · trit-codec：`balanced` 编码去分配

- **级别**：A
- **目标**：编码/解码接受 `&[u8]` 切片与输出缓冲，内部零 `Vec`；宿主 API 保留薄封装。
- **验收**：`cargo test -p trit-codec` + `cargo build -p trit-codec --no-default-features --target thumbv7em-none-eabihf` → 期望：通过数不减；`nm` 中无 `alloc` 符号

### E01-07 · trit-codec：CRC-3 表常量化进 `.rodata`

- **级别**：B
- **目标**：CRC-3 查表改为 `const` 表，尺寸与速度读数同时给出。
- **验收**：`cargo test -p trit-codec crc` + `cargo size` → 期望：CRC 用例全过；表尺寸 ≤ 原实现的 1.0×，速度不退化超过 3%

### E01-08 · trit-codec：错误码收敛到 `u8`

- **级别**：B
- **目标**：错误类型压成 `#[repr(u8)]` 枚举，`Result` 尺寸 ≤ 2 字节。
- **验收**：`cargo test -p trit-codec` + 新增 `size_of` 断言 → 期望：通过数不减；`size_of::<Result<(), CodecError>>() <= 2`

### E01-09 · trit-dot：u64 内核去边界检查的证明

- **级别**：A
- **目标**：热路径用 `get_unchecked`，安全性由长度不变量证明并写注释；越界用例仍报错。
- **验收**：`cargo test -p trit-dot` + `cargo miri test -p trit-dot`（若可用） → 期望：通过数不减；Miri 无 UB 报告，或明确记录 Miri 不适用原因

### E01-10 · trit-dot：`bipolar` 零分配化

- **级别**：A
- **目标**：`bipolar` 转换改为切片进切片出，不产生临时 `Vec`。
- **验收**：`cargo test -p trit-dot` + `--no-default-features` 目标构建 → 期望：通过数不减；目标构建退出 0

### E01-11 · trit-simd：标量 fallback 的 cfg 选择

- **级别**：B
- **目标**：无 SIMD 目标自动回落标量实现，运行时分发不引入 std 检测 API。
- **验收**：`cargo test -p trit-simd` + `--target thumbv7em-none-eabihf` 构建 → 期望：两条命令都退出 0；fallback 用例与 SIMD 路径结果一致

### E01-12 · trit-simd：剥离 std-only 的 feature 检测

- **级别**：B
- **目标**：`is_*_feature_detected` 只在宿主 feature 下编译，目标侧走编译期 cfg。
- **验收**：`cargo build -p trit-simd --no-default-features --target thumbv6m-none-eabi` → 期望：退出 0；宿主测试通过数不变

### E01-13 · trit-mmap：文件映射抽象出 `embedded` 后端

- **级别**：A
- **目标**：`mmap` 后端 trait 化，目标侧提供静态缓冲实现，宿主行为不变。
- **验收**：`cargo test -p trit-mmap` + 新增 `static_backend` 用例 → 期望：通过数不减；静态后端用例在目标 triple 下编译通过

### E01-14 · trit-mmap：`recheck` 的页假设显式化

- **级别**：A
- **目标**：把 4 KiB 页假设改成参数，目标侧可传 0 表示无页；文档写明默认为何仍是 4 KiB。
- **验收**：`cargo test -p trit-mmap` → 期望：通过数不减；新增无页用例

### E01-15 · trit-data：`bits` 位平面去 `Vec`

- **级别**：A
- **目标**：位平面容器接受 `&mut [u64]`，不隐式分配；现有 API 保留包装。
- **验收**：`cargo test -p trit-data` → 期望：通过数不减；目标构建退出 0

### E01-16 · trit-float：软浮点下的三值浮点行为

- **级别**：A
- **目标**：软浮点目标下格式转换结果与硬浮点一致（逐位），或给出可复算的差异清单。
- **验收**：`cargo test -p trit-float` + 目标侧 round-trip 用例 → 期望：逐位一致，或差异清单带命令可复算

### E01-17 · panic 策略：`panic=abort` 下的最小 handler

- **级别**：B
- **目标**：提供 `#[panic_handler]` 模板，不依赖 std，触发路径可打印目标名。
- **验收**：`cargo build --target thumbv7em-none-eabihf`（示例 crate） → 期望：退出 0；handler 符号存在且无 std 引用

### E01-18 · 全局分配器：`alloc` 可选 feature 的传播

- **级别**：A
- **目标**：`alloc` 由顶层 feature 控制，关掉时整条依赖图不出现 `alloc` 符号。
- **验收**：`cargo build --no-default-features --target thumbv7em-none-eabihf` → 期望：退出 0；`nm` 中无 `alloc::` 符号

### E01-19 · `serde` 可选化

- **级别**：B
- **目标**：序列化只在 `serde` feature 下编译，默认构建不拉 std。
- **验收**：`cargo build -p trit-data --no-default-features` → 期望：退出 0；feature 打开时测试通过

### E01-20 · `thiserror` → 手写 `Display`

- **级别**：B
- **目标**：去掉 `thiserror` 依赖，错误信息逐字节一致。
- **验收**：`cargo test -p trit-codec` + 错误快照 → 期望：通过数不减；快照逐字节一致

### E01-21 · 单精度替代路径的误差账

- **级别**：B
- **目标**：列出可用 f32 替代的 f64 点，给出误差上界与失效条件。
- **验收**：新增 `docs/` 表格 + 一个误差用例 → 期望：表里每个数都可由用例复算

### E01-22 · 目标 triple 矩阵构建

- **级别**：A
- **目标**：`thumbv6m/thumbv7em/riscv32imac` 三个目标同一条命令全部通过。
- **验收**：`for t in ...; do cargo build --target $t; done` → 期望：三个目标退出码全 0

### E01-23 · no_std 测试策略

- **级别**：A
- **目标**：给出 `defmt-test` 或 `cortex-m-rt` 的最小测试骨架，能在 QEMU 跑通一条断言。
- **验收**：QEMU 启动目标镜像 → 期望：打印 `PASS` 且退出码 0

### E01-24 · 文档：no_std 支持矩阵

- **级别**：C
- **目标**：逐 crate 标注「已 no_std / 需 alloc / 不支持」，附复算命令。
- **验收**：`docs/` 新增矩阵表 → 期望：表内每格有对应命令

### E01-25 · 负结果：哪些 crate 明确不做 no_std

- **级别**：C
- **目标**：把不做的 crate 与原因入册，避免后续重复尝试。
- **验收**：`docs/` 负结果清单 + CHANGELOG 一行 → 期望：每条都有原因与复算命令
