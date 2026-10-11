[Українська](API-UO-TextClear) · [Русский](RU-API-UO-TextClear) · [English](EN-API-UO-TextClear) · [Deutsch](DE-API-UO-TextClear) · [Français](FR-API-UO-TextClear) · [Italiano](IT-API-UO-TextClear) · [Español](ES-API-UO-TextClear) · [繁體中文](ZH-TW-API-UO-TextClear) · [日本語](JA-API-UO-TextClear) · [한국어](KO-API-UO-TextClear)

# UO.TextClear

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.TextClear();
```

ローカル テキスト ウィンドウのバッファをクリアします。

## 引数

パラメータはありません。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- _textWindow をクリアします。ウィンドウが開いていた場合は、空のリストを表示して再表示します。閉じたウィンドウは閉じたままになります。クライアントログはクリアされません。
- アクションはローカル インターフェイス/バッファです。ネットワーク メッセージやサーバーの確認はありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- ローカル テキスト ウィンドウのバッファをクリアします。

```csharp
UO.TextClear();
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- _textWindow をクリアします。ウィンドウが開いていた場合は、空のリストを表示して再表示します。閉じたウィンドウは閉じたままになります。クライアントログはクリアされません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.TextPrint("Old line");
    UO.TextClear();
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
        UO.TextClose();
        UO.TextClear();
        UO.TextOpen();
        return null;
    }
}
```
