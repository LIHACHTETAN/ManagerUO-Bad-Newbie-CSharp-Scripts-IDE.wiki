[Українська](API-UO-GetTooltipRec) · [Русский](RU-API-UO-GetTooltipRec) · [English](EN-API-UO-GetTooltipRec) · [Deutsch](DE-API-UO-GetTooltipRec) · [Français](FR-API-UO-GetTooltipRec) · [Italiano](IT-API-UO-GetTooltipRec) · [Español](ES-API-UO-GetTooltipRec) · [繁體中文](ZH-TW-API-UO-GetTooltipRec) · [日本語](JA-API-UO-GetTooltipRec) · [한국어](KO-API-UO-GetTooltipRec)

# UO.GetTooltipRec

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetTooltipRec(object? arg0);
```

構造化プロパティ: cliloc ID および各エントリのパラメータ OPL を読み取ります。

## 引数

- `ObjID` — type や cliloc ではなく、serial/ID オブジェクトが必須です。 int、10 進数/16 進数の文字列、self、backpack、lasttarget、finditem、または名前 AddObject を受け入れます。 0 はオブジェクトがないことを意味します。

## 戻り値

Array<Array> は、プロパティ行の単一のスナップショットです。各行は [clilocID:int,parameters:Array<string>] と等しくなります。 rows[i][0] はローカライズされたメッセージの番号、rows[i][1] はパラメータの配列です。 ArrayLength(行) — プロパティの数。 ArrayLength(パラメータ) — 1 つのプロパティのパラメータの数。 ObjID=0、またはレコードを受信しない場合は空の配列。これは、ID 項目のリストや完成したテキストではありません。

## 動作

- キャッシュ エントリはすぐに返されます。 OPL が欠落している場合、プロパティは最大 120 ミリ秒待機してクエリされます。手順をキャンセルすると待機が中断されます。既知の空の OPL は期待を引き起こしません。
- 初期サービス タブは、ClilocLoader のようにスキップされます。空の内部パラメータは位置を保存します。 #番号は、後のローカライズのために文字列として保存されます。不明なパラメータは空の配列を生成します。
- 返された配列を変更しても、クライアントのキャッシュは変更されません。テキストには GetTooltip/GetCliloc を使用します。 1 行を翻訳するには - GetClilocByID(clilocID, パラメータ)。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。すべてのプロパティ番号を表示 - 直接スクリプト

**引数と実行の流れ：**

- ObjID=lasttarget — オブジェクト。 rows にはプロパティが含まれます。i は 0 のインデックスです。 row[0] は cliloc であり、serial ではありません。
- 空の配列ではループが失敗します。各レコードは 1 回処理されます。

```csharp
var rows = UO.GetTooltipRec("lasttarget");
var i = 0;
while (Truth(i < ArrayLength(rows)))
{
    var row = rows[i];
    UO.Print("Cliloc: " + Convert.ToString(row[0]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。各レコードをパラメータとともに翻訳する - スクリプト関数

**引数と実行の流れ：**

- GetClilocByID は、clilocID=row[0] および置換配列=row[1] を受け取ります。
- パラメータは順番に保持されます。パラメータの配列ではなく行全体を渡さないでください。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var rows = UO.GetTooltipRec("lasttarget");
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        var text = UO.GetClilocByID(row[0], row[1]);
        UO.Print(text);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。既知のプロパティの数値パラメータを取得する - スクリプト クラス

**引数と実行の流れ：**

- 募集 - ID プロパティの例;目的の cliloc に置き換えます。 args[0] は最初のパラメータで、最初は string です。
- Val の前に、パラメータの数と数値形式がチェックされます。パラメータにはテキストまたは #cliloc リンクを指定できます。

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
        var rows = UO.GetTooltipRec("lasttarget");
        var wanted = 1060401;
        var i = 0;
        while (Truth(i < ArrayLength(rows)))
        {
            var row = rows[i];
            var args = row[1];
            if (Truth(row[0] == wanted) && Truth(ArrayLength(args) > 0))
            {
                if (Truth(IsNumeric(args[0])))
                {
                    UO.Print("Value: " + Convert.ToString(Val(args[0])));
                }
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```
