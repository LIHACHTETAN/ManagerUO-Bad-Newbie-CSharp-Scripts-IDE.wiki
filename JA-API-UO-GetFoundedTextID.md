[Українська](API-UO-GetFoundedTextID) · [Русский](RU-API-UO-GetFoundedTextID) · [English](EN-API-UO-GetFoundedTextID) · [Deutsch](DE-API-UO-GetFoundedTextID) · [Français](FR-API-UO-GetFoundedTextID) · [Italiano](IT-API-UO-GetFoundedTextID) · [Español](ES-API-UO-GetFoundedTextID) · [繁體中文](ZH-TW-API-UO-GetFoundedTextID) · [日本語](JA-API-UO-GetFoundedTextID) · [한국어](KO-API-UO-GetFoundedTextID)

# UO.GetFoundedTextID

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.GetFoundedTextID();
```

一致した検索パターンの代替の番号を返します。

## 引数

パラメータはありません。

## 戻り値

int は空ではない代替案のリストの 0 から |: success|failed までのインデックスで、成功の場合は 0、失敗の場合は 1 が与えられます。適切な代替案が複数ある場合は、テンプレート内の最初の代替案が採用されます。試合なし、または直接 Journal または 0 の後。これは作成者の serial、行番号、メッセージの type ではありません。

## 動作

- Search and Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのエントリのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- まずは検索結果>0を確認してください。 0 の値自体は成功を確認するものではありません。エッジスペースと空の代替部分は、番号を付ける前に削除されます。
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  。この適応では、ID は代替を表し、作成者フィールドとタイプ フィールドは LineID/LineMsgType 経由で個別に利用できます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 2 つの結果 - 直接スクリプト

**引数と実行の流れ：**

- 成功は 0 の代替であり、失敗は 1 の代替です。検索の成功は個別にチェックされます。
- これはテキスト解析であり、サーバーによるゲーム動作の確認ではありません。

```csharp
if (Truth(UO.InJournal("success|failed") > 0))
{
    var outcome = UO.GetFoundedTextID();
    if (Truth(outcome == 0))
    {
        UO.Print("Success text");
    }
    else
    {
        UO.Print("Failure text");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。大文字と小文字を区別しない 3 つの選択肢 - スクリプト機能

**引数と実行の流れ：**

- -1 はレジスタを無効にします。結果 0、1、2 は選択肢の順序に対応します。
- 文字列に複数のオプションが含まれている場合は、順序で最初に一致したパターンが返されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.InJournal("mining|ore|empty", -1) > 0))
    {
        var kind = UO.GetFoundedTextID();
        UO.Print("Alternative: " + Convert.ToString(kind));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。別の行を読み取る前に結果を保存する - スクリプト クラス

**引数と実行の流れ：**

- Journal(0) ​​は選択肢を変更し、ID の選択肢をリセットするため、結果は事前に保存されます。
- Journal の後の新しい getter 呼び出しは、以前のパターンを記述しなくなりました。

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
        if (Truth(UO.InJournal("success|failed") > 0))
        {
            var outcome = UO.GetFoundedTextID();
            var latest = UO.Journal(0);
            UO.Print("Saved outcome: " + Convert.ToString(outcome));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
