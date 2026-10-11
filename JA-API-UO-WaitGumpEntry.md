[Українська](API-UO-WaitGumpEntry) · [Русский](RU-API-UO-WaitGumpEntry) · [English](EN-API-UO-WaitGumpEntry) · [Deutsch](DE-API-UO-WaitGumpEntry) · [Français](FR-API-UO-WaitGumpEntry) · [Italiano](IT-API-UO-WaitGumpEntry) · [Español](ES-API-UO-WaitGumpEntry) · [繁體中文](ZH-TW-API-UO-WaitGumpEntry) · [日本語](JA-API-UO-WaitGumpEntry) · [한국어](KO-API-UO-WaitGumpEntry)

# UO.WaitGumpEntry

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.WaitGumpEntry(object? arg0, object? arg1);
void UO.WaitGumpEntry(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitGumpEntry(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

現在のガンプの最大 3 つのテキスト入力フィールドを変更します。

## 引数

- `index` — int ID 要素またはゼロインデックス (SetGump など)。引数はセレクターと値のペアで指定します。
- `index2` — int ID 要素またはゼロインデックス (SetGump など)。引数はセレクターと値のペアで指定します。
- `index3` — int ID 要素またはゼロインデックス (SetGump など)。引数はセレクターと値のペアで指定します。
- `state` — ToString までのフィールド値。チェックボックスには「チェック済み」/「true」/ゼロ以外の数値が含まれています。 textentry はテキストを受け入れます。
- `text` — ToString までのフィールド値。チェックボックスには「チェック済み」/「true」/ゼロ以外の数値が含まれています。 textentry はテキストを受け入れます。
- `state2` — ToString までのフィールド値。チェックボックスには「チェック済み」/「true」/ゼロ以外の数値が含まれています。 textentry はテキストを受け入れます。
- `text2` — ToString までのフィールド値。チェックボックスには「チェック済み」/「true」/ゼロ以外の数値が含まれています。 textentry はテキストを受け入れます。
- `state3` — ToString までのフィールド値。チェックボックスには「チェック済み」/「true」/ゼロ以外の数値が含まれています。 textentry はテキストを受け入れます。
- `text3` — ToString までのフィールド値。チェックボックスには「チェック済み」/「true」/ゼロ以外の数値が含まれています。 textentry はテキストを受け入れます。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ExecuteLegacyManualAlias は引数をペアで処理し、それぞれに対して SetGumpValue(-1, "textentry", selector, value) を呼び出します。登録されたすべてのフォームは、2、4、または 6 の引数です。
- UO.Wait という名前は待つという意味ではありません。ブロッキングや将来のガンプのためのキューはありません。フィールドが欠落している場合は、エラーが表示されます。ボタンの応答は送信されません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 現在のガンプの最大 3 つのテキスト入力フィールドを変更します。

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.WaitGumpEntry(0, "Example");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ExecuteLegacyManualAlias は引数をペアで処理し、それぞれに対して SetGumpValue(-1, "textentry", selector, value) を呼び出します。登録されたすべてのフォームは、2、4、または 6 の引数です。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitGumpEntry(0, "First", 1, "Second");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- UO.Wait という名前は待つという意味ではありません。ブロッキングや将来のガンプのためのキューはありません。フィールドが欠落している場合は、エラーが表示されます。ボタンの応答は送信されません。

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.WaitGumpEntry(0, "First", 1, "Second", 2, "Third");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
