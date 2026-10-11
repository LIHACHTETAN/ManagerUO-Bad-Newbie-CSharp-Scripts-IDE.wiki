[Українська](API-UO-IsTreeTile) · [Русский](RU-API-UO-IsTreeTile) · [English](EN-API-UO-IsTreeTile) · [Deutsch](DE-API-UO-IsTreeTile) · [Français](FR-API-UO-IsTreeTile) · [Italiano](IT-API-UO-IsTreeTile) · [Español](ES-API-UO-IsTreeTile) · [繁體中文](ZH-TW-API-UO-IsTreeTile) · [日本語](JA-API-UO-IsTreeTile) · [한국어](KO-API-UO-IsTreeTile)

# UO.IsTreeTile

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.IsTreeTile(object? arg0, object? arg1);
```

セルの特性をローカル マップ データと照合してチェックします。

## 引数

- `x` — 現在のカードの int X セル。画面ピクセルではなく世界座標。
- `y` — 現在のカードの int Y セル。画面ピクセルではなく世界座標。

## 戻り値

数値フラグ int: 1 — 条件に一致するオブジェクトが見つかりました。 0 - そのようなオブジェクトが存在しないか、セル/カードにアクセスできません。

## 動作

- AnyTileAt はロードされたセルの TNext チェーンをバイパスします。条件 IsTreeTile: StaticFilters.IsTree によってスタティック/マルチが認識されます。
- このチェックでは、ローカルのタイルデータ/フィルターについて説明します。マイニングされたリソースの可用性、国を越えた能力、範囲、またはマイニングのためのサーバー許可を約束するものではありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- セルの特性をローカル マップ データと照合してチェックします。

```csharp
UO.Print(UO.IsTreeTile(UO.GetX(), UO.GetY()));
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- AnyTileAt はロードされたセルの TNext チェーンをバイパスします。条件 IsTreeTile: StaticFilters.IsTree によってスタティック/マルチが認識されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsTreeTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- このチェックでは、ローカルのタイルデータ/フィルターについて説明します。マイニングされたリソースの可用性、国を越えた能力、範囲、またはマイニングのためのサーバー許可を約束するものではありません。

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
        var x = UO.GetX();
        var y = UO.GetY();
        var before = UO.IsTreeTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsTreeTile(x, y));
        return null;
    }
}
```
