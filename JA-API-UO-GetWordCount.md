[Українська](API-UO-GetWordCount) · [Русский](RU-API-UO-GetWordCount) · [English](EN-API-UO-GetWordCount) · [Deutsch](DE-API-UO-GetWordCount) · [Français](FR-API-UO-GetWordCount) · [Italiano](IT-API-UO-GetWordCount) · [Español](ES-API-UO-GetWordCount) · [繁體中文](ZH-TW-API-UO-GetWordCount) · [日本語](JA-API-UO-GetWordCount) · [한국어](KO-API-UO-GetWordCount)

# UO.GetWordCount

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.GetWordCount(object? arg0);
int UO.GetWordCount(object? arg0, object? arg1);
```

空ではないテキストフィールドをカウントします。解析する前に座標の数を確認し、リストの列挙の境界を決定できます。

## 引数

- `value` — ソース文字列。この関数は、送信されたテキストを正確に解析します。雑誌、ファイル、機器、またはワールドを独自に読み取ることはありません。
- `delimiter` — オプションの区切り文字。これを使用しない場合、"" または単一のスペース " " を使用すると、テキストはタブや改行を含む Unicode 空白文字によって分割されます。もう 1 つの区切り文字は、シーケンス全体を正確に表します。「::」は、すべてのコロンではなく、連続する 2 つのコロンを意味します。空の部分は破棄されます。空でない部分はトリミングされません。

## 戻り値

int — 空ではないパーツの数。空の文字列と区切り文字のみの文字列は 0 となります。これはカウンターであり、bool ではありません。2 も有効な結果です。カウント > 0 または必要な正確な数量を確認してください。

## 動作

- パッケージやゲームアクションなしでローカルで動作します。 GetWord と UO.GetWord は同じハンドラーを呼び出します。 GetWordCount、UO.GetWordCountも同様です。呼び出しごとにテキスト全体が再分割されます。ループ内で、事前に数量を保存します。大規模な繰り返し解析の場合は、すでに解析されたフィールドを配列に格納することをお勧めします。これは CSV パーサーではありません。引用符は区切り文字を保護せず、空の列は失われます。
- GetWord · GetWordCount · IsNumeric

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 UO.GetWordCount - 1 - 直接スクリプト

**引数と実行の流れ：**

- HasPoint は「1445 1690 0」を受け入れます。それぞれに正確に 3 つの単語と数値テキストが必要で、その場合は 1 を返します。それ以外の場合は0。これは形式のチェックのみであり、地図の有効性、座標境界、通行可能性を確認するものではありません。ここで、GetWordCount は 3 を返し、bool はヘルパーを返します。
- HasPoint はさらに、NaN と無限大を拒否します。これは、IsNumeric 自体が受け入れることができます。小数の有限数は許可されます。移動前に、ゲーム全体の座標を別途チェックする必要があります。

```csharp
return HasPoint("1445 1690 0");

dynamic HasPoint(dynamic text)
{
    if (Truth(UO.GetWordCount(text) != 3))
    {
        return 0;
    }
    var i = 0;
    while (Truth(i < 3))
    {
        if (!(Truth(IsNumeric(UO.GetWord(text, i)))))
        {
            return 0;
        }
        var value = Convert.ToString(Convert.ToDouble(UO.GetWord(text, i)));
        if (Truth(value == "NaN") || Truth(value == "Infinity") || Truth(value == "-Infinity"))
        {
            return 0;
        }
        i = i + 1;
    }
    return 1;
}

bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。 UO.GetWordCount — 2 — スクリプト関数

**引数と実行の流れ：**

- JoinPriorities は「メイジ||タンク|アーチャー|」を取得します。 3 つの空でない要素を 1 回カウントし、インデックス 0..2 を反復処理して、「mage > Tank > Archer」を返します。始まり、終わり、そして繰り返し |別の優先順位を作成しないでください。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return JoinPriorities("mage||tank|archer|");
    return null;
}

dynamic JoinPriorities(dynamic names)
{
    var count = UO.GetWordCount(names, "|");
    var i = 0;
    var result = "";
    while (Truth(i < count))
    {
        if (Truth(i > 0))
        {
            result = result + " > ";
        }

        result = result + UO.GetWord(names, i, "|");
        i = i + 1;
    }

    return result;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。 UO.GetWordCount - 3 - シナリオクラス

**引数と実行の流れ：**

- CountPlaces は「英国::銀行:西::」を取得します。 :: 区切り文字によって 2 つのフィールドが指定され、末尾の空のフィールドが削除されます。結果は 2 です。シングル: Bank:west 内でテキストが分割されません。これはクライアントからの都市のリストではなく、セットアップ形式の例です。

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
        return CountPlaces("Britain::Bank:west::");
        return null;
    }

    dynamic CountPlaces(dynamic text)
    {
        return UO.GetWordCount(text, "::");
    }
}
```
