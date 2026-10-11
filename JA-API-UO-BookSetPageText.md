[Українська](API-UO-BookSetPageText) · [Русский](RU-API-UO-BookSetPageText) · [English](EN-API-UO-BookSetPageText) · [Deutsch](DE-API-UO-BookSetPageText) · [Français](FR-API-UO-BookSetPageText) · [Italiano](IT-API-UO-BookSetPageText) · [Español](ES-API-UO-BookSetPageText) · [繁體中文](ZH-TW-API-UO-BookSetPageText) · [日本語](JA-API-UO-BookSetPageText) · [한국어](KO-API-UO-BookSetPageText)

# UO.BookSetPageText

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.BookSetPageText(object? arg0, object? arg1);
```

開いている編集可能なブックの 1 ページのテキストを置き換えます。

## 引数

- `Page` — serial 本ではなく、1 のページ番号。上限は、サーバーによって報告されるページ数です。
- `Text` — テキスト。行は Chr(10) ​​で区切られています。 Chr(13)が削除されました。 1 ページあたり最大 10 行、1 行あたり最大 53 文字。ヌル文字は禁止されています。

## 戻り値

void - 値なし。これは書き込みリクエストであり、true/false やサーバーの確認ではありません。サーバーにより編集が禁止されている場合があります。

## 動作

- まず、ゲームアクションを使用して目的の本を開きます。コマンドは最後に開いたブックを使用します: ID ブックは受け入れられません。複数の本をお持ちの場合は、正しいものを選択してください。 Get は、すでにロードされているページを読み取りますが、それ自体は不足しているページを要求しません。
- マネージャーでは、本の内容がセッションに保存されており、グラフィックなしで利用できます。ゲーム ウィンドウを閉じるとブックとドラフトが保存され、再度開くと復元されます。ワークブック自体を閉じると、開いているワークブックからそのワークブックが削除されます。接続を切断すると、サーバーの予約がリセットされます。
- 変更は、編集中の書籍にのみ適用できます。無効なページや長すぎるテキストは拒否されます。 BookSetText は最初の送信前にすべてのページをチェックします。遅延ページの誤りによって部分的な書き込みが行われることはありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接適用 - 直接スクリプト

**引数と実行の流れ：**

- すべての例では、必要なブックがすでに開かれており、必要なページが受信され、そのブックが記録用に編集中であることを前提としています。数字 1、2、3 はページ番号です。それらが存在することを確認してください。テキスト/名前はデモ用です。

```csharp
UO.BookSetPageText(2, "Camp A");
```

### 2。練習シナリオ - シナリオ機能

**引数と実行の流れ：**

- すべての例では、必要なブックがすでに開かれており、必要なページが受信され、そのブックが記録用に編集中であることを前提としています。数字 1、2、3 はページ番号です。それらが存在することを確認してください。テキスト/名前はデモ用です。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.BookSetPageText(1, "Supplies" + Chr(10) + "Bandages" + Chr(10) + "Food");
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- すべての例では、必要なブックがすでに開かれており、必要なページが受信され、そのブックが記録用に編集中であることを前提としています。数字 1、2、3 はページ番号です。それらが存在することを確認してください。テキスト/名前はデモ用です。
- 補助関数はそのまま与えられます。 true は、ローカルのチェックと呼び出しのみを実行することを意味します。サーバーによる録音の確認は返されません。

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
        var requested = AppendNote(1, "Return before night");
        return null;
    }

    dynamic AppendNote(dynamic page, dynamic line)
    {
        if (Truth(Len(line) > 53))
        {
            return false;
        }

        var previous = UO.BookGetPageText(page);
        if (Truth(previous == ""))
        {
            UO.BookSetPageText(page, line);
            return true;
        }

        var lineCount = 1;
        for (int index = (int)(1); index <= Len(previous); index += (int)(1))
        {
            if (Truth(Mid(previous, index, 1) == Chr(10)))
            {
                lineCount = lineCount + 1;
            }
        }

        if (Truth(lineCount >= 10))
        {
            return false;
        }

        UO.BookSetPageText(page, previous + Chr(10) + line);
        return true;
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    string Mid(object? value, int start, int length = int.MaxValue)
    {
        string text = Convert.ToString(value) ?? "";
        int offset = Math.Clamp(start - 1, 0, text.Length);
        return text.Substring(offset, Math.Min(Math.Max(0, length), text.Length - offset));
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
