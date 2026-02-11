# Implementation Plan

- [ ] 1. プロジェクトの初期設定と依存関係の確立
  - [ ] 1.1 (P) TypeScriptプロジェクトの初期化と基本構成のセットアップ
    - `package.json`の作成とTypeScriptコンパイラ(`tsc`)の設定。
    - `tsconfig.json`のセットアップ（`strict`モード、モジュール解決、パスエイリアス`@/`など）。
    - _Requirements: 5.1_
  - [ ] 1.2 (P) 主要ライブラリのインストール
    - `cmd-ts`と`npm:yaml`のインストール。
    - 必要に応じて型定義（`@types/node`など）のインストール。
    - _Requirements: 5.1_

- [ ] 2. CLIインターフェースコンポーネントの実装
  - [ ] 2.1 (P) `cmd-ts`を使用したCLIコマンドと引数定義
    - `src/cli/index.ts`をエントリーポイントとして定義。
    - YAMLファイルパスを受け入れる基本コマンドの定義。
    - `--help`オプションの自動生成と表示機能の確認。
    - _Requirements: 4.1, 4.2_
  - [ ] 2.2 (P) CLIエラーハンドリングと出力の統合
    - アプリケーション全体のエラーを捕捉し、ユーザーフレンドリーなメッセージで報告するメカニズムの確立。
    - `IOutputWriter`インターフェースを介して結果を出力する。
    - _Requirements: 1.3, 2.2_

- [ ] 3. YAMLパーシングとバリデーションの実装
  - [ ] 3.1 (P) `IYamlParser`インターフェースと`YamlParser`クラスの作成
    - `npm:yaml`ライブラリを使用して、指定されたファイルパスからYAMLコンテンツを読み込み、パースする機能の実装。
    - ファイルが存在しない場合やYAML形式が不正な場合の基本的なエラーハンドリング。
    - _Requirements: 1.1, 1.4_
  - [ ] 3.2 (P) `ISchemaValidator`インターフェースと`SchemaValidator`クラスの作成
    - パースされたYAMLデータがOSI core-spec.yamlスキーマに準拠していることを検証するロジックの実装。
    - JSONスキーマバリデータ（例:`ajv`）を使用するか、カスタムバリデーションロジックを作成。
    - スキーマ不適合の場合、詳細なエラーメッセージを提供する。
    - _Requirements: 1.2, 1.5_

- [ ] 4. ドメインモデル変換の実装
  - [ ] 4.1 (P) 内部ドメインモデルのTypeScriptインターフェース/型の定義
    - `SemanticModel`, `Dataset`, `Relationship`, `Metric`, `Field`などの主要なデータ構造をTypeScriptで型定義。
    - _Requirements: 2.1_
  - [ ] 4.2 (P) `IDomainModelConverter`インターフェースと`DomainModelConverter`クラスの作成
    - 検証済みの汎用JavaScriptオブジェクトを、定義されたタイプセーフな内部ドメインモデルに変換するロジックを実装。
    - `semantic_model`配列の最初の要素を処理するロジックを組み込む。
    - _Requirements: 2.1_

- [ ] 5. Mermaidジェネレータの実装
  - [ ] 5.1 (P) `IMermaidGenerator`インターフェースと`MermaidGenerator`クラスの作成
    - 内部ドメインモデルを受け取り、Mermaidグラフ定義文字列を生成する基本構造を確立。
    - _Requirements: 2.1, 2.3_
  - [ ] 5.2 (P) データセットとノードの表現ロジックの実装
    - `Dataset`オブジェクトをMermaidグラフの個別のノードとして表現する。
    - データセット名(`name`)をノードIDとラベルに使用。
    - _Requirements: 3.1_
  - [ ] 5.3 (P) リレーションシップとエッジの表現ロジックの実装
    - `Relationship`オブジェクトをデータセットノード間のエッジとして表現する。
    - `from_columns`と`to_columns`をエッジのラベルとして追加する。
    - _Requirements: 3.2_
  - [ ] 5.4 (P) メトリクスと計算式の表現ロジックの実装
    - `Metric`オブジェクトを、関連するデータセットノードにリンクする形で表現する。
    - メトリクス名と計算式(`expression`)をMermaidグラフ上で明確に表示する。
    - _Requirements: 3.3, 3.4_

- [ ] 6. 出力モジュールの実装と統合
  - [ ] 6.1 (P) `IOutputWriter`インターフェースと`OutputWriter`クラスの作成
    - 生成されたMermaidグラフ定義文字列を標準出力または指定されたファイルに出力する機能の実装。
    - _Requirements: 2.2_

- [ ] 7. 全体の統合とエンドツーエンドテスト
  - [ ] 7.1 (P) CLIアプリケーションの全コンポーネントの結合
    - `CliApp`クラス内で、`IYamlParser`, `ISchemaValidator`, `IDomainModelConverter`, `IMermaidGenerator`, `IOutputWriter`のインスタンスを生成し、処理フローを構築。
    - _Requirements: 1.1, 1.2, 2.1, 2.2, 4.1_
  - [ ] 7.2 (P) エンドツーエンドの統合テストの作成
    - 有効なOSI core-spec.yamlファイルを与えた場合に、期待されるMermaidグラフ定義が出力されることを検証。
    - 無効な入力（ファイルなし、不正なYAML、スキーマ不適合）に対するエラーハンドリングのテスト。
    - _Requirements: 1.3, 1.4, 1.5_

- [ ] 8. コード品質とドキュメンテーション
  - [ ] 8.1 (P) ESLintとPrettierの設定と適用
    - プロジェクト全体でコードスタイルと品質の自動チェックを導入。
  - [ ] 8.2 (P) コンポーネントおよび公開インターフェースのJSDocコメント記述
    - 主要なクラス、メソッド、インターフェースに対して適切なドキュメンテーションを追加。
