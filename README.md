# 修仙小说云端创作项目（阵法灵根）

本项目已配置为 **Antigravity 云端 Remote Agents + 多电脑同步就绪** 结构：
- 根目录包含权威设定 `核心设定集.md`、跨设备交接卡 `CLOUD_HANDOFF.md` 与自动加载规范 `AGENTS.md`。
- `.agents/plugins/` 已随仓库内置 `creative-writing-skills` 与 `oh-story` 两套写作插件，挂载云端或拉取到任意新电脑均可直接生效。

---

## 如何挂载到 Antigravity 云端（二选一）

### 方式 1：推送到私有 GitHub 仓库（最推荐，手机/多电脑永久双向同步）
1. 在 GitHub 新建一个 **Private（私有）** 仓库（不要勾选 README/gitignore）。
2. 在本目录执行：
   ```bash
   git remote add origin <你的私有仓库地址>
   git push -u origin main
   ```
3. 在手机或任意电脑的浏览器打开 [antigravity.google.com](https://antigravity.google.com)，登录你的 Google AI Pro 账号，新建云端项目并关联刚才的私有仓库。

### 方式 2：直接上传压缩包（不想用 GitHub）
1. 在浏览器打开 [antigravity.google.com](https://antigravity.google.com)，新建云端项目。
2. 直接上传同级目录下已经打包好的 `mybook-cloud-ready.zip`。

---

## 挂载完成后第一句发什么？

在云端新对话里直接复制发送：

> 请先阅读 `AGENTS.md`、`CLOUD_HANDOFF.md`、`核心设定集.md` 及 `kb/` 下世界观、人物卡与语言风格档案，开启 `creative-writing-muse` 和 `story-planning`，世界观与人物设定整理已落盘，请开始讨论并搭建第一卷（炼气篇 · 14–19 岁）分幕卷纲骨架。
