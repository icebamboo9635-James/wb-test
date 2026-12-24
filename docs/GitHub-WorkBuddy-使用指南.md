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

**结论**：日常开发全部走「本地 Git + SSH」；对话内需要查远端信息时用只读连接器。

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
| MCP 配置 | `~/.workbuddy/mcp.json`：`github-remote` → `https://api.githubcopilot.com/mcp/`（OAuth，无密钥） |
| 练手仓库 | 本地 `/Users/administrator/WorkBuddy/2026-12-24-20-03-54/wb-test` |
| 远程地址 | `git@github.com:icebamboo9635-James/wb-test.git` |

**验证成功的基准**：`ssh -T git@github.com` 返回 `Hi icebamboo9635-James!`；提交 `12eaf3a docs: 新增快速上手指南` 已推送并在远端核对到 `docs/quickstart.md`。

---

## 三、日常开发固定流程（照抄即可）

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

## 四、想按 PR 流程协作时（不直接推 main）

```bash
cd "/Users/administrator/WorkBuddy/2026-12-24-20-03-54/wb-test"
git checkout -b docs/my-change      # 建并切到新分支
# 改文件 → git add . → git commit -m "docs: 说明"
git push origin docs/my-change
```
然后到 GitHub 仓库页面点 **Compare & pull request**，审查 diff 后再合并。

---

## 五、换新电脑 / 重建环境时，从零配置顺序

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

---

## 六、常见故障与排查（本次全部实际遇到并处理过）

| 现象 | 原因 | 处理 |
|---|---|---|
| 建仓库 / 写文件报 `403 Resource not accessible by integration` | 预置连接器只有只读权限 | 走本地 Git + SSH，不依赖连接器写权限 |
| `fatal: could not read Username for 'https://github.com'` | HTTPS 推送且非交互终端无法输入凭据，或钥匙串无凭据 | 改用 SSH remote：`git remote set-url origin git@github.com:icebamboo9635-James/wb-test.git` |
| `Permission denied (publickey)` | GitHub 账号里没有这把公钥，或粘错账号 | 核对 `ssh-keygen -lf ~/.ssh/id_ed25519_wb.pub` 的指纹与 GitHub Keys 页面是否一致；用 `ssh -v -T git@github.com` 看客户端发送了哪把密钥 |
| `Host key verification failed` | 首次连接未写入 known_hosts | 执行 `ssh-keyscan -t ed25519 github.com >> ~/.ssh/known_hosts`，或手动 `ssh -T git@github.com` 输 yes |
| commit 作者显示 `administrator@xxx.local` | 未配置 `user.name`/`user.email`，git 自动推断 | 先配身份，未推送的提交用 `git commit --amend --reset-author --no-edit` 修正 |
| `git diff` 看不到新加的文件 | 未跟踪文件默认不进 diff | 先 `git add -N 文件路径` 再 `git diff`，或直接 `git add .` |
| 本地提示 `ahead 1` | 有提交未推送 | 执行 `git push origin main` |

---

## 七、安全边界

- **公钥可以公开，私钥绝不能外发**；`~/.ssh/id_ed25519_wb` 保持 600 权限。
- **Token / 密码不要发到聊天里**，只在本机配置和 GitHub 网页操作。
- 写操作（改文件、合并 PR、删文件）先看 diff 再执行。
- 正式项目不要直接在 `main` 上改，按第四节走分支 + PR。
