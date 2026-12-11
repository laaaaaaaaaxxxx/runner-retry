## 自建

retry:仓库
- What:
  - agent: 自建公开仓库 [laaaaaaaaaxxxx/runner-retry](https://github.com/laaaaaaaaaxxxx/runner-retry)，只放一份可复用工作流 `rerun-unacquired`：守着调用方刚发起的那次运行，没分到托管机器就原样重跑它失败的任务。
- Why:
  - human: 我建议这个云端构建自动触发，变成一个通用型能力吧，因为现在这个 macOS 分配问题可能 2027 年的 Q1 季度都不一定能解决
  - human: 特别是我们很多 Explore 都是在晚上做的，晚上申请不到机器，第二天白天又来这里跑，开玩笑一样
- 否定方案:
  - human: 挂在本机的重发脚本——我昨天晚上电脑已经关了
  - agent: 定时触发——两个 fork 上线 11 小时，GitHub 一次都没触发；Codex 以往每天一次的定时，75 次里一般晚 4.7 小时、最多晚 11.8 小时
- How:
  - agent: 调用方的构建发起 → 起一个守候任务，每 2 分钟看一次那次运行
    -- 全部任务都分到机器 → 退出，不陪着跑完
    -- 结束，且任一任务的注记含「not acquired by Runner」→ `gh run rerun <id> --failed`，继续守
    -- 结束，没有这条注记 → 退出
- Rules:
  - agent: 只重跑、不重新发起：重跑沿用原运行的提交、分支与事件，`workflow_dispatch` 的参数和 push 触发的运行都原样再跑
  - agent: 守候任务受 GitHub 单个任务 6 小时上限，到时仍没分到机器，由人再发一次
  - agent: 用调用方自己的 `GITHUB_TOKEN`，不存跨仓库令牌

retry:接入
- What:
  - agent: Warp fork `oss-custom`，见 warp 仓库的 `mirai.md` `commit:接入 runner-retry`；Codex fork `custom`，见 codex 仓库的 `mirai.md` `commit:接入 runner-retry`。
- How:
  - agent: 在该仓库默认分支加 `.github/workflows/rerun-unacquired.yml`：`workflow_run` 的 `workflows` 写要守的构建名、`types` 写 `requested`，权限 `actions: write`、`checks: read`，`uses: laaaaaaaaaxxxx/runner-retry/.github/workflows/rerun-unacquired.yml@main`
- Rules:
  - agent: 调用文件必须在默认分支，`workflow_run` 才会触发
  - agent: 没有 Actions 运行记录的 fork 不接入——kiro-cpa-plugin 至今零次运行
- tests:
  - agent: 旧脚本由 Warp 手动触发 run `48444120869` → 用 `GITHUB_TOKEN` 重跑了没分到机器的 build-warp-oss `48441187975`，第 2 次尝试进队。
  - agent: 2026-12-10 在 runner-retry 试触发：小任务 `48543835385` 发起 5 秒后守候任务 `48543848837` 自动起来，首次检查后以成功退出；试完已删。

---

*首次记录：2026-12-10*
*事件驱动对账，不做定性。*
