[Українська](API-UO-AddToSystemJournalEx) · [Русский](RU-API-UO-AddToSystemJournalEx) · [English](EN-API-UO-AddToSystemJournalEx) · [Deutsch](DE-API-UO-AddToSystemJournalEx) · [Français](FR-API-UO-AddToSystemJournalEx) · [Italiano](IT-API-UO-AddToSystemJournalEx) · [Español](ES-API-UO-AddToSystemJournalEx) · [繁體中文](ZH-TW-API-UO-AddToSystemJournalEx) · [日本語](JA-API-UO-AddToSystemJournalEx) · [한국어](KO-API-UO-AddToSystemJournalEx)

# UO.AddToSystemJournalEx

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.AddToSystemJournalEx(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

指定されたデザインのおおよその表示を含むローカル ラインをゲーム ウィンドウとログに出力します。スクリプト診断メッセージを区別できるようにするのに役立ちます。

## 引数

- `TextColor` — UO hue ではなく、0xRRGGBB 形式のテキストの色。アルファチャンネルは使用されません。例 0xFF8800 - オレンジ;エンジンは、UO パレットから最も近い色を選択します。
- `BGColor` - 負の数 - デフォルトの背景。非負 - RGB 0xRRGGBB。要求された背景は IDE の出力に書き込まれますが、線の後ろにある別の色付きの四角形はゲーム ウィンドウに描画されません。
- `FontSize` — リクエストされたサイズ (ポイント単位): 値 <= 0 は 10 に置き換えられ、範囲 4..72 が適用されます。ゲームフォント番号は、(サイズ + 1) / 3 として整数で計算されます。ゲーム ウィンドウには正確なデスクトップ サイズはありません。
- `FontName` — IDE に出力するデザイン情報を書き込むフォントの名前。端の周りの空白は削除されます。空の値は Consola を意味します。このコマンドは、任意の Windows フォントをゲーム ウィンドウにロードしません。

## 戻り値

戻り値の型 `void` を持つメソッドの呼び出しは、スタンドアロン ステートメント C# として記述されます。結果を代入したり確認したりすることはできません。ステートメントを完了しても、ゲームサーバーからの確認にはなりません。

## 動作

- Text、TextColor、BGColor、FontSize、FontName の 5 つの引数はすべて必須です。テキストはローカルで表示されます。 IDE では、リクエストされたデザインが追加で保存されます。背景色とフォント名はデザイン上のヒントであり、正確に再現されることは保証されません。 ConColor は、明示的に渡された RGB を変更しません。
- メッセージはゲーム ウィンドウの左下の領域とローカル ログに保存されます。コピーは出力 IDE で利用できます。マネージャーの一般ログで、スクリプト メッセージ フィルターを有効にします。エントリはゲーム ウィンドウなしで利用できます。サーバー システムのメッセージ フィルターは、そのようなレコードを選択しません。ネットワーク音声パケットは送信されません。頭上の碑文にはUO.CharPrintがあります。
- [UO.Print](JA-API-UO-Print) · [UO.CharPrint](JA-API-UO-CharPrint) · [UO.ClientPrintEx](JA-API-UO-ClientPrintEx) · [UO.AddToSystemJournalEx](JA-API-UO-AddToSystemJournalEx)

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 UO.AddToSystemJournalEx - 1 - 直接スクリプト

**引数と実行の流れ：**

- オレンジ色のメッセージ、デフォルトの背景 - 1、サイズ 12: これにより、ゲーム フォントが 4 になります。 Consolas は IDE 情報に保存されます。ゲームパレットにより、色は正確なRGBと異なる場合があります。

```csharp
UO.AddToSystemJournalEx("Route started", 0xFF8800, -1, 12, "Consolas");
```

### 2。 UO.AddToSystemJournalEx — 2 — スクリプト関数

**引数と実行の流れ：**

- 正の BGColor 値 0x112233 は、バックグラウンドリクエストを IDE に保存します。 FontSize=0 10 が使用される場合、空の FontName が Consolas になります。ゲーム ウィンドウでは、このパラメータに従って背景は塗りつぶされません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddToSystemJournalEx("Formatting details", 0x33AAFF, 0x112233, 0, "");
    return null;
}
```

### 3。 UO.AddToSystemJournalEx - 3 - シナリオクラス

**引数と実行の流れ：**

- ReportCount は完全に宣言されたプロシージャです。数量の変化のみを報告し、増加する場合は緑の RGB を選択し、減少する場合は赤を選択します。次の比較のために新しい数量を返します。結果は AddToSystemJournalEx ではなく ReportCount に属します。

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
        var previous = 10;
        previous = ReportCount(previous, 12);
        return null;
    }

    dynamic ReportCount(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            var textColor = 0xCC3333;
            if (Truth(current > previous))
            {
                textColor = 0x33AA66;
            }

            UO.AddToSystemJournalEx("Count: " + Convert.ToString(current), textColor, -1, 10, "Consolas");
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
