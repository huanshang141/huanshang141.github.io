# huanshang141.github.io

个人博客，Hexo + Butterfly（git submodule），构建由 GitHub Actions 完成，本地只做预览与调样式。

## 环境要求

- **Node 22 LTS**（与 Actions 构建环境保持一致，见 `docs/adr/0002`）
- npm（随 Node 附带）
- WSL / Linux 原生文件系统运行（项目必须在 `~` 下，不要放 `/mnt/` 跨系统挂载路径——npm 慢十倍且文件监听失效）

## 首次搭建

```bash
git clone git@github.com:huanshang141/huanshang141.github.io.git
cd huanshang141.github.io

# 初始化主题 submodule（必须，否则 themes/butterfly 是空目录）
git submodule update --init

# 安装依赖（严格按 lock 文件语义，Node 22 下执行）
npm install
```

验证：

```bash
node -v                          # v22.x
git submodule status             # 736a155 开头，行首无 - 号
./node_modules/.bin/hexo version # hexo 8.1.2
```

## 本地预览

```bash
# 起本地服务，http://localhost:4000，改动配置/文章后刷新即见（调样式秒级热更新）
./node_modules/.bin/hexo server

# 预览草稿（front matter 带 draft: true 的文章，线上不渲染）
./node_modules/.bin/hexo server --draft
```

预览注意事项：

- 文章图片走 Cloudflare R2 图床（步 5 配好后），断网时预览看不到图是已知取舍
- 华丽档动效（彩带、烟花）在窄屏自动关闭，预览移动端降级效果时把窗口压窄即可

## 构建

```bash
# 产物输出到 public/，正式发布由 Actions 构建并推送，本地构建只用于校验
./node_modules/.bin/hexo clean
./node_modules/.bin/hexo generate
```

校验产物要点（详见 `docs/plans/...-blog-design.md` 第六节验证表）：

- `public/index.html` 的 CSS 引用是 `/css/...`（根路径），不是 `./css/...`
- `<html lang="zh-CN">` 存在
- `public/atom.xml` 存在（RSS）

## 部署

构建只发生在 GitHub Actions，**本地不产出发布产物**。push 到 `main` 即触发；不改内容也要重跑时，去 Actions 页面手动 `Run workflow`（`workflow_dispatch`）。

工作流：`.github/workflows/deploy.yml`，一个 build job 产出 `public/`，两个部署 job 并行分发。

### 首次启用 GitHub Pages（一次性手动，代码代替不了）

Settings → Pages → **Source 选 GitHub Actions** → Save。

不做这一步，`Configure Pages` 那一步会报 `Get Pages site failed`——Pages 的发布源必须先人工指定一次，之后才是工作流说了算。

站点地址是 `https://huanshang141.github.io/`。仓库命名为 `<username>.github.io`（用户页仓库）后 Pages 不加子路径，站点落在根路径，与境内入口一致，所以 `_config.yml` 里 `root: /` 两边通用（见 `docs/adr/0001`）。

### 境内入口（可选，配好 Secrets 自动启用）

Settings → Secrets and variables → Actions：

| Secret | 值 |
|---|---|
| `SSH_PRIVATE_KEY` | 登录服务器的私钥全文 |
| `SSH_HOST` | `user@host`，如 `root@106.55.47.198` |
| `REMOTE_DIR` | `/opt/site/public` |
| `SSH_PORT` | 可选，默认 22 |

**开关就是 `SSH_HOST` 本身**：填了境内部署自动开始干活，没填则这个 job 的所有步骤整条跳过，Pages 不受影响。不需要额外配任何 Variable。

> 踩过的坑：开关最早写成 job 级的 `if: ${{ secrets.SSH_HOST != '' }}`，结果**整个工作流编译失败、一个 job 都不生成**——因为 `secrets` 上下文在 `jobs.<job_id>.if` 里不可用（GitHub 官方「Contexts → Context availability」表）。现象是 run 0 秒结束、0 个 job、注册名显示成文件路径 `.github/workflows/deploy.yml` 而不是 `name: Deploy`，极易误判成主题或依赖问题。现在的写法是走 `jobs.<job_id>.env`（可读 secrets）→ `steps.if`（可读 env）中转。

两个部署 job 相互独立：rsync 挂了只是境内停在上一版，Pages 照常更新（反向不成立，见设计文档 4.5）。rsync 带 `--delete`，前置有产物校验——文件数少于 10 就拒绝同步，避免残缺产物把线上清空。

## 目录与配置约定

```
├── _config.yml            # Hexo 站点配置
├── _config.butterfly.yml  # Butterfly 主题配置（所有视觉定制只写这里）
├── .github/workflows/     # Actions：云端构建 + 双边部署
├── images-original/       # 图片原稿，进版本控制，不进构建产物
├── source/
│   ├── _posts/            # 文章原稿
│   └── css/               # 站点自定义样式（经 inject 引入）
├── themes/butterfly/      # 主题 submodule，锁定 736a155
└── docs/                  # 设计文档、任务契约、ADR、执行日志
```

**铁律：绝不修改 `themes/butterfly/` 下的任何文件。** Hexo 自动合并站点根目录的 `_config.butterfly.yml` 且优先级更高；改主题源码会让升级变成逐文件手工合并。

## 写文章

```bash
./node_modules/.bin/hexo new "文章标题"   # 生成到 source/_posts/
```

front matter 必填 `title` 和 `date`；未发布前想本地预览就写 `draft: true`。

## 常用命令速查

| 命令 | 作用 |
|---|---|
| `hexo server` | 本地预览（localhost:4000） |
| `hexo server --draft` | 预览含草稿 |
| `hexo generate` | 构建产物到 `public/` |
| `hexo clean` | 清掉 `db.json` 与 `public/`（改完主题配置不生效时先跑它） |
| `git submodule update --init` | clone 后初始化主题 |
