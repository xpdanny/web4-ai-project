# GitHub 使用速查

本文档汇总常用 Git 与 GitHub 操作，以及 GitHub MCP（Copilot/Agent）相关接口用法，便于团队快速参考。

## 核心概念
- 仓库（Repository）：代码与历史记录的远程/本地存储。
- 分支（Branch）：并行开发线路，常见 `main`、`feature/*`。
- 提交（Commit）：保存变更的快照。
- Pull Request（PR）：请求将某分支合并到目标分支，通常用于代码审查。
- Issue：用于追踪 bug、任务或讨论。

## 快速上手（本地 Git）
- 安装 Git（Debian/Ubuntu）：
```bash
sudo apt install git
```
- 配置用户信息：
```bash
git config --global user.name "你的名字"
git config --global user.email "you@example.com"
```
- 生成并添加 SSH Key（推荐）：
```bash
ssh-keygen -t ed25519 -C "you@example.com"
# 将 ~/.ssh/id_ed25519.pub 的内容添加到 GitHub -> Settings -> SSH and GPG keys
```

## 常用命令速查

### 📦 克隆与初始化
- `git clone` - 将仓库克隆到新目录
- `git init` - 创建空仓库或重新初始化现有仓库

### 🔧 处理当前变更 (Work on the current change)
- `git add` - 将文件内容添加到暂存区
- `git mv` - 移动或重命名文件、目录或符号链接
- `git restore` - 恢复工作区文件
- `git rm` - 从工作区和索引中删除文件

### 📜 查看历史和状态 (Examine the history and state)
- `git bisect` - 使用二分查找找到引入 bug 的提交
- `git diff` - 显示提交之间、提交和工作区之间的差异
- `git grep` - 打印匹配模式的行
- `git log` - 显示提交日志
- `git show` - 显示各种类型的对象
- `git status` - 显示工作区状态

### 🌿 管理历史 (Grow, mark and tweak your common history)
- `git branch` - 列出、创建或删除分支
- `git commit` - 记录变更到仓库
- `git merge` - 合并两个或多个开发历史
- `git rebase` - 在另一个基础提示上重新应用提交
- `git reset` - 重置当前 HEAD 到指定状态
- `git switch` - 切换分支
- `git tag` - 创建、列出、删除或验证带 GPG 签名的标签

### 🤝 协作 (Collaborate)
- `git fetch` - 从另一个仓库下载对象和引用
- `git pull` - 从另一个仓库或本地分支获取并集成
- `git push` - 更新远程引用及相关对象

### 快速参考
- 克隆仓库： `git clone git@github.com:username/repo.git`
- 查看状态： `git status`
- 暂存变更： `git add <file>` 或 `git add .`
- 提交： `git commit -m "短描述"`
- 推送： `git push origin <branch>`
- 拉取更新： `git pull origin main`
- 查看历史： `git log --oneline --graph --all`
- 临时保存： `git stash`
- 删除本地分支： `git branch -d feature/xxx`

## 分支与 Pull Request 流程（建议）
1. 新建分支： `git checkout -b feature/xxx`
2. 本地开发并 commit。
3. 推送分支： `git push -u origin feature/xxx`
4. 在 GitHub 上新建 PR，添加 reviewers 与描述。
5. 代码审查通过后合并并在本地更新 `main`：
```bash
git checkout main
git pull origin main
git branch -d feature/xxx
```

## 协作与 Issue 管理
- 使用 Issue 记录任务/bug，添加 labels、assignees、projects。
- 在 PR 中做代码审查并回复评论，按建议修改后重新 push 到相同分支，PR 会自动更新。
- 对重要分支启用保护（protected branches），强制通过 CI 与审查后才能合并。

## CI/CD 与 Releases
- 使用 GitHub Actions（`.github/workflows/`）实现自动化测试、构建与发布。
- 使用 Tag 与 Release 打包发布版本，记录发布说明。

## GitHub MCP / Copilot Agent 常用接口（说明与示例参数）
> 下面列出的是可通过 MCP 调用的常见接口名称与用途，便于在自动化脚本或集成中使用。

- 创建分支： `mcp_io_github_git_create_branch`
  - 关键参数： `branch`, `from_branch`（可选）, `owner`, `repo`

- 创建或更新单个文件： `mcp_io_github_git_create_or_update_file`
  - 关键参数： `branch`, `path`, `content`, `message`, `owner`, `repo`
  - 用途： 在远程仓库添加/修改并提交文件。

- 批量推送多个文件（一次提交）： `mcp_io_github_git_push_files`
  - 关键参数： `branch`, `files`（每项有 `path` 与 `content`）, `message`, `owner`, `repo`

- 创建 Pull Request： `mcp_io_github_git_create_pull_request`
  - 关键参数： `head`（分支）, `base`（目标分支，如 `main`）, `title`, `body`, `owner`, `repo`

- 让 Copilot agent 生成实现并创建 PR： `mcp_io_github_git_create_pull_request_with_copilot`
  - 关键参数： `owner`, `repo`, `title`, `problem_statement`, `base_ref`（可选）
  - 用途： 提供问题描述，agent 在指定基线上生成实现并发起 PR。

- 指派 Copilot 处理 Issue： `mcp_io_github_git_assign_copilot_to_issue`
  - 关键参数： `issue_number`, `owner`, `repo`, 可选 `base_ref`, `custom_instructions`

- 查询 agent 作业状态： `mcp_io_github_git_get_copilot_job_status`
  - 关键参数： `id`（job id 或 PR 编号）, `owner`, `repo`

## 示例：用 `mcp_io_github_git_push_files` 上传两个文件并创建 PR（参数结构）
```json
{
  "branch": "feature/add-docs",
  "files": [
    {"path": "docs/intro.md", "content": "# 说明\n..."},
    {"path": "README.md", "content": "# 项目说明\n..."}
  ],
  "message": "Add docs",
  "owner": "username",
  "repo": "repo-name"
}
```

随后可调用 `mcp_io_github_git_create_pull_request` 发起 PR：
```json
{
  "head": "feature/add-docs",
  "base": "main",
  "title": "Add documentation",
  "body": "新增项目文档和 README",
  "owner": "username",
  "repo": "repo-name"
}
```

## 安全与最佳实践
- 自动生成的改动应由人工审查后再合并，尤其是 agent/AI 提交的代码。
- 确保调用 MCP 接口的凭据拥有最低权限原则（只授予必要的写权限）。
- 在自动化脚本中记录操作日志及变更摘要，便于审计与回滚。

---

更新时间：2026-03-04
 