# Design Document Template

---
**目的**: 異なる実装者間での実装の一貫性を確保し、解釈のずれを防ぐのに十分な詳細を提供します。

**アプローチ**:
- 実装の意思決定に直接役立つ重要なセクションを含めます
- 実装エラーを防ぐために不可欠でない限り、オプションのセクションは省略します
- 機能の複雑さのレベルに合わせて詳細のレベルを調整します
- 長い散文よりも図や表を使用します

**警告**: 1000行に近づく場合は、機能の複雑さが過剰であり、設計の簡素化が必要な場合があります。
---

> セクションは、明確さを向上させるために順序を変更することができます（例：要件トレーサビリティをより早く表示したり、データモデルをアーキテクチャの近くに移動したり）。各セクション内で、**概要 → 範囲 → 決定 → 影響/リスク** の流れを維持し、レビューアが常に一貫してスキャンできるようにします。

## 概要
この機能は、セマンティックモデルを定義するYAMLファイルを読み込み、その構造をMermaid形式のグラフとして可視化するCLIツールをユーザーに提供します。入力YAMLファイルが複数のセマンティックモデルを定義している場合、最初のセマンティックモデルのみが処理されます。

### 目標
- YAML形式のセマンティックモデルを解析し、内部データ構造に変換します。
- 解析されたモデルからMermaidグラフの定義文字列を生成します。
- 生成されたMermaidグラフを標準出力または指定されたファイルに出力します。
- データセット、リレーション、メトリクスおよび計算式をMermaidグラフ上で明確に表現します。

### 非目標
- 生成されたMermaidグラフのレンダリング（ブラウザでの表示など）は本機能の範囲外とします。
- 任意のYAMLスキーマのサポートは行いません。OSI core-spec.yaml形式のみを対象とします。
- グラフのインタラクティブな編集機能は提供しません。

## アーキテクチャ

> 詳細な発見ノートは背景情報として `research.md` を参照するのみとし、すべての決定と契約をここに記述することで `design.md` を自己完結型に保ちます。
> 主要な決定はテキストで記述し、図が構造の詳細を伝えるようにします。散文で同じ情報を繰り返すことは避けます。

### アーキテクチャパターンと境界マップ
本機能は、TypeScriptで実装されるスタンドアロンのCLIアプリケーションとして設計されます。これは、以下の主要なコンポーネントで構成されます。

- **CLIインターフェース**: ユーザー入力を処理し、コアロジックを呼び出します。`cmd-ts`ライブラリを使用します。
- **YAMLパーサー**: 入力YAMLファイルを読み込み、パースします。`npm:yaml`ライブラリを使用します。
- **ドメインモデル変換**: パースされたYAMLデータを、タイプセーフな内部ドメインモデルに変換します。
- **Mermaidジェネレータ**: 内部ドメインモデルからMermaidグラフ定義文字列を構築します。
- **バリデーションモジュール**: 入力YAMLがOSI core-spec.yamlスキーマに準拠していることを検証します。

```mermaid
graph TD
    User -- コマンド実行 --> CLI_Interface
    CLI_Interface -- ファイルパス --> YAML_Parser
    YAML_Parser -- YAMLデータ --> Validation_Module
    Validation_Module -- 妥当性確認済みデータ --> Domain_Model_Converter
    Domain_Model_Converter -- 内部ドメインモデル --> Mermaid_Generator
    Mermaid_Generator -- Mermaid文字列 --> Output_Module
    Output_Module -- 出力 --> User
```

**アーキテクチャ統合**:
- 選択されたパターン: レイヤードアーキテクチャ。責務を明確に分離し、各コンポーネントが単一の目的を持つようにします。
- ドメイン/機能境界: 各コンポーネントは特定の責務（CLI処理、パース、モデル変換、グラフ生成、出力）を持ち、相互に明確なインターフェースを介してのみ通信します。
- 新しいコンポーネントの根拠: 各コンポーネントは、機能の特定の側面に特化しており、分離することでテスト容易性と保守性を高めます。

### テクノロジー・スタック

| レイヤー | 選択 / バージョン | 機能における役割 | 注意事項 |
|---|---|---|---|
| CLI / Frontend | TypeScript / Node.js | アプリケーションの実行環境 | |
| CLI / Argument Parsing | cmd-ts | コマンドライン引数の解析 | タイプセーフな引数処理を提供 |
| YAML Parsing | npm:yaml | YAMLファイルの読み込みと解析 | OSI core-spec.yaml形式のサポート |
| Graph Generation | TypeScript (カスタム実装) | Mermaid形式のグラフ定義文字列の構築 | 専用ライブラリは使用せず、ドメインモデルから直接構築 |
| Infrastructure / Runtime | Node.js | アプリケーションの実行環境 | |

