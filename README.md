# AI Coding Companion Guide

Claude Code を中心に、AIエージェントと一緒に開発を進める「エージェンティック・コーディング」の実践知識をまとめた、GitHub Pages（Project Pages）向けの静的サイトです。

前編「[Agentic Coding Preflight Guide](https://hirokioshiro.github.io/vibe_coding_preflight_guide/)」（旧称 Vibe Coding Preflight Guide）の続編にあたります。

> v0.2.0 で、前編の改称にあわせて本文をエージェンティック・コーディング前提の内容に更新しました。ガイド名・公開URL・リポジトリ名は変更していません（GitHub Pages の Project Pages はリポジトリ名を変えるとURLが転送されないため）。

## 公開先

- 本編: <https://hirokioshiro.github.io/ai_coding_guide/>
- チュートリアル: <https://hirokioshiro.github.io/ai_coding_guide/tutorial.html>

## ファイル構成

- `index.html`: 本文（構造とコンテンツ）
- `tutorial.html`: ハンズオンチュートリアル（日報ツール開発）
- `assets/css/main.css`: スタイル
- `assets/js/main.js`: インタラクション（コピー機能、目次アクティブ表示、チェックリスト）
- `assets/images/ogp-default.svg`: OGP/Twitterカード用画像
- `robots.txt`: クローラ設定
- `sitemap.xml`: サイトマップ
- `404.html`: 404ページ
- `CHANGELOG.md`: 変更履歴

## 更新手順（最小）

1. 本文変更は `index.html` を更新する
2. 見た目変更は `assets/css/main.css` を更新する
3. コピー系の挙動変更は `assets/js/main.js` を更新する
4. 公開日を更新した場合は `sitemap.xml` の `<lastmod>` も更新する
5. バージョンを上げた場合は、`index.html`・`tutorial.html` のフッターと `CHANGELOG.md` をそろえる

## 公開後チェック

- `https://hirokioshiro.github.io/ai_coding_guide/` にアクセスできる
- SNSカードの画像が表示される（`assets/images/ogp-default.svg`）
- 目次リンクで各セクションへ遷移できる
- 用語クリックでコピーが動作する
- `https://hirokioshiro.github.io/ai_coding_guide/sitemap.xml` が開ける
- フッターのバージョンと `CHANGELOG.md` の最新バージョンが一致する
- Claude Code の仕様（インストール方法、コマンド、設定ファイル名）や料金・データ取り扱いが公式ドキュメントと食い違っていないか
