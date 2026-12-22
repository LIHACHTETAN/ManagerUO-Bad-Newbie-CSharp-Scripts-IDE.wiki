# UO コマンド 11

<a name="entry-api-uo-getfoundedtextindex"></a>

[Українська](UO-Commands-12#entry-api-uo-getfoundedtextindex) · [Русский](RU-UO-Commands-12#entry-api-uo-getfoundedtextindex) · [English](EN-UO-Commands-09#entry-api-uo-getfoundedtextindex) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getfoundedtextindex) · [Français](FR-UO-Commands-10#entry-api-uo-getfoundedtextindex) · [Italiano](IT-UO-Commands-10#entry-api-uo-getfoundedtextindex) · [Español](ES-UO-Commands-10#entry-api-uo-getfoundedtextindex) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getfoundedtextindex) · [日本語](JA-UO-Commands-11#entry-api-uo-getfoundedtextindex) · [한국어](KO-UO-Commands-10#entry-api-uo-getfoundedtextindex)

<a name="entry-api-uo-getfoundedtextindex-uogetfoundedtextindex"></a>
## UO.GetFoundedTextIndex

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getfoundedtextindex-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetFoundedTextIndex();
```

選択したエントリがまだログに保存されている場合は、そのエントリの現在のインデックスを返します。

<a name="entry-api-uo-getfoundedtextindex-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-getfoundedtextindex-戻り値"></a>
### 戻り値

int は、0 (最新の行) からの現在のインデックスです。 -1 は、選択の余地がない、または選択したエントリがすでに削除/削除されていることを意味します。これは InJournal の結果ではありません。1 をインデックスから差し引く必要はありません。

<a name="entry-api-uo-getfoundedtextindex-動作"></a>
### 動作

- Search and Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのエントリのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- インデックスはレコードの ID に基づいて再計算されます。新しいメッセージを受信すると増加します。保存されている古いインデックスは定数 ID ではありません。テキストの場合は、GetFoundedText の方が安全です。

<a name="entry-api-uo-getfoundedtextindex-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getfoundedtextindex-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetFoundedTextIndex();
UO.Print("GetFoundedTextIndex: " + Convert.ToString(result));
```

<a name="entry-api-uo-getfoundedtextindex-1見つかったレコードのインデックス---直接スクリプト"></a>
#### 1。見つかったレコードのインデックス - 直接スクリプト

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

<a name="entry-api-uo-getfoundedtextindex-2チェックフォワードリード---スクリプト関数"></a>
#### 2。チェックフォワードリード - スクリプト関数

**引数と実行の流れ：**

- Journal(0) は最後のエントリを選択します。チェックでは空のログは除外されます。
- 有効なエントリには空のテキストが許可されます。

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-getfoundedtextindex-3待機後のインデックスの更新---スクリプト-クラス"></a>
#### 3。待機後のインデックスの更新 - スクリプト クラス

**引数と実行の流れ：**

- 100 ミリ秒待つと、新しいメッセージが到着します。同じエントリが再び見つかった後。
- 削除すると増加するか、-1になる可能性があります。 GetFoundedText には保存されたテキストがまだ含まれています。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getfoundedtextindex-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getfoundedtextindex-uogetfoundedtextindex--uogetfoundedtextindex"></a>
#### `UO.GetFoundedTextIndex()` — `UO.GetFoundedTextIndex()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetFoundedTextIndex`](JA-Runtime-Helpers-7#helper-79dc02fd3f22786f).

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetFoundedTextIndex() => selectedJournalEntry != null && bridge is IApiJournalReader reader

            ? reader.FindJournalEntryIndex(selectedJournalEntry.Identity) : foundedTextIndex;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getfoundedtextserial"></a>

[Українська](UO-Commands-12#entry-api-uo-getfoundedtextserial) · [Русский](RU-UO-Commands-12#entry-api-uo-getfoundedtextserial) · [English](EN-UO-Commands-09#entry-api-uo-getfoundedtextserial) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getfoundedtextserial) · [Français](FR-UO-Commands-10#entry-api-uo-getfoundedtextserial) · [Italiano](IT-UO-Commands-10#entry-api-uo-getfoundedtextserial) · [Español](ES-UO-Commands-10#entry-api-uo-getfoundedtextserial) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getfoundedtextserial) · [日本語](JA-UO-Commands-11#entry-api-uo-getfoundedtextserial) · [한국어](KO-UO-Commands-10#entry-api-uo-getfoundedtextserial)

<a name="entry-api-uo-getfoundedtextserial-uogetfoundedtextserial"></a>
## UO.GetFoundedTextSerial

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getfoundedtextserial-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.GetFoundedTextSerial();
```

選択した日記エントリの作成者 serial を返します。

<a name="entry-api-uo-getfoundedtextserial-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-getfoundedtextserial-戻り値"></a>
### 戻り値

0x00001234 形式 (8 16 進数) の作成者のstring - serial。選択の余地はありません - 0x00000000。これは主題の type やジャーナル索引ではありません。

<a name="entry-api-uo-getfoundedtextserial-動作"></a>
### 動作

- Search and Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのエントリのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- Getter は検索を実行せず、最新の行を選択します。 Null/空の値は有効なデータである可能性があります。検索結果を考慮してください。
- プライマリディレクトリ: https://forum.yoko.com.ua/viewtopic.php?p=27633。

<a name="entry-api-uo-getfoundedtextserial-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getfoundedtextserial-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetFoundedTextSerial();
UO.Print("GetFoundedTextSerial: " + Convert.ToString(result));
```

<a name="entry-api-uo-getfoundedtextserial-1検索後にフィールドを読み取る---直接スクリプト"></a>
#### 1。検索後にフィールドを読み取る - 直接スクリプト

**引数と実行の流れ：**

- Notice — 検索されたテキストの例。 Getter は、検索が成功した後にのみパラメーターなしで呼び出されます。
- 0x00001234 形式 (8 16 進数) の作成者のstring - serial。選択の余地はありません - 0x00000000。これは主題の type やジャーナル索引ではありません。

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.GetFoundedTextSerial();
    UO.Print("Speaker serial: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfoundedtextserial-2特定の行のフィールドを読み取る---スクリプト関数"></a>
#### 2。特定の行のフィールドを読み取る - スクリプト関数

**引数と実行の流れ：**

- Journal(0) は新しいエントリを選択します。インデックスと値はPrintまで読み込まれます。
- インデックス チェックを使用すると、レコードが存在しないことと、有効な null または空のフィールドを区別できます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.GetFoundedTextSerial();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfoundedtextserial-3次のルックアップの前にフィールドを保存---スクリプト-クラス"></a>
#### 3。次のルックアップの前にフィールドを保存 - スクリプト クラス

**引数と実行の流れ：**

- 最初の検索では成功が選択され、2 番目の検索では選択が置換またはリセットされます。保存されたファイルには、必須フィールドのコピーがすでに含まれています。
- 保存された var は、新たな検索、メッセージの消去または受信によって変更されません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.GetFoundedTextSerial();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getfoundedtextserial-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getfoundedtextserial-uogetfoundedtextserial--uogetfoundedtextserial"></a>
#### `UO.GetFoundedTextSerial()` — `UO.GetFoundedTextSerial()`

**引数:** 引数はありません。

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetFoundedTextSerial`](JA-Runtime-Helpers-7#helper-7bd938355a6f56f6).

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetFoundedTextSerial() => selectedJournalEntry != null

            ? $"0x{unchecked((uint)selectedJournalEntry.Serial):X8}" : "0x00000000";
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getfoundedtexttimer"></a>

[Українська](UO-Commands-12#entry-api-uo-getfoundedtexttimer) · [Русский](RU-UO-Commands-12#entry-api-uo-getfoundedtexttimer) · [English](EN-UO-Commands-09#entry-api-uo-getfoundedtexttimer) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getfoundedtexttimer) · [Français](FR-UO-Commands-10#entry-api-uo-getfoundedtexttimer) · [Italiano](IT-UO-Commands-10#entry-api-uo-getfoundedtexttimer) · [Español](ES-UO-Commands-10#entry-api-uo-getfoundedtexttimer) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getfoundedtexttimer) · [日本語](JA-UO-Commands-11#entry-api-uo-getfoundedtexttimer) · [한국어](KO-UO-Commands-10#entry-api-uo-getfoundedtexttimer)

<a name="entry-api-uo-getfoundedtexttimer-uogetfoundedtexttimer"></a>
## UO.GetFoundedTextTimer

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getfoundedtexttimer-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetFoundedTextTimer();
```

選択したログ エントリのミリ秒のタイムスタンプを返します。

<a name="entry-api-uo-getfoundedtexttimer-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-getfoundedtexttimer-戻り値"></a>
### 戻り値

int — ランタイムの開始からの瞬間をミリ秒単位で記録します。Now() と互換性があります。開始前のエントリーは0を与えます。仕方なく0も。カレンダーのマークが間違っていると、-1 が表示されます。過去形や 10 分の 1 秒 UO.Timer() ではありません。

<a name="entry-api-uo-getfoundedtexttimer-動作"></a>
### 動作

- Search and Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのエントリのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- Getter は検索を実行せず、最新の行を選択します。 Null/空の値は有効なデータである可能性があります。検索結果を考慮してください。
- プライマリディレクトリ: https://forum.yoko.com.ua/viewtopic.php?p=27633。

<a name="entry-api-uo-getfoundedtexttimer-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getfoundedtexttimer-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetFoundedTextTimer();
UO.Print("GetFoundedTextTimer: " + Convert.ToString(result));
```

<a name="entry-api-uo-getfoundedtexttimer-1検索後にフィールドを読み取る---直接スクリプト"></a>
#### 1。検索後にフィールドを読み取る - 直接スクリプト

**引数と実行の流れ：**

- Notice — 検索されたテキストの例。 Getter は、検索が成功した後にのみパラメーターなしで呼び出されます。
- int — ランタイムの開始からの瞬間をミリ秒単位で記録します。Now() と互換性があります。開始前のエントリーは0を与えます。仕方なく0も。カレンダーのマークが間違っていると、-1 が表示されます。過去形や 10 分の 1 秒 UO.Timer() ではありません。

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.GetFoundedTextTimer();
    UO.Print("Timestamp ms: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfoundedtexttimer-2特定の行のフィールドを読み取る---スクリプト関数"></a>
#### 2。特定の行のフィールドを読み取る - スクリプト関数

**引数と実行の流れ：**

- Journal(0) は新しいエントリを選択します。インデックスと値はPrintまで読み込まれます。
- インデックス チェックを使用すると、レコードが存在しないことと、有効な null または空のフィールドを区別できます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.GetFoundedTextTimer();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfoundedtexttimer-3次のルックアップの前にフィールドを保存---スクリプト-クラス"></a>
#### 3。次のルックアップの前にフィールドを保存 - スクリプト クラス

**引数と実行の流れ：**

- 最初の検索では成功が選択され、2 番目の検索では選択が置換またはリセットされます。保存されたファイルには、必須フィールドのコピーがすでに含まれています。
- 保存された var は、新たな検索、メッセージの消去または受信によって変更されません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.GetFoundedTextTimer();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getfoundedtexttimer-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getfoundedtexttimer-uogetfoundedtexttimer--uogetfoundedtexttimer"></a>
#### `UO.GetFoundedTextTimer()` — `UO.GetFoundedTextTimer()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetFoundedTextTimer`](JA-Runtime-Helpers-1#helper-1ec5610288d63166).
- [`InjectionScript.Runtime.InjectionApiUO.JournalEntryTime`](JA-Runtime-Helpers-D#helper-dc5c2005cb4a8ac5): `JournalEntryTime(selectedJournalEntry.Timestamp)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetFoundedTextTimer() => selectedJournalEntry != null ? JournalEntryTime(selectedJournalEntry.Timestamp) : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getfrozen"></a>

[Українська](UO-Commands-12#entry-api-uo-getfrozen) · [Русский](RU-UO-Commands-12#entry-api-uo-getfrozen) · [English](EN-UO-Commands-09#entry-api-uo-getfrozen) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getfrozen) · [Français](FR-UO-Commands-10#entry-api-uo-getfrozen) · [Italiano](IT-UO-Commands-10#entry-api-uo-getfrozen) · [Español](ES-UO-Commands-10#entry-api-uo-getfrozen) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getfrozen) · [日本語](JA-UO-Commands-11#entry-api-uo-getfrozen) · [한국어](KO-UO-Commands-10#entry-api-uo-getfrozen)

<a name="entry-api-uo-getfrozen-uogetfrozen"></a>
## UO.GetFrozen

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getfrozen-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetFrozen();
int UO.GetFrozen(object? value);
```

クライアントが認識しているキャラクターの麻痺フラグを確認します。

<a name="entry-api-uo-getfrozen-引数"></a>
### 引数

- `value` - オプションの serial/ID mobile: 数値、16 進文字列、self、lasttarget、またはその他の標準オブジェクト名または AddObject 名。これはgraphic/typeではありません。引数なしでは、self が使用されます。不明な名前は 0 で解決されています。ターゲットが開かない。

<a name="entry-api-uo-getfrozen-戻り値"></a>
### 戻り値

数値フラグ int: 1 (条件が満たされた) - ロードされた mobile にはフラグ IsParalyzed があります。 0 (条件が満たされていない) - フラグなし、mobile 不明、削除済み、またはオブジェクトがアイテムです。これは麻痺の時間ではなく、0 の結果として動ける能力を保証するものではありません。

<a name="entry-api-uo-getfrozen-動作"></a>
### 動作

- Paralyzed を使用して麻痺フラグを確認します。バリアント Is/Get、GetParalisa、Frozen、および GetLocked は同じフラグを読み取ります。
- このコマンドはローカル データのみを読み取ります。麻痺を適用または解除したり、麻痺が終了するのを待ったり、サーバーに更新リクエストを送信したりすることはありません。
- このコマンドの結果はタイプ int です: if (value != 0) または if (value == 0) を使用します。 true/false および C# の if (値) との直接比較は許可されません。値は数量や ID ではなく、フラグの意味を保持します。

<a name="entry-api-uo-getfrozen-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getfrozen-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetFrozen();
UO.Print("GetFrozen: " + Convert.ToString(result));
```

<a name="entry-api-uo-getfrozen-1-true---直接スクリプトで自分自身をテストしてください"></a>
#### 1。 true - 直接スクリプトで自分自身をテストしてください

**引数と実行の流れ：**

- 空の括弧は self を選択します。状態にはフラグの 1 つのスナップショットが保存されます。 true — 数値定数 1。
- false という結果は、壁、スタミナ不足、またはその他の停止理由を排除するものではありません。

```csharp
var state = UO.GetFrozen();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfrozen-2選択されたチェックmobile---スクリプト関数"></a>
#### 2。選択されたチェックmobile - スクリプト関数

**引数と実行の流れ：**

- target には、最後のターゲットの 16 進文字列 serial が格納されます。 IsNpc は、プレーヤーを含むロードされた mobile であることを確認します。
- 引数を指定したコマンドはターゲットを読み取ります。彼女は新しいキャラクターを選択したり、lasttarget を変更したりしません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetFrozen(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfrozen-3麻痺が解除されるまでの待ち時間を制限---シナリオクラス"></a>
#### 3。麻痺が解除されるまでの待ち時間を制限 - シナリオクラス

**引数と実行の流れ：**

- 10 の一時停止時間は 100 ミリ秒以内です。引数のない各呼び出しは、self を再度読み取ります。
- ループの後、self の存在が個別にチェックされます。これはコマンドの実行に加えて約 1 秒間の観察であり、麻痺の解除を保証するものではありません。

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
        var attempts = 0;
        while (Truth(Truth(UO.GetFrozen()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.GetFrozen()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getfrozen-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getfrozen-uogetfrozen--uogetfrozen"></a>
#### `UO.GetFrozen()` — `UO.GetFrozen()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFrozen]`](JA-Runtime-Helpers-9#helper-99e1fb1ecc35c432).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](JA-Runtime-Helpers-D#helper-d35b2334249500dc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](JA-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API の作成:** これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](JA-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-getfrozen-uogetfrozenvalue--uogetfrozenany"></a>
#### `UO.GetFrozen(value)` — `UO.GetFrozen(Any)`

**引数:** `value` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFrozen]`](JA-Runtime-Helpers-9#helper-99e1fb1ecc35c432).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](JA-Runtime-Helpers-6#helper-6b3c18c5dc157f6b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](JA-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**API の作成:** これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](JA-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getgold"></a>

[Українська](UO-Commands-12#entry-api-uo-getgold) · [Русский](RU-UO-Commands-12#entry-api-uo-getgold) · [English](EN-UO-Commands-09#entry-api-uo-getgold) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgold) · [Français](FR-UO-Commands-10#entry-api-uo-getgold) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgold) · [Español](ES-UO-Commands-10#entry-api-uo-getgold) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgold) · [日本語](JA-UO-Commands-11#entry-api-uo-getgold) · [한국어](KO-UO-Commands-10#entry-api-uo-getgold)

<a name="entry-api-uo-getgold-uogetgold"></a>
## UO.GetGold

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getgold-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetGold();
```

現在のキャラクターのステータスからゴールドの量を読み取ります。

<a name="entry-api-uo-getgold-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-getgold-戻り値"></a>
### 戻り値

int/double は、負でない合計 0..4294967295 です。 double (Double) を超える 2147483647 int が返され、32 ビットの符号なし整数を正確に表します。 0 は、現在削除されていないプレーヤーまたは受け取った金額が存在しないことも意味します。 bool、ID、スタック数、バックパック/バンクバイパスではありません。

<a name="entry-api-uo-getgold-動作"></a>
### 動作

- パラメータはありません。 Player.Gold キャッシュを CharacterStatus (0x11) ​​から読み取ります。サーバーはカウンターにどのゴールドが含まれるかを決定します。チームは荷物を調べたり、銀行残高を尋ねたりしません。プレイヤーなし/破壊 - 0;存在するゴーストはステータス量を維持できます。
- ReadGoldValue は、bridge.Gold を 1 回読み取ります。古い C# ブリッジは Int32 署名を保持し、UInt32 ビットを送信します。チェックされていない変換は、符号なしの合計を復元します。少量の場合は int に、多量の場合は double に変わります。最上位ビットによって残高がマイナスにならなくなりました。変換はローカルで行われ、パッケージはありません。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。

<a name="entry-api-uo-getgold-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getgold-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetGold();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getgold-1受け取った金額を引き出す---直接スクリプト"></a>
#### 1。受け取った金額を引き出す - 直接スクリプト

**引数と実行の流れ：**

- amount には 1 つの結果が格納されます。 Convert.ToString は雑誌用にフォーマットします。金は求めたり、持ち運んだり、消費したりするものではありません。

```csharp
var amount = UO.GetGold();
UO.Print("Status gold: " + Convert.ToString(amount));
```

<a name="entry-api-uo-getgold-2フル機能canafford高額価格---スクリプト機能"></a>
#### 2。フル機能CanAfford、高額価格 - スクリプト機能

**引数と実行の流れ：**

- Price=3000000000.0 は価格の一例であり、上限ではありません。 CanAfford(価格) はマイナスの価格またはプレイヤーを拒否し、金額を 1 回読み取り、金額 >= 価格の場合は bool: true または false を返します。金額自体はboolではありません。この関数は以下で完全に定義されています。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var price = 3000000000.0;
    if (Truth(Truth(CanAfford(price)) == true))
    {
        UO.Print("Local balance is sufficient");
    }
    else
    {
        UO.Print("Local check failed");
    }

    return null;
}

dynamic CanAfford(dynamic price)
{
    if (Truth(price < 0) || Truth(UO.Self() == 0))
    {
        return false;
    }

    var amount = UO.GetGold();
    return amount >= price;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgold-3バランスの変化を観察する---スクリプトクラス"></a>
#### 3。バランスの変化を観察する - スクリプトクラス

**引数と実行の流れ：**

- 前/後は UO.Wait(500) ミリ秒を区切ります。残高が減少すると、Difference=after-before がマイナスになることがあります。これは、固定の符号なしカウンター オーバーフローではありません。暫定的なアップデートやキャラクターの変更が見逃される可能性があります。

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
        var before = UO.GetGold();
        await Delay(500);
        var after = UO.GetGold();
        var difference = after - before;
        UO.Print("Balance change: " + Convert.ToString(difference));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgold-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getgold-uogetgold--uogetgold"></a>
#### `UO.GetGold()` — `UO.GetGold()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ReadGoldValue`](JA-Runtime-Helpers-A#helper-a0aed13176f44d44).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Gold`](JA-Runtime-Helpers-B#helper-bf63232c3c816c67): `bridge.Gold`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private InjectionValue ReadGoldValue()

        {

            // The existing bridge carries all 32 unsigned status-counter bits in

            // an Int32. Keep small results Integer; Double exactly represents

            // every UInt32 and avoids returning a negative large gold amount.

            uint amount = unchecked((uint)bridge.Gold);

            return amount <= int.MaxValue ? new InjectionValue((int)amount)

                : new InjectionValue((double)amount);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getgraphic"></a>

[Українська](UO-Commands-12#entry-api-uo-getgraphic) · [Русский](RU-UO-Commands-12#entry-api-uo-getgraphic) · [English](EN-UO-Commands-09#entry-api-uo-getgraphic) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgraphic) · [Français](FR-UO-Commands-10#entry-api-uo-getgraphic) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgraphic) · [Español](ES-UO-Commands-10#entry-api-uo-getgraphic) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgraphic) · [日本語](JA-UO-Commands-11#entry-api-uo-getgraphic) · [한국어](KO-UO-Commands-10#entry-api-uo-getgraphic)

<a name="entry-api-uo-getgraphic-uogetgraphic"></a>
## UO.GetGraphic

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getgraphic-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.GetGraphic();
string UO.GetGraphic(object? id);
```

項目の graphic または文字の body を読み取り、16 進数のテキストで返します。

<a name="entry-api-uo-getgraphic-引数"></a>
### 引数

- `id` — 特定のオブジェクトのシリアルまたは解決可能なエイリアス (例: "self"、"backpack"、"lasttarget"、または AddObject によって保存された名前)。グラフィック/type はここには転送されません。引数のない形式では self を使用します。

<a name="entry-api-uo-getgraphic-戻り値"></a>
### 戻り値

「0x0EED」形式のstring - グラフィカルなtype/body オブジェクト。これは固有の ID/serial ではありません。不明なオブジェクトの場合、ブリッジは「0x0000」という形式の graphic 0 を返します。コマンドは true/false を返しません。

<a name="entry-api-uo-getgraphic-動作"></a>
### 動作

- このコマンドはクライアントのローカル データを読み取ります。ターゲットは送信されず、サーバー上のオブジェクトも変更されません。
- 数値 0 は有効なデータ値である可能性があります。オブジェクトの存在をプロパティの値だけでなく、Exists(serial) によってチェックします。

<a name="entry-api-uo-getgraphic-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getgraphic-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetGraphic();
UO.Print("GetGraphic: " + Convert.ToString(result));
```

<a name="entry-api-uo-getgraphic-1見つかったアイテムのtypeを確認する---直接スクリプト"></a>
#### 1。見つかったアイテムのtypeを確認する - 直接スクリプト

**引数と実行の流れ：**

- FindType は type ゴールドを受け取り、serial を返します。
- GetGraphic(serial) ​​はテキスト「0x0EED」を返します。変数 item と graphic は異なる意味を持ちます。

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    var graphic = UO.GetGraphic(item);
    UO.Print("Graphic: " + graphic);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgraphic-2キャラクターのbodyを読む---スクリプト機能"></a>
#### 2。キャラクターのbodyを読む - スクリプト機能

**引数と実行の流れ：**

- 引数のない形式では self を使用します。
- body はキャラクターの外観のコードであり、serial ではありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var body = UO.GetGraphic();
    UO.Print("Body graphic: " + body);
    return null;
}
```

<a name="entry-api-uo-getgraphic-3読み取り-graphic-を新しい検索---スクリプト-クラスに渡します"></a>
#### 3。読み取り graphic を新しい検索 - スクリプト クラスに渡します

**引数と実行の流れ：**

- lastobject—サンプル; graphic は、FindType が type として受け入れる 16 進文字列です。
- -1 は任意の色を許可し、backpack は検索領域を指定します。 sameType は再び serial です。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var graphic = UO.GetGraphic("lastobject");
        var sameType = UO.FindType(graphic, -1, "backpack");
        if (Truth(sameType != ""))
        {
            UO.Print("Matching serial: " + sameType);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgraphic-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getgraphic-uogetgraphic--uogetgraphic"></a>
#### `UO.GetGraphic()` — `UO.GetGraphic()`

**引数:** 引数はありません。

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGraphics`](JA-Runtime-Helpers-F#helper-f963441b411eda08).
- [`InjectionScript.Runtime.InjectionApiUO.GetGraphics`](JA-Runtime-Helpers-3#helper-3a7f7a6a10f3a52f): `GetGraphics(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetGraphics() => GetGraphics(bridge.Self);
```

<a name="entry-api-uo-getgraphic-uogetgraphicid--uogetgraphicinteger"></a>
#### `UO.GetGraphic(id)` — `UO.GetGraphic(Integer)`

**引数:** `id` (Integer/String)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGraphics`](JA-Runtime-Helpers-3#helper-3a7f7a6a10f3a52f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](JA-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetGraphics(int id) => $"0x{bridge.GetGraphics(id):X4}";
```

<a name="entry-api-uo-getgraphic-uogetgraphicid--uogetgraphicstring"></a>
#### `UO.GetGraphic(id)` — `UO.GetGraphic(String)`

**引数:** `id` (Integer/String)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGraphics`](JA-Runtime-Helpers-7#helper-721b1565cbfbcc77).
- [`InjectionScript.Runtime.InjectionApiUO.GetGraphics`](JA-Runtime-Helpers-3#helper-3a7f7a6a10f3a52f): `GetGraphics(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetGraphics(string id) => GetGraphics(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getgumpbuttonsdescription"></a>

[Українська](UO-Commands-12#entry-api-uo-getgumpbuttonsdescription) · [Русский](RU-UO-Commands-12#entry-api-uo-getgumpbuttonsdescription) · [English](EN-UO-Commands-09#entry-api-uo-getgumpbuttonsdescription) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgumpbuttonsdescription) · [Français](FR-UO-Commands-10#entry-api-uo-getgumpbuttonsdescription) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgumpbuttonsdescription) · [Español](ES-UO-Commands-10#entry-api-uo-getgumpbuttonsdescription) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgumpbuttonsdescription) · [日本語](JA-UO-Commands-11#entry-api-uo-getgumpbuttonsdescription) · [한국어](KO-UO-Commands-10#entry-api-uo-getgumpbuttonsdescription)

<a name="entry-api-uo-getgumpbuttonsdescription-uogetgumpbuttonsdescription"></a>
## UO.GetGumpButtonsDescription

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getgumpbuttonsdescription-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetGumpButtonsDescription(object? gumpIndex);
```

通常のサーバーのガンプ ボタンの説明を返します。

<a name="entry-api-uo-getgumpbuttonsdescription-引数"></a>
### 引数

- `gumpIndex` — 必須 int — 0 から GetGumpsCount()-1 までのアクティブサーバーガンプのインデックス。これは GumpID/serial ではありません。リスト外の負の数値とインデックスは無効です。ウィンドウを開いたり、閉じたり、並べ替えたりすると、インデックスが変更される可能性があります。行動する前にGetGumpID/GetGumpSerialを確認してください。

<a name="entry-api-uo-getgumpbuttonsdescription-戻り値"></a>
### 戻り値

Array<string> - 通常のボタンの説明。 [] - インデックスが無効であるか、一致する要素がありません。行インデックスは 0 で始まります。 ID コントロールではありません。

<a name="entry-api-uo-getgumpbuttonsdescription-動作"></a>
### 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。異なる呼び出しでは、リストの異なる状態が表示される場合があります。
- 各行には、ButtonID、アクション、toPage、およびグラフィックが含まれます。ラジオ ボタンは通常の回答ボタンではありません。
- SilentMode=0 の場合、空ではない結果もテキスト ウィンドウに追加され、テキスト ウィンドウが開きます。 SetSilentMode(1) は配列を返すだけです。

<a name="entry-api-uo-getgumpbuttonsdescription-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getgumpbuttonsdescription-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetGumpButtonsDescription(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getgumpbuttonsdescription-1最初の行を読み取る---直接スクリプト"></a>
#### 1。最初の行を読み取る - 直接スクリプト

**引数と実行の流れ：**

- 0 — ウィンドウインデックス。 ArrayLength は、回線を呼び出す前に回線の存在を確認します [0]。

```csharp
var lines = UO.GetGumpButtonsDescription(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumpbuttonsdescription-2自動ウィンドウを使用せずにすべての行を走査---スクリプト関数"></a>
#### 2。自動ウィンドウを使用せずにすべての行を走査 - スクリプト関数

**引数と実行の流れ：**

- SetSilentMode(1) ​​は追加のテキストウィンドウを無効にします。この例の明示的な Print は引き続き文字列を出力します。
- i は配列のインデックスです。対応する説明から目的のボタン/スイッチの ID を選択します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpButtonsDescription(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumpbuttonsdescription-3最後に開いたサーバー-ウィンドウ-データの読み取り---スクリプト-クラス"></a>
#### 3。最後に開いたサーバー ウィンドウ データの読み取り - スクリプト クラス

**引数と実行の流れ：**

- カウントは最後のウィンドウのインデックスに変換されます。データはロードされたサーバーガンプから読み取られます。ローカル ウィンドウはここには含まれません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpButtonsDescription(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgumpbuttonsdescription-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getgumpbuttonsdescription-uogetgumpbuttonsdescriptiongumpindex--uogetgumpbuttonsdescriptionany"></a>
#### `UO.GetGumpButtonsDescription(gumpIndex)` — `UO.GetGumpButtonsDescription(Any)`

**引数:** `gumpIndex` (Any)

**結果:** `dynamic` / `Array`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-E#helper-efc928b1f1a7bcd8).
- [`InjectionScript.Runtime.InjectionApiUO.GumpLinesResult`](JA-Runtime-Helpers-0#helper-0ffacfc2b4f045e4): `GumpLinesResult(bridge.GetGumpButtonsDescription(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpButtonsDescription`](JA-Runtime-Helpers-3#helper-352001114b04db6b): `bridge.GetGumpButtonsDescription(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getgumpbuttonsdescription": return GumpLinesResult(bridge.GetGumpButtonsDescription(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getgumpcount"></a>

[Українська](UO-Commands-12#entry-api-uo-getgumpcount) · [Русский](RU-UO-Commands-12#entry-api-uo-getgumpcount) · [English](EN-UO-Commands-09#entry-api-uo-getgumpcount) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgumpcount) · [Français](FR-UO-Commands-10#entry-api-uo-getgumpcount) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgumpcount) · [Español](ES-UO-Commands-10#entry-api-uo-getgumpcount) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgumpcount) · [日本語](JA-UO-Commands-11#entry-api-uo-getgumpcount) · [한국어](KO-UO-Commands-10#entry-api-uo-getgumpcount)

<a name="entry-api-uo-getgumpcount-uogetgumpcount"></a>
## UO.GetGumpCount

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getgumpcount-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetGumpCount();
```

短縮版 GetGumpsCount: アクティブなサーバーガンプの数。

<a name="entry-api-uo-getgumpcount-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-getgumpcount-戻り値"></a>
### 戻り値

int >= 0 — 最後のウィンドウのインデックスではなく、ウィンドウの数。 0 — リストは空です。

<a name="entry-api-uo-getgumpcount-動作"></a>
### 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。異なる呼び出しでは、リストの異なる状態が表示される場合があります。

<a name="entry-api-uo-getgumpcount-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getgumpcount-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetGumpCount();
UO.Print("GetGumpCount: " + Convert.ToString(result));
```

<a name="entry-api-uo-getgumpcount-1サーバーウィンドウのチェック---直接スクリプト"></a>
#### 1。サーバーウィンドウのチェック - 直接スクリプト

**引数と実行の流れ：**

- これはサーバーのガンプの数であり、ウィンドウ インデックスではありません。現地のバックパックと地図はここには含まれません。

```csharp
int count = UO.GetGumpCount();
UO.Print($"Active server gumps: {count}");
```

<a name="entry-api-uo-getgumpcount-2開いているウィンドウ-id-の読み取り---スクリプト関数"></a>
#### 2。開いているウィンドウ ID の読み取り - スクリプト関数

**引数と実行の流れ：**

- インデックスはゼロから始まります。リストは呼び出しごとに変更される可能性があるため、読み取る前に現在の数量がチェックされます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    int count = UO.GetGumpCount();
    for (int index = 0; index < count; index++)
    {
        if (index >= UO.GetGumpCount())
            break;
        UO.Print($"Gump {index}: ID={UO.GetGumpID(index)}, serial={UO.GetGumpSerial(index)}");
    }

    return null;
}
```

<a name="entry-api-uo-getgumpcount-3時間指定ウィンドウを待つ---スクリプトクラス"></a>
#### 3。時間指定ウィンドウを待つ - スクリプトクラス

**引数と実行の流れ：**

- 待機はタイムアウトによって制限されます。窓が存在するだけでは、これが必要なガンプであることは証明されません。選択するには、ID にチェックを入れます。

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
        bool appeared = await WaitForGump(3000);
        UO.Print(appeared ? "A server gump appeared" : "No server gump within the timeout");
        return null;
    }

    async Task<bool> WaitForGump(int timeoutMs)
    {
        var timer = System.Diagnostics.Stopwatch.StartNew();
        while (timer.ElapsedMilliseconds < timeoutMs)
        {
            if (UO.GetGumpCount() > 0)
                return true;
            await WaitAsync(50);
        }

        return false;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgumpcount-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getgumpcount-uogetgumpcount--uogetgumpcount"></a>
#### `UO.GetGumpCount()` — `UO.GetGumpCount()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGumpCount`](JA-Runtime-Helpers-A#helper-a606847703f4d62d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount`](JA-Runtime-Helpers-6#helper-64621b9650b3e924): `bridge.GetGumpCount()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetGumpCount() => bridge.GetGumpCount();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getgumpfulllines"></a>

[Українська](UO-Commands-12#entry-api-uo-getgumpfulllines) · [Русский](RU-UO-Commands-12#entry-api-uo-getgumpfulllines) · [English](EN-UO-Commands-09#entry-api-uo-getgumpfulllines) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgumpfulllines) · [Français](FR-UO-Commands-10#entry-api-uo-getgumpfulllines) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgumpfulllines) · [Español](ES-UO-Commands-10#entry-api-uo-getgumpfulllines) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgumpfulllines) · [日本語](JA-UO-Commands-11#entry-api-uo-getgumpfulllines) · [한국어](KO-UO-Commands-10#entry-api-uo-getgumpfulllines)

<a name="entry-api-uo-getgumpfulllines-uogetgumpfulllines"></a>
## UO.GetGumpFullLines

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getgumpfulllines-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetGumpFullLines(object? gumpIndex);
```

ネストされたサーバーガンプを含む、すべての生きている要素の説明を返します。

<a name="entry-api-uo-getgumpfulllines-引数"></a>
### 引数

- `gumpIndex` — 必須 int — 0 から GetGumpsCount()-1 までのアクティブサーバーガンプのインデックス。これは GumpID/serial ではありません。リスト外の負の数値とインデックスは無効です。ウィンドウを開いたり、閉じたり、並べ替えたりすると、インデックスが変更される可能性があります。行動する前にGetGumpID/GetGumpSerialを確認してください。

<a name="entry-api-uo-getgumpfulllines-戻り値"></a>
### 戻り値

Array<string> - ネストされた要素を含むすべての生きている要素の説明。 [] - インデックスが無効であるか、一致する要素がありません。行インデックスは 0 で始まります。 ID コントロールではありません。

<a name="entry-api-uo-getgumpfulllines-動作"></a>
### 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。異なる呼び出しでは、リストの異なる状態が表示される場合があります。
- 現在のコントロール ツリーの説明: タイプ、ページ、ID、X/Y、サイズ、サポートされているフィールド。これは生のサーバー マークアップ パッケージではありません。
- SilentMode=0 の場合、空ではない結果もテキスト ウィンドウに追加され、テキスト ウィンドウが開きます。 SetSilentMode(1) は配列を返すだけです。

<a name="entry-api-uo-getgumpfulllines-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getgumpfulllines-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetGumpFullLines(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getgumpfulllines-1最初の行を読み取る---直接スクリプト"></a>
#### 1。最初の行を読み取る - 直接スクリプト

**引数と実行の流れ：**

- 0 — ウィンドウインデックス。 ArrayLength は、回線を呼び出す前に回線の存在を確認します [0]。

```csharp
var lines = UO.GetGumpFullLines(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumpfulllines-2自動ウィンドウを使用せずにすべての行を走査---スクリプト関数"></a>
#### 2。自動ウィンドウを使用せずにすべての行を走査 - スクリプト関数

**引数と実行の流れ：**

- SetSilentMode(1) ​​は追加のテキストウィンドウを無効にします。この例の明示的な Print は引き続き文字列を出力します。
- i は配列のインデックスです。対応する説明から目的のボタン/スイッチの ID を選択します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpFullLines(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumpfulllines-3最後に開いたサーバー-ウィンドウ-データの読み取り---スクリプト-クラス"></a>
#### 3。最後に開いたサーバー ウィンドウ データの読み取り - スクリプト クラス

**引数と実行の流れ：**

- カウントは最後のウィンドウのインデックスに変換されます。データはロードされたサーバーガンプから読み取られます。ローカル ウィンドウはここには含まれません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpFullLines(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgumpfulllines-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getgumpfulllines-uogetgumpfulllinesgumpindex--uogetgumpfulllinesany"></a>
#### `UO.GetGumpFullLines(gumpIndex)` — `UO.GetGumpFullLines(Any)`

**引数:** `gumpIndex` (Any)

**結果:** `dynamic` / `Array`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-9#helper-98563d7c34c76b81).
- [`InjectionScript.Runtime.InjectionApiUO.GumpLinesResult`](JA-Runtime-Helpers-0#helper-0ffacfc2b4f045e4): `GumpLinesResult(bridge.GetGumpFullLines(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpFullLines`](JA-Runtime-Helpers-B#helper-b325a22fb70e6175): `bridge.GetGumpFullLines(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getgumpfulllines": return GumpLinesResult(bridge.GetGumpFullLines(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getgumpid"></a>

[Українська](UO-Commands-12#entry-api-uo-getgumpid) · [Русский](RU-UO-Commands-12#entry-api-uo-getgumpid) · [English](EN-UO-Commands-09#entry-api-uo-getgumpid) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgumpid) · [Français](FR-UO-Commands-10#entry-api-uo-getgumpid) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgumpid) · [Español](ES-UO-Commands-10#entry-api-uo-getgumpid) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgumpid) · [日本語](JA-UO-Commands-11#entry-api-uo-getgumpid) · [한국어](KO-UO-Commands-10#entry-api-uo-getgumpid)

<a name="entry-api-uo-getgumpid-uogetgumpid"></a>
## UO.GetGumpID

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getgumpid-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetGumpID(object? gumpIndex);
```

サーバーの Gump インデックスから GumpID ウィンドウ タイプ ID を読み取ります。

<a name="entry-api-uo-getgumpid-引数"></a>
### 引数

- `gumpIndex` — 必須 int — 0 から GetGumpsCount()-1 までのアクティブサーバーガンプのインデックス。これは GumpID/serial ではありません。リスト外の負の数値とインデックスは無効です。ウィンドウを開いたり、閉じたり、並べ替えたりすると、インデックスが変更される可能性があります。行動する前にGetGumpID/GetGumpSerialを確認してください。

<a name="entry-api-uo-getgumpid-戻り値"></a>
### 戻り値

int — 32 ビットのウィンドウ タイプ識別子 GumpID。 0 は無効なインデックスです (ウィンドウ自体に serial=0 が存在する可能性もあります)。最上位ビットが設定されている場合、int は負になります。表示には Hex(value) を使用します。これは被験者の type やインデックスではありません。

<a name="entry-api-uo-getgumpid-動作"></a>
### 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。異なる呼び出しでは、リストの異なる状態が表示される場合があります。
- 一致する serial/GumpID ペアの場合、1 つの GetGumpInfo、つまり info[0] フィールドと info[1] フィールドを使用します。

<a name="entry-api-uo-getgumpid-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getgumpid-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetGumpID(0);
UO.Print("GetGumpID: " + Convert.ToString(result));
```

<a name="entry-api-uo-getgumpid-1-id-を-16-進数で表示---直接スクリプト"></a>
#### 1。 ID を 16 進数で表示 - 直接スクリプト

**引数と実行の流れ：**

- 0 はサーバーリストの最初のインデックスです。 Hex には、負の int のビット表現が格納されます。

```csharp
var value = UO.GetGumpID(0);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-getgumpid-2チェックリスト境界---スクリプト関数"></a>
#### 2。チェックリスト境界 - スクリプト関数

**引数と実行の流れ：**

- 不変リストの場合、カウントは最後のインデックスの後にあるため、missing=0 となります。最後の有効なインデックスは count-1 です。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var count = UO.GetGumpsCount();
    var missing = UO.GetGumpID(count);
    UO.Print(Hex(missing));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-getgumpid-3既知の-id---スクリプト-クラスによる開いているウィンドウの検索"></a>
#### 3。既知の ID - スクリプト クラスによる開いているウィンドウの検索

**引数と実行の流れ：**

- 0x999 は ID の例です。これを目的のウィンドウの実際の ID に置き換えます。インデックス、ID、serial の所有者は異なる値です。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        int wantedId = 0x00000999;
        int count = UO.GetGumpsCount();
        for (int index = 0; index < count; index++)
        {
            if (index >= UO.GetGumpsCount())
                break;
            if (UO.GetGumpID(index) == wantedId)
            {
                UO.Print($"Gump index {index}, serial {UO.GetGumpSerial(index)}");
                return index;
            }
        }

        return -1;
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgumpid-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getgumpid-uogetgumpidgumpindex--uogetgumpidany"></a>
#### `UO.GetGumpID(gumpIndex)` — `UO.GetGumpID(Any)`

**引数:** `gumpIndex` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-9#helper-928dbd5956640094).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpId`](JA-Runtime-Helpers-F#helper-f0d69cebbaf39a63): `bridge.GetGumpId(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getgumpid": return new InjectionValue(bridge.GetGumpId(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getgumpserial"></a>

[Українська](UO-Commands-12#entry-api-uo-getgumpserial) · [Русский](RU-UO-Commands-12#entry-api-uo-getgumpserial) · [English](EN-UO-Commands-09#entry-api-uo-getgumpserial) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgumpserial) · [Français](FR-UO-Commands-10#entry-api-uo-getgumpserial) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgumpserial) · [Español](ES-UO-Commands-10#entry-api-uo-getgumpserial) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgumpserial) · [日本語](JA-UO-Commands-11#entry-api-uo-getgumpserial) · [한국어](KO-UO-Commands-10#entry-api-uo-getgumpserial)

<a name="entry-api-uo-getgumpserial-uogetgumpserial"></a>
## UO.GetGumpSerial

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getgumpserial-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetGumpSerial(object? gumpIndex);
```

サーバーガンプインデックスによってserial​​インスタンス/ウィンドウ所有者を読み取ります。

<a name="entry-api-uo-getgumpserial-引数"></a>
### 引数

- `gumpIndex` — 必須 int — 0 から GetGumpsCount()-1 までのアクティブサーバーガンプのインデックス。これは GumpID/serial ではありません。リスト外の負の数値とインデックスは無効です。ウィンドウを開いたり、閉じたり、並べ替えたりすると、インデックスが変更される可能性があります。行動する前にGetGumpID/GetGumpSerialを確認してください。

<a name="entry-api-uo-getgumpserial-戻り値"></a>
### 戻り値

int は、ウィンドウ インスタンス/所有者の 32 ビット serial です。 0 は無効なインデックスです (ウィンドウ自体に serial=0 が存在する可能性もあります)。最上位ビットが設定されている場合、int は負になります。表示には Hex(値) を使用します。これは主題の type ではなく、インデックスでもありません。

<a name="entry-api-uo-getgumpserial-動作"></a>
### 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。異なる呼び出しでは、リストの異なる状態が表示される場合があります。
- 一致する serial/GumpID ペアの場合、1 つの GetGumpInfo、つまり info[0] フィールドと info[1] フィールドを使用します。

<a name="entry-api-uo-getgumpserial-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getgumpserial-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetGumpSerial(0);
UO.Print("GetGumpSerial: " + Convert.ToString(result));
```

<a name="entry-api-uo-getgumpserial-1-id-を-16-進数で表示---直接スクリプト"></a>
#### 1。 ID を 16 進数で表示 - 直接スクリプト

**引数と実行の流れ：**

- 0 はサーバーリストの最初のインデックスです。 Hex には、負の int のビット表現が格納されます。

```csharp
var value = UO.GetGumpSerial(0);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-getgumpserial-2チェックリスト境界---スクリプト関数"></a>
#### 2。チェックリスト境界 - スクリプト関数

**引数と実行の流れ：**

- 不変リストの場合、カウントは最後のインデックスの後にあるため、missing=0 となります。最後の有効なインデックスは count-1 です。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var count = UO.GetGumpsCount();
    var missing = UO.GetGumpSerial(count);
    UO.Print(Hex(missing));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-getgumpserial-3ロードされたすべてのサーバー-ウィンドウの所有者を表示---スクリプト-クラス"></a>
#### 3。ロードされたすべてのサーバー ウィンドウの所有者を表示 - スクリプト クラス

**引数と実行の流れ：**

- シリアルは、サーバー ウィンドウ、またはコマンド コントラクトに基づくその所有者によって所有されます。ガンプ指数の代わりに使用することはできません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        int count = UO.GetGumpsCount();
        for (int index = 0; index < count; index++)
        {
            if (index >= UO.GetGumpsCount())
                break;
            int serial = UO.GetGumpSerial(index);
            UO.Print($"Window {index}: serial={UO.Int2Hex(serial)}, ID={UO.GetGumpID(index)}");
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgumpserial-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getgumpserial-uogetgumpserialgumpindex--uogetgumpserialany"></a>
#### `UO.GetGumpSerial(gumpIndex)` — `UO.GetGumpSerial(Any)`

**引数:** `gumpIndex` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-2#helper-28cf92173b32bd1e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpSerial`](JA-Runtime-Helpers-6#helper-6fdb3556f671bdc9): `bridge.GetGumpSerial(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getgumpserial": return new InjectionValue(bridge.GetGumpSerial(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getgumpshortlines"></a>

[Українська](UO-Commands-12#entry-api-uo-getgumpshortlines) · [Русский](RU-UO-Commands-12#entry-api-uo-getgumpshortlines) · [English](EN-UO-Commands-09#entry-api-uo-getgumpshortlines) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgumpshortlines) · [Français](FR-UO-Commands-10#entry-api-uo-getgumpshortlines) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgumpshortlines) · [Español](ES-UO-Commands-10#entry-api-uo-getgumpshortlines) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgumpshortlines) · [日本語](JA-UO-Commands-11#entry-api-uo-getgumpshortlines) · [한국어](KO-UO-Commands-10#entry-api-uo-getgumpshortlines)

<a name="entry-api-uo-getgumpshortlines-uogetgumpshortlines"></a>
## UO.GetGumpShortLines

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getgumpshortlines-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetGumpShortLines(object? gumpIndex);
```

サーバーガンプのテキスト要素とボタンの説明を返します。

<a name="entry-api-uo-getgumpshortlines-引数"></a>
### 引数

- `gumpIndex` — 必須 int — 0 から GetGumpsCount()-1 までのアクティブサーバーガンプのインデックス。これは GumpID/serial ではありません。リスト外の負の数値とインデックスは無効です。ウィンドウを開いたり、閉じたり、並べ替えたりすると、インデックスが変更される可能性があります。行動する前にGetGumpID/GetGumpSerialを確認してください。

<a name="entry-api-uo-getgumpshortlines-戻り値"></a>
### 戻り値

Array<string> - テキスト要素とボタンの説明。 [] - インデックスが無効であるか、一致する要素がありません。行インデックスは 0 で始まります。 ID コントロールではありません。

<a name="entry-api-uo-getgumpshortlines-動作"></a>
### 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。異なる呼び出しでは、リストの異なる状態が表示される場合があります。
- 短いリストには、テキストやボタン タイプのない装飾は除外されます。ラジオボタンが含まれます。
- SilentMode=0 の場合、空ではない結果もテキスト ウィンドウに追加され、テキスト ウィンドウが開きます。 SetSilentMode(1) は配列を返すだけです。

<a name="entry-api-uo-getgumpshortlines-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getgumpshortlines-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetGumpShortLines(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getgumpshortlines-1最初の行を読み取る---直接スクリプト"></a>
#### 1。最初の行を読み取る - 直接スクリプト

**引数と実行の流れ：**

- 0 — ウィンドウインデックス。 ArrayLength は、回線を呼び出す前に回線の存在を確認します [0]。

```csharp
var lines = UO.GetGumpShortLines(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumpshortlines-2自動ウィンドウを使用せずにすべての行を走査---スクリプト関数"></a>
#### 2。自動ウィンドウを使用せずにすべての行を走査 - スクリプト関数

**引数と実行の流れ：**

- SetSilentMode(1) ​​は追加のテキストウィンドウを無効にします。この例の明示的な Print は引き続き文字列を出力します。
- i は配列のインデックスです。対応する説明から目的のボタン/スイッチの ID を選択します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpShortLines(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumpshortlines-3最後に開いたサーバー-ウィンドウ-データの読み取り---スクリプト-クラス"></a>
#### 3。最後に開いたサーバー ウィンドウ データの読み取り - スクリプト クラス

**引数と実行の流れ：**

- カウントは最後のウィンドウのインデックスに変換されます。データはロードされたサーバーガンプから読み取られます。ローカル ウィンドウはここには含まれません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpShortLines(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgumpshortlines-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getgumpshortlines-uogetgumpshortlinesgumpindex--uogetgumpshortlinesany"></a>
#### `UO.GetGumpShortLines(gumpIndex)` — `UO.GetGumpShortLines(Any)`

**引数:** `gumpIndex` (Any)

**結果:** `dynamic` / `Array`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-E#helper-e6c24ae8d103f910).
- [`InjectionScript.Runtime.InjectionApiUO.GumpLinesResult`](JA-Runtime-Helpers-0#helper-0ffacfc2b4f045e4): `GumpLinesResult(bridge.GetGumpShortLines(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpShortLines`](JA-Runtime-Helpers-C#helper-c945c64a1da5990f): `bridge.GetGumpShortLines(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getgumpshortlines": return GumpLinesResult(bridge.GetGumpShortLines(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getgumptextlines"></a>

[Українська](UO-Commands-12#entry-api-uo-getgumptextlines) · [Русский](RU-UO-Commands-12#entry-api-uo-getgumptextlines) · [English](EN-UO-Commands-09#entry-api-uo-getgumptextlines) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgumptextlines) · [Français](FR-UO-Commands-11#entry-api-uo-getgumptextlines) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgumptextlines) · [Español](ES-UO-Commands-10#entry-api-uo-getgumptextlines) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgumptextlines) · [日本語](JA-UO-Commands-11#entry-api-uo-getgumptextlines) · [한국어](KO-UO-Commands-11#entry-api-uo-getgumptextlines)

<a name="entry-api-uo-getgumptextlines-uogetgumptextlines"></a>
## UO.GetGumpTextLines

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getgumptextlines-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetGumpTextLines(object? gumpIndex);
```

ラベル、HTML、入力フィールド、およびサーバー ガンプ スイッチのラベル​​の空でないテキストを返します。

<a name="entry-api-uo-getgumptextlines-引数"></a>
### 引数

- `gumpIndex` — 必須 int — 0 から GetGumpsCount()-1 までのアクティブサーバーガンプのインデックス。これは GumpID/serial ではありません。リスト外の負の数値とインデックスは無効です。ウィンドウを開いたり、閉じたり、並べ替えたりすると、インデックスが変更される可能性があります。行動する前にGetGumpID/GetGumpSerialを確認してください。

<a name="entry-api-uo-getgumptextlines-戻り値"></a>
### 戻り値

Array<string> — ラベル、HTML、入力フィールド、スイッチ ラベルの空でないテキスト。 [] - インデックスが無効であるか、一致する要素がありません。行インデックスは 0 で始まります。 ID 制御ではありません。

<a name="entry-api-uo-getgumptextlines-動作"></a>
### 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。異なる呼び出しでは、リストの異なる状態が表示される場合があります。
- テキストのみ。 ButtonID、寸法、構造は含まれません。余計なものは印刷しません。
- GetGumpTextLines はテキストウィンドウを開きません。

<a name="entry-api-uo-getgumptextlines-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getgumptextlines-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetGumpTextLines(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getgumptextlines-1最初の行を読み取る---直接スクリプト"></a>
#### 1。最初の行を読み取る - 直接スクリプト

**引数と実行の流れ：**

- 0 — ウィンドウインデックス。 ArrayLength は、回線を呼び出す前に回線の存在を確認します [0]。

```csharp
var lines = UO.GetGumpTextLines(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumptextlines-2自動ウィンドウを使用せずにすべての行を走査---スクリプト関数"></a>
#### 2。自動ウィンドウを使用せずにすべての行を走査 - スクリプト関数

**引数と実行の流れ：**

- SetSilentMode(1) ​​は追加のテキストウィンドウを無効にします。この例の明示的な Print は引き続き文字列を出力します。
- i は配列のインデックスです。対応する説明から目的のボタン/スイッチの ID を選択します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpTextLines(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumptextlines-3最後に開いたサーバー-ウィンドウ-データの読み取り---スクリプト-クラス"></a>
#### 3。最後に開いたサーバー ウィンドウ データの読み取り - スクリプト クラス

**引数と実行の流れ：**

- カウントは最後のウィンドウのインデックスに変換されます。データはロードされたサーバーガンプから読み取られます。ローカル ウィンドウはここには含まれません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpTextLines(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgumptextlines-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getgumptextlines-uogetgumptextlinesgumpindex--uogetgumptextlinesany"></a>
#### `UO.GetGumpTextLines(gumpIndex)` — `UO.GetGumpTextLines(Any)`

**引数:** `gumpIndex` (Any)

**結果:** `dynamic` / `Array`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-E#helper-e929db72c8b3576f).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](JA-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetGumpTextLines(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpTextLines`](JA-Runtime-Helpers-B#helper-be77d177108fe6c2): `bridge.GetGumpTextLines(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getgumptextlines": return StringArray(bridge.GetGumpTextLines(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getgumpscount"></a>

[Українська](UO-Commands-12#entry-api-uo-getgumpscount) · [Русский](RU-UO-Commands-12#entry-api-uo-getgumpscount) · [English](EN-UO-Commands-09#entry-api-uo-getgumpscount) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgumpscount) · [Français](FR-UO-Commands-11#entry-api-uo-getgumpscount) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgumpscount) · [Español](ES-UO-Commands-10#entry-api-uo-getgumpscount) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgumpscount) · [日本語](JA-UO-Commands-11#entry-api-uo-getgumpscount) · [한국어](KO-UO-Commands-11#entry-api-uo-getgumpscount)

<a name="entry-api-uo-getgumpscount-uogetgumpscount"></a>
## UO.GetGumpsCount

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getgumpscount-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetGumpsCount();
```

アクティブなサーバーのガンプの数を返します。

<a name="entry-api-uo-getgumpscount-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-getgumpscount-戻り値"></a>
### 戻り値

int >= 0 — 最後のウィンドウのインデックスではなく、ウィンドウの数。 0 — リストは空です。

<a name="entry-api-uo-getgumpscount-動作"></a>
### 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。異なる呼び出しでは、リストの異なる状態が表示される場合があります。

<a name="entry-api-uo-getgumpscount-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getgumpscount-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetGumpsCount();
UO.Print("GetGumpsCount: " + Convert.ToString(result));
```

<a name="entry-api-uo-getgumpscount-1-windows-のチェック---直接スクリプト"></a>
#### 1。 Windows のチェック - 直接スクリプト

**引数と実行の流れ：**

- 引数はありません。 count=0 は、現在のリストにサーバー ウィンドウがないことを意味します。

```csharp
var count = UO.GetGumpsCount();
if (Truth(count == 0))
{
    UO.Print("No server gumps");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumpscount-2リスト-id---スクリプト関数"></a>
#### 2。リスト ID - スクリプト関数

**引数と実行の流れ：**

- i は 0 のインデックスです。結果の ID は、リスト内の位置ではなくウィンドウのタイプを識別します。
- ウォーク中にウィンドウが変更された場合、リストを再度読み取る必要があります。 count はインターフェイスをブロックしません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var count = UO.GetGumpsCount();
    var i = 0;
    while (Truth(i < count))
    {
        UO.Print(Hex(UO.GetGumpID(i)));
        i = i + 1;
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumpscount-3リストの最後の要素を読み取る---スクリプトクラス"></a>
#### 3。リストの最後の要素を読み取る - スクリプトクラス

**引数と実行の流れ：**

- count-1 は現在のリストの最後のインデックスであり、最新のウィンドウを保証するものではありません。読み取る前にウィンドウが消えた場合、情報は空になります。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var count = UO.GetGumpsCount();
        if (Truth(count > 0))
        {
            var info = UO.GetGumpInfo(count - 1);
            UO.Print(ArrayLength(info));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgumpscount-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getgumpscount-uogetgumpscount--uogetgumpscount"></a>
#### `UO.GetGumpsCount()` — `UO.GetGumpsCount()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-3#helper-3787d50e993604b3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount`](JA-Runtime-Helpers-6#helper-64621b9650b3e924): `bridge.GetGumpCount()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getgumpscount": return new InjectionValue(bridge.GetGumpCount());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gethp"></a>

[Українська](UO-Commands-12#entry-api-uo-gethp) · [Русский](RU-UO-Commands-12#entry-api-uo-gethp) · [English](EN-UO-Commands-10#entry-api-uo-gethp) · [Deutsch](DE-UO-Commands-10#entry-api-uo-gethp) · [Français](FR-UO-Commands-11#entry-api-uo-gethp) · [Italiano](IT-UO-Commands-10#entry-api-uo-gethp) · [Español](ES-UO-Commands-10#entry-api-uo-gethp) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-gethp) · [日本語](JA-UO-Commands-11#entry-api-uo-gethp) · [한국어](KO-UO-Commands-11#entry-api-uo-gethp)

<a name="entry-api-uo-gethp-uogethp"></a>
## UO.GetHP

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-gethp-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetHP();
int UO.GetHP(object? id);
```

ローカル モデルから現在の健全性を読み取ります。

<a name="entry-api-uo-gethp-引数"></a>
### 引数

- `id` — 次の形式のオプションのオブジェクト: 数値/16 進文字列による serial、self、lasttarget、または登録名 AddObject。これはtypeではありません。引数なしでselfをお読みください。フォームによっては不明なテキストがあると変換エラーが発生します。電話をかける前に名前を確認してください。

<a name="entry-api-uo-gethp-戻り値"></a>
### 戻り値

int は、パーセンテージや bool ではなく、Hits フィールドの値です。 0 は、実際の値または欠損データを示す可能性があります。ゼロ最大値を除数として使用することはできません。他人のmobileの場合は意味が分からない可能性があります。 HP/HitsMax には、正確なポイントではなく、相対的なサーバー スケールが含まれる場合があります。 HP=0 は死亡を証明するものではありません。これには Dead/IsDead があります。

<a name="entry-api-uo-gethp-動作"></a>
### 動作

- このコマンドはステータスをオープンせず、サーバーの更新も要求しません。クライアントは、すでにロードされているデータのみを読み取ります。特性を変更せず、パケットを送信しません。
- 結果は別の読み物になります。 Exists と次の挑戦の間に世界は変わるかもしれません。複数のクエリはアトミック スナップショットを形成しません。
- オブジェクトを読み取るとき、World.Get は欠落しているものまたは IsDestroyed を拒否し、結果は 0 になります。 HP/HitsMax は、これらのフィールドを持つ項目を含めてエンティティから読み取られます。 Mana/Stamina - モバイル専用。引数なしでselfをお読みください。パラメーターのない同じ名前のバリアントには、必ずしも ID を持つバリアントがあるとは限りません: シグネチャを参照してください。
- 引数なしで読み取ると、プレーヤーが見つからないか破壊された場合にも 0 が返されます。これは、World.Get 経由のフォームだけでなく、直接の Mana/Stamina とその最大値にも適用されます。死んだキャラクターが存在しても値を保持できます。

<a name="entry-api-uo-gethp-例-csx"></a>
### 例 .csx

```csharp
int hp = UO.GetHP();
UO.Print($"HP = {hp}");
```

<a name="entry-api-uo-gethp-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-gethp-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetHP();
UO.Print("GetHP: " + Convert.ToString(result));
```

<a name="entry-api-uo-gethp-1キャラクターの値を出力します---直接スクリプト"></a>
#### 1。キャラクターの値を出力します - 直接スクリプト

**引数と実行の流れ：**

- 引数なしの呼び出しは self となります。 value には 1 つの数値が格納されます。Convert.ToString はメッセージのみに変換されます。

```csharp
var value = UO.GetHP();
UO.Print("GetHP: " + Convert.ToString(value));
```

<a name="entry-api-uo-gethp-2チェックまたは計算に値を適用---スクリプト関数"></a>
#### 2。チェックまたは計算に値を適用 - スクリプト関数

**引数と実行の流れ：**

- このフィールドに適用されたしきい値または計算が表示されます。条件内の数値は設定例であり、サーバーの制限ではありません。最大値で割る前に、その正性がチェックされます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetHP();
    var maximum = UO.GetMaxHP();
    if (Truth(maximum > 0) && Truth(value * 100 / maximum < 50))
    {
        UO.Print("Health below half of the known maximum");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gethp-3完全なヘルパー関数-readvalue---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 ReadValue - スクリプト クラス

**引数と実行の流れ：**

- lasttarget - 以前に選択したオブジェクト。 Exists は存在をチェックします。 obj は ReadValue の唯一のパラメータです。この関数は、コマンド番号を変更せずにそのまま返します。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.Exists("lasttarget")))
        {
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetHP(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gethp-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-gethp-uogethp--uogethp"></a>
#### `UO.GetHP()` — `UO.GetHP()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](JA-Runtime-Helpers-B#helper-b164bb20724f34d7).
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](JA-Runtime-Helpers-5#helper-598b9c96f2cbf2d3): `GetHP("self")`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetHP() => GetHP("self");
```

<a name="entry-api-uo-gethp-uogethpid--uogethpany"></a>
#### `UO.GetHP(id)` — `UO.GetHP(Any)`

**引数:** `id` (Any/Integer/String)

**結果:** `int` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-2#helper-2e7fc7566c0f8715).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](JA-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "gethp": return new InjectionValue(bridge.GetHP(Arg(0, bridge.Self)));
```

<a name="entry-api-uo-gethp-uogethpid--uogethpinteger"></a>
#### `UO.GetHP(id)` — `UO.GetHP(Integer)`

**引数:** `id` (Any/Integer/String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](JA-Runtime-Helpers-9#helper-9edd066e9d76d807).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](JA-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetHP(int id) => bridge.GetHP(id);
```

<a name="entry-api-uo-gethp-uogethpid--uogethpstring"></a>
#### `UO.GetHP(id)` — `UO.GetHP(String)`

**引数:** `id` (Any/Integer/String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](JA-Runtime-Helpers-5#helper-598b9c96f2cbf2d3).
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](JA-Runtime-Helpers-9#helper-9edd066e9d76d807): `GetHP(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetHP(string id) => GetHP(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gethidden"></a>

[Українська](UO-Commands-12#entry-api-uo-gethidden) · [Русский](RU-UO-Commands-12#entry-api-uo-gethidden) · [English](EN-UO-Commands-10#entry-api-uo-gethidden) · [Deutsch](DE-UO-Commands-10#entry-api-uo-gethidden) · [Français](FR-UO-Commands-11#entry-api-uo-gethidden) · [Italiano](IT-UO-Commands-10#entry-api-uo-gethidden) · [Español](ES-UO-Commands-10#entry-api-uo-gethidden) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-gethidden) · [日本語](JA-UO-Commands-11#entry-api-uo-gethidden) · [한국어](KO-UO-Commands-11#entry-api-uo-gethidden)

<a name="entry-api-uo-gethidden-uogethidden"></a>
## UO.GetHidden

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-gethidden-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetHidden();
int UO.GetHidden(object? value);
```

キャラクターのステルス性をテストします。

<a name="entry-api-uo-gethidden-引数"></a>
### 引数

- `value` — 次の形式のオプションのオブジェクト: 数値/16 進文字列による serial、self、lasttarget、または登録名 AddObject。これはtypeではありません。引数なしでselfをお読みください。フォームによっては不明なテキストがあると変換エラーが発生します。電話をかける前に名前を確認してください。

<a name="entry-api-uo-gethidden-戻り値"></a>
### 戻り値

数値フラグ int: 1 (条件が満たされた)、0 (条件が満たされていない)。これは数値フラグです: C# チェック結果 != 0 または結果 == 0。 int と true/false の直接比較、および if (結果) は許可されません。 1 - mobile には IsHidden があり、0 にはフラグがないか、mobile がありません。これはサーバーのフラグであり、壁の後ろの可視性ではありません。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="entry-api-uo-gethidden-動作"></a>
### 動作

- ローカル モデルを読み取ります。ターゲットを開いたり、ステータスを要求したり、フラグを変更したり、パケットを送信したりしません。破壊されたオブジェクトは、エントリが辞書から削除される前であっても、紛失したものとみなされます。
- 結果は別の読み物になります。 Exists と次の挑戦の間に世界は変わるかもしれません。複数のクエリはアトミック スナップショットを形成しません。

<a name="entry-api-uo-gethidden-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-gethidden-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetHidden();
UO.Print("GetHidden: " + Convert.ToString(result));
```

<a name="entry-api-uo-gethidden-1自分の状態を確認する---直接スクリプト"></a>
#### 1。自分の状態を確認する - 直接スクリプト

**引数と実行の流れ：**

- 空の括弧は self となります。 active は結果を 1 回保存します。 true と false は 2 つのブランチを定義します。 Print はメッセージの例のみを表示します。

```csharp
var active = UO.GetHidden();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gethidden-2選択されたオブジェクトと全機能-readstate---スクリプト機能"></a>
#### 2。選択されたオブジェクトと全機能 ReadState - スクリプト機能

**引数と実行の流れ：**

- lasttarget - 以前に選択したオブジェクト。 Exists は、その存在をチェックします。 obj は唯一のパラメータ ReadState です。この関数はコマンドの結果を変更せずに返します。その定義はコピーされたコードに含まれています。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.GetHidden(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gethidden-3-05-秒後の変化に注目してください---スクリプト-クラス"></a>
#### 3。 0.5 秒後の変化に注目してください - スクリプト クラス

**引数と実行の流れ：**

- 引数なしの 2 つの呼び出しは、self を読み取り、UO.Wait(500) は 500 ミリ秒を設定します。 2 つの画像を比較します。中間の遷移はスキップされる場合があります。終わりのない待ち時間はありません。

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
        var before = UO.GetHidden();
        await Delay(500);
        var after = UO.GetHidden();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gethidden-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-gethidden-uogethidden--uogethidden"></a>
#### `UO.GetHidden()` — `UO.GetHidden()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetHidden]`](JA-Runtime-Helpers-F#helper-fb415a648c9de4cd).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](JA-Runtime-Helpers-D#helper-d11307f8bb1ac9c9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](JA-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
serial => bridge.Hidden(serial)
```

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API の作成:** これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](JA-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-gethidden-uogethiddenvalue--uogethiddenany"></a>
#### `UO.GetHidden(value)` — `UO.GetHidden(Any)`

**引数:** `value` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetHidden]`](JA-Runtime-Helpers-F#helper-fb415a648c9de4cd).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](JA-Runtime-Helpers-6#helper-6b134ee3752c3ee2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](JA-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
serial => bridge.Hidden(serial)
```

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**API の作成:** これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](JA-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getignorelist"></a>

[Українська](UO-Commands-12#entry-api-uo-getignorelist) · [Русский](RU-UO-Commands-12#entry-api-uo-getignorelist) · [English](EN-UO-Commands-10#entry-api-uo-getignorelist) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getignorelist) · [Français](FR-UO-Commands-11#entry-api-uo-getignorelist) · [Italiano](IT-UO-Commands-10#entry-api-uo-getignorelist) · [Español](ES-UO-Commands-10#entry-api-uo-getignorelist) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getignorelist) · [日本語](JA-UO-Commands-11#entry-api-uo-getignorelist) · [한국어](KO-UO-Commands-11#entry-api-uo-getignorelist)

<a name="entry-api-uo-getignorelist-uogetignorelist"></a>
## UO.GetIgnoreList

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getignorelist-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetIgnoreList();
```

Ignore を介して serial フィルターに追加された特定の ID を表示します。どのアイテムがすでに処理され、再検索から除外されているかを確認するのに役立ちます。 AddIgnoreList の名前付きルール type/hue は、この配列には含まれません。

<a name="entry-api-uo-getignorelist-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-getignorelist-戻り値"></a>
### 戻り値

Ignore リストの配列<int> - serial を数値 ID の昇順で並べます。リストが空の場合は空の配列。 ID はもうこの世に存在しないかもしれません。これらは検索ルールであり、表示される項目のリストではありません。

<a name="entry-api-uo-getignorelist-動作"></a>
### 動作

- クライアントによって既にダウンロードされているデータが読み込まれます。このコマンドは、コンテナを開いたり、アイテムを移動したり、サーバー全体からオブジェクトをダウンロードしたりしません。
- 配列 - 0 から始まるインデックスを持つ配列。 varに保存し、アクセスする前にArrayLengthを確認してください。スナップショットを作成した後、要素がワールドから消える可能性があります。アクションを実行する前に、Exists(serial) を確認してください。
- クライアントでは、このセットはプロファイル スクリプトの一般的な状態に属します。配列はコピーです。IgnoreOff(serial) は 1 つの例外をクリアし、IgnoreReset はすべての serial をクリアします。選択したルール type/hue は無効になりません。 SelectIgnoreList、DeleteIgnoreList、または ClearIgnoreList が必要です。引数のない GetContent/GetEquipment および GetWorldItems は、このフィルター自体を適用しません。

<a name="entry-api-uo-getignorelist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getignorelist-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetIgnoreList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getignorelist-1リスト-サイズの取得---直接スクリプト"></a>
#### 1。リスト サイズの取得 - 直接スクリプト

**引数と実行の流れ：**

- パラメータはありません。明らかな serial 例外のスナップショットが読み取られます。空の配列は、名前付きルール type/hue が欠落していることを意味するものではありません。
- 長さ - レコード数/ID。これはスタック内の Amount の量ではありません。空のリストは 0 を与えます。

```csharp
var items = UO.GetIgnoreList();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getignorelist-2見つかったすべてのidをトラバース---スクリプト関数"></a>
#### 2。見つかったすべてのIDをトラバース - スクリプト関数

**引数と実行の流れ：**

- パラメータはありません。明らかな serial 例外のスナップショットが読み取られます。空の配列は、名前付きルール type/hue が欠落していることを意味するものではありません。
- items[i] — 数値 serial。 16 進数は出力のみに使用されます。ループは最後のインデックスにはアクセスしません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetIgnoreList();
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getignorelist-3読み取る前に最初のレコードを確認する---スクリプト-クラス"></a>
#### 3。読み取る前に最初のレコードを確認する - スクリプト クラス

**引数と実行の流れ：**

- パラメータはありません。明らかな serial 例外のスナップショットが読み取られます。空の配列は、名前付きルール type/hue が欠落していることを意味するものではありません。
- スナップショット内のレコードと現在のオブジェクトの存在という 2 つの異なることがチェックされます。明示的な並べ替えのない順序は、近いことを意味しません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var items = UO.GetIgnoreList();
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getignorelist-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getignorelist-uogetignorelist--uogetignorelist"></a>
#### `UO.GetIgnoreList()` — `UO.GetIgnoreList()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-4#helper-4b08700f5a626ef4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList`](JA-Runtime-Helpers-F#helper-f63415c959555d7e): `bridge.GetIgnoreList()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getignorelist":

                    return new InjectionValue(bridge.GetIgnoreList().Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getinfo"></a>

[Українська](UO-Commands-12#entry-api-uo-getinfo) · [Русский](RU-UO-Commands-12#entry-api-uo-getinfo) · [English](EN-UO-Commands-10#entry-api-uo-getinfo) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getinfo) · [Français](FR-UO-Commands-11#entry-api-uo-getinfo) · [Italiano](IT-UO-Commands-10#entry-api-uo-getinfo) · [Español](ES-UO-Commands-10#entry-api-uo-getinfo) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getinfo) · [日本語](JA-UO-Commands-11#entry-api-uo-getinfo) · [한국어](KO-UO-Commands-11#entry-api-uo-getinfo)

<a name="entry-api-uo-getinfo-uogetinfo"></a>
## UO.GetInfo

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getinfo-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.GetInfo(object? arg);
```

正確な文字セレクターの文字名のみを返します。

<a name="entry-api-uo-getinfo-引数"></a>
### 引数

- `arg` - string。大文字と小文字を区別する正確な文字値は、GetName("self") を呼び出します。他の値は認識されません。

<a name="entry-api-uo-getinfo-戻り値"></a>
### 戻り値

string — キャラクターごとの名前。他のすべての引数には文字列リテラル UNKNOWN。文字がない場合、名前は空でも構いません。

<a name="entry-api-uo-getinfo-動作"></a>
### 動作

- 比較 StringComparison.Ordinal では大文字と小文字が区別されます。文字セレクターのみがサポートされています。このコマンドはネットワーク要求を行いません。ローカルの文字モデルから名前を読み取ります。ウィンドウFillInfoWindowは個別に制御されます。

<a name="entry-api-uo-getinfo-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getinfo-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetInfo("character");
UO.Print("GetInfo: " + Convert.ToString(result));
```

<a name="entry-api-uo-getinfo-1キャラクター名---直接スクリプト"></a>
#### 1。キャラクター名 - 直接スクリプト

**引数と実行の流れ：**

- 正確な文字リテラルは self となります。

```csharp
var name = UO.GetInfo("character");
UO.Print(name);
```

<a name="entry-api-uo-getinfo-2その他のケース---スクリプト関数"></a>
#### 2。その他のケース - スクリプト関数

**引数と実行の流れ：**

- 文字が一致しないため、UNKNOWN が返されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetInfo("Character");
    UO.Print(value);
    return null;
}
```

<a name="entry-api-uo-getinfo-3不明なセレクター---スクリプト-クラス"></a>
#### 3。不明なセレクター - スクリプト クラス

**引数と実行の流れ：**

- プロファイルはこの実装ではサポートされていません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var value = UO.GetInfo("profile");
        UO.Print(value);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getinfo-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getinfo-uogetinfoarg--uogetinfostring"></a>
#### `UO.GetInfo(arg)` — `UO.GetInfo(String)`

**引数:** `arg` (String)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetInfo`](JA-Runtime-Helpers-F#helper-f4bc12154782bfdc).
- [`InjectionScript.Runtime.InjectionApiUO.GetName`](JA-Runtime-Helpers-B#helper-b0effe3373382b8d): `GetName("self")`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private string GetInfo(string arg)

        {

            if (arg.Equals("character", StringComparison.Ordinal))

                return GetName("self");



            return "UNKNOWN";

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getint"></a>

[Українська](UO-Commands-12#entry-api-uo-getint) · [Русский](RU-UO-Commands-12#entry-api-uo-getint) · [English](EN-UO-Commands-10#entry-api-uo-getint) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getint) · [Français](FR-UO-Commands-11#entry-api-uo-getint) · [Italiano](IT-UO-Commands-10#entry-api-uo-getint) · [Español](ES-UO-Commands-10#entry-api-uo-getint) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getint) · [日本語](JA-UO-Commands-11#entry-api-uo-getint) · [한국어](KO-UO-Commands-11#entry-api-uo-getint)

<a name="entry-api-uo-getint-uogetint"></a>
## UO.GetInt

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getint-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetInt();
int UO.GetInt(object? objID);
```

キャラクターの現在の知能 (Intelligence、INT) を読み取ります。

<a name="entry-api-uo-getint-引数"></a>
### 引数

- `objID` — 引数が 1 つ指定された、示されている形式のみの ObjID: serial 文字番号、10 進数/0x 16 進数文字列、「self」、「lasttarget」、または名前 AddObject。 graphic/type 以外のオブジェクトを選択します。引数を指定しないと、現在の文字が読み取られます。

<a name="entry-api-uo-getint-戻り値"></a>
### 戻り値

int — 現在のステータス ポイント、クライアント モデルの 0..65535。パーセンテージ、ID、スキル、ロックモード、bool ではありません。 0 は、欠落/削除された文字、またはアクセスできないオブジェクトも意味します。 == true ではなく、数値要件と比較してください。これはステータスの上限や修飾子のない保証された基本値ではありません。

<a name="entry-api-uo-getint-動作"></a>
### 動作

- サポートされているのは、self の () と明示的なオブジェクトの (ObjID) です。その他のオプションの引数はありません。
- Player が存在し、破壊されていない場合は Player.Intelligence を読み取ります。それ以外の場合は、0。死んだキャラクターが存在しても、削除されたオブジェクトではありません。ステータスはHP、マナ、スタミナから計算されません。
- GetStr/GetInt/GetDex は ObjID を受け入れます。 PlayerMobile データは self でのみ利用可能です。別の serial - 0、ロードされた mobile であっても。他人の特性を置き換えたり推測したりすることはありません。
- スクリプトによって待機をキャンセルする機能を備えたゲーム ストリームの読み取りを呼び出します。ステータスを問い合わせたり、ターゲットをオープンしたり、パケットを送信したり、特性を変更したり、遅延を追加したりしません。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。
- C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。 `UO.Int()`, `UO.Intelligence()`, `UO.GetInt()`, `UO.GetIntelligence()`.
- ExecuteClientApiCompatibility.Arg は、まずオブジェクト名を解決し、次に数値を変換します。不明な非数値文字列は、ターゲットではなく変換エラーを引き起こします。 double は int に削減され、Array/void は 0 に削減されます。文字を選択するには、そのような変換ではなく、正しい serial を使用してください。

<a name="entry-api-uo-getint-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getint-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetInt();
UO.Print("GetInt: " + Convert.ToString(result));
```

<a name="entry-api-uo-getint-1ポイントの読み取りと表示---直接スクリプト"></a>
#### 1。ポイントの読み取りと表示 - 直接スクリプト

**引数と実行の流れ：**

- value には数値結果が格納されます。 Convert.ToStringは雑誌用にフォーマットするだけです。引数やキャラクターのアクションはありません。

```csharp
var value = UO.GetInt();
UO.Print("Intelligence: " + Convert.ToString(value));
```

<a name="entry-api-uo-getint-2-2-つの画像を比較---スクリプト関数"></a>
#### 2。 2 つの画像を比較 - スクリプト関数

**引数と実行の流れ：**

- 前後に別々の 1000 ミリ秒。 UO.Wait を例に追加しました。 change=after-before には、正、ゼロ、または負の値を指定できます。それ自体では、すべての中間更新とワールドからの終了を区別しません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetInt();
    await Delay(1000);
    var after = UO.GetInt();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getint-3完全な要件検証機能---スクリプト-クラス"></a>
#### 3。完全な要件検証機能 - スクリプト クラス

**引数と実行の流れ：**

- minimum=80 は要件の一例であり、クライアントの制限ではありません。 AttributeAtLeast(最小) は欠落文字を拒否し、特性を 1 回読み取って bool: true または false (>= 最小の場合) を返します。論理的な意味は、特性自体ではなく、比較によって与えられます。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetInt();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-getint-4-serial-とオブジェクト名で文字を選択---直接スクリプト"></a>
#### 4。 serial とオブジェクト名で文字を選択 - 直接スクリプト

**引数と実行の流れ：**

- id は UO.Self() の結果であり、type ではありません。 AddObjectは、第2引数が指定されているため、IDをスコープなしでstatSubjectとして格納します。どちらの呼び出しも同じ文字を選択しますが、読み取りはアトミックではありません。

```csharp
var id = UO.Self();
if (Truth(id != 0))
{
    UO.AddObject("statSubject", id);
    var direct = UO.GetInt(id);
    var byName = UO.GetInt("statSubject");
    UO.Print("Direct: " + Convert.ToString(direct) + "; alias: " + Convert.ToString(byName));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getint-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getint-uogetint--uogetint"></a>
#### `UO.GetInt()` — `UO.GetInt()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetInt]`](JA-Runtime-Helpers-3#helper-32d7aea6182bd4ef).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](JA-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.Intelligence
```

**API の作成:** これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](JA-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="entry-api-uo-getint-uogetintobjid--uogetintany"></a>
#### `UO.GetInt(objID)` — `UO.GetInt(Any)`

**引数:** `objID` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-7#helper-7cb9ade25d5acaf0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIntelligence`](JA-Runtime-Helpers-D#helper-d4242322ce171f1b): `bridge.GetIntelligence(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](JA-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getint": return new InjectionValue(arguments.Length > 0 ? bridge.GetIntelligence(Arg(0)) : bridge.Intelligence);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getintelligence"></a>

[Українська](UO-Commands-12#entry-api-uo-getintelligence) · [Русский](RU-UO-Commands-13#entry-api-uo-getintelligence) · [English](EN-UO-Commands-10#entry-api-uo-getintelligence) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getintelligence) · [Français](FR-UO-Commands-11#entry-api-uo-getintelligence) · [Italiano](IT-UO-Commands-10#entry-api-uo-getintelligence) · [Español](ES-UO-Commands-10#entry-api-uo-getintelligence) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getintelligence) · [日本語](JA-UO-Commands-11#entry-api-uo-getintelligence) · [한국어](KO-UO-Commands-11#entry-api-uo-getintelligence)

<a name="entry-api-uo-getintelligence-uogetintelligence"></a>
## UO.GetIntelligence

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getintelligence-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetIntelligence();
```

キャラクターの現在の知能 (Intelligence、INT) を読み取ります。

<a name="entry-api-uo-getintelligence-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-getintelligence-戻り値"></a>
### 戻り値

int — 現在のステータス ポイント、クライアント モデルの 0..65535。パーセンテージ、ID、スキル、ロックモード、bool ではありません。 0 は、欠落/削除された文字、またはアクセスできないオブジェクトも意味します。 == true ではなく、数値要件と比較してください。これはステータスの上限や修飾子のない保証された基本値ではありません。

<a name="entry-api-uo-getintelligence-動作"></a>
### 動作

- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- Player が存在し、破壊されていない場合は Player.Intelligence を読み取ります。それ以外の場合は、0。死んだキャラクターが存在しても、削除されたオブジェクトではありません。ステータスはHP、マナ、スタミナから計算されません。
- GetStr/GetInt/GetDex は ObjID を受け入れます。 PlayerMobile データは self でのみ利用可能です。別の serial - 0、ロードされた mobile であっても。他人の特性を置き換えたり推測したりすることはありません。
- スクリプトによって待機をキャンセルする機能を備えたゲーム ストリームの読み取りを呼び出します。ステータスを問い合わせたり、ターゲットをオープンしたり、パケットを送信したり、特性を変更したり、遅延を追加したりしません。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。
- C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。 `UO.Int()`, `UO.Intelligence()`, `UO.GetInt()`, `UO.GetIntelligence()`.

<a name="entry-api-uo-getintelligence-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getintelligence-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetIntelligence();
UO.Print("GetIntelligence: " + Convert.ToString(result));
```

<a name="entry-api-uo-getintelligence-1ポイントの読み取りと表示---直接スクリプト"></a>
#### 1。ポイントの読み取りと表示 - 直接スクリプト

**引数と実行の流れ：**

- value には数値結果が格納されます。 Convert.ToStringは雑誌用にフォーマットするだけです。引数やキャラクターのアクションはありません。

```csharp
var value = UO.GetIntelligence();
UO.Print("Intelligence: " + Convert.ToString(value));
```

<a name="entry-api-uo-getintelligence-2-2-つの画像を比較---スクリプト関数"></a>
#### 2。 2 つの画像を比較 - スクリプト関数

**引数と実行の流れ：**

- 前後に別々の 1000 ミリ秒。 UO.Wait を例に追加しました。 change=after-before には、正、ゼロ、または負の値を指定できます。それ自体では、すべての中間更新とワールドからの終了を区別しません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetIntelligence();
    await Delay(1000);
    var after = UO.GetIntelligence();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getintelligence-3完全な要件検証機能---スクリプト-クラス"></a>
#### 3。完全な要件検証機能 - スクリプト クラス

**引数と実行の流れ：**

- minimum=80 は要件の一例であり、クライアントの制限ではありません。 AttributeAtLeast(最小) は欠落文字を拒否し、特性を 1 回読み取って bool: true または false (>= 最小の場合) を返します。論理的な意味は、特性自体ではなく、比較によって与えられます。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetIntelligence();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getintelligence-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getintelligence-uogetintelligence--uogetintelligence"></a>
#### `UO.GetIntelligence()` — `UO.GetIntelligence()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetIntelligence]`](JA-Runtime-Helpers-6#helper-6b9b014aeeb20658).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](JA-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.Intelligence
```

**API の作成:** これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](JA-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getjournal"></a>

[Українська](UO-Commands-12#entry-api-uo-getjournal) · [Русский](RU-UO-Commands-13#entry-api-uo-getjournal) · [English](EN-UO-Commands-10#entry-api-uo-getjournal) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getjournal) · [Français](FR-UO-Commands-11#entry-api-uo-getjournal) · [Italiano](IT-UO-Commands-10#entry-api-uo-getjournal) · [Español](ES-UO-Commands-10#entry-api-uo-getjournal) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getjournal) · [日本語](JA-UO-Commands-11#entry-api-uo-getjournal) · [한국어](KO-UO-Commands-11#entry-api-uo-getjournal)

<a name="entry-api-uo-getjournal-uogetjournal"></a>
## UO.GetJournal

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getjournal-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.GetJournal(object? index);
```

現在のインデックスにある行のテキストを読み取り、GetFoundedText/Line* のそのエントリを選択します。

<a name="entry-api-uo-getjournal-引数"></a>
### 引数

- `index` - 必須 int - 現在のインデックス: 0 は最新の行を意味し、1 - 前の行を意味します。インデックスはメッセージが到着するとシフトされます。これは、パターンの serial や ID の変形ではなく、InJournal の陽性結果でもありません。

<a name="entry-api-uo-getjournal-戻り値"></a>
### 戻り値

string — 文字列のテキスト。インデックスが正しくない場合やジャーナルが空の場合は空の文字列。既存の行には空のテキストを含めることもできます。読み取り後、LineIndex >= 0 により、エントリが選択されたことが確認されます。行数ではありません。

<a name="entry-api-uo-getjournal-動作"></a>
### 動作

- Search and Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのエントリのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- 直接読み取りは ID の代替をリセットします。 GetFoundedTextID/FoundedParamId の後には 0 が続きます。 Journal 自体は LineCount を再計算しません。
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

<a name="entry-api-uo-getjournal-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getjournal-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetJournal(0);
UO.Print("GetJournal: " + Convert.ToString(result));
```

<a name="entry-api-uo-getjournal-1-the-last-line-and-its-author-is-a-direct-script"></a>
#### 1。 The last line and its author is a direct script

**引数と実行の流れ：**

- 0 が最新のラインです。まずテキストと著者が読み取られ、結果が表示されます。
- Print はメッセージを追加できます。保存されたテキスト/作成者は、以前に選択したエントリを参照します。

```csharp
var text = UO.GetJournal(0);
var author = UO.LineName();
UO.Print(author + ": " + text);
```

<a name="entry-api-uo-getjournal-2前の行が存在する場合それはスクリプト関数です"></a>
#### 2。前の行が存在する場合、それはスクリプト関数です。

**引数と実行の流れ：**

- 1 は前のエントリ、HighJournal は利用可能な最大インデックスです。
- ログは呼び出しの間に変更される場合があります。すでに見つかった行のデータには、GetFoundedText を使用します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var text = UO.GetJournal(1);
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getjournal-3空のテキストと文字列のないテキストを区別する---スクリプト-クラス"></a>
#### 3。空のテキストと文字列のないテキストを区別する - スクリプト クラス

**引数と実行の流れ：**

- LineIndex=-1 は、選択したエントリが見つからない/削除されていることを意味します。 Len(text)=0 自体はこれを意味しません。
- 診断出力がログに追加されるまで、テスト結果を保存します。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var text = UO.GetJournal(0);
        var index = UO.LineIndex();
        if (Truth(index < 0))
        {
            UO.Print("No record");
        }
        else
        {
            UO.Print("Text length: " + Convert.ToString(Len(text)));
        }

        return null;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getjournal-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getjournal-uogetjournalindex--uogetjournalinteger"></a>
#### `UO.GetJournal(index)` — `UO.GetJournal(Integer)`

**引数:** `index` (Integer)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetJournalText`](JA-Runtime-Helpers-0#helper-06acf6150c9a526d).
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`](JA-Runtime-Helpers-F#helper-f235666fb4823fd4): `SelectJournalEntry(ReadJournalSnapshot(index))`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadJournalSnapshot`](JA-Runtime-Helpers-F#helper-f57873b3e2886c31): `ReadJournalSnapshot(index)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetJournalText(int index)

        {

            SelectJournalEntry(ReadJournalSnapshot(index));

            return selectedJournalEntry?.Text ?? string.Empty;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getjournalcolor"></a>

[Українська](UO-Commands-12#entry-api-uo-getjournalcolor) · [Русский](RU-UO-Commands-13#entry-api-uo-getjournalcolor) · [English](EN-UO-Commands-10#entry-api-uo-getjournalcolor) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getjournalcolor) · [Français](FR-UO-Commands-11#entry-api-uo-getjournalcolor) · [Italiano](IT-UO-Commands-10#entry-api-uo-getjournalcolor) · [Español](ES-UO-Commands-10#entry-api-uo-getjournalcolor) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getjournalcolor) · [日本語](JA-UO-Commands-11#entry-api-uo-getjournalcolor) · [한국어](KO-UO-Commands-11#entry-api-uo-getjournalcolor)

<a name="entry-api-uo-getjournalcolor-uogetjournalcolor"></a>
## UO.GetJournalColor

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getjournalcolor-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.GetJournalColor(object? index);
```

選択したエントリを変更せずに、現在のインデックスにある行の hue フィールドを読み取ります。

<a name="entry-api-uo-getjournalcolor-引数"></a>
### 引数

- `index` - 必須 int - 現在のインデックス: 0 は最新の行を意味し、1 - 前の行を意味します。インデックスはメッセージが到着するとシフトされます。これは、パターンの serial や ID の変形ではなく、InJournal の陽性結果でもありません。

<a name="entry-api-uo-getjournalcolor-戻り値"></a>
### 戻り値

string - UO hue を 0x0044 として。インデックス 0x0000 が間違っている場合。ここはRGBではありません。

<a name="entry-api-uo-getjournalcolor-動作"></a>
### 動作

- 各呼び出しは現在位置を読み取ります。同じレコードの一致したテキストとフィールドの場合は、最初に Journal(インデックス)、次に GetFoundedText/Line* となります。 Null 値は実際のデータである可能性があります。

<a name="entry-api-uo-getjournalcolor-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getjournalcolor-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetJournalColor(0);
UO.Print("GetJournalColor: " + Convert.ToString(result));
```

<a name="entry-api-uo-getjournalcolor-1新しいレコードフィールド---ダイレクトスクリプト"></a>
#### 1。新しいレコードフィールド - ダイレクトスクリプト

**引数と実行の流れ：**

- 0 は新しい行のインデックスです。バッファの存在がチェックされます。
- string - UO hue を 0x0044 として。インデックス 0x0000 が間違っている場合。ここはRGBではありません。

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.GetJournalColor(0);
    UO.Print(Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getjournalcolor-2前のレコードフィールド---スクリプト関数"></a>
#### 2。前のレコードフィールド - スクリプト関数

**引数と実行の流れ：**

- 1 は前の行であり、serial=1 ではありません。
- 検索で選択されたエントリGetFoundedText/Line*は変更されません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var value = UO.GetJournalColor(1);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getjournalcolor-3次のアクションの前に値を保存---スクリプト-クラス"></a>
#### 3。次のアクションの前に値を保存 - スクリプト クラス

**引数と実行の流れ：**

- value は呼び出し時にフィールドをコピーします。待機しても変数は更新されません。
- 現在の行 0 を再度読み取るには、コマンドを再度呼び出します。これはすでに別のエントリである可能性があります。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var value = UO.GetJournalColor(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getjournalcolor-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getjournalcolor-uogetjournalcolorindex--uogetjournalcolorinteger"></a>
#### `UO.GetJournalColor(index)` — `UO.GetJournalColor(Integer)`

**引数:** `index` (Integer)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.JournalColor`](JA-Runtime-Helpers-8#helper-83a282b59164d61f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalColor`](JA-Runtime-Helpers-D#helper-d9a8be7a6f1f9354): `bridge.JournalColor(index)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string JournalColor(int index) => bridge.JournalColor(index);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getjournalserial"></a>

[Українська](UO-Commands-12#entry-api-uo-getjournalserial) · [Русский](RU-UO-Commands-13#entry-api-uo-getjournalserial) · [English](EN-UO-Commands-10#entry-api-uo-getjournalserial) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getjournalserial) · [Français](FR-UO-Commands-11#entry-api-uo-getjournalserial) · [Italiano](IT-UO-Commands-10#entry-api-uo-getjournalserial) · [Español](ES-UO-Commands-10#entry-api-uo-getjournalserial) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getjournalserial) · [日本語](JA-UO-Commands-11#entry-api-uo-getjournalserial) · [한국어](KO-UO-Commands-11#entry-api-uo-getjournalserial)

<a name="entry-api-uo-getjournalserial-uogetjournalserial"></a>
## UO.GetJournalSerial

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getjournalserial-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.GetJournalSerial(object? index);
```

選択したエントリを変更せずに、現在のインデックスにある行の serial フィールドを読み取ります。

<a name="entry-api-uo-getjournalserial-引数"></a>
### 引数

- `index` - 必須 int - 現在のインデックス: 0 は最新の行を意味し、1 - 前の行を意味します。インデックスはメッセージが到着するとシフトされます。これは、パターンの serial や ID の変形ではなく、InJournal の陽性結果でもありません。

<a name="entry-api-uo-getjournalserial-戻り値"></a>
### 戻り値

string - serial は 0x00001234 として作成されます。インデックス 0x00000000 が間違っている場合。

<a name="entry-api-uo-getjournalserial-動作"></a>
### 動作

- 各呼び出しは現在位置を読み取ります。同じレコードの一致したテキストとフィールドの場合は、最初に Journal(インデックス)、次に GetFoundedText/Line* となります。 Null 値は実際のデータである可能性があります。

<a name="entry-api-uo-getjournalserial-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getjournalserial-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetJournalSerial(0);
UO.Print("GetJournalSerial: " + Convert.ToString(result));
```

<a name="entry-api-uo-getjournalserial-1新しいレコードフィールド---ダイレクトスクリプト"></a>
#### 1。新しいレコードフィールド - ダイレクトスクリプト

**引数と実行の流れ：**

- 0 は新しい行のインデックスです。バッファの存在がチェックされます。
- string - serial は 0x00001234 として作成されます。インデックス 0x00000000 が間違っている場合。

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.GetJournalSerial(0);
    UO.Print(Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getjournalserial-2前のレコードフィールド---スクリプト関数"></a>
#### 2。前のレコードフィールド - スクリプト関数

**引数と実行の流れ：**

- 1 は前の行であり、serial=1 ではありません。
- 検索で選択されたエントリGetFoundedText/Line*は変更されません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var value = UO.GetJournalSerial(1);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getjournalserial-3次のアクションの前に値を保存---スクリプト-クラス"></a>
#### 3。次のアクションの前に値を保存 - スクリプト クラス

**引数と実行の流れ：**

- value は呼び出し時にフィールドをコピーします。待機しても変数は更新されません。
- 現在の行 0 を再度読み取るには、コマンドを再度呼び出します。これはすでに別のエントリである可能性があります。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var value = UO.GetJournalSerial(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getjournalserial-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getjournalserial-uogetjournalserialindex--uogetjournalserialinteger"></a>
#### `UO.GetJournalSerial(index)` — `UO.GetJournalSerial(Integer)`

**引数:** `index` (Integer)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.JournalSerial`](JA-Runtime-Helpers-1#helper-14f838d465e5408e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalSerial`](JA-Runtime-Helpers-D#helper-d1c5e4d2e9f5248f): `bridge.JournalSerial(index)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string JournalSerial(int index) => bridge.JournalSerial(index);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getlandtileat"></a>

[Українська](UO-Commands-13#entry-api-uo-getlandtileat) · [Русский](RU-UO-Commands-13#entry-api-uo-getlandtileat) · [English](EN-UO-Commands-10#entry-api-uo-getlandtileat) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getlandtileat) · [Français](FR-UO-Commands-11#entry-api-uo-getlandtileat) · [Italiano](IT-UO-Commands-10#entry-api-uo-getlandtileat) · [Español](ES-UO-Commands-10#entry-api-uo-getlandtileat) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getlandtileat) · [日本語](JA-UO-Commands-11#entry-api-uo-getlandtileat) · [한국어](KO-UO-Commands-11#entry-api-uo-getlandtileat)

<a name="entry-api-uo-getlandtileat-uogetlandtileat"></a>
## UO.GetLandTileAt

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getlandtileat-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetLandTileAt(object? x, object? y);
dynamic UO.GetLandTileAt(object? x, object? y, object? map);
```

選択したセルの拡張土地レコードを返します。

<a name="entry-api-uo-getlandtileat-引数"></a>
### 引数

- `x` — 現在ロードされているマップの X セル。ガンプ内の位置ではなく、世界座標。
- `y` — 現在ロードされているマップの Y セル。ガンプ内の位置ではなく、世界座標。
- `map` — カード番号。この引数が選択したフォームに存在しない場合は、現在のマップが使用されます。実際のクライアントは、現在ロードされているマップからタイルを読み取るだけです。

<a name="entry-api-uo-getlandtileat-戻り値"></a>
### 戻り値

1 つのレコードの 11 フィールドの配列。インデックスは 0 で始まります:

- `[0] kind` — string: 「ランド」、「静的」、または「object」。
- `[1] serial` - int: serial 動的アイテム。陸上/静的の場合は 0 です。
- `[2] graphic` - int: type グラフィックス。
- `[3] x`、`[4] y` - int: セルの世界座標。
- `[5] z` - int: ワールドのベースの高さ。
- `[6] hue` - int: 地面 0 に近い色。
- `[7] flags` - int: タイルデータ フラグの下位 32 ビット。
- `[8] name` - string: タイルデータからの名前。
- `[9] layer` - int: タイルデータからの機器のレイヤー、地面 0 の近く。静的インデックスではありません。
- `[10] height` - int: タイルデータからの高さ graphic、地面 0 付近。座標Zではありません。

空の配列 `[]` は、エントリがない、またはアクセスできないカード/セルを意味します。 GetStaticTileAt の場合、負のインデックスまたは大きすぎるインデックスは `[]` も生成します。インデックス オーバーフローでは、他の人のエントリは選択されません。

<a name="entry-api-uo-getlandtileat-動作"></a>
### 動作

- データは現在ロードされているマップを参照します。別のカードまたは到達不能なセルがあると、空の配列になります。直接タイル クエリでは、さらにマップの不一致が報告される場合があります。 GetWorldCell と GetWorldTilesArray は、そのようなメッセージを表示せずに、すぐに空の配列を返します。
- 配列インデックスは 0 で始まります。フィールドを読み取る前に、ArrayLength を確認してください。 Z は世界高度を表します。 Layer はタイルデータからの機器プロパティ、index はセル エントリのシリアル番号です。

<a name="entry-api-uo-getlandtileat-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getlandtileat-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetLandTileAt(UO.GetX(), UO.GetY());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getlandtileat-1-typez-とレイヤーを個別に読み取る---直接スクリプト"></a>
#### 1。 type、Z とレイヤーを個別に読み取る - 直接スクリプト

**引数と実行の流れ：**

- x/y — 文字の位置。カードが下げられ、自動的に選択されます。 GetStaticTileAtの場合、index=0は最初のエントリを意味します。
- フィールド [2]、[5]、[9] は異なる意味を持っています。 11 の長さを確認した後、すべて読み取り専用になります。

```csharp
var tile = UO.GetLandTileAt(UO.GetX(), UO.GetY());
if (Truth(ArrayLength(tile) == 11))
{
    UO.Print("Type: " + Convert.ToString(tile[2]));
    UO.Print("World Z: " + Convert.ToString(tile[5]));
    UO.Print("Equipment layer: " + Convert.ToString(tile[9]));
}
else
{
    UO.Print("Tile is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getlandtileat-2名前と身長を取得-graphic---スクリプト関数"></a>
#### 2。名前と身長を取得 graphic - スクリプト関数

**引数と実行の流れ：**

- 同じ座標が使用されます。 GetStaticTileAt はインデックス=0 を読み取ります。
- tile[8] は名前文字列、tile[10] は Z ベースではなく、タイルデータからの高さの寸法です。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tile = UO.GetLandTileAt(UO.GetX(), UO.GetY());
    if (Truth(ArrayLength(tile) == 11))
    {
        UO.Print(tile[8]);
        UO.Print("Graphic height: " + Convert.ToString(tile[10]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getlandtileat-3-typeと座標によるターゲットの準備---シナリオクラス"></a>
#### 3。 typeと座標によるターゲットの準備 - シナリオクラス

**引数と実行の流れ：**

- WaitTargetTile は、2…5 フィールドから graphic、x、y、z を受け取ります。
- これは次のターゲットへの準備にすぎません。この例では、ツールや呪文はトリガーされません。静的な値の serial=0 をアイテムの ID として渡すことはできません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var tile = UO.GetLandTileAt(UO.GetX(), UO.GetY());
        if (Truth(ArrayLength(tile) == 11))
        {
            UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5]);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getlandtileat-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getlandtileat-uogetlandtileatx-y--uogetlandtileatanyany"></a>
#### `UO.GetLandTileAt(x, y)` — `UO.GetLandTileAt(Any,Any)`

**引数:** `x` (Any), `y` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetLandTileAt`](JA-Runtime-Helpers-6#helper-64a8627a832abeb4).
- [`InjectionScript.Runtime.InjectionApiUO.GetLandTileAt`](JA-Runtime-Helpers-A#helper-aacb1df14a10e80c): `GetLandTileAt(x, y, new InjectionValue(bridge.WorldNumber))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](JA-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetLandTileAt(InjectionValue x, InjectionValue y)

            => GetLandTileAt(x, y, new InjectionValue(bridge.WorldNumber));
```

<a name="entry-api-uo-getlandtileat-uogetlandtileatx-y-map--uogetlandtileatanyanyany"></a>
#### `UO.GetLandTileAt(x, y, map)` — `UO.GetLandTileAt(Any,Any,Any)`

**引数:** `x` (Any), `y` (Any), `map` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetLandTileAt`](JA-Runtime-Helpers-A#helper-aacb1df14a10e80c).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile`](JA-Runtime-Helpers-C#helper-cf7e778e683274b1): `bridge.GetLandscapeTile(cellX, cellY, world)`.
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldTileRecord`](JA-Runtime-Helpers-3#helper-326cd9f5f9963fb3): `BuildWorldTileRecord("land", 0, land[0], cellX, cellY, land[1], 0, 0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetLandTileAt(InjectionValue x, InjectionValue y, InjectionValue map)

        {

            int cellX = NumberConversions.ToInt(x);

            int cellY = NumberConversions.ToInt(y);

            int world = NumberConversions.ToInt(map);

            int[] land = bridge.GetLandscapeTile(cellX, cellY, world) ?? Array.Empty<int>();

            return land.Length >= 2

                ? BuildWorldTileRecord("land", 0, land[0], cellX, cellY, land[1], 0, 0)

                : new InjectionValue(Array.Empty<InjectionValue>());

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getlandtiledata"></a>

[Українська](UO-Commands-13#entry-api-uo-getlandtiledata) · [Русский](RU-UO-Commands-13#entry-api-uo-getlandtiledata) · [English](EN-UO-Commands-10#entry-api-uo-getlandtiledata) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getlandtiledata) · [Français](FR-UO-Commands-11#entry-api-uo-getlandtiledata) · [Italiano](IT-UO-Commands-10#entry-api-uo-getlandtiledata) · [Español](ES-UO-Commands-11#entry-api-uo-getlandtiledata) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getlandtiledata) · [日本語](JA-UO-Commands-11#entry-api-uo-getlandtiledata) · [한국어](KO-UO-Commands-11#entry-api-uo-getlandtiledata)

<a name="entry-api-uo-getlandtiledata-uogetlandtiledata"></a>
## UO.GetLandTileData

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getlandtiledata-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetLandTileData(object? tile);
```

タイルデータから拡張土地参照​​レコードを読み取ります。

<a name="entry-api-uo-getlandtiledata-引数"></a>
### 引数

- `tile` はグラフィック/type エントリであり、serial ではなく、セル内のインデックスでもありません。ランドテーブルはチーム名そのものによって選択されます。

<a name="entry-api-uo-getlandtiledata-戻り値"></a>
### 戻り値

有効な graphic の 7 フィールドの配列。名前 (string) を除くすべてのフィールド int:

- `[0] graphic` — graphic/type レコード。
- `[1] flags` — 下位の32 フラグビット。
- `[2] name` - タイルデータからの名前 (string)。
- `[3] texId` - ID 地面テクスチャ。
- `[4] wet` — ウェットが取り付けられている場合は 1、それ以外の場合は 0。
- `[5] impassable` — 通行できない場合は 1、通行できない場合は 0。
- `[6] noDiagonal` — noDiagonal の場合は 1、そうでない場合は 0。

無効な graphic の場合、参照プロパティはありません。短い配列 `[переданный graphic, 0, ""]` が返されます。プロパティを読む前に全長を確認してください。これは Pascal レコードやオブジェクトのリストではありません。

<a name="entry-api-uo-getlandtiledata-動作"></a>
### 動作

- このコマンドはタイルデータを読み取り、ワールド内にその graphic を持つアイテムを必要としません。フラグはリソースを説明します。この結果は、完全なルート チェックに代わるものではありません。

<a name="entry-api-uo-getlandtiledata-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getlandtiledata-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetLandTileData(0x0003);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getlandtiledata-1エントリ名の読み取り---直接スクリプト"></a>
#### 1。エントリ名の読み取り - 直接スクリプト

**引数と実行の流れ：**

- タイルは、選択したテーブルの数値 graphic です。
- data[2]には名前が含まれます。長さチェックにより、完全なエントリと無効な graphic の短いエントリが分離されます。

```csharp
var data = UO.GetLandTileData(0x0003);
if (Truth(ArrayLength(data) == 7))
{
    UO.Print(data[2]);
}
else
{
    UO.Print("Tiledata entry is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getlandtiledata-2個々のブールフラグのチェック---スクリプト関数"></a>
#### 2。個々のブールフラグのチェック - スクリプト関数

**引数と実行の流れ：**

- data[5] は別の通過不可能なフィールドです: 1 (条件が満たされた)、0 (条件が満たされていない)。
- このチェックでは、セル内の他のオブジェクトやキャラクターの能力は考慮されません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var data = UO.GetLandTileData(0x0003);
    if (Truth(ArrayLength(data) == 7))
    {
        if (Truth(data[5]))
        {
            UO.Print("Impassable flag is set");
        }
        else
        {
            UO.Print("Impassable flag is not set");
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getlandtiledata-3-graphic-と一般フラグマスクを出力します---スクリプトクラス"></a>
#### 3。 graphic と一般フラグマスクを出力します - スクリプトクラス

**引数と実行の流れ：**

- data[0]は送信されたgraphicを繰り返し、data[1]は一般的なフラグマスクです。
- マスクには同時に複数のビットを含めることができます。その数値はserialではありません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var data = UO.GetLandTileData(0x0003);
        if (Truth(ArrayLength(data) == 7))
        {
            UO.Print("Graphic: " + Convert.ToString(data[0]));
            UO.Print("Flags: " + Convert.ToString(data[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getlandtiledata-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getlandtiledata-uogetlandtiledatatile--uogetlandtiledataany"></a>
#### `UO.GetLandTileData(tile)` — `UO.GetLandTileData(Any)`

**引数:** `tile` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-5#helper-5f176945d5e54cda).
- [`InjectionScript.Runtime.InjectionApiUO.BuildTileData`](JA-Runtime-Helpers-A#helper-aead358980b7fa11): `BuildTileData(0, Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getlandtiledata":

                    return BuildTileData(0, Arg(0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getlandtilesarray"></a>

[Українська](UO-Commands-13#entry-api-uo-getlandtilesarray) · [Русский](RU-UO-Commands-13#entry-api-uo-getlandtilesarray) · [English](EN-UO-Commands-10#entry-api-uo-getlandtilesarray) · [Deutsch](DE-UO-Commands-11#entry-api-uo-getlandtilesarray) · [Français](FR-UO-Commands-11#entry-api-uo-getlandtilesarray) · [Italiano](IT-UO-Commands-10#entry-api-uo-getlandtilesarray) · [Español](ES-UO-Commands-11#entry-api-uo-getlandtilesarray) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getlandtilesarray) · [日本語](JA-UO-Commands-11#entry-api-uo-getlandtilesarray) · [한국어](KO-UO-Commands-11#entry-api-uo-getlandtilesarray)

<a name="entry-api-uo-getlandtilesarray-uogetlandtilesarray"></a>
## UO.GetLandTilesArray

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getlandtilesarray-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetLandTilesArray(object? xmin, object? ymin, object? xmax, object? ymax, object? worldNum, object? tileType);
```

長方形内のgraphic/typeにある土地タイルを検索します。

<a name="entry-api-uo-getlandtilesarray-引数"></a>
### 引数

- `xmin` — 2 つの角度の世界座標。 0..65535。再配置された角度は正規化されます。面積は 1 000 000 細胞以下。境界が無効であると、マップが読み取られる前にスクリプト エラーが発生します。
- `ymin` — 2 つの角度の世界座標。 0..65535。再配置された角度は正規化されます。面積は 1 000 000 細胞以下。境界が無効であると、マップが読み取られる前にスクリプト エラーが発生します。
- `xmax` — 2 つの角度の世界座標。 0..65535。再配置された角度は正規化されます。面積は 1 000 000 細胞以下。境界が無効であると、マップが読み取られる前にスクリプト エラーが発生します。
- `ymax` — 2 つの角度の世界座標。 0..65535。再配置された角度は正規化されます。面積は 1 000 000 細胞以下。境界が無効であると、マップが読み取られる前にスクリプト エラーが発生します。
- `worldNum` — マップ/ファセット 0..255; UO.WorldNum() を使用してください。別のマップでは空の配列が得られます。マップがチャンク間で変更される場合、部分的な結果は破棄されます。
- `tileType` - 1 つの graphic/type タイル、通常は 0..65535;これはserialではありません。 0 は正確な graphic 0 であり、-1 は type を意味しません。 type が一致しない場合、結果は空白になります。

<a name="entry-api-uo-getlandtilesarray-戻り値"></a>
### 戻り値

Array of entries [graphic, X, Y, Z];すべてのフィールドは int です。 graphic — type of earth, Z — its base.一致するものはありません: 空の配列。数量は ArrayLength(結果) であり、結果そのものではありません。 The indices start with 0. This is not a bool, serial or Pascal record; there is no seventh output parameter.

<a name="entry-api-uo-getlandtilesarray-動作"></a>
### 動作

- ローカルデータが読み取られます。検索では FindItem/FindCount は変更されず、移動、ターゲット、またはネットワーク コマンドは実行されません。
- 順序: X の昇順、X - Y 以内の昇順。 1 つのセルの記録にはブリッジの順序が保存されます。距離や高さによって並べ替えられることはありません。
- 検索は、約 1 ミリ秒のソフト バジェットで、最大 32 セルのチャンクで処理されます。キャンセルはサービングの間にチェックされます。複雑なセルまたはコールドリードは予算を超える可能性があります。広い領域を分割することをお勧めします。読んでいる間に世界が変わるかもしれません。

<a name="entry-api-uo-getlandtilesarray-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getlandtilesarray-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetLandTilesArray(UO.GetX(), UO.GetY(), UO.GetX() + 2, UO.GetY() + 2, UO.WorldNum(), 0x0003);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getlandtilesarray-1文字の近くを検索---直接スクリプト"></a>
#### 1。文字の近くを検索 - 直接スクリプト

**引数と実行の流れ：**

- x/y — 位置 self、地図 — 現在の地図。領域3×3には境界が含まれます。 Ex では 2 つの type が送信され、通常の形式では 1 つになります。リソースに合わせてサンプルを変更します。これは ID オブジェクトではなく、graphic です。

```csharp
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetLandTilesArray(x, y, x + 2, y + 2, map, 0x0003);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getlandtilesarray-2再配置された角度とすべてのフィールドの出力---スクリプト関数"></a>
#### 2。再配置された角度とすべてのフィールドの出力 - スクリプト関数

**引数と実行の流れ：**

- 領域2×2は、大きい角度から小さい角度に移動されます。アルゴリズム自体が境界を正規化します。行 - 1 つのレコード。 PrintTile は全体が宣言されており、数値のみをフォーマットし、何も移動しません。 graphic - type、x/y - 座標、z - 高さ、hue - 色。土地の場合、条件付き hue=0 が渡されます。土地レコードにはカラー フィールドがありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetLandTilesArray(x + 1, y + 1, x, y, map, 0x0003);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], 0);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getlandtilesarray-3再試行制限付きの再ポーリング---スクリプト-クラス"></a>
#### 3。再試行制限付きの再ポーリング - スクリプト クラス

**引数と実行の流れ：**

- 1 つのセルに対する検索は 3 回までです。試行間 WaitAsync(250)。呼び出しごとに新しい結果が作成されます。長さがゼロであることは、オブジェクトがサーバーから永久に欠落しているのではなく、一致するものが存在しないことを意味します。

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
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetLandTilesArray(x, y, x, y, map, 0x0003);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getlandtilesarray-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getlandtilesarray-uogetlandtilesarrayxmin-ymin-xmax-ymax-worldnum-tiletype--uogetlandtilesarrayanyanyanyanyanyany"></a>
#### `UO.GetLandTilesArray(xmin, ymin, xmax, ymax, worldNum, tileType)` — `UO.GetLandTilesArray(Any,Any,Any,Any,Any,Any)`

**引数:** `xmin` (Any), `ymin` (Any), `xmax` (Any), `ymax` (Any), `worldNum` (Any), `tileType` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-0#helper-06d02ec5b669d141).
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](JA-Runtime-Helpers-F#helper-fdd414f5fdb81c43): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getlandtilesarray":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, false);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


