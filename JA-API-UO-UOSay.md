[Українська](API-UO-UOSay) · [Русский](RU-API-UO-UOSay) · [English](EN-API-UO-UOSay) · [Deutsch](DE-API-UO-UOSay) · [Français](FR-API-UO-UOSay) · [Italiano](IT-API-UO-UOSay) · [Español](ES-API-UO-UOSay) · [繁體中文](ZH-TW-API-UO-UOSay) · [日本語](JA-API-UO-UOSay) · [한국어](KO-API-UO-UOSay)

# UO.UOSay

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.UOSay(object? arg0);
```

キャラクターの通常の音声 (銀行家への住所やペットへのコマンドなど) をサーバーに送信します。

## 引数

## 戻り値

戻り値の型 `void` を持つメソッドの呼び出しは、スタンドアロン ステートメント C# として記述されます。結果を代入したり確認したりすることはできません。ステートメントを完了しても、ゲームサーバーからの確認にはなりません。

## 動作

- プロトコル バージョン 2.0.0 以降の場合、クライアントは Unicode 音声を送信します。年上の人には - ASCII スピーチ。 SayU という名前は、古いプロトコルを Unicode に強制するものではありません。明示的な色がなければ、プロファイルの SpeechHue が取得されます。 UO.UOSayColorの0xFFFFもこの色を選択します。テキストはサーバーに送信されますが、スクリプトはそれをコードとして実行しません。
- [UO.Print](JA-API-UO-Print) · [UO.CharPrint](JA-API-UO-CharPrint) · [UO.Say](JA-API-UO-Say) · [UO.ConColor](JA-API-UO-ConColor)

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。銀行家に連絡する - 直接スクリプト

**引数と実行の流れ：**

- Connectedは発送前にチェックされます。 Bank は 1 行のスピーチであり、名前 API ではありません。銀行を開くには、通常、近くに適切な NPC が必要です。サーバーが別の語句を使用している場合は、それを置き換えます。

```csharp
if (Truth(UO.Connected()))
{
    UO.UOSay("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。名前で選択したペットへのコマンド - スクリプト機能

**引数と実行の流れ：**

- petName はペットの名前です。ここではシャドウです。それは 1 行になります。シャドウは私に従ってください。これは、キャラクターを動かすUO.Followではなく、ペットがあなたに従う命令です。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.UOSay(petName + " follow me");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。オーバーロード時のみ銀行に問い合わせる - スクリプトクラス

**引数と実行の流れ：**

- RequestBankIfHeavy は接続と信頼できる正の最大重量をチェックします。オーバーロードの場合にのみ、バンクを送信し、送信されたリクエストの兆候として 1 を返します。 0 - リクエストは送信されませんでした。この結果は音声コマンドではなくアシスタントに属します。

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.UOSay("bank");
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
