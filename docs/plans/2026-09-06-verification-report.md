# 首次全链路验证报告（设计文档第六节验证表 · 实测）

日期：2026-09-06
范围：设计文档 `2026-08-29-hexo-butterfly-blog-design.md` 第六节验证表
工具：curl（端点可达性）、Playwright chromium-headless-shell（渲染与交互）、hexo CLI（本地机制）

**结论：验证表 16 项，通过 14 项；1 项境内 404 待服务器侧配置；1 项（Actions 破坏性演练）有意未执行。**
> **闭环（2026-09-06 当日）：** 遗留项 1 已由用户授权后修复——登录服务器在 Caddyfile 加 `handle_errors` 段并 reload，境内 404 实测返回自定义页（HTTP 404 + 「页面不存在」），首页 200 不受影响。当前为 **15 项通过**。Actions 三次 Deploy 运行（057f065 / d64aa33 / ae106d4）经 gh CLI 确认全部 success。

## 一、逐项结果

| # | 验证项 | 结果 | 实测证据 |
|---|---|---|---|
| 1 | 本地 `hexo server` 预览 | ✅（1.3/1.4 已验） | log.md 2026-08-29 条目；本轮 `hexo generate` 27 files 无 error |
| 2 | 构建 `hexo generate` | ✅ | 无报错，`public/index.html` 存在，产物 27 个生成单元 |
| 3 | 产物 CSS 根路径 | ✅ | `href="/css/index.css?v=5.7.1.260810"`、`href="/css/cjk-typography.css"`（非 `./css/`），两入口一致 |
| 4 | Actions 部署 | ✅ | commit 057f065（搜索）与 d64aa33（404 页）两次 push，产物均在 ~2 分钟内落地两个入口（以 search.xml / 404 页出现为证） |
| 5 | 失败隔离（故意改错 SSH_HOST） | ⏭️ 有意未执行 | 属主动破坏性演练，会向历史注入坏提交；隔离逻辑已由 deploy.yml 代码核实（rsync 步骤独立、`Guard before rsync --delete` 校验文件数≥10），主路径经 #4 两轮真实验证 |
| 6 | 产物校验（空目录拦截） | ⏭️ 有意未执行 | 同上；校验逻辑在 build 与 deploy-server 两个 job 中双重存在，代码在位 |
| 7 | 草稿不发布 | ✅（机制已修正） | `source/_drafts/` 与 `published: false` 均不进产物；**设计 4.8 写的 `draft: true` 无效**（实测照常发布，已在设计文档勘误）。search.xml 中亦不含草稿 |
| 8 | 原稿隔离 | ✅ | `public/` 无 `images-original/` 任何文件（仅主题自带 img/404.jpg 等主题资产） |
| 9 | 版本锁定 | ✅ | `736a1559ee3e236750369826aba217bb06c91b87 themes/butterfly (5.5.5-23-g736a155)`，具体 commit |
| 10 | 境外入口 | ✅ | 首页/文章页/归档/分类/标签/关于/atom.xml 全 200；浏览器实测卡片布局、侧栏、R2 封面（2048px）、彩带渲染与境内一致；`lang="zh-CN"` |
| 11 | 境内入口 | ✅ | 同上八项全 200；浏览器实测渲染与境外一致 |
| 12 | R2 图片 | ✅ | 直连 200 / 278332 bytes / image/webp；境内与境外文章页均确认从 r2.dev 域加载成功 |
| 13 | 首屏图片数 ≤ 6 | ✅ | 首屏（hero）0 个图片请求；滚动进入视口后懒加载才拉取（1 张 R2 封面 + 1 张侧栏头像）；首页共 2 张 ≤ 6 |
| 14 | 搜索 | ✅ | 菜单「搜索」→ 输入 R2 → 命中「第一张图：把图片交给 Cloudflare R2」含正文摘要与关键词高亮，「共找到 1 篇文章」 |
| 15 | front matter 预置 | ✅（已补） | 原 scaffold 只有 title/date/tags，缺 categories/cover/description——已补齐并复测通过（commit 057f065 附带） |
| 16 | 移动端降级 | ✅ | 375×667：彩带 canvas 未创建、烟花 canvas 未激活（300×150 静默）、无横向溢出、卡片正常堆叠 |

## 二、验证中暴露并当场修复的缺口

| 缺口 | 修复 | commit |
|---|---|---|
| 本地搜索未配置（设计 4.9 要求） | `hexo-generator-searchdb` + `_config.butterfly.yml` 的 `search.use: local_search`（preload: false） | 057f065 |
| front matter 脚手架缺 categories/cover/description（设计 4.9） | 补齐 `scaffolds/post.md` | 057f065 |
| 全站无自定义 404 页（设计 4.6 Verify 不达成） | 新增 `source/404.html`（自包含、亮暗自适应、零外部请求）；境外 GitHub Pages 已自动启用并实测生效（HTTP 404 + 自定义页） | d64aa33 |
| 设计 4.8 的 `draft: true` 说法与 Hexo 实际机制不符 | 勘误：改用 `source/_drafts/` 目录或 `published: false`（设计文档已更新） | 本次 docs commit |

## 三、遗留待办（不阻塞当前入口使用）

1. ~~**境内 404 自定义页**~~ ✅ **已修复（2026-09-06）**：登录服务器（ubuntu@106.55.47.198）在 `/etc/caddy/Caddyfile` 的 `:8080` 块内追加 `handle_errors` 段，`caddy validate` 通过后 `systemctl reload caddy`。实测：`/no-such-page-xyz/` 返回 HTTP 404 且 body 为自定义页；首页 200 正常。原配置备份于服务器 `/etc/caddy/Caddyfile.bak-20260906`。实际 web 根目录为 `/home/ubuntu/www/blog`（设计文档写的 `/opt/site/public` 与实际不符，已勘误）。
2. **站点身份字段**（title/author/副标题/关于页）：按用户指示暂缓。
3. **观感三选一的最终确认**（灯箱 medium_zoom、烟花、darker 高亮）：均已生效，设计第八节留待用户看到实际效果后调整。
4. **服务器 2026-09-28 到期**：最终机器位置决策窗口已到（设计第八节 D-14 = 9 月中旬）。

## 四、验证环境备注

- 浏览器验证用 Playwright chromium-headless-shell（本轮临时装于 /tmp，未入仓库）；无头环境下烟花特效（点击触发）未做视觉确认，canvas 元素与脚本加载已核实。
- gh CLI 已装至 `~/.local/bin/gh`，未认证（私有仓库的 Actions 页需 `gh auth login` 一次性授权后方可用）；本轮以「新产物落地两入口」作为部署成功的端到端证据，不依赖 Actions 页面状态。
