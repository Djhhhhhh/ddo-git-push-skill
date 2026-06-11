# git-push Skill

实现自动化 Git 提交和推送工作流。

## 功能特性

- ✅ 自动暂存所有更改 (`git add -A`)
- ✅ 智能生成符合 Conventional Commits 规范的提交信息
- ✅ 自动生成变更日志文件
- ✅ 一键完成提交并推送到远程仓库
- ✅ 详细的执行报告（文件数量、耗时等）

## 安装

将 `SKILL.md` 文件放置到技能目录中：

```bash
# 项目级别（推荐）
mkdir -p .claude/skills
cp SKILL.md .claude/skills/git-push.md

# 或用户级别
mkdir -p ~/.claude/skills
cp SKILL.md ~/.claude/skills/git-push.md
```

## 使用方法

```
/gitpush
```

技能将自动执行以下流程：

1. **检查仓库规则** — 读取并执行仓库中的前置检查
2. **检查 Git 状态** — 确认是否有可提交的内容
3. **暂存更改** — 执行 `git add -A`
4. **获取变更信息** — 统计文件变更和代码行数
5. **生成提交信息** — 基于变更内容自动生成
6. **生成变更日志** — 保存到 `docs/change-logs/` 目录
7. **提交并推送** — 执行 commit 和 push

## 提交信息格式

```
<type>(scope): <subject>

- 变更点1
- 变更点2
- 变更点3

Closes #
```

支持的 type：
- `feat` — 新功能
- `fix` — Bug 修复
- `docs` — 文档更新

## 变更日志

每次提交会在 `docs/change-logs/` 目录下生成一个日志文件：

```
docs/change-logs/YY-MM-DD-{描述}.md
```

示例：`25-04-07-feat-add-user-login.md`

日志内容包括：
- 提交信息、分支、日期、作者
- 变更文件列表（added/modified/deleted）
- 代码行数统计（+/-）

## 输出示例

### 成功

```
✓ 提交流程完成！
- 提交信息: feat(auth): 用户登录功能
- 变更文件: 1 个新增, 2 个修改, 0 个删除
- 耗时: 3 秒
- 远程推送: 已完成
- 变更日志: docs/change-logs/25-04-07-feat-add-user-login.md ✅
```

### 失败

```
✗ 提交失败
原因: [具体错误信息]

可能的原因：
- 无可提交的内容（工作区干净）
- 未连接到远程仓库
- 远程仓库拒绝推送（权限问题或冲突）
- 网络连接失败
```

## 注意事项

- 始终使用 `git add -A` 暂存所有更改
- 提交信息使用中文，简洁明了
- 推送到当前分支的远程对应分支
- 记录每个步骤的耗时，最后汇总报告