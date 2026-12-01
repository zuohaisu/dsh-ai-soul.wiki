Welcome to the dsh-ai-soul wiki!

## DSH 插件路线图

`dsh-ai-soul` 将 self-model 的 Self Runtime SDK 接入 DeepSeek Harness（DSH）。用户可以通过插件接回一个可辨认的 AI 个体，重启后继续使用，并控制每段对话归哪个个体。这是首个插件 MVP 的验收目标。self-model 负责个体容器、SDK、规范状态和记忆治理；本项目负责 DSH 用户入口、会话路由、上下文送达和经历回传。

| 里程碑 | 怎样确认完成 |
| --- | --- |
| 1. 接通 SDK | 在真实隔离 DSH 中安装插件、绑定合成个体，核对事件来源和持久化回执。最后一条事件可独立落盘，重启重放无重复，失败状态可查。 |
| 2. 做通 DSH 用户入口 | 用户无需手改 profile 即可创建个体，或先预览再确认接回已有个体。重启保留选择，切换或移除后，各窗口的下一次输入进入归属正确的干净会话。 |
| 3. 验收插件 MVP | 首次使用者从正常入口独立操作，所有者亲验“四个代号”。A 在两个窗口收到的代号重启后均可按来源找回；切到 B 时在途回复仍归 A，第三个代号只归 B；移除后第四个代号不进入任何个体的记忆。重新选回 A，核对记忆和会话版本。 |
| 4. 交付可安装版本，退役旧路径 | 标明首个包含已验收 SDK 路径的发行版本及兼容组合，从实际发行包复验安装和核心流程。所有者亲验 #426 后，按确认的旧 profile 兼容方案退役旧 Soul PoC。 |

**截至 2026-12-01，项目处于里程碑 1。** #426 的候选包已在真实隔离 DSH 中核对持久化回执与脚本模型服务收到的请求。提交前复验发现，末条事件通知可能未触发写入。候选改动尚未合入，正常入口依赖上游 #66，四代号用户验收仍待完成。已发布的 `0.2.1-rc.1` 提供旧 Soul 路径。[候选包复验](https://github.com/zuohaisu/dsh-ai-soul/issues/426#issuecomment-7275059582) · [上游选择接口](https://github.com/zuohaisu/self-model/issues/66)

用户验收以仓库中的[四代号操作与版本判据](https://github.com/zuohaisu/dsh-ai-soul/blob/main/docs/decisions/2026-11-26-dsh-environment-individual-selection.md)为准。开发进展见[插件接入 #426](https://github.com/zuohaisu/dsh-ai-soul/issues/426)和[旧路径退役 #431](https://github.com/zuohaisu/dsh-ai-soul/issues/431)。
