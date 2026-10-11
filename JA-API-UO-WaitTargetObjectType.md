[Українська](API-UO-WaitTargetObjectType) · [Русский](RU-API-UO-WaitTargetObjectType) · [English](EN-API-UO-WaitTargetObjectType) · [Deutsch](DE-API-UO-WaitTargetObjectType) · [Français](FR-API-UO-WaitTargetObjectType) · [Italiano](IT-API-UO-WaitTargetObjectType) · [Español](ES-API-UO-WaitTargetObjectType) · [繁體中文](ZH-TW-API-UO-WaitTargetObjectType) · [日本語](JA-API-UO-WaitTargetObjectType) · [한국어](KO-API-UO-WaitTargetObjectType)

# UO.WaitTargetObjectType

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.WaitTargetObjectType(object? arg0, object? arg1);
void UO.WaitTargetObjectType(object? arg0, object? arg1, object? arg2);
```

指定されたオブジェクトと地上で見つかったオブジェクトの 2 つの連続したターゲットを準備します。

## 引数

- `id` — シリアル/ID オブジェクト: int、数値/16 進文字列、または確立されたエイリアス (例: "lasttarget")。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `type` - 2 番目のアイテムのグラフィック/type、int/16 進数/名前付きtype。
- `color` - 2 番目の主題のオプションの hue。デフォルトでは -1 どれでも。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- 最初の serial から GetObject までを許可します。 2 番目は、FindType(type,color,1,-1,false) を探します。両方が正の場合、bridge.WaitTargetObject(first,second) を呼び出します。ターゲットの順序は維持されます。
- 少なくとも 1 つの目標が欠落している/非ポジティブである場合 (メッセージと CancelNextTarget)、両方の目標は設定されていません。ブランチはTicksTargetを更新せず、アイテムを使用しません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 指定されたオブジェクトと地上で見つかったオブジェクトの 2 つの連続したターゲットを準備します。

```csharp
UO.WaitTargetObjectType("self", "0x0E21");
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- 最初の serial から GetObject までを許可します。 2 番目は、FindType(type,color,1,-1,false) を探します。両方が正の場合、bridge.WaitTargetObject(first,second) を呼び出します。ターゲットの順序は維持されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetObjectType("lasttarget", "0x0E21", -1);
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 少なくとも 1 つの目標が欠落している/非ポジティブである場合 (メッセージと CancelNextTarget)、両方の目標は設定されていません。ブランチはTicksTargetを更新せず、アイテムを使用しません。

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
        UO.WaitTargetObjectType("self", "0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```
