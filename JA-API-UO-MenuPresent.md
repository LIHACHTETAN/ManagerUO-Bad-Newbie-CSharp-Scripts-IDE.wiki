[Українська](API-UO-MenuPresent) · [Русский](RU-API-UO-MenuPresent) · [English](EN-API-UO-MenuPresent) · [Deutsch](DE-API-UO-MenuPresent) · [Français](FR-API-UO-MenuPresent) · [Italiano](IT-API-UO-MenuPresent) · [Español](ES-API-UO-MenuPresent) · [繁體中文](ZH-TW-API-UO-MenuPresent) · [日本語](JA-API-UO-MenuPresent) · [한국어](KO-API-UO-MenuPresent)

# UO.MenuPresent

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.MenuPresent();
```

MenuPresent は WaitingMenu を直接呼び出します。

## 引数

パラメータはありません。

## 戻り値

数値フラグ int: 1 - サーバーメニューがあります。 0 - いいえ。

## 動作

- MenuPresent は WaitingMenu を直接呼び出します。 GetGumpsCount、コンテキスト メニュー、または登録されたフックはチェックしません。
- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- MenuPresent は WaitingMenu を直接呼び出します。

```csharp
UO.Print(UO.MenuPresent());
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- MenuPresent は WaitingMenu を直接呼び出します。 GetGumpsCount、コンテキスト メニュー、または登録されたフックはチェックしません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.MenuPresent()))
    {
        UO.Print(UO.GetLastMenuItems());
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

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
        var before = UO.MenuPresent();
        UO.Wait(500);
        var after = UO.MenuPresent();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
