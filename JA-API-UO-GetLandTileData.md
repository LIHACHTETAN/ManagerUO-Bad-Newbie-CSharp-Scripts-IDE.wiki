[Українська](API-UO-GetLandTileData) · [Русский](RU-API-UO-GetLandTileData) · [English](EN-API-UO-GetLandTileData) · [Deutsch](DE-API-UO-GetLandTileData) · [Français](FR-API-UO-GetLandTileData) · [Italiano](IT-API-UO-GetLandTileData) · [Español](ES-API-UO-GetLandTileData) · [繁體中文](ZH-TW-API-UO-GetLandTileData) · [日本語](JA-API-UO-GetLandTileData) · [한국어](KO-API-UO-GetLandTileData)

# UO.GetLandTileData

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetLandTileData(object? arg0);
```

タイルデータから拡張土地参照​​レコードを読み取ります。

## 引数

- `Tile` はグラフィック/type エントリであり、serial ではなく、セル内のインデックスでもありません。ランドテーブルはチーム名そのものによって選択されます。

## 戻り値

有効な graphic の 7 フィールドの配列。名前 (string) を除くすべてのフィールド int:

- `[0] graphic` — graphic/type レコード。
- `[1] flags` — 下位の32 フラグビット。
- `[2] name` - タイルデータからの名前 (string)。
- `[3] texId` - ID 地面テクスチャ。
- `[4] wet` — ウェットが取り付けられている場合は 1、それ以外の場合は 0。
- `[5] impassable` — 通行できない場合は 1、通行できない場合は 0。
- `[6] noDiagonal` — noDiagonal の場合は 1、そうでない場合は 0。

無効な graphic の場合、参照プロパティはありません。短い配列 `[переданный graphic, 0, ""]` が返されます。プロパティを読む前に全長を確認してください。これは Pascal レコードやオブジェクトのリストではありません。

## 動作

- このコマンドはタイルデータを読み取り、ワールド内にその graphic を持つアイテムを必要としません。フラグはリソースを説明します。この結果は、完全なルート チェックに代わるものではありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。エントリ名の読み取り - 直接スクリプト

**引数と実行の流れ：**

- タイルは、選択したテーブルの数値 graphic です。
- data[2]には名前が含まれます。長さチェックにより、完全なエントリと無効な graphic の短いエントリが分離されます。

```csharp
var data = UO.GetLandTileData(0x0003);
if (Truth(ArrayLength(data) == 7))
{
    UO.Print(data[2]);
}
else
{
    UO.Print("Tiledata entry is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。個々のブールフラグのチェック - スクリプト関数

**引数と実行の流れ：**

- data[5] は別の通過不可能なフィールドです: 1 (条件が満たされた)、0 (条件が満たされていない)。
- このチェックでは、セル内の他のオブジェクトやキャラクターの能力は考慮されません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var data = UO.GetLandTileData(0x0003);
    if (Truth(ArrayLength(data) == 7))
    {
        if (Truth(data[5]))
        {
            UO.Print("Impassable flag is set");
        }
        else
        {
            UO.Print("Impassable flag is not set");
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。 graphic と一般フラグマスクを出力します - スクリプトクラス

**引数と実行の流れ：**

- data[0]は送信されたgraphicを繰り返し、data[1]は一般的なフラグマスクです。
- マスクには同時に複数のビットを含めることができます。その数値はserialではありません。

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
        var data = UO.GetLandTileData(0x0003);
        if (Truth(ArrayLength(data) == 7))
        {
            UO.Print("Graphic: " + Convert.ToString(data[0]));
            UO.Print("Flags: " + Convert.ToString(data[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
