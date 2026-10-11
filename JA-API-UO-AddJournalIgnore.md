[Українська](API-UO-AddJournalIgnore) · [Русский](RU-API-UO-AddJournalIgnore) · [English](EN-API-UO-AddJournalIgnore) · [Deutsch](DE-API-UO-AddJournalIgnore) · [Français](FR-API-UO-AddJournalIgnore) · [Italiano](IT-API-UO-AddJournalIgnore) · [Español](ES-API-UO-AddJournalIgnore) · [繁體中文](ZH-TW-API-UO-AddJournalIgnore) · [日本語](JA-API-UO-AddJournalIgnore) · [한국어](KO-API-UO-AddJournalIgnore)

# UO.AddJournalIgnore

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.AddJournalIgnore(object? arg0);
```

ClassicUO ゲーム ログ エントリ用のローカル テキスト フィルターを追加します。

## 引数

- `Convert.ToString` - 日記エントリのテキスト内で検索する空ではないテキストの断片。

## 戻り値

`void`。このコマンドは一致の数を返しません。

## 動作

- テキストの端が切れています。空行は追加されません。レコードをチェックするとき、部分文字列の検索は大文字と小文字を区別せずに実行されます。一致したエントリはクライアント ログ内でローカルに隠されます。サーバーはフィルターを受信しません。 `UO.ClearJournalIgnore()` は、追加されたすべてのテキストフィルターをクリアします。すでに表示されているエントリは、消去しても復元されません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。このフレーズを含む新しい投稿を非表示にします。 - 直接スクリプト

**引数と実行の流れ：**

- このフレーズを含む新しい投稿を非表示にします。

```csharp
UO.AddJournalIgnore("You see");
```

### 2。フィルターは、大文字と小文字を区別しない部分文字列を検索します。 - スクリプト機能

**引数と実行の流れ：**

- フィルターは、大文字と小文字を区別しない部分文字列を検索します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var phrase = "vendor";
    UO.AddJournalIgnore(phrase);
    return null;
}
```

### 3。複数の呼び出しでは、独立したテキスト フィルターが追加されます。 - スクリプトクラス

**引数と実行の流れ：**

- 複数の呼び出しでは、独立したテキスト フィルターが追加されます。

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
        UO.AddJournalIgnore("You see");
        UO.AddJournalIgnore("vendor");
        return null;
    }
}
```
