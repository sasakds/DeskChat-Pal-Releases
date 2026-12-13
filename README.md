# DeskChat Pal 技能库

这里存放 DeskChat Pal 的官方技能，DC 的「技能库 → 在线技能」会读取本分支的 `index.json`。

## 目录结构

```
index.json                  技能清单（DC 读这个）
skills/<id>/SKILL.md        技能正文
```

## 安装方式

DC → 右侧「技能库」→「在线技能」→ 找到技能 → 点「下载」。

官方来源已内置：`github:sasakds/DeskChat-Pal-Releases@skills`

## 自己写技能

1. 在 `skills/` 下新建目录，放入 `SKILL.md`
2. 运行 `node tools/build-skills-index.mjs`（在 DC 项目里）重新生成 index.json
3. 推送本分支

技能文件格式：

```markdown
---
name: 技能名
description: 一句话说明
---

# 正文

给模型的规则。
```
