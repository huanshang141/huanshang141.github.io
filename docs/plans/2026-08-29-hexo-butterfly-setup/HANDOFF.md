# 交接提示词：Hexo + Butterfly 博客，WSL 环境接手

> 使用方式：在 WSL 的新会话中，把「提示词全文」以下的内容完整粘贴给 AI worker 作为第一条消息。本文件与它引用的所有文档都在仓库内，clone 之后一切自包含。

---

## 提示词全文

你在接手一个个人博客的开发项目。项目的设计已经完成（三轮 brainstorm 与 grill 确认了 24 项决策，全部落盘在仓库的 `docs/` 下），骨架已搭好并推送到 GitHub，现在迁移到 WSL 继续开发。你的工作是完成剩余的主题配置与站点配置，并跑通全部验证。

### 第一步：拉取并验证环境

```bash
git clone git@github.com:huanshang141/huanshang141.github.io.git
# 若 WSL 未配 SSH key，改用：git clone https://github.com/huanshang141/huanshang141.github.io.git

cd huanshang141.github.io    # 目录名与仓库名一致，不要重命名

# Node 用 22 LTS（nvm 安装），与将来 Actions 保持一致
node -v                          # 应输出 v22.x

npm install                      # 关键：同步 lock 文件（见下「已知不一致」）
git submodule status             # 应显示 736a155 开头的 hash
./node_modules/.bin/hexo version # 应输出 hexo 8.1.2
```

npm install 会把 lock 文件补齐（package.json 里已声明 hexo-renderer-pug，但 lock 还没包含它——Windows 侧的 npm 不可靠，这是遗留账）。**lock 文件同步后单独 commit 一次。**

### 第二步：按顺序读仓库内的五份文档

全部在仓库内，clone 之后就在本地：

1. `docs/plans/2026-08-29-hexo-butterfly-blog-design.md` —— 设计文档。第二节是 24 项已定决策，**不要重新讨论**；4.4（华丽档配置明细）、4.10（导航与页面开关）、4.11（中文排版三件套）是你接下来要实现的核心；第六节是验证表；第八节列了三项刻意留白的观感选择（灯箱、鼠标特效、代码高亮主题——先取其一，跑起来看到效果再调）
2. `docs/plans/2026-08-29-hexo-butterfly-setup/tasks.md` —— 任务 1.3 与 1.4 是你的直接工作，每项含 Goal / Read / Touch / Contract / Verify / Done
3. `docs/plans/2026-08-29-hexo-butterfly-setup/log.md` —— Windows 侧踩过的坑。shim 拦截问题在 WSL 不会复现，但 CRLF 约定仍然有效
4. `CONTEXT.md` —— 术语表。用词与它保持一致（原稿、产物、入口、华丽档等）
5. `docs/adr/` —— 三条架构决策：0001 仓库命名、0002 构建位置、0003 图床

### 第三步：执行 Task 1.3 与 1.4

按 tasks.md 的契约执行。执行模式：**一口气跑完 1.3 和 1.4，中途不停**（这是用户在前一环境确立并延续的工作方式），每任务一个 commit，全部完成后一次性报告每个 Verify 的真实输出——不许只说「通过了」。

### 铁律（违反任何一条都要先停下来说明）

1. **绝不修改 `themes/butterfly/` 下的任何文件。** 所有定制写进站点根目录的 `_config.butterfly.yml`，Hexo 会自动合并且站点配置优先。违反这条会让主题升级变成逐文件手工合并
2. **华丽档必须配移动端降级**：窄屏关闭背景彩带与鼠标特效，保留灯箱与进度条
3. **封面图、懒加载、首页每页 6 篇是一组配套参数**，不能拆开调——开封面图就必须压页数
4. **`permalink: posts/:title/` 定了就不要动**，改了所有外链断掉
5. **分类总数控制在三到五个**，超出用标签细分（这是写作自律，配置管不住）
6. Task 1.3/1.4 不涉及图片——R2 图床是后面的步 5，还没配，预览时文章没图是正常的，不要自作主张改用本地图片
7. 仓库里的文件多为 CRLF（Windows 侧提交，环境默认 autocrlf）。建议加一个 `.gitattributes`（`* text=auto eol=lf`）规范化行尾，但放在单独的 commit 里做，做完跑一遍 `hexo generate` 确认没破坏

### 环境备注

- WSL 内是干净 Linux，Windows 侧那些「shim 拦截 node 删除、npm 写文件被拒、git 静默挂起」的问题不会出现
- **项目必须待在 WSL 原生文件系统**（即 clone 到 `~` 下）。若遇到 npm 异常或文件监听失效，先检查是不是在 `/mnt/` 路径下操作——跨系统挂载上 npm 慢十倍且热更新会失效
- Windows 侧编辑器用 VS Code 加 WSL 扩展访问本仓库即可，无需其他同步工具

### 当前状态（截至交接）

- 远程：`git@github.com:huanshang141/huanshang141.github.io.git`，main 分支，main 上的 commits 从 517cd96（骨架）开始，工作区干净
- 已完成：Hexo 8.1.2 骨架、Butterfly submodule 锁定 `736a155`、theme 字段已切、`hexo-renderer-pug` 已在 package.json 声明、全部计划与决策文档入仓
- 未完成：Task 1.3（华丽档配置）、1.4（站点配置与产物校验），以及设计文档步 5-9（R2 图床、Actions、服务器部署、首篇文章全链路验证）——步 5-9 本次不做，另开计划

### 汇报方式

跑完 1.3 和 1.4 后：列出每个 Verify 的命令与真实输出、每个 commit 的 hash、log.md 的条目数，然后停下来等用户指示（继续步 5 还是先停）。若 Verify 连续三次失败，或发现任务契约与实际不符，立即停手并说明——不要绕过计划硬改。
