[Українська](API-UO-FindList) · [Русский](RU-API-UO-FindList) · [English](EN-API-UO-FindList) · [Deutsch](DE-API-UO-FindList) · [Français](FR-API-UO-FindList) · [Italiano](IT-API-UO-FindList) · [Español](ES-API-UO-FindList) · [繁體中文](ZH-TW-API-UO-FindList) · [日本語](JA-API-UO-FindList) · [한국어](KO-API-UO-FindList)

# UO.FindList

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
string UO.FindList(object? arg0);
string UO.FindList(object? arg0, object? arg1);
string UO.FindList(object? arg0, object? arg1, object? arg2);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

複数のtype/hueにまたがって、ダウンロードしたアイテムやモバイルを検索します。最初の serial を文字列として返し、FindItem、FindCount、GetFoundItems の順序付けされた結果全体を保存します。

## 引数

- `list` — 空ではないセット AddFindList の名前。または数値 type のフラット配列。または、|、カンマ、セミコロン、またはスペースで区切られたタイプの文字列 (「0x0EED|0x0F7A」など)。配列/文字列型は、任意の hue を使用します。配列内の [type,hue] ペアはサポートされていません。 hue の場合は、名前付きセットを作成します。エントリの順序によって優先度が決まります。アイテムのグラフィック/type は、serial ではなく、body mobile です。通常、int 0..65535 (0x0EED を含む)。 -1 または 0xFFFF は、検索時に任意の type を意味します。エントリごとに 1 つの値を指定します。いくつかのタイプは個別の呼び出しによって追加されます。
- `container` — デフォルト - 1: ルートコンテナがキャラクターであるアイテム (ネストされたバッグや装備を含む)。 「my」=-1。 ground、「ground」、UO.Ground()、数値0 または 1 で世界を選択します: self を除く地上およびモバイルのアイテム。コンテナ >1 の「backpack」または serial は、再帰なしで直接コンテンツのみを検索します。オブジェクトのエイリアスは serial に解決されます。エイリアスが間違っていると 0 となる可能性があるため、事前に GetSerial で確認してください。
- `distance` — max(abs(dx),abs(dy)) によるセルの非負の半径。対角 - 1 つのセル。検索 ground に有効です。コンテナの直接の内容は距離によって制限されません。デフォルトでは、負の引数を指定すると、UO.FindDistance() が使用されます。 0 - 同じX/Y。
- `notoriety` — デフォルト - 1、任意のコード。単一の数値、文字列「5|6」、または数値のフラット配列で、許可される携帯電話コードを指定します。このフィルターではアイテムが除外されます。コード: 0 不明、1 無実、2 味方、3 灰色、4 犯罪者、5 敵、6 殺人者、7 無敵。関係の意味はサーバーによって決定されます。特定のコードのない空のマスク /any/-1 には制限がありません。ワイルドカードとコードを混合する場合、特定のコードには制限が残ります。数値以外のトークンは、有効なトークンの次に無視されます。誤ったトークンだけのマスクでは何も見つかりません。
- `nearest` — デフォルトの false。 false/0: リストエントリの優先順位が最初で、次に優先順位が低くなります serial。 true/1: 最初に距離、次に録画優先、次にserial。これは命令であり、追加のフィルターではありません。
- `maxZ` — Z とキャラクターの間の許容される絶対差 (両端を含む)。デフォルトまたは負の引数は UO.FindVertical() です。 0 は同じ Z のみを許可します。明示的な serial コンテナ >1 の場合、ロードされたコンテナの Z を取得します (コンテナがない場合は、Z のもの)。他のモードの場合 - Z 候補。ガンプ内の物の座標は世界の高さではありません。
- `includeIgnored` — デフォルトでは、false: このランタイムの Ignore からの serial は除外されます。 true/1 はこの検索にのみ含まれ、Ignore はクリアされません。

## 戻り値

string: 最初の結果の 16 進数 - serial (例: "0x40000011")、または一致するものがなかった場合は空の文字列 ""。これは type ではなく ID、数量ではなく bool です。チェック結果 != "" であり、結果 == true ではありません。通常の空ではないクエリでは、FindItem は同じ ID 番号、FindCount() - 個別のオブジェクトの数、GetFoundItems() - それらの数値 serial の配列を格納します。

## 動作

