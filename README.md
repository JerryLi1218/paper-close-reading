# paper-close-reading · 论文精读

给 Codex 一篇论文的 PDF、标题或 DOI，生成一份可回到原文逐页核对的中文精读笔记。笔记开头交代研究任务、可检验的问法、直接前作的缺口和研究价值，然后沿核心概念、类比、原文实例和实验结果四个阶段讲解。收尾用引用块给出具体创新，附页级索引和三句三结构速记。

## 安装

在能访问此仓库的 GitHub CLI 账户下执行以下命令，将技能克隆到 Codex 的用户技能目录。

```sh
skills_dir="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$skills_dir"
gh repo clone JerryLi1218/paper-close-reading "$skills_dir/paper-close-reading"
```

安装后在新对话中调用。例如：

```text
用 $paper-close-reading 精读这篇论文。结合作者仓库，用同一个原文例子把方法走通，
给我完整 Markdown 笔记和具体创新。可以把笔记归档为 Zotero 论文条目下的子笔记。
```

提供 Zotero 连接即可归档原稿与笔记。需要独立读稿时，可明确指定“只看论文和作者仓库”。本机个人范例、Obsidian 笔记和校准记录的入口可以放在 `references/local-context.md`，Git 会忽略这个文件。

## 修改与版本

[SKILL.md](SKILL.md) 定义阅读、证据核验与归档流程。[正文写法](references/wechat-writing.md) 和[笔记模板](assets/reading-note.md) 决定默认成稿的结构；[校准口径](references/wechat-calibration.md) 用于比较版本和解释评分。

每个提交聚焦一项可说明的改动，主题采用 `类型(范围): 改了什么`。校准类改动可在正文交代哪种读者反馈促成修改，以及用什么材料验证。例如：

```text
fix(reading): 让贯穿实例的终点验证开篇提出的能力
```

使用 `git log --oneline --decorate` 查看变更。已按上文克隆的技能可在其目录内用 `git pull --ff-only` 更新。
