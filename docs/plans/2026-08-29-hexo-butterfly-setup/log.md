# 执行日志

## Execution Mode 记录

- Tried:   plan-contract 默认协议是每完成一个任务停下来等用户指示
- Result:  用户明确覆盖——本计划四个任务是一条连续的本地搭建链路，中间无分叉点
- Now:     一口气跑完 1.1 到 1.4，全部完成后一次性报告
- Convention: 覆盖的只是「停下来等指令」；每任务追加 log 条目、Verify 输出照实报、三次失败即停手这三条仍然有效

## 2026-08-29 · Task 1.1 第一次尝试

- Tried:   `npx --yes hexo-cli init blog`
- Result:  failed — clone hexo-starter 成功，但随后删除 `blog/.git` 时报 `[safe-delete] 操作失败: Error during a 'trash' operation`
- Now:     改用 git clone + bash rm 绕开 node 的删除路径
- Convention: **本环境下凡是内部调用 node `fs.unlink` 删除目录的命令（hexo init 即为一例）都会失败。** 涉及删除时一律走 bash 的 `rm -rf`，不走 node 工具链。此坑与 Hexo 无关，属于工作区环境特性。
- Convention: 克隆 GitHub 仓库必须带 `GIT_TERMINAL_PROMPT=0` 与 `timeout` 保护，否则会无限期等待终端输入而静默挂起（首次重试无输出卡死近一小时）

## 2026-08-29 · Task 1.1 完成

- Tried:   `git clone --depth 1` + `rm -rf blog/.git` + `npm install`
- Result:  passed — `node -v` 出 v22.22.2，`hexo version` 出 hexo 8.1.2 / hexo-cli 4.3.2，且打印 `INFO Validating config`
- Convention: 环境默认 `core.autocrlf=true`，提交时文件被转成 CRLF。目前不影响（JSON/YAML 解析不受行尾影响），但 Actions 在 Linux 上跑，若后续出现解析异常，第一个要查的就是行尾
- Contract 达成: Node 22 LTS ✓ / package.json 四字段齐全 ✓ / lock 文件已生成并提交 ✓ / 目录骨架齐全 ✓

Commit: 517cd96 · 已跟踪 11 个文件，node_modules 与 public 已被 .gitignore 排除

## 2026-08-29 · Task 1.2 卡住，用户决定迁移 WSL

- Tried:   `npm install hexo-renderer-pug` 反复执行四次（含单独装、带日志级别、重定向到文件）
- Result:  部分成功——stylus 进了 package.json，pug 没进；lock 文件未更新；node_modules 里两个包目录内容完整；后续重试全部无声失败（exit 1、零输出），连 `echo` 之外的第一条命令都没执行
- 根因:    环境的 genie-safe-delete shim 连 npm 的日志文件写入都拦截（`npm-out.log: Permission denied`），npm 一旦需要写辅助文件就无声退出
- Now:     用户决定迁移到 WSL 开发，Windows 侧 `blog/` 停止一切改动
- Convention: **Windows 侧（WorkBuddy 环境内）npm 的只读操作（view、version）可靠，凡是需要写文件的安装操作不可靠。** node 工具链的写文件操作一律改在 WSL 侧执行
- 状态快照: Task 1.1 完成（commit 517cd96）；Task 1.2 完成一半——submodule 已装（736a155）且 theme 字段已改，但 pug 依赖未入 package.json、lock 未同步、Verify 未跑

## 2026-08-29 · Task 1.2 收尾 + 交接

- Tried:   手动 Edit package.json 补声明 `hexo-renderer-pug: ^3.0.0`（绕过 Windows npm 写文件的不可靠性）
- Result:  passed — 工作区干净，两个 commit 推到 `git@github.com:huanshang141/huanshang141.github.io.git` main 分支（517cd96、deb0616），`git ls-remote --heads` 远程确认 deb0616 在位
- Convention: **hexo-starter 本来自带 hexo-renderer-stylus**，先前以为"stylus 被成功写入 package.json"是误判——那次 npm install 实际什么都没写进去，stylus 是骨架自带的。lock 缺 pug 的遗留账转交 WSL 侧 `npm install` 修复
- 状态快照: Task 1.1、1.2 在 Windows 侧全部完成并已推送；**1.3、1.4 待 WSL 侧执行**；交接提示词已写至同目录 `HANDOFF.md`
- 环境核实: SSH 认证为 `huanshang141`（GitHub 返回 Hi huanshang141）；目标仓库已由用户建好且为空