## システムフロー

### Semantic Model Viewer CLI 実行フロー

```mermaid
sequenceDiagram
    participant User
    participant CLI_Interface
    participant File_System
    participant YAML_Parser
    participant Validator
    participant Domain_Model
    participant Mermaid_Generator
    participant Output_Stream

    User->>CLI_Interface: コマンド実行 (yamlFilePath)
    CLI_Interface->>File_System: yamlFilePathからファイルを読み込む
    alt ファイル読み込みエラー
        File_System-->>CLI_Interface: エラー
        CLI_Interface->>User: エラーメッセージを表示
    else ファイル読み込み成功
        File_System-->>CLI_Interface: YAMLコンテンツ
        CLI_Interface->>YAML_Parser: YAMLコンテンツをパース
        YAML_Parser-->>CLI_Interface: パース済みデータ
        CLI_Interface->>Validator: パース済みデータを検証
        alt 検証エラー (OSI core-spec.yamlスキーマ不適合)
            Validator-->>CLI_Interface: エラー
            CLI_Interface->>User: エラーメッセージを表示
        else 検証成功
            Validator-->>CLI_Interface: 検証済みデータ
            CLI_Interface->>Domain_Model: 内部ドメインモデルに変換
            Domain_Model-->>CLI_Interface: 内部ドメインモデルオブジェクト
            CLI_Interface->>Mermaid_Generator: 内部ドメインモデルを元にMermaidグラフ生成
            Mermaid_Generator-->>CLI_Interface: Mermaidグラフ定義文字列
            CLI_Interface->>Output_Stream: Mermaidグラフ定義文字列を出力
            Output_Stream-->>User: Mermaidグラフ定義文字列
        end
    end
```

## 要件トレーサビリティ

| 要件 ID | 概要 | コンポーネント | インターフェース | フロー |
|---|---|---|---|---|
| 1.1 | YAMLファイルの内容を読み込む | CLIインターフェース、YAMLパーサー | `IYamlReader` | Semantic Model Viewer CLI 実行フロー |
| 1.2 | OSI core-spec.yaml形式に準拠していればYAMLコンテンツを解析する | YAMLパーサー、バリデーションモジュール | `IYamlParser`, `ISchemaValidator` | Semantic Model Viewer CLI 実行フロー |
| 1.3 | YAMLファイルが存在しない場合、エラーを報告する | CLIインターフェース | | Semantic Model Viewer CLI 実行フロー |
| 1.4 | YAML形式が不正な場合、エラーを報告する | YAMLパーサー | `IYamlParser` | Semantic Model Viewer CLI 実行フロー |
| 1.5 | パースされたYAMLがスキーマに不適合の場合、エラーを報告する | バリデーションモジュール | `ISchemaValidator` | Semantic Model Viewer CLI 実行フロー |
| 2.1 | セマンティックモデルの有効な内部データ構造があればMermaid形式のグラフ定義を生成する | Mermaidジェネレータ | `IMermaidGenerator` | Semantic Model Viewer CLI 実行フロー |
| 2.2 | 生成されたMermaidグラフ定義を標準出力または指定ファイルに出力する | Outputモジュール | `IOutputWriter` | Semantic Model Viewer CLI 実行フロー |
| 2.3 | 生成されたMermaidグラフがセマンティックモデルの関係とコンポーネントを明確に視覚化する | Mermaidジェネレータ | `IMermaidGenerator` | Semantic Model Viewer CLI 実行フロー |
| 3.1 | YAMLで定義された各データセットをMermaidグラフの個別のノードとして表現する | Mermaidジェネレータ | `IMermaidGenerator` | Semantic Model Viewer CLI 実行フロー |
| 3.2 | データセット間の各リレーションを、Mermaidグラフ内の対応するデータセットノードを結ぶエッジとして表現する | Mermaidジェネレータ | `IMermaidGenerator` | Semantic Model Viewer CLI 実行フロー |
| 3.3 | メトリクスをMermaidグラフ内のそれぞれのデータセットノードに関連付ける | Mermaidジェネレータ | `IMermaidGenerator` | Semantic Model Viewer CLI 実行フロー |
| 3.4 | メトリクスの計算式を、関連するメトリクス表現内またはその隣にMermaidグラフで表示する | Mermaidジェネレータ | `IMermaidGenerator` | Semantic Model Viewer CLI 実行フロー |
| 4.1 | コマンドライン引数としてYAMLセマンティックモデルのファイルパスを受け入れる | CLIインターフェース | `IArgumentParser` | Semantic Model Viewer CLI 実行フロー |
| 4.2 | `--help`オプションでヘルプ情報を提供する | CLIインターフェース | `IArgumentParser` | Semantic Model Viewer CLI 実行フロー |
| 5.1 | TypeScriptを使用して実装される | 全コンポーネント | | |

