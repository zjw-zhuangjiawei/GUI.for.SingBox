# 从上游更新（fork 同步流程）

本仓库是 `GUI-for-Cores/GUI.for.SingBox` 的 fork。日常更新走 **merge**，不要 rebase，
这样上游历史保持完整，冲突只需解决一次。

| remote | 指向 |
| --- | --- |
| `origin` | 自己的 fork（`git@github.com:zjw-zhuangjiawei/GUI.for.SingBox.git`） |
| `upstream` | 上游（`git@github.com:GUI-for-Cores/GUI.for.SingBox.git`） |

## 一次性配置

```bash
git remote add upstream git@github.com:GUI-for-Cores/GUI.for.SingBox.git
git config pull.rebase false      # 合并而非变基
```

## 更新流程

```bash
# 1. 确保工作区干净
git status --short --branch

# 2. 拉取上游（带 --prune 清掉已删除的分支，顺带取 tag）
git fetch upstream --prune

# 3. 先看要合进来什么，再决定合不合
git log --oneline HEAD..upstream/main
git rev-list --count HEAD..upstream/main

# 4. 合并
git merge upstream/main --no-edit

# 5. 构建（见 README：wails3 build，或 task build）
wails3 build

# 6. 安装并重启
mkdir -p ~/.local/opt/gui-for-singbox
systemctl --user stop 'app-gui\x2dfor\x2dsingbox@autostart.service'
cp build/bin/GUI.for.SingBox ~/.local/opt/gui-for-singbox/GUI.for.SingBox
systemctl --user start 'app-gui\x2dfor\x2dsingbox@autostart.service'

# 7. 推到自己的 fork
git push origin main
```

构建产物在 `build/bin/GUI.for.SingBox`。构建细节见 `README.md` 与 `build/README.md`。
