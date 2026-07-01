---
name: harness-top-stars-maintainer
description: 维护 GitHub 高星 Harness 精选列表仓库。当用户提到「更新 harness-top-stars」、「维护 wind8ai 的 Harness 列表」、「检查 harness 仓库星数变化」、「整理 harness-top-stars」时触发。执行抓取、排序、作者简介、描述更新、收录规则检查、提交推送等完整维护流程。
---

# harness-top-stars-maintainer

维护 [wind8ai/harness-top-stars](https://github.com/wind8ai/harness-top-stars) 列表仓库的标准流程。

## Monorepo 布局

本 skill 由 [top-stars-ops](https://github.com/wind8ai/top-stars-ops) monorepo 编排：

| 路径 | 远程 |
|------|------|
| `lists/harness-top-stars/` | `git@github.com:wind8ai/harness-top-stars.git` |
| `maintainers/harness-top-stars-maintainer/` | `git@github.com:wind8ai/harness-top-stars-maintainer.git` |

```bash
git clone --recurse-submodules git@github.com:wind8ai/top-stars-ops.git
cd top-stars-ops/lists/harness-top-stars
```

## 仓库信息

- **正式列表上限**：24 个
- **候选池上限**：24 个（正式 24 + 候选 24 = 48）
- **排序规则**：按 GitHub Star 总数倒序
- **星数展示**：量级格式（354k、141k...）
- **授权协议**：CC BY-SA 4.0
- **维护者**：wind8

---

## 收录规则摘要

### 来源

- 仅收录 wind8ai GitHub Stars 中 `Harness` 列表的仓库
- 地址：https://github.com/stars/wind8ai/lists/harness
- **注意**：列表有分页，必须翻完所有页

### 收录条件

1. 以 wind8ai 的 star 为准，star 即收录，无需二次判断
2. 已公开（public repo）
3. Star ≥ 500（除非有特殊代表性）
4. 正式列表上限 **24 个**；其余进候选池

### 剔除规则

- 剔除时在 README.md 对应条目**标题**旁注明 `❌ [YYYY-MM-DD] 原因`
- 候选池上限 24 个，超出按星数淘汰最低者

---

## README 条目格式

### 正式列表（Top 24）

```markdown
## N. owner/repo-name (Xk ⭐)

**🔗** https://github.com/owner/repo  
**🍴** Fork Xk | **🔄** Updated YYYY-MM-DD  
**👤** 作者简介（1句话）

> 仓库描述（精炼到 1-2 句话）
```

### 候选池

```markdown
## 候选池

| # | 项目 | 链接 | 星数 | 说明 |
|---|------|------|------|------|
| 1 | owner/repo-name | https://github.com/owner/repo | Xk ⭐ | 一句话描述 |
```

---

## 双语策略

- **README.md** 与 **README.en.md** 必须同步，同一 commit 提交

---

## 维护流程

### Step 1：拉取最新

```bash
cd top-stars-ops/lists/harness-top-stars
git pull
```

### Step 2：抓取列表（翻完所有页）

1. 访问 https://github.com/stars/wind8ai/lists/harness
2. 核对星数变化、新增/剔除项
3. 整理变化清单，**等八风确认后再写文件**

### Step 3：更新并提交

```bash
git add README.md README.en.md
git commit -m "chore: update harness-top-stars YYYY-MM-DD"
git push
```

---

## Git 身份

列表仓提交使用 wind8ai 身份（`~/.gitconfig-wind8ai`）。