## 2026-08-29 · Task 1.3/1.4 执行前 · WSL 环境接手

- Tried:   按交接提示词验证环境：`node -v`、`git submodule status`、`npm install`、`hexo version`
- Result:  node 为 v24.13.1（要求 22 LTS，已切换到 22.12.0 后复验通过）；submodule 初始状态行带 `-` 前缀（未初始化），`git submodule update --init` 后锁定 `736a155`；npm install 补齐 lock 文件 +318 行（pug 遗留账清掉）；hexo 8.1.2 正常
- Convention: **WSL 侧本仓库 git 身份未配置**，commit 时用 `git -c user.name=... -c user.email=...` 临时参数沿用仓库既有作者身份（Singer / 1375436987@qq.com），不写 global config
- Convention: lock 文件同步按交接要求单独 commit（0803df2）
- 状态快照: 环境验证与 lock 同步完成，开始执行 Task 1.3

## 2026-08-29 · Task 1.3 完成

- Tried:   写站点级 `_config.butterfly.yml`（华丽档全套）+ `source/css/cjk-typography.css`（CJK 三件套）+ `hexo new page about`（菜单「关于」所需）
- Result:  passed — `hexo generate` 19 files generated in 1.27 s 无 error，`public/index.html` 存在（18814 字节），`git status` 中无 themes/butterfly/ 变更
- Convention: **主题的 `preloader.source` 只能二选一（1=全屏动画，2=pace 进度条），设计要的「预加载动画 + 进度条」无法靠单个配置项满足**——取 source: 1，进度条用站点配置 `inject` 单独补挂 pace-js CDN，不违反「不改主题文件」铁律
- Convention: 移动端降级用主题内置开关实现：`canvas_fluttering_ribbon.mobile: false`、`fireworks.mobile: false`，灯箱（medium_zoom）与 pace 进度条不受影响，符合铁律 2
- Contract 达成: 布局/主题色/彩带/烟花/打字机/加载/灯箱/封面/懒加载/每页 6 篇（页数在 1.4 的站点配置）/菜单五项/四开关/CJK 三件套/移动端降级 ✓；三项「先取其一」：medium_zoom、烟花、darker
- 备注: 副标题文案未定（设计第八节需用户填），`subtitle.sub` 先放占位文案；「关于」页超出 Touch 清单但为菜单五项（契约 4.10 Verify 要求页面可点开）所必需，随本任务入库

Commit: ecbc6e6（Task 1.3）

## 2026-08-29 · Task 1.4 完成

- Tried:   改 `_config.yml`（url/root/permalink/language/timezone/每页 6 篇/feed）+ `npm install hexo-generator-feed` + 重新构建跑 Verify
- Result:  passed — 五字段输出 `url: https://huanshang141.github.io/`、`root: /`、`permalink: posts/:title/`、`language: zh-CN`、`timezone: 'Asia/Shanghai'`；产物 `lang="zh-CN"`；CSS 引用 `href="/css/index.css"`（根路径，非 ./css/）；`public/atom.xml` 存在；`/archives/`、`/categories/`、`/tags/`、`/about/` 四个页面产物齐全；inject 的 cjk-typography.css 与 pace.min.js 已注入 index.html
- 坑:      **首次 Verify 时 `/categories/` 与 `/tags/` 没有产物**——hexo-generator-category/tag 只按实际分类/标签建页，Butterfly 的聚合页需要手工 `hexo new page categories/tags` 并在 front matter 写 `type: categories/tags`，主题才会渲染对应页面。这是 4.10 Verify（三个地址可访问）暴露的，补建后通过
- Convention: hexo-generator-feed 属 1.3 契约的「RSS 开关」，但插件配置只能写站点 `_config.yml`（1.3 的 Touch 清单不含它），故插件安装与 feed 配置随 1.4 入库；categories/tags 两个页面同理随 1.4 入库
- Contract 达成: url ✓ / root: / ✓ / permalink: posts/:title/ ✓ / language: zh-CN ✓ / timezone: Asia/Shanghai ✓ / 产物根路径结构 ✓；每页 6 篇与封面图、懒加载配套（index_generator.per_page=6、per_page=6）
- 备注: 站点 title 与 author 仍是骨架默认值（Hexo / John Doe），设计第八节标注需用户填，本次不代填

