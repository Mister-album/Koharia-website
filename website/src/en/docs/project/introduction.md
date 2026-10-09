---
title: About Koharia
description: Learn about Koharia's server connections, local libraries, supported formats, and reading experience.
pageClass: koharia-introduction
---

# About Koharia

Koharia is an open-source Android comics and books reader for personal media servers and local libraries.
It brings server browsing, device-file management, item details, reading progress, offline access, and reader settings together in one app.

<div class="koharia-showcase">
  <img src="/img/koharia/en-library.png" alt="Koharia library screen" loading="lazy" decoding="async" />
  <img src="/img/koharia/en-comic-reader.png" alt="Koharia comic reader" loading="lazy" decoding="async" />
  <img src="/img/koharia/en-series-details.png" alt="Koharia series details screen" loading="lazy" decoding="async" />
  <img src="/img/koharia/en-epub-reader.png" alt="Koharia EPUB reader" loading="lazy" decoding="async" />
</div>

## Content sources

| Source | Connection requirements | Main content | Readers | Sync and offline |
| --- | --- | --- | --- | --- |
| Komga | Address + API key or account credentials | Comics, books, PDF | Comic / EPUB | Progress, history, cache, downloads |
| Kavita | 0.8.0+, Auth Key/API key | Comics, books, collections, reading lists | Comic / EPUB / PDF | Progress, annotations, bookmarks, pending offline sync |
| LANraragi | 0.9.70+, address + optional API key | Archives, Tankoubon, categories | Comic | Metadata cache, manual downloads, Archive progress |
| smanga | 4.3 API, OPDS, account credentials | Media libraries, chapters, PDF | Comic / PDF | Cache, downloads, progress, and history |
| Local library | Android folder access | Local files and folders | Comic / reflowable book | Local index, metadata, offline reading |

Server versions, account permissions, and server configuration affect which features are available. Koharia does not provide or host media content; what you can browse depends on connected servers and local folders that you explicitly authorize.

## Core features

- Manage multiple server and local-library connections, with account data, caches, and reading records isolated by connection.
- Use the comics reader for images, archives, PDF, and DjVu, and the reflowable reader for EPUB, TXT, Markdown, and experimental Mobipocket / Kindle text.
- Read comics in paged, continuous, or dual-page modes with configurable direction, zoom, cropping, and page caching.
- Use EPUB contents, full-text search, bookmarks, font imports, typography controls, and chapter read-aloud.
- Synchronize supported progress, history, bookmarks, and annotations by source, with pending changes handled after reconnecting.
- Keep shelf metadata, book cache, comic page cache, and manual downloads separate so a cache is never mistaken for an offline file.

## Local formats

Local libraries support comic archives (CBZ, ZIP, CBR, RAR, 7Z, CB7, TAR, and CBT), common images and image folders, and EPUB, PDF, TXT, Markdown, MOBI, PRC, AZW, AZW3, and DjVu content.

Markdown uses reflowable pagination for headings, lists, blockquotes, and code blocks, with a document outline. MOBI, PRC, AZW, and AZW3 have experimental text support without DRM, complex layouts, or embedded images; DjVu reading depends on Android WebView WebAssembly support.

## System requirements

Koharia requires Android 8.0 or later.

Before using a server, make sure your device can reach it and have the required address, credentials, and permissions ready. For a local library, grant Koharia persistent access to the relevant folders through Android's system file picker.

## Next steps

- [Download Koharia](/en/download/)
- [Complete initial setup](/en/docs/getting-started/initial-setup)
- [View source capabilities](/en/docs/reference/source-capabilities)
- [Add a Komga server](/en/docs/getting-started/add-server)
- [Add a Kavita server](/en/docs/getting-started/add-kavita-server)
- [Add a LANraragi server](/en/docs/getting-started/add-lanraragi-server)
- [Add a smanga server](/en/docs/getting-started/add-smanga-server)
- [Add a local library](/en/docs/getting-started/add-local-library)
