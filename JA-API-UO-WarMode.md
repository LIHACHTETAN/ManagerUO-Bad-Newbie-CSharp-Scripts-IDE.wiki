[Українська](API-UO-WarMode) · [Русский](RU-API-UO-WarMode) · [English](EN-API-UO-WarMode) · [Deutsch](DE-API-UO-WarMode) · [Français](FR-API-UO-WarMode) · [Italiano](IT-API-UO-WarMode) · [Español](ES-API-UO-WarMode) · [繁體中文](ZH-TW-API-UO-WarMode) · [日本語](JA-API-UO-WarMode) · [한국어](KO-API-UO-WarMode)

# UO.WarMode

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.WarMode();
void UO.WarMode(object? arg0);
```

キャラクターの戦闘モードを読み取るかクエリします。

## 引数

- `mode` — オプションの int: 0 は無効になり、ゼロ以外の値は有効になります。引数のない形式は読み取りのみを行います。

## 戻り値

引数なし 数値フラグ int: 1 - 戦闘モードの現在のプレイヤー、0 - 平和モード/プレイヤーなし。モード - null では、結果はありません。

## 動作

- WarMode() は Player.InWarMode をローカルで読み取ります。 WarMode(モード)は、選択したモードでGameActions.ToggleWarModeを呼び出します。 Player がないとリクエストは実行されません。
- 引数を含むフォームの結果を変数に代入しないでください。即時再読はオンラインでの確認ではありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- キャラクターの戦闘モードを読み取るかクエリします。

```csharp
var active = UO.WarMode();
UO.Print(active);
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- WarMode() は Player.InWarMode をローカルで読み取ります。 WarMode(モード)は、選択したモードでGameActions.ToggleWarModeを呼び出します。 Player がないとリクエストは実行されません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WarMode(1);
    UO.Wait(250);
    UO.Print(UO.WarMode());
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 引数を含むフォームの結果を変数に代入しないでください。即時再読はオンラインでの確認ではありません。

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
        var before = UO.WarMode();
        UO.WarMode(0);
        UO.Print(before);
        return null;
    }
}
```
