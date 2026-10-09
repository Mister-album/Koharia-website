---
title: Koharia 介绍
description: 了解 Koharia 的服务器连接、本地媒体库、格式支持与阅读体验。
pageClass: koharia-introduction
---

# Koharia 介绍

Koharia 是一款面向个人媒体服务器和本地媒体库的开源 Android 漫画与书籍阅读器。
它把服务器浏览、设备文件管理、作品详情、阅读进度、离线访问与阅读设置整合在同一个应用中。

<div class="koharia-showcase">
  <img src="/img/koharia/zh-library.png" alt="Koharia 主界面" loading="lazy" decoding="async" />
  <img src="/img/koharia/zh-comic-reader.png" alt="Koharia 漫画阅读界面" loading="lazy" decoding="async" />
  <img src="/img/koharia/zh-series-details.png" alt="Koharia 作品详情页" loading="lazy" decoding="async" />
  <img src="/img/koharia/zh-book-reader.png" alt="Koharia 书籍阅读界面" loading="lazy" decoding="async" />
</div>

## 内容来源

| 来源 | 连接要求 | 主要内容 | 阅读器 | 同步与离线 |
| --- | --- | --- | --- | --- |
| Komga | 地址 + API Key 或账号密码 | 漫画、书籍、PDF | 漫画 / EPUB | 进度、历史、缓存、下载 |
| Kavita | 0.8.0+、Auth Key/API Key | 漫画、书籍、合集、阅读列表 | 漫画 / EPUB / PDF | 进度、批注、书签、离线待同步 |
| LANraragi | 0.9.70+、地址 + 可选 API Key | Archive、Tankoubon、分类 | 漫画 | 元数据缓存、手动下载、Archive 进度 |
| smanga | 4.3 API、OPDS、账号密码 | 媒体库、章节、PDF | 漫画 / PDF | 缓存、下载、进度和历史 |
| 本地库 | Android 文件夹授权 | 本地文件和目录 | 漫画 / 可重排书籍 | 本地索引、元数据、离线阅读 |

服务器版本、账号权限和服务器配置会影响每个来源的可用功能。Koharia 不提供或托管媒体内容；你能浏览的内容取决于所连接服务器和主动授权给应用的本地目录。

## 核心功能

- 管理多个服务器和本地库连接，并按连接隔离账号、缓存和阅读记录。
- 使用漫画阅读器阅读图片、压缩包、PDF 与 DjVu，使用可重排阅读器阅读 EPUB、TXT、Markdown 和实验性 Mobipocket / Kindle 文本。
- 漫画支持分页、连续滚动、双页、阅读方向、缩放、裁边和页面缓存。
- EPUB 支持目录、全文搜索、书签、字体导入、排版设置和章节朗读。
- 按来源同步支持的阅读进度、历史、书签和批注，并在网络恢复后处理待同步记录。
- 区分书架元数据缓存、书籍缓存、漫画页面缓存和手动下载，避免把缓存误认为离线文件。

## 本地格式

本地库支持漫画压缩包（CBZ、ZIP、CBR、RAR、7Z、CB7、TAR、CBT）、常见图片与图片目录，以及 EPUB、PDF、TXT、Markdown、MOBI、PRC、AZW、AZW3、DjVu 等内容。

Markdown 使用可重排分页显示标题、列表、引用和代码块，并提供文档大纲导航。MOBI、PRC、AZW 和 AZW3 为实验性文本支持，不支持 DRM、复杂布局和内嵌图片；DjVu 阅读依赖设备 Android WebView 的 WebAssembly 能力。

## 系统要求

Koharia 需要 Android 8.0 或更高版本。

使用服务器前，请确保设备能够访问服务器，并准备好对应的地址、认证信息和必要权限。使用本地库时，请通过 Android 系统文件选择器授予 Koharia 对相应目录的持续访问权限。

## 下一步

- [下载 Koharia](/zh/download/)
- [完成初始化设置](/zh/docs/getting-started/initial-setup)
- [查看内容来源能力](/zh/docs/reference/source-capabilities)
- [添加 Komga 服务器](/zh/docs/getting-started/add-server)
- [添加 Kavita 服务器](/zh/docs/getting-started/add-kavita-server)
- [添加 LANraragi 服务器](/zh/docs/getting-started/add-lanraragi-server)
- [添加 smanga 服务器](/zh/docs/getting-started/add-smanga-server)
- [添加本地库](/zh/docs/getting-started/add-local-library)
