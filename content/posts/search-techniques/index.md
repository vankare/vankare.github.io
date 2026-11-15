+++
date = 2026-11-07
title = "你真的会用搜索引擎吗？一些高级搜索技巧"
description = " 高级搜索的核心，是用语法指令把“模糊搜索”变成“精准定位”：**在什么范围找、找什么类型、排除什么、按什么条件筛选**。本文只整理搜索引擎通用指令和 GitHub 高级搜索，并为每个技巧配示例。"
slug = ""
authors = []
tags = ["搜索引擎"]
series = ["浏览器"]
featuredImage = "assets/cover.png"
toc = true
+++

## 1 搜索引擎通用指令

以下指令在 Google、Bing、百度等主流搜索引擎中大多可用，支持程度略有差异。

### 1.1 `site`：限定站点或域名

把结果限制在某个网站或域名内。

```text
site:example.com 年度报告
```

只在 `example.com` 中搜索“年度报告”。

```text
site:gov.cn 数据安全
```

只在政府网站中搜索“数据安全”。


这个指令可以查看一个网站是否被某搜索引擎收录。

### 1.2 `filetype`：限定文件类型

按扩展名筛选结果，适合找报告、课件、电子书。

```text
filetype:pdf 人工智能 报告
```

查找 PDF 格式的人工智能报告。

```text
filetype:ppt 机器学习 入门
```

查找 PPT 格式的机器学习入门资料。


### 1.3 `intitle`：关键词出现在标题中

要求关键词出现在网页标题里，提高相关性。

```text
intitle:"index of"
```

查找标题含 `index of` 的页面，常用于发现开放目录。

```text
intitle:后台 登录
```

查找标题含“后台”的登录页面。


### 1.4 `inurl`：关键词出现在 URL 中

要求关键词出现在网址里，适合找特定功能页面。

```text
inurl:admin
```

查找 URL 中含 `admin` 的页面。

```text
inurl:docs site:example.com
```

在 `example.com` 中查找 URL 含 `docs` 的文档页。


### 1.6 `-`：排除关键词

减号用于排除含某个词的结果，减号前通常要有空格。

```text
python -蛇
```

搜索 Python 编程语言，尽量排除“蛇”。

```text
apple -fruit -company
```

搜索 Apple 时排除水果和公司相关结果。


### 1.7 `OR` / `|`：或逻辑

满足任意一个关键词即可，`OR` 通常大写。

```text
(offer OR 录取) site:example.com
```

在指定站点中查找含 `offer` 或“录取”的页面。

```text
Python OR Golang 教程
```

查找 Python 或 Golang 的教程。


### 1.8 `()`：分组控制逻辑

用括号组合多个条件，控制逻辑优先级。

```text
(site:gov.cn OR site:edu.cn) 人工智能
```

在政府或教育网站中查找“人工智能”。

```text
(filetype:pdf OR filetype:docx) 简历模板
```

查找 PDF 或 DOCX 格式的简历模板。


### 1.9 `*`：通配符

星号代表任意一个或多个词。

```text
"best * for small business"
```

可匹配 `best software for small business`、`best tool for small business` 等。

```text
site:example.com "2025 * 报告"
```

在指定站点中查找“2025 某内容 报告”形式的页面。


### 1.10 `AROUND(X)`：邻近搜索

要求两个关键词之间最多间隔 X 个词。

```text
climate AROUND(5) policy
```

查找 `climate` 与 `policy` 距离较近的内容。

```text
人工智能 AROUND(3) 伦理
```

查找“人工智能”和“伦理”关联较近的页面。


### 1.11 `before` / `after`：按日期筛选

按发布日期筛选，格式通常为 `YYYY-MM-DD`。

```text
after:2025-01-01 Python 教程
```

查找 2025 年 1 月 1 日后发布的 Python 教程。

```text
人工智能 before:2025-01-01
```

查找 2025 年前发布的人工智能内容。


## 2 GitHub 高级搜索

GitHub 搜索分为仓库/Issues/PR 搜索和代码搜索，语法不同。


### 2.1 `stars` / `forks`：按 Star 或 Fork 筛选

支持比较符和范围。

```text
stars:>1000
```

查找 Star 超过 1000 的项目。

```text
stars:100..500 language:python
```

查找 Star 在 100 到 500 之间的 Python 项目。


### 2.2 `language`：按编程语言筛选

```text
language:python 数据分析
```

查找 Python 编写且与数据分析相关的项目。

