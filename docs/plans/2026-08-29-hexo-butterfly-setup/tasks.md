# 任务：本地建站主线

## Execution Mode（本次覆盖默认协议）

**一口气跑完 1.1 到 1.4，中途不向用户报告、不等待指令。**

plan-contract 的默认协议是「每完成一个任务就停下来等用户指示」。用户明确指示本计划覆盖该协议，理由是这四个任务是一条连续的本地搭建链路，中间没有需要用户判断的分叉点。

覆盖后仍然保留的三条约束：

- 每个任务跑完 `Verify` 后，必须往 `log.md` 追加一条记录（哪怕一切顺利）。
- 全部四个任务跑完后，一次性报告所有 `Verify` 的真实输出。
- 若某个 `Verify` 连续三次失败，或发现契约本身有误，**立即停手**——按 plan-contract 的执行者规则，此时要回溯修正上游文档，不能绕过计划硬改代码。

一个任务等于一个 commit。

---

## 1.1 建站骨架

- [x] 1.1 初始化站点，锁定 Node 版本
  Goal:     得到一个能跑 `hexo server` 的最小站点，依赖版本可复现
  Read:     docs/plans/2026-08-29-hexo-butterfly-blog-design.md:87-97（4.2 本地环境）
            docs/plans/2026-08-29-hexo-butterfly-blog-design.md:98-128（4.3 站点结构与配置）
  Touch:    blog/（整目录新建）
  Contract:
    Node 取 22 LTS（与 Actions 侧保持一致，见 ADR 0002）
    blog/package.json 含 name / version / private / scripts 字段
    依赖安装使用 npm ci 语义（即 lock 文件必须存在并被提交）
    目录骨架：_config.yml、package.json、package-lock.json、source/、themes/
  Verify:   node -v && cd blog && npx hexo version
            → node 输出 v22.x；hexo 输出版本号，无 error
  Done:     hexo 命令可用，站点骨架齐全，lock 文件已生成

---

## 1.2 装 Butterfly 主题并锁定版本

- [x] 1.2 以 submodule 方式安装 Butterfly，指向具体 commit
  Goal:     站点应用 Butterfly 主题，且版本可复现、升级是显式动作
  Read:     docs/plans/2026-08-29-hexo-butterfly-blog-design.md:193-202（4.8 草稿与版本策略）
            docs/adr/0002-build-in-actions-preview-locally.md（本地 Node 与 Actions 一致的约束）
  Touch:    blog/themes/butterfly/、blog/_config.yml、blog/.gitmodules
  Contract:
    themes/butterfly 是 git submodule，不是普通目录
    submodule 指向具体 commit，而非跟踪分支
    _config.yml 中 theme 字段取值为 butterfly
    themes/butterfly/ 下不产生任何本地修改
  Verify:   cd blog && git submodule status && grep -E '^theme:' _config.yml
            → submodule 状态行以 commit hash 开头；grep 输出 theme: butterfly
  Done:     主题已应用，版本锁定，主题目录保持干净

---

## 1.3 配置主题：华丽档全套

- [x] 1.3 写入 Butterfly 视觉与功能配置
  Goal:     视觉达到华丽档，菜单与页面开关按设计全开，中文排版启用
  Read:     docs/plans/2026-08-29-hexo-butterfly-blog-design.md:129-150（4.4 华丽档明细）
            docs/plans/2026-08-29-hexo-butterfly-blog-design.md:213-222（4.10 导航与页面开关）
            docs/plans/2026-08-29-hexo-butterfly-blog-design.md:223-246（4.11 中文排版）
  Touch:    blog/_config.butterfly.yml
  Contract:
    布局：卡片式、圆角、双栏
    主题色：亮暗双套，跟随系统自动切换
    背景：动态彩带；鼠标：点击特效（烟花／爱心／文字三选一，先取其一）
    标题：打字机效果；加载：预加载动画加进度条
    图片：灯箱（Medium Zoom 或 Fancybox 二选一，先取其一）、封面图、懒加载
    分页：首页每页 6 篇
    菜单五项：首页、归档、分类、标签、关于（友链不加）
    页面开关：归档、分类、标签、RSS 全开
    中文排版：text-autospace: normal、text-spacing-trim: trim-start，代码块单独关闭
    移动端降级：窄屏关闭背景彩带与鼠标特效，保留灯箱与进度条
  Verify:   cd blog && npx hexo generate
            → 构建无 error，public/index.html 存在
  Done:     配置写入且构建通过；灯箱、鼠标特效、代码高亮主题三项为「先取其一」，待看到实际效果后再调

---

## 1.4 站点配置与产物校验

- [x] 1.4 填好 _config.yml 关键字段，校验产物结构
  Goal:     url/root/permalink/language/timezone 按设计落位，产物结构与根路径部署一致
  Read:     docs/plans/2026-08-29-hexo-butterfly-blog-design.md:77-86（4.1 路径冲突与解法）
            docs/plans/2026-08-29-hexo-butterfly-blog-design.md:98-128（4.3 站点结构与配置）
            docs/adr/0001-repo-named-username-github-io.md（root 取 / 的由来）
  Touch:    blog/_config.yml
  Contract:
    url:       https://<username>.github.io/
    root:      /
    permalink: posts/:title/
    language:  zh-CN
    timezone:  Asia/Shanghai
  Verify:   cd blog && grep -E '^(url|root|permalink|language|timezone):' _config.yml \
            && grep -o 'lang="[a-zA-Z-]*"' public/index.html | head -1 \
            && grep -o 'href="/css/[^"]*"' public/index.html | head -1
            → 五个字段取值如上；html 有 lang="zh-CN"；CSS 引用以 /css/ 开头（非 ./css/）
  Done:     产物符合根路径部署预期——同一份产物推到腾讯云和 GitHub Pages 两端都能用
