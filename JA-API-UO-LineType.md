[Українська](API-UO-LineType) · [Русский](RU-API-UO-LineType) · [English](EN-API-UO-LineType) · [Deutsch](DE-API-UO-LineType) · [Français](FR-API-UO-LineType) · [Italiano](IT-API-UO-LineType) · [Español](ES-API-UO-LineType) · [繁體中文](ZH-TW-API-UO-LineType) · [日本語](JA-API-UO-LineType) · [한국어](KO-API-UO-LineType)

# UO.LineType

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.LineType();
```

選択したログ エントリのテキスト カテゴリを返します。

## 引数

パラメータはありません。

## 戻り値

int - クライアントのカテゴリ TextType: 0 CLIENT、1 SYSTEM、2 OBJECT、3 GUILD_ALLY。仕方がありません0。これは表示カテゴリーであり、serial、graphic、MessageType ではありません。

## 動作

- Search and Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのエントリのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- Getter は検索を実行せず、最新の行を選択します。 Null/空の値は有効なデータである可能性があります。検索結果を考慮してください。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。検索後にフィールドを読み取る - 直接スクリプト

**引数と実行の流れ：**

- Notice — 検索されたテキストの例。 Getter は、検索が成功した後にのみパラメーターなしで呼び出されます。
- int - クライアントのカテゴリ TextType: 0 CLIENT、1 SYSTEM、2 OBJECT、3 GUILD_ALLY。仕方がありません0。これは表示カテゴリーであり、serial、graphic、MessageType ではありません。

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineType();
    UO.Print("Text category: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。特定の行のフィールドを読み取る - スクリプト関数

**引数と実行の流れ：**

- Journal(0) は新しいエントリを選択します。インデックスと値はPrintまで読み込まれます。
- インデックス チェックを使用すると、レコードが存在しないことと、有効な null または空のフィールドを区別できます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineType();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。次のルックアップの前にフィールドを保存 - スクリプト クラス

**引数と実行の流れ：**

- 最初の検索では成功が選択され、2 番目の検索では選択が置換またはリセットされます。保存されたファイルには、必須フィールドのコピーがすでに含まれています。
- 保存された var は、新たな検索、メッセージの消去または受信によって変更されません。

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineType();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
