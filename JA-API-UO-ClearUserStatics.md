[Українська](API-UO-ClearUserStatics) · [Русский](RU-API-UO-ClearUserStatics) · [English](EN-API-UO-ClearUserStatics) · [Deutsch](DE-API-UO-ClearUserStatics) · [Français](FR-API-UO-ClearUserStatics) · [Italiano](IT-API-UO-ClearUserStatics) · [Español](ES-API-UO-ClearUserStatics) · [繁體中文](ZH-TW-API-UO-ClearUserStatics) · [日本語](JA-API-UO-ClearUserStatics) · [한국어](KO-API-UO-ClearUserStatics)

# UO.ClearUserStatics

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.ClearUserStatics();
```

すべてのユーザー静的ランタイム エントリとローカル静的マネージャー オブジェクトを削除します。

## 引数

パラメータはありません。

## 戻り値

void - 戻り値はありません。

## 動作

- 状態。UserStatics およびマネージャー オブジェクトはクリアされます。アップロードされたマップ ファイルと実サーバーのアイテムは削除されません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。状態のクリア - 直接スクリプト

**引数と実行の流れ：**

- すべてのユーザー静的ランタイム エントリとローカル静的マネージャー オブジェクトを削除します。

```csharp
UO.ClearUserStatics();
```

### 2。セットアップ後にクリア - スクリプト機能

**引数と実行の流れ：**

- 現在のセルにローカル静的静的を追加し、すべてのカスタム静的静的を削除します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var localStatic = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.WorldNum());
    UO.ClearUserStatics();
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
        UO.ClearUserStatics();
        UO.ClearUserStatics();
        return null;
    }
}
```
