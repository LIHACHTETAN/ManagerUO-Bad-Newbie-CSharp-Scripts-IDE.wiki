[Українська](API-UO-SetGump) · [Русский](RU-API-UO-SetGump) · [English](EN-API-UO-SetGump) · [Deutsch](DE-API-UO-SetGump) · [Français](FR-API-UO-SetGump) · [Italiano](IT-API-UO-SetGump) · [Español](ES-API-UO-SetGump) · [繁體中文](ZH-TW-API-UO-SetGump) · [日本語](JA-API-UO-SetGump) · [한국어](KO-API-UO-SetGump)

# UO.SetGump

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.SetGump(object? arg0, object? arg1, object? arg2);
void UO.SetGump(object? arg0, object? arg1, object? arg2, object? arg3);
```

既存のサーバーガンプのフィールドを変更します。

## 引数

- `gumpId` - 4 つの引数形式のみ: serial/id またはゼロのガンプ インデックス。 3 つのフォーム - 1 - 選択された/最後のガンプを使用します。
- `identifier` — 文字列「checkbox」、「radio」、または「textentry」。大文字と小文字は重要ではありません。サポートされていない名前を指定してもフィールドは変更されません。
- `key` - int: 最初の LocalSerial/ID 要素、次に指定された種類の要素間のインデックス 0。要素がありません - エラー メッセージ。
- `stateValue` — チェックボックス/ラジオの場合: 「チェック済み」、「true」、大文字と小文字を区別しない、またはゼロ以外の認識される int が含まれます。もう一方はオフになります。テキスト入力の場合 - ToString を介したすべてのテキスト。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- SetGumpValue は TrySetGumpValue を呼び出します。 0 を押すとメッセージが表示されます。既存のガンプのローカル フィールドを変更し、新しいウィンドウを待機するフックを登録しません。
- チェックボックス/テキストエントリを変更しても、それ自体はサーバーに応答を送信しません。応答するには、SendGumpSelect/WaitGump を介してボタンを選択します。ラジオ ボタンは別のビューで処理されます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 既存のサーバーガンプのフィールドを変更します。

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.SetGump("checkbox", 0, 1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- SetGumpValue は TrySetGumpValue を呼び出します。 0 を押すとメッセージが表示されます。既存のガンプのローカル フィールドを変更し、新しいウィンドウを待機するフックを登録しません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.SetGump(0, "textentry", 0, "Example");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- チェックボックス/テキストエントリを変更しても、それ自体はサーバーに応答を送信しません。応答するには、SendGumpSelect/WaitGump を介してボタンを選択します。ラジオ ボタンは別のビューで処理されます。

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
            UO.SetGump("radio", 0, "true");
            UO.SetGump("checkbox", 0, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
