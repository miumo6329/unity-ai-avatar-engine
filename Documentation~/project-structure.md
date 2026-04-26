# プロジェクト構成

## 概要

本ドキュメントでは、エンジン（UPMパッケージ）のリポジトリ構造と、エンジンを利用するアバタープロジェクトのディレクトリ構成を定める。  
あわせて、ScriptableObject設定ファイルの配置方針、RAGデータの配置方針、UPM参照方法を扱う。

各クラスの責務やインターフェース定義は [components.md](components.md)、全体アーキテクチャ・コンポーネント関係は [architecture.md](architecture.md) を参照。本ドキュメントでは「どこに何のファイルが置かれるか」のみを扱う。

---

## エンジンリポジトリ（unity-ai-avatar-engine）

リポジトリのルートが、そのままUPMパッケージのルートになる。  
UPM標準に従い、`Documentation~/` `Samples~/` は末尾の `~` によりUnityインポート対象外となる。

```
unity-ai-avatar-engine/                       # ＝ UPMパッケージ ルート
├── package.json                              #   UPMパッケージ定義
├── README.md
├── CHANGELOG.md
├── LICENSE.md
│
├── Documentation~/                           # 設計ドキュメント（UPMビルドに含まれない）
│   ├── architecture.md                       #   全体アーキテクチャ
│   ├── project-structure.md                  #   本ドキュメント
│   ├── async-model.md                        #   非同期モデル基盤
│   ├── components.md                         #   コンポーネント詳細設計
│   ├── diagrams.md                           #   クラス図・シーケンス図
│   ├── llm-conversation-design.md            #   会話制御・割り込み設計
│   ├── llm-prompt-design.md                  #   プロンプト構築設計
│   ├── vad-design.md                         #   VAD設計
│   ├── stt-processing-design.md              #   STT処理設計
│   ├── tts-buffering-design.md               #   TTSバッファリング設計
│   └── timeout-resilience-design.md          #   タイムアウト・障害復旧設計
│
├── Runtime/                                  # エンジン本体
│   ├── AiAvatarEngine.Runtime.asmdef
│   │
│   ├── Core/                                 #   エンジン中核
│   │   ├── AvatarEngine.cs                   #     エントリーポイント
│   │   ├── EventBus.cs                       #     非同期イベント配信
│   │   ├── ConversationManager.cs            #     会話状態マシン
│   │   └── PerceptionManager.cs              #     センサー集約
│   │
│   ├── Workers/                              #   非同期ワーカー
│   │   ├── BaseWorker.cs                     #     ワーカー基底
│   │   ├── STTWorker.cs
│   │   ├── LLMWorker.cs
│   │   ├── TTSWorker.cs
│   │   └── MemoryWorker.cs
│   │
│   ├── Adapters/                             #   各プロバイダー向けアダプター
│   │   ├── LLM/                              #     ILLMAdapter 実装群
│   │   ├── STT/                              #     ISTTAdapter 実装群
│   │   ├── TTS/                              #     ITTSAdapter 実装群
│   │   └── Embedding/                        #     IEmbeddingAdapter 実装群
│   │
│   ├── RAGEngine/                            #   RAG（ベクトル検索・チャンク分割）
│   │   └── ...
│   │
│   ├── Interfaces/                           #   公開インターフェース
│   │   ├── ILLMAdapter.cs
│   │   ├── ISTTAdapter.cs
│   │   ├── ITTSAdapter.cs
│   │   ├── IEmbeddingAdapter.cs
│   │   ├── IExpressionHandler.cs             #     アバター側で実装
│   │   ├── IAnimationHandler.cs              #     アバター側で実装
│   │   └── IAudioInput.cs                    #     音声入力ソース抽象
│   │
│   └── Configs/                              #   ScriptableObject 型定義
│       ├── AvatarEngineConfig.cs             #     ルート設定（各Configを束ねる）
│       ├── PersonalityConfig.cs
│       ├── LLMConfig.cs
│       ├── TTSConfig.cs
│       ├── STTConfig.cs
│       └── MemoryConfig.cs
│
├── Editor/                                   # Unity Editor 拡張（任意）
│   └── AiAvatarEngine.Editor.asmdef
│
├── Tests/                                    # ユニットテスト
│   ├── Runtime/
│   │   └── AiAvatarEngine.Tests.asmdef
│   └── Editor/
│       └── AiAvatarEngine.EditorTests.asmdef
│
└── Samples~/                                 # サンプル（UPMで明示インポート）
    └── BasicAvatar/
        └── ...
```

### asmdef 構成方針

エンジン全体を `AiAvatarEngine.Runtime.asmdef` 1つに収める。  
Adapters/ 配下の各プロバイダー実装は同一 asmdef 内に置き、外部SDKに依存するアダプターは Version Defines（`com.unity.modules.*` や任意のシンボル）で個別に有効化する方針とする。詳細は [components.md](components.md) で定義する。

`Editor/` および `Tests/` は別 asmdef に分離する。Editor 拡張が不要な場合 `Editor/` ディレクトリ自体を作成しない。

---

## アバタープロジェクト構成（例: avatar-foo）

エンジンを利用するアバターは独立したリポジトリ・Unityプロジェクトとして構成する。  

