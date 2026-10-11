[Українська](API-UO-TargetID) · [Русский](RU-API-UO-TargetID) · [English](EN-API-UO-TargetID) · [Deutsch](DE-API-UO-TargetID) · [Français](FR-API-UO-TargetID) · [Italiano](IT-API-UO-TargetID) · [Español](ES-API-UO-TargetID) · [繁體中文](ZH-TW-API-UO-TargetID) · [日本語](JA-API-UO-TargetID) · [한국어](KO-API-UO-TargetID)

# UO.TargetID

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.TargetID();
```

現在のターゲット カーソルの ID を読み取ります。

## 引数

パラメータはありません。

## 戻り値

int - 32 最後のオブジェクトの serial ではなく、カーソルのID ビット。カーソルがない場合は0が返されます。最上位ビットが設定されている場合、int は負になります。 Int2Hex はビットを保存します。実数 cursorID=0 とローカル スコープでは 0 も得られます: アクティビティについては TargetPresent を確認してください。このクライアントでは、null ID の特別な非 null 置換は使用されません。

## 動作

- LastTarget/GetSerial("lasttarget") は選択されたオブジェクトを指し、TargetID はターゲット リクエストを指します。これらの値を相互に置き換えることはできません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。アクティブなカーソルのIDを印刷 - 直接スクリプト

**引数と実行の流れ：**

- 議論はありません。
- Int2Hex を使用すると、最上位ビットを含む ID のすべてのビットを確認できます。

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.Print(UO.Int2Hex(UO.TargetID()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。 2 つのタイプを区別する ID - スクリプト関数

**引数と実行の流れ：**

- カーソル — 照準の ID、オブジェクトの object — serial。
- TargetToObjectには、カーソルではなくobjectが渡されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var cursor = UO.TargetID();
    var targetSerial = UO.GetSerial("lasttarget");
    UO.Print("Cursor: " + UO.Int2Hex(cursor));
    UO.Print("Object: " + targetSerial);
    return null;
}
```

### 3。待機後のチェック - スクリプトクラス

**引数と実行の流れ：**

- 1000 — ミリ秒単位の待機タイムアウト。
- 発生の兆候は結果 WaitForTarget です。この場合、カーソルの符号はチェックされません。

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
        if (Truth(UO.WaitForTarget(1000)))
        {
            var cursor = UO.TargetID();
            UO.Print("Request: " + UO.Int2Hex(cursor));
        }
        else
        {
            UO.Print("No cursor arrived");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