## コンポーネントとインターフェース

### CLI層

#### CLIインターフェース

| フィールド | 詳細 |
|---|---|
| 目的 | ユーザーからのコマンドライン入力を受け取り、解析し、アプリケーションのコアロジックを呼び出す。 |
| 要件 | 1.1, 1.3, 4.1, 4.2 |
| 所有者 / レビューア | (未定) |

**責務と制約**
- コマンドライン引数のパースとバリデーション
- ヘルプメッセージの生成と表示
- アプリケーションのエントリーポイント
- 主要なエラーハンドリング

**依存関係**
- インバウンド: User — コマンド実行 (P0)
- アウトバウンド: `IYamlParser` — YAMLコンテンツのパース (P0)
- アウトバウンド: `IOutputWriter` — 結果出力 (P0)
- 外部: `cmd-ts` — 引数パース (P0)

**契約**: サービス [x]

##### サービスインターフェース
```typescript
interface ICliApp {
  run(args: string[]): Promise<void>;
}
```
- 事前条件: `args`はコマンドライン引数の配列である。
- 事後条件: アプリケーションが正常に実行されるか、適切なエラーメッセージが表示される。
- 不変条件: なし。

**実装に関する注意点**
- 統合: `cmd-ts`ライブラリを使用してコマンドとオプションを定義します。
- バリデーション: `cmd-ts`によって提供される型安全なバリデーションメカニズムを利用します。
- リスク: 引数の定義が複雑になりすぎると、`cmd-ts`の学習曲線が課題になる可能性があります。

### パーシング層

#### YAMLパーサー

| フィールド | 詳細 |
|---|---|
| 目的 | YAMLファイルを読み込み、その内容をパースして汎用的なJavaScriptオブジェクトに変換する。 |
| 要件 | 1.1, 1.2, 1.4 |
| 所有者 / レビューア | (未定) |

**責務と制約**
- ファイルパスからYAMLコンテンツを読み込む
- YAML構文エラーを検出して報告する
- 読み込んだYAMLをオブジェクトツリーに変換する

**依存関係**
- インバウンド: `ICliApp` — YAMLファイルのパース要求 (P0)
- 外部: `npm:yaml` — YAMLパース (P0)

**契約**: サービス [x]

##### サービスインターフェース
```typescript
interface IYamlParser {
  parse(filePath: string): Promise<any>; // 'any' はスキーマ検証前の一時的な型
}
```
- 事前条件: `filePath`は存在するYAMLファイルへの有効なパスである。
- 事後条件: パースされたJavaScriptオブジェクトが返されるか、パースエラーが発生する。
- 不変条件: なし。

**実装に関する注意点**
- 統合: `npm:yaml`ライブラリを使用します。
- バリデーション: ファイルの存在確認と基本的なYAML構文チェックはここで行います。スキーマバリデーションは別のモジュールで行います。

#### バリデーションモジュール

| フィールド | 詳細 |
|---|---|
| 目的 | パースされたYAMLデータがOSI core-spec.yamlスキーマに準拠していることを検証する。 |
| 要件 | 1.2, 1.5 |
| 所有者 / レビューア | (未定) |

**責務と制約**
- 提供されたスキーマに対してデータ構造を検証する
- 検証エラーの詳細を報告する

**依存関係**
- インバウンド: `ICliApp` — データ検証要求 (P0)
- アウトバウンド: なし
- 外部: JSONスキーマバリデーターライブラリ (例えば `ajv`) またはカスタム実装 (P0)

**契約**: サービス [x]

##### サービスインターフェース
```typescript
interface ISchemaValidator {
  validate(data: any): boolean;
  getErrors(): string[]; // 検証エラーメッセージのリストを返す
}
```
- 事前条件: `data`はパースされたJavaScriptオブジェクトである。
- 事後条件: データが有効であれば`true`、そうでなければ`false`が返され、エラーは`getErrors`で取得可能になる。
- 不変条件: なし。

**実装に関する注意点**
- 統合: OSI core-spec.yamlのJSONスキーマ定義があれば、`ajv`などのJSONスキーマバリデーターを使用します。ない場合は、カスタムバリデーションロジックを実装します。
- リスク: スキーマバリデーションロジックがOSI core-spec.yamlの進化に追随する必要がある。

