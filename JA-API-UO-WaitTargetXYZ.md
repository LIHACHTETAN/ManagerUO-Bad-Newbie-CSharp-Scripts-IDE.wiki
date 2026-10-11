[Українська](API-UO-WaitTargetXYZ) · [Русский](RU-API-UO-WaitTargetXYZ) · [English](EN-API-UO-WaitTargetXYZ) · [Deutsch](DE-API-UO-WaitTargetXYZ) · [Français](FR-API-UO-WaitTargetXYZ) · [Italiano](IT-API-UO-WaitTargetXYZ) · [Español](ES-API-UO-WaitTargetXYZ) · [繁體中文](ZH-TW-API-UO-WaitTargetXYZ) · [日本語](JA-API-UO-WaitTargetXYZ) · [한국어](KO-API-UO-WaitTargetXYZ)

# UO.WaitTargetXYZ

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.WaitTargetXYZ(object? arg0, object? arg1, object? arg2);
```

次のサーバーサイト用に graphic=0 の座標ターゲットを準備します。

## 引数

- `X` — 現在のマップ上の世界 X 座標、0..65535。これは画面のピクセルやガンプ座標ではありません。
- `x` — 現在のマップ上の世界 X 座標、0..65535。これは画面のピクセルやガンプ座標ではありません。
- `Y` — 現在のマップ上の世界 Y 座標、0..65535。
- `y` — 現在のマップ上の世界 Y 座標、0..65535。
- `Z` - ゲーム ポイントの高さ。ネットワーク ターゲットの場合、-128..127 を使用します。これは床や機器の層ではありません。
- `z` - ゲーム ポイントの高さ。ネットワーク ターゲットの場合、-128..127 を使用します。これは床や機器の層ではありません。

## 戻り値

void - 戻り値はありません。別の回線で電話してください。 true/false、serial、またはtypeとしては使用しないでください。メタデータ object?互換性のあるフォームの場合、実際の結果 void は変わりません。

## 動作

- チームは応答を準備するだけであり、アイテム、スキル、呪文自体は使用しません。次のサーバー ターゲットは、クライアント フレームの処理時に準備されたターゲットを受け取ります。
- 連続した呼び出しにより、共通のクライアント キューが形成されます。オブジェクトと座標ターゲットは一度に 1 つずつ処理されます。ローカル選択ウィンドウ ClientRequest*/Info/container はそれを消費しません。
- CancelWaitTarget はキューをクリアします。 TerminateAll は完全にクリーニングします。まだ実行中のプロシージャを停止すると、そのプロシージャ自体の保留中の応答も無効になります。通常、短い手順を完了しても、準備されたターゲットはキャンセルされません。
- 応答の送信は、サーバー上でのアクションを保証するものではありません。オブジェクトの範囲、アクセス可能性、可視性、およびアクション ルールがチェックされます。コントロールするには、ゲーム結果とログを使用します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。ワールド内の点を指定 - 直接スクリプト

**引数と実行の流れ：**

- X=1445、Y=1690、Z=0。グラフィックは0と同等です。
- サーバー座標サイトが表示されたときに応答が送信されます。

```csharp
UO.WaitTargetXYZ(1445, 1690, 0);
```

### 2。文字の下にドットを使用する - スクリプト関数

**引数と実行の流れ：**

- X/Y/Zは自分のキャラクターから読み取られます。
- これは座標ターゲットであり、キャラクターの serial 上の object ターゲットではありません。後者の場合は、WaitTargetSelf が必要です。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    UO.WaitTargetXYZ(x, y, z);
    return null;
}
```

### 3。ツールポイントの準備 - スクリプトクラス

**引数と実行の流れ：**

- 座標を抽出点に置き換えます。 UseType はバックパックに入っている任意の色のシャベル type=0x0F39 を探しています。
- 適切なツールが利用できない場合は、別のアクションに進む前に、CancelWaitTarget を介して準備を削除してください。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        UO.CancelWaitTarget();
        UO.WaitTargetXYZ(1445, 1690, 0);
        UO.UseType(0x0F39, -1);
        return null;
    }
}
```
