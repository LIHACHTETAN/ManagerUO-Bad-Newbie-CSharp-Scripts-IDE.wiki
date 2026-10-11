[Українська](API-UO-TextOpen) · [Русский](RU-API-UO-TextOpen) · [English](EN-API-UO-TextOpen) · [Deutsch](DE-API-UO-TextOpen) · [Français](FR-API-UO-TextOpen) · [Italiano](IT-API-UO-TextOpen) · [Español](ES-API-UO-TextOpen) · [繁體中文](ZH-TW-API-UO-TextOpen) · [日本語](JA-API-UO-TextOpen) · [한국어](KO-API-UO-TextOpen)

# UO.TextOpen

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.TextOpen();
```

ローカルテキストウィンドウを開きます。

## 引数

パラメータはありません。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- _textWindowOpen=true を保存し、現在の _textWindow を使用して YokoTextWindowGump.Show を呼び出します。バッファはクリアされません。再度開くと、蓄積された行が表示されます。
- アクションはローカル インターフェイス/バッファです。ネットワーク メッセージやサーバーの確認はありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- ローカルテキストウィンドウを開きます。

```csharp
UO.TextOpen();
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- _textWindowOpen=true を保存し、現在の _textWindow を使用して YokoTextWindowGump.Show を呼び出します。バッファはクリアされません。再度開くと、蓄積された行が表示されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.TextPrint("Example");
    UO.TextOpen();
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- アクションはローカル インターフェイス/バッファです。ネットワーク メッセージやサーバーの確認はありません。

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
        UO.TextOpen();
        UO.Wait(500);
        UO.TextClose();
        return null;
    }
}
```
