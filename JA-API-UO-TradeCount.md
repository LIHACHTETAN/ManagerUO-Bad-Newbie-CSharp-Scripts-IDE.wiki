[Українська](API-UO-TradeCount) · [Русский](RU-API-UO-TradeCount) · [English](EN-API-UO-TradeCount) · [Deutsch](DE-API-UO-TradeCount) · [Français](FR-API-UO-TradeCount) · [Italiano](IT-API-UO-TradeCount) · [Español](ES-API-UO-TradeCount) · [繁體中文](ZH-TW-API-UO-TradeCount) · [日本語](JA-API-UO-TradeCount) · [한국어](KO-API-UO-TradeCount)

# UO.TradeCount

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.TradeCount();
```

開いている交換ウィンドウの数を返します。

## 引数

パラメータはありません。

## 戻り値

int: 0 からのウィンドウの数。これは数量であり、bool ではありません。空き状況を確認するには > 0 を使用してください。

## 動作

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade 1 でウィンドウを番号付けします。 TradeContainer/TradeOpponent/TradeName および TradeCheck のすべての形式 - 0。これは、このクライアントの明らかな互換性です。異なるエンジンの外部リファレンス ブックは、異なる参照ポイントを使用します。
- 読み取りは、現在の世界のライブ ウィンドウを使用してゲーム スレッド上で実行されます。閉じた窓はカウントされません。読み取り呼び出しはパケットを送信せず、応答を待ちません。 UI の順序は、ウィンドウを開いたり閉じたり、上に移動したりすると変更されることがあります。この番号は永続的な識別子ではありません。
- ConfirmTrade とその TradeCheck レコードは、同意が変更された場合にのみパケットを送信します。他の人の同意はサーバーによって決定されます。 CancelTradeは一度キャンセルを送信します。 1/true はローカルの状態/処理であり、交換の完了を保証するものではありません。名前と両方の契約は、品目の構成が変わっていないことを証明するものではありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接読み取りまたはアクション - 直接スクリプト

**引数と実行の流れ：**

- 呼び出しは 1 回行われ、結果は value/result に格納されます。 0 は最初のインデックス、1 は最初の番号です (このコマンドの構文を参照)。 HEX は数値の serial を示します。 Convert.ToString — 数値または文字列。

```csharp
var value = UO.TradeCount();
UO.Print(Convert.ToString(value));
```

### 2。その他のスクリプトとオプション - スクリプト機能

**引数と実行の流れ：**

- 前/後 - 500 ミリ秒間隔の 2 つの個別のスナップショット。一時停止は特定の交換を待ちません。読み取りの間に状態が数回変化する可能性があります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.TradeCount();
    await Delay(500);
    var after = UO.TradeCount();
    UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 3。すべての機能を備えた完全なヘルパー - スクリプト クラス

**引数と実行の流れ：**

- ヘルパーは完全に指定されており、実際には Main から呼び出されます。範囲/ID チェックはエラーのリスクを軽減しますが、複数の呼び出しはアトミックではありません。呼び出し間でウィンドウが変更される可能性があります。アクション expectedPartner — 保存された serial キャラクター。これは交換の価格や内容をレビューするものではありません。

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
        var value = ReadTradeState();
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeState()
    {
        return UO.TradeCount();
    }
}
```
