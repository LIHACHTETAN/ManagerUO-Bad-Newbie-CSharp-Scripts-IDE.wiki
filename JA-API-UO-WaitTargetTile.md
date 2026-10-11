[Українська](API-UO-WaitTargetTile) · [Русский](RU-API-UO-WaitTargetTile) · [English](EN-API-UO-WaitTargetTile) · [Deutsch](DE-API-UO-WaitTargetTile) · [Français](FR-API-UO-WaitTargetTile) · [Italiano](IT-API-UO-WaitTargetTile) · [Español](ES-API-UO-WaitTargetTile) · [繁體中文](ZH-TW-API-UO-WaitTargetTile) · [日本語](JA-API-UO-WaitTargetTile) · [한국어](KO-API-UO-WaitTargetTile)

# UO.WaitTargetTile

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.WaitTargetTile(object? arg0);
void UO.WaitTargetTile(object? arg0, object? arg1, object? arg2);
void UO.WaitTargetTile(object? arg0, object? arg1, object? arg2, object? arg3);
```

オプションのタイル グラフィックを使用して座標ターゲットを準備します。

## 引数

- `selector` - 引数が 1 つの形式のみ: 格納されたポイントを繰り返す文字列「lasttile」。
- `type` - グラフィック/type タイル、0..65535、serial ではありません。ゼロは、グラフィックスが指定されていない座標ターゲットを示します。 4 つの引数形式で表示されます。 x/y/z の形式では、0 と等しくなります。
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

### 1。 graphic を使用しない座標 - 直接スクリプト

**引数と実行の流れ：**

- x=1445、y=1690、z=0;欠落している type は 0 と等しくなります。
- これが世界の要点です。このコマンドはキャラクターを移動したり、ガンプにアイテムを配置したりしません。

```csharp
UO.CancelWaitTarget();
UO.WaitTargetTile(1445, 1690, 0);
```

### 2。 graphicタイルを明示的に指定 - スクリプト関数

**引数と実行の流れ：**

- type=0x0CCA — グラフィックの例;選択したタイルの実際の type を使用します。 x/y/z はワールド位置です。
- グラフィックと座標は、目的のマップ オブジェクトを記述する必要があります。サーバーはターゲットの有効性をチェックします。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelWaitTarget();
    UO.WaitTargetTile(0x0CCA, 1445, 1690, 0);
    return null;
}
```

### 3。最後のターゲットの保存されたポイントを繰り返す - スクリプト クラス

**引数と実行の流れ：**

- セレクターでは、lasttile 文字列のみが許可され、大文字と小文字は区別されません。 1 引数形式の別の文字列または数値を使用すると、エラーが発生します。
- TargetManager のタイルの最後のフィールドが使用されます。最初の選択の前にゼロにすることもできます。まず、ゲーム内の目的のポイントを選択します。 3 つまたは 4 つの引数を使用すると、明示的に設定できます。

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
        UO.WaitTargetTile("lasttile");
        return null;
    }
}
```
