# Slack 每小时收件箱 Triage（Claude Code Routine）

每小时自动读 Dylan 的 Slack（私信 + @我），按 4 条路由分流成 To-Do，并给「该我回复」的对话**写好 Slack 草稿**（只写草稿，绝不自动发送）。

跑在 Anthropic 云上的 **Routine（定时任务）**里，电脑关了也跑。Routine 复用你 claude.ai 上已连接的 **Slack 连接器**，所以「读消息 / 写草稿」这些能力开箱即用——这是它比手撸 GitHub Action 强的地方（普通 Slack token 复刻不了「写草稿」）。

## 分流路由
| 路由 | 含义 | 动作 |
|---|---|---|
| 🔴 需要我回复 | 有人问我、等我答、且没人替我处理 | **写 Slack 草稿** |
| 🟡 需要我跟进/行动 | 要做事（审批/跟客户/催办/约时间）| 列 To-Do，必要时写催办草稿 |
| 🟢 等待对方 / 已被接手 | 球在别人那、或他人已处理 | 只记录 |
| ⚪ 知会 / 噪音 | 机器人、已闭环、群体讨论 | 过滤 |

## 怎么搭（一次性，约 3 分钟）
> 创建 Routine 必须在网页/桌面端操作（网页会话里的 `/schedule` 是禁用的）。Prompt 已经写好并验证过，照下面点即可。

1. 打开 **[claude.ai/code/routines](https://claude.ai/code/routines)** → **New routine**。
2. **名字**：`Slack 每小时收件箱 triage`。
3. **Instructions（最重要）**：把 [`slack-triage-routine.md`](./slack-triage-routine.md) 里「PROMPT 正文」整段粘进去。模型选最新的 Claude。
4. **Repository**：选 `dylanzhang-ux/nick`（Routine 必须挂一个 repo；这个任务不碰代码，挂着即可）。
5. **Environment**：用 **Default**（Trusted 网络就够——Slack 连接器流量走 Anthropic 路由，不用额外放行域名）。
6. **Trigger**：选 **Schedule → Hourly**。时间按你本地（CST）自动换算。
7. **Connectors**：确认 **Slack** 在列表里（默认就在）；其余用不到的可移除，缩小权限。
8. **Create** → 在详情页点 **Run now** 跑一次，开个会话看它当场分流 + 写草稿，确认效果。

## 两个可选优化
- **只在工作时间跑（推荐）**：`Hourly` 预设是 24/7（每天 24 次，可能撞上每日 Routine 运行上限）。想限定 9:00–19:00 CST（每天约 11 次、更省额度也更安静）：在**本地终端或桌面 App** 里 `/schedule update`，把 cron 设成 `0 1-11 * * *`（UTC；CST=UTC+8）。设完核对一下它显示的「下次运行时间」是否对得上你的 9–19 点。
- **把 To-Do 摘要也推到 Slack**：默认摘要打印在每次运行的会话里（手机/网页可看）。想让它每次同时发一份到你的「自留 DM / 私有频道」，就编辑 prompt 里「摘要投递频道 ID」那一行，填上 channel_id。

## 注意
- **草稿绝不自动发送**——每条都进你的「Drafts & Sent」，你审一下再发。
- Routine 里的动作以**你本人**身份发生（草稿是你的草稿）。
- 每个频道只能挂一条草稿；prompt 已处理 `draft_already_exists`（跳过不重复写）。
- 涉及我没明说过的政策/数字，草稿会在摘要里标 **⚠️ 需你确认**。
- Routines 处于 research preview，有每日运行上限，额度和接口可能变动。

## 文件
- [`slack-triage-routine.md`](./slack-triage-routine.md) — 粘进 Routine 的 prompt 正文。
- 本 README — 搭建步骤与说明。
