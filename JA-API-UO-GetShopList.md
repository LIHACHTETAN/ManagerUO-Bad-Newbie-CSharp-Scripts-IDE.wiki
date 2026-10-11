[Українська](API-UO-GetShopList) · [Русский](RU-API-UO-GetShopList) · [English](EN-API-UO-GetShopList) · [Deutsch](DE-API-UO-GetShopList) · [Français](FR-API-UO-GetShopList) · [Italiano](IT-API-UO-GetShopList) · [Español](ES-API-UO-GetShopList) · [繁體中文](ZH-TW-API-UO-GetShopList) · [日本語](JA-API-UO-GetShopList) · [한국어](KO-API-UO-GetShopList)

# UO.GetShopList

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetShopList();
```

NPC 販売者の最後のアクティブなオファーの製品を読み取ります。購入または販売する前に、種類、数量、価格を確認できます。

## 引数

パラメータはありません。

## 戻り値

string の配列 — 文字列の配列、0 からのインデックス。各行: serial|graphic|hue|金額|価格|名前。シリアル - ID 特定の位置、graphic - タイプ、hue - 色。最初の 3 つのフィールドは 0x 形式で書き込まれます。金額 — 利用可能な単位からウィンドウ内のドラフトを引いたもの、価格 — 1 単位の価格、名前 — 名前。これは、serial リストでも、bool リストでもありません。オファーがない場合、配列は空になります。名前には | を含めることができます。最初の 5 つの区切り文字はフィールドを定義し、残りは名前です。

## 動作

- まず、通常のゲームアクションとして、目的の NPC から売買を開始し、サーバーがオファーするのを待ちます。これらのチーム自体は売り手を探したり、取引を開いたり、個人ベンダーの価格を設定したり、チェスト間でアイテムを転送したりすることはありません。販売者のID はパラメータとして渡されません。複数のオファーの場合、最後のオファーが使用されます。
- マネージャーでは、オファーはゲーム セッションに保存されます。グラフィカル クライアントを閉じると提案とドラフトが保存され、開くとウィンドウが復元されます。ストア自体を閉じる、応答する、サーバーを閉じる、または接続を切断すると、オファーは削除されます。自動購入/自動販売 Bad Newbie はスクリプトの前に処理できます。
- 読み取りではサーバーにリクエストは送信されません。これはすでに受け取った供給のスナップショットであり、NPC の現在の在庫を保証するものではありません。数量フィールドには、行/スタックの数ではなく、単位が反映されます。 ArrayLength(行) は位置をカウントします。ここでの価格は GetShopList となります。 SendShopReplyは価格を受け入れません。
- 明示的なリストはドラフトを置き換えるものであり、ドラフトには追加されません。 1 つの serial を繰り返すと数量が加算されます。合計は、オファー内の商品の合計数量によって制限されます。不明な serial、数量が正しくないか、正ではない場合、送信する前に応答全体が拒否され、オファーが保存されます。文がない場合、SendShopReply はエラーを報告します。 「0」行は元に戻すコマンドではありません。使用 ""。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。最初の位置を解析 - 直接スクリプト

**引数と実行の流れ：**

- GetWord は、0 のインデックスを使用します: 0 - serial、1 - graphic、2 - hue、3 - 数量、4 - 価格。 rows[0] の前に配列の長さがチェックされます。

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var serial = ReadField(rows[0], 0, "|");
var itemType = ReadField(rows[0], 1, "|");
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
var price = Convert.ToDouble(ReadField(rows[0], 4, "|"));
UO.Print(serial + " / " + itemType + " / " + Convert.ToString(amount) + " / " + Convert.ToString(price));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

### 2。制限価格で最大 10 個の包帯を購入 - スクリプト機能

**引数と実行の流れ：**

- プレオープン購入オファーのみ。 0x0E21 — 包帯、5 — 最大単価、10 — 必要な数量。最初の適切な位置が取られます。文から正確な serial が読み取られます。コード自体は購入を開始しません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= 5) && Truth(amount > 0))
            {
                if (Truth(amount > 10))
                {
                    amount = 10;
                }

                UO.SendShopReply(ReadField(row, 0, "|") + ":" + Convert.ToString(amount));
                return null;
            }
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReadField(object? row, int index, string separator)
{
    string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
    return index >= 0 && index < fields.Length ? fields[index] : "";
}
```

### 3。選択したタイプの利用可能な在庫を計算します - シナリオ クラス

**引数と実行の流れ：**

- 補助関数は完全に指定されており、指定されたタイプのすべての位置の量フィールドを合計します。句が空の場合は、0 を返します。これは利用可能なユニットの数であり、キャラクターの動物やアイテムの数ではありません。

## Shop リスト / 売買リスト

[Shop リスト / 売買リスト](JA-Shop-Lists)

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
        var available = CountOfferedType("0x0E21");
        if (Truth(available < 10))
        {
            UO.Print("Bandage stock below 10: " + Convert.ToString(available));
        }

        return null;
    }

    dynamic CountOfferedType(dynamic itemType)
    {
        var total = 0;
        var rows = UO.GetShopList();
        for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
        {
            if (Truth(ReadField(rows[i], 1, "|") == itemType))
            {
                total = total + Convert.ToInt32(ReadField(rows[i], 3, "|"));
            }
        }

        return total;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    string ReadField(object? row, int index, string separator)
    {
        string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
        return index >= 0 && index < fields.Length ? fields[index] : "";
    }
}
```
