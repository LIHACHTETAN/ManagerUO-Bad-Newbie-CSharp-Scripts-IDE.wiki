[Українська](API-UO-PartyPrivateMessageTo) · [Русский](RU-API-UO-PartyPrivateMessageTo) · [English](EN-API-UO-PartyPrivateMessageTo) · [Deutsch](DE-API-UO-PartyPrivateMessageTo) · [Français](FR-API-UO-PartyPrivateMessageTo) · [Italiano](IT-API-UO-PartyPrivateMessageTo) · [Español](ES-API-UO-PartyPrivateMessageTo) · [繁體中文](ZH-TW-API-UO-PartyPrivateMessageTo) · [日本語](JA-API-UO-PartyPrivateMessageTo) · [한국어](KO-API-UO-PartyPrivateMessageTo)

# UO.PartyPrivateMessageTo

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.PartyPrivateMessageTo(object? arg0, object? arg1);
```

グループメンバーにプライベートメッセージを送信します。

## 引数

- `ObjID` — シリアル/ID オブジェクト: int、数値/16 進文字列、または確立されたエイリアス (例: "lasttarget")。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `Msg` — テキスト経由 ToString;送信済みとして保存されます。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- PartySay は Text(1) と Arg(0) を取得します。 GameActions.SayParty(テキスト、serial) は、送信されたserial にメッセージをアドレス指定します。順序は、最初に ObjID、次に Msg です。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- グループメンバーにプライベートメッセージを送信します。

```csharp
UO.PartyPrivateMessageTo("lasttarget", "Ready");
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- PartySay は Text(1) と Arg(0) を取得します。 GameActions.SayParty(テキスト、serial) は、送信されたserial にメッセージをアドレス指定します。順序は、最初に ObjID、次に Msg です。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)))
    {
        UO.PartyPrivateMessageTo(id, "Ready");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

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
        SendPartyMessage(UO.GetSerial("lasttarget"), "Ready");
        return null;
    }

    void SendPartyMessage(dynamic id, dynamic message)
    {
        if (Truth(id != "0x00000000") && Truth(Len(message) > 0))
        {
            UO.PartyPrivateMessageTo(id, message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
