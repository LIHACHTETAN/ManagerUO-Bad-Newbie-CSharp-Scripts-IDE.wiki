[Українська](API-UO-AddGumpIgnoreByID) · [Русский](RU-API-UO-AddGumpIgnoreByID) · [English](EN-API-UO-AddGumpIgnoreByID) · [Deutsch](DE-API-UO-AddGumpIgnoreByID) · [Français](FR-API-UO-AddGumpIgnoreByID) · [Italiano](IT-API-UO-AddGumpIgnoreByID) · [Español](ES-API-UO-AddGumpIgnoreByID) · [繁體中文](ZH-TW-API-UO-AddGumpIgnoreByID) · [日本語](JA-API-UO-AddGumpIgnoreByID) · [한국어](KO-API-UO-AddGumpIgnoreByID)

# UO.AddGumpIgnoreByID

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.AddGumpIgnoreByID(object? arg0);
```

`UO.GetGumpInfo` によって使用されるローカル例外リストに数値 ID ガンプを追加します。

## 引数

- `ID` は、`UO.GetGumpInfo` を返す数値 ID ガンプです。

## 戻り値

`void`。 ID を追加してもウィンドウは閉じられず、サーバーがウィンドウを処理したことも確認されません。

## 動作

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 UO.GetGumpInfoの結果からID 123でガンプを解消します。 - 直接スクリプト

**引数と実行の流れ：**

- UO.GetGumpInfoの結果からID 123でガンプを解消します。

```csharp
UO.AddGumpIgnoreByID(123);
```

### 2。例外をスローする前に、ID を変数に格納します。 - スクリプト機能

**引数と実行の流れ：**

- 例外をスローする前に、ID を変数に格納します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ignoredId = 123;
    UO.AddGumpIgnoreByID(ignoredId);
    return null;
}
```

### 3。 ID を追加します。各例外は GetGumpInfo に影響します。 - スクリプトクラス

**引数と実行の流れ：**

- ID を追加します。各例外は GetGumpInfo に影響します。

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
        UO.AddGumpIgnoreByID(123);
        UO.AddGumpIgnoreByID(456);
        return null;
    }
}
```
