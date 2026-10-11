[Українська](API-UO-GetStaticTilesArrayEx) · [Русский](RU-API-UO-GetStaticTilesArrayEx) · [English](EN-API-UO-GetStaticTilesArrayEx) · [Deutsch](DE-API-UO-GetStaticTilesArrayEx) · [Français](FR-API-UO-GetStaticTilesArrayEx) · [Italiano](IT-API-UO-GetStaticTilesArrayEx) · [Español](ES-API-UO-GetStaticTilesArrayEx) · [繁體中文](ZH-TW-API-UO-GetStaticTilesArrayEx) · [日本語](JA-API-UO-GetStaticTilesArrayEx) · [한국어](KO-API-UO-GetStaticTilesArrayEx)

# UO.GetStaticTilesArrayEx

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetStaticTilesArrayEx(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

四角形内のgraphic/type によって静的/マルチ/アイテムのエントリを検索します。

## 引数

- `Xmin` — 2 つの角度の世界座標。 0..65535。再配置された角度は正規化されます。面積は 1 000 000 細胞以下。境界が無効であると、マップが読み取られる前にスクリプト エラーが発生します。
- `Ymin` — 2 つの角度の世界座標。 0..65535。再配置された角度は正規化されます。面積は 1 000 000 細胞以下。境界が無効であると、マップが読み取られる前にスクリプト エラーが発生します。
- `Xmax` — 2 つの角度の世界座標。 0..65535。再配置された角度は正規化されます。面積は 1 000 000 細胞以下。境界が無効であると、マップが読み取られる前にスクリプト エラーが発生します。
- `Ymax` — 2 つの角度の世界座標。 0..65535。再配置された角度は正規化されます。面積は 1 000 000 細胞以下。境界が無効であると、マップが読み取られる前にスクリプト エラーが発生します。
- `WorldNum` — マップ/ファセット 0..255; UO.WorldNum() を使用してください。別のマップでは空の配列が得られます。マップがチャンク間で変更される場合、部分的な結果は破棄されます。
- `TileTypes` — 数値 graphic/type の配列;一致するそれぞれの type がオンになります。 type を繰り返してもエントリは重複しません。スカラーも 1 つの type として扱われます。空の配列はすべてを意味します type; 1 つの 0 の配列は 0 のみを検索します。

## 戻り値

配列エントリ [graphic, X, Y, Z, hue];すべてのフィールド int。 graphic - type、Z - ベース、hue - カラー。複数のセルエントリは分離されたままになります。一致するものはありません: 空の配列。数量は ArrayLength(結果) であり、結果そのものではありません。下付き文字は 0 で始まります。これは、bool、serial、または Pascal レコードではありません。 7 番目の出力パラメータはありません。

## 動作

- ローカルデータが読み取られます。検索では FindItem/FindCount は変更されず、移動、ターゲット、またはネットワーク コマンドは実行されません。
- 順序: X の昇順、X - Y 以内の昇順。 1 つのセルの記録にはブリッジの順序が保存されます。距離や高さによって並べ替えられることはありません。
- 検索は、約 1 ミリ秒のソフト バジェットで、最大 32 セルのチャンクで処理されます。キャンセルはサービングの間にチェックされます。複雑なセルまたはコールドリードは予算を超える可能性があります。広い領域を分割することをお勧めします。読んでいる間に世界が変わるかもしれません。
- 現在のクライアントの静的ブランチには、セルからの静的、マルチ、アイテムが含まれており、地上にロードされたアイテムも含まれます。土地と移動体は含まれません。これは、静的ファイルのみを選択する従来の方法よりも幅広いです。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。文字の近くを検索 - 直接スクリプト

**引数と実行の流れ：**

- x/y — 位置 self、地図 — 現在の地図。領域3×3には境界が含まれます。 Ex では 2 つの type が送信され、通常の形式では 1 つになります。リソースに合わせてサンプルを変更します。これは ID オブジェクトではなく、graphic です。

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0CCA;
types[1] = 0x0CCB;
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetStaticTilesArrayEx(x, y, x + 2, y + 2, map, types);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2。再配置された角度とすべてのフィールドの出力 - スクリプト関数

**引数と実行の流れ：**

- 領域2×2は、大きい角度から小さい角度に移動されます。アルゴリズム自体が境界を正規化します。行 - 1 つのレコード。 PrintTile は全体が宣言されており、数値のみをフォーマットし、何も移動しません。 graphic - type、x/y - 座標、z - 高さ、hue - 色。土地の場合、条件付き hue=0 が渡されます。土地レコードにはカラー フィールドがありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] types = new dynamic[checked((int)(1) + 1)];
    types[0] = 0x0CCA;
    types[1] = 0x0CCB;
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetStaticTilesArrayEx(x + 1, y + 1, x, y, map, types);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], row[4]);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。再試行制限付きの再ポーリング - スクリプト クラス

**引数と実行の流れ：**

- 1 つのセルに対する検索は 3 回までです。試行間 WaitAsync(250)。呼び出しごとに新しい結果が作成されます。長さがゼロであることは、オブジェクトがサーバーから永久に欠落しているのではなく、一致するものが存在しないことを意味します。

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
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = 0x0CCA;
        types[1] = 0x0CCB;
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetStaticTilesArrayEx(x, y, x, y, map, types);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
