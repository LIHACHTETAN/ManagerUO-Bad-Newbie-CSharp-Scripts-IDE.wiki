[Українська](API-UO-ResetProfile) · [Русский](RU-API-UO-ResetProfile) · [English](EN-API-UO-ResetProfile) · [Deutsch](DE-API-UO-ResetProfile) · [Français](FR-API-UO-ResetProfile) · [Italiano](IT-API-UO-ResetProfile) · [Español](ES-API-UO-ResetProfile) · [繁體中文](ZH-TW-API-UO-ResetProfile) · [日本語](JA-API-UO-ResetProfile) · [한국어](KO-API-UO-ResetProfile)

# UO.ResetProfile

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.ResetProfile();
```

アクティブなプロファイルをデフォルト値にリセットします。

## 引数

パラメータはありません。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ResetProfile は ProfileManager.ResetCurrentProfileToDefault を呼び出します。アクティブなプロファイルがない場合は、エラーが表示されます。ローカル設定を変更するため、保存されたユーザー値が失われる可能性があります。
- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- アクティブなプロファイルをデフォルト値にリセットします。

```csharp
UO.ResetProfile();
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ResetProfile は ProfileManager.ResetCurrentProfileToDefault を呼び出します。アクティブなプロファイルがない場合は、エラーが表示されます。ローカル設定を変更するため、保存されたユーザー値が失われる可能性があります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ProfileName());
    UO.ResetProfile();
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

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
        UO.ResetProfile();
        UO.SaveConfig();
        return null;
    }
}
```
