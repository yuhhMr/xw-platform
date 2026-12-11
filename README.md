# XW Platform（玄武平台）

前后端分离 + 移动端的管理平台主仓库，通过 **Git Submodules** 管理三个独立子仓库。

## 项目结构

| 子仓库 | 目录 | 远程地址 | 技术栈 / 说明 |
|---|---|---|---|
| xw-platform | `./` | `https://github.com/yuhhMr/xw-platform.git` | 主仓库：子模块引用、`docs/` 文档、`docker-compose.yml` |
| end | `end/` | `git@github.com:yuhhMr/xw.git` | Spring Boot 3.4.5 + Java 21 + MyBatis-Flex 单体后端，包名 `com.byteloop.xw` |
| front | `front/` | `git@github.com:yuhhMr/xw-web.git` | Web 管理端前端（TypeScript） |
| mobile | `mobile/` | `git@github.com:yuhhMr/xw-uniapp.git` | uniapp-x 多端移动端 |

> 子仓库是**独立的 Git 仓库**：提交、分支、标签都在各自仓库内完成；主仓库只记录每个子仓库当前的 commit 指针。不要把子仓库当普通目录用 `git add` 逐个提交文件。

## 文档索引

| 分类 | 文档 |
|---|---|
| 概览 | [项目背景与需求分析](docs/overview/项目背景与需求分析.md) · [开发规范](docs/overview/开发规范.md) |
| 架构 | [总体架构设计](docs/architecture/总体架构设计.md) · [详细设计](docs/architecture/详细设计.md) · [数据库设计](docs/architecture/数据库设计.md) · [约束指标索引](docs/architecture/约束指标索引.md) |
| 接口 | [接口文档](docs/api/接口文档.md) |
| 部署运维 | [部署手册](docs/deployment/部署手册.md) · [运维手册](docs/deployment/运维手册.md) |

---

## 一、项目管理

### 1.1 分支模型

| 分支 | 用途 | 规则 |
|---|---|---|
| `main` | 主分支 | 随时可发布，禁止直接推送，仅接受 MR/PR 合入 |
| `feature/*` | 功能开发 | 从 `main` 切出，完成后合回 `main` |
| `fix/*` | 缺陷修复 | 从 `main` 切出，修复后合回 `main` |
| `docs/*` | 文档变更 | 影响架构/接口/部署说明的改动走该分支 |

分支模型在主仓库与三个子仓库中**保持一致**；一个功能涉及多个仓库时，各仓库使用同名分支（如 `feature/auth-sms`），便于对照审查与回滚。

### 1.2 提交规范

采用 Conventional Commits：`<type>(<scope>): <subject>`。

| type | 说明 |
|---|---|
| feat | 新功能 |
| fix | 缺陷修复 |
| docs | 文档变更 |
| style | 代码格式（不影响逻辑） |
| refactor | 重构 |
| perf | 性能优化 |
| test | 测试相关 |
| chore | 构建 / 工具 / 依赖 / 子模块引用 |

**scope**：

- 后端：`auth`、`user`、`role`、`menu`、`org`、`dict`、`config`、`notice`、`log`、`monitor`、`job`、`gen`、`bigscreen`、`deps`、`ci`
- 前端：`web`、`mobile`、`comp`、`api`、`store`
- 顶层：`submodule`、`docs`、`docker`

示例：

```
feat(auth): 手机号验证码登录

- 新增 /auth/sms/send 与 /auth/login/phone 端点
- 默认验证码输出到日志，生产可切换真实短信服务

Closes #12
```

### 1.3 跨仓库改动流程

1. 在子仓库切功能分支开发，**先**在子仓库提交并推送。
2. 回到主仓库，提交子模块引用更新：`chore(submodule): 更新 end 子模块引用`。
3. 主仓库与子仓库各自发起 MR/PR，评审通过后合入 `main`。
4. 发布时在主仓库打 `vX.Y.Z` 标签，并确保子模块指针指向已合入 `main` 的提交。

### 1.4 提交前自检

| 仓库 | 命令 |
|---|---|
| end | `mvn test`（含 ArchUnit 架构测试） |
| front | `npm run typecheck && npm run lint` |
| mobile | `node scripts/check.mjs` |
| 主仓库 | `git submodule status` 无异常、`docs/` 与代码改动同步 |

