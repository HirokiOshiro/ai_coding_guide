<!-- markdownlint-configure-file {"MD024": {"siblings_only": true}} -->

# Changelog

このファイルはこのプロジェクトの主要な変更履歴を記録します。

運用方針:

- 形式は Keep a Changelog を参考
- バージョンは `v0.x.y` で管理（`index.html` と `tutorial.html` のフッターをそろえる）
- 変更区分は `Added / Changed / Fixed` を基本とする

## [v0.2.0] - 2026-12-13

### Changed

- 前編の改称にあわせ、姉妹ガイドの表示名を「Agentic Coding Preflight Guide」「ソフトウェア設計のことば」に更新（URLは変更なし）
- 本文・メタ情報・用語コピー用プロンプトを、エージェンティック・コーディング前提の記述に更新（ガイド名「AI Coding Companion Guide」は維持）
- Claude Code のインストール手順を、公式推奨のネイティブインストーラに変更。チュートリアルから Node.js の手順を削除
- CLAUDE.md の説明を更新（読み込み階層の補足、目安を「200行未満」に、AGENTS.md・`/init` との関係を追加）
- カスタムスラッシュコマンドが Skills に統合されたことを反映
- MCP の説明を、ツール検索が既定で有効になった現状に合わせて更新し、`/context`・`/compact` を追加
- Web版への委任方法を `claude --cloud` / `--teleport` に更新
- 情報管理の表（個人プランの学習利用・保持期間、API の保持期間、ZDR の提供条件、プライバシー設定の場所）を公式情報に合わせて更新
- 法的枠組みの表を更新（AI事業者ガイドライン第1.2版、DS-920 の2026年6月改定、AI推進法の成立・施行時期）
- 参照元のベストプラクティスのURLを移転先（code.claude.com）に更新し、公式ドキュメントの参照を追加

### Added

- 冒頭に、バイブコーディングとエージェンティック・コーディングの違いを説明する段落
- 「チェックポイント」（`/rewind`）とその限界
- 「『完了しました』を確かめる」（検証手段をエージェントに渡す。前編へリンク）
- 「任せる範囲を決める」（パーミッションモード、許可・拒否ルール、サンドボックス、プロンプトインジェクション。Security Guide へリンク）
- デスクトップアプリ版の紹介
- チェックリスト「G. 任せる範囲」、用語索引の追加語
- 関連ガイドに「Agentic Coding Security Guide」
- `CHANGELOG.md`

### Fixed

- canonical・OGP・sitemap・robots・README・OGP画像のURLが別ドメイン（`oshirohiroki.github.io`）になっていた問題
- `404.html` の「トップページへ戻る」がガイドではなくユーザーサイトのルートを指していた問題
- 「Hooks の deny ルールでファイルをブロック」という誤り（実際は settings.json の権限ルール）
- チュートリアルの `sudo npm install -g` の案内（公式ドキュメントは使わないよう明記）と、Windows で管理者実行を求めていた記述
- チュートリアルの GitHub Pages 設定コマンドの `build_type=workflow`（ブランチから公開する場合は `legacy`）
- Plan Mode の解除手順（Shift+Tab を2回押すと別のモードに進む場合がある）

## [v0.1.1] - 2026-02-15

- `index.html` 公開時点の版（この時点では CHANGELOG を作成していないため詳細は省略）
