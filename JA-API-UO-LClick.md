[Українська](API-UO-LClick) · [Русский](RU-API-UO-LClick) · [English](EN-API-UO-LClick) · [Deutsch](DE-API-UO-LClick) · [Français](FR-API-UO-LClick) · [Italiano](IT-API-UO-LClick) · [Español](ES-API-UO-LClick) · [繁體中文](ZH-TW-API-UO-LClick) · [日本語](JA-API-UO-LClick) · [한국어](KO-API-UO-LClick)

# UO.LClick

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.LClick(object? arg0, object? arg1);
```

マウスの 1 回のクリック (左ボタン) を合成します。

## 引数

- `x` — 世界座標ではなく、ClassicUO ウィンドウ ピクセルの int X。
- `y` — 世界座標ではなく、ClassicUO ウィンドウ ピクセルの int Y。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Bridge は WarpMouse(x,y) を呼び出し、Mouse.Position と SDL_WarpMouseInWindow を更新してから、MouseButton を 1 回ダウン/アップします。ダブルクリックの間に一時停止はありません。
- 入力フォーカスのある開いた ClassicUO グラフィックス ウィンドウが必要です。それ以外の場合、RequireGameInput は InvalidOperationException をスローします。 user32 Mouse_even は Windows で使用できます。ドットの下のボタン/オブジェクトは、現在のインターフェイスによって異なります。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- マウスの 1 回のクリック (左ボタン) を合成します。

```csharp
UO.LClick(100, 100);
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Bridge は WarpMouse(x,y) を呼び出し、Mouse.Position と SDL_WarpMouseInWindow を更新してから、MouseButton を 1 回ダウン/アップします。ダブルクリックの間に一時停止はありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 120;
    var y = 140;
    UO.LClick(x, y);
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 入力フォーカスのある開いた ClassicUO グラフィックス ウィンドウが必要です。それ以外の場合、RequireGameInput は InvalidOperationException をスローします。 user32 Mouse_even は Windows で使用できます。ドットの下のボタン/オブジェクトは、現在のインターフェイスによって異なります。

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.LClick(x, y);
    }
}
```
