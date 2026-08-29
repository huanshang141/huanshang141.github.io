# 构建放在 GitHub Actions，本地只跑预览服务

本地装 Node 但只用于 `hexo server` 预览，构建产物一律由 GitHub Actions 生成并推送到两个入口。这样任何有浏览器的设备打开 GitHub 网页编辑器写 Markdown 就能发布，不需要本地环境。

## Status

accepted

## Considered Options

**本地构建，产物推两边。** 本地跑 `hexo generate`，同一份 `public/` 用 rsync 推服务器、用 git 推 Pages。这是 Hexo 社区最常见的做法，也是原 Hugo 方案 `deploy.sh` 的思路。放弃的原因是它把「能发布」绑定在「手边有装了环境的电脑」上，而这个方案当下最大的收益恰恰是解除这个绑定。

**本地推服务器，GitHub 靠 Actions 云端构建。** 省一次本地构建。放弃的原因是两边构建环境不同步——Node 版本、依赖版本任何一处有差异，两边产物就不一致，而排查时会分不清是内容问题还是环境差异。

**全交给 Actions 但不在本地装 Node。** 最轻。放弃的原因是调样式的反馈循环会退化成「改一行 → push → 等 CI → 刷新」，一次几分钟，而本地热更新是秒级的。Butterfly 配置项几百个，这个循环跑几十次会把人磨垮。

## Consequences

**本地 Node 版本必须与 Actions 一致。** 否则预览所见与线上产物会有差异。落地时两边都取 22 LTS。

**改样式要 push 等 CI 才能看到线上结果。** 这是这条决策明码标出的代价，用本地 `hexo server` 预览来抵消——两者是分工，不是二选一：本地负责快速迭代，Actions 负责产出与分发。

**Actions 挂掉就无法发布。** GitHub 的可用性成了发布链路上的单点。缓解手段是本地环境始终可用，真遇到长时间故障时可以在本地构建后手动推一次。
