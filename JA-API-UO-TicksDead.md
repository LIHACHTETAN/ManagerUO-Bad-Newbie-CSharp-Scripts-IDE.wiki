[Українська](API-UO-TicksDead) · [Русский](RU-API-UO-TicksDead) · [English](EN-API-UO-TicksDead) · [Deutsch](DE-API-UO-TicksDead) · [Français](FR-API-UO-TicksDead) · [Italiano](IT-API-UO-TicksDead) · [Español](ES-API-UO-TicksDead) · [繁體中文](ZH-TW-API-UO-TicksDead) · [日本語](JA-API-UO-TicksDead) · [한국어](KO-API-UO-TicksDead)

# UO.TicksDead

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.TicksDead();
```

初めて気づいた死亡を読み取るか、マークを付けます。

## 引数

パラメータはありません。

## 戻り値

int — ランタイムの開始から 10 分の 1 秒単位の UO.Timer、最初は 0。死亡者数や死亡期間ではありません。

## 動作

- 各呼び出しで、bridge.Dead()!=0 および ticksDead==0 の場合、Timer() が保存されます。それ以外の場合は、前の ticksDead を返します。復活後、この方法ではフィールドはリセットされません。
- これは、観察された死亡時の最初の呼び出し TicksDead のマークであり、サーバー イベントの正確な時刻ではありません。最初の 10 分の 1 秒で、0 の値をリセットできます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 初めて気づいた死亡を読み取るか、マークを付けます。

```csharp
UO.Print(UO.TicksDead());
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- 各呼び出しで、bridge.Dead()!=0 および ticksDead==0 の場合、Timer() が保存されます。それ以外の場合は、前の ticksDead を返します。復活後、この方法ではフィールドはリセットされません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsDead()))
    {
        var stamp = UO.TicksDead();
        UO.Print(UO.Timer() - stamp);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- これは、観察された死亡時の最初の呼び出し TicksDead のマークであり、サーバー イベントの正確な時刻ではありません。最初の 10 分の 1 秒で、0 の値をリセットできます。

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
        var before = UO.TicksDead();
        UO.Wait(500);
        UO.Print(before = UO.TicksDead());
        return null;
    }
}
```
