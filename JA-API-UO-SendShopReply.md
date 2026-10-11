[Українська](API-UO-SendShopReply) · [Русский](RU-API-UO-SendShopReply) · [English](EN-API-UO-SendShopReply) · [Deutsch](DE-API-UO-SendShopReply) · [Français](FR-API-UO-SendShopReply) · [Italiano](IT-API-UO-SendShopReply) · [Español](ES-API-UO-SendShopReply) · [繁體中文](ZH-TW-API-UO-SendShopReply) · [日本語](JA-API-UO-SendShopReply) · [한국어](KO-API-UO-SendShopReply)

# UO.SendShopReply

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.SendShopReply(object? arg0);
```

NPC 販売者の最後のアクティブなオファーに製品選択を送信します。取引の方向性はオファーによって決まります。NPC から買うか、彼に売るかです。

## 引数

- `reply` — 文字列: "serial:数量";複数の位置は |, ; で区切られます。またはカンマ。 : の代わりに = と言いましょう。シリアル - GetShopList からの ID の位置、10 進数または 0x、graphic および ID セラーではありません。数量は、スタックの数ではなく、1 の正の整数です。それがなければ、1 が取られます。 「accept」は大文字と小文字を区別しません。「1」は下書きウィンドウを確認します。空の行を指定すると、空の応答でトランザクションがキャンセルされます。

## 戻り値

void - 戻り値はありません。true/false、金額、購入確認のいずれもありません。サーバーはトランザクションが有効かどうかを判断します。送信後、更新されたアイテム、ゴールド、またはサーバー メッセージを確認してください。

## 動作

- まず、通常のゲームアクションとして、目的の NPC から売買を開始し、サーバーがオファーするのを待ちます。これらのチーム自体は売り手を探したり、取引を開いたり、個人ベンダーの価格を設定したり、チェスト間でアイテムを転送したりすることはありません。販売者のID はパラメータとして渡されません。複数のオファーの場合、最後のオファーが使用されます。
- マネージャーでは、オファーはゲーム セッションに保存されます。グラフィカル クライアントを閉じると提案とドラフトが保存され、開くとウィンドウが復元されます。ストア自体を閉じる、応答する、サーバーを閉じる、または接続を切断すると、オファーは削除されます。自動購入/自動販売 Bad Newbie はスクリプトの前に処理できます。
- 読み取りではサーバーにリクエストは送信されません。これはすでに受け取った供給のスナップショットであり、NPC の現在の在庫を保証するものではありません。数量フィールドには、行/スタックの数ではなく、単位が反映されます。 ArrayLength(行) は位置をカウントします。ここでの価格は GetShopList となります。 SendShopReplyは価格を受け入れません。
- 明示的なリストはドラフトを置き換えるものであり、ドラフトには追加されません。 1 つの serial を繰り返すと数量が加算されます。合計は、オファー内の商品の合計数量によって制限されます。不明な serial、数量が正しくないか、正ではない場合、送信する前に応答全体が拒否され、オファーが保存されます。文がない場合、SendShopReply はエラーを報告します。 「0」行は元に戻すコマンドではありません。使用 ""。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。最初の位置のユニットを 3 つまで選択 - 直接スクリプト

**引数と実行の流れ：**

- 最大 3 の最初の位置のユニットが選択されます。 serialは皮膚が硬いわけではありません。購入オファーの場合は購入、販売オファーの場合は販売です。どのオファーを開いているかを確認してください。

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
if (Truth(amount > 3))
{
    amount = 3;
}
if (Truth(amount > 0))
{
    UO.SendShopReply(ReadField(rows[0], 0, "|") + ":" + Convert.ToString(amount));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

### 2。予算内で一度に 1 つの項目を選択 - スクリプト機能

**引数と実行の流れ：**

- 購入オファーのみ: 予算 30、タイプ 0x0E21。価格がプラスで残りの予算内にある場合、対象となる各アイテムから 1 つのユニットが選択されます。文字列は |; を使用して連結されます。 1 つの SendShopReply は選択範囲全体を送信します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    double budget = 30;
    var reply = "";
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= budget) && Truth(amount > 0))
            {
                if (Truth(reply != ""))
                {
                    reply = reply + "|";
                }

                reply = reply + ReadField(row, 0, "|") + ":1";
                budget = budget - price;
            }
        }
    }

    if (Truth(reply != ""))
    {
        UO.SendShopReply(reply);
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

### 3。ウィンドウドラフトの確認 - スクリプトクラス

**引数と実行の流れ：**

- ストアウィンドウで数量を事前に選択します。 「accept」はまさにこのドラフトを送信します。ゲームウィンドウを閉じると保存されます。何も選択されていない場合は、空の応答が送信されます。 「1」は確認の同義語であり、serial の件名ではありません。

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
        UO.SendShopReply("accept");
        return null;
    }
}
```

### 4。オファーをキャンセル - 直接スクリプト

**引数と実行の流れ：**

- 空の行は空の応答を送信し、アクティブなオファーを閉じます。 GetShopList チェックは、商品がない場合に呼び出されるのを回避しますが、空の文と不在の文を区別しません。

## Shop リスト / 売買リスト

[Shop リスト / 売買リスト](JA-Shop-Lists)

```csharp
if (Truth(ArrayLength(UO.GetShopList()) > 0))
{
    UO.SendShopReply("");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
