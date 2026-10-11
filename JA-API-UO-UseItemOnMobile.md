[Українська](API-UO-UseItemOnMobile) · [Русский](RU-API-UO-UseItemOnMobile) · [English](EN-API-UO-UseItemOnMobile) · [Deutsch](DE-API-UO-UseItemOnMobile) · [Français](FR-API-UO-UseItemOnMobile) · [Italiano](IT-API-UO-UseItemOnMobile) · [Español](ES-API-UO-UseItemOnMobile) · [繁體中文](ZH-TW-API-UO-UseItemOnMobile) · [日本語](JA-API-UO-UseItemOnMobile) · [한국어](KO-API-UO-UseItemOnMobile)

# UO.UseItemOnMobile

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.UseItemOnMobile(object? arg0, object? arg1);
```

キャラクターのターゲットを用意し、アイテムを使用します。

## 引数

- `ItemSerial` — シリアル/ID オブジェクト: int、数値/16 進文字列、または確立されたエイリアス (例: "lasttarget")。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `TargetSerial` — シリアル/ID オブジェクト: int、数値/16 進文字列、または確立されたエイリアス (例: "lasttarget")。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ExecuteClientApiCompatibility は最初に Bridge.WaitTargetObject(TargetSerial) を呼び出し、次に Bridge.UseObject(ItemSerial) を呼び出します。引数は交換されません。これらの直接ブリッジ呼び出しでは、TicksTarget/TicksUse ランタイムは更新されません。
- ターゲット/アイテムのタイプをチェックせず、カーソルを待ちません。使用前にターゲットを準備すると、すぐに到着するターゲットを見逃すことがなくなりますが、アクションが有効かどうかはサーバーによって判断されます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- キャラクターのターゲットを用意し、アイテムを使用します。

```csharp
UO.UseItemOnMobile("0x40001234", "self");
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ExecuteClientApiCompatibility は最初に Bridge.WaitTargetObject(TargetSerial) を呼び出し、次に Bridge.UseObject(ItemSerial) を呼び出します。引数は交換されません。これらの直接ブリッジ呼び出しでは、TicksTarget/TicksUse ランタイムは更新されません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.GetSerial("lastobject");
    var mobile = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(item)) && Truth(UO.Exists(mobile)))
    {
        UO.UseItemOnMobile(item, mobile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- ターゲット/アイテムのタイプをチェックせず、カーソルを待ちません。使用前にターゲットを準備すると、すぐに到着するターゲットを見逃すことがなくなりますが、アクションが有効かどうかはサーバーによって判断されます。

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
        var item = UO.GetSerial("lastobject");
        if (Truth(UO.Exists(item)))
        {
            UO.UseItemOnMobile(item, "self");
            UO.Print(UO.Waiting());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