```
avatar-foo/                                   # アバターリポジトリ
├── Assets/
│   ├── AvatarEngine/                         # エンジン関連の設定・スクリプトを集約
│   │   ├── Configs/                          #   ScriptableObject .asset
│   │   │   ├── AvatarEngineConfig.asset      #     ルート（他Configへの参照を保持）
│   │   │   ├── PersonalityConfig.asset
│   │   │   ├── LLMConfig.asset
│   │   │   ├── TTSConfig.asset
│   │   │   ├── STTConfig.asset
│   │   │   └── MemoryConfig.asset
│   │   └── Scripts/
│   │       ├── AvatarEngineBoot.cs           #     AvatarEngine の初期化MonoBehaviour
│   │       ├── ExpressionHandler.cs          #     IExpressionHandler 実装
│   │       └── AnimationHandler.cs           #     IAnimationHandler 実装
│   │
│   ├── Models/                               # 3Dモデル
│   ├── Animations/                           # アニメーションクリップ
│   ├── Materials/                            # マテリアル
│   ├── Scenes/
│   │   └── Main.unity
│   │
│   └── StreamingAssets/                      # 出荷時に同梱するデータ
│       └── memory/
│           └── knowledge/                    #   初期ナレッジ文書（読み取り専用）
│
├── Packages/
│   └── manifest.json                         # ai-avatar-engine UPM参照
│
├── ProjectSettings/
├── .gitignore
└── README.md
```

`AvatarEngine/` 配下にエンジン関連物を集約する意図は、汎用Asset（Models/Materials等）と区別し、エンジン入れ替え・Configリセット時の操作対象を明確にするため。

---

## ScriptableObject の配置方針

| Config | 配置 | 役割 |
|--------|------|------|
| `AvatarEngineConfig.asset` | `Assets/AvatarEngine/Configs/` | 他Configへの参照をまとめるルート。`AvatarEngineBoot` の `[SerializeField]` に紐付ける |
| `PersonalityConfig.asset` | 同上 | 人格・システムプロンプト |
| `LLMConfig.asset` | 同上 | LLMプロバイダー選択・モデル指定 |
| `TTSConfig.asset` | 同上 | TTSプロバイダー選択・音声指定 |
| `STTConfig.asset` | 同上 | STTプロバイダー選択・言語設定 |
| `MemoryConfig.asset` | 同上 | RAG設定（DBパス・Embeddingプロバイダー） |

ScriptableObjectの型定義はエンジン側 `Runtime/Configs/` にあり、`.asset` 実体はアバタープロジェクト側 `Assets/AvatarEngine/Configs/` に置く。各Configのフィールド定義は [components.md](components.md) を参照。

APIキー等のシークレットは `.asset` に直接書き込まず、環境変数または Unity 標準のシークレット管理機構を Config から参照する方式とする。具体的な参照方式は [components.md](components.md) で定義する。

---

## RAGデータの配置方針

RAGは「仕組み」と「データ」を分離する。

| 所在 | 内容 | 理由 |
|------|------|------|
| エンジン (`Runtime/RAGEngine/`) | RAGEngine（チャンク分割・ベクトル検索）、`MemoryWorker` | 仕組みは全アバター共通 |
| アバター (`Assets/StreamingAssets/memory/knowledge/`) | 出荷時の初期ナレッジ文書 | アバター固有・読み取り専用 |
| アバター (`Application.persistentDataPath` 配下) | 会話の蓄積・ベクトルDB実体 | 端末ごとに書き込みが発生 |
| アバター (`Assets/AvatarEngine/Configs/MemoryConfig.asset`) | DB配置パス・Embedding設定 | 設定もアバター固有 |

`StreamingAssets/` は読み取り専用で出荷物に同梱され、`Application.persistentDataPath` は端末上で書き込み可能なため、初期ナレッジと運用中の蓄積を物理的に分離する。具体的なパス解決は `MemoryConfig` で構成可能とする。

---

## UPM参照方法

アバタープロジェクトの `Packages/manifest.json` から本エンジンを参照する。  
開発フェーズに応じて段階的に運用する。

### Phase 1: 開発初期（ローカルパス参照）

エンジン側の編集が即時に反映される。最も開発効率が高い。

```json
{
  "dependencies": {
    "com.miumo6329.ai-avatar-engine": "file:../../../unity-ai-avatar-engine",
    "com.cysharp.unitask": "https://github.com/Cysharp/UniTask.git?path=src/UniTask/Assets/Plugins/UniTask"
  }
}
```

### Phase 2: 開発中期（ブランチ参照）

エンジンが安定してきた段階。`git push` で反映される。

```json
{
  "dependencies": {
    "com.miumo6329.ai-avatar-engine": "https://github.com/miumo6329/unity-ai-avatar-engine.git#main"
  }
}
```

### Phase 3: 安定運用（タグ参照）

バージョン固定。アバター側でタグ番号を書き換えて更新する。

```json
{
  "dependencies": {
    "com.miumo6329.ai-avatar-engine": "https://github.com/miumo6329/unity-ai-avatar-engine.git#v1.2.0"
  }
}
```

UniTask への依存は本エンジンの `package.json` の `dependencies` で宣言する想定だが、UniTask が UPM レジストリに登録されていないため、アバター側 `manifest.json` で明示的に追加する必要がある。

---

## 起動方法

外部プロセス起動は不要。Unity Editor または実行ファイルを起動するだけで完結する。

1. アバタープロジェクトを Unity Hub で開く
2. `Main.unity` を開く
3. `AvatarEngineBoot` をアタッチした GameObject に `AvatarEngineConfig.asset` を割り当てる
4. Play

ビルド済みアバターでは、起動時に `AvatarEngineBoot.Start()` から `AvatarEngine` が初期化される。

---

## 関連ドキュメント

- [architecture.md](architecture.md) - 全体アーキテクチャ
- [components.md](components.md) - コンポーネント詳細設計（クラス・インターフェースのフィールド／メソッド定義）
- [diagrams.md](diagrams.md) - クラス図・シーケンス図
- [async-model.md](async-model.md) - 非同期モデル基盤
