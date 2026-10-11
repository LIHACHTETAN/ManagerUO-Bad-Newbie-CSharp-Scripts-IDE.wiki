[Українська](API-UO-GetTileXYM) · [Русский](RU-API-UO-GetTileXYM) · [English](EN-API-UO-GetTileXYM) · [Deutsch](DE-API-UO-GetTileXYM) · [Français](FR-API-UO-GetTileXYM) · [Italiano](IT-API-UO-GetTileXYM) · [Español](ES-API-UO-GetTileXYM) · [繁體中文](ZH-TW-API-UO-GetTileXYM) · [日本語](JA-API-UO-GetTileXYM) · [한국어](KO-API-UO-GetTileXYM)

# UO.GetTileXYM

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetTileXYM(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

現在ロードされているゲーム カードのセルのオブジェクト チェーンから、一致する graphic ID を読み取ります。

## 引数

- `x` — X セル、int を調整します。
- `y` — Y セル、int を調整します。
- `map` — カード番号。 World.MapIndex と一致し、World.Map が存在する必要があります。
- `tileStart` — 下部の有効なグラフィック境界線。
- `tileEnd` — グラフィックの上部に含まれる境界線。逆の範囲は再配置されず、一致は生成されません。
- `uoPath` - 互換性パラメータは string に変換されますが、現在のブリッジはそれを使用せず、他のファイル フォルダ UO をロードしません。

## 戻り値

フラットクワッドを含む int 配列 [graphic,x,y,z,graphic,x,y,z,...]。マップ エラーでは、空の配列とメッセージが表示されます。一致しない場合も空の配列になります。

## 動作

- World.Map.GetTile(x,y).TNext に従い、tileStart<=Graphic<=tileEnd をチェックします。オブジェクト タイプは個別にフィルタリングされません。オブジェクト タイプは単なる静的なものではなく、セルのチェーンです。
- このコマンドは、クライアントのロードされたジオメトリを読み取ります。別のマップ/ファセットからのデータはロードされません。 uoPath パラメータはファイルのダウンロードには使用されません。エントリの数は配列の長さ/4と同じです。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。現在のセルのすべてのグラフは直接スクリプトです

**引数と実行の流れ：**

- 各エントリには 4 つの int が必要です。

```csharp
var tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,"");
UO.Print(Convert.ToString(ArrayLength(tiles)/4));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2。 graphic と高さを印刷 - スクリプト関数

**引数と実行の流れ：**

- インデックス i と i+3 は、同じレコードの graphic と z に対応します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tiles = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 0, 65535, "");
    for (int i = (int)(0); i <= ArrayLength(tiles) - 1; i += (int)(4))
    {
        UO.Print(Convert.ToString(tiles[i]) + " " + Convert.ToString(tiles[i + 3]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3。逆範囲 - スクリプトクラス

**引数と実行の流れ：**

- 範囲 100..99 には graphic が含まれず、空の配列が生成されます。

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
        var tiles = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 100, 99, "");
        UO.Print(Convert.ToString(ArrayLength(tiles)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
