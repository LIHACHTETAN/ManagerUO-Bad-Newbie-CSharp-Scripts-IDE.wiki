[Українська](API-UO-InJournal) · [Русский](RU-API-UO-InJournal) · [English](EN-API-UO-InJournal) · [Deutsch](DE-API-UO-InJournal) · [Français](FR-API-UO-InJournal) · [Italiano](IT-API-UO-InJournal) · [Español](ES-API-UO-InJournal) · [繁體中文](ZH-TW-API-UO-InJournal) · [日本語](JA-API-UO-InJournal) · [한국어](KO-API-UO-InJournal)

# UO.InJournal

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.InJournal(object? arg0);
int UO.InJournal(object? arg0, object? arg1);
int UO.InJournal(object? arg0, object? arg1, object? arg2);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

ローカル ログでメッセージを検索し、見つかったレコードをそのフィールドとともに保存します。

## 引数

- `pattern` — 検索された部分文字列または | によるいくつかの代替 (例: success|failed)。各選択肢の端にあるスペースは削除され、空の選択肢はスキップされます。これは正規表現ではなくプレーンテキストです。空ではないテンプレートを使用してください。
- `Convert.ToString` — 検索された部分文字列または | によるいくつかの代替 (例: success|failed)。各選択肢の端にあるスペースは削除され、空の選択肢はスキップされます。これは正規表現ではなくプレーンテキストです。空ではないテンプレートを使用してください。
- `maxLinesOrIgnoreCase` — 2 つの引数の形式のみ: -1 — 利用可能なログ全体。大文字と小文字は区別されません。 0 - 行をチェックしません。正の数 - この数の最後の行をチェックしてください。大文字と小文字は区別されます。その他の負の値は0 に限定されます。
- `serial` — 3 番目以降の引数には拡張形式が含まれます。この形式の 2 番目の引数は、graphic/type ではなく、メッセージ作成者の数値 serial です。 -1 はフィルターを無効にします。 0 は serial=0 を選択します。数値を含む 16 進文字列も数値に変換されます。ここではオブジェクトのエイリアス名は許可されません。
- `color` — 拡張形式の 3 番目の引数は数値 UO hue; -1 または 0xFFFF はフィルターを無効にします。 0 は hue=0 を選択します。ここはRGBではありません。
- `startTime` — オプションの開始ラベル Now()、ミリ秒単位の int。正の endTime が与えられた場合、値 startTime=0 は実行の開始を意味します。両方のマークがないか、正でない場合、時間フィルターはありません。
- `endTime` — オプションの終了ラベル Now()、ミリ秒単位の int。不在または 0 - 現在の時刻。正の境界の順序は重要ではありません。未来のラベルは現在の時間に限定されます。
- `newestOnly` - オプションの bool、デフォルトの false。 true は最初の一致後に検索を停止します。 LineCount 次に、0 または 1。 false は一致する行をすべてカウントし、引き続き最新のものを選択します。
- `caseSensitive` - オプションの bool 拡張形式、デフォルトは false です。 true では大文字と小文字が区別されます。一方、パターンのみのフォームでは、常に大文字と小文字が区別されます。

## 戻り値
int: 0 – 適切なラインがありません。正の数値は、1 から始まるログ全体の終わりから数えた、最も新しい一致エントリの位置です。これは一致数やパターン代替数ではありません。ゼロインデックスには LineIndex/GetFoundedTextIndex を使用し、一致数には LineCount を使用し、代替番号には GetFoundedTextID を使用します。後続の新しいメッセージによってインデックスが変更される可能性がありますが、選択したレコードの保存されたフィールドは引き続き使用できます。

## 動作

- Search and Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのエントリのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- 検索では新しいテキストは必要ありません。現在の InJournal の空のパターンは任意の文字列と一致しますが、ID に代替を提供しません。文字列をチェックするには、HighJournal/LowJournal を使用します。
- 2 つの引数形式では、serial ではなく、制限/ケースを指定します。 serial の場合は、カラーも渡すことが必須です。引数 1 つ SetJournalLine を使用すると、検索範囲を制限できます。
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

Now() は、現在の実行のホストを提供します。これは、ログが使用する同じネイティブ クロックのミリ秒単位の整数です。これを、Environment.TickCount、Unix 時間、または独自のストップウォッチに置き換えないでください。原点は異なります。通常の .cs/.csproj プログラムでは、渡された CSharpScriptGlobals で context.Now() を呼び出します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。メッセージの大文字と小文字を区別してチェック - 直接スクリプト

**引数と実行の流れ：**

- pattern=これは部分文字列です。大文字と小文字が重要です。 found=0 は存在しないことを意味します。
- テキストは見つかったエントリからコピーされます。新しいメッセージが到着しても、それは置き換えられません。

```csharp
var found = UO.InJournal("You see");
if (Truth(found > 0))
{
    var text = UO.GetFoundedText();
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。複数選択では大文字と小文字が区別されません - スクリプト関数

**引数と実行の流れ：**

- 2 番目の引数 -1 は、行制限を削除し、大文字と小文字の区別を無効にします。
- 結果=成功の場合は0、失敗の場合は1。これは発言者の ID ではなく、代替案の番号です。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.InJournal("success|failed", -1);
    if (Truth(found > 0))
    {
        var outcome = UO.GetFoundedTextID();
        UO.Print("Alternative: " + Convert.ToString(outcome));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。最後の 20 行だけをチェックする - スクリプト クラス

**引数と実行の流れ：**

- 20 - チェックする最大行数。大文字と小文字が重要です。 matches - チェックされた領域内の一致する行の数。
- 見つかったものには位置プラス 1 が含まれていますが、一致しません。診断テキストを書き込むと、ログが追加される場合もあります。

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
        var found = UO.InJournal("bank", 20);
        var matches = UO.LineCount();
        UO.Print("Matches: " + Convert.ToString(matches));
        return null;
    }
}
```

### 4。すべての詳細オプション - 直接スクリプト

**引数と実行の流れ：**

- serial=0x00001234 — 著者の例、color=0x0044 — hue。実際の値に置き換えます。 starting/endTime — ミリ秒マーク。
- true の場合は最初の行で検索を停止します。 false では大文字と小文字が区別されません。 350 ms だけ個別に待機しますが、InJournal 自体は待機しません。

```csharp
var started = Now();
UO.Wait(350);
var found = UO.InJournal("hello", 0x00001234, 0x0044, started, Now(), true, false);
if (Truth(found > 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 5。時間のみによるフィルター - スクリプト関数

**引数と実行の流れ：**

- serial=-1 と color=-1 は両方のフィルターを無効にします。 2 つのマーカーが時間を制限します。
- newestOnly と caseSensitive の省略: false と false。一致しない場合は、0 が返されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var started = Now();
    UO.Wait(100);
    var found = UO.InJournal("notice", -1, -1, started, Now());
    if (Truth(found == 0))
    {
        UO.Print("No matching message");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
