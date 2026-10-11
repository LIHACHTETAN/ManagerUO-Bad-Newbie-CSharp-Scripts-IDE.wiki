[Українська](API-UO-WaitForClientTargetResponse) · [Русский](RU-API-UO-WaitForClientTargetResponse) · [English](EN-API-UO-WaitForClientTargetResponse) · [Deutsch](DE-API-UO-WaitForClientTargetResponse) · [Français](FR-API-UO-WaitForClientTargetResponse) · [Italiano](IT-API-UO-WaitForClientTargetResponse) · [Español](ES-API-UO-WaitForClientTargetResponse) · [繁體中文](ZH-TW-API-UO-WaitForClientTargetResponse) · [日本語](JA-API-UO-WaitForClientTargetResponse) · [한국어](KO-API-UO-WaitForClientTargetResponse)

# UO.WaitForClientTargetResponse

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.WaitForClientTargetResponse(object? arg0);
```

ローカル選択 ClientRequestObjectTarget/ClientRequestTileTarget が完了するまで待機します。

## 引数

- `MaxWaitTimeMS` — ミリ秒単位の最大時間。 0 と負の値の場合、無期限に待つことなく 1 回のチェックが行われます。

## 戻り値

int 1 - キャンセルを含む応答はすでに受信されています。 0 - タイムアウトが経過しました。 1 の場合も、ClientTargetResponse の長さを確認します。 0 では、カーソル自体は自動的に閉じません。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

## 動作

- 待機はスクリプト スレッド内で最大 25 ミリ秒の間隔で発生し、スクリプトを停止すると中断されます。
- 前の ClientRequest* がなければ、新しい選択は開始されません。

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

### 2。選択したタイルの座標を読み取る - スクリプト関数

**引数と実行の流れ：**

- 結果[1] - graphic、結果[2]/[3]/[4] - X/Y/Z。ワールド タイル serial の結果 [0] は 0 と同等です。
- タイプ、座標、および serial は別のフィールドです。この配列には静的なレイヤー インデックスがありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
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

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完全な応答構造からタイムアウトを分離する - スクリプト クラス

**引数と実行の流れ：**

- タイムアウトはミリ秒単位で指定します。待機が成功した場合は応答が返されたことを意味し、その内容は別途確認する必要があります。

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
        int ready = UO.WaitForClientTargetResponse(3000);
        if (ready == 0)
        {
            UO.CancelTarget();
            UO.Print("Selection timed out");
            return false;
        }

        var response = (object? [])UO.ClientTargetResponse();
        if (response.Length != 5)
            return false;
        UO.Print($"Tile coordinates: {response[2]}, {response[3]}, {response[4]}");
        return true;
        return null;
    }
}
```
