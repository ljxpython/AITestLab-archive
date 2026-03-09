# legacy-aitestlab 归档说明

该目录用于存放 `AITestLab` 在本次 `apps/*` 重组之前的历史代码。

当前阶段：

- 只创建归档位置
- 不立即移动旧代码

这样做的原因：

- 先完成四部分新结构落位
- 先验证新结构可独立运行
- 再决定旧代码如何归档，避免过早移动导致回退困难

计划中的归档前置条件：

- `apps/platform-api` 可独立运行
- `apps/platform-web` 可独立运行
- `apps/runtime-service` 可独立运行
- `apps/runtime-web` 可独立运行
- 平台与 runtime 联调通过
