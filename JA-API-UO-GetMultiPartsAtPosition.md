[Українська](API-UO-GetMultiPartsAtPosition) · [Русский](RU-API-UO-GetMultiPartsAtPosition) · [English](EN-API-UO-GetMultiPartsAtPosition) · [Deutsch](DE-API-UO-GetMultiPartsAtPosition) · [Français](FR-API-UO-GetMultiPartsAtPosition) · [Italiano](IT-API-UO-GetMultiPartsAtPosition) · [Español](ES-API-UO-GetMultiPartsAtPosition) · [繁體中文](ZH-TW-API-UO-GetMultiPartsAtPosition) · [日本語](JA-API-UO-GetMultiPartsAtPosition) · [한국어](KO-API-UO-GetMultiPartsAtPosition)

# UO.GetMultiPartsAtPosition

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetMultiPartsAtPosition(object? arg0, object? arg1);
```

指定されたワールド セル内の家のコンポーネントを読み取ります。

## 引数

- `X` — 家の内部のオフセットではなく、現在のマップ セルのワールド X 座標。
- `Y` — セルの世界座標 Y。このセル内のロードされたすべての家のコンポーネントが、すべての Z 高さで返されます。

## 戻り値

配列<配列<int>>。各行には 9 フィールドが含まれます: [0] graphic/type コンポーネント、[1] hue、[2] ワールド X、[3] ワールド Y、 [4] ワールド Z、[5] multiOffsetX - マルチからのオフセット X、[6] multiOffsetY - オフセット Y、[7] multiOffsetZ - オフセットZ、[8] multiSerial - serial 自宅にて。コンポーネントなし - 空の配列。グラフィックはIDではありません。ここでは、個々の静的コンポーネントには独自の serial がありません。

## 動作

- クライアントによって既にダウンロードされているデータが読み込まれます。このコマンドは、コンテナを開いたり、アイテムを移動したり、サーバー全体からオブジェクトをダウンロードしたりしません。
- 配列 - 0 から始まるインデックスを持つ配列。 varに保存し、アクセスする前にArrayLengthを確認してください。スナップショットを作成した後、要素がワールドから消える可能性があります。アクションを実行する前に、Exists(serial) を確認してください。
- 既知の削除されていないコンポーネント HouseManager が返されます。個別の静的マップと土地はこのリストには含まれません。行はスナップショットです。固定順序または Z ソートは保証されません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。コンポーネントのカウント - 直接スクリプト

**引数と実行の流れ：**

- X/Y - キャラクターの現在位置。
- 長さはコンポーネントの数であり、高さやハウスの数ではありません。

```csharp
var parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
UO.Print(Convert.ToString(ArrayLength(parts)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2。 graphic と最初のコンポーネントの位置を読み取る - スクリプト関数

**引数と実行の流れ：**

- Parts[0] は配列の最初の行です。彼女の [0] - type、[2]/[3]/[4] - 世界 X/Y/Z。
- インデックス [5]/[6]/[7] には、代わりに相対オフセットが含まれます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
    if (Truth(ArrayLength(parts) > 0))
    {
        var part = parts[0];
        UO.Print("Type: 0x" + Hex(part[0]));
        UO.Print(Convert.ToString(part[2]) + "," + Convert.ToString(part[3]) + "," + Convert.ToString(part[4]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。コンポーネントと出力オーナーのトラバース - スクリプト クラス

**引数と実行の流れ：**

- [8] は自宅の serial、[7] は Z コンポーネントのオフセットです。
- ホームで serial を期待するコマンドに part[0] を渡さないでください。それは別のコンポーネントの graphic です。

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
        var parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
        var i = 0;
        while (Truth(i < ArrayLength(parts)))
        {
            var part = parts[i];
            UO.Print("Multi: 0x" + Hex(part[8]) + ", offset Z: " + Convert.ToString(part[7]));
            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
