# trit-embedded-backlog

trit 的嵌入式任务卡（内部件，不并入公开树）。

## 为什么不放在 bfxh/trit

`bfxh/trit` 的 `scripts/privacy_scan.py` 把 `docs/AGENT-TASKS/**` 定为 `task-doc`，
基线是「只减不增」的棘轮：存量冻结，新增一律判红。CI 的 `security gate`、`privacy`、
`docs gates` 三个 job 会同时拦住。改基线或加 `.privacy-scan-ignore` 属于绕过门禁，不做。
所以任务卡放这个私有库，公开库只保留可执行的实现 PR。

## 内容

12 条线 × 25 卡 = 300 卡，见 [`docs/AGENT-TASKS/EMBEDDED/README.md`](docs/AGENT-TASKS/EMBEDDED/README.md)。

| 线 | 主题 |
|---|---|
| E01 | no_std 内核层 |
| E02 | 定点与位平面 |
| E03 | 内存与分配 |
| E04 | 代码体积与链接 |
| E05 | Cortex-M 平台 |
| E06 | RISC-V 裸机 |
| E07 | FPGA 三值接口 |
| E08 | RTOS 集成 |
| E09 | 驱动与外设 |
| E10 | 功耗与能耗 |
| E11 | 工具链与 CI |
| E12 | 验证与对拍 |

## 派发约定

- 起点 SHA：`4616c8a`（2026-12-01 的 `trit` main）；派发前重钉。
- 一卡一 PR，PR 落到 `bfxh/trit`，只带实现、不带卡面。
- 负结果入册 `trit` 的 `docs/` + `CHANGELOG`。
- 卡面本身改动走本库的 PR，不进公开树。

## 来源

由 `d55547c`（原 PR bfxh/trit#1032）整理而来；该 PR 因上述门禁关闭。
