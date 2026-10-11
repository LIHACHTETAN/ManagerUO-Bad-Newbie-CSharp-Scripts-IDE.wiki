[Українська](API-UO-GetMapCell) · [Русский](RU-API-UO-GetMapCell) · [English](EN-API-UO-GetMapCell) · [Deutsch](DE-API-UO-GetMapCell) · [Français](FR-API-UO-GetMapCell) · [Italiano](IT-API-UO-GetMapCell) · [Español](ES-API-UO-GetMapCell) · [繁體中文](ZH-TW-API-UO-GetMapCell) · [日本語](JA-API-UO-GetMapCell) · [한국어](KO-API-UO-GetMapCell)

# UO.GetMapCell

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetMapCell(object? arg0, object? arg1, object? arg2);
```

1 つのマップ スクエア内のgraphic、高さ、および土地フラグを読み取ります。

## 引数

- `X` — ガンプ内の位置ではなく、現在のマップのセルの世界座標 X。
- `Y` — 現在のマップ セルのワールド Y 座標。
- `WorldNum` — カード/ファセット番号。 UO.WorldNum() を使用してください。現在ロードされているカードのみが読み取られます。

## 戻り値

3 つの int の配列: [0] graphic/type ランド、[1] ワールド Z ベース ランド、タイルデータ フラグの [2] マイナー 32 ビット。アクセスできないセルまたは他のカードがあると、空の配列になります。これは、serial、bool、または Pascal のレコードではありません。 .Tile/.Z フィールドは使用しないでください。フィールドの数については、ArrayLength(セル)を呼び出します。

## 動作

- このコマンドはローカル マップを読み取りますが、移動やターゲットをトリガーしません。マップのサイズ外のセルは、隣接する列のセルに置き換えられません。
- Z、graphic/typeの高さ、hueの色、旗、装備レイヤーはそれぞれ意味が異なります。 Null graphic または Z=0 は有効なデータである可能性があります。結果フォームを確認してください。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。キャラクターの下の地面を読む - 直接スクリプト

**引数と実行の流れ：**

- X/Y は self から取得され、WorldNum が現在のカードです。 cell には 1 回の呼び出しのすべてのフィールドが格納されます。
- インデックスは 0 で始まります。 cell[1] は高さであり、検索が成功したことを示すものではありません。空の配列はインデックス付けの前にチェックされます。

```csharp
var cell = UO.GetMapCell(UO.GetX(), UO.GetY(), UO.WorldNum());
if (Truth(ArrayLength(cell) == 3))
{
    UO.Print("Type: " + Convert.ToString(cell[0]));
    UO.Print("Land Z: " + Convert.ToString(cell[1]));
    UO.Print("Flags: " + Convert.ToString(cell[2]));
}
else
{
    UO.Print("Map cell unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。 2 つの隣接するセルを比較 - スクリプト関数

**引数と実行の流れ：**

- 2 回目のコールでは、どちらも同じカードを使用して東の広場を読み取ります。
- 地面の高さの違いは通行可能であることを証明するものではありません。壁、静電気、その他の物体は個別にチェックされます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var here = UO.GetMapCell(x, y, map);
    var east = UO.GetMapCell(x + 1, y, map);
    if (Truth(ArrayLength(here) == 3) && Truth(ArrayLength(east) == 3))
    {
        UO.Print("Land difference: " + Convert.ToString(east[1] - here[1]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。地球の底面と平均的な表面を比較する - スクリプト クラス

**引数と実行の流れ：**

- GetMapCell は Land.Z を読み取ります。 GetSurfaceZ は Land.AverageZ を読み取ります。
- どちらの値も高さです。傾斜地では異なる場合があります。これは家の床の高さではありません。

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
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var cell = UO.GetMapCell(x, y, map);
        if (Truth(ArrayLength(cell) == 3))
        {
            var average = UO.GetSurfaceZ(x, y, map);
            UO.Print("Base: " + Convert.ToString(cell[1]) + ", average: " + Convert.ToString(average));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