```text
language:go stars:>500
```

查找 Star 超过 500 的 Go 项目。


### 2.3 `pushed`：按最后推送时间筛选

用于找近期仍维护的项目。

```text
pushed:>2025-01-01
```

查找 2025 年后仍有推送的项目。

```text
language:python pushed:>2025-06-01
```

查找近期活跃的 Python 项目。


### 2.4 `user` / `org`：限定用户或组织

```text
user:torvalds
```

查找 Linus Torvalds 名下的仓库。

```text
org:facebook language:python
```

查找 Facebook 组织下用 Python 编写的仓库。


### 2.5 `repo`：在指定仓库内搜索

需要使用完整仓库名。

```text
repo:twbs/bootstrap grid
```

在 `twbs/bootstrap` 中搜索 `grid`。

```text
repo:facebook/react hooks
```

在 `facebook/react` 中搜索 `hooks`。


### 2.6 `created` / `license`：创建时间与许可证

```text
created:>2025-01-01 language:rust
```

查找 2025 年后创建的 Rust 项目。

```text
license:mit language:javascript
```

查找 MIT 许可证的 JavaScript 项目。


### 2.7 代码搜索：`path` 限定路径

```text
path:src/*.js useState
```

在 `src` 下的 JavaScript 文件中搜索 `useState`。

```text
path:docs/ 安装
```

在 `docs` 目录中搜索“安装”。


### 2.8 代码搜索：`filename` / `extension`

```text
filename:package.json dependencies
```

在 `package.json` 中搜索 `dependencies`。

```text
extension:py requests
```

在 Python 文件中搜索 `requests`。


### 2.9 代码搜索：`content` / `symbol`

```text
content:"TODO" extension:js
```

在 JavaScript 文件中搜索内容含 `TODO` 的代码。

```text
symbol:WithContext
```

搜索 `WithContext` 符号定义。


### 2.10 代码搜索：正则表达式

用 `/pattern/` 语法。

```text
/TODO|FIXME/ extension:ts
```

在 TypeScript 文件中匹配 `TODO` 或 `FIXME`。

```text
/sparse.*index/
```

匹配 `sparse_index`、`sparse matrix index` 等。


### 2.11 Issues / PR：`is` / `label`

```text
is:open label:bug
```

查找仍开放的 bug issue。

```text
label:"help wanted" is:open
```

查找带 `help wanted` 标签且开放的 issue。


### 2.12 Issues / PR：`author` / `assignee` / `comments`

```text
author:@me is:open
```

查找自己创建且仍开放的内容。

```text
assignee:@me label:"help wanted"
```

查找分配给自己且带 `help wanted` 标签的内容。

```text
comments:>10 label:enhancement
```

查找评论数超过 10 的增强建议。


### 2.13 GitHub 布尔组合

GitHub 默认空格为 **AND**，支持 `OR` 和 `-` 排除。

```text
stars:>500 language:python pushed:>2025-06-01 topic:cli
```

查找 Star 超 500、Python 编写、近期更新、主题为 CLI 的项目。

```text
(author:@me OR assignee:@me) is:open label:bug
```

查找自己创建或分配给自己、仍开放且带 `bug` 标签的 issue。


## 3 综合举例

找高校官网的人工智能 PDF 课件:

```text
site:edu.cn 人工智能 课件 filetype:pdf
```

拆解：`site:edu.cn` 限定教育网站，`filetype:pdf` 只要 PDF。


找近两年活跃的 Python 数据管道项目:

```text
data pipeline stars:>500 language:python pushed:>2024-01-01
```

拆解：主题关键词 + Star 门槛 + 语言 + 近期更新。


找政府或教育网站 2024 年后的数据安全报告：

```text
(site:gov.cn OR site:edu.cn) 数据安全 报告 filetype:pdf after:2024-01-01
```

拆解：站点类型分组 + 主题 + 文件类型 + 时间范围。


找 GitHub 上自己参与且仍开放的 bug issue:

```text
(author:@me OR assignee:@me) is:open label:bug
```

拆解：自己创建或分配给自己 + 开放状态 + bug 标签。


## 4 总结

高效搜索分为四步：

1. **框范围**：`site`、`user`、`org`、`repo`
2. **锁载体**：`filetype`、`language`、`extension`、`path`
3. **收条件**：引号、减号、`OR`、括号、`is`、`label`
4. **控质量与时效**：`stars`、`pushed`、`before`、`afte`