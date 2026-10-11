[Українська](API-UO-GetWord) · [Русский](RU-API-UO-GetWord) · [English](EN-API-UO-GetWord) · [Deutsch](DE-API-UO-GetWord) · [Français](FR-API-UO-GetWord) · [Italiano](IT-API-UO-GetWord) · [Español](ES-API-UO-GetWord) · [繁體中文](ZH-TW-API-UO-GetWord) · [日本語](JA-API-UO-GetWord) · [한국어](KO-API-UO-GetWord)

# UO.GetWord

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
string UO.GetWord(object? arg0, object? arg1);
string UO.GetWord(object? arg0, object? arg1, object? arg2);
```

テキストから単一の単語またはフィールドを取得します。座標、優先順位のリスト、または保存されたスクリプト設定を解析するのに役立ちます。

## 引数

- `value` — ソース文字列。この関数は、送信されたテキストを正確に解析します。雑誌、ファイル、機器、またはワールドを独自に読み取ることはありません。
- `wordIndex` — 0 の単語のインデックス全体: 0 が最初、1 が 2 番目です。負のインデックスと単語数以上のインデックスは空の文字列を返します。
- `delimiter` — オプションの区切り文字。これを使用しない場合、"" または単一のスペース " " を使用すると、テキストはタブや改行を含む Unicode 空白文字によって分割されます。もう 1 つの区切り文字は、シーケンス全体を正確に表します。「::」は、すべてのコロンではなく、連続する 2 つのコロンを意味します。空の部分は破棄されます。空でない部分はトリミングされません。

## 戻り値

string — 選択された空でない部分、またはインデックスがない場合は ""。これはテキストであり、ID、type、または数値ではありません。数値の場合は、IsNumeric を個別に確認し、値を変換します。

## 動作

- パッケージやゲームアクションなしでローカルで動作します。 GetWord と UO.GetWord は同じハンドラーを呼び出します。 GetWordCount、UO.GetWordCountも同様です。呼び出しごとにテキスト全体が再分割されます。ループ内で、事前に数量を保存します。大規模な繰り返し解析の場合は、すでに解析されたフィールドを配列に格納することをお勧めします。これは CSV パーサーではありません。引用符は区切り文字を保護せず、空の列は失われます。
- GetWord · GetWordCount · IsNumeric

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 UO.GetWord - 1 - 直接スクリプト

**引数と実行の流れ：**

- ReadX は文字列「move 1445 1690」を受け取ります。 3 つの単語をテストし、名前を移動します。インデックス 1 は X を選択します。 IsNumeric はテキストをチェックし、変換します。 ToInt32 は 1445 を返します。これはセットアップの内訳にすぎません。キャラクターは動きません。形式が間違っている場合は、-1 が返されます。
- ReadX では、Convert.ToInt32 の前に、範囲 0..65535 の X 全体も必要です。 NaN、無限大、分数の X は拒否されます。 Y はここではテストされていません。

```csharp
return ReadX("move   1445 1690");

dynamic ReadX(dynamic text)
{
    if (Truth(UO.GetWordCount(text) != 3))
    {
        return -1;
    }
    if (Truth(UO.GetWord(text, 0) != "move"))
    {
        return -1;
    }
    var xText = UO.GetWord(text, 1);
    if (!(Truth(IsNumeric(xText))))
    {
        return -1;
    }
    var x = Convert.ToDouble(xText);
    if (Truth(Convert.ToString(x) == "NaN") || Truth(x < 0) || Truth(x > 65535))
    {
        return -1;
    }
    if (Truth(x != Math.Truncate(x)))
    {
        return -1;
    }
    return Convert.ToInt32(x);
}

bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。 UO.GetWord — 2 — スクリプト関数

**引数と実行の流れ：**

- PriorityAt はリスト「mage||tank|archer|」を取得します。インデックス=1。区切り文字 |空の要素を破棄するため、結果はタンクになります。名前は任意です。ここでは、ClassMask の登録や服装のチェックは行われません。数えたり選択したりするときは、同じ除算ルールを使用します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return PriorityAt("mage||tank|archer|", 1);
    return null;
}

dynamic PriorityAt(dynamic names, dynamic index)
{
    return UO.GetWord(names, index, "|");
}
```

### 3。 UO.GetWord - 3 - シナリオクラス

**引数と実行の流れ：**

- ReadPlace は、「Britain::Bank:west」を正確な区切り文字 :: で分割します。インデックス 1 は、内側の単一コロンを残して Bank:west を返します。空ではない部分がちょうど 2 つない場合、ヘルパーは "" を返します。パーツの周囲のスペースは保持されます。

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
        return ReadPlace("Britain::Bank:west");
        return null;
    }

    dynamic ReadPlace(dynamic text)
    {
        if (Truth(UO.GetWordCount(text, "::") != 2))
        {
            return "";
        }

        return UO.GetWord(text, 1, "::");
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
