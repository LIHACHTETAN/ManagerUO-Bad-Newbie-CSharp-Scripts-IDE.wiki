[Українська](API-UO-GetFoundedTextIndex) · [Русский](RU-API-UO-GetFoundedTextIndex) · [English](EN-API-UO-GetFoundedTextIndex) · [Deutsch](DE-API-UO-GetFoundedTextIndex) · [Français](FR-API-UO-GetFoundedTextIndex) · [Italiano](IT-API-UO-GetFoundedTextIndex) · [Español](ES-API-UO-GetFoundedTextIndex) · [繁體中文](ZH-TW-API-UO-GetFoundedTextIndex) · [日本語](JA-API-UO-GetFoundedTextIndex) · [한국어](KO-API-UO-GetFoundedTextIndex)

# UO.GetFoundedTextIndex

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.GetFoundedTextIndex();
```

選択したエントリがまだログに保存されている場合は、そのエントリの現在のインデックスを返します。

## 引数

パラメータはありません。

## 戻り値

int は、0 (最新の行) からの現在のインデックスです。 -1 は、選択の余地がない、または選択したエントリがすでに削除/削除されていることを意味します。これは InJournal の結果ではありません。1 をインデックスから差し引く必要はありません。

## 動作

- Search and Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのエントリのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- インデックスはレコードの ID に基づいて再計算されます。新しいメッセージを受信すると増加します。保存されている古いインデックスは定数 ID ではありません。テキストの場合は、GetFoundedText の方が安全です。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。見つかったレコードのインデックス - 直接スクリプト

**引数と実行の流れ：**

- 引数なしの Getter は、現在のスクリプトの選択内容を読み取ります。 0 — 新しい行、-1 — 現在のバッファーに行がありません。
- テキストは保存されたエントリから取得されるため、新しいメッセージによって置き換えられることはありません。

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var index = UO.GetFoundedTextIndex();
    var text = UO.GetFoundedText();
    UO.Print(Convert.ToString(index) + ": " + text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。チェックフォワードリード - スクリプト関数

**引数と実行の流れ：**

- Journal(0) は最後のエントリを選択します。チェックでは空のログは除外されます。
- 有効なエントリには空のテキストが許可されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.Journal(0);
    if (Truth(UO.GetFoundedTextIndex() >= 0))
    {
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。待機後のインデックスの更新 - スクリプト クラス

**引数と実行の流れ：**

- 100 ミリ秒待つと、新しいメッセージが到着します。同じエントリが再び見つかった後。
- 削除すると増加するか、-1になる可能性があります。 GetFoundedText には保存されたテキストがまだ含まれています。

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
        if (Truth(UO.InJournal("needle") > 0))
        {
            var before = UO.GetFoundedTextIndex();
            UO.Wait(100);
            var after = UO.GetFoundedTextIndex();
            UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
