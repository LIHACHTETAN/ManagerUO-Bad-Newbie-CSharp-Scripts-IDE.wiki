[Українська](API-UO-AddFigure) · [Русский](RU-API-UO-AddFigure) · [English](EN-API-UO-AddFigure) · [Deutsch](DE-API-UO-AddFigure) · [Français](FR-API-UO-AddFigure) · [Italiano](IT-API-UO-AddFigure) · [Español](ES-API-UO-AddFigure) · [繁體中文](ZH-TW-API-UO-AddFigure) · [日本語](JA-API-UO-AddFigure) · [한국어](KO-API-UO-AddFigure)

# UO.AddFigure

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.AddFigure(object? arg0);
```

ClassicUO ワールドマップにローカル図を追加し、その ID を返します。数値はクライアント側に保存され、ゲームサーバーには通知されません。

## 引数

## 戻り値

`int` は加算された数値の正の ID です。 `0` は、図形データが正しくない場合、またはカードが追加を拒否した場合に返されます。受け取ったIDを`UO.UpdateFigure`または`UO.RemoveFigure`に転送します。

## 動作

- `WorldMapGump` のローカル図を作成します。線、楕円、長方形、方向矢印、テキストがサポートされています。 `fcWorld` 座標はマップの変換と縮尺に従います。 `fcScreen` はマップ ウィンドウを基準にして測定されます。選択したファセットの形状が表示されます。

配列形式: `[kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text]`。 `kind`: `0` 線、`1` 楕円、`2` 長方形、`3` 方向矢印、`4` テキスト。 `coord`: `0` world、`1` 画面。 `color` は、Delphi `TColor` (`0x00BBGGRR`) バイトオーダーを使用します。ワールド座標と `x2=0,y2=0` を含む矢印の場合、開始点は現在のキャラクターです。互換性のために、歴史的な `brushColor` および `brushStyle` が採用されています。ビジュアル シェーディングは、Delphi との完全な一致を保証するものではありません。

Figure は、削除またはパージされるか、プロセスが終了するまで、クライアント コレクションに残ります。ファセットを変更すると、別のファセットに属する図形が非表示になるだけです。
- 少なくとも 9 フィールドが受け入れられます。 worldNum がない場合は、現在のカードが使用されます。テキストがない場合は、空の文字列が取得されます。種類は 0..4、座標 - 0..1 に限定されます。他の意味は 0 になります。負の worldNum を指定すると、どのファセットでも表示できます。 ID カウンターは SetYokoMapFigure がチェックされる前にインクリメントされるため、拒否されたピースは ID にギャップを残す可能性があります。 WorldMapGump 静的コレクションが進行中です。 1 つのマネージャーの通常のスクリプトは、共通の永続的なランタイム状態を使用します。
- brushColor と brushStyle はエントリに保存されますが、現在のレンダラはそれらを使用しません。線と長方形は輪郭として描画されます。楕円は 32 セグメントで構成されます。テキスト署名は kind=4; の場合にのみ描画されます。他の種類では出力されません。 color は、アウトラインを COLORREF 0x00BBGGRR の形式で指定します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。ゲームマップ上の四角形の赤い輪郭 - 直接スクリプト

**引数と実行の流れ：**

- kind=2 は赤い輪郭を描きます。値「Area」を持つテキストフィールドは保存されますが、この種類のラベルは描画されません。テキスト出力は kind=4 です。

```csharp
dynamic[] fig = new dynamic[checked((int)(11) + 1)];
fig[0] = 2;
fig[1] = 0;
fig[2] = UO.GetX("self")-3;
fig[3] = UO.GetY("self")-3;
fig[4] = UO.GetX("self")+3;
fig[5] = UO.GetY("self")+3;
fig[6] = 0;
fig[7] = 1;
fig[8] = 255;
fig[9] = UO.WorldNum();
fig[10] = "Area";
var figureId = UO.AddFigure(fig);
```

### 2。キャラクターからゲームマップ上の点への矢印 - スクリプト関数

**引数と実行の流れ：**

- world 座標と x2=0,y2=0 を使用すると、矢印の原点は描画時のキャラクターの位置から取得されます。 kind=3 の値が East のテキストは出力されません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] dirFig = new dynamic[checked((int)(11) + 1)];
    dirFig[0] = 3;
    dirFig[1] = 0;
    dirFig[2] = UO.GetX("self") + 10;
    dirFig[3] = UO.GetY("self");
    dirFig[4] = 0;
    dirFig[5] = 0;
    dirFig[6] = 0;
    dirFig[7] = 1;
    dirFig[8] = 65280;
    dirFig[9] = UO.WorldNum();
    dirFig[10] = "East";
    var arrowId = UO.AddFigure(dirFig);
    return null;
}
```

### 3。現在のファセットの 2 点の間に青い線を作成します。 - スクリプトクラス

**引数と実行の流れ：**

- 現在のファセットの 2 点の間に青い線を作成します。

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
        dynamic[] lineFig = new dynamic[checked((int)(11) + 1)];
        lineFig[0] = 0;
        lineFig[1] = 0;
        lineFig[2] = UO.GetX("self");
        lineFig[3] = UO.GetY("self");
        lineFig[4] = UO.GetX("self") + 8;
        lineFig[5] = UO.GetY("self");
        lineFig[6] = 0;
        lineFig[7] = 1;
        lineFig[8] = 16711680;
        lineFig[9] = UO.WorldNum();
        lineFig[10] = "";
        var lineId = UO.AddFigure(lineFig);
        return null;
    }
}
```
