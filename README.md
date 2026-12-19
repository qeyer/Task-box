# Task Box 任务收纳 2.0

让 Codex 按任务收纳素材、工作文件和成品。下次改稿时，继续使用原目录，保留已交付的版本。

## 什么时候使用

- 新任务需要独立管理多份文件、续做已有收纳任务，或明确要求整理文件时，使用 `$task-box`。
- 纯问答、只读分析、普通小改和可直接交付的单个文件，默认不建任务目录。
- 同一篇文章的封面改稿沿用原目录，新交付的封面可命名为 `封面_v02.png`。同一客户的另一篇文章单独收纳。

## 从旧版升级

2.0 将启用条件集中在 `AGENTS.md`，目录命名、版本管理和续做规则由技能维护。默认提示会先判断能否复用已有目录。

更新 `skills/task-box` 后，将全局 `AGENTS.md` 中旧的“任务收纳”规则更新为[本仓库的同名章节](AGENTS.md#任务收纳)，保留个人设置。Windows 辅助脚本会跳过已有的同名章节，升级时需单独合并。已有任务无需迁移。

## 目录规则

只创建实际需要的目录，常用一级目录统一为：

| 目录 | 用途 |
| --- | --- |
| `素材` | 原始资料、图片、音视频、附件和数据 |
| `工作文件` | 草稿、脚本、分析结果、处理数据和测试记录 |
| `预览` | 审核用样张、截图、试看片和试读版本 |
| `成品` | 正式交付文件 |
| `归档` | 需要保留的历史交付版本 |

没有对应内容就不创建目录。一次性简单任务不强制生成任务记录；需要续做、交接或管理待办时，才在 `工作文件/任务记录.md` 建立记录。旧任务已有 `任务说明.md` 时继续复用，不自动移动或重命名。

## 快速安装

把下面这句话发给你的 Codex：

```text
请从 https://github.com/qeyer/Task-box 安装 skills/task-box，并将仓库 AGENTS.md 的“任务收纳”章节合并到全局 AGENTS.md，保留我的其他设置。
```

Codex 会读取仓库、找到 `task-box`，并完成安装。

## 手动安装

如果 Codex 不支持直接安装：

1. 下载并解压本仓库。
2. 将 `skills/task-box` 复制到 `~/.codex/skills/task-box`。
3. 将本仓库 `AGENTS.md` 中的“任务收纳”章节合并到 `~/.codex/AGENTS.md`。
4. 重新打开 Codex，或新建一个 Codex 会话。

`install.ps1` 仅作为 Windows 的辅助安装脚本，不作为主要安装方式。

## 验证

```powershell
python "$HOME\.codex\skills\task-box\scripts\test_create_workspace.py"
```

macOS：

```bash
python3 "$HOME/.codex/skills/task-box/scripts/test_create_workspace.py"
```

脚本计划示例见 `skills/task-box/references/example-plan.json`，目录判断说明见 `skills/task-box/references/directory-decision-guide.md`。
