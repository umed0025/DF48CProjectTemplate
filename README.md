> [!IMPORTANT]
> このリポジトリはアーカイブ済みです。アーカイブ中は Dependabot の脆弱性検知が動かず、警告も表示されません。使う時はアーカイブを解除し、Settings で Dependabot alerts が有効かを確認してください。表示された脆弱性に対応してから使ってください。

# 概要

.Net Framework 4.8 コンソールアプリケーションテンプレート

# 詳細

* C# 8.0が使えないため、「\<Nullable>enable\</Nullable>」の設定は無理。

# ライブラリ

* ConsoleAppFrammeworkを使用（コンソール実行制御）
* Zloggerを使用（ログ制御、テキストログ、構造化ログ）
* Contus.Fodyを使用（単一実行ファイルビルド）

# 追張機能

* Markdown Editor
* Code Cleanup On Save
* Test Generator NUnit extension

# コードクリーンアップ設定

* コードクリーンアップの構成
* オブジェクト/コレクションの初期化の基本設定を適用します
* 式/ブロック本体の基本設定を適用します
* ドキュメントのフォーマット
* using を並べ替える
* 不要なキャストを削除する
* アクセシビリティ修飾子を追加します
* 言語/フレームワークの型の基本設定を適用します