### ドメインモデル層

#### ドメインモデル変換器

| フィールド | 詳細 |
|---|---|
| 目的 | 検証済みの汎用JavaScriptオブジェクトを、タイプセーフな内部ドメインモデルオブジェクトに変換する。 |
| 要件 | 2.1 |
| 所有者 / レビューア | (未定) |

**責務と制約**
- 内部ドメインモデルの型定義
- データ変換ロジック
- 変換エラーの処理

**依存関係**
- インバウンド: `ICliApp` — 変換要求 (P0)
- アウトバウンド: なし

**契約**: サービス [x]

##### サービスインターフェース
```typescript
// Semantic Modelの内部表現のための型定義例
interface SemanticModel {
  name: string;
  description?: string;
  datasets: Dataset[];
  relationships: Relationship[];
  metrics: Metric[];
}

interface Dataset {
  name: string;
  source: string;
  primaryKey?: string[];
  fields?: Field[];
  // ... その他のプロパティ
}

interface Relationship {
  name: string;
  from: string;
  to: string;
  fromColumns: string[];
  toColumns: string[];
}

interface Metric {
  name: string;
  expression: { dialect: string; expression: string }[];
  // ... その他のプロパティ
}

interface IDomainModelConverter {
  convert(validatedData: any): SemanticModel;
}
```
- 事前条件: `validatedData`はOSI core-spec.yamlスキーマに準拠する検証済みオブジェクトである。
- 事後条件: タイプセーフな`SemanticModel`オブジェクトが返される。
- 不変条件: なし。

**実装に関する注意点**
- 統合: 手動でマッピングロジックを実装するか、`class-transformer`のようなライブラリを検討します。
- バリデーション: ここでの変換は、スキーマバリデーションが成功していることを前提とします。

### グラフ生成層

#### Mermaidジェネレータ

| フィールド | 詳細 |
|---|---|
| 目的 | 内部ドメインモデルオブジェクトからMermaidグラフ定義文字列を生成する。 |
| 要件 | 2.1, 2.3, 3.1, 3.2, 3.3, 3.4 |
| 所有者 / レビューア | (未定) |

**責務と制約**
- Mermaidグラフ構文の正確な構築
- データセットをノードとして表現する
- リレーションシップをエッジとして表現する
- メトリクスとその計算式を関連データセットに表示する
- 複雑なモデルのためのサブグラフの使用

**依存関係**
- インバウンド: `ICliApp` — Mermaidグラフ生成要求 (P0)
- アウトバウンド: なし

**契約**: サービス [x]

##### サービスインターフェース
```typescript
interface IMermaidGenerator {
  generateGraph(model: SemanticModel): string; // Mermaidグラフ定義文字列を返す
}
```
- 事前条件: `model`は有効な`SemanticModel`オブジェクトである。
- 事後条件: 有効なMermaidグラフ定義文字列が返される。
- 不変条件: なし。

**実装に関する注意点**
- 統合: 文字列テンプレートと条件ロジックを使用して、Mermaid構文を手動で構築します。
- リスク: Mermaid構文の複雑さや、将来的なバージョンの変更に対応する必要がある。大規模なモデルでのグラフの可読性。

### 出力層

#### 出力モジュール

| フィールド | 詳細 |
|---|---|
| 目的 | 生成されたMermaidグラフ定義文字列を、標準出力または指定されたファイルに出力する。 |
| 要件 | 2.2 |
| 所有者 / レビューア | (未定) |

**責務と制約**
- 標準出力への書き込み
- ファイルへの書き込み
- 書き込みエラーの処理

**依存関係**
- インバウンド: `ICliApp` — 出力要求 (P0)
- アウトバウンド: File System — ファイル書き込み (P0)

**契約**: サービス [x]

##### サービスインターフェース
```typescript
interface IOutputWriter {
  write(content: string, outputPath?: string): Promise<void>;
}
```
- 事前条件: `content`は出力する文字列である。`outputPath`が指定されている場合、それは有効なファイルパスである。
- 事後条件: コンテンツが正常に出力されるか、書き込みエラーが発生する。
- 不変条件: なし。

**実装に関する注意点**
- 統合: Node.jsの`fs`モジュールと`process.stdout`を使用します。

## データモデル

この機能に関連するデータランドスケープの変更点に焦点を当てます。

### ドメインモデル

**SemanticModel**: OSI core-spec.yamlで定義されたセマンティックモデルのトップレベルの表現。入力YAMLが`semantic_model`の配列を持つ場合、最初の要素のみが処理対象となります。これには、データセット、リレーションシップ、メトリクスが含まれます。

