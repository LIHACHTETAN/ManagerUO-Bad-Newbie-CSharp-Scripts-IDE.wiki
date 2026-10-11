[Українська](API-UO-SaveConfig) · [Русский](RU-API-UO-SaveConfig) · [English](EN-API-UO-SaveConfig) · [Deutsch](DE-API-UO-SaveConfig) · [Français](FR-API-UO-SaveConfig) · [Italiano](IT-API-UO-SaveConfig) · [Español](ES-API-UO-SaveConfig) · [繁體中文](ZH-TW-API-UO-SaveConfig) · [日本語](JA-API-UO-SaveConfig) · [한국어](KO-API-UO-SaveConfig)

# UO.SaveConfig

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.SaveConfig();
```

現在の ClassicUO プロファイルを保存します。

## 引数

パラメータはありません。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- SaveConfig は Invoke 経由で ProfileManager.SaveCurrentProfile を呼び出します。このコマンドはローカル プロファイル設定を書き込みます。パスはProfileManagerから取得されます。
- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 現在の ClassicUO プロファイルを保存します。

```csharp
UO.SaveConfig();
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- SaveConfig は Invoke 経由で ProfileManager.SaveCurrentProfile を呼び出します。このコマンドはローカル プロファイル設定を書き込みます。パスはProfileManagerから取得されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ProfileName());
    UO.SaveConfig();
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
        UO.SaveConfig();
        UO.Print(UO.ShardPath());
        return null;
    }
}
```
