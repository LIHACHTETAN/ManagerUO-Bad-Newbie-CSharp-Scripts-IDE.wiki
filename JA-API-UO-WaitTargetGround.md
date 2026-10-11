[Українська](API-UO-WaitTargetGround) · [Русский](RU-API-UO-WaitTargetGround) · [English](EN-API-UO-WaitTargetGround) · [Deutsch](DE-API-UO-WaitTargetGround) · [Français](FR-API-UO-WaitTargetGround) · [Italiano](IT-API-UO-WaitTargetGround) · [Español](ES-API-UO-WaitTargetGround) · [繁體中文](ZH-TW-API-UO-WaitTargetGround) · [日本語](JA-API-UO-WaitTargetGround) · [한국어](KO-API-UO-WaitTargetGround)

# UO.WaitTargetGround

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.WaitTargetGround(object? arg0);
void UO.WaitTargetGround(object? arg0, object? arg1);
```

graphic/hue でアイテムを検索し、次のターゲットのキューに入れます。

## 引数

- `type` - グラフィック/type int、type という名前の 16 進文字列またはセット。これはserial のアイテムではありません。
- `color` - オプションのint hue;デフォルト -1 - 任意の色。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- スコープ: ground/コンテナ セレクター 1 (再帰検索なし)。 Bridge.FindType は、見つかった serial を返します。 serial>0 Bridge.WaitTargetObject が呼び出されたとき。これらのメソッドはランタイム TicksTarget を直接更新しません。
- 項目はありません - メッセージと CancelNextTarget。検索により、一般的な FindItem/FoundItems が変更される場合があります。このコマンドは、見つかった項目を使用せず、カーソルを待機しません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- graphic/hue でアイテムを検索し、次のターゲットのキューに入れます。

```csharp
UO.WaitTargetGround("0x0E21");
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- スコープ: ground/コンテナ セレクター 1 (再帰検索なし)。 Bridge.FindType は、見つかった serial を返します。 serial>0 Bridge.WaitTargetObject が呼び出されたとき。これらのメソッドはランタイム TicksTarget を直接更新しません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetGround("0x0E21", -1);
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 項目はありません - メッセージと CancelNextTarget。検索により、一般的な FindItem/FoundItems が変更される場合があります。このコマンドは、見つかった項目を使用せず、カーソルを待機しません。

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
        UO.WaitTargetGround("0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```
