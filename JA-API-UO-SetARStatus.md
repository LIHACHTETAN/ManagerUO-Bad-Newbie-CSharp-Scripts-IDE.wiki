[Українська](API-UO-SetARStatus) · [Русский](RU-API-UO-SetARStatus) · [English](EN-API-UO-SetARStatus) · [Deutsch](DE-API-UO-SetARStatus) · [Français](FR-API-UO-SetARStatus) · [Italiano](IT-API-UO-SetARStatus) · [Español](ES-API-UO-SetARStatus) · [繁體中文](ZH-TW-API-UO-SetARStatus) · [日本語](JA-API-UO-SetARStatus) · [한국어](KO-API-UO-SetARStatus)

# UO.SetARStatus

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.SetARStatus(object? arg0);
```

自動再接続を有効または無効にします。

## 引数

- `Value` - 0 がオフになります。ゼロ以外の整数にはすべてが含まれます。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Bridge.SetAutoReconnect は自動再接続設定を変更します。値は有効であると解釈されます != 0;サーバーへの即時のログイン/ログアウトはありません。
- クライアントの設定を変更します。この値は接続テストの結果ではなく、サーバーによる処理を確認するものではありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 自動再接続を有効または無効にします。

```csharp
UO.SetARStatus(1);
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Bridge.SetAutoReconnect は自動再接続設定を変更します。値は有効であると解釈されます != 0;サーバーへの即時のログイン/ログアウトはありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetARStatus(0);
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- クライアントの設定を変更します。この値は接続テストの結果ではなく、サーバーによる処理を確認するものではありません。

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
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.SetARStatus(mode);
    }
}
```
