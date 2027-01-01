---
title: 概要ページ
description: フルフロントマターを持つ専用ディレクトリのページです。
date: 2027-01-01
tags: [fixture, overview]
---

# 概要

このページは `pages.kdl` のセクション「概要」に明示され、slug は
`overview` に指定されています。設計の詳細は[設計メモ](../DESIGN.md)を
参照してください。

![diagram](diagram.png)

## 機能

- フロントマター（title / description / date / tags）
- 見出しによる目次（TOC）生成
- 相対リンクと相対画像の書き換え

### コード例

```ts
const pages = ["overview", "notes", "plain"];
console.log(pages.length); // 3
```

## まとめ

ダミーコンテンツです。実際のプロジェクトの説明ではありません。
