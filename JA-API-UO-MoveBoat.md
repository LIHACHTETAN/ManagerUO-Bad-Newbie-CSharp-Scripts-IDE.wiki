[Українська](API-UO-MoveBoat) · [Русский](RU-API-UO-MoveBoat) · [English](EN-API-UO-MoveBoat) · [Deutsch](DE-API-UO-MoveBoat) · [Français](FR-API-UO-MoveBoat) · [Italiano](IT-API-UO-MoveBoat) · [Español](ES-API-UO-MoveBoat) · [繁體中文](ZH-TW-API-UO-MoveBoat) · [日本語](JA-API-UO-MoveBoat) · [한국어](KO-API-UO-MoveBoat)

# UO.MoveBoat

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.MoveBoat(object? arg0, object? arg1);
```

ボートの方向と速度を要求します。

## 引数

- `Direction` - int、下位 3 ビットは方向 0..7: N、NE、E、SE、S、SW、W、NW を指定します。
- `Speed` - int、0..255 に制限され、byte に削減されます。 0—停止リクエスト。セル/秒単位の速度ではなく、プロトコル コード。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Bridge.MoveBoat は BoatMovingManager.MoveRequest((Direction)(方向&7)、クランプ(速度,0,255))を呼び出します。現在のボートおよび制御権はクライアント/サーバーによって決定されます。
- パスファインダーを介してキャラクターを移動したり、ステップを待機したり、ボートの座標を返したりしません。サーバーがリクエストを拒否する可能性があります。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- ボートの方向と速度を要求します。

```csharp
UO.MoveBoat(0, 1);
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Bridge.MoveBoat は BoatMovingManager.MoveRequest((Direction)(方向&7)、クランプ(速度,0,255))を呼び出します。現在のボートおよび制御権はクライアント/サーバーによって決定されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MoveBoat(2, 1);
    UO.Wait(500);
    UO.StopBoat();
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- パスファインダーを介してキャラクターを移動したり、ステップを待機したり、ボートの座標を返したりしません。サーバーがリクエストを拒否する可能性があります。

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
        UO.MoveBoat(0, 0);
        return null;
    }
}
```
