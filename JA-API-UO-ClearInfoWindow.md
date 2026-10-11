[Українська](API-UO-ClearInfoWindow) · [Русский](RU-API-UO-ClearInfoWindow) · [English](EN-API-UO-ClearInfoWindow) · [Deutsch](DE-API-UO-ClearInfoWindow) · [Français](FR-API-UO-ClearInfoWindow) · [Italiano](IT-API-UO-ClearInfoWindow) · [Español](ES-API-UO-ClearInfoWindow) · [繁體中文](ZH-TW-API-UO-ClearInfoWindow) · [日本語](JA-API-UO-ClearInfoWindow) · [한국어](KO-API-UO-ClearInfoWindow)

# UO.ClearInfoWindow

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.ClearInfoWindow();
```

クライアントのテキストウィンドウの行をクリアします。

## 引数

パラメータはありません。

## 戻り値

void - 戻り値はありません。

## 動作

- TextClear はバッファをクリアします。ウィンドウが開いている場合は、空のコンテンツでウィンドウを更新します。窓は必ずしも閉まるわけではありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。状態のクリア - 直接スクリプト

**引数と実行の流れ：**

- クライアントのテキストウィンドウの行をクリアします。

```csharp
UO.ClearInfoWindow();
```

### 2。セットアップ後にクリア - スクリプト機能

**引数と実行の流れ：**

- 以前に追加したテキスト ウィンドウの行をクリアします。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.FillInfoWindow("status");
    UO.ClearInfoWindow();
    return null;
}
```

### 3。再パージ - スクリプト クラス

**引数と実行の流れ：**

- 空のセットをクリアすることは許容され、新しい設定は作成されません。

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
        UO.ClearInfoWindow();
        UO.ClearInfoWindow();
        return null;
    }
}
```