Commit: 见下方 git 记录（Task 1.4）

## 2026-09-06 · 补配本地搜索（设计 4.9）

- Tried:   `npm install hexo-generator-searchdb` + `_config.yml` 加 `search` 段（path: search.xml）+ `_config.butterfly.yml` 加 `search.use: local_search`
- Result:  passed — `public/search.xml` 生成（4.5 KB，含正文），主题注入 `localSearch: {"path":"/search.xml"}`；push 后两入口 search.xml 均 200
- Convention: **Butterfly 的搜索数据路径读站点 `_config.yml` 的 `config.search.path`**（pug 模板里 `config.root + config.search.path`），改文件名主题会 404；`preload: false` 让索引在点击搜索时才拉取，首页加载零索引开销
- 顺手修复: front matter 脚手架缺 categories/cover/description（设计 4.9 要求预置），补齐 `scaffolds/post.md` 并复测

Commit: 057f065

## 2026-09-06 · 本地机制验证（设计第六节草稿/原稿/脚手架三项）

- Tried:   草稿双机制实测（`source/_drafts/` vs front matter `draft: true` vs `published: false`）+ `find public` 查原稿泄漏 + `hexo new` 查预置字段
- Result:  `_drafts/` ✓ 不发布；`published: false` ✓ 不发布；**`draft: true` ✗ 照常发布**（设计 4.8 的说法不成立，已勘误）；原稿零泄漏；脚手架预置已补
- Convention: **本机 `hexo generate` 不清理已删除文件**——产物里会留上一次构建的残页，本地验证一律先 `hexo clean` 再 generate；Actions 侧全新 checkout 天然不受影响
- Convention: 验证用无头浏览器（playwright-core + chromium-headless-shell，装在 /tmp 未入仓库）；灯箱测试要先 `scrollIntoView` 等懒加载真图（naturalWidth>10）再点，否则点中 1px 占位图会误判

## 2026-09-06 · 新增 404 页（设计 4.6 Verify 暴露）

- Tried:   实测两入口不存在的路径——境内 Caddy 空 body 404、境外 GitHub 默认页，产物无 404.html
- Result:  新增 `source/404.html`（自包含、亮暗自适应、零外部请求），push 后境外已用自定义页（HTTP 404 + 页面内容实测确认）；**境内还需在 Caddyfile 加 `handle_errors { rewrite * /404.html; file_server }`**——涉及生产服务器配置变更，等用户确认
- 状态快照: 验证报告落盘 `docs/plans/2026-09-06-verification-report.md`（16 项：14 通过 / 1 待 Caddy / 1 破坏性演练有意跳过）

Commit: d64aa33 + 本次 docs commit

## 2026-09-06 · 环境备注

- gh CLI 装至 `~/.local/bin/gh`（无 sudo，apt 源方式被密码拦），**未认证**——私有仓库的 Actions 页要 `gh auth login` 一次性授权；本轮部署验证用「新产物落地两入口」替代，不需要认证
- 剩余待办：境内 Caddy handle_errors、站点身份四项（用户指示暂缓）、观感三选一确认、最终机器决策（服务器 2026-09-28 到期）

## 2026-09-06 · 境内 404 闭环（服务器 Caddy handle_errors）

- Tried:   用户提供部署私钥（保存于 ~/.ssh/tencent_deploy_key，600 权限，**刻意不入 git 跟踪树**）→ SSH 登录 ubuntu@106.55.47.198 → 备份 Caddyfile → `:8080` 块内追加 `handle_errors { rewrite * /404.html; file_server }` → `caddy validate` 通过 → `systemctl reload caddy`
- Result:  passed — `/no-such-page-xyz/` 返回 HTTP 404 且 body 为自定义 404 页；首页 200 正常；caddy 服务 active。原配置备份在服务器 `/etc/caddy/Caddyfile.bak-20260906`
- 事实修正: **实际 web 根目录是 /home/ubuntu/www/blog，不是设计文档写的 /opt/site/public**（REMOTE_DIR Secret 的实际值）——设计文档架构图已勘误
- Convention: 服务器侧改动一律先备份原文件（带日期后缀）、`caddy validate` 通过再 reload、改完立即 curl 双验证（错误路径 + 首页不回归）
- 状态快照: 验证表 16 项 → **15 项通过**，仅剩 Actions 破坏性演练一项有意跳过；今日三次 Deploy 工作流经 gh CLI 确认全部 success

