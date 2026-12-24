# Agent Note: 对齐 DSH 0.3 宿主 peer 与幂等发布

Status: implemented

## Problem

`@dhicoc/dsh-wuyun-liuqi@1.3.0` 的 peer 声明为 `@deepseek-ai/cordis ~4.0.4` 与 `@deepseek-ai/dsh-skill ^0.2.0-rc.2`，在 DSH 0.3.0-rc.5 宿主上被判不兼容；`publish.yml` 在 Release 与 tag 双触发时会同时 `npm install && npm publish`，容易撞 409 假失败。同仓 `dsh-chinese-traditional-wisdom-skill@1.3.1` 已给出兼容写法。

## Decision

将 `peerDependencies` 更新为 `@deepseek-ai/cordis: ~4.0.4 || ~4.2.0`、`@deepseek-ai/dsh-skill: ^0.2.0-rc.2 || ^0.3.0-rc.1`，`dsh.compatibility.dshReleases` 增加 `0.2.2-rc.3` / `0.3.0-rc.1` / `0.3.0-rc.5`，`engines` 增加 `dsh: >=0.1.7-rc.2`。`publish.yml` 增加 `concurrency` 串行、`workflow_dispatch`、发前 `npm view` 跳过与 E409 视作成功；移除发布前 `npm install`（`lib/` 已随仓库提交，避免 devDependencies 的旧 peer 范围干扰发布）。版本 bump 到 1.3.1，同步 CHANGELOG 与 README。

## Alternatives considered

- 仅改 peer 保留原 `npm install`：devDependencies 仍钉在 `~4.0.4` / `^0.2.0-rc.2`，CI 安装阶段继续拉旧宿主包，且无法规避双触发 409。
- 重写 `lib/index.js` 适配 0.3 seam：自检 37 候选在现有实现下通过，无宿主 API 变更证据，属于不必要改动。

## Consequences

收益：0.1.7-rc.2 ~ 0.3.0-rc.5 宿主均可加载，发布流水线幂等；代价：peer 放宽后允许同时解析 0.2/0.3 两套宿主包，仍需宿主的运行时兼容检查最终把关。`node _selftest.mjs` 11 项断言与 `npm pack --dry-run` 均通过。验证：`npm view @dhicoc/dsh-wuyun-liuqi@1.3.1 version` 与 `npm publish` 后的实际安装。
