# テストフィクスチャ

This is a test fixture repository for the portfolio site generator. It
exercises every contract path (see `docs/CONTRACTS.md` in
`ysk-agent/portfolio-generator`): the `pages.kdl` opt-in and curation file,
the README top page, dedicated-directory (`showcase/`) pages with full,
partial, and no frontmatter, a draft page, a global-doc override, an
excluded global doc, and a Markdown file outside every tier.

Expected page set (5 pages): README (top), `showcase/overview.md`,
`showcase/notes.md`, `showcase/plain.md`, and `DESIGN.md`.
Excluded: `REPORT.md` (via `exclude` in `pages.kdl`),
`showcase/draft.md` (`draft: true`), and `docs/extra.md` (not listed
anywhere and outside the dedicated directory). `ARCHITECTURE.md` is
intentionally absent, so that global doc rule simply does not fire.

このリポジトリはポートフォリオサイト生成器のテスト用フィクスチャです。
内容はすべてダミーです。まず[概要ページ](showcase/overview.md)を見て、
次に[設計メモ](DESIGN.md)を確認してください。

| 項目 | 値 |
|---|---|
| 種別 | テストフィクスチャ |
| 言語 | 日本語 |
| 期待ページ数 | 5 |

```text
README / overview / notes / plain / DESIGN
```
