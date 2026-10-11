[Українська](API-UO-GetPlayerStatusText) · [Русский](RU-API-UO-GetPlayerStatusText) · [English](EN-API-UO-GetPlayerStatusText) · [Deutsch](DE-API-UO-GetPlayerStatusText) · [Français](FR-API-UO-GetPlayerStatusText) · [Italiano](IT-API-UO-GetPlayerStatusText) · [Español](ES-API-UO-GetPlayerStatusText) · [繁體中文](ZH-TW-API-UO-GetPlayerStatusText) · [日本語](JA-API-UO-GetPlayerStatusText) · [한국어](KO-API-UO-GetPlayerStatusText)

# UO.GetPlayerStatusText

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetPlayerStatusText(object? arg0);
```

オブジェクトの名前と状態の短いテキストを生成します。

## 引数

- `ObjID` — 特定のオブジェクトのシリアル/ID: int、10 進数/16 進数の文字列、またはセットエイリアス self、backpack、lasttarget、lastobject または名前 AddObject。これはgraphic/typeではありません。

## 戻り値

string の形式は「名前 HP/MaxHP」です。たとえば、「レイブン 75/100」。不明なオブジェクトの場合は、通常、先頭にスペースを付けて「0/0」となります。これはテキストであり、構造、bool、またはオープンステータスガンプではありません。

## 動作

- GetName/GetHP/GetMaxHP は、更新を要求せずに読み取られます。 ID または HP を取得するためにテキストをスペースで解析しないでください。名前にはスペースが含まれる場合があります。数値には別の getter コマンドを使用してください。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。健康状態を示す - 直接スクリプト

**引数と実行の流れ：**

- ObjID=self - 現在のキャラクター。
- Print は、日記の完成したテキストを示します。

```csharp
UO.Print(UO.GetPlayerStatusText("self"));
```

### 2。表示前に対象を確認 - スクリプト機能

**引数と実行の流れ：**

- 最後のターゲットの ObjID=serial。
- Exists は、0/0 のような不明なオブジェクトの出力を防ぎます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        UO.Print(UO.GetPlayerStatusText(target));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。 2 つのスナップショットの保存 - スクリプト クラス

**引数と実行の流れ：**

- 500 - 読み取り間のミリ秒。
- キャラクターのすべての特徴ではなく、名前/HP のテキストが比較されます。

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
        var before = UO.GetPlayerStatusText("self");
        await Delay(500);
        var after = UO.GetPlayerStatusText("self");
        if (Truth(before != after))
        {
            UO.Print(after);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
