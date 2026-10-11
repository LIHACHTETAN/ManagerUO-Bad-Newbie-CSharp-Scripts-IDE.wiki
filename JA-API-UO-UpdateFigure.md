[Українська](API-UO-UpdateFigure) · [Русский](RU-API-UO-UpdateFigure) · [English](EN-API-UO-UpdateFigure) · [Deutsch](DE-API-UO-UpdateFigure) · [Français](FR-API-UO-UpdateFigure) · [Italiano](IT-API-UO-UpdateFigure) · [Español](ES-API-UO-UpdateFigure) · [繁體中文](ZH-TW-API-UO-UpdateFigure) · [日本語](JA-API-UO-UpdateFigure) · [한국어](KO-API-UO-UpdateFigure)

# UO.UpdateFigure

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.UpdateFigure(object? arg0, object? arg1);
```

既存のローカル マップ図の説明を置き換えます。

## 引数

- `FigureID` - int ID 状態。 MapFigures が AddFigure によって受信されました。不明な ID は 0 を与えます。
- `figure` — | を含む配列または文字列: [kind,coord,x1,y1,x2,y2,brushColor,brushStyle,color,worldNum,text]。最初の 9 数値フィールドの最小数。 worldNum はデフォルトで現在のマップであり、テキストはデフォルトで空です。
- `figure[0] (kind)` - 種類は 0..4、coord - 0..1、FigureID - 正である必要があります。 WorldMapGump.SetYokoMapFigure は、これらの境界に違反すると 0 を返します。
- `figure[1] (coord)` - 種類は 0..4、coord - 0..1、FigureID - 正である必要があります。 WorldMapGump.SetYokoMapFigure は、これらの境界に違反すると 0 を返します。

## 戻り値

数値フラグ int: 1 - 解析は成功し、ブリッジされました。 SetMapFigure はゼロ以外の結果を返し、その後レコードが更新されました。 0 - ID はありません。構造体/数値テキスト フィールド エラーまたはブリッジが失敗しました。

## 動作

- TryMapFigureArg は配列または |string を受け入れます。最初の 9 フィールドが変換されます。数値テキストはTryStr2Intでチェックされます。サポートされていないビュー/短い表記法 - 0、他のビュー変換エラーによりスクリプトが中断される可能性があります。
- ブリッジに障害が発生した場合、既存のランタイム エントリは置き換えられません。成功すると、SerializeMapFigure が10 数値フィールドとテキストとともに保存されます。この図はローカルのみであり、サーバー項目ではありません。
- 種類: 0 線、1 楕円 (32 輪郭セグメント)、2 長方形輪郭、3 矢印、4 テキスト。 coord=0 — マップに変換された世界座標、 coord=1 — マップ描画領域を基準としたピクセル。 x1/y1 および x2/y2 - 端/境界。世界の矢印 x2=y2=0 は、プレイヤーの開始点と x1/y1 のゴールを設定します。色 — 0x00BBGGRR (マイナー byte 赤)、輪郭の色。 brushColor/brushStyle は保存されますが、レンダーではそれらを読み込まず、塗りつぶしがありません。 worldNum<0 は任意のマップに表示されます。それ以外の場合は、指定されたマップのみが表示されます。テキストは、アウトラインの色ではなく、マップ フォントの最初のポイント (非テキスト図形の場合は +3 ピクセル) に描画されます。
- WorldMapGump はプロセスの静的辞書に画像を保存します。 1 つのワールド/プロファイルの通常のスクリプト/チャット/マクロは、共通の GetPersistentState とカウンター ID を使用します。個々の Manager プロセスは図面を共有しません。 World.Clear/YokoScripts.Clear およびプロファイル状態のロードでは、この辞書はクリアまたは復元されません (ローダーは UserStatics のみを復元します)。したがって、worldNum を考慮すると、図面は同じプロセス内でワールド/プロファイルが変更されても存続できます。新しい状態では、既存の ID 図面を再度強調できます。 ClearFigures は、図面と現在の状態の記録を明示的にクリアします。成功 - データの書き込み/削除。表示の証明ではありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 既存のローカル マップ図の説明を置き換えます。

```csharp
dynamic[] figure = new dynamic[checked((int)(8) + 1)];
figure[0] = 0;
figure[1] = 0;
figure[2] = 100;
figure[3] = 100;
figure[4] = 101;
figure[5] = 101;
figure[6] = 0;
figure[7] = 0;
figure[8] = 0;
UO.Print(UO.UpdateFigure(1, figure));
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- TryMapFigureArg は配列または |string を受け入れます。最初の 9 フィールドが変換されます。数値テキストはTryStr2Intでチェックされます。サポートされていないビュー/短い表記法 - 0、他のビュー変換エラーによりスクリプトが中断される可能性があります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] figure = new dynamic[checked((int)(10) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = UO.GetX() + 1;
    figure[5] = UO.GetY() + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    figure[10] = "Example";
    var id = UO.AddFigure(figure);
    if (Truth(id > 0))
    {
        UO.Print(UO.UpdateFigure(id, figure));
        UO.RemoveFigure(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- ブリッジに障害が発生した場合、既存のランタイム エントリは置き換えられません。成功すると、SerializeMapFigure が10 数値フィールドとテキストとともに保存されます。この図はローカルのみであり、サーバー項目ではありません。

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
        var figure = "0|0|100|100|101|101|0|0|0";
        UO.Print(UO.UpdateFigure(1, figure));
        return null;
    }
}
```
