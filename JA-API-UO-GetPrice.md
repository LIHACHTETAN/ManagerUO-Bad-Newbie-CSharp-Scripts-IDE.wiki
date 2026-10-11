[Українська](API-UO-GetPrice) · [Русский](RU-API-UO-GetPrice) · [English](EN-API-UO-GetPrice) · [Deutsch](DE-API-UO-GetPrice) · [Français](FR-API-UO-GetPrice) · [Italiano](IT-API-UO-GetPrice) · [Español](ES-API-UO-GetPrice) · [繁體中文](ZH-TW-API-UO-GetPrice) · [日本語](JA-API-UO-GetPrice) · [한국어](KO-API-UO-GetPrice)

# UO.GetPrice

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetPrice(object? arg0);
```

クライアントに知られている serial アイテムの Item.Price を読み取ります。

## 引数

- `ObjID` — オブジェクトのシリアル番号、または self/backpack/lasttarget/saved オブジェクトのサポートされている名前。数値文字列と 0x 文字列は実行時に解決されます。

## 戻り値

int — uint Item.Price から int へのチェックされていない変換。不足しているアイテムは 0 を与えます。 2147483647 を超える価格はマイナスの int として表示されます。

## 動作

- チームはベンダーの提案を要求しません。値は、クライアントが以前に受信したデータによって異なります。ゼロは、価格が不明/ゼロであるか、アイテムが存在しないことを示します。オブジェクトを確認するには、Exists を使用します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。選択したアイテムの価格 - 直接スクリプト

**引数と実行の流れ：**

- 結果はキャッシュされたItem.Priceです。

```csharp
var item = UO.LastTarget();
if (Truth(UO.Exists(item)))
{
    var price = UO.GetPrice(item);
    UO.Print(Convert.ToString(price));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。ゼロ serial – スクリプト関数

**引数と実行の流れ：**

- 欠品がある場合は 0 が与えられます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var price = UO.GetPrice(0);
    UO.Print(Convert.ToString(price));
    return null;
}
```

### 3。価格スナップショット - スクリプトクラス

**引数と実行の流れ：**

- 新しい呼び出しのみがモデルを再読み込みします。一時停止自体に料金はかかりません。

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
        var item = UO.LastTarget();
        var before = UO.GetPrice(item);
        await Delay(500);
        var after = UO.GetPrice(item);
        UO.Print(Convert.ToString(before) + " " + Convert.ToString(after));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
