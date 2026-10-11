[Українська](API-UO-UOSayColor) · [Русский](RU-API-UO-UOSayColor) · [English](EN-API-UO-UOSayColor) · [Deutsch](DE-API-UO-UOSayColor) · [Français](FR-API-UO-UOSayColor) · [Italiano](IT-API-UO-UOSayColor) · [Español](ES-API-UO-UOSayColor) · [繁體中文](ZH-TW-API-UO-UOSayColor) · [日本語](JA-API-UO-UOSayColor) · [한국어](KO-API-UO-UOSayColor)

# UO.UOSayColor

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.UOSayColor(object? arg0, object? arg1);
```

キャラクターの通常の音声 (銀行家への住所やペットへのコマンドなど) をサーバーに送信します。

## 引数

- RGB ではなく、`Color` - UO hue。数値または 16 進数の文字列。ブリッジは下位 16 ビットを使用します。 graphic/typeと混同しないでください。例の 0x0044 は、選択された hue です。プロトコル バージョン 2.0.0 以降の場合、クライアントは Unicode 音声を送信します。年上の人には - ASCII のスピーチ。 SayU という名前は、古いプロトコルを Unicode に強制するものではありません。明らかな色がなければ、プロフィールの SpeechHue が撮影されます。 UO.UOSayColorの0xFFFFもこの色を選択します。テキストはサーバーに送信されますが、スクリプトはそれをコードとして実行しません。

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
    UO.UOSayColor("bank", 0x0044);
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
        UO.UOSayColor(petName + " follow me", 0x0044);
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

        UO.UOSayColor("bank", 0x0044);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
