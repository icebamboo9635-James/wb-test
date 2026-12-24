# GitHub 与 WorkBuddy 联动使用指南

> 基于 2026-12-24 在本机实测通过后整理，所有命令与结论均已核对。
> 适用账号：`icebamboo9635-James`（邮箱 `icebamboo9635@gmail.com`）

---

## 一、先弄清两条通道

| 通道 | 能做什么 | 当前状态 |
|---|---|---|
| **本地 Git + SSH（主力）** | clone / pull / push / 分支 / 提交，WorkBuddy 改本地文件后自动推送 | ✅ 已打通，免密 |
| **预置 GitHub 连接器** | 对话内直接读仓库、查提交、查 Issue/PR | ✅ 仅只读公开仓库；写操作返回 `403 Resource not accessible by integration` |
| **自定义 `github-remote` MCP** | 目标：对话内直接写 Issue / PR / 远端文件 | ⏳ 已写入配置，当前会话未加载出工具，待确认 |

**结论**：日常开发全部走「本地 Git + SSH」；对话内需要查远端信息时用只读连接器。自定义 MCP 的完整配置与启用方法见第三节。

---

## 二、本机已配好的环境（不要重复配置）

| 项目 | 实际值 / 位置 |
|---|---|
| git 版本 | `2.50.1 (Apple Git-155)` |
| 全局身份 | `user.name=icebamboo9635-James`，`user.email=icebamboo9635@gmail.com`（`~/.gitconfig`） |
| 凭据助手 | `credential.helper=osxkeychain` |
| SSH 私钥 | `~/.ssh/id_ed25519_wb`（权限 600） |
| SSH 公钥 | `~/.ssh/id_ed25519_wb.pub`，指纹 `SHA256:YHr9Eu17q5tTSTslCcUpO9G9yOAnq85gbBMxvzcebt0` |
| SSH 客户端配置 | `~/.ssh/config` 已指定 `Host github.com` 使用上述私钥 |
| 主机信任 | `~/.ssh/known_hosts` 已含 github.com 的 ed25519 主机密钥 |
| MCP 配置 | `~/.workbuddy/mcp.json`：`github-remote` → `https://api.githubcopilot.com/mcp/`（OAuth，无密钥），详见第三节 |
| 练手仓库 | 本地 `/Users/administrator/WorkBuddy/2026-12-24-20-03-54/wb-test` |
| 远程地址 | `git@github.com:icebamboo9635-James/wb-test.git` |

**验证成功的基准**：`ssh -T git@github.com` 返回 `Hi icebamboo9635-James!`；提交 `12eaf3a docs: 新增快速上手指南` 已推送并在远端核对到 `docs/quickstart.md`。

---

## 三、自定义 MCP（`github-remote`）详解

### 3.1 为什么需要它

预置的 `github` 连接器虽显示「已连接」，但只具备公开仓库只读权限：建仓库、写文件均返回 `403 Resource not accessible by integration`。若希望**在对话里直接建 Issue、提 PR、改远端文件**（不经过本地 Git），需要额外接入一个带写权限的 GitHub MCP。

### 3.2 配置文件内容与依据

文件位置：`~/.workbuddy/mcp.json`（当前已写入并通过 JSON 校验）：

```json
{
  "mcpServers": {
    "github-remote": {
      "type": "streamableHttp",
      "url": "https://api.githubcopilot.com/mcp/",
      "timeout": 30000
    }
  }
}
```

- `https://api.githubcopilot.com/mcp/` 来自 GitHub 官方 `github/github-mcp-server` 项目的 Remote MCP Server 方案，支持 OAuth 或 PAT，无需安装 Docker 或 npm 包。
- `mcpServers`、`type: streamableHttp`、`timeout` 符合 WorkBuddy 连接器文档的 MCP 配置规范。
- 服务器名用 `github-remote` 而非 `github`：避免与预置 `github` 连接器同名导致覆盖（同名时以插件配置为准），两者共存、互不干扰。
- 本配置**不含任何 Token**，采用 OAuth 授权（由浏览器完成 GitHub 登录）。

### 3.3 启用步骤（写完配置必须做）

1. 新配置不会自动生效。打开对话窗左下角「+」→ 连接器管理 → 右上角「自定义连接器」入口。
2. 找到 `github-remote`，点击「信任」启用配置。
3. 若显示「需要认证」，点击「连接」，按提示在浏览器完成 GitHub OAuth 授权。
4. 到「我的 MCP」查看连接状态与工具列表：显示「已连接」且能看到 GitHub 工具，才算真正生效。
5. 若当前会话仍未出现新工具，重开会话后再试（本指南整理时即处于「配置已写入、当前会话未加载出工具」的状态）。

### 3.4 若 OAuth 不可用：PAT 备选方案

GitHub 官方远程 MCP 也支持 Bearer Token。WorkBuddy 支持 `headers` 与 `${VAR_NAME}` 变量引用，配置可改为：

```json
{
  "mcpServers": {
    "github-remote": {
      "type": "streamableHttp",
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer ${GITHUB_PAT}"
      },
      "timeout": 30000
    }
  }
}
```

Token 生成路径：GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens；Resource owner 选 `icebamboo9635-James`，Repository access 只勾 `wb-test`，Permissions 按需给 Contents / Issues / Pull requests 读写。

**Token 只在本机按客户端提示填写，不要发到聊天里，也不要硬编码进配置文件。** 当前未启用此方案。

### 3.5 如何确认它真能写

生效后，让 WorkBuddy 执行一条最小写操作验证，例如：

