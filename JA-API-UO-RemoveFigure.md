[Українська](API-UO-RemoveFigure) · [Русский](RU-API-UO-RemoveFigure) · [English](EN-API-UO-RemoveFigure) · [Deutsch](DE-API-UO-RemoveFigure) · [Français](FR-API-UO-RemoveFigure) · [Italiano](IT-API-UO-RemoveFigure) · [Español](ES-API-UO-RemoveFigure) · [繁體中文](ZH-TW-API-UO-RemoveFigure) · [日本語](JA-API-UO-RemoveFigure) · [한국어](KO-API-UO-RemoveFigure)

# UO.RemoveFigure

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.RemoveFigure(object? arg0);
```

ローカルマップ図をIDで削除します。

## 引数

- `FigureID` - int ID、AddFigure が返されました。これはserial アイテムでも、ID ガンプでもありません。

## 戻り値

int — 削除された図形の存在による Bridge.RemoveMapFigure: 1/0 の結果。ランタイム エントリは、ブリッジの結果に関係なく削除されます。

## 動作

- 最初にbridge.RemoveMapFigureを呼び出し、次にstate.MapFigures.Remove(id)を呼び出して、ブリッジの結果を返します。不明 ID はシェイプを作成せず、サーバー アクションをトリガーしません。
- 地図上のローカルな人物は世界の対象ではありません。他の形状とサーバーのジオメトリは変更されません。
- WorldMapGump はプロセスの静的辞書に画像を保存します。 1 つのワールド/プロファイルの通常のスクリプト/チャット/マクロは、共通の GetPersistentState とカウンター ID を使用します。個々の Manager プロセスは図面を共有しません。 World.Clear/YokoScripts.Clear およびプロファイル状態のロードでは、この辞書はクリアまたは復元されません (ローダーは UserStatics のみを復元します)。したがって、worldNum を考慮すると、図面は同じプロセス内でワールド/プロファイルが変更されても存続できます。新しい状態では、既存の ID 図面を再度強調できます。 ClearFigures は、図面と現在の状態の記録を明示的にクリアします。成功 - データの書き込み/削除。表示の証明ではありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- ローカルマップ図をIDで削除します。

```csharp
UO.Print(UO.RemoveFigure(1));
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- 最初にbridge.RemoveMapFigureを呼び出し、次にstate.MapFigures.Remove(id)を呼び出して、ブリッジの結果を返します。不明 ID はシェイプを作成せず、サーバー アクションをトリガーしません。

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
        UO.Print(UO.RemoveFigure(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 地図上のローカルな人物は世界の対象ではありません。他の形状とサーバーのジオメトリは変更されません。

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
        var id = 1;
        var first = UO.RemoveFigure(id);
        var second = UO.RemoveFigure(id);
        UO.Print(Convert.ToString(first) + " " + Convert.ToString(second));
        return null;
    }
}
```
