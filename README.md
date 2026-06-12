# Mirror GitHub to Gitee

自动将 GitHub 上 `nothing248` 账户的公开仓库镜像同步到 Gitee `self_5` 账户。

## 功能

- 自动获取 GitHub 账户下的公开、非 Fork 仓库列表
- 将仓库镜像同步到 Gitee
- 支持黑名单排除不需要同步的仓库

## 触发方式

| 触发条件 | 说明 |
|---|---|
| `push` | 推送到 `master` 分支时触发 |
| `schedule` | 每天 UTC 00:00（北京时间 08:00）定时触发 |

## 配置 Secrets

在 GitHub 仓库的 **Settings → Secrets and variables → Actions** 中添加以下 Secrets：

| Secret | 说明 |
|---|---|
| `REPO_LIST_TOKEN` | GitHub Personal Access Token，需具备 `repo` 读取权限 |
| `GITEE_PRIVATE_KEY` | Gitee SSH 私钥，用于推送代码 |
| `GITEE_TOKEN` | Gitee API Token，用于自动创建目标仓库 |

## 黑名单

以下仓库已被排除，不会同步：

- `nothing248.github.io`
- `github-mirror-gitee`（本仓库）

如需添加更多排除项，编辑 `.github/workflows/mirror-to-gitee.yml` 中的 `black_list` 字段，多个仓库用逗号分隔。

## 参考

- [hub-mirror-action](https://github.com/Yikun/hub-mirror-action) — 镜像同步核心 Action
- [repo-list-generator](https://github.com/yi-Xu-0100/repo-list-generator) — 仓库列表生成器
