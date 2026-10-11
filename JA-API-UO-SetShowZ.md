[Українська](API-UO-SetShowZ) · [Русский](RU-API-UO-SetShowZ) · [English](EN-API-UO-SetShowZ) · [Deutsch](DE-API-UO-SetShowZ) · [Français](FR-API-UO-SetShowZ) · [Italiano](IT-API-UO-SetShowZ) · [Español](ES-API-UO-SetShowZ) · [繁體中文](ZH-TW-API-UO-SetShowZ) · [日本語](JA-API-UO-SetShowZ) · [한국어](KO-API-UO-SetShowZ)

# UO.SetShowZ

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.SetShowZ(object? arg0);
```

ローカルフラグ showZ ランタイムを変更します。

## 引数

- `stateValue` - 0 がオフになります。ゼロ以外の整数にはすべてが含まれます。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- showZ に、NumberConversions.ToInt の後の0 または 1 の値を割り当てます。この関数自体は座標を変更せず、パケットを送信しません。
- これは、現在のランタイムの互換性ストレージです。プロジェクトのプライベート mulPath/showZ にはコンシューマがありません。この変更によってアセットが再ロードされたり、高さの表示が変更されることはありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- ローカルフラグ showZ ランタイムを変更します。

```csharp
UO.SetShowZ(1);
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- showZ に、NumberConversions.ToInt の後の0 または 1 の値を割り当てます。この関数自体は座標を変更せず、パケットを送信しません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetShowZ(0);
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- これは、現在のランタイムの互換性ストレージです。プロジェクトのプライベート mulPath/showZ にはコンシューマがありません。この変更によってアセットが再ロードされたり、高さの表示が変更されることはありません。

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
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetShowZ(value);
    }
}
```
