# 在线翻译（多语言互译 + 词条解释 + 百科链接）

响应式静态单页，电脑（Windows / macOS）、苹果设备、安卓手机浏览器均可直接打开。

## 功能

- 中 / 英 / 日 / 韩 / 法 / 德 / 西 / 俄 / 阿 / 葡 / 意 多语言互译，支持源语言自动检测
- 自动抽取关键词，提供维基百科、百度百科、词典检索入口
- 原文 / 译文朗读（浏览器语音合成）、复制译文、交换语言、清空
- 最近 10 条翻译记录（本地 localStorage 保存）
- 纯原生 HTML / CSS / JS 单文件，无构建依赖；已内置 PWA 清单与离线壳

## 部署到 GitHub Pages

仓库已预置官方 Pages 部署工作流 `.github/workflows/deploy-pages.yml`，二选一开启：

**方式 A：从分支发布（最简单）**

1. 仓库页面进入 **Settings → Pages**
2. **Source** 选择 `Deploy from a branch`
3. **Branch** 选择 `main`，目录选 `/ (root)`，保存

**方式 B：GitHub Actions 发布**

1. **Settings → Pages**，**Source** 选择 `GitHub Actions`
2. 已提交的工作流会在每次推送到 `main` 时自动构建并部署

开启后约 1 分钟访问：`https://erhuo00.github.io/online-translator/`

## 说明

译文由 MyMemory 机器翻译接口提供，仅供参考；百科 / 词典链接为检索入口，词条是否存在、释义是否准确以对应站点实际页面为准。