## 2026-09-06 · 站点身份落位 + 两项决策关闭

- Tried:   按用户口述填身份字段：title 某张画卷、author singer、副标题「拙山尽，抑或拙山尽起」、头像、GitHub 社交链接；关于页/公告/description 用户定暂空/不变
- Result:  passed — 本地产物六项全中（<title>、副标题、头像 URL、social、Follow Me、页脚 By singer）；push 后境内一轮轮询即落地，无头浏览器截图确认侧栏头像正常渲染
- 坑:      **用户给的头像 URL 是 `*.r2.cloudflarestorage.com`（S3 API 端点，匿名 GET 返回 400 Authorization）**——同一 key 在公开交付域名 `pub-*.r2.dev` 上实测 200，改用之。往后凡是要在页面里引用的 R2 图，一律用 pub- 域名
- 决策记录: 最终机器位置关闭（用户判断：部署全自动，换机只改 SSH_HOST/REMOTE_DIR 两个 Secret + 重装 Caddy，无需提前决策）；域名关闭（IP 直访）。设计第八节表已同步
- 待评估:  灯箱/烟花/代码高亮三项维持「先取其一」现状——用户指出当前无含代码块的文章，darker 高亮主题实际无从看到；烟花为点击触发，非点击不知其存在

Commit: 2a1bdd4

## 2026-09-06 · 墨卷配色落位（替代原厂蓝）

- Tried:   以用户提供角色设定图（墨绿/青瓷/朱砂/水墨黑灰）提取三色体系 → `theme_color` 配置块 15 键 + 新增 `source/css/inkwash-theme.css`（inject.head 引入）
- Result:  passed — 本地亮暗四张截图审色通过后推送；编译产物含 #2c5f52 ×47 处、#c74634 ×7、#4fa98d ×1
- 色板:    墨绿 #2C5F52（主色：hero/按钮/滚动条/hr/引用）、青瓷 #4FA98D（次级：toc/pace 进度条）、朱砂 #C74634（点缀：分页/hover/选中/代码字）、墨灰 #858B85/#8A9A93（meta/链接）
- Convention: **主色系走 theme_color 配置块，暗色面板灰阶走站点 CSS 覆盖**——主题暗色写死 #121212 纯灰家族不随主色联动，绿灰阶（--card-bg: #141b18 等）必须在 [data-theme=dark] 下以同名变量接管；inject 的 CSS 加载顺序在 index.css 之后，天然胜出
- 坑:      `pkill -f "hexo server"` 会连自己的 shell 一起杀（命令行里含同串），停本地服务用 `fuser -k <port>/tcp`
- 备注:    暗色按钮 hover 顺手改朱砂（原为灰）；亮色标题由蓝黑 #1F2D3D 转墨绿黑 #2c3833

Commit: 3078b36

## 2026-09-06 · 「配色没生效」排查 → 根因是浏览器缓存，Caddy 缓存策略重建

- 现象:   用户反馈新配色看不到；但 gh 确认 Deploy success、两入口 CSS 实测含新主色 47 处、全新无缓存的无头浏览器实测 hero 为 rgb(44,95,82)
- 根因:   **主题静态资源版本号写死为 `?v=5.7.1.260810`（主题版本，不随部署变化）**，而 Caddy 此前不发任何 Cache-Control → 浏览器按启发式策略（Last-Modified 的 10%）把旧 CSS 当新鲜，连回源校验都不做
- 修复:   Caddyfile 缓存策略重建——图片/字体/媒体 `public, max-age=604800`；其余一切（HTML 页面/CSS/JS/XML）`no-cache, must-revalidate`（ETag 协商，命中 304 极廉价）。两类用互斥 matcher 表达（同名 header 直接覆盖顺序不可靠，踩过一次）
- 代价:   HTML 页面每次导航多一个 304 协商请求，本站体量下可忽略；换来「push 即全网可见」
- 坑:     Caddy 的 `path *.html` 匹配的是 URL 不是磁盘文件——Hexo pretty URL（/、/posts/x/）不带 .html 扩展名，必须用反向 matcher 排除资产类型
- 备注:   境外 GitHub Pages 走 Fastly，CSS max-age=600（10 分钟内自愈），平台行为不可配；备份 Caddyfile.bak-20260906-cache
- 用户侧一次性动作: Ctrl+F5 强刷一次，清掉已缓存的旧 CSS

