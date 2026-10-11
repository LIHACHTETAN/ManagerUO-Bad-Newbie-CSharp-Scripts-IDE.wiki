[Українська](API-UO-RemoveNeckless) · [Русский](RU-API-UO-RemoveNeckless) · [English](EN-API-UO-RemoveNeckless) · [Deutsch](DE-API-UO-RemoveNeckless) · [Français](FR-API-UO-RemoveNeckless) · [Italiano](IT-API-UO-RemoveNeckless) · [Español](ES-API-UO-RemoveNeckless) · [繁體中文](ZH-TW-API-UO-RemoveNeckless) · [日本語](JA-API-UO-RemoveNeckless) · [한국어](KO-API-UO-RemoveNeckless)

# UO.RemoveNeckless

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.RemoveNeckless();
```

ネックレイヤーからアイテムを削除するようリクエストします。

## 引数

パラメータはありません。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ExecuteLegacyManualAlias は Unequip(「ネック」) を呼び出します。 ConvertLayer は数値レイヤー、ブリッジを選択します。 Unequip はバックパックへの転送を要求します。
- 従来のコマンドの内部 Unequip (1/0) の結果は破棄されます。別の回線で電話してください。アイテム/バックパックがない場合、リクエストは実行されない場合があります。呼び出し後のObjAtLayer チェックでは、ローカル状態のみが読み取られます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- ネックレイヤーからアイテムを削除するようリクエストします。

```csharp
UO.RemoveNeckless();
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ExecuteLegacyManualAlias は Unequip(「ネック」) を呼び出します。 ConvertLayer は数値レイヤー、ブリッジを選択します。 Unequip はバックパックへの転送を要求します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ObjAtLayer("Neck"));
    UO.RemoveNeckless();
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 従来のコマンドの内部 Unequip (1/0) の結果は破棄されます。別の回線で電話してください。アイテム/バックパックがない場合、リクエストは実行されない場合があります。呼び出し後のObjAtLayer チェックでは、ローカル状態のみが読み取られます。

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
        UO.RemoveNeckless();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Neck"));
        return null;
    }
}
```
