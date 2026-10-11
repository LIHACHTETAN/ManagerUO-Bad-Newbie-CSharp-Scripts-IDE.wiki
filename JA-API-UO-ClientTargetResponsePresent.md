[Українська](API-UO-ClientTargetResponsePresent) · [Русский](RU-API-UO-ClientTargetResponsePresent) · [English](EN-API-UO-ClientTargetResponsePresent) · [Deutsch](DE-API-UO-ClientTargetResponsePresent) · [Français](FR-API-UO-ClientTargetResponsePresent) · [Italiano](IT-API-UO-ClientTargetResponsePresent) · [Español](ES-API-UO-ClientTargetResponsePresent) · [繁體中文](ZH-TW-API-UO-ClientTargetResponsePresent) · [日本語](JA-API-UO-ClientTargetResponsePresent) · [한국어](KO-API-UO-ClientTargetResponsePresent)

# UO.ClientTargetResponsePresent

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.ClientTargetResponsePresent();
```

最後のローカル選択リクエストに対する応答が受信されたかどうかを確認します。

## 引数

パラメータはありません。

## 戻り値

int 1 — コールバックはキャンセルを含めてすでに応答しています。 0 - 新しい選択はまだ完了していません。値 1 はオブジェクトの存在を保証しません。キャンセルされると、ClientTargetResponse は空の配列を返します。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

## 動作

- サーバーサイトの存在を示すものではなく、WaitTarget キューについても説明しません。
- 結果を読み取っても、このフラグはリセットされません。次の ClientRequest* によってリセットされます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。キャンセルは応答ですが、オブジェクトではありません - ストレート スクリプト

**引数と実行の流れ：**

- CancelTarget はローカル選択をキャンセルします。コールバックは空の結果を返します。
- ClientTargetResponsePresent は 1 を与えますが、配列の長さは 0 です。長さを確認せずに result[0] にアクセスしないでください。

```csharp
UO.ClientRequestObjectTarget();
UO.CancelTarget();
if (Truth(UO.ClientTargetResponsePresent()))
{
    var result = UO.ClientTargetResponse();
    UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。オブジェクト選択後の準備状況の確認 - スクリプト関数

**引数と実行の流れ：**

- 応答の準備状況とその内容の両方がチェックされます。属性 1 は serial オブジェクトではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClientRequestObjectTarget();
    if (UO.WaitForClientTargetResponse(5000) == 0)
        return false;
    if (UO.ClientTargetResponsePresent() == 0)
        return false;
    var response = (object? [])UO.ClientTargetResponse();
    return response.Length == 5 && Convert.ToInt32(response[0]) != 0;
    return null;
}
```

### 3。セル選択の準備状況ポーリング - スクリプト クラス

**引数と実行の流れ：**

- ポーリングは 5 秒に制限されています。応答がない場合、カーソルはキャンセルされます。 X/Y/Z フィールドは完全な応答から読み取り専用です。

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
        for (int attempt = 0; attempt < 50; attempt++)
        {
            if (UO.ClientTargetResponsePresent() != 0)
            {
                var response = (object? [])UO.ClientTargetResponse();
                if (response.Length == 5)
                    UO.Print($"Selected tile: {response[2]},{response[3]},{response[4]}");
                return null;
            }

            await WaitAsync(100);
        }

        UO.CancelTarget();
        UO.Print("Selection timed out");
        return null;
    }
}
```
