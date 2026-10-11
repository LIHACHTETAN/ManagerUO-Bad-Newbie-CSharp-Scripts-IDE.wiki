[Українська](API-UO-CancelMenu) · [Русский](RU-API-UO-CancelMenu) · [English](EN-API-UO-CancelMenu) · [Deutsch](DE-API-UO-CancelMenu) · [Français](FR-API-UO-CancelMenu) · [Italiano](IT-API-UO-CancelMenu) · [Español](ES-API-UO-CancelMenu) · [繁體中文](ZH-TW-API-UO-CancelMenu) · [日本語](JA-API-UO-CancelMenu) · [한국어](KO-API-UO-CancelMenu)

# UO.CancelMenu

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.CancelMenu();
```

登録されているすべての自動フックを古いクライアント サーバー メニューから削除します。

## 引数

パラメータはありません。

## 戻り値

void - 戻り値はありません。

## 動作

- ClearMenuHooks マネージャーに電話します。 AutoMenu と WaitMenu を含む、単一の永続的な選択ルールが削除されます。このコマンドは、すでに開いているメニューを閉じません。 CloseMenuはこれに使用されます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。すべてのフックを削除 - 直接スクリプト

**引数と実行の流れ：**

- 削除はクライアント メニュー フックのセット全体に適用されます。

```csharp
UO.CancelMenu();
```

### 2。アクションの制限 AutoMenu - スクリプト関数

**引数と実行の流れ：**

- フックはすぐに取り外されます。今後、一致するメニューは自動的に選択されなくなります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AutoMenu("Choose material", "Iron");
    UO.CancelMenu();
    return null;
}
```

### 3。自動選択を停止してメニューを閉じる - スクリプト クラス

**引数と実行の流れ：**

- 最初のコマンドはフックを削除します。 2 つ目は、開いている古いメニューを個別にキャンセルします。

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
        UO.CancelMenu();
        UO.CloseMenu();
        return null;
    }
}
```