> 在 wb-test 里新增 `docs/mcp-check.md`，内容写一行「MCP 写入验证」

成功后用只读连接器或 `git pull` 核对远端文件；若仍报 `403`，说明授权未带上写权限，回到 3.4 检查 Token 作用域或 OAuth 授权范围。

### 3.6 三条通道的分工

| 需求 | 用哪条 |
|---|---|
| 本地开发、批量改文件、跑测试、提交推送 | 本地 Git + SSH（已验证稳定，主力） |
| 对话内直接建 Issue / PR、改远端单文件、查 CI 状态 | `github-remote` MCP（待验证） |
| 只读查询（读仓库、查提交、查 Issue/PR） | 预置 `github` 连接器 |

---

## 四、日常开发固定流程（照抄即可）

### 1. 让 WorkBuddy 改本地文件
直接说明仓库路径和要改的内容，例如：
> 在 `/Users/administrator/WorkBuddy/2026-12-24-20-03-54/wb-test` 里新增 `docs/xxx.md`，内容是……

### 2. 核对改动
```bash
cd "/Users/administrator/WorkBuddy/2026-12-24-20-03-54/wb-test"
git status              # 看改了哪些文件
git diff                # 看具体改动（注意：未跟踪的新文件不显示）
```

### 3. 提交并推送（免密，无需 token）
```bash
git add .
git commit -m "简要说明本次改动"
git push origin main
```

### 4. 核对是否同步
```bash
git status -sb          # 显示 ## main...origin/main 即为已同步
```
也可以让 WorkBuddy 用只读连接器核对远端文件和提交记录。

---

## 五、想按 PR 流程协作时（不直接推 main）

```bash
cd "/Users/administrator/WorkBuddy/2026-12-24-20-03-54/wb-test"
git checkout -b docs/my-change      # 建并切到新分支
# 改文件 → git add . → git commit -m "docs: 说明"
git push origin docs/my-change
```
然后到 GitHub 仓库页面点 **Compare & pull request**，审查 diff 后再合并。

---

## 六、换新电脑 / 重建环境时，从零配置顺序

1. 安装 git，并配置身份：
   ```bash
   git config --global user.name "icebamboo9635-James"
   git config --global user.email "icebamboo9635@gmail.com"
   git config --global credential.helper osxkeychain
   ```
2. 生成专用 SSH 密钥（不覆盖已有密钥）：
   ```bash
   mkdir -p ~/.ssh && chmod 700 ~/.ssh
   ssh-keygen -t ed25519 -N "" -C "icebamboo9635@gmail.com" -f ~/.ssh/id_ed25519_wb
   ```
3. 把公钥 `~/.ssh/id_ed25519_wb.pub` 的完整内容添加到 https://github.com/settings/keys → New SSH key
4. 配置 `~/.ssh/config`（权限 600）：
   ```
   Host github.com
     HostName github.com
     User git
     IdentityFile ~/.ssh/id_ed25519_wb
     IdentitiesOnly yes
   ```
5. 首次连接确认主机密钥（或直接 `ssh -T git@github.com` 输入 yes）
6. 自测：`ssh -T git@github.com` → 应返回 `Hi icebamboo9635-James!`
7. 克隆仓库：
   ```bash
   git clone git@github.com:icebamboo9635-James/wb-test.git
   ```
8. 如需对话内写权限，按第三节配置并启用 `github-remote` MCP。

---

## 七、常见故障与排查（本次全部实际遇到并处理过）

| 现象 | 原因 | 处理 |
|---|---|---|
| 建仓库 / 写文件报 `403 Resource not accessible by integration` | 预置连接器只有只读权限 | 走本地 Git + SSH，或按第三节启用自定义 MCP |
| `fatal: could not read Username for 'https://github.com'` | HTTPS 推送且非交互终端无法输入凭据，或钥匙串无凭据 | 改用 SSH remote：`git remote set-url origin git@github.com:icebamboo9635-James/wb-test.git` |
| `Permission denied (publickey)` | GitHub 账号里没有这把公钥，或粘错账号 | 核对 `ssh-keygen -lf ~/.ssh/id_ed25519_wb.pub` 的指纹与 GitHub Keys 页面是否一致；用 `ssh -v -T git@github.com` 看客户端发送了哪把密钥 |
| `Host key verification failed` | 首次连接未写入 known_hosts | 执行 `ssh-keyscan -t ed25519 github.com >> ~/.ssh/known_hosts`，或手动 `ssh -T git@github.com` 输 yes |
| commit 作者显示 `administrator@xxx.local` | 未配置 `user.name`/`user.email`，git 自动推断 | 先配身份，未推送的提交用 `git commit --amend --reset-author --no-edit` 修正 |
| `git diff` 看不到新加的文件 | 未跟踪文件默认不进 diff | 先 `git add -N 文件路径` 再 `git diff`，或直接 `git add .` |
| 本地提示 `ahead 1` | 有提交未推送 | 执行 `git push origin main` |
| 自定义 MCP 已配置但对话里找不到工具 | 未点「信任/连接」或当前会话未加载 | 按 3.3 启用，必要时重开会话 |

---

## 八、安全边界

- **公钥可以公开，私钥绝不能外发**；`~/.ssh/id_ed25519_wb` 保持 600 权限。
- **Token / 密码不要发到聊天里**，只在本机配置和 GitHub 网页操作。
- 写操作（改文件、合并 PR、删文件）先看 diff 再执行。
- 正式项目不要直接在 `main` 上改，按第五节走分支 + PR。
