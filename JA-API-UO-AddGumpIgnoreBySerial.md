[Українська](API-UO-AddGumpIgnoreBySerial) · [Русский](RU-API-UO-AddGumpIgnoreBySerial) · [English](EN-API-UO-AddGumpIgnoreBySerial) · [Deutsch](DE-API-UO-AddGumpIgnoreBySerial) · [Français](FR-API-UO-AddGumpIgnoreBySerial) · [Italiano](IT-API-UO-AddGumpIgnoreBySerial) · [Español](ES-API-UO-AddGumpIgnoreBySerial) · [繁體中文](ZH-TW-API-UO-AddGumpIgnoreBySerial) · [日本語](JA-API-UO-AddGumpIgnoreBySerial) · [한국어](KO-API-UO-AddGumpIgnoreBySerial)

# UO.AddGumpIgnoreBySerial

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.AddGumpIgnoreBySerial(object? arg0);
```

`UO.GetGumpInfo` によって使用されるローカル例外リストに serial ガンプを追加します。

## 引数

- `Serial` は、`UO.GetGumpInfo` を返す数値 serial ガンプです。

## 戻り値

`void`。 serial を追加してもウィンドウは閉じられず、サーバーがウィンドウを処理したことも確認されません。

## 動作

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。結果 UO.GetGumpInfo から serial 1073741824 でガンプを除去します。 - 直接スクリプト

**引数と実行の流れ：**

- 結果 UO.GetGumpInfo から serial 1073741824 でガンプを除去します。

```csharp
UO.AddGumpIgnoreBySerial(1073741824);
```

### 2。変数からserialを渡します。 - スクリプト機能

**引数と実行の流れ：**

- 変数からserialを渡します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ignoredSerial = 1073741824;
    UO.AddGumpIgnoreBySerial(ignoredSerial);
    return null;
}
```

### 3。 GetGumpInfo の出力から 2 つの serial ガンプを除去します。 - スクリプトクラス

**引数と実行の流れ：**

- GetGumpInfo の出力から 2 つの serial ガンプを除去します。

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
        UO.AddGumpIgnoreBySerial(1073741824);
        UO.AddGumpIgnoreBySerial(1073741825);
        return null;
    }
}
```
