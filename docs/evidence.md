# 实测证据

2026 年 11 月 30 日的四配置对照以单张昇腾 910B2 运行 Qwen2.5-3B-Instruct（BF16）。原实验使用 vLLM 0.23.0 和 vLLM-Ascend，启用 eager 模式，通过 Direct I/O 读取 Longhorn ext4。每轮续接 8 条 ShareGPT 会话，各生成 16 个 token，合计回载 576 MiB。四种配置使用同一请求计划及 378 MiB 主机缓冲预算，每配置计时六轮。

| 配置 | 低回载量首 token P95 | 高回载量首 token P95 | 生成吞吐 |
| --- | ---: | ---: | ---: |
| FIFO，固定 2 页 | 1,678.01 ms | 1,610.94 ms | 44.43 token/s |
| SuperLoad，固定 2 页 | 563.46 ms | 1,604.67 ms | 47.23 token/s |
| SuperLoad，固定 8 页 | 585.20 ms | 1,379.53 ms | 52.07 token/s |
| SuperLoad，变块 2/8/28 页 | 523.45 ms | 1,609.10 ms | 49.59 token/s |

低回载量组为 9–27 MiB，高回载量组为 144–180 MiB。192 个计时请求的输出 token 序列与完整 prefill 一致。相比固定 8 页，变块配置的低回载量首 token P95 降低 10.6%，高回载量首 token P95 增加 16.6%，生成吞吐下降 4.8%。

上述数据来自研究仓库的 `eeecf7c9986e539863f931826b26d64b5b4b603a`，测量使用显式 vLLM KV 连接器入口。原报告提供逐轮结果、测量附件、复算与复跑命令。附件 SHA-256 为 `875c17fe5f9c710521de96f675059577bac8527dd1f14c8b490eba1206ece96a`。 [四配置实测报告与原件](https://github.com/KimmoZAG/SuperLoad/tree/eeecf7c9986e539863f931826b26d64b5b4b603a/report/results/vllm-variable-2026-11-30)

前一批 FIFO 与 SuperLoad 对照公布了 vLLM `0fc695f`、vLLM-Ascend `5cb98caaa`、CANN 9.1.0 及封存原件。 [初始固定块对照](https://github.com/KimmoZAG/SuperLoad/releases/tag/results-vllm-ascend-910b2-2026-11-29)
