[Українська](API-UO-PartyCanLootMe) · [Русский](RU-API-UO-PartyCanLootMe) · [English](EN-API-UO-PartyCanLootMe) · [Deutsch](DE-API-UO-PartyCanLootMe) · [Français](FR-API-UO-PartyCanLootMe) · [Italiano](IT-API-UO-PartyCanLootMe) · [Español](ES-API-UO-PartyCanLootMe) · [繁體中文](ZH-TW-API-UO-PartyCanLootMe) · [日本語](JA-API-UO-PartyCanLootMe) · [한국어](KO-API-UO-PartyCanLootMe)

# UO.PartyCanLootMe

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.PartyCanLootMe(object? arg0);
```

パーティーメンバーが死体からアイテムを削除できるかどうかを変更します。

## 引数

- `Value` - 0 がオフになります。ゼロ以外の整数にはすべてが含まれます。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- PartyCanLoot はローカルで Party.CanLoot を設定し、RequestPartyLootState (有効) を呼び出します。ゼロ以外の値はオンになり、0はオフになります。サーバーは引き続きルールをチェックします。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- パーティーメンバーが死体からアイテムを削除できるかどうかを変更します。

```csharp
UO.PartyCanLootMe(1);
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- PartyCanLoot はローカルで Party.CanLoot を設定し、RequestPartyLootState (有効) を呼び出します。ゼロ以外の値はオンになり、0はオフになります。サーバーは引き続きルールをチェックします。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.PartyCanLootMe(0);
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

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
        UO.PartyCanLootMe(mode);
    }
}
```