**Dataset**: 論理データセットを表現し、名前、ソース、主キー、フィールドなどのプロパティを持つ。

**Relationship**: データセット間の接続を定義し、`from`データセット、`to`データセット、結合列などのプロパティを持つ。

**Metric**: ビジネスデータ上で定義された定量的な測定値を表現し、名前、式、説明などのプロパティを持つ。

```mermaid
classDiagram
    class SemanticModel {
        +String name
        +String description
        +List~Dataset~ datasets
        +List~Relationship~ relationships
        +List~Metric~ metrics
    }

    class Dataset {
        +String name
        +String source
        +List~String~ primaryKey
        +List~Field~ fields
    }

    class Relationship {
        +String name
        +String from
        +String to
        +List~String~ fromColumns
        +List~String~ toColumns
    }

    class Metric {
        +String name
        +List~Expression~ expression
        +String description
    }

    class Expression {
        +String dialect
        +String expression
    }

    SemanticModel "1" *-- "*" Dataset : contains
    SemanticModel "1" *-- "*" Relationship : defines
    SemanticModel "1" *-- "*" Metric : defines
    Dataset "1" *-- "*" Field : contains
    Metric "1" *-- "*" Expression : uses
    Relationship "1" -- "1" Dataset : from
    Relationship "1" -- "1" Dataset : to
```

## エラーハンドリング

### エラーストラテジー
- **早期失敗**: 入力ファイルの存在確認、YAMLパース、スキーマバリデーションは、処理の早い段階で行い、エラーがあれば即座にユーザーに報告します。
- **明確なメッセージ**: エラー発生時には、何が問題で、どのように解決できるかを示す明確でユーザーフレンドリーなエラーメッセージを提供します。
- **ログ**: 必要に応じて、より詳細なエラー情報をログに出力します。

### エラーカテゴリとレスポンス
- **ユーザーエラー (4xx相当)**:
    - **ファイルが見つからない**: ユーザーにファイルパスを確認するよう促すメッセージを表示し、終了します。
    - **不正なYAML形式**: YAML構文エラーの詳細をユーザーに表示し、終了します。
    - **スキーマ不適合**: OSI core-spec.yamlスキーマに準拠しないデータの具体的問題点をユーザーに表示し、終了します。
    - **不正なコマンドライン引数**: `cmd-ts`が提供するヘルプメッセージとエラーをユーザーに表示し、終了します。
- **システムエラー (5xx相当)**:
    - **予期せぬ内部エラー**: 予期せぬ例外が発生した場合は、一般的なエラーメッセージと、可能であればスタックトレースをログに出力し、ユーザーには再試行を促すメッセージを表示して終了します。

## テスト戦略

### 単体テスト
- `IYamlParser`の実装: 有効なYAMLと無効なYAMLのパース、ファイルの存在しない場合の動作。
- `ISchemaValidator`の実装: スキーマに準拠するデータとしないデータの検証、エラーメッセージの取得。
- `IDomainModelConverter`の実装: 検証済みデータからドメインモデルへの正確な変換。
- `IMermaidGenerator`の実装: 各Mermaid要素（ノード、エッジ、ラベル、サブグラフ）の生成、データセット、リレーション、メトリクスが正しく表現されているか。
- `IOutputWriter`の実装: 標準出力とファイルへの書き込み、エラーハンドリング。

### 結合テスト
- CLIコマンドが、YAMLファイルの読み込みからMermaidグラフ定義の出力まで、エンドツーエンドで正しく動作するか。
- 無効な入力（不正なファイルパス、不正なYAML、スキーマ不適合データ）に対するエラーパスの検証。

## セキュリティに関する考慮事項
- **入力検証**: 悪意のあるデータがYAMLファイルに注入されるのを防ぐため、厳格なスキーマバリデーションを実施します。
- **ファイルアクセス**: 指定されたファイルパスのみにアクセスし、システム上の他のファイルへの不正なアクセスを防ぎます。
- **依存関係**: 使用する外部ライブラリ (`cmd-ts`, `npm:yaml`) は、既知の脆弱性がないか定期的にレビューします。

## サポート参照
- OSI/core-spec/spec.yaml: [https://github.com/open-semantic-interchange/OSI/blob/main/core-spec/spec.yaml](https://github.com/open-semantic-interchange/OSI/blob/main/core-spec/spec.yaml)
- 具体的なSemantic Modelの例 (TPC-DSサンプルから得られた知見を組み込み済み)
- `cmd-ts` GitHubリポジトリ (設計時に参照した情報源)
- `npm:yaml` GitHubリポジトリ (設計時に参照した情報源)
