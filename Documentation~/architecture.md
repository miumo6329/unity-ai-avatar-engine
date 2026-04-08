# AI Avatar Engine - アーキテクチャ設計

## 概要

リアルタイム会話AIアバターのためのUnity C#エンジン。  
**Unityプロセス内で会話制御を完結させる**ことを前提に設計する。STT/LLM/TTSなどの各AIサービスにはアダプター経由でAPI呼び出しを行う。

## 設計原則

1. **Unityプロセス内で完結** - 会話制御・状態管理をUnity内で実行する。外部AIサービスへはアダプター経由でAPI呼び出しを行う
2. **メカニズムとデータの分離** - エンジンは仕組みを提供し、アバタープロジェクトが設定・データ・モデルを保持する
3. **アダプターによるAPI抽象化** - STT/LLM/TTSの具体的なAPIはアダプターで抽象化する。アダプターはエンジン側に実装し、アバターはConfigでプロバイダーを選択するだけでよい
4. **エントリーポイントはアバター側** - エンジン自体は起動しない。アバタープロジェクトが `AvatarEngine` を初期化して利用する

## システム全体像

```mermaid
graph TD
  subgraph package["ai-avatar-engine (UPMパッケージ)"]
    subgraph core["Core"]
      AvatarEngine["AvatarEngine\n(エントリーポイント)"]
      EventBus
      ConversationManager
      PerceptionManager
    end
    subgraph workers["Workers"]
      STTWorker
      LLMWorker
      TTSWorker
      MemoryWorker
    end
    RAGEngine
  end

  subgraph avatar["avatar-foo (アバタープロジェクト)"]
    subgraph config["ScriptableObject設定"]
      LLMConfig["LLMConfig.asset"]
      TTSConfig["TTSConfig.asset"]
      STTConfig["STTConfig.asset"]
      MemoryConfig["MemoryConfig.asset"]
      PersonalityConfig["PersonalityConfig.asset"]
    end
    subgraph scene["Unityシーン"]
      AvatarScene["3Dモデル・シーン"]
      FooExpressionHandler["FooExpressionHandler.cs"]
      FooAnimationHandler["FooAnimationHandler.cs"]
    end
  end

  config -- "設定を注入" --> core
  scene -- "ハンドラを注入" --> core

  style package fill:#e8f4f8,stroke:#2196F3
  style avatar fill:#fff3e0,stroke:#FF9800
```

## コアコンポーネント

### AvatarEngine

エンジンの起動・終了と依存関係の組み立てを担うエントリーポイント。  
アバター側の `MonoBehaviour` から初期化される。

```csharp
// アバター側での利用イメージ
public class FooAvatarBoot : MonoBehaviour
{
    [SerializeField] AvatarEngineConfig config;

    private AvatarEngine _engine;

    private async UniTaskVoid Start()
    {
        _engine = new AvatarEngine(config);
        await _engine.StartAsync(destroyCancellationToken);
    }
}
```

### EventBus

コンポーネント間の非同期イベント配信。UniTask + C# `event` / `Action<T>` で実装する。

主要イベント:

| イベント | 発行元 | 内容 |
|---------|--------|------|
| `OnAudioInput` | IAudioInput実装 | 発話音声チャンク（VAD済み、発話開始/終了フラグ付き） |
| `OnSttPartial` / `OnSttClause` / `OnSttFinal` | STTWorker | 音声認識結果（部分/節区切り/確定） |
| `OnLlmResponseChunk` / `OnLlmResponseDone` | LLMWorker | LLM応答（ストリーミング） |
| `OnTtsAudioChunk` | TTSWorker | 音声合成結果チャンク |
| `OnPerceptionUpdate` | 各センサーWorker | 知覚情報（視覚・触覚等）の更新 |
| `OnTurnInterrupt` / `OnTurnCancel` | ConversationManager | 割り込み・キャンセル制御 |
| `OnWorkerStatus` | 各Worker | Worker稼働状態変化（READY / DEGRADED / DOWN） |
| `OnMemoryContext` | MemoryWorker | RAG検索結果 |

### ConversationManager

会話の状態管理とイベント優先度判断を専任するコンポーネント。

**会話状態マシン:**

```
IDLE → LISTENING → PROCESSING → SPEAKING
                                    │
              ┌─────────────────────┘
              ▼
         INTERRUPTED → LISTENING
```

| 状態 | 説明 |
|------|------|
| `IDLE` | 待機中 |
| `LISTENING` | ユーザー発話を受け付け中 |
| `PROCESSING` | STT確定 → LLM応答生成中 |
| `SPEAKING` | TTS音声を再生中 |
| `INTERRUPTED` | 再生中に割り込み発生（300ms猶予後に確定） |

割り込みの詳細は [llm-conversation-design.md](llm-conversation-design.md) を参照。

