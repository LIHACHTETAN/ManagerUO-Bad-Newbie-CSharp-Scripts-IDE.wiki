[Українська](API-UO-ConColor) · [Русский](RU-API-UO-ConColor) · [English](EN-API-UO-ConColor) · [Deutsch](DE-API-UO-ConColor) · [Français](FR-API-UO-ConColor) · [Italiano](IT-API-UO-ConColor) · [Español](ES-API-UO-ConColor) · [繁體中文](ZH-TW-API-UO-ConColor) · [日本語](JA-API-UO-ConColor) · [한국어](KO-API-UO-ConColor)

# UO.ConColor

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.ConColor(object? arg0);
```

このスクリプト ランタイムの後続のシステム メッセージに UO hue を設定します。

## 引数

- RGB ではなく、`color` - UO hue。数値または 16 進数の文字列。ブリッジは下位 16 ビットを使用します。 graphic/typeと混同しないでください。例の 0x0044 は、選択された hue です。

## 戻り値

戻り値の型 `void` を持つメソッドの呼び出しは、スタンドアロン ステートメント C# として記述されます。結果を代入したり確認したりすることはできません。ステートメントを完了しても、ゲームサーバーからの確認にはなりません。

## 動作

- 後続の UO.ClientPrint、UO.AddToJournal、UO.AddToSystemJournal に影響します。前の行の色を変更せず、SpeechHue プロファイルを変更せず、色の引数なしで UO.Print の色を変更しません。古いカラーゲッターはここにはありません。選択した通常の hue を変数に保存します。
- [UO.Print](JA-API-UO-Print) · [UO.CharPrint](JA-API-UO-CharPrint) · [UO.Say](JA-API-UO-Say) · [UO.ConColor](JA-API-UO-ConColor)

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 UO.ConColor - 1 - 直接スクリプト

**引数と実行の流れ：**

- 0x0044 は次のシステムラインの色になります。 ConColor自体は何も出力しません。

```csharp
UO.ConColor(0x0044);
UO.AddToSystemJournal("Notice");
```

### 2。 UO.ConColor — 2 — スクリプト関数

**引数と実行の流れ：**

- 通常の Print は 0x03B2 の色を保持し、AddToJournal は指定された 0x0044 を使用します。どちらのメッセージもローカルです。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ConColor(0x0044);
    UO.Print("Normal Print color");
    UO.AddToJournal("System color");
    return null;
}
```

### 3。 UO.ConColor - 3 - シナリオクラス

**引数と実行の流れ：**

- usualHue=0x0440 は、読み取られた古い値ではなく、明らかに選択された通常の色です。この試行では一時的な 0x0035 が使用されます。 `finally` は usualHue を返し、次の行が再び通常のカラーで印刷されます。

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
        var usualHue = 0x0440;
        UO.ConColor(usualHue);
        try
        {
            UO.ConColor(0x0035);
            UO.AddToSystemJournal("Temporary warning");
        }
        finally
        {
            UO.ConColor(usualHue);
        }

        UO.AddToSystemJournal("Normal messages again");
        return null;
    }
}
```
