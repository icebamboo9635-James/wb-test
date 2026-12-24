# wb-test

用于验证和留存 **GitHub 与 WorkBuddy 联动**的完整配置与操作方法的练手仓库。

## 这个仓库做什么

- 打通本机 Git 与 GitHub 的 SSH 免密连接，实现「WorkBuddy 改本地文件 → 提交 → 推送」全流程自动化
- 记录从零配置的每一步，以及实际遇到的报错与排查方法
- 作为分支、提交、PR 等 Git 协作操作的练习场地

> 本仓库是测试与文档仓库，不含业务代码。

## 目录结构

```text
wb-test/
├── README.md                             # 本说明
└── docs/
    ├── quickstart.md                     # 三步上手验证清单
    └── GitHub-WorkBuddy-使用指南.md       # 完整配置与操作流程（含故障排查）
```

## 快速开始

已配好 SSH 的前提下，日常改文件只需三步：

```bash
cd "/Users/administrator/WorkBuddy/2026-12-24-20-03-54/wb-test"
git status && git diff
git add . && git commit -m "简要说明本次改动" && git push origin main
```

推送后可用 `git status -sb` 确认显示 `## main...origin/main`（已同步）。

想练习 PR 流程，先建分支再推送：

```bash
git checkout -b docs/my-change
# 改文件 → git add . && git commit -m "docs: 说明"
git push origin docs/my-change
```

然后到 GitHub 页面点 **Compare & pull request**。

## 当前状态

| 项目 | 状态 |
|---|---|
| 本地 Git + SSH 推送 | 已打通，免密，无需 token |
| 提交身份 | `icebamboo9635-James <icebamboo9635@gmail.com>` |
| WorkBuddy 预置 GitHub 连接器 | 仅只读公开仓库；写操作返回 403 |
| 自定义 `github-remote` MCP | 已写入配置，对话内写权限待确认 |

## 完整文档

配置清单、新电脑从零配置顺序、常见问题排查，见 [docs/GitHub-WorkBuddy-使用指南.md](docs/GitHub-WorkBuddy-使用指南.md)。
