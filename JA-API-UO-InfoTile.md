[Українська](API-UO-InfoTile) · [Русский](RU-API-UO-InfoTile) · [English](EN-API-UO-InfoTile) · [Deutsch](DE-API-UO-InfoTile) · [Français](FR-API-UO-InfoTile) · [Italiano](IT-API-UO-InfoTile) · [Español](ES-API-UO-InfoTile) · [繁體中文](ZH-TW-API-UO-InfoTile) · [日本語](JA-API-UO-InfoTile) · [한국어](KO-API-UO-InfoTile)

# UO.InfoTile

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.InfoTile();
void UO.InfoTile(object? arg0);
void UO.InfoTile(object? arg0, object? arg1);
```

現在のマップの土地/静的オブジェクトに関する情報を表示します。

## 引数

- `x` — 世界座標 X。引数が 1 つの形式では、Y は文字から取得されます。
- `y` — 世界座標 Y。2 つの引数は X/Y を指定します。このコマンドには Z パラメータやマップ パラメータはありません。

## 戻り値

void - 戻り値はありません。結果を serial、graphic/type、数量、または true/false として割り当てることはできません。情報はスクリプトに返されるのではなく、インターフェイス/ログに出力されます。

## 動作

- 引数のない対話型コマンドは、ground/static のスコープを開きます。アイテムやキャラクターの選択は拒否されます。選択したタイルがウィンドウとジャーナルに表示されます。
- 引数のない通常のスクリプトは、スコープなしでキャラクターの X/Y を読み取ります。座標シェイプは、指定されたセルのランドを特に探します。静的な Z レイヤーは選択されません。
- コマンドモードでは、見つかった土地もウィンドウに表示されます。通常のスクリプトではログに情報が出力されます。配列内の静的レコードを読み取るには、GetStaticTileData/GetWorldCell を使用します。
- マップをロードする必要があります。土地がない場合、返されるオブジェクトはありません - メッセージが表示されます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。キャラクターの下の地面 - 直接スクリプト

**引数と実行の流れ：**

- 引数はありません。この手順では、X/Y が文字から取得されます。
- これは情報の出力であり、配列やレイヤー番号ではありません。

```csharp
UO.InfoTile();
```

### 2。指定されたセルはスクリプト関数です

**引数と実行の流れ：**

- x=1445, y=1690 — 現在のカードのセル。
- コマンドはこのセルのグランドを記述します。静的オブジェクトの場合は、インタラクティブな選択または API 静的読み取りが必要です。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoTile(1445, 1690);
    return null;
}
```

### 3。 X に沿った隣接セル - シナリオ クラス

**引数と実行の流れ：**

- x のみが送信されます。 Y はキャラクターの座標のままです。
- 高さとマップは引数として指定されません。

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
        var x = UO.GetX() + 1;
        UO.InfoTile(x);
        return null;
    }
}
```
