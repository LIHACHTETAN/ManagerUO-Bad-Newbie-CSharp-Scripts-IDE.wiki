[Українська](API-UO-ClientRequestObjectTarget) · [Русский](RU-API-UO-ClientRequestObjectTarget) · [English](EN-API-UO-ClientRequestObjectTarget) · [Deutsch](DE-API-UO-ClientRequestObjectTarget) · [Français](FR-API-UO-ClientRequestObjectTarget) · [Italiano](IT-API-UO-ClientRequestObjectTarget) · [Español](ES-API-UO-ClientRequestObjectTarget) · [繁體中文](ZH-TW-API-UO-ClientRequestObjectTarget) · [日本語](JA-API-UO-ClientRequestObjectTarget) · [한국어](KO-API-UO-ClientRequestObjectTarget)

# UO.ClientRequestObjectTarget

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.ClientRequestObjectTarget();
```

アイテムまたはキャラクターを手動で選択するためのローカル十字線を開きます。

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

### 1。アイテムまたはキャラクターを選択 - 直接スクリプト

**引数と実行の流れ：**

- 5000 — ミリ秒単位の待機タイムアウトをクリックします。新しいクエリは前の結果をリセットします。
- 5 つのフィールドの配列は、選択されたオブジェクトを示します。結果[0]はtypeではなく、serialです。

```csharp
UO.ClientRequestObjectTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Serial: " + UO.Int2Hex(result[0]));
    }
    else
    {
        UO.Print("Selection cancelled");
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。キャンセルは応答ですが、オブジェクトではありません - スクリプト関数

**引数と実行の流れ：**

- CancelTarget はローカル選択をキャンセルします。コールバックは空の結果を返します。
- ClientTargetResponsePresent は 1 を与えますが、配列の長さは 0 です。長さを確認せずに result[0] にアクセスしないでください。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClientRequestObjectTarget();
    UO.CancelTarget();
    if (Truth(UO.ClientTargetResponsePresent()))
    {
        var result = UO.ClientTargetResponse();
        UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。オブジェクトを選択して名前付き参照を保存 - スクリプト クラス

**引数と実行の流れ：**

- 応答には 5 つのフィールドが含まれます。 serial は結果 [0] にあります。タイムアウトやキャンセルでは、使用可能な serial は生成されません。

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
        UO.ClientRequestObjectTarget();
        if (UO.WaitForClientTargetResponse(5000) == 0)
            return false;
        var result = UO.ClientTargetResponse();
        if (((object? [])result).Length != 5 || Convert.ToInt32(result[0]) == 0)
            return false;
        UO.AddObject("selected_object", result[0]);
        UO.Print($"Saved object: {UO.GetName(result[0])}");
        return true;
        return null;
    }
}
```
