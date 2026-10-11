[Українська](API-UO-Forget) · [Русский](RU-API-UO-Forget) · [English](EN-API-UO-Forget) · [Deutsch](DE-API-UO-Forget) · [Français](FR-API-UO-Forget) · [Italiano](IT-API-UO-Forget) · [Español](ES-API-UO-Forget) · [繁體中文](ZH-TW-API-UO-Forget) · [日本語](JA-API-UO-Forget) · [한국어](KO-API-UO-Forget)

# UO.Forget

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.Forget(object? arg0);
```

メッセージなしで、保存された名前を実行時オブジェクトから削除します。

## 引数

- `name` — string に変換されるエントリ名。

## 戻り値

void - 戻り値はありません。

## 動作

- ブランチは state.Objects.Remove を呼び出します。 DeleteObject とは異なり、このフォームは確認を印刷したり、名前の欠落を報告したりしません。ゲーム ワールド オブジェクトは削除されません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。一時的な名前の削除 - 直接スクリプト

**引数と実行の流れ：**

- 名前と serial との関連付けのみが削除されます。

```csharp
UO.EasyObject("temporary",UO.Self());
UO.Forget("temporary");
```

### 2。名前がありません - スクリプト関数

**引数と実行の流れ：**

- 名前の欠落はメッセージなしで許可されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Forget("missing-example-name");
    return null;
}
```

### 3。変数からの名前 - スクリプトクラス

**引数と実行の流れ：**

- 削除は正確な名前文字列を参照します。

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
        var name = "temporary";
        UO.EasyObject(name, UO.Self());
        UO.Forget(name);
        return null;
    }
}
```
