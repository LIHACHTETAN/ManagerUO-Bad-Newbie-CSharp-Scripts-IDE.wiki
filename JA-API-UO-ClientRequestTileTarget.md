[Українська](API-UO-ClientRequestTileTarget) · [Русский](RU-API-UO-ClientRequestTileTarget) · [English](EN-API-UO-ClientRequestTileTarget) · [Deutsch](DE-API-UO-ClientRequestTileTarget) · [Français](FR-API-UO-ClientRequestTileTarget) · [Italiano](IT-API-UO-ClientRequestTileTarget) · [Español](ES-API-UO-ClientRequestTileTarget) · [繁體中文](ZH-TW-API-UO-ClientRequestTileTarget) · [日本語](JA-API-UO-ClientRequestTileTarget) · [한국어](KO-API-UO-ClientRequestTileTarget)

# UO.ClientRequestTileTarget

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.ClientRequestTileTarget();
```

ポイント/タイルまたはオブジェクトを手動で選択するためのローカル十字線を開きます。

## 引数

パラメータはありません。

## 戻り値

void - 戻り値はありません。別の回線で電話してください。 true/false、serial、またはtypeとしては使用しないでください。メタデータ object?互換性のあるフォームの場合、実際の結果 void は変わりません。

## 動作

- このランタイムの以前の結果はリセットされます。コマンドはクリックを待たずにすぐに戻ります。
- 結果は、WaitForClientTargetResponse または ClientTargetResponsePresent の後に ClientTargetResponse が読み取られます。
- 実行中のプロシージャを停止すると、そのプロシージャに属するスコープが最も近いフレームから削除されます。別のリクエストがすでにカーソルを置き換えている場合、それをキャンセルしても影響を受けません。
- 1 つのクライアント インターフェイスの十字線を 2 つの独立した手動選択に同時に使用することはできません。前のリクエストが処理されるまで、新しいリクエストを開始しないでください。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。選択したタイルの座標を読み取る - 直接スクリプト

**引数と実行の流れ：**

- 結果[1] - graphic、結果[2]/[3]/[4] - X/Y/Z。ワールド タイル serial の結果 [0] は 0 と同等です。
- タイプ、座標、および serial は別のフィールドです。この配列には静的なレイヤー インデックスがありません。

```csharp
UO.ClientRequestTileTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Type: " + UO.Int2Hex(result[1]));
        UO.Print(Convert.ToString(result[2]) + "," + Convert.ToString(result[3]) + "," + Convert.ToString(result[4]));
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。選択したセルの座標を保存 - スクリプト関数

**引数と実行の流れ：**

- セルの場合、X/Y/Z はフィールド 2/3/4 にあります。グローバルには文字列が格納されます。 graphic と serial はここでは座標を置き換えません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClientRequestTileTarget();
    if (UO.WaitForClientTargetResponse(5000) == 0)
        return false;
    var selection = (object? [])UO.ClientTargetResponse();
    if (selection.Length != 5)
        return false;
    UO.SetGlobal("route.x", Convert.ToString(selection[2]));
    UO.SetGlobal("route.y", Convert.ToString(selection[3]));
    UO.SetGlobal("route.z", Convert.ToString(selection[4]));
    return true;
    return null;
}
```

### 3。ローカルセルの選択を中止する - スクリプトクラス

**引数と実行の流れ：**

- CancelTarget はローカル カーソルをオーバーライドします。キャンセル後のコールバックの存在は、選択が成功したことを意味するものではありません。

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
        UO.ClientRequestTileTarget();
        await WaitAsync(1000);
        UO.CancelTarget();
        if (UO.ClientTargetResponsePresent() != 0)
        {
            var result = (object? [])UO.ClientTargetResponse();
            UO.Print($"Response after cancel: {result.Length} fields");
        }

        return null;
    }
}
```
