[Українська](API-UO-TextPrint) · [Русский](RU-API-UO-TextPrint) · [English](EN-API-UO-TextPrint) · [Deutsch](DE-API-UO-TextPrint) · [Français](FR-API-UO-TextPrint) · [Italiano](IT-API-UO-TextPrint) · [Español](ES-API-UO-TextPrint) · [繁體中文](ZH-TW-API-UO-TextPrint) · [日本語](JA-API-UO-TextPrint) · [한국어](KO-API-UO-TextPrint)

# UO.TextPrint

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.TextPrint(object? arg0);
```

ローカル テキスト ウィンドウに行を追加して開きます。

## 引数

- `text` — テキスト経由 ToString;送信済みとして保存されます。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- 限界では、MaxTextWindowLines=2000 は古い行を削除し、テキストまたは空の行を追加し、_textWindowOpen=true を設定してウィンドウを表示します。これはログの UO.Print ではなく、サーバーへの発言でもありません。
- アクションはローカル インターフェイス/バッファです。ネットワーク メッセージやサーバーの確認はありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- ローカル テキスト ウィンドウに行を追加して開きます。

```csharp
UO.TextPrint("Example");
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- 限界では、MaxTextWindowLines=2000 は古い行を削除し、テキストまたは空の行を追加し、_textWindowOpen=true を設定してウィンドウを表示します。これはログの UO.Print ではなく、サーバーへの発言でもありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var message = "Line 1";
    UO.TextPrint(message);
    UO.TextPrint("Line 2");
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
        UO.TextClear();
        UO.TextPrint("Fresh report");
        UO.TextClose();
        return null;
    }
}
```
