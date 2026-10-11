[Українська](API-UO-UnsetCatchBag) · [Русский](RU-API-UO-UnsetCatchBag) · [English](EN-API-UO-UnsetCatchBag) · [Deutsch](DE-API-UO-UnsetCatchBag) · [Français](FR-API-UO-UnsetCatchBag) · [Italiano](IT-API-UO-UnsetCatchBag) · [Español](ES-API-UO-UnsetCatchBag) · [繁體中文](ZH-TW-API-UO-UnsetCatchBag) · [日本語](JA-API-UO-UnsetCatchBag) · [한국어](KO-API-UO-UnsetCatchBag)

# UO.UnsetCatchBag

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.UnsetCatchBag();
```

Grab の受信コンテナをクリアします。

## 引数

パラメータはありません。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ExecuteLegacyManualAlias は UnsetReceivingContainer を呼び出します。ブリッジは ReceivingContainer=0 を割り当てます。続くGrabではバックパックを使用。これはバッグの取り外しではありません。
- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- Grab の受信コンテナをクリアします。

```csharp
UO.UnsetCatchBag();
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ExecuteLegacyManualAlias は UnsetReceivingContainer を呼び出します。ブリッジは ReceivingContainer=0 を割り当てます。続くGrabではバックパックを使用。これはバッグの取り外しではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetCatchBag("backpack");
    UO.UnsetCatchBag();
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
        UO.UnsetCatchBag();
        UO.Print(UO.Backpack());
        return null;
    }
}
```