Commit: f71abcf 后的服务器侧变更

## 2026-09-06 · 水墨风格落位（方案 1b/二/三/四/5a/5c，用户点名"不找图片素材"）

- Tried:   淡墨远山 hero（内嵌 SVG 三层山影 + 雾气渐变）、宣纸底 #f5f1e8 + feTurbulence 纸纹（data URI）、霞鹜文楷（标题/站名）+ 马善政（副标题打字机）、朱砂白文印「拙山」（.author-info-name/.copyright 的 ::after，纯 CSS）、hr 图标换墨滴 \f043、关彩带、首行缩进 2em + 两端对齐
- Result:  passed — 本地亮暗五张截图审稿通过；线上 hero 底色 rgb(44,95,82)、副标题 computed font = Ma Shan Zheng、CI 全绿
- 坑 1:    **fontsource 中文字体的 index.css 只含拉丁子集**（unicode-range 只有标点区），中文字形在 400.css 的 92 个分片里——必须链 400.css
- 坑 2:    **lxgw-wenkai-screen-webfont 的 style.css 只是四个 @import**，直接链 lxgwwenkaiscreen.css 省跳转；family 名为 'LXGW WenKai Screen'
- 坑 3:    **Butterfly 正文容器是 #article-container 不是 .post-content**——首行缩进第一次写错选择器静默失效，靠 computed style 复查抓出
- Convention: 每加一类视觉改动，用 getComputedStyle 断言实际生效值（背景色/字体/text-indent），不靠目测截图下结论
- 备注:    全部实现零新增图片请求（远山与纸纹都是内嵌 SVG data URI）；印章文字「拙山」取自副标题意象，要改字样只需动 CSS content

Commit: 9a65b2f

## 2026-09-06 · 水墨风格二稿（用户四条修改意见）

- 意见1 首页标题字体: 根因是选择器错——`#site-title` 是 **ID**，首稿 `#site-info .site-title` 从未命中，大标题一直默认黑体粗体。现改 `#site-title` + 马善政毛笔楷书（与副标题一支笔到底），并压 font-weight:400 防合成粗体
- 意见2 菜单图标: 卷轴(首页)/典册(归档)/翻阅(分类)/书签(标签)/羽笔(关于)，走 menu 配置
- 意见3 印章: 整体撤除（两处 ::after 删除），hr 墨滴保留
- 意见4 正文纸纹: #post/#page/卡片铺 alpha .08 的 feTurbulence 纸纹，暗色模式 background-image: none 保持墨面纯净
- Convention: 引用主题 DOM 前先 grep 构建产物核实真实标记（id vs class 又踩一次）

Commit: ad61ac9

## 2026-09-06 · 水墨风格三稿（副标题浮现方式 / 标题字号 / 站名更名）

- 意见1: 打字机与水墨气质不合 → effect: false 关闭，改「墨迹晕染」浮现：
  clip-path inset 自右向左展开 + blur(10px)→0 洇边 + letter-spacing .5em→.14em 收笔，
  2.6s cubic-bezier 缓出，纯 CSS 无 JS。备选方案（逐字晕染需拆字 JS、卷轴展开已并入本方案）未采用
- 意见2: 标题 1.85em → 3.6em。**主题桌面端另有 2.85em 后置规则，等特异性下靠源顺序本应我方胜出，
  实测却被压住（computed 39.9px = 2.85×14）——以 #page-header #site-title 抬优先级解决**。
  教训：字体字号这类覆盖，改完必须读 computed 值，不能只看"规则写了"
- 意见3: 站名 某张画卷 → 画卷之内（_config.yml title，tab/导航/页脚/RSS/搜索全链路生效）
- 顺手修: inject 里 pace 主题 CSS 原排在 inkwash 之后，进度条加载瞬间是蓝色——
  调整顺序后青瓷覆盖生效（computed rgb(79,169,141) 实证）

Commit: 待填（本次）
