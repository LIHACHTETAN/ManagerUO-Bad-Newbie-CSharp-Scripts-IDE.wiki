[Українська](API-UO-CloseMenu) · [Русский](RU-API-UO-CloseMenu) · [English](EN-API-UO-CloseMenu) · [Deutsch](DE-API-UO-CloseMenu) · [Français](FR-API-UO-CloseMenu) · [Italiano](IT-API-UO-CloseMenu) · [Español](ES-API-UO-CloseMenu) · [繁體中文](ZH-TW-API-UO-CloseMenu) · [日本語](JA-API-UO-CloseMenu) · [한국어](KO-API-UO-CloseMenu)

# UO.CloseMenu

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.CloseMenu();
```

CancelForYoko を介して、アクティブな古いサーバーのメニューをすべてキャンセルします。

## 引数

パラメータはありません。

## 戻り値

void - 戻り値はありません。

## 動作

- スナップショット ServerMenus を反復処理し、各モデルを破棄します。自動メニュー フックは削除されず、任意のガンプ/インターフェイス ウィンドウは閉じられません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。開いているメニューをキャンセル - 直接スクリプト

**引数と実行の流れ：**

- キャンセルは古いMenuGump/サーバーメニューに適用されます。

```csharp
UO.CloseMenu();
```

### 2。フックを削除してメニューをキャンセル - スクリプト関数

**引数と実行の流れ：**

- 自動選択と開いたメニューは別のコマンドで処理されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelAllMenuHooks();
    UO.CloseMenu();
    return null;
}
```

### 3。表示後にキャンセル - スクリプト クラス

**引数と実行の流れ：**

- メニューをキャンセルした後でも、リストのスナップショットはアイテムに保存されます。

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
        var items = UO.GetLastMenuItems();
        UO.Print(Convert.ToString(ArrayLength(items)));
        UO.CloseMenu();
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
