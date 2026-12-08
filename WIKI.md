# benji Wiki 使用说明

本文件由 `benji wiki init` 生成，说明当前仓库的 Wiki 同步配置与常用操作。
它只用于本地参考，不会被同步到知蛛网；仓库根目录的 `README.md` 才是 Wiki 首页的介绍页。

## 当前配置

- 仓库标识：`study-8b4a6ebe`
- 服务地址：https://server.benj.cn
- 配置文件：`wiki.config.json`，可手工修改，重新执行 init 只增量补全、不覆盖已有配置

### 同步目录

| 同步根目录 | 书籍 | 可见性 |
| --- | --- | --- |
| 00-路线 | 00-路线 | public |
| 01-计算机基础 | 01-计算机基础/01-计算机网络 | public |
| 01-计算机基础 | 01-计算机基础/02-浏览器原理 | public |
| 01-计算机基础 | 01-计算机基础/03-操作系统 | public |
| 01-计算机基础 | 01-计算机基础/04-数据结构与算法 | public |
| 01-计算机基础 | 01-计算机基础 | public |
| 01-计算机基础 | 01-计算机基础/04-数据结构与算法/01-基础数据结构 | public |
| 01-计算机基础 | 01-计算机基础/04-数据结构与算法/02-高级算法 | public |
| 01-计算机基础 | 01-计算机基础/04-数据结构与算法/03-leetcode刷题 | public |
| 02-前端核心 | 02-前端核心/01-web开发 | public |
| 02-前端核心 | 02-前端核心/02-html | public |
| 02-前端核心 | 02-前端核心/03-css | public |
| 02-前端核心 | 02-前端核心/04-javascript | public |
| 02-前端核心 | 02-前端核心/05-typescript | public |
| 02-前端核心 | 02-前端核心 | public |
| 03-框架与跨端 | 03-框架与跨端/01-react | public |
| 03-框架与跨端 | 03-框架与跨端/02-vue | public |
| 03-框架与跨端 | 03-框架与跨端/03-react-native | public |
| 03-框架与跨端 | 03-框架与跨端/04-android | public |
| 03-框架与跨端 | 03-框架与跨端 | public |
| 04-工程化 | 04-工程化/01-git | public |
| 04-工程化 | 04-工程化/02-构建工具 | public |
| 04-工程化 | 04-工程化/03-测试 | public |
| 04-工程化 | 04-工程化/04-部署 | public |
| 04-工程化 | 04-工程化/05-docker | public |
| 04-工程化 | 04-工程化/06-性能优化 | public |
| 04-工程化 | 04-工程化/07-微前端 | public |
| 04-工程化 | 04-工程化 | public |
| 04-工程化 | 04-工程化/02-构建工具/02-webpack | public |
| 04-工程化 | 04-工程化/02-构建工具/03-vite | public |
| 04-工程化 | 04-工程化/07-微前端/01-qiankun | public |
| 05-后端与数据 | 05-后端与数据/01-nodejs | public |
| 05-后端与数据 | 05-后端与数据/02-php | public |
| 05-后端与数据 | 05-后端与数据/03-python | public |
| 05-后端与数据 | 05-后端与数据/04-架构设计 | public |
| 05-后端与数据 | 05-后端与数据/05-运维 | public |
| 05-后端与数据 | 05-后端与数据 | public |
| 05-后端与数据 | 05-后端与数据/05-运维/01-宝塔 | public |
| 06-实战项目 | 06-实战项目/02-项目记录 | public |
| 06-实战项目 | 06-实战项目 | public |
| 07-面试专项 | 07-面试专项/01-面试 | public |
| 07-面试专项 | 07-面试专项/02-面试八股 | public |
| 07-面试专项 | 07-面试专项/03-算法面试题 | public |
| 07-面试专项 | 07-面试专项/04-真实面试经历 | public |
| 07-面试专项 | 07-面试专项 | public |
| 07-面试专项 | 07-面试专项/01-面试/12-react专项 | public |
| 07-面试专项 | 07-面试专项/01-面试/13-reactnative专项 | public |
| 07-面试专项 | 07-面试专项/01-面试/14-过往面试总结 | public |
| 08-工具 | 08-工具/01-n8n | public |
| 08-工具 | 08-工具/02-Trae | public |
| 08-工具 | 08-工具/03-UI_UX_pro_max | public |
| 08-工具 | 08-工具/04-开发环境 | public |
| 08-工具 | 08-工具 | public |
| 08-工具 | 08-工具/05-VSCode | private |
| 98-杂项 | 98-杂项 | public |
| 99-手册 | 99-手册 | public |
| 09-全栈面试冲刺 | 09-全栈面试冲刺 | private |

## 常用命令

```bash
benji wiki init                    # 扫描仓库并生成/补全 wiki.config.json
benji wiki init --visibility public # 一次性把所有同步目录设为公开
benji wiki login                   # 登录并保存凭据
benji wiki status                  # 查看待推送、待拉取、冲突
benji wiki sync push               # 本地 Markdown 推送到知蛛网
benji wiki sync push --dry-run     # 只预览变更，不提交
benji wiki sync pull               # 拉取线上变更并自动 Git 提交
```

公共选项：`--server <url>` 指定 API 地址，`--phone` / `--password` 用于免交互登录。

## 目录约定

```txt
your-notes/
  README.md               # 仓库介绍页，展示在 Wiki 首页顶部
  01-计算机基础/            # wiki.config.json 中 roots 配置的同步根目录
    计算机网络/             # 一本书
      README.md            # 书籍落地页
      01-HTTP协议.md        # 页面
      assets/              # 图片等资源
  wiki.config.json
```

- 每个书目录下的 `README.md` 作为该书落地页；更深层的 `README.md` 作为普通页面上传。
- 图片放在书目录的 `assets/` 下，使用仓库相对路径引用，源 Markdown 不做改写。
- 未声明 `order` 的页面按文件名自然排序。

## 页面元数据

frontmatter 字段均为可选：

```markdown
---
title: HTTP 协议
order: 3
summary: HTTP 报文、缓存与连接管理
seoTitle: HTTP 协议详解
seoDescription: HTTP 报文结构、缓存策略与连接管理要点
draft: false
slug: http
---
```

- `draft: true` 的页面不会在公开页展示。
- `slug` 默认取文件名或目录名，可用 frontmatter 覆盖。

## 配置文件

- `visibility` 支持 `public`、`login`、`private`，首次生成默认 `private`。
- `ignore` 为 glob 规则，命中的文件不参与同步。
- `exclude` 为仓库相对路径前缀，命中目录时整目录跳过；已同步过的书若不再出现在推送内容中会自动下线。
- `repoKey` 由 init 生成并固定，用于标识同一仓库，不要随意修改。

## 冲突与回写

- 知蛛网在线编辑保存后标记为待拉取，执行 `benji wiki sync pull` 时写回本地并自动 Git 提交。
- 两侧同时修改会生成 Git 式内联冲突标记，解决后重新 push；未解决时 push 会被拒绝。
- `--prefer local` / `--prefer remote` 指定冲突取舍，`--no-merge` 则生成 `.conflict.md` 副本。

## 凭据说明

`benji wiki login` 的凭据保存在仓库根目录的 `.wiki-token`，有效期 24 小时；它与 `.wiki-sync/` 已写入 `.gitignore`，不要提交。