- 1 から 7 の位置引数。スキップできるのは尾部のみです。 maxZ を指定するには、前述の引数を明示的に渡します。検索はローカルにロードされた状態に基づいて同期的に行われます。つまり、コンテナを開いたり、コンテンツをロードしたり、見通し線や可用性をチェックしたり、攻撃したりしません。
- 各オブジェクトは、複数のルールに一致する場合でも、一度だけ組み込まれます。その優先順位は、最初に一致したエントリです。不明な名前は型文字列として解析されようとします。読み取れない type/hue は変換エラーを引き起こします。
- 空ではないクエリは、選択前に前の FindItem/FindCount/GetFoundItems をクリアします。一致しないと空の結果が残ります。例外: 空の配列または空の文字列リストは、検索前に "" を返し、以前の結果を保持します。このような呼び出しの後は、FindCount を新しい結果としてカウントしないでください。
- AddFindList/ClearFindList/DeleteFindList の定義を変更しても、すでに見つかったセットは変更されません。このランタイムの他の検索は FindItem と配列全体を置き換えるため、ネストされた検索の前に GetFoundItems を保存します。
- 定義は、指定されたスクリプト ランタイムの状態になります。独立した他のランタイムには独自のセットがあります。 IDE ウィンドウを閉じても、これらのルールはクリアされません。これは設定ファイルやグローバル ゲーム オブジェクトのリストではありません。
- AddFindList はエントリを最後に追加します。繰り返しは削除されません。キットを再プロビジョニングするには、まず ClearFindList("name") を呼び出します。定義を変更しても、すでに受信したFindItem/FindCount/GetFoundItemsはクリアされません。
- レコードにはテキスト フィールドが保存されます。数値リテラル 0x0EED は「3821」として保存され、文字列「0x0EED」は「0x0EED」として保存されます。検索では両方のオプションが数値に変換され、DeleteFindList は保存されたテキストを比較します。追加時も削除時も同じフォームを使用してください。
- FindList の不明な名前は空の登録セットではありません。エンジンはそれを数値型のリストとして解析しようとします。数値以外の名前を使用すると、変換エラーが発生します。最後のエントリを削除した後、その名前を検索する前に新しいセットを作成してください。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。優先度によってリソースを選択し、1 つのスタックを転送 - 直接スクリプト

**引数と実行の流れ：**

- false では、たとえ遠距離であっても、ゴールドが 2 番目の type よりも優先されます。半径 2 および maxZ=5 により候補が制限されます。物を受け取る権利を保証するものではありません。
- これは実際のゲーム アクションです。最初に見つかったオブジェクトのみが転送されます。結果 MoveItem は、サーバーが移動全体を確認したことを意味するものではありません。

```csharp
BuildLoot();
var item = UO.FindList("loot", "ground", 2, -1, false, 5);
if (Truth(item == ""))
{
    return null;
}
var accepted = UO.MoveItem(item, 0, "backpack");
if (Truth(accepted == 0))
{
    UO.Print("Move was not accepted");
}

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。 2 つの悪名のうち最も近い mobile を保存 - スクリプト関数

**引数と実行の流れ：**

- 7 つのパラメータ: 2 つの body、ワールド、半径 12、コード 5 または 6、最も近いものから順、差分 Z 10 以下、無視され除外されます。あるのは選択と保存だけです。攻撃スクリプトは適切な条件を個別にチェックする必要があります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.FindList("0x0190|0x0191", "ground", 12, "5|6", true, 10, false);
    if (Truth(target != ""))
    {
        UO.AddObject("candidate", target);
        UO.Print("Candidate: " + UO.GetName(target));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。配列から複数の種類の株を数える - スクリプト クラス

**引数と実行の流れ：**

- 変数 type[1] を宣言すると、このエンジンにインデックス 0 と 1 が作成されます。スタック数ではなく、2 つのタイプの単位が合計されます。 backpack は直接的なコンテンツに限定されます。インサートバッグはここには含まれません。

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
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = 0x0EED;
        types[1] = 0x0F7A;
        var first = UO.FindList(types, "backpack");
        var total = 0;
        if (Truth(first != ""))
        {
            var items = UO.GetFoundItems();
            foreach (var item in items)
            {
                total += UO.FindCount(item);
            }
        }

        if (Truth(total < 100))
        {
            UO.Print("Stock below limit: " + Convert.ToString(total));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
