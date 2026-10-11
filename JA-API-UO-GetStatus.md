[Українська](API-UO-GetStatus) · [Русский](RU-API-UO-GetStatus) · [English](EN-API-UO-GetStatus) · [Deutsch](DE-API-UO-GetStatus) · [Français](FR-API-UO-GetStatus) · [Italiano](IT-API-UO-GetStatus) · [Español](ES-API-UO-GetStatus) · [繁體中文](ZH-TW-API-UO-GetStatus) · [日本語](JA-API-UO-GetStatus) · [한국어](KO-API-UO-GetStatus)

# UO.GetStatus

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.GetStatus(object? arg0);
```

指定されたmobileのステータスに関するサーバーリクエストを送信します。

## 引数

- `id` — オブジェクトのシリアル番号、または self/backpack/lasttarget/saved オブジェクトのサポートされている名前。数値文字列と 0x 文字列は実行時に解決されます。

## 戻り値

void - 戻り値はありません。

## 動作

- string-フォームは、GetObject を介して名前を解決します。 int 形式は serial を直接レンダリングします。ブリッジは GameActions.RequestMobileStatus(world,serial,true) を呼び出します。このコマンドはデータを返さず、応答を待ちません。ワールド更新後、GetHP/GetMaxHP とその他のゲッターを個別に読み取ります。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。自己ステータスの要求 - 直接スクリプト

**引数と実行の流れ：**

- ステータス要求は、応答を待たずに送信されます。

```csharp
UO.GetStatus("self");
```

### 2。 serialによるクエリ - スクリプト関数

**引数と実行の流れ：**

- int-フォームは同じリクエストを送信します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.Self();
    UO.GetStatus(id);
    return null;
}
```

### 3。一時停止後の読書 - スクリプトクラス

**引数と実行の流れ：**

- 一時停止しても、新しい答えが得られるとは限りません。ゲッターは現在のローカル モデルを返します。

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
        UO.GetStatus("self");
        await Delay(500);
        UO.Print(Convert.ToString(UO.GetHP()) + "/" + Convert.ToString(UO.GetMaxHP()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
