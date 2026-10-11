[Українська](API-UO-WaitTextEntry) · [Русский](RU-API-UO-WaitTextEntry) · [English](EN-API-UO-WaitTextEntry) · [Deutsch](DE-API-UO-WaitTextEntry) · [Français](FR-API-UO-WaitTextEntry) · [Italiano](IT-API-UO-WaitTextEntry) · [Español](ES-API-UO-WaitTextEntry) · [繁體中文](ZH-TW-API-UO-WaitTextEntry) · [日本語](JA-API-UO-WaitTextEntry) · [한국어](KO-API-UO-WaitTextEntry)

# UO.WaitTextEntry

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.WaitTextEntry(object? arg0);
```

現在のガンプの textentry にテキストを書き込もうとします。

## 引数

- `Value` — テキスト経由 ToString;送信済みとして保存されます。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ExecuteClientApiCompatibility は SetGumpValue(-1, "textentry", -1, Text(0)) を呼び出します。 key=-1 は通常の null インデックスではありません。書き込みは、gump 実装で既存のフィールドがそのような ID にマップされる場合にのみ可能です。
- 将来のガンプを待たず、プロンプトも開かず、フックも登録しません。一致するフィールドがない場合、SetGumpValue はメッセージを表示します。既知のフィールドの場合は、明示的な ID/index とともに SetGump を使用します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 現在のガンプの textentry にテキストを書き込もうとします。

```csharp
UO.WaitTextEntry("Example");
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ExecuteClientApiCompatibility は SetGumpValue(-1, "textentry", -1, Text(0)) を呼び出します。 key=-1 は通常の null インデックスではありません。書き込みは、gump 実装で既存のフィールドがそのような ID にマップされる場合にのみ可能です。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitTextEntry("Example");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 将来のガンプを待たず、プロンプトも開かず、フックも登録しません。一致するフィールドがない場合、SetGumpValue はメッセージを表示します。既知のフィールドの場合は、明示的な ID/index とともに SetGump を使用します。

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
        UO.WaitTextEntry("Example");
        UO.Print("Check the target field in the current gump");
        return null;
    }
}
```
