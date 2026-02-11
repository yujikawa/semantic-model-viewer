# プロジェクト構造

## 組織の理念

本プロジェクトは、**レイヤードアーキテクチャ**と**責務駆動**の原則に基づいて組織されています。各ディレクトリは特定の機能領域またはアーキテクチャ層に対応し、コンポーネント間の疎結合と高い凝集度を促進します。

## ディレクトリパターン

### `src/`
**場所**: プロジェクトルート `/src/`
**目的**: すべてのソースコードを格納します。

### `src/cli/`
**場所**: `/src/cli/`
**目的**: コマンドラインインターフェースの定義、引数解析ロジック、およびアプリケーションのエントリーポイントを含みます。
**例**: `src/cli/index.ts`, `src/cli/commands/visualize.ts`

### `src/parser/`
**場所**: `/src/parser/`
**目的**: YAMLファイルの読み込みと解析、およびスキーマバリデーションに関連するロジックを格納します。
**例**: `src/parser/yamlParser.ts`, `src/parser/schemaValidator.ts`

### `src/domain/`
**場所**: `/src/domain/`
**目的**: 変換後のタイプセーフな内部ドメインモデルの定義（インターフェース、クラス）と、YAMLデータからドメインモデルへの変換ロジックを格納します。
**例**: `src/domain/semanticModel.ts`, `src/domain/converter.ts`

### `src/mermaid-generator/`
**場所**: `/src/mermaid-generator/`
**目的**: 内部ドメインモデルからMermaidグラフ定義文字列を生成するロジックを格納します。
**例**: `src/mermaid-generator/graphGenerator.ts`

### `src/output/`
**場所**: `/src/output/`
**目的**: 生成されたMermaid文字列の標準出力やファイルへの書き出しに関連するロジックを格納します。
**例**: `src/output/outputWriter.ts`

### `test/`
**場所**: プロジェクトルート `/test/`
**目的**: すべてのテストコードを格納します。`src/`ディレクトリと同じ構造をミラーリングし、対応するテストファイルを配置します。
**例**: `test/parser/yamlParser.test.ts`

## 命名規則

-   **ファイル**: `camelCase.ts` または `kebab-case.ts` (コンポーネントの種類に応じて適切に選択)
-   **インターフェース**: `I`プレフィックス付きのPascalCase (`IMermaidGenerator`)
-   **クラス**: PascalCase (`YamlParser`, `GraphGenerator`)
-   **関数**: camelCase (`parseYaml`, `generateGraph`)

## インポートの整理

-   プロジェクト内のモジュールへの絶対パスインポートを推奨します（例: `import { SomeModule } from '@/path/to/someModule';`）。これは `tsconfig.json` の `paths` 設定でエイリアスを設定することで実現できます。
-   相対パスインポートは、同じディレクトリ内または直下のサブディレクトリ内のファイルに対してのみ使用します。

**パスエイリアス**:
-   `@/`: `src/` ディレクトリにマッピングされます。

## コード組織の原則

-   **単一責任の原則 (SRP)**: 各ファイル、クラス、関数は単一の明確な責務を持つべきです。
-   **依存関係の注入**: コンポーネント間の依存関係は、コンストラクタインジェクションまたはセッターインジェクションを通じて明示的に管理します。
-   **インターフェースによる契約**: 内部コンポーネント間のやり取りは、具体的な実装ではなくインターフェースを通じて定義し、疎結合を促進します。
