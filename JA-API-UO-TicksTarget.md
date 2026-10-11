[Українська](API-UO-TicksTarget) · [Русский](RU-API-UO-TicksTarget) · [English](EN-API-UO-TicksTarget) · [Deutsch](DE-API-UO-TicksTarget) · [Français](FR-API-UO-TicksTarget) · [Italiano](IT-API-UO-TicksTarget) · [Español](ES-API-UO-TicksTarget) · [繁體中文](ZH-TW-API-UO-TicksTarget) · [日本語](JA-API-UO-TicksTarget) · [한국어](KO-API-UO-TicksTarget)

# UO.TicksTarget

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.TicksTarget();
```

WaitTargetObject/WaitTargetTile とその呼び出しシェルを介して、ターゲットの最後のプロビジョニング タイムスタンプを読み取ります。

## 引数

パラメータはありません。

## 戻り値

int — 準備時の UO.Timer の値 (実行開始から 10 分の 1 秒単位)。最初のそのようなトレーニングの前 - 0。これはマークであり、待機期間、ミリ秒、および ID ターゲットではありません。

## 動作

- 即時 TargetToObject/TargetToTile/TargetToXYZ はキューを準備せず、このマークを更新しません。
- 一部の検索コマンドは、ブリッジを介して直接答えを返します。 TicksTarget は、目標変更の世界時ではありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。準備の瞬間を思い出してください - 直接脚本

**引数と実行の流れ：**

- 引数はありません。 WaitTargetSelf は標高を更新します。
- スタンプは 10 分の 1 秒単位で測定されます。

```csharp
UO.WaitTargetSelf();
var stamp = UO.TicksTarget();
UO.Print(Convert.ToString(stamp));
UO.CancelWaitTarget();
```

### 2。経過時間の計算 - スクリプト関数

**引数と実行の流れ：**

- UO.Wait=250 ミリ秒。
- マークが離散的であるため、経過時間は通常、250 ではなく 2 または 3 になります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetObject("self");
    await Delay(250);
    var elapsed = UO.Timer() - UO.TicksTarget();
    UO.Print("Tenths: " + Convert.ToString(elapsed));
    UO.CancelWaitTarget();
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 3。数値 serial - シナリオ クラスが同じ時間を確保する

**引数と実行の流れ：**

- あなたのキャラクターのselfId - int serial。
- 数値形式は文字列形式と同様にマークを更新します。 TicksTarget にはパラメータがありません。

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
        var selfId = UO.Hex2Int(UO.GetSerial("self"));
        UO.WaitTargetObject(selfId);
        UO.Print(Convert.ToString(UO.TicksTarget()));
        UO.CancelWaitTarget();
        return null;
    }
}
```