---

## 二、Git 仓库管理

### 2.1 首次克隆

```bash
# 连同子仓库一起克隆（推荐）
git clone --recurse-submodules https://github.com/yuhhMr/xw-platform.git

# 已克隆但子目录为空时补初始化
git submodule update --init --recursive

# 子仓库较多时可并行拉取
git submodule update --init --recursive --jobs 8
```

### 2.2 推荐配置

```bash
# 所有支持子模块的命令自动递归（fetch/pull/checkout 等）
git config --global submodule.recurse true
# 主仓库 diff 时显示子模块 commit 日志，而不是仅一行哈希
git config --global diff.submodule log
# git status 中汇总子模块变更
git config --global status.submoduleSummary true
```

### 2.3 日常同步

```bash
# 主仓库 + 所有子仓库一起拉取
git pull --recurse-submodules

# 让子仓库跟进各自远程跟踪分支的最新提交（会改变主仓库记录之外的工作区）
git submodule update --remote --merge

# 只更新指定子仓库
git submodule update --init --remote end
```

> `git submodule update --remote` 只改工作区，不会自动提交主仓库的指针变更；确认无误后需在主仓库 `git add <path>` 并提交。

### 2.4 子仓库命令速查

| 场景 | 命令 |
|---|---|
| 查看子仓库状态与指针 | `git submodule status`（行首 `-` 表示未初始化，`+` 表示工作区与主仓库记录不一致） |
| 查看主仓库记录 vs 工作区差异 | `git diff --submodule=log` |
| 初始化全部子仓库 | `git submodule update --init --recursive` |
| 更新全部到远程最新 | `git submodule update --remote --merge` |
| 递归切换分支 | `git submodule foreach 'git switch main'` |
| 批量创建功能分支 | `git submodule foreach 'git switch -c feature/xxx'` |
| 批量拉取（仅快进） | `git submodule foreach 'git pull --ff-only'` |
| 查看各子仓库当前分支 | `git submodule foreach 'git branch --show-current'` |
| 查看各子仓库工作区状态 | `git submodule foreach 'git status -sb'` |
| 批量提交并推送 | `git submodule foreach 'git add -A && git commit -m "fix: xxx" && git push'` |
| 同步 `.gitmodules` 中的 URL | `git submodule sync --recursive` |
| 添加新子仓库 | `git submodule add <仓库地址> <目录>` |
| 删除子仓库 | `git submodule deinit -f <目录>` → `git rm -f <目录>` → `rm -rf .git/modules/<目录>` |

> `git submodule foreach` 会进入**已初始化**的子仓库执行命令；未初始化的子仓库会被跳过。批量提交/推送前先用 `git submodule foreach 'git status -sb'` 确认改动范围。

### 2.5 子仓库内独立操作

子仓库就是普通 Git 仓库，可直接进出操作：

```bash
cd end
git switch main              # 离开 detached HEAD
git switch -c feature/xxx
# ... 开发、提交 ...
git push -u origin feature/xxx

cd ..
git add end
git commit -m "chore(submodule): 更新 end 子模块引用"
git push
```

### 2.6 常见问题

| 现象 | 原因 | 处理 |
|---|---|---|
| `end/`、`front/`、`mobile/` 目录为空 | 克隆时未初始化子模块 | `git submodule update --init --recursive` |
| `git submodule status` 行首是 `-` | 子仓库未初始化 | 同上 |
| 子仓库处于 `HEAD detached` | 子模块默认检出主仓库记录的 commit，属正常状态 | 需要改动时先 `git switch main` 或新建分支 |
| 主仓库出现 `modified: end (new commits)` | 子仓库指针前移，尚未提交引用 | 确认后 `git add end` 并 `git commit` |
| 子仓库改动推送后未生效 | 只推了子仓库，未更新主仓库指针 | 在主仓库提交子模块引用并推送 |
| 主仓库指针指向的 commit 在子仓库找不到 | 子仓库尚未推送该 commit | 先在子仓库推送，再拉取主仓库 |
| CI 检出子目录为空 | 流水线未递归检出子模块 | 检出步骤加 `submodules: recursive` 或 `git submodule update --init --recursive` |