### PerceptionManager

全センサーの最新状態を集約・保持するコンポーネント。  
各センサーWorkerが `OnPerceptionUpdate` で知覚を登録し、LLMWorkerがコンテキスト構築時に `GetSnapshot()` で最新状態を取得する（push/pull 非対称パターン）。  
新しいセンサー追加時に LLMWorker の修正が不要な拡張性を持つ。

## Workers

各機能を担う非同期ワーカー。全Workerは UniTask による非同期タスクとして動作する。

| Worker | 役割 |
|--------|------|
| `STTWorker` | 音声→テキスト変換（ISTTAdapter経由、partial/clause/final発行） |
| `LLMWorker` | LLM呼び出し（ストリーミング応答、テキスト生成のみ） |
| `TTSWorker` | テキスト→音声変換（ITTSAdapter経由） |
| `MemoryWorker` | RAG検索・保存（RAGEngine経由） |

各WorkerはアダプターをInterface経由で呼び出す。使用するアダプターはConfigの設定に従って選択される。  
Workerの詳細は [components.md](components.md) を参照。

## RAGEngine

記憶機能の仕組みを提供する。ベクトルDB・検索処理はUnity上でローカルに動作する。

- Embedding生成（`IEmbeddingAdapter` 経由。ローカルモデルまたはEmbedding APIをConfigで切り替え）
- ベクトル検索（デバイス上のファイルに永続化）
- チャンク分割
- 検索結果の LLMWorker へのコンテキスト注入

Embedding生成のアダプターは他のWorkerと同じパターンで、Configの設定に従って選択される。  
データ実体（DBファイル、ナレッジ文書）はアバタープロジェクト側が保持する。

## 設定（ScriptableObject）

**ScriptableObject** で管理する。  
アバタープロジェクトの `Assets/` 配下に `.asset` ファイルとして保存し、Inspector から設定する。

| ScriptableObject | 主な設定項目 |
|-----------------|------------|
| `PersonalityConfig` | システムプロンプト、アバター名 |
| `LLMConfig` | モデルID、APIキー参照、温度 |
| `TTSConfig` | TTSエンジン種別、音声ID |
| `STTConfig` | STTエンジン種別、言語設定 |
| `MemoryConfig` | RAG設定、チャンクサイズ |

ScriptableObjectの詳細は [components.md](components.md) を参照。

## リアルタイム応答フロー

イベント駆動 + パイプライン並列化方式を採用。  
固定間隔ポーリングではなく、意味のある区切り（節区切り）をトリガーとする。

```
音声入力（Unity Microphone API → VADで発話区間を切り出し）
    │ OnAudioInput (isSpeechStart / isSpeechEnd)
    ▼
STTWorker（ISTTAdapter経由で音声→テキスト変換）
    ├─ 発話中 + 節区切り検出 → OnSttClause 発行
    │
    └─ 発話終了 (isSpeechEnd) → OnSttFinal 発行
                               → MemoryWorkerがRAG検索開始（並列実行）
                               → LLMWorkerへ完全テキスト送信（RAG結果を待って注入）
                               → LLMがストリーミング応答開始（OnLlmResponseChunk）
                               → TTSWorkerが逐次変換 → AudioSource で音声再生開始

割り込み（アバター発話中にユーザーが話し始めた場合）:
    → 300ms猶予後に中断確定
    → LLMWorker / TTSWorker 停止（CancellationToken）
    → LISTENING状態に遷移
```

VADの詳細は [vad-design.md](vad-design.md)、非同期制御の詳細は [async-model.md](async-model.md) を参照。

## 提供形態

| コンポーネント | 提供方法 | 利用方法 |
|-------------|---------|---------|
| ai-avatar-engine | UPM (git URL) | `Packages/manifest.json` で参照 |

```json
{
  "dependencies": {
    "com.miumo6329.ai-avatar-engine": "https://github.com/miumo6329/unity-ai-avatar-engine.git",
    "com.cysharp.unitask": "https://github.com/Cysharp/UniTask.git?path=src/UniTask/Assets/Plugins/UniTask"
  }
}
```

## アバタープロジェクト側の責務

| 項目 | 内容 |
|------|------|
| 人格定義 | `PersonalityConfig.asset` にシステムプロンプト等を設定 |
| API設定 | `LLMConfig.asset` / `TTSConfig.asset` / `STTConfig.asset` に各エンジン設定を記述 |
| 記憶データ | `StreamingAssets/` 等にRAG DBファイルを配置 |
| 3Dモデル | Unityシーン内に配置 |
| 表情実装 | `IExpressionHandler` を3Dモデルに合わせて実装 |
| アニメーション実装 | `IAnimationHandler` を3Dモデルに合わせて実装 |
