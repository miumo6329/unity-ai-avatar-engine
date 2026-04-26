# AI Avatar Engine

リアルタイム会話AIアバターのためのUnity C#エンジン。  
Unityプロセス内で会話制御を完結させ、STT/LLM/TTSなどの各AIサービスにはアダプター経由でAPI呼び出しを行います。

## 特徴

- **Unityプロセス内完結** - 会話制御・状態管理をUnity内で実行。外部プロセス不要
- **アダプターによるAPI抽象化** - STT/LLM/TTSのプロバイダーをConfigで切り替え可能
- **メカニズムとデータの分離** - エンジンは仕組みを提供し、アバタープロジェクトが設定・データ・モデルを保持
- **リアルタイム応答** - 節区切り検出 + パイプライン並列化による低遅延応答

## 要件

- Unity 2022.3 LTS 以降
- [UniTask](https://github.com/Cysharp/UniTask)

## インストール

Unity Package Manager（UPM）で導入します。  
`Packages/manifest.json` に以下を追加してください。

```json
{
  "dependencies": {
    "com.miumo6329.ai-avatar-engine": "https://github.com/miumo6329/unity-ai-avatar-engine.git",
    "com.cysharp.unitask": "https://github.com/Cysharp/UniTask.git?path=src/UniTask/Assets/Plugins/UniTask"
  }
}
```

## 使い方

エンジン自体にエントリーポイントはありません。  
アバタープロジェクト側の `MonoBehaviour` から初期化して利用します。

```csharp
public class AvatarEngineBoot : MonoBehaviour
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

## 構成

| ディレクトリ | 内容 |
|-------------|------|
| `Runtime/` | エンジン本体（Core, Workers, Adapters, RAGEngine） |
| `Documentation~/` | 設計ドキュメント |

## アバタープロジェクトとの関係

```
ai-avatar-engine (本リポ)         avatar-{name} (別リポ)
  仕組みを提供 ──────────────►     設定 + データ + 見た目
  UPMパッケージとして参照            Unityプロジェクト
                                   ScriptableObject設定
                                   3Dモデル・シーン
                                   表情/アニメ実装
```

アバタープロジェクト側の責務:

| 項目 | 内容 |
|------|------|
| 人格定義 | `PersonalityConfig.asset` にシステムプロンプト等を設定 |
| API設定 | `LLMConfig` / `TTSConfig` / `STTConfig` に各エンジン設定を記述 |
| 記憶データ | RAG DBファイル・ナレッジ文書を配置 |
| 3Dモデル | Unityシーン内に配置 |
| 表情・アニメーション | `IExpressionHandler` / `IAnimationHandler` をモデルに合わせて実装 |

## 設計ドキュメント

- [アーキテクチャ設計](Documentation~/architecture.md) - 全体設計、設計原則、コンポーネント構成

## ライセンス

MIT License
