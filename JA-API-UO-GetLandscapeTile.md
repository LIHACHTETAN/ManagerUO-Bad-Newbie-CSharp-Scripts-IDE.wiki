[Українська](API-UO-GetLandscapeTile) · [Русский](RU-API-UO-GetLandscapeTile) · [English](EN-API-UO-GetLandscapeTile) · [Deutsch](DE-API-UO-GetLandscapeTile) · [Français](FR-API-UO-GetLandscapeTile) · [Italiano](IT-API-UO-GetLandscapeTile) · [Español](ES-API-UO-GetLandscapeTile) · [繁體中文](ZH-TW-API-UO-GetLandscapeTile) · [日本語](JA-API-UO-GetLandscapeTile) · [한국어](KO-API-UO-GetLandscapeTile)

# UO.GetLandscapeTile

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetLandscapeTile(object? arg0, object? arg1, object? arg2);
```

現在のカードの 1 つのセルのランドを読み取ります。

## 引数

- `x` — 現在ロードされているマップの X セル。ガンプ内の位置ではなく、世界座標。
- `y` — 現在ロードされているマップの Y セル。ガンプ内の位置ではなく、世界座標。
- `map` — カード番号。この引数が選択したフォームに存在しない場合は、現在のマップが使用されます。実際のクライアントは、現在ロードされているマップからタイルを読み取るだけです。

## 戻り値

3 つの int の配列: `[0] graphic` - type ランド。 `[1] z` — 地球の世界高度。 `[2] flags` — タイルデータ フラグの下位 32 ビット。カード/タイルが利用できない場合、または土地がない場合は、空の配列 `[]` が返されます。これはフラットなレコードであり、3 つのタイルのリストではありません。

## 動作

- データは現在ロードされているマップを参照します。別のカードまたは到達不能なセルがあると、空の配列になります。直接タイル クエリでは、さらにマップの不一致が報告される場合があります。 GetWorldCell と GetWorldTilesArray は、そのようなメッセージを表示せずに、すぐに空の配列を返します。
- 配列インデックスは 0 で始まります。フィールドを読み取る前に、ArrayLength を確認してください。 Z は世界高度を表します。 Layer はタイルデータからの機器プロパティ、index はセル エントリのシリアル番号です。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。キャラクターの下の地面を表示 - 直接スクリプト

**引数と実行の流れ：**

- x/y はキャラクターの位置から取得されます。 map=WorldNum() は現在のマップを選択します。
- インデックス付けの前に、3 つのフィールドの存在がチェックされます。土地[0] - graphic、土地[1] - Z。

```csharp
var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
if (Truth(ArrayLength(land) >= 3))
{
    UO.Print("Graphic: " + Convert.ToString(land[0]));
    UO.Print("Ground Z: " + Convert.ToString(land[1]));
}
else
{
    UO.Print("Land is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。隣接するセルの高さを比較する - スクリプト関数

**引数と実行の流れ：**

- x+1 は隣接するセルで、y とマップは保存されます。
- deltaZは土地と性格を比較します。これは合格可能性テストではありません。ブリッジと静電気は別々にカウントされます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var land = UO.GetLandscapeTile(UO.GetX() + 1, UO.GetY(), UO.WorldNum());
    if (Truth(ArrayLength(land) >= 3))
    {
        var deltaZ = land[1] - UO.GetZ();
        UO.Print("Ground height difference: " + Convert.ToString(deltaZ));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。見つけた土地の名前を読む - シナリオクラス

**引数と実行の流れ：**

- group=0 は土地を選択します。土地[0] — graphic。
- GetTileName はテキストを返しますが、GetLandscapeTile は配列を返します。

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
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var name = UO.GetTileName(0, land[0]);
            UO.Print(name);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
