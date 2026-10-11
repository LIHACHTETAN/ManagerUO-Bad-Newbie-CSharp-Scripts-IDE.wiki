[Українська](UO-Topic-search) · [Русский](RU-UO-Topic-search) · [English](EN-UO-Topic-search) · [Deutsch](DE-UO-Topic-search) · [Français](FR-UO-Topic-search) · [Italiano](IT-UO-Topic-search) · [Español](ES-UO-Topic-search) · [繁體中文](ZH-TW-UO-Topic-search) · [日本語](JA-UO-Topic-search) · [한국어](KO-UO-Topic-search)

# 検索

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

検索領域とフィルターの選択、結果の処理、見つかった項目と例外のリスト。コマンド カードの値「見つからない」を確認します: serial、数量、リスト - 異なる結果。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
|検索項目 | [UO.FindType](JA-UO-Topic-search#uo-findtype) · [UO.FindTypeEx](JA-UO-Topic-search#uo-findtypeex) ​​· [UO.FindTypesArrayEx](JA-UO-Topic-search#uo-findtypesarrayex) · [UO.FindAnyType](JA-UO-Topic-search#uo-findanytype) |
|携帯電話を検索 | [UO.FindMobile](JA-UO-Topic-search#uo-findmobile) · [UO.FindType](JA-UO-Topic-search#uo-findtype) ​​|
|プレーヤーを検索 | [UO.FindMobile](JA-UO-Topic-search#uo-findmobile) · [UO.FindType](JA-UO-Topic-search#uo-findtype) ​​|
| NPC を検索 | [UO.FindMobile](JA-UO-Topic-search#uo-findmobile) · [UO.FindType](JA-UO-Topic-search#uo-findtype) ​​|
|モンスターを検索 | [UO.FindMobile](JA-UO-Topic-search#uo-findmobile) · [UO.FindType](JA-UO-Topic-search#uo-findtype) ​​|
|シリアルから探す | [UO.Exists](JA-UO-Topic-items#uo-exists) · [UO.GetSerial](JA-UO-Topic-items#uo-getserial) ​​|
|タイプから探す | [UO.FindType](JA-UO-Topic-search#uo-findtype) · [UO.FindTypeEx](JA-UO-Topic-search#uo-findtypeex) ​​· [UO.FindTypesArrayEx](JA-UO-Topic-search#uo-findtypesarrayex) |
| Notorietyで検索 | [UO.FindByNotoriety](JA-UO-Topic-search#uo-findbynotoriety) · [UO.FindNotoriety](JA-UO-Topic-search#uo-findnotoriety) ​​|
|距離から探す | [UO.FindDistance](JA-UO-Topic-search#uo-finddistance) · [UO.FindType](JA-UO-Topic-search#uo-findtype) ​​|
|座標で検索 | [UO.FindAtCoord](JA-UO-Topic-search#uo-findatcoord) |
| Zで検索 | [UO.FindVertical](JA-UO-Topic-search#uo-findvertical) · [UO.FindType](JA-UO-Topic-search#uo-findtype) ​​|
| Search Ground | [UO.FindType](JA-UO-Topic-search#uo-findtype) · [UO.CountGround](JA-UO-Topic-search#uo-countground) |
|コンテナの検索 | [UO.FindTypeEx](JA-UO-Topic-search#uo-findtypeex) · [UO.OpenContainer](JA-UO-Topic-containers#uo-opencontainer) ​​|
| FindList | [UO.AddFindList](JA-UO-Topic-search#uo-addfindlist) · [UO.FindList](JA-UO-Topic-search#uo-findlist) · [UO.GetFindedList](JA-UO-Topic-search#uo-getfindedlist) · [UO.GetFoundItems](JA-UO-Topic-search#uo-getfounditems) · [UO.FindItem](JA-UO-Topic-search#uo-finditem) · [UO.FindCount](JA-UO-Topic-search#uo-findcount) · [UO.FindQuantity](JA-UO-Topic-search#uo-findquantity) · [UO.FindFullQuantity](JA-UO-Topic-search#uo-findfullquantity) |
| Ignore Lists | [UO.Ignore](JA-UO-Topic-search-Part-2#uo-ignore) · [UO.IgnoreOff](JA-UO-Topic-search-Part-2#uo-ignoreoff) · [UO.IgnoreReset](JA-UO-Topic-search-Part-2#uo-ignorereset) · [UO.AddIgnoreList](JA-UO-Topic-search#uo-addignorelist) · [UO.SelectIgnoreList](JA-UO-Topic-search-Part-2#uo-selectignorelist) |
| Bad Objects | [UO.SetBadObject](JA-UO-Topic-search-Part-2#uo-setbadobject) · [UO.ClearBadObjectList](JA-UO-Topic-search#uo-clearbadobjectlist) |
| Bad Locations | [UO.SetBadLocation](JA-UO-Topic-search-Part-2#uo-setbadlocation) · [UO.ClearBadLocationList](JA-UO-Topic-search#uo-clearbadlocationlist) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### 検索項目

[UO.FindType](JA-UO-Topic-search#uo-findtype) · [UO.FindTypeEx](JA-UO-Topic-search#uo-findtypeex) · [UO.FindTypesArrayEx](JA-UO-Topic-search#uo-findtypesarrayex) · [UO.FindAnyType](JA-UO-Topic-search#uo-findanytype) · [UO.FindAtCoord](JA-UO-Topic-search#uo-findatcoord) · [UO.FindItem](JA-UO-Topic-search#uo-finditem) · [UO.FindCount](JA-UO-Topic-search#uo-findcount) · [UO.FindQuantity](JA-UO-Topic-search#uo-findquantity) · [UO.FindFullQuantity](JA-UO-Topic-search#uo-findfullquantity) · [UO.Count](JA-UO-Topic-search#uo-count) · [UO.CountEx](JA-UO-Topic-search#uo-countex) · [UO.CountGround](JA-UO-Topic-search#uo-countground) · [UO.GetWorldItems](JA-UO-Topic-search#uo-getworlditems) · [UO.GetFoundItems](JA-UO-Topic-search#uo-getfounditems) · [UO.GetFindedList](JA-UO-Topic-search#uo-getfindedlist)

### 携帯電話の検索

[UO.FindMobile](JA-UO-Topic-search#uo-findmobile) · [UO.FindMan](JA-UO-Topic-search#uo-findman) · [UO.FindByNotoriety](JA-UO-Topic-search#uo-findbynotoriety) · [UO.FindNotoriety](JA-UO-Topic-search#uo-findnotoriety)

### 距離から探す / Z

[UO.FindDistance](JA-UO-Topic-search#uo-finddistance) · [UO.FindVertical](JA-UO-Topic-search#uo-findvertical)

### FindList

[UO.AddFindList](JA-UO-Topic-search#uo-addfindlist) · [UO.ClearFindList](JA-UO-Topic-search#uo-clearfindlist) · [UO.DeleteFindList](JA-UO-Topic-search#uo-deletefindlist) · [UO.FindList](JA-UO-Topic-search#uo-findlist) · [UO.InfoFindList](JA-UO-Topic-search-Part-2#uo-infofindlist) · [UO.MFGI](JA-UO-Topic-search-Part-2#uo-mfgi)

### Ignore リスト

[UO.Ignore](JA-UO-Topic-search-Part-2#uo-ignore) · [UO.IgnoreOff](JA-UO-Topic-search-Part-2#uo-ignoreoff) · [UO.IgnoreReset](JA-UO-Topic-search-Part-2#uo-ignorereset) · [UO.AddIgnoreList](JA-UO-Topic-search#uo-addignorelist) · [UO.ClearIgnoreList](JA-UO-Topic-search#uo-clearignorelist) · [UO.DeleteIgnoreList](JA-UO-Topic-search#uo-deleteignorelist) · [UO.SelectIgnoreList](JA-UO-Topic-search-Part-2#uo-selectignorelist) · [UO.GetIgnoreList](JA-UO-Topic-search#uo-getignorelist)

### 不正なオブジェクト

[UO.SetBadObject](JA-UO-Topic-search-Part-2#uo-setbadobject) · [UO.ClearBadObjectList](JA-UO-Topic-search#uo-clearbadobjectlist)

### 悪い場所

[UO.SetBadLocation](JA-UO-Topic-search-Part-2#uo-setbadlocation) · [UO.ClearBadLocationList](JA-UO-Topic-search#uo-clearbadlocationlist)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.FindType

[パラメータ、結果、およびすべてのシナリオ](JA-UO-Topic-search#uo-findtype)

```csharp
var gold = UO.FindType(0x0EED, -1, "backpack");
if (Truth(gold == ""))
{
    UO.Print("Gold was not found in the loaded backpack");
}
else
{
    UO.Print("Gold serial: " + gold);
    UO.Info(gold);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.FindFullQuantity

[パラメータ、結果、およびすべてのシナリオ](JA-UO-Topic-search#uo-findfullquantity)

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindFullQuantity();
UO.Print(Convert.ToString(value));
```

## リファレンスの各部

[1](JA-UO-Topic-search) · [2](JA-UO-Topic-search-Part-2)

## コマンドの完全なリファレンス

---

<a name="uo-addfindlist"></a>
## UO.AddFindList

[Українська](UO-Topic-search#uo-addfindlist) · [Русский](RU-UO-Topic-search#uo-addfindlist) · [English](EN-UO-Topic-search#uo-addfindlist) · [Deutsch](DE-UO-Topic-search#uo-addfindlist) · [Français](FR-UO-Topic-search#uo-addfindlist) · [Italiano](IT-UO-Topic-search#uo-addfindlist) · [Español](ES-UO-Topic-search#uo-addfindlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-addfindlist) · [日本語](JA-UO-Topic-search#uo-addfindlist) · [한국어](KO-UO-Topic-search#uo-addfindlist)

<a name="uo-addfindlist-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.AddFindList(object? arg0, object? arg1);
void UO.AddFindList(object? arg0, object? arg1, object? arg2);
```

ルール type/hue を UO.FindList の名前付きセットに追加します。このセットでは、複数のタイプのオブジェクトまたはモバイルを繰り返し検索し、追加順にタイプの優先順位を設定できます。

<a name="uo-addfindlist-引数"></a>
### 引数

- `list` — ルールセットの名前 (例: 「loot」)。 | を付けずに文字列を渡します。この文字はレコード内の区切り文字として使用されます。名前では大文字と小文字は区別されません。これは、serial コンテナーや見つかったアイテムの配列ではありません。
- `type` - アイテムのグラフィック/type または body mobile、その serial ではありません。通常は int 0..65535 (0x0EED を含む) -1 または 0xFFFF は、検索時に任意の type を意味します。エントリごとに 1 つの値を指定します。いくつかのタイプは個別の呼び出しによって追加されます。
- `color` — RGB ではなく、オブジェクト/ボディの色相。 int 0..65535; 0 - 通常の hue 0、-1 または 0xFFFF - 任意。 AddFindList では、色をスキップすることは検索時に任意の hue を意味します。

<a name="uo-addfindlist-戻り値"></a>
### 戻り値

void: 戻り値はありません。呼び出しを変数に割り当てたり、true/1 でテストしたりしないでください。定義の状態は推測できます UO.InfoFindList();検索自体は、UO.FindList() 経由で個別に起動されます。

<a name="uo-addfindlist-動作"></a>
### 動作

- 定義は、指定されたスクリプト ランタイムの状態になります。独立した他のランタイムには独自のセットがあります。 IDE ウィンドウを閉じても、これらのルールはクリアされません。これは設定ファイルやグローバル ゲーム オブジェクトのリストではありません。
- AddFindList はエントリを最後に追加します。繰り返しは削除されません。キットを再プロビジョニングするには、まず ClearFindList("name") を呼び出します。定義を変更しても、すでに受信したFindItem/FindCount/GetFoundItemsはクリアされません。
- レコードにはテキスト フィールドが保存されます。数値リテラル 0x0EED は「3821」として保存され、文字列「0x0EED」は「0x0EED」として保存されます。検索では両方のオプションが数値に変換され、DeleteFindList は保存されたテキストを比較します。追加時も削除時も同じフォームを使用してください。
- FindList の不明な名前は空の登録セットではありません。エンジンはそれを数値型のリストとして解析しようとします。数値以外の名前を使用すると、変換エラーが発生します。最後のエントリを削除した後、その名前を検索する前に新しいセットを作成してください。
- 引数はすぐに保存されます。数値 type/hue チェックは FindList で実行されます。 AddFindList は、アイテムを検索したり、運んだり、serial を Ignore に追加したりしません。

<a name="uo-addfindlist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-addfindlist-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.AddFindList");
UO.AddFindList("simple_loot", 0x0EED);
```

<a name="uo-addfindlist-1独自の戦利品セットを準備して結果を取得---直接スクリプト"></a>
#### 1。独自の戦利品セットを準備して結果を取得 - 直接スクリプト

**引数と実行の流れ：**

- 0x0EED はゴールド、0x0F7A はセットの 2 番目の graphic です。他のサーバー データの場合は、グラフィックを置き換えます。完全な BuildLoot 手順は上記に記載されています。
- FindCount(item) は、特定のスタックのユニット数を読み取ります。 GetFoundItems には個別の serial が含まれています。この例では転送は実行されません。

```csharp
BuildLoot();
var first = UO.FindList("loot", "ground", 2, -1, false, 5, false);
if (Truth(first == ""))
{
    UO.Print("No matching loot nearby");
    return null;
}
var items = UO.GetFoundItems();
foreach (var item in items)
{
    UO.Print(UO.GetName(item) + " | stack: " + Convert.ToString(UO.FindCount(item)));
}

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addfindlist-2バックパックの中から希望の色のアイテムだけを検索---スクリプト機能"></a>
#### 2。バックパックの中から希望の色のアイテムだけを検索 - スクリプト機能

**引数と実行の流れ：**

- 0x0044 フィルター hue;これはserialではありません。 backpack はバックパックの直接の中身を検索します。 AddObject は、選択したオブジェクトをこのランタイムに名前を付けて保存します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearFindList("colored");
    UO.AddFindList("colored", 0x0EED, 0x0044);
    var first = UO.FindList("colored", "backpack");
    if (Truth(first != ""))
    {
        UO.AddObject("colored_item", first);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addfindlist-3体型と複数の悪名---スクリプトクラス"></a>
#### 3。体型と複数の悪名 - スクリプトクラス

**引数と実行の流れ：**

- 各エントリで、欠落している色はいずれかの hue を意味します。 「5|6」行では 2 つの悪名コードが許可されます。このフィルターでは通常のアイテムが除外されます。検索は Follow を攻撃したり起動したりしません。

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
        UO.ClearFindList("watch");
        UO.AddFindList("watch", 0x0190);
        UO.AddFindList("watch", 0x0191);
        var nearby = UO.FindList("watch", "ground", 12, "5|6", true, 10);
        if (Truth(nearby != ""))
        {
            UO.AddObject("watched_mobile", nearby);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-addignorelist"></a>
## UO.AddIgnoreList

[Українська](UO-Topic-search#uo-addignorelist) · [Русский](RU-UO-Topic-search#uo-addignorelist) · [English](EN-UO-Topic-search#uo-addignorelist) · [Deutsch](DE-UO-Topic-search#uo-addignorelist) · [Français](FR-UO-Topic-search#uo-addignorelist) · [Italiano](IT-UO-Topic-search#uo-addignorelist) · [Español](ES-UO-Topic-search#uo-addignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-addignorelist) · [日本語](JA-UO-Topic-search#uo-addignorelist) · [한국어](KO-UO-Topic-search#uo-addignorelist)

<a name="uo-addignorelist-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.AddIgnoreList(object? arg0, object? arg1);
void UO.AddIgnoreList(object? arg0, object? arg1, object? arg2);
```

検索時にスキップする必要があるものの名​​前付きセットを準備します。たとえば、金を選択しない、または特定の色のものを選択しないでください。ルールは type と hue によって指定されるため、後で出現するオブジェクトを含むすべての適切なオブジェクトに適用されます。設定後、SelectIgnoreList経由でダイヤルできるようにしてください。

<a name="uo-addignorelist-引数"></a>
### 引数

- `list` — 空ではない任意の名前、たとえば「loot_skip」。名前では大文字と小文字は区別されません。これはアイテムの名前ではなく、serial コンテナの名前でも、FindList の名前でもありません。
- `type` - アイテムのグラフィック/type または body mobile。たとえば、0x0EED は金、0x0191 は女性の人体です。数値または数値文字列 ("0x0EED"、"3821"); -1/その他のネガティブ/0xFFFF - 任意のtype。 65535 より大きい値は許可されません。複数の type の場合は、複数のルールを追加します。
- `color` - 色相: 0 - 無色のみ、0x0044 - 正確な色の例。陰性または 0xFFFF - 任意。 65535 より大きい値は許可されません。 [追加] のデフォルトは 1 です。 1 つのルール内の Type と hue は AND 条件で接続されます。異なるルール - または。

<a name="uo-addignorelist-戻り値"></a>
### 戻り値

void - 値なし。 var result = およびチェック =true を使用せずに、別の行で使用します。このコマンドはローカル フィルターを変更します。アイテムの数を返さず、サーバーに何も送信しません。

<a name="uo-addignorelist-動作"></a>
### 動作

- 現在選択されているリストに関係なく、FIRST 引数で指定されたリストに追加します。数値的に同一のペアが繰り返される場合、重複することはありません。
- 名前付きリストにはルール graphic/type + hue が含まれ、通常の Ignore には特定の serial が含まれます。これらは異なるフィルタです。検索でサポートされている場合は結合されます。オブジェクトは引き続き表示され、UseObject/MoveItem から直接アクセスできます。これはHide や行為の禁止ではありません。
- リスト名では大文字と小文字が区別されません。エッジスペースが削除されます。 1 つの名前付きリストがアクティブで、初期状態はデフォルトです。 AddIgnoreList は自動的に選択しません。 SelectIgnoreList("") は、指定されたフィルターのみを無効にします。
- このルールは、追加後にアップロードされたアイテムを含む、新しい検索に適用されます。すでに受信した配列と前の結果 FindCount は、新たな検索が行われるまで再計算されません。すべてを除外する場合を除き、ルール -1、-1 を含むリストを選択しないでください。
- フィルターでは、FindType/FindTypeEx/FindTypesArrayEx、FindList、FindAtCoord、FindNotoriety、Count/CountEx、および拡張選択GetMobiles、GetWorldItems、UseType、 WaitTarget、Attack/AttackNearest/FindMan。 includeIgnored=true を指定すると、serial と type/hue の両方がバイパスされます。引数のない完全な列挙型 GetContent/GetEquipment、GetWorldItems()、および口頭の FindMobile(human,near,...) は、これらのルールを使用しません。
- GetIgnoreList は、明示的に追加された serial のみを返します。名前付きリストの行はこの配列には含まれません。 IgnoreReset は serial フィルター全体をクリアし、IgnoreOff(serial) は 1 つの serial 例外を削除します。名前付きルールは保持されます。引数なしの ClearIgnoreList() は両方のビューをクリアします。
- この状態は、クライアント プロファイル スクリプトの一般的な状態に属します。この変更は、この状態の他のスクリプトに影響します。設定は保存されたスナップショットに含まれます。ルールを変更した後、別のスクリプトは以前に取得したスナップショットを使用して検索を実行できます。次の検索では更新が表示されます。

<a name="uo-addignorelist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-addignorelist-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.AddIgnoreList");
UO.AddIgnoreList("simple_skip", 0x0EED);
```

<a name="uo-addignorelist-1地面を探索するときにすべての金スタックをスキップ---直接スクリプト"></a>
#### 1。地面を探索するときにすべての金スタックをスキップ - 直接スクリプト

**引数と実行の流れ：**

- loot_skip — 名前を設定します。欠落している色は、いずれかの hue を意味します。 FindType は 16 進文字列 ID または空の文字列を返します。ここでは結果は next_loot に保存され、アイテムは移動されません。土地を探すとmobileも見つかります。

```csharp
UO.AddIgnoreList("loot_skip", 0x0EED);
UO.SelectIgnoreList("loot_skip");
var item = UO.FindType(-1, -1, "ground");
if (Truth(item == ""))
{
    UO.Print("No unignored ground object found");
    return null;
}
UO.AddObject("next_loot", item);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addignorelist-2ローブの-1-色だけを除外する---スクリプト関数"></a>
#### 2。ローブの 1 色だけを除外する - スクリプト関数

**引数と実行の流れ：**

- 0x1F03 - graphic ローブ; 0x0044 は保護色の例です。別のhueのロブ検索が可能です。これは、既知の ID による直接の MoveItem からではなく、フィルター検索による選択からの保護です。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddIgnoreList("keep_colored", 0x1F03, 0x0044);
    UO.SelectIgnoreList("keep_colored");
    var robe = UO.FindType(0x1F03, -1, "backpack");
    if (Truth(robe != ""))
    {
        UO.AddObject("candidate_robe", robe);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addignorelist-3-2-つの独立したセットを作成しその-1-つであるスクリプト-クラスを含めます"></a>
#### 3。 2 つの独立したセットを作成し、その 1 つであるスクリプト クラスを含めます。

**引数と実行の流れ：**

- ルールは両方のリストに保存されます。ゴールドとローブの両方を同時に除外するには、両方の type を同じリストに追加します。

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
        UO.AddIgnoreList("skip_gold", 0x0EED);
        UO.AddIgnoreList("skip_robes", 0x1F03);
        UO.SelectIgnoreList("skip_gold");
        UO.SelectIgnoreList("skip_robes");
        return null;
    }
}
```

---

<a name="uo-clearbadlocationlist"></a>
## UO.ClearBadLocationList

[Українська](UO-Topic-search#uo-clearbadlocationlist) · [Русский](RU-UO-Topic-search#uo-clearbadlocationlist) · [English](EN-UO-Topic-search#uo-clearbadlocationlist) · [Deutsch](DE-UO-Topic-search#uo-clearbadlocationlist) · [Français](FR-UO-Topic-search#uo-clearbadlocationlist) · [Italiano](IT-UO-Topic-search#uo-clearbadlocationlist) · [Español](ES-UO-Topic-search#uo-clearbadlocationlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearbadlocationlist) · [日本語](JA-UO-Topic-search#uo-clearbadlocationlist) · [한국어](KO-UO-Topic-search#uo-clearbadlocationlist)

<a name="uo-clearbadlocationlist-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ClearBadLocationList();
```

SetBadLocation によって保存されたすべてのペアを削除します。

<a name="uo-clearbadlocationlist-引数"></a>
### 引数

パラメータはありません。

<a name="uo-clearbadlocationlist-戻り値"></a>
### 戻り値

void - 戻り値はありません。別の回線で電話してください。 true/false や歩数ではありません。

<a name="uo-clearbadlocationlist-動作"></a>
### 動作

- サーバー上のマップ、キャラクター、障害物は変更されません。アプリケーションのランタイム リストのみがクリアされます。
- すでに受信したパス配列および走行ルートの禁止スナップショットは変更されない。新しい結果を得るには、パス要求を繰り返すか、移動を再度開始します。リスト SetBadObject は個別にクリアされます。

<a name="uo-clearbadlocationlist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-clearbadlocationlist-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ClearBadLocationList");
UO.ClearBadLocationList();
```

<a name="uo-clearbadlocationlist-1リストのクリア---直接スクリプト"></a>
#### 1。リストのクリア - 直接スクリプト

**引数と実行の流れ：**

- パラメータはありません。
- 戻り値はありません。

```csharp
UO.ClearBadLocationList();
```

<a name="uo-clearbadlocationlist-2新しい禁止セットの開始---スクリプト関数"></a>
#### 2。新しい禁止セットの開始 - スクリプト関数

**引数と実行の流れ：**

- まず、前のペアが削除され、次に新しいペアが追加されます。
- これは物理的な障害やクライアント カードの変更ではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadLocationList();
    UO.SetBadLocation(1445, 1690);
    return null;
}
```

<a name="uo-clearbadlocationlist-3クリーニング後の繰り返し計算---シナリオ-クラス"></a>
#### 3。クリーニング後の繰り返し計算 - シナリオ クラス

**引数と実行の流れ：**

- 目標は東の 4 セル、最適化 = true、精度 = 0 です。
- クリア後​​の空の配列は、一般的な障害または検索制限が原因である可能性があります。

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
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
        if (Truth(ArrayLength(path) == 0))
        {
            UO.Print("No complete path under current constraints");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-clearbadobjectlist"></a>
## UO.ClearBadObjectList

[Українська](UO-Topic-search#uo-clearbadobjectlist) · [Русский](RU-UO-Topic-search#uo-clearbadobjectlist) · [English](EN-UO-Topic-search#uo-clearbadobjectlist) · [Deutsch](DE-UO-Topic-search#uo-clearbadobjectlist) · [Français](FR-UO-Topic-search#uo-clearbadobjectlist) · [Italiano](IT-UO-Topic-search#uo-clearbadobjectlist) · [Español](ES-UO-Topic-search#uo-clearbadobjectlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearbadobjectlist) · [日本語](JA-UO-Topic-search#uo-clearbadobjectlist) · [한국어](KO-UO-Topic-search#uo-clearbadobjectlist)

<a name="uo-clearbadobjectlist-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ClearBadObjectList();
```

現在のランタイムで SetBadObject によって追加されたすべての type/hue/radius ルールを削除します。

<a name="uo-clearbadobjectlist-引数"></a>
### 引数

パラメータはありません。

<a name="uo-clearbadobjectlist-戻り値"></a>
### 戻り値

void - 戻り値はありません。別の回線で電話してください。 true/false や歩数ではありません。

<a name="uo-clearbadobjectlist-動作"></a>
### 動作

- パラメータはありません。リストが空のときに再度呼び出しても安全です。
- SetBadLocation を浄化したり、自然の障害物を除去したりするものではありません。新しい移動またはパスの要求では、クリアされたリストが使用されます。以前に開始されたルートは、独自のスナップショットを保存します。

<a name="uo-clearbadobjectlist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-clearbadobjectlist-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ClearBadObjectList");
UO.ClearBadObjectList();
```

<a name="uo-clearbadobjectlist-1項目ルールのリセット---直接スクリプト"></a>
#### 1。項目ルールのリセット - 直接スクリプト

**引数と実行の流れ：**

- 引数はありません。通話は別の回線に記録されます。
- 結果 true/false はなく、削除されたルールの数もありません。

```csharp
UO.ClearBadObjectList();
```

<a name="uo-clearbadobjectlist-2ルールセットの置換---スクリプト関数"></a>
#### 2。ルールセットの置換 - スクリプト関数

**引数と実行の流れ：**

- クリア後​​は任意の色のtype=0x398Cのみが追加されます。
- 半径=2は、次のルートの適切なアイテムの周囲の5×5の正方形を除外します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, -1, 2);
    return null;
}
```

<a name="uo-clearbadobjectlist-3アプリケーション禁止完全リセット後のパス再計算---スクリプトクラス"></a>
#### 3。アプリケーション禁止完全リセット後のパス再計算 - スクリプトクラス

**引数と実行の流れ：**

- 2 つのリストは独立しています。両方のコマンドを呼び出して両方をリセットします。
- 東の 3 つの正方形はターゲットの例です。マップの通行可能性、高度、探索限界は維持されます。空の配列も有効な結果です。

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
        UO.ClearBadObjectList();
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

---

<a name="uo-clearfindlist"></a>
## UO.ClearFindList

[Українська](UO-Topic-search#uo-clearfindlist) · [Русский](RU-UO-Topic-search#uo-clearfindlist) · [English](EN-UO-Topic-search#uo-clearfindlist) · [Deutsch](DE-UO-Topic-search#uo-clearfindlist) · [Français](FR-UO-Topic-search#uo-clearfindlist) · [Italiano](IT-UO-Topic-search#uo-clearfindlist) · [Español](ES-UO-Topic-search#uo-clearfindlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearfindlist) · [日本語](JA-UO-Topic-search#uo-clearfindlist) · [한국어](KO-UO-Topic-search#uo-clearfindlist)

<a name="uo-clearfindlist-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ClearFindList();
void UO.ClearFindList(object? arg0);
```

現在のランタイムの 1 つの名前付き検索セット、またはすべてのセット AddFindList の定義を削除します。ルールが蓄積するのを防ぐためにフィルターを再構成する前に使用されます。

<a name="uo-clearfindlist-引数"></a>
### 引数

- `list` — ルールセットの名前 (例: 「loot」)。 | を付けずに文字列を渡します。この文字はレコード内の区切り文字として使用されます。名前では大文字と小文字は区別されません。これは、serial コンテナーや見つかったアイテムの配列ではありません。引数が欠落している場合、このランタイムの AddFindList のすべての定義が削除されます。

<a name="uo-clearfindlist-戻り値"></a>
### 戻り値

void: 戻り値はありません。呼び出しを変数に割り当てたり、true/1 でテストしたりしないでください。定義の状態は推測できます UO.InfoFindList();検索自体は、UO.FindList() 経由で個別に起動されます。

<a name="uo-clearfindlist-動作"></a>
### 動作

- 定義は、指定されたスクリプト ランタイムの状態になります。独立した他のランタイムには独自のセットがあります。 IDE ウィンドウを閉じても、これらのルールはクリアされません。これは設定ファイルやグローバル ゲーム オブジェクトのリストではありません。
- AddFindList はエントリを最後に追加します。繰り返しは削除されません。キットを再プロビジョニングするには、まず ClearFindList("name") を呼び出します。定義を変更しても、すでに受信したFindItem/FindCount/GetFoundItemsはクリアされません。
- レコードにはテキスト フィールドが保存されます。数値リテラル 0x0EED は「3821」として保存され、文字列「0x0EED」は「0x0EED」として保存されます。検索では両方のオプションが数値に変換され、DeleteFindList は保存されたテキストを比較します。追加時も削除時も同じフォームを使用してください。
- FindList の不明な名前は空の登録セットではありません。エンジンはそれを数値型のリストとして解析しようとします。数値以外の名前を使用すると、変換エラーが発生します。最後のエントリを削除した後、その名前を検索する前に新しいセットを作成してください。
- 存在しない名前は安全です。何も削除されません。このコマンドは、ゲーム アイテムの削除、Ignore のクリア、または移動のキャンセルを行いません。

<a name="uo-clearfindlist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-clearfindlist-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ClearFindList");
UO.ClearFindList();
```

<a name="uo-clearfindlist-1-1-つのセットの再構成---直接スクリプト"></a>
#### 1。 1 つのセットの再構成 - 直接スクリプト

**引数と実行の流れ：**

- BuildLoot 内では戦利品のみがクリアされます。このスクリプトの他の名前付きセットは保存されます。

```csharp
BuildLoot();
BuildLoot();
UO.InfoFindList();

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}
```

<a name="uo-clearfindlist-2季節セットを交換し予備を保持---スクリプト機能"></a>
#### 2。季節セットを交換し、予備を保持 - スクリプト機能

**引数と実行の流れ：**

- SEASON レジスタは重要ではありません。予備が残っています。今シーズンは新しい type/hue のみです。クリーニング後、最初にレコードが追加され、その後、名前による検索が許可されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddFindList("reserve", 0x0EED);
    UO.AddFindList("season", 0x0F7A);
    UO.ClearFindList("SEASON");
    UO.AddFindList("season", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

<a name="uo-clearfindlist-3新しいスクリプト-モードの前に完全にリセット---スクリプト-クラス"></a>
#### 3。新しいスクリプト モードの前に完全にリセット - スクリプト クラス

**引数と実行の流れ：**

- ClearFindList() は現在のランタイムのすべての定義に影響を与えるため、ライブラリ プロシージャには通常、自己名前付きフォームの方が適しています。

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
        UO.AddFindList("old_loot", 0x0EED);
        UO.AddFindList("old_watch", 0x0190);
        UO.AddFindList("old_watch", 0x0191);
        UO.ClearFindList();
        UO.AddFindList("current", 0x0F7A, -1);
        var found = UO.FindList("current", "backpack");
        if (Truth(found != ""))
        {
            UO.AddObject("current_supply", found);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-clearignorelist"></a>
## UO.ClearIgnoreList

[Українська](UO-Topic-search#uo-clearignorelist) · [Русский](RU-UO-Topic-search#uo-clearignorelist) · [English](EN-UO-Topic-search#uo-clearignorelist) · [Deutsch](DE-UO-Topic-search#uo-clearignorelist) · [Français](FR-UO-Topic-search#uo-clearignorelist) · [Italiano](IT-UO-Topic-search#uo-clearignorelist) · [Español](ES-UO-Topic-search#uo-clearignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearignorelist) · [日本語](JA-UO-Topic-search#uo-clearignorelist) · [한국어](KO-UO-Topic-search#uo-clearignorelist)

<a name="uo-clearignorelist-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ClearIgnoreList();
void UO.ClearIgnoreList(object? arg0);
```

検索例外をリセットします。名前付き - type/hue の 1 セットのみ。引数なし - すべての名前付きセットと、Ignore を通じて追加されたすべての serial。クリーンなルールで新しい並べ替えを開始すると便利です。

<a name="uo-clearignorelist-引数"></a>
### 引数

- `list` — 空ではない任意の名前、たとえば「loot_skip」。名前では大文字と小文字は区別されません。これはアイテムの名前ではなく、serial コンテナの名前でも、FindList の名前でもありません。オプション。これが存在しないということは、アクティブ リストだけでなく、全体的なリセットを意味します。

<a name="uo-clearignorelist-戻り値"></a>
### 戻り値

void - 値なし。 var result = およびチェック =true を使用せずに、別の行で使用します。このコマンドはローカル フィルターを変更します。アイテムの数を返さず、サーバーに何も送信しません。

<a name="uo-clearignorelist-動作"></a>
### 動作

- ClearIgnoreList("名前") は、結果として DeleteIgnoreList("名前") と同等です。ここでは空の文字列は許可されません。削除せずに無効にするには、SelectIgnoreList("") を使用します。
- 名前付きリストにはルール graphic/type + hue が含まれ、通常の Ignore には特定の serial が含まれます。これらは異なるフィルタです。検索でサポートされている場合は結合されます。オブジェクトは引き続き表示され、UseObject/MoveItem から直接アクセスできます。これはHide や行為の禁止ではありません。
- リスト名では大文字と小文字が区別されません。エッジスペースが削除されます。 1 つの名前付きリストがアクティブで、初期状態はデフォルトです。 AddIgnoreList は自動的に選択しません。 SelectIgnoreList("") は、指定されたフィルターのみを無効にします。
- このルールは、追加後にアップロードされたアイテムを含む、新しい検索に適用されます。すでに受信した配列と前の結果 FindCount は、新たな検索が行われるまで再計算されません。すべてを除外する場合を除き、ルール -1、-1 を含むリストを選択しないでください。
- フィルターでは、FindType/FindTypeEx/FindTypesArrayEx、FindList、FindAtCoord、FindNotoriety、Count/CountEx、および拡張選択GetMobiles、GetWorldItems、UseType、 WaitTarget、Attack/AttackNearest/FindMan。 includeIgnored=true を指定すると、serial と type/hue の両方がバイパスされます。引数のない完全な列挙型 GetContent/GetEquipment、GetWorldItems()、および口頭の FindMobile(human,near,...) は、これらのルールを使用しません。
- GetIgnoreList は、明示的に追加された serial のみを返します。名前付きリストの行はこの配列には含まれません。 IgnoreReset は serial フィルター全体をクリアし、IgnoreOff(serial) は 1 つの serial 例外を削除します。名前付きルールは保持されます。引数なしの ClearIgnoreList() は両方のビューをクリアします。
- この状態は、クライアント プロファイル スクリプトの一般的な状態に属します。この変更は、この状態の他のスクリプトに影響します。設定は保存されたスナップショットに含まれます。ルールを変更した後、別のスクリプトは以前に取得したスナップショットを使用して検索を実行できます。次の検索では更新が表示されます。

<a name="uo-clearignorelist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-clearignorelist-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ClearIgnoreList");
UO.ClearIgnoreList();
```

<a name="uo-clearignorelist-1一時セットをクリアし残りを保持---直接スクリプト"></a>
#### 1。一時セットをクリアし、残りを保持 - 直接スクリプト

**引数と実行の流れ：**

- 一時的に削除されましたが、引き続きローブは除外されます。通常リスト serial はクリアされません。

```csharp
UO.AddIgnoreList("temporary", 0x0EED);
UO.AddIgnoreList("keep", 0x1F03);
UO.ClearIgnoreList("temporary");
UO.SelectIgnoreList("keep");
```

<a name="uo-clearignorelist-2以前の例外なしで検索を開始---スクリプト関数"></a>
#### 2。以前の例外なしで検索を開始 - スクリプト関数

**引数と実行の流れ：**

- 引数を指定しないと、両方のタイプの例外がスローされます。古い変数/配列はクリアされません。新しい FindType が結果を再生成します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearIgnoreList();
    var item = UO.FindType(0x0EED, -1, "ground");
    if (Truth(item != ""))
    {
        UO.AddObject("fresh_gold", item);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clearignorelist-3セット内容の置換---スクリプトクラス"></a>
#### 3。セット内容の置換 - スクリプトクラス

**引数と実行の流れ：**

- 古い並べ替えルールは新しいルールが追加される前に削除されました。ローブはすべて金色で、0x0044 のカラーリングのみです。個別のコマンド間で、別のスクリプトが中間状態を参照する場合があります。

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
        UO.ClearIgnoreList("sorting");
        UO.AddIgnoreList("sorting", 0x0EED);
        UO.AddIgnoreList("sorting", 0x1F03, 0x0044);
        UO.SelectIgnoreList("sorting");
        return null;
    }
}
```

---

<a name="uo-count"></a>
## UO.Count

[Українська](UO-Topic-search#uo-count) · [Русский](RU-UO-Topic-search#uo-count) · [English](EN-UO-Topic-search#uo-count) · [Deutsch](DE-UO-Topic-search#uo-count) · [Français](FR-UO-Topic-search#uo-count) · [Italiano](IT-UO-Topic-search#uo-count) · [Español](ES-UO-Topic-search#uo-count) · [繁體中文](ZH-TW-UO-Topic-search#uo-count) · [日本語](JA-UO-Topic-search#uo-count) · [한국어](KO-UO-Topic-search#uo-count)

<a name="uo-count-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Count(object? arg0);
int UO.Count(object? arg0, object? arg1);
int UO.Count(object? arg0, object? arg1, object? arg2);
```

検索を実行し、見つかったアイテムの単位を集計します。

<a name="uo-count-引数"></a>
### 引数

- `type` - serial ではなく、アイテムのグラフィック/type (例: 0x0EED)。 -1 または 0xFFFF - 任意の type。
- `ObjType` - serial ではなく、アイテムのグラフィック/type (例: 0x0EED)。 -1 または 0xFFFF - 任意の type。
- `color` — アイテムの色合い。 -1 または 0xFFFF - 任意の色。 Count(type) と CountGround(type) のデフォルトは 1 です。
- `Color` — アイテムの色合い。 -1 または 0xFFFF - 任意の色。 Count(type) と CountGround(type) のデフォルトは 1 です。
- `container` - Count(type,color,container): my または数値 -1 - ルート所有者が self であるすべてのアイテム (機器およびネストされたバッグを含む)。 backpack/serial — 指定されたコンテナーの内容は再帰的です。 UO.Ground()、明示的な 0/「0」、ground または 1 - 地上のアイテムとモバイル。 CountEx では、数字の -1 と 0xFFFFFFFF も地面を意味しますが、具体的な serial は直接の内容のみを意味します。 CountEx は backpack を受け取り、AddObject という名前を付けます。不明な名前によりスクリプト エラーが発生します。呼び出す前に、結果の serial を確認してください。明示的な null は、欠落しているコンテナではなく地面を選択します。
- `Container` - Count(type,color,container): my または数値 -1 - ルート所有者が self であるすべてのアイテム (機器およびネストされたバッグを含む)。 backpack/serial — 指定されたコンテナーの内容は再帰的です。 UO.Ground()、明示的な 0/「0」、ground または 1 - 地上のアイテムとモバイル。 CountEx では、数字の -1 と 0xFFFFFFFF も地面を意味しますが、具体的な serial は直接の内容のみを意味します。 CountEx は backpack を受け取り、AddObject という名前を付けます。不明な名前によりスクリプト エラーが発生します。呼び出す前に、結果の serial を確認してください。明示的な null は、欠落しているコンテナではなく地面を選択します。

<a name="uo-count-戻り値"></a>
### 戻り値

int — 見つかったアイテムの合計 max(1, Amount);すべてのモバイルに 1 が追加されます。 0 一致しません。これはスタックの数ではなく、ユニットの数です。 FindItem、FindCount、FindFullQuantity、GetFoundItems は同時に更新されます。

<a name="uo-count-動作"></a>
### 動作

- Count は、1 つまたは 2 つの引数を指定して、機器やネストされたバッグなど、self が所有するアイテムを検索します。 CountGround は常に土地を検索します。これには一致するモバイルも含まれますが、self は除外されます。
- Count(type,color,serial) はネストされたバッグをバイパスし、CountEx(type,color,serial) - 直接のコンテンツのみをバイパスします。制約 FindDistance/FindVertical が土地に適用されます。 Ignore は発見されたオブジェクトに適用されます。
- 結果は、すでに受信したコンテナの内容によって異なります。完全なインベントリを自動的に開くことも、サーバーへのリクエストもありません。

<a name="uo-count-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-count-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Count(0x0EED, -1, "backpack");
UO.Print("Count: " + Convert.ToString(result));
```

<a name="uo-count-1ゴールド単位の計算---直接スクリプト"></a>
#### 1。ゴールド単位の計算 - 直接スクリプト

**引数と実行の流れ：**

- type=0x0EED、カラー=-1。エリア - バックパック;再帰性の差 Count/CountEx を考慮してください。
- 1000 ダストユニット = 1000 から 1 フィート、1 ではありません。

```csharp
var units = UO.Count(0x0EED, -1, "backpack");
UO.Print("Units: " + Convert.ToString(units));
```

<a name="uo-count-2単位とオブジェクト数を分けて表示---スクリプト関数"></a>
#### 2。単位とオブジェクト数を分けて表示 - スクリプト関数

**引数と実行の流れ：**

- FindCount は、Count の直後、別の検索の前に読み取られます。
- 50 を 2 スタックすると、2 アイテムと 100 ユニットが得られます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var units = UO.Count(0x0EED, -1, "backpack");
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="uo-count-3十分な量がある場合にのみ続行---シナリオ-クラス"></a>
#### 3。十分な量がある場合にのみ続行 - シナリオ クラス

**引数と実行の流れ：**

- 100 は、この例の単位のしきい値です。
- これはスナップショットのチェックであり、アイテムの予約ではありません。数量はレビューと転送の間に変更される可能性があります。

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
        var units = UO.Count(0x0EED, -1, "backpack");
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-countex"></a>
## UO.CountEx

[Українська](UO-Topic-search#uo-countex) · [Русский](RU-UO-Topic-search#uo-countex) · [English](EN-UO-Topic-search#uo-countex) · [Deutsch](DE-UO-Topic-search#uo-countex) · [Français](FR-UO-Topic-search#uo-countex) · [Italiano](IT-UO-Topic-search#uo-countex) · [Español](ES-UO-Topic-search#uo-countex) · [繁體中文](ZH-TW-UO-Topic-search#uo-countex) · [日本語](JA-UO-Topic-search#uo-countex) · [한국어](KO-UO-Topic-search#uo-countex)

<a name="uo-countex-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.CountEx(object? arg0, object? arg1, object? arg2);
```

検索を実行し、見つかったアイテムの単位を集計します。

<a name="uo-countex-引数"></a>
### 引数

- `type` - serial ではなく、アイテムのグラフィック/type (例: 0x0EED)。 -1 または 0xFFFF - 任意の type。
- `ObjType` - serial ではなく、アイテムのグラフィック/type (例: 0x0EED)。 -1 または 0xFFFF - 任意の type。
- `color` — アイテムの色合い。 -1 または 0xFFFF - 任意の色。 Count(type) と CountGround(type) のデフォルトは 1 です。
- `Color` — アイテムの色合い。 -1 または 0xFFFF - 任意の色。 Count(type) と CountGround(type) のデフォルトは 1 です。
- `container` - Count(type,color,container): my または数値 -1 - ルート所有者が self であるすべてのアイテム (機器およびネストされたバッグを含む)。 backpack/serial — 指定されたコンテナーの内容は再帰的です。 UO.Ground()、明示的な 0/「0」、ground または 1 - 地上のアイテムとモバイル。 CountEx では、数字の -1 と 0xFFFFFFFF も地面を意味しますが、具体的な serial は直接の内容のみを意味します。 CountEx は backpack を受け取り、AddObject という名前を付けます。不明な名前によりスクリプト エラーが発生します。呼び出す前に、結果の serial を確認してください。明示的な null は、欠落しているコンテナではなく地面を選択します。
- `Container` - Count(type,color,container): my または数値 -1 - ルート所有者が self であるすべてのアイテム (機器およびネストされたバッグを含む)。 backpack/serial — 指定されたコンテナーの内容は再帰的です。 UO.Ground()、明示的な 0/「0」、ground または 1 - 地上のアイテムとモバイル。 CountEx では、数字の -1 と 0xFFFFFFFF も地面を意味しますが、具体的な serial は直接の内容のみを意味します。 CountEx は backpack を受け取り、AddObject という名前を付けます。不明な名前によりスクリプト エラーが発生します。呼び出す前に、結果の serial を確認してください。明示的な null は、欠落しているコンテナではなく地面を選択します。

<a name="uo-countex-戻り値"></a>
### 戻り値

int — 見つかったアイテムの合計 max(1, Amount);すべてのモバイルに 1 が追加されます。 0 一致しません。これはスタックの数ではなく、ユニットの数です。 FindItem、FindCount、FindFullQuantity、GetFoundItems は同時に更新されます。

<a name="uo-countex-動作"></a>
### 動作

- Count は、1 つまたは 2 つの引数を指定して、機器やネストされたバッグなど、self が所有するアイテムを検索します。 CountGround は常に土地を検索します。これには一致するモバイルも含まれますが、self は除外されます。
- Count(type,color,serial) はネストされたバッグをバイパスし、CountEx(type,color,serial) - 直接のコンテンツのみをバイパスします。制約 FindDistance/FindVertical が土地に適用されます。 Ignore は発見されたオブジェクトに適用されます。
- 結果は、すでに受信したコンテナの内容によって異なります。完全なインベントリを自動的に開くことも、サーバーへのリクエストもありません。

<a name="uo-countex-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-countex-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.CountEx(0x0EED, -1, "backpack");
UO.Print("CountEx: " + Convert.ToString(result));
```

<a name="uo-countex-1ゴールド単位の計算---直接スクリプト"></a>
#### 1。ゴールド単位の計算 - 直接スクリプト

**引数と実行の流れ：**

- type=0x0EED、カラー=-1。エリア - バックパック;再帰性の差 Count/CountEx を考慮してください。
- 1000 ダストユニット = 1000 から 1 フィート、1 ではありません。

```csharp
var units = UO.CountEx(0x0EED, -1, "backpack");
UO.Print("Units: " + Convert.ToString(units));
```

<a name="uo-countex-2単位とオブジェクト数を分けて表示---スクリプト関数"></a>
#### 2。単位とオブジェクト数を分けて表示 - スクリプト関数

**引数と実行の流れ：**

- FindCount は、Count の直後、別の検索の前に読み取られます。
- 50 を 2 スタックすると、2 アイテムと 100 ユニットが得られます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var units = UO.CountEx(0x0EED, -1, "backpack");
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="uo-countex-3十分な量がある場合にのみ続行---シナリオ-クラス"></a>
#### 3。十分な量がある場合にのみ続行 - シナリオ クラス

**引数と実行の流れ：**

- 100 は、この例の単位のしきい値です。
- これはスナップショットのチェックであり、アイテムの予約ではありません。数量はレビューと転送の間に変更される可能性があります。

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
        var units = UO.CountEx(0x0EED, -1, "backpack");
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-countground"></a>
## UO.CountGround

[Українська](UO-Topic-search#uo-countground) · [Русский](RU-UO-Topic-search#uo-countground) · [English](EN-UO-Topic-search#uo-countground) · [Deutsch](DE-UO-Topic-search#uo-countground) · [Français](FR-UO-Topic-search#uo-countground) · [Italiano](IT-UO-Topic-search#uo-countground) · [Español](ES-UO-Topic-search#uo-countground) · [繁體中文](ZH-TW-UO-Topic-search#uo-countground) · [日本語](JA-UO-Topic-search#uo-countground) · [한국어](KO-UO-Topic-search#uo-countground)

<a name="uo-countground-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.CountGround(object? arg0);
int UO.CountGround(object? arg0, object? arg1);
```

検索を実行し、見つかったアイテムの単位を集計します。

<a name="uo-countground-引数"></a>
### 引数

- `type` - serial ではなく、アイテムのグラフィック/type (例: 0x0EED)。 -1 または 0xFFFF - 任意の type。
- `ObjType` - serial ではなく、アイテムのグラフィック/type (例: 0x0EED)。 -1 または 0xFFFF - 任意の type。
- `color` — アイテムの色合い。 -1 または 0xFFFF - 任意の色。 Count(type) と CountGround(type) のデフォルトは 1 です。
- `Color` — アイテムの色合い。 -1 または 0xFFFF - 任意の色。 Count(type) と CountGround(type) のデフォルトは 1 です。

<a name="uo-countground-戻り値"></a>
### 戻り値

int — 見つかったアイテムの合計 max(1, Amount);すべてのモバイルに 1 が追加されます。 0 一致しません。これはスタックの数ではなく、ユニットの数です。 FindItem、FindCount、FindFullQuantity、GetFoundItems は同時に更新されます。

<a name="uo-countground-動作"></a>
### 動作

- Count は、1 つまたは 2 つの引数を指定して、機器やネストされたバッグなど、self が所有するアイテムを検索します。 CountGround は常に土地を検索します。これには一致するモバイルも含まれますが、self は除外されます。
- Count(type,color,serial) はネストされたバッグをバイパスし、CountEx(type,color,serial) - 直接のコンテンツのみをバイパスします。制約 FindDistance/FindVertical が土地に適用されます。 Ignore は発見されたオブジェクトに適用されます。
- 結果は、すでに受信したコンテナの内容によって異なります。完全なインベントリを自動的に開くことも、サーバーへのリクエストもありません。

<a name="uo-countground-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-countground-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.CountGround(0x0EED, -1);
UO.Print("CountGround: " + Convert.ToString(result));
```

<a name="uo-countground-1ゴールド単位の計算---直接スクリプト"></a>
#### 1。ゴールド単位の計算 - 直接スクリプト

**引数と実行の流れ：**

- type=0x0EED、色=-1。エリアはキャラクターの隣の土地です。
- 1000 ダストユニット = 1000 から 1 フィート、1 ではありません。

```csharp
var units = UO.CountGround(0x0EED, -1);
UO.Print("Units: " + Convert.ToString(units));
```

<a name="uo-countground-2単位とオブジェクト数を分けて表示---スクリプト関数"></a>
#### 2。単位とオブジェクト数を分けて表示 - スクリプト関数

**引数と実行の流れ：**

- FindCount は、Count の直後、別の検索の前に読み取られます。
- 50 を 2 スタックすると、2 アイテムと 100 ユニットが得られます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var units = UO.CountGround(0x0EED, -1);
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="uo-countground-3十分な量がある場合にのみ続行---シナリオ-クラス"></a>
#### 3。十分な量がある場合にのみ続行 - シナリオ クラス

**引数と実行の流れ：**

- 100 は、この例の単位のしきい値です。
- これはスナップショットのチェックであり、アイテムの予約ではありません。数量はレビューと転送の間に変更される可能性があります。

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
        var units = UO.CountGround(0x0EED, -1);
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-deletefindlist"></a>
## UO.DeleteFindList

[Українська](UO-Topic-search#uo-deletefindlist) · [Русский](RU-UO-Topic-search#uo-deletefindlist) · [English](EN-UO-Topic-search#uo-deletefindlist) · [Deutsch](DE-UO-Topic-search#uo-deletefindlist) · [Français](FR-UO-Topic-search#uo-deletefindlist) · [Italiano](IT-UO-Topic-search#uo-deletefindlist) · [Español](ES-UO-Topic-search#uo-deletefindlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-deletefindlist) · [日本語](JA-UO-Topic-search#uo-deletefindlist) · [한국어](KO-UO-Topic-search#uo-deletefindlist)

<a name="uo-deletefindlist-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.DeleteFindList(object? arg0);
void UO.DeleteFindList(object? arg0, object? arg1);
void UO.DeleteFindList(object? arg0, object? arg1, object? arg2);
```

指定されたリスト、list/type、または list/type/color プレフィックスに一致するすべての定義を削除します。残りの設定ルールを維持しながら、1 種類のアイテムまたは特定の hue を削除できます。

<a name="uo-deletefindlist-引数"></a>
### 引数

- `list` — ルールセットの名前 (例: 「loot」)。 | を付けずに文字列を渡します。この文字はレコード内の区切り文字として使用されます。名前では大文字と小文字は区別されません。これは、serial コンテナーや見つかったアイテムの配列ではありません。
- `type` - アイテムのグラフィック/type または body mobile、その serial ではありません。通常は int 0..65535 (0x0EED を含む) -1 または 0xFFFF は、検索時に任意の type を意味します。エントリごとに 1 つの値を指定します。いくつかのタイプは個別の呼び出しによって追加されます。削除するには、フィールドのテキストが比較されます。スキップすると、すべての名前エントリが削除されます。
- `color` — RGB ではなく、オブジェクト/ボディの色相。 int 0..65535; 0 - 通常の hue 0、-1 または 0xFFFF - 任意。 AddFindList では、色をスキップすることは検索時に任意の hue を意味します。削除の場合、これはワイルドカードではなくリテラル フィールドです。 -1 は、-1 が明示的に保存されているエントリのみを削除します。色を省略すると、hue に関係なく、すべてのリスト/type エントリが削除されます。

<a name="uo-deletefindlist-戻り値"></a>
### 戻り値

void: 戻り値はありません。呼び出しを変数に割り当てたり、true/1 でテストしたりしないでください。定義の状態は推測できます UO.InfoFindList();検索自体は、UO.FindList() 経由で個別に起動されます。

<a name="uo-deletefindlist-動作"></a>
### 動作

- 定義は、指定されたスクリプト ランタイムの状態になります。独立した他のランタイムには独自のセットがあります。 IDE ウィンドウを閉じても、これらのルールはクリアされません。これは設定ファイルやグローバル ゲーム オブジェクトのリストではありません。
- AddFindList はエントリを最後に追加します。繰り返しは削除されません。キットを再プロビジョニングするには、まず ClearFindList("name") を呼び出します。定義を変更しても、すでに受信したFindItem/FindCount/GetFoundItemsはクリアされません。
- レコードにはテキスト フィールドが保存されます。数値リテラル 0x0EED は「3821」として保存され、文字列「0x0EED」は「0x0EED」として保存されます。検索では両方のオプションが数値に変換され、DeleteFindList は保存されたテキストを比較します。追加時も削除時も同じフォームを使用してください。
- FindList の不明な名前は空の登録セットではありません。エンジンはそれを数値型のリストとして解析しようとします。数値以外の名前を使用すると、変換エラーが発生します。最後のエントリを削除した後、その名前を検索する前に新しいセットを作成してください。
- DeleteFindList(list,type,-1) は、2 つのパラメーターのレコード AddFindList(list,type) を削除しません。これには 3 番目のフィールドがありません。一致した重複はすべて削除されます。一致が存在しない場合は何も変わりません。

<a name="uo-deletefindlist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-deletefindlist-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.AddFindList("simple_loot", 0x0EED);
UO.Print("Calling UO.DeleteFindList");
UO.DeleteFindList("simple_loot");
```

<a name="uo-deletefindlist-1同じタイプのすべての色を除外---直接スクリプト"></a>
#### 1。同じタイプのすべての色を除外 - 直接スクリプト

**引数と実行の流れ：**

- 2 つの引数は、両方のゴールド エントリ (任意の hue と hue 0x0044) を削除します。

```csharp
UO.ClearFindList("loot");
UO.AddFindList("loot", 0x0EED, -1);
UO.AddFindList("loot", 0x0EED, 0x0044);
UO.AddFindList("loot", 0x0F7A);
UO.DeleteFindList("loot", 0x0EED);
var found = UO.FindList("loot", "backpack");
if (Truth(found != ""))
{
    UO.AddObject("remaining_supply", found);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-deletefindlist-2-hue-を-1-つだけ削除---スクリプト関数"></a>
#### 2。 hue を 1 つだけ削除 - スクリプト関数

**引数と実行の流れ：**

- 3 つの引数: 色、graphic ゴールド、特定の hue。残るはhue 0 だけです。他のセットでは、このgraphicは削除されません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearFindList("colors");
    UO.AddFindList("colors", 0x0EED, 0);
    UO.AddFindList("colors", 0x0EED, 0x0044);
    UO.DeleteFindList("colors", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

<a name="uo-deletefindlist-3セット全体を削除して置換を作成---スクリプト-クラス"></a>
#### 3。セット全体を削除して置換を作成 - スクリプト クラス

**引数と実行の流れ：**

- 1 つの引数により、古いエントリがすべて削除されます。ルールが「0x0190」行で指定されている場合は、同じ行でルールを削除するか、名前でセットを削除します。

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
        UO.AddFindList("old", 0x0190);
        UO.AddFindList("old", 0x0191);
        UO.DeleteFindList("OLD");
        UO.AddFindList("new_watch", 0x0190, -1);
        UO.AddFindList("new_watch", 0x0191, -1);
        UO.InfoFindList();
        return null;
    }
}
```

---

<a name="uo-deleteignorelist"></a>
## UO.DeleteIgnoreList

[Українська](UO-Topic-search#uo-deleteignorelist) · [Русский](RU-UO-Topic-search#uo-deleteignorelist) · [English](EN-UO-Topic-search#uo-deleteignorelist) · [Deutsch](DE-UO-Topic-search#uo-deleteignorelist) · [Français](FR-UO-Topic-search#uo-deleteignorelist) · [Italiano](IT-UO-Topic-search#uo-deleteignorelist) · [Español](ES-UO-Topic-search#uo-deleteignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-deleteignorelist) · [日本語](JA-UO-Topic-search#uo-deleteignorelist) · [한국어](KO-UO-Topic-search#uo-deleteignorelist)

<a name="uo-deleteignorelist-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.DeleteIgnoreList(object? arg0);
void UO.DeleteIgnoreList(object? arg0, object? arg1);
void UO.DeleteIgnoreList(object? arg0, object? arg1, object? arg2);
```

名前付きフィルター全体、またはそのフィルター内で選択されたルールを削除します。他の例外を除いて、特定の type または hue を検索に戻す必要がある場合に使用します。

<a name="uo-deleteignorelist-引数"></a>
### 引数

- `list` — 空ではない任意の名前、たとえば「loot_skip」。名前では大文字と小文字は区別されません。これはアイテムの名前ではなく、serial コンテナの名前でも、FindList の名前でもありません。
- `type` - アイテムのグラフィック/type または body mobile。たとえば、0x0EED は金、0x0191 は女性の人体です。数値または数値文字列 ("0x0EED"、"3821"); -1/その他のネガティブ/0xFFFF - 任意のtype。 65535 より大きい値は許可されません。複数の type の場合は、複数のルールを追加します。転送されない場合は、リスト全体を削除します。色なしで渡された場合、すべてのルールはまさにこれ type になります。
- `color` - 色相: 0 - 無色のみ、0x0044 - 正確な色の例。陰性または 0xFFFF - 任意。 65535 より大きい値は許可されません。 [追加] のデフォルトは 1 です。 1 つのルール内の Type と hue は AND 条件で接続されます。異なるルール - または。削除する場合は、正確なルール マスクを設定します。 -1 は、すべての個別の色ではなく、「任意の色」ルールを削除します。

<a name="uo-deleteignorelist-戻り値"></a>
### 戻り値

void - 値なし。 var result = およびチェック =true を使用せずに、別の行で使用します。このコマンドはローカル フィルターを変更します。アイテムの数を返さず、サーバーに何も送信しません。

<a name="uo-deleteignorelist-動作"></a>
### 動作

- 数字 3821 と文字列 "0x0EED" は 1 つの type を表します。存在しないルールを削除しても何も変わりません。選択したリストの名前は、リスト自体が削除されても保持されます。それは空になります。
- 名前付きリストにはルール graphic/type + hue が含まれ、通常の Ignore には特定の serial が含まれます。これらは異なるフィルタです。検索でサポートされている場合は結合されます。オブジェクトは引き続き表示され、UseObject/MoveItem から直接アクセスできます。これはHide や行為の禁止ではありません。
- リスト名では大文字と小文字が区別されません。エッジスペースが削除されます。 1 つの名前付きリストがアクティブで、初期状態はデフォルトです。 AddIgnoreList は自動的に選択しません。 SelectIgnoreList("") は、指定されたフィルターのみを無効にします。
- このルールは、追加後にアップロードされたアイテムを含む、新しい検索に適用されます。すでに受信した配列と前の結果 FindCount は、新たな検索が行われるまで再計算されません。すべてを除外する場合を除き、ルール -1、-1 を含むリストを選択しないでください。
- フィルターでは、FindType/FindTypeEx/FindTypesArrayEx、FindList、FindAtCoord、FindNotoriety、Count/CountEx、および拡張選択GetMobiles、GetWorldItems、UseType、 WaitTarget、Attack/AttackNearest/FindMan。 includeIgnored=true を指定すると、serial と type/hue の両方がバイパスされます。引数のない完全な列挙型 GetContent/GetEquipment、GetWorldItems()、および口頭の FindMobile(human,near,...) は、これらのルールを使用しません。
- GetIgnoreList は、明示的に追加された serial のみを返します。名前付きリストの行はこの配列には含まれません。 IgnoreReset は serial フィルター全体をクリアし、IgnoreOff(serial) は 1 つの serial 例外を削除します。名前付きルールは保持されます。引数なしの ClearIgnoreList() は両方のビューをクリアします。
- この状態は、クライアント プロファイル スクリプトの一般的な状態に属します。この変更は、この状態の他のスクリプトに影響します。設定は保存されたスナップショットに含まれます。ルールを変更した後、別のスクリプトは以前に取得したスナップショットを使用して検索を実行できます。次の検索では更新が表示されます。

<a name="uo-deleteignorelist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-deleteignorelist-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.AddIgnoreList("simple_skip", 0x0EED);
UO.Print("Calling UO.DeleteIgnoreList");
UO.DeleteIgnoreList("simple_skip");
```

<a name="uo-deleteignorelist-1セット全体を削除---直接スクリプト"></a>
#### 1。セット全体を削除 - 直接スクリプト

**引数と実行の流れ：**

- 一時的にのみ削除されます。他のリストとIgnore(serial)は保持されます。

```csharp
UO.AddIgnoreList("temporary", 0x0EED);
UO.SelectIgnoreList("temporary");
UO.DeleteIgnoreList("temporary");
var gold = UO.FindType(0x0EED, -1, "ground");
```

<a name="uo-deleteignorelist-2-1-つの-type-のすべての色付けを許可---スクリプト関数"></a>
#### 2。 1 つの type のすべての色付けを許可 - スクリプト関数

**引数と実行の流れ：**

- 両方のローブ ルールは削除されましたが、ゴールド ルールは残ります。別のタイプの一般ルール -1,type-any が追加された場合、それ自体は削除されません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddIgnoreList("sort", 0x1F03, 0);
    UO.AddIgnoreList("sort", 0x1F03, 0x0044);
    UO.AddIgnoreList("sort", 0x0EED);
    UO.DeleteIgnoreList("sort", 0x1F03);
    UO.SelectIgnoreList("sort");
    return null;
}
```

<a name="uo-deleteignorelist-3正確なカラールールのみを削除---スクリプトクラス"></a>
#### 3。正確なカラールールのみを削除 - スクリプトクラス

**引数と実行の流れ：**

- 68 = 0x0044: 数字の形式は同じです。染色されていないローブは引き続き除外されます。この type に hue=-1 を伴うルールがある場合、引き続き色 68 が除外されます。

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
        UO.AddIgnoreList("robes", 0x1F03, 0);
        UO.AddIgnoreList("robes", 0x1F03, 0x0044);
        UO.DeleteIgnoreList("robes", "0x1F03", 68);
        UO.SelectIgnoreList("robes");
        var robe = UO.FindType(0x1F03, 0x0044, "backpack");
        return null;
    }
}
```

---

<a name="uo-findanytype"></a>
## UO.FindAnyType

[Українська](UO-Topic-search#uo-findanytype) · [Русский](RU-UO-Topic-search#uo-findanytype) · [English](EN-UO-Topic-search#uo-findanytype) · [Deutsch](DE-UO-Topic-search#uo-findanytype) · [Français](FR-UO-Topic-search#uo-findanytype) · [Italiano](IT-UO-Topic-search#uo-findanytype) · [Español](ES-UO-Topic-search#uo-findanytype) · [繁體中文](ZH-TW-UO-Topic-search#uo-findanytype) · [日本語](JA-UO-Topic-search#uo-findanytype) · [한국어](KO-UO-Topic-search#uo-findanytype)

<a name="uo-findanytype-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.FindAnyType(object? arg0, object? arg1);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29, object? arg30);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29, object? arg30, object? arg31);
```

指定された graphic ボディの 1 つで最も近いロード済みの mobile を検索します。特定の種類の生き物を検索するために使用されます。このチームはチェストや地面にあるアイテムを探しません。FindType/FindList が必要です。

<a name="uo-findanytype-引数"></a>
### 引数

- `distance` — セル内の水平半径: 5 では、距離 0..5 が許可されます。距離は max(abs(dx),abs(dy)) なので、隣接する対角線も 1 です。デフォルトまたは数値が負の場合、無制限の検索ではなく UO.FindDistance() が使用されます。 0 は同じ X/Y セルを残します。ルートの長さではありません。障害物と床はこのパラメータではチェックされません。
- `type` — serial や graphic オブジェクトではなく、mobile ボディのグラフィック。数値 0..65534 または 16 進文字列 (例: 0x003B)。複数の値は、OR: 数値 5、文字列 "5|6"、または数値/数値文字列のフラット配列として結合されます。フラット配列と個々の引数を混在させることができます。値の順序に優先順位はありません。数値以外のトークンは除外されます。完全に間違ったマスクでは何も検出されません。ネストされた配列は数値ではないため、無効な要素として無視されます。多次元マスクはサポートされていません。
- `type2` — オプションの追加マスク type; typeと同じ形状。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type3` — オプションの追加マスク type; typeと同じ形状。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type4` — オプションの追加マスク type; typeと同じ形状。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type5` — オプションの追加マスク type; typeと同じ形状。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type6` — オプションの追加マスク type; typeと同じ形状。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type7` — オプションの追加マスク type; typeと同じ形状。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type8` — オプションの追加マスク type; typeと同じ形状。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type9` — オプションの追加マスク type; typeと同じ形状。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type10` — オプションの追加マスク type; typeと同じ形状。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type11` — オプションの追加マスク type; typeと同じ形状。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type12` — オプションの追加マスク type; typeと同じ形状。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type13` — オプションの追加マスク type; typeと同じ形状。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type14` — オプションの追加マスク type; typeと同じ形状。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type15` — オプションの追加マスク type; typeと同じ形状。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type16` — オプションの追加マスク type; typeと同じ形状。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type17` — オプションの追加マスク type; typeと同じ形状。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type18` — オプションの追加マスク type; typeと同じ形状。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type19` — オプションの追加マスク type; typeと同じ形状。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type20` — オプションの追加マスク type; typeと同じ形状。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type21` — オプションの追加マスク type; typeと同じ形状。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type22` — オプションの追加マスク type; typeと同じ形状。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type23` — オプションの追加マスク type; typeと同じ形状。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type24` — オプションの追加マスク type; typeと同じ形状。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type25` — オプションの追加マスク type; typeと同じ形状。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type26` — オプションの追加マスク type; typeと同じ形状。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type27` — オプションの追加マスク type; typeと同じ形状。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type28` — オプションの追加マスク type; typeと同じ形状。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type29` — オプションの追加マスク type; typeと同じ形状。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type30` — オプションの追加マスク type; typeと同じ形状。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type31` — オプションの追加マスク type; typeと同じ形状。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。

<a name="uo-findanytype-戻り値"></a>
### 戻り値

選択した mobile の int ～ serial、または適切なものがない場合は 0。これは graphic/type ではなく、ID、見つかったオブジェクトの数、または true/false: if (found != 0) { ... }、not found == true を使用します。見つかった ID は、UO.AddObject、UO.Attack、または UO.Follow に渡すことができますが、各ゲーム アクションは個別に呼び出されます。

<a name="uo-findanytype-動作"></a>
### 動作

- 検索では、クライアントによって既にダウンロードされているモバイルのみが読み取られます。破壊されたレコードとIgnoreは除外されます。呼び出し自体はターゲットを開いたり、攻撃したり、ターゲットに到達したり、サーバーにリモート オブジェクトを要求したりすることはありません。
- 距離は幾何学的な max(abs(dx),abs(dy)) であり、ルートの長さではありません。近接しているからといって、壁がないことや、別のフロアにアクセスできることは保証されません。返品時に状態が変わる場合がございます。
- ライフ、ステルス、視線は自動的にチェックされません。重要な場合は、GetMobiles と aliveOnly/visibleOnly または独自の小切手を使用します。サーバーが敵ステータスであっても、NPC は対象になりません。
- FindItem、FindCount、GetFoundItems は変更されません。これらのフィールドには、以前の他のコマンドの結果が含まれる場合があります。返された ID を直接使用してください。
- 2 から 32 までの引数: 距離と 31 マスク type まで。フラット配列を使用すると、より多くの値を渡すことができます。 type 以降の各値は、依然として body/type であり、hue や悪名ではありません。
- このコマンドには、Z、悪名、プレイヤーの人種、服装クラスのフィルターはありません。 Self は除外されません。自分の graphic がマスクに含まれ、self が Ignore に含まれていない場合、0 の距離でserial を取得できます。
- 最も近いものを選択します。等しい距離は、serial が小さいほど許可されます。 -1/any/0xFFFF/具象タイプのない空のマスクは 0 を与えます: コマンドには少なくとも 1 つの明示的な type が必要です。ほぼ特定の type ワイルドカードは無視されます。

<a name="uo-findanytype-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-findanytype-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.FindAnyType(10, 0x003B);
UO.Print("FindAnyType: " + Convert.ToString(result));
```

<a name="uo-findanytype-1希望するタイプの最も近いクリーチャーを保存---直接スクリプト"></a>
#### 1。希望するタイプの最も近いクリーチャーを保存 - 直接スクリプト

**引数と実行の流れ：**

- ID ではなく、0x003B - body。見つかった特定の mobile のクリーチャー - ID を返します。チームはZ、健康状態、または攻撃性をチェックしません。

```csharp
var creature = UO.FindAnyType(10, 0x003B);
if (Truth(creature != 0))
{
    UO.AddObject("creature", creature);
    UO.Print("Distance: " + Convert.ToString(UO.GetDistance(creature)));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findanytype-2ビューの配列と追加のビュー---スクリプト関数"></a>
#### 2。ビューの配列と追加のビュー - スクリプト関数

**引数と実行の流れ：**

- ボディとセパレートの0x000Cが合体します。 self が見つかった場合、この例では単純にアクションをスキップします。彼は次の候補者を探しているわけではない。リクエスト自体で self を除外するには、適切なフィルター GetMobiles を使用します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] bodies = new dynamic[checked((int)(0) + 1)];
    bodies[0] = 0x003B;
    var creature = UO.FindAnyType(18, bodies, 0x000C);
    if (Truth(creature != 0) && Truth(creature != Asc(UO.GetSerial("self"), 0)))
    {
        UO.AddObject("observed_creature", creature);
    }

    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findanytype-3最も近い目的のビューまでの距離を返す---スクリプト-クラス"></a>
#### 3。最も近い目的のビューまでの距離を返す - スクリプト クラス

**引数と実行の流れ：**

- body - graphic、半径 - 探索限界 X/Y。ヘルパーは距離または独自のコード -1 を返します。 UO.FindAnyType 自体は serial または 0 を返します。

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
        var distance = DistanceToBody(0x003B, 8);
        if (Truth(distance >= 0) && Truth(distance <= 3))
        {
            UO.Print("Creature is within three cells");
        }

        return null;
    }

    dynamic DistanceToBody(dynamic body, dynamic radius)
    {
        var found = UO.FindAnyType(radius, body);
        if (Truth(found == 0))
        {
            return -1;
        }

        return UO.GetDistance(found);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findatcoord"></a>
## UO.FindAtCoord

[Українська](UO-Topic-search#uo-findatcoord) · [Русский](RU-UO-Topic-search#uo-findatcoord) · [English](EN-UO-Topic-search#uo-findatcoord) · [Deutsch](DE-UO-Topic-search#uo-findatcoord) · [Français](FR-UO-Topic-search#uo-findatcoord) · [Italiano](IT-UO-Topic-search#uo-findatcoord) · [Español](ES-UO-Topic-search#uo-findatcoord) · [繁體中文](ZH-TW-UO-Topic-search#uo-findatcoord) · [日本語](JA-UO-Topic-search#uo-findatcoord) · [한국어](KO-UO-Topic-search#uo-findatcoord)

<a name="uo-findatcoord-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.FindAtCoord(object? arg0, object? arg1);
```

現在のマップの 1 つの正確な X/Y タイル上でロードされたワールド オブジェクトを検索します。

<a name="uo-findatcoord-引数"></a>
### 引数

- `X` — 水平ワールド座標、int 0..65535。必須;これらはコンテナ ウィンドウのピクセルではありません。
- `Y` は垂直世界座標、int 0..65535 です。必須。 Z、地図、type、半径には追加のオプションはありません。

<a name="uo-findatcoord-戻り値"></a>
### 戻り値

int - serial そのクライアントの結果リストで最初に一致した項目。 0: 一致しません。文字が欠落/削除されているか、座標が 0..65535 の外にあります。これはオブジェクトの ID であり、type、数量、または bool ではありません。すべての 32 ビットが保存されます。 == true や > 0 ではなく、!= 0 を確認してください。同じIDがFindItem()に書き込まれます。

<a name="uo-findatcoord-動作"></a>
### 動作

- このセル上のキャラクター自身を含む、地上およびモバイル上の削除されていないアイテムをチェックします。コンテナの中身や着用品は除外されます。それらの X/Y は世界座標とみなされません。シリアルはリストIgnoreから除外されます。
- 指定された X/Y におけるすべての Z 高さが適切です。 FindDistance と FindVertical は、この検索を正確なセルに限定しません。現在の世界のロードされたオブジェクトのみが表示されます。風景、静的、その他のマップは読み込まれません。パケットは送信されず、ターゲットは開かれず、アイテムは移動されません。
- 各呼び出しでは、まず前の検索がクリアされます。 FindCount() はオブジェクトをカウントし、FindFullQuantity() はスタック内のユニットを合計し (モバイルは 1 を追加します)、GetFoundItems() は見つかった serial を返します。アイテムが最初に検索され、次にモバイルが検索されます。コレクション内では、現在の列挙順序が適用されます。結果を置き換える次の検索のためにリストを保存します。
- 上記の選択順序とフィルターは、このクライアントの実装を説明しています。

<a name="uo-findatcoord-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-findatcoord-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.FindAtCoord(1445, 1690);
UO.Print("FindAtCoord: " + Convert.ToString(result));
```

<a name="uo-findatcoord-1-id---ダイレクト-スクリプトを-1-つ入手します"></a>
#### 1。 ID - ダイレクト スクリプトを 1 つ入手します

**引数と実行の流れ：**

- 1445 と 1690 は世界の X/Y の例です。これらをあなたのセルに置き換えてください。 ID は 1 つの serial を保存します。 HEXは16進数で出力します。 != 0 は、数量ではなく、結果の存在をチェックします。

```csharp
var id = UO.FindAtCoord(1445, 1690);
if (Truth(id != 0))
{
    UO.Print(Hex(id));
}
else
{
    UO.Print("No loaded object");
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findatcoord-2文字正方形上のすべてのオブジェクトを表示---スクリプト関数"></a>
#### 2。文字正方形上のすべてのオブジェクトを表示 - スクリプト関数

**引数と実行の流れ：**

- x/y は文字から読み取られます。 ids は現在の検索のリストを保存します。各 ID は、スタック全体を含む 1 つのオブジェクトを表します。 GetType(id) は graphic/body となります。アイテムが選択または使用されていません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX("self");
    var y = UO.GetY("self");
    UO.FindAtCoord(x, y);
    var ids = UO.GetFoundItems();
    foreach (var id in ids)
    {
        UO.Print(Hex(id) + " type=" + Hex(UO.GetType(id)));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findatcoord-3フル機能-countgraphicat---スクリプトクラス"></a>
#### 3。フル機能 CountGraphicAt - スクリプトクラス

**引数と実行の流れ：**

- CountGraphicAt(x, y, graphic) はセルを 1 回検索し、保存された ID を反復処理して、目的のグラフィックスを持つオブジェクトをカウントします。 graphic=0x0EED – ゴールド。 1 の合計や true/false ではなく、オブジェクト/スタックの数が返されます。 1 つのスタックが 1 つになります。関数は Main の後に完全に定義されます。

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
        var count = CountGraphicAt(1445, 1690, 0x0EED);
        UO.Print("Objects/stacks: " + Convert.ToString(count));
        return null;
    }

    dynamic CountGraphicAt(dynamic x, dynamic y, dynamic graphic)
    {
        UO.FindAtCoord(x, y);
        var ids = UO.GetFoundItems();
        var count = 0;
        foreach (var id in ids)
        {
            if (Truth(UO.GetType(id) == graphic))
            {
                count += 1;
            }
        }

        return count;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findbynotoriety"></a>
## UO.FindByNotoriety

[Українська](UO-Topic-search#uo-findbynotoriety) · [Русский](RU-UO-Topic-search#uo-findbynotoriety) · [English](EN-UO-Topic-search#uo-findbynotoriety) · [Deutsch](DE-UO-Topic-search#uo-findbynotoriety) · [Français](FR-UO-Topic-search#uo-findbynotoriety) · [Italiano](IT-UO-Topic-search#uo-findbynotoriety) · [Español](ES-UO-Topic-search#uo-findbynotoriety) · [繁體中文](ZH-TW-UO-Topic-search#uo-findbynotoriety) · [日本語](JA-UO-Topic-search#uo-findbynotoriety) · [한국어](KO-UO-Topic-search#uo-findbynotoriety)

<a name="uo-findbynotoriety-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.FindByNotoriety(object? arg0, object? arg1);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29, object? arg30);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29, object? arg30, object? arg31);
```

指定された悪名ステータスの 1 つを持つ最も近い他のキャラクター/NPC を検索します。最初に敵、味方、または観察対象を選択し、それから攻撃するか追跡するかを個別に決定する必要がある場合に便利です。

<a name="uo-findbynotoriety-引数"></a>
### 引数

- `distance` — セル内の水平半径: 5 では、距離 0..5 が許可されます。距離は max(abs(dx),abs(dy)) なので、隣接する対角線も 1 です。デフォルトまたは数値が負の場合、無制限の検索ではなく UO.FindDistance() が使用されます。 0 は同じ X/Y セルを残します。ルートの長さではありません。障害物と床はこのパラメータではチェックされません。
- `notoriety` — サーバーから受け取ったキャラクターとの関係ステータス: 0 — 不明、1 — 無実、2 — 味方、3 — 灰色、4 — 犯罪者、5 — 敵、6 — 殺人者、 7 - 無敵。数字は 1 つのステータスを意味します。 "5|6" または数値の配列 - 上記のいずれか。服の色やクラスではありません。負の数 (通常は -1)、0xFFFF、「任意」、空の文字列または空の配列は、このフィルターを個別に無効にします。有効な数値のない無効な文字列は誰も見つかりません。ステータスの順序によって優先度が設定されるわけではありません。 5 フィルターは、NPC/モンスターを自動的に選択するのではなく、敵を選択します。実際の値はサーバーによって異なります。複数の値は、OR: 数値 5、文字列 "5|6"、または数値/数値文字列のフラット配列として結合されます。フラット配列と個々の引数を混在させることができます。値の順序に優先順位はありません。数値以外のトークンは除外されます。完全に間違ったマスクでは何も検出されません。ネストされた配列は数値ではないため、無効な要素として無視されます。多次元マスクはサポートされていません。
- `notoriety2` - オプションの追加の悪名マスク。悪名と同じ形態。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety3` - オプションの追加の悪名マスク。悪名と同じ形態。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety4` - オプションの追加の悪名マスク。悪名と同じ形態。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety5` - オプションの追加の悪名マスク。悪名と同じ形態。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety6` - オプションの追加の悪名マスク。悪名と同じ形態。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety7` - オプションの追加の悪名マスク。悪名と同じ形態。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety8` - オプションの追加の悪名マスク。悪名と同じ形態。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety9` - オプションの追加の悪名マスク。悪名と同じ形態。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety10` - オプションの追加の悪名マスク。悪名と同じ形態。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety11` - オプションの追加の悪名マスク。悪名と同じ形態。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety12` - オプションの追加の悪名マスク。悪名と同じ形態。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety13` - オプションの追加の悪名マスク。悪名と同じ形態。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety14` - オプションの追加の悪名マスク。悪名と同じ形態。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety15` - オプションの追加の悪名マスク。悪名と同じ形態。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety16` - オプションの追加の悪名マスク。悪名と同じ形態。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety17` - オプションの追加の悪名マスク。悪名と同じ形態。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety18` - オプションの追加の悪名マスク。悪名と同じ形態。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety19` - オプションの追加の悪名マスク。悪名と同じ形態。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety20` - オプションの追加の悪名マスク。悪名と同じ形態。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety21` - オプションの追加の悪名マスク。悪名と同じ形態。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety22` - オプションの追加の悪名マスク。悪名と同じ形態。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety23` - オプションの追加の悪名マスク。悪名と同じ形態。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety24` - オプションの追加の悪名マスク。悪名と同じ形態。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety25` - オプションの追加の悪名マスク。悪名と同じ形態。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety26` - オプションの追加の悪名マスク。悪名と同じ形態。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety27` - オプションの追加の悪名マスク。悪名と同じ形態。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety28` - オプションの追加の悪名マスク。悪名と同じ形態。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety29` - オプションの追加の悪名マスク。悪名と同じ形態。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety30` - オプションの追加の悪名マスク。悪名と同じ形態。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety31` - オプションの追加の悪名マスク。悪名と同じ形態。 OR を介して以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。

<a name="uo-findbynotoriety-戻り値"></a>
### 戻り値

選択した mobile の int ～ serial、または適切なものがない場合は 0。これは graphic/type ではなく、ID、見つかったオブジェクトの数、または true/false: if (found != 0) { ... }、not found == true を使用します。見つかった ID は、UO.AddObject、UO.Attack、または UO.Follow に渡すことができますが、各ゲーム アクションは個別に呼び出されます。

<a name="uo-findbynotoriety-動作"></a>
### 動作

- 検索では、クライアントによって既にダウンロードされているモバイルのみが読み取られます。破壊されたレコードとIgnoreは除外されます。呼び出し自体はターゲットを開いたり、攻撃したり、ターゲットに到達したり、サーバーにリモート オブジェクトを要求したりすることはありません。
- 距離は幾何学的な max(abs(dx),abs(dy)) であり、ルートの長さではありません。近接しているからといって、壁がないことや、別のフロアにアクセスできることは保証されません。返品時に状態が変わる場合がございます。
- ライフ、ステルス、視線は自動的にチェックされません。重要な場合は、GetMobiles と aliveOnly/visibleOnly または独自の小切手を使用します。サーバーが敵ステータスであっても、NPC は対象になりません。
- FindItem、FindCount、GetFoundItems は変更されません。これらのフィールドには、以前の他のコマンドの結果が含まれる場合があります。返された ID を直接使用してください。
- 少なくとも 2 つの引数: 距離、悪名。最大 32: 半径と最大 31 のマスク。より多くの値を指定するには、フラット配列を 1 つの引数として渡します。フィルタの削除: -1/any/0xFFFF/空の文字列または空の配列を個別に削除します。特定のコードが隣り合ってリストされている場合、それらのコードには制限が適用されます。
- selfを除きます。差Zの限界としてUO.FindVertical()​​に準拠します。このコマンドにはパラメータ maxZ がありません。等しい場合、常に最も近いものを選択します - 小さい方 serial。悪名を経た後の議論は依然として悪名であり、最も近いものではなく、bodyでもありません。

<a name="uo-findbynotoriety-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-findbynotoriety-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.FindByNotoriety(12, "5|6");
UO.Print("FindByNotoriety: " + Convert.ToString(result));
```

<a name="uo-findbynotoriety-1最も近いターゲットを選択しその名前を保存します---直接スクリプト"></a>
#### 1。最も近いターゲットを選択し、その名前を保存します - 直接スクリプト

**引数と実行の流れ：**

- 保存した対戦相手は後で使用できます。この例では攻撃しません。現在の FindVertical は、ターゲットが X/Y に近い場合にも適用されます。

```csharp
var found = UO.FindByNotoriety(12, "5|6");
if (Truth(found != 0))
{
    UO.AddObject("opponent", found);
    UO.Print("Selected: " + UO.GetName(found));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findbynotoriety-2配列からのステータスのリストと別のコード---スクリプト関数"></a>
#### 2。配列からのステータスのリストと別のコード - スクリプト関数

**引数と実行の流れ：**

- 許可されるには敵が含まれます。別の 6 には殺人者が追加されます。ステータスは優先度によって並べ替えられるのではなく、結合されます。この例では、生存していることが判明した mobile への攻撃をリクエストしています。サーバー ルールによって何が許容されるかが決まります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] allowed = new dynamic[checked((int)(0) + 1)];
    allowed[0] = 5;
    var found = UO.FindByNotoriety(8, allowed, 6);
    if (Truth(found != 0) && !(Truth(UO.IsDead(found))))
    {
        UO.Attack(found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findbynotoriety-3完全等高探索関数---スクリプトクラス"></a>
#### 3。完全等高探索関数 - スクリプトクラス

**引数と実行の流れ：**

- radius — セル内の X/Y 半径。 FindVertical(0) には同じ Z が必要です。これは床や壁の検査ではありません。この関数は ID/0 を返し、最後にスクリプトの他の部分の設定を保存します。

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
        var found = FindOpponentAtSameLevel(10);
        if (Truth(found != 0))
        {
            UO.AddObject("same_level", found);
        }

        return null;
    }

    dynamic FindOpponentAtSameLevel(dynamic radius)
    {
        var previous = UO.FindVertical();
        try
        {
            UO.FindVertical(0);
            return UO.FindByNotoriety(radius, "5|6");
        }
        finally
        {
            UO.FindVertical(previous);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findcount"></a>
## UO.FindCount

[Українська](UO-Topic-search#uo-findcount) · [Русский](RU-UO-Topic-search#uo-findcount) · [English](EN-UO-Topic-search#uo-findcount) · [Deutsch](DE-UO-Topic-search#uo-findcount) · [Français](FR-UO-Topic-search#uo-findcount) · [Italiano](IT-UO-Topic-search#uo-findcount) · [Español](ES-UO-Topic-search#uo-findcount) · [繁體中文](ZH-TW-UO-Topic-search#uo-findcount) · [日本語](JA-UO-Topic-search#uo-findcount) · [한국어](KO-UO-Topic-search#uo-findcount)

<a name="uo-findcount-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.FindCount();
int UO.FindCount(object? arg0);
```

ID が渡された場合、指定されたスタック内の 1 の数を読み取ります。引数のない形式は、最後の検索のオブジェクトの数という別の意味を保持します。

<a name="uo-findcount-引数"></a>
### 引数

- `id` — 特定のオブジェクトのシリアル/ID: int、10 進数/16 進数の文字列、またはセットエイリアス self、backpack、lasttarget、lastobject または名前 AddObject。これはgraphic/typeではありません。オプションの引数。 ID が渡されると、この特定のアイテムの現在の金額が読み取られます。 finditem エイリアスは、最初の検索結果を明示的に選択します。引数を指定しないと、見つかったオブジェクトの数が返されます。

<a name="uo-findcount-戻り値"></a>
### 戻り値

int: FindCount(id) — 指定されたスタック内のユニットの数 (Amount);通常の単一アイテムの場合は 1、不明または削除されたアイテム、誤ったエイリアス、またはモバイルの場合は 0 となります。 ID のない FindCount() は、最後の検索でのオブジェクトの数です。Amount に関係なく、1 つのスタックが 1 つのオブジェクトとみなされます。たとえば、20、50、100 の 3 つのスタック: FindCount()=3、FindCount(2 番目のスタックのID)=50、FindFullQuantity()=170。

<a name="uo-findcount-動作"></a>
### 動作

- FindCount(id) は GetQuantity(id) の読み取りと同等で、検索はトリガーされず、FindItem/FindCount()/FindFullQuantity/GetFoundItems は変更されません。
- ID は、type ではなく、特定のアイテムの serial を意味します。数量の変更は、次回 FindCount(id) が呼び出されたときに反映されます。削除されたアイテムの数量は 0 です。別のスタックは自動的に検索されません。
- 引数なしの元の互換性は維持されます。 FindCount() はオブジェクトをカウントします。 FindQuantity() は見つかった 1 つのスタックを読み取り、FindFullQuantity() は最後の検索からのユニットを合計します。
- データは、このスクリプトの最後の通常検索に属します。 FindType と 1–5 引数、FindTypeEx、Count/CountEx/CountGround は結果を置き換えます。このスナップショットを変更するために、高度なフィルター処理された文字コマンドは必要ありません。
- 一致しない新しい検索では、FindItem、FindCount、FindFullQuantity がクリアされ、GetFoundItems がクリアされます。結果を単独で読み取るだけでは、新しい検索はトリガーされません。

<a name="uo-findcount-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-findcount-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
UO.FindType(0x0EED, -1, "backpack");
var result = UO.FindCount();
UO.Print("FindCount: " + Convert.ToString(result));
```

<a name="uo-findcount-1-id-による特定のスタック内の数量---直接スクリプト"></a>
#### 1。 ID による特定のスタック内の数量 - 直接スクリプト

**引数と実行の流れ：**

- id=0x40001234 は、serial スタックの例です。アイテムの ID をあなたのものに置き換えてください。
- 50 ユニットのスタックは 50 を返します。単品 - 1;不明 ID - 0。

```csharp
var amount = UO.FindCount("0x40001234");
UO.Print("Units: " + Convert.ToString(amount));
```

<a name="uo-findcount-2アイテムを検索して数量を読み取る---スクリプト関数"></a>
#### 2。アイテムを検索して数量を読み取る - スクリプト関数

**引数と実行の流れ：**

- FindType は、type ゴールド 0x0EED、任意の hue=-1、エリア backpack を受け取り、serial を返します。
- 返された serial 項目は FindCount に渡されます。 type 0x0EED自体はここでは転送できません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var units = UO.FindCount(item);
        UO.Print(Convert.ToString(units));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findcount-3最後のターゲットと保存された名前の数量はシナリオ-クラスです"></a>
#### 3。最後のターゲットと保存された名前の数量はシナリオ クラスです。

**引数と実行の流れ：**

- lasttarget はオブジェクトを示す必要があります。 AddObject は、この serial を selected_stack という名前で保存します。
- FindCount は名前を ID に解決し、金額を読み取ります。文字ターゲットが選択されている場合は、0 が返されます。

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
        var item = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(item)))
        {
            UO.AddObject("selected_stack", item);
            UO.Print(Convert.ToString(UO.FindCount("selected_stack")));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-findcount-4ゴールド検索結果の測定---直接スクリプト"></a>
#### 4。ゴールド検索結果の測定 - 直接スクリプト

**引数と実行の流れ：**

- type=0x0EED – ゴールド; color=-1 — 任意の hue; backpack - この形式のバックパックの直接の内容のみ FindType。
- int — 見つかった項目/文字の数、0 は一致しませんでした。 1000 ユニットの 1 つのスタックは 1 つのオブジェクトとしてカウントされます。これは単位の合計ではありません。 FindFullQuantity が必要です。

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindCount();
UO.Print(Convert.ToString(value));
```

<a name="uo-findcount-5項目と単位の比較---スクリプト機能"></a>
#### 5。項目と単位の比較 - スクリプト機能

**引数と実行の流れ：**

- 間に別の検索が呼び出されるまで、4 つの読み取りすべてが 1 つの検索に属します。
- たとえば、50 の 2 つのスタック: アイテム=2、最初のスタック=50、すべてのユニット=100;最初の ID には、1 つのスタックの一意の ID が含まれます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findcount-6次の検索まで結果を保存---スクリプト-クラス"></a>
#### 6。次の検索まで結果を保存 - スクリプト クラス

**引数と実行の流れ：**

- 最初の type は金で、2 番目の 0x0F7A は別のタイプの試薬です。新しいチームは全体的なショットを変更します。
- 保存された番号は最初の検索の番号のままです。 2 番目の読み取り値は、一致しない場合でも試薬に適用されます。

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindCount();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindCount()));
        return null;
    }
}
```

---

<a name="uo-finddistance"></a>
## UO.FindDistance

[Українська](UO-Topic-search#uo-finddistance) · [Русский](RU-UO-Topic-search#uo-finddistance) · [English](EN-UO-Topic-search#uo-finddistance) · [Deutsch](DE-UO-Topic-search#uo-finddistance) · [Français](FR-UO-Topic-search#uo-finddistance) · [Italiano](IT-UO-Topic-search#uo-finddistance) · [Español](ES-UO-Topic-search#uo-finddistance) · [繁體中文](ZH-TW-UO-Topic-search#uo-finddistance) · [日本語](JA-UO-Topic-search#uo-finddistance) · [한국어](KO-UO-Topic-search#uo-finddistance)

<a name="uo-finddistance-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.FindDistance();
void UO.FindDistance(object? arg0);
```

デフォルトの水平検索半径を読み取るか変更します。

<a name="uo-finddistance-引数"></a>
### 引数

- `value` - オプションのint。引数なし - 読み取り;値 — 設定。値は 0..255 の範囲に制限されます。マイナスはノーリミットではなく0になります。新しいランタイム: 18;復元された状態には異なる値が含まれる場合があります。小数はゼロに切り捨てられます。数値文字列 double/0x も使用できます。暗黙的な変換を回避するには、int を使用します。

<a name="uo-finddistance-戻り値"></a>
### 戻り値

引数なし: int は現在の制限 (セル内の距離) であり、ID、オブジェクトの数、または bool は見つかりません。 0 は失敗ではなくゼロ限界を意味します。値あり: void - 値なし。これはtrue/false や古い設定ではありません。インストールしたら、FindDistance() を読み取って、保存されている値を確認します。

<a name="uo-finddistance-動作"></a>
### 動作

- 距離: クライアント範囲の現在の参照点からの max(abs(dx), abs(dy))。対角線上の正方形は 1 つとしてカウントされます。境界線がオンになります。 0 の場合、同じ X/Y 上のオブジェクトのみが適しています。モバイルの移動の場合、距離にはステップのキューの最終位置が考慮されます。
- 設定は現在のスクリプトのランタイムに保存されます。そのプロシージャでは単一の値が使用されます。独立したランタイムには個別の設定があります。読み取りと書き込みでは、検索、FindItem/FindCount/GetFoundItems のクリア、パケットの送信、キャラクターの移動、または遠くのオブジェクトのロードはトリガーされません。
- FindTypeEx と FindTypesArrayEx は、地上で探索するときにこれらの制限を使用しますが、コンテナ内では使用しません。残りのフィルターは、type、hue、Ignore、およびロードされたオブジェクトの存在です。 FindAtCoord は両方の制限を無視します。拡張コマンドでは、明示的な距離/maxZ で設定をオーバーライドできます。このようなパラメータの -1 は、設定自体を -1 に設定するのではなく、設定を取得することを意味します。 FindList はコンテナを検索するときに Z もフィルタリングします。指定されたコンテナ例外は適用されません。
- 一時的に検索する前に、値を保存して、Finally に戻します。インストールは自動的にはキャンセルされません。最後に、正常に完了し、スクリプト エラーが捕捉された場合に動作します。非常停止をクリーニング機構として使用することはできません。

<a name="uo-finddistance-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-finddistance-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.FindDistance();
UO.Print("FindDistance: " + Convert.ToString(result));
```

<a name="uo-finddistance-1読み取り設定および範囲制限---直接スクリプト"></a>
#### 1。読み取り、設定、および範囲制限 - 直接スクリプト

**引数と実行の流れ：**

- 前回は実際の設定を保存します。 value:=5 は通常の制限を設定します。 1000は255までのリミットを示します。 Print は、引数なしの別の呼び出しとして結果を読み取ります。ようやく以前に戻ります。

```csharp
var previous = UO.FindDistance();
try
{
    UO.FindDistance(5);
    UO.Print(Convert.ToString(UO.FindDistance()));
    UO.FindDistance(1000);
    UO.Print(Convert.ToString(UO.FindDistance()));
}
finally
{
    UO.FindDistance(previous);
}
```

<a name="uo-finddistance-2-temporary-ground-search---script-function"></a>
#### 2。 Temporary Ground Search - Script Function

**引数と実行の流れ：**

- 前に呼び出しコードの設定を保存します。 5 は FindDistance のみを変更します。 2 番目の制限は変わりません。 0x0EED - ゴールドグラフィック、-1 - 任意の hue、Container=-1 - ワールド、false - コンテナ再帰なし。 ID - 1 serial; != 0 は空き状況を確認します。 FindCount はオブジェクト/スタック全体をカウントします。最後に、結果のリストではなく、設定を復元します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindDistance();
    try
    {
        UO.FindDistance(5);
        var id = UO.FindTypeEx(0x0EED, -1, -1, false);
        if (Truth(id != 0))
        {
            UO.Print(Hex(id) + ":" + Convert.ToString(UO.FindCount()));
        }
        else
        {
            UO.Print("0");
        }
    }
    finally
    {
        UO.FindDistance(previous);
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-finddistance-3フル機能-countgroundinrange---スクリプトクラス"></a>
#### 3。フル機能 CountGroundInRange - スクリプトクラス

**引数と実行の流れ：**

- CountGroundInRange(graphic, 半径, 高さ) は両方の制限を保存し、半径=5 と高さ=10 を設定し、graphic=0x0EED を探して、FindCount() を返します。スタックは 1 つのオブジェクトとみなされます。完全な関数は Main の後に与えられます。最終的には、リターンで終了する場合でも両方の制限を復元します。検索結果は引き続き利用可能です。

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
        var count = CountGroundInRange(0x0EED, 5, 10);
        UO.Print(Convert.ToString(count));
        return null;
    }

    dynamic CountGroundInRange(dynamic graphic, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypeEx(graphic, -1, -1, false);
            return UO.FindCount();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }
}
```

---

<a name="uo-findfullquantity"></a>
## UO.FindFullQuantity

[Українська](UO-Topic-search#uo-findfullquantity) · [Русский](RU-UO-Topic-search#uo-findfullquantity) · [English](EN-UO-Topic-search#uo-findfullquantity) · [Deutsch](DE-UO-Topic-search#uo-findfullquantity) · [Français](FR-UO-Topic-search#uo-findfullquantity) · [Italiano](IT-UO-Topic-search#uo-findfullquantity) · [Español](ES-UO-Topic-search#uo-findfullquantity) · [繁體中文](ZH-TW-UO-Topic-search#uo-findfullquantity) · [日本語](JA-UO-Topic-search#uo-findfullquantity) · [한국어](KO-UO-Topic-search#uo-findfullquantity)

<a name="uo-findfullquantity-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.FindFullQuantity();
```

最後の検索スナップショット内のユニットの合計数を読み取ります。

<a name="uo-findfullquantity-引数"></a>
### 引数

パラメータはありません。

<a name="uo-findfullquantity-戻り値"></a>
### 戻り値

int — 見つかったアイテムの合計 max(1, Amount);見つかった各文字は 1 を追加します。 0 一致しません。 50 を 2 スタックすると 100 が生成され、FindCount は 2 が生成されます。これは検索時のスナップショットであり、常に更新される量ではありません。

<a name="uo-findfullquantity-動作"></a>
### 動作

- データは、このスクリプトの最後の通常検索に属します。 FindType と 1–5 引数、FindTypeEx、Count/CountEx/CountGround は結果を置き換えます。このスナップショットを変更するために、高度なフィルター処理された文字コマンドは必要ありません。
- 一致しない新しい検索では、FindItem、FindCount、FindFullQuantity がクリアされ、GetFoundItems がクリアされます。結果を単独で読み取るだけでは、新しい検索はトリガーされません。

<a name="uo-findfullquantity-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-findfullquantity-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.FindFullQuantity();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findfullquantity-1ゴールド検索結果の測定---直接スクリプト"></a>
#### 1。ゴールド検索結果の測定 - 直接スクリプト

**引数と実行の流れ：**

- type=0x0EED – ゴールド; color=-1 — 任意の hue; backpack - この形式のバックパックの直接の内容のみ FindType。
- int — 見つかったアイテムの合計 max(1, Amount);見つかった各文字は 1 を追加します。 0 一致しません。 50 を 2 スタックすると 100 が生成され、FindCount は 2 が生成されます。これは検索時のスナップショットであり、常に更新される量ではありません。

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindFullQuantity();
UO.Print(Convert.ToString(value));
```

<a name="uo-findfullquantity-2項目と単位の比較---スクリプト機能"></a>
#### 2。項目と単位の比較 - スクリプト機能

**引数と実行の流れ：**

- 間に別の検索が呼び出されるまで、4 つの読み取りすべてが 1 つの検索に属します。
- たとえば、50 の 2 つのスタック: アイテム=2、最初のスタック=50、すべてのユニット=100;最初の ID には、1 つのスタックの一意の ID が含まれます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findfullquantity-3次の検索まで結果を保存---スクリプト-クラス"></a>
#### 3。次の検索まで結果を保存 - スクリプト クラス

**引数と実行の流れ：**

- 最初の type は金で、2 番目の 0x0F7A は別のタイプの試薬です。新しいチームは全体的なショットを変更します。
- 保存された番号は最初の検索の番号のままです。 2 番目の読み取り値は、一致しない場合でも試薬に適用されます。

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindFullQuantity();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindFullQuantity()));
        return null;
    }
}
```

---

<a name="uo-finditem"></a>
## UO.FindItem

[Українська](UO-Topic-search#uo-finditem) · [Русский](RU-UO-Topic-search#uo-finditem) · [English](EN-UO-Topic-search#uo-finditem) · [Deutsch](DE-UO-Topic-search#uo-finditem) · [Français](FR-UO-Topic-search#uo-finditem) · [Italiano](IT-UO-Topic-search#uo-finditem) · [Español](ES-UO-Topic-search#uo-finditem) · [繁體中文](ZH-TW-UO-Topic-search#uo-finditem) · [日本語](JA-UO-Topic-search#uo-finditem) · [한국어](KO-UO-Topic-search#uo-finditem)

<a name="uo-finditem-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.FindItem();
```

最後の通常検索の最初の結果の serial を読み取ります。

<a name="uo-finditem-引数"></a>
### 引数

パラメータはありません。

<a name="uo-finditem-戻り値"></a>
### 戻り値

最初に見つかったオブジェクトのint - serial/ID、結果がない場合は0。これは数値の serial ですが、FindType は 16 進文字列または空の文字列を返します。 type が戻りません。

<a name="uo-finditem-動作"></a>
### 動作

- データは、このスクリプトの最後の通常検索に属します。 FindType と 1–5 引数、FindTypeEx、Count/CountEx/CountGround は結果を置き換えます。このスナップショットを変更するために、高度なフィルター処理された文字コマンドは必要ありません。
- 一致しない新しい検索では、FindItem、FindCount、FindFullQuantity がクリアされ、GetFoundItems がクリアされます。結果を単独で読み取るだけでは、新しい検索はトリガーされません。

<a name="uo-finditem-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-finditem-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.FindItem();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-finditem-1ゴールド検索結果の測定---直接スクリプト"></a>
#### 1。ゴールド検索結果の測定 - 直接スクリプト

**引数と実行の流れ：**

- type=0x0EED – ゴールド; color=-1 — 任意の hue; backpack - この形式のバックパックの直接の内容のみ FindType。
- 最初に見つかったオブジェクトのint - serial/ID、結果がない場合は0。これは数値の serial ですが、FindType は 16 進文字列または空の文字列を返します。 type が戻りません。

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindItem();
UO.Print(Convert.ToString(value));
```

<a name="uo-finditem-2項目と単位の比較---スクリプト機能"></a>
#### 2。項目と単位の比較 - スクリプト機能

**引数と実行の流れ：**

- 間に別の検索が呼び出されるまで、4 つの読み取りすべてが 1 つの検索に属します。
- たとえば、50 の 2 つのスタック: アイテム=2、最初のスタック=50、すべてのユニット=100;最初の ID には、1 つのスタックの一意の ID が含まれます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-finditem-3次の検索まで結果を保存---スクリプト-クラス"></a>
#### 3。次の検索まで結果を保存 - スクリプト クラス

**引数と実行の流れ：**

- 最初の type は金で、2 番目の 0x0F7A は別のタイプの試薬です。新しいチームは全体的なショットを変更します。
- 保存された番号は最初の検索の番号のままです。 2 番目の読み取り値は、一致しない場合でも試薬に適用されます。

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindItem();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindItem()));
        return null;
    }
}
```

---

<a name="uo-findlist"></a>
## UO.FindList

[Українська](UO-Topic-search#uo-findlist) · [Русский](RU-UO-Topic-search#uo-findlist) · [English](EN-UO-Topic-search#uo-findlist) · [Deutsch](DE-UO-Topic-search#uo-findlist) · [Français](FR-UO-Topic-search#uo-findlist) · [Italiano](IT-UO-Topic-search#uo-findlist) · [Español](ES-UO-Topic-search#uo-findlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-findlist) · [日本語](JA-UO-Topic-search#uo-findlist) · [한국어](KO-UO-Topic-search#uo-findlist)

<a name="uo-findlist-c-のシグネチャ"></a>
### C# のシグネチャ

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

<a name="uo-findlist-引数"></a>
### 引数

- `list` — 空ではないセット AddFindList の名前。または数値 type のフラット配列。または、|、カンマ、セミコロン、またはスペースで区切られたタイプの文字列 (「0x0EED|0x0F7A」など)。配列/文字列型は、任意の hue を使用します。配列内の [type,hue] ペアはサポートされていません。 hue の場合は、名前付きセットを作成します。エントリの順序によって優先度が決まります。アイテムのグラフィック/type は、serial ではなく、body mobile です。通常、int 0..65535 (0x0EED を含む)。 -1 または 0xFFFF は、検索時に任意の type を意味します。エントリごとに 1 つの値を指定します。いくつかのタイプは個別の呼び出しによって追加されます。
- `container` — デフォルト - 1: ルートコンテナがキャラクターであるアイテム (ネストされたバッグや装備を含む)。 「my」=-1。 ground、「ground」、UO.Ground()、数値0 または 1 で世界を選択します: self を除く地上およびモバイルのアイテム。コンテナ >1 の「backpack」または serial は、再帰なしで直接コンテンツのみを検索します。オブジェクトのエイリアスは serial に解決されます。エイリアスが間違っていると 0 となる可能性があるため、事前に GetSerial で確認してください。
- `distance` — max(abs(dx),abs(dy)) によるセルの非負の半径。対角 - 1 つのセル。検索 ground に有効です。コンテナの直接の内容は距離によって制限されません。デフォルトでは、負の引数を指定すると、UO.FindDistance() が使用されます。 0 - 同じX/Y。
- `notoriety` — デフォルト - 1、任意のコード。単一の数値、文字列「5|6」、または数値のフラット配列で、許可される携帯電話コードを指定します。このフィルターではアイテムが除外されます。コード: 0 不明、1 無実、2 味方、3 灰色、4 犯罪者、5 敵、6 殺人者、7 無敵。関係の意味はサーバーによって決定されます。特定のコードのない空のマスク /any/-1 には制限がありません。ワイルドカードとコードを混合する場合、特定のコードには制限が残ります。数値以外のトークンは、有効なトークンの次に無視されます。誤ったトークンだけのマスクでは何も見つかりません。
- `nearest` — デフォルトの false。 false/0: リストエントリの優先順位が最初で、次に優先順位が低くなります serial。 true/1: 最初に距離、次に録画優先、次にserial。これは命令であり、追加のフィルターではありません。
- `maxZ` — Z とキャラクターの間の許容される絶対差 (両端を含む)。デフォルトまたは負の引数は UO.FindVertical() です。 0 は同じ Z のみを許可します。明示的な serial コンテナ >1 の場合、ロードされたコンテナの Z を取得します (コンテナがない場合は、Z のもの)。他のモードの場合 - Z 候補。ガンプ内の物の座標は世界の高さではありません。
- `includeIgnored` — デフォルトでは、false: このランタイムの Ignore からの serial は除外されます。 true/1 はこの検索にのみ含まれ、Ignore はクリアされません。

<a name="uo-findlist-戻り値"></a>
### 戻り値

string: 最初の結果の 16 進数 - serial (例: "0x40000011")、または一致するものがなかった場合は空の文字列 ""。これは type ではなく ID、数量ではなく bool です。チェック結果 != "" であり、結果 == true ではありません。通常の空ではないクエリでは、FindItem は同じ ID 番号、FindCount() - 個別のオブジェクトの数、GetFoundItems() - それらの数値 serial の配列を格納します。

<a name="uo-findlist-動作"></a>
### 動作

- 1 から 7 の位置引数。スキップできるのは尾部のみです。 maxZ を指定するには、前述の引数を明示的に渡します。検索はローカルにロードされた状態に基づいて同期的に行われます。つまり、コンテナを開いたり、コンテンツをロードしたり、見通し線や可用性をチェックしたり、攻撃したりしません。
- 各オブジェクトは、複数のルールに一致する場合でも、一度だけ組み込まれます。その優先順位は、最初に一致したエントリです。不明な名前は型文字列として解析されようとします。読み取れない type/hue は変換エラーを引き起こします。
- 空ではないクエリは、選択前に前の FindItem/FindCount/GetFoundItems をクリアします。一致しないと空の結果が残ります。例外: 空の配列または空の文字列リストは、検索前に "" を返し、以前の結果を保持します。このような呼び出しの後は、FindCount を新しい結果としてカウントしないでください。
- AddFindList/ClearFindList/DeleteFindList の定義を変更しても、すでに見つかったセットは変更されません。このランタイムの他の検索は FindItem と配列全体を置き換えるため、ネストされた検索の前に GetFoundItems を保存します。
- 定義は、指定されたスクリプト ランタイムの状態になります。独立した他のランタイムには独自のセットがあります。 IDE ウィンドウを閉じても、これらのルールはクリアされません。これは設定ファイルやグローバル ゲーム オブジェクトのリストではありません。
- AddFindList はエントリを最後に追加します。繰り返しは削除されません。キットを再プロビジョニングするには、まず ClearFindList("name") を呼び出します。定義を変更しても、すでに受信したFindItem/FindCount/GetFoundItemsはクリアされません。
- レコードにはテキスト フィールドが保存されます。数値リテラル 0x0EED は「3821」として保存され、文字列「0x0EED」は「0x0EED」として保存されます。検索では両方のオプションが数値に変換され、DeleteFindList は保存されたテキストを比較します。追加時も削除時も同じフォームを使用してください。
- FindList の不明な名前は空の登録セットではありません。エンジンはそれを数値型のリストとして解析しようとします。数値以外の名前を使用すると、変換エラーが発生します。最後のエントリを削除した後、その名前を検索する前に新しいセットを作成してください。

<a name="uo-findlist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-findlist-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.FindList(new[] { 0x0EED }, "backpack");
UO.Print("FindList: " + Convert.ToString(result));
```

<a name="uo-findlist-1優先度によってリソースを選択し1-つのスタックを転送---直接スクリプト"></a>
#### 1。優先度によってリソースを選択し、1 つのスタックを転送 - 直接スクリプト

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

<a name="uo-findlist-2-2-つの悪名のうち最も近い-mobile-を保存---スクリプト関数"></a>
#### 2。 2 つの悪名のうち最も近い mobile を保存 - スクリプト関数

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

<a name="uo-findlist-3配列から複数の種類の株を数える---スクリプト-クラス"></a>
#### 3。配列から複数の種類の株を数える - スクリプト クラス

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

---

<a name="uo-findman"></a>
## UO.FindMan

[Українська](UO-Topic-search#uo-findman) · [Русский](RU-UO-Topic-search#uo-findman) · [English](EN-UO-Topic-search#uo-findman) · [Deutsch](DE-UO-Topic-search#uo-findman) · [Français](FR-UO-Topic-search#uo-findman) · [Italiano](IT-UO-Topic-search#uo-findman) · [Español](ES-UO-Topic-search#uo-findman) · [繁體中文](ZH-TW-UO-Topic-search#uo-findman) · [日本語](JA-UO-Topic-search#uo-findman) · [한국어](KO-UO-Topic-search#uo-findman)

<a name="uo-findman-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.FindMan();
dynamic UO.FindMan(object? arg0);
dynamic UO.FindMan(object? arg0, object? arg1);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

知名度、距離、身長、体格、および hue から 1 つの serial を見つけます。自動攻撃を行わずにターゲットを事前に選択するために使用されます。

<a name="uo-findman-引数"></a>
### 引数

- `notoriety` — サーバーから受け取ったキャラクターとの関係ステータス: 0 — 不明、1 — 無実、2 — 味方、3 — 灰色、4 — 犯罪者、5 — 敵、6 — 殺人者、 7 - 無敵。数字は 1 つのステータスを意味します。 "5|6" または数値の配列 - 上記のいずれか。服の色やクラスではありません。負の数 (通常は -1)、0xFFFF、「任意」、空の文字列または空の配列は、このフィルターを個別に無効にします。有効な数値のない無効な文字列は誰も見つかりません。ステータスの順序によって優先度が設定されるわけではありません。 5 フィルターは、NPC/モンスターを自動的に選択するのではなく、敵を選択します。実際の値はサーバーによって異なります。
- `distance` — セル内の水平半径: 5 では、距離 0..5 が許可されます。距離は max(abs(dx),abs(dy)) なので、隣接する対角線も 1 です。デフォルトまたは数値が負の場合、無制限の検索ではなく UO.FindDistance() が使用されます。 0 は同じ X/Y セルを残します。ルートの長さではありません。障害物と床はこのパラメータではチェックされません。
- デフォルトでは、`nearest` - true/1 - 最も近く、等距離であればserial が小さくなります。 false/0 - クライアントのリストの一番遠いものではなく、最初のものです。
- `maxZ` — 最大腹筋 (Z ターゲット - キャラクターの Z) を含み、Z ワールドの単位。これはフロアやセル X/Y の数ではありません。 maxZ=4 と Z プレーヤー 10 により、Z が 6..14 をターゲットにすることができます。 0 にはまったく同じ高さが必要です。デフォルトでは、負の数値の場合、UO.FindVertical() が使用されます。階段では、Z に相当するターゲットを排除できます。たとえわずかな違い Z であっても、床へのアクセスのしやすさを証明するものではありません。
- `body` - 特定のキャラクターのID や着用している鎧のtype ではなく、キャラクターの身体/NPC のグラフィック。数値、16 進文字列、文字列 "0x0190|0x0191"、または数値の配列。 0x0190 (400) - 人間の男性。 0x0191 (401) - 人間の女性。マスクは両方の体を結合します。リストには、他の種族、ゴースト、または変身は自動的には含まれません。標準グラフィックボディタイプの表。負の数 (デフォルトでは -1)、0xFFFF、「任意」、空の文字列または空の配列単独 - 任意の本体。有効な番号のない不明なテキストは空の結果を生成します。
- `color` — mobile 自体の色相: int または数値/16 進文字列。負の数 (デフォルトでは -1) および 0xFFFF - 任意の hue; 0 は正確に hue 0 であり、値ではありません。悪評の帯の色や衣服の色合いではありません。このパラメータは、着用されているアイテムの色をチェックしません。
- `includeSelf` - true/1 は、他のフィルターの対象となる self を許可します。 false/0 はデフォルトで除外されます。 Ignoreはselfにも適用されます。

<a name="uo-findman-戻り値"></a>
### 戻り値

int serial、または 0 結果なし。 ID を確認してください != 0;それはboolではなく、量でもありません。 FindItem/FindCount/GetFoundItems は変化せず、攻撃も開始しません。

<a name="uo-findman-動作"></a>
### 動作

- ローカル検索: ダウンロード済みのモバイルのみ。 Ignore が考慮されます。 self は、それをサポートするコマンド内の明示的な includeSelf=true を除き、除外されます。コンテナやアイテムはモバイルではありません。
- 条件は同時に適用されます (AND)。 body/悪評内の有効な代替案は、OR を通じて結合されます。 FindItem、FindCount、GetFoundItems の検索は変わりません。
- body/notoriety では、有効な番号を持つマスクはこれらを使用します: "any|5" は依然として 5 に制限します。有効な数値の隣にある空白/無効な要素は無視されます。制限がない場合は、-1 を個別に渡します。このルールを classMask に適用しないでください。不明なクラス名はリスト全体を拒否します。
- チームは世界のエリアを開拓したり、ゴールまで走ったり、ルートの通行可能性を確認したりしません。選択とサーバーの処理の間に、世界の状態が変化する可能性があります。
- true および 1 を渡すことは、フラグ、false および 0 と同様に同等です。他のゼロ以外の数値も true に変換されますが、8/9 は別個のモードではありません。明確な true/false を使用します。
- 正確な順序: 知名度、距離、最も近い、maxZ、body、色、includeSelf。 AttackNearestやGetMobilesとは異なります。
- パラメータ classMask、aliveOnly、visibleOnly はありません。必要に応じて、見つかった ID を個別に確認してください。すべての生きている/表示されているものの中から選択するには、GetMobiles を使用して、最も近い死んだものが他のものを隠さないようにします。

<a name="uo-findman-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-findman-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.FindMan(2, 12);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findman-1最も近い味方を見つけて保存---直接スクリプト"></a>
#### 1。最も近い味方を見つけて保存 - 直接スクリプト

**引数と実行の流れ：**

- 2 - 味方、12 - 半径。残り: 最も近い=true、maxZ=FindVertical()、任意のbody/hue、selfは除外されます。チームはターゲットを救うだけで、攻撃はしません。

```csharp
var ally = UO.FindMan(2, 12);
if (Truth(ally == 0))
{
    return null;
}
UO.AddObject("ally_nearby", ally);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findman-2さらにアクションを起こす前に各条件を指定する---スクリプト関数"></a>
#### 2。さらにアクションを起こす前に各条件を指定する - スクリプト関数

**引数と実行の流れ：**

- IsDead チェックは個別に実行されました。 body はボディを指定します。 bodyHue=-1 は、hue に限定されません。このチームは服装で分類していません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = 5;
    var radius = 8;
    dynamic nearest = true;
    var height = 4;
    var bodies = "0x0190|0x0191";
    var bodyHue = -1;
    dynamic includeMe = false;
    var enemy = UO.FindMan(status, radius, nearest, height, bodies, bodyHue, includeMe);
    if (Truth(enemy != 0))
    {
        if (Truth(UO.IsDead(enemy) == 0))
        {
            UO.Attack(enemy);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findman-3特定の-hue-で最初の-mobile-を検索します---スクリプト-クラス"></a>
#### 3。特定の hue で最初の mobile を検索します - スクリプト クラス

**引数と実行の流れ：**

- 最初の -1 は悪名を無効にし、2 番目の -1 は body を無効にします。 3 番目の位置の false は並べ替えをオフにします。最後の false には self が含まれません。衣装の色合いはチェックしておりません。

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
        var chosenHue = 0x0455;
        var mobile = UO.FindMan(-1, 10, false, 8, -1, chosenHue, false);
        if (Truth(mobile == 0))
        {
            return null;
        }

        UO.AddObject("body_hue_match", mobile);
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findmobile"></a>
## UO.FindMobile

[Українська](UO-Topic-search#uo-findmobile) · [Русский](RU-UO-Topic-search#uo-findmobile) · [English](EN-UO-Topic-search#uo-findmobile) · [Deutsch](DE-UO-Topic-search#uo-findmobile) · [Français](FR-UO-Topic-search#uo-findmobile) · [Italiano](IT-UO-Topic-search#uo-findmobile) · [Español](ES-UO-Topic-search#uo-findmobile) · [繁體中文](ZH-TW-UO-Topic-search#uo-findmobile) · [日本語](JA-UO-Topic-search#uo-findmobile) · [한국어](KO-UO-Topic-search#uo-findmobile)

<a name="uo-findmobile-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.FindMobile();
int UO.FindMobile(object? arg0);
int UO.FindMobile(object? arg0, object? arg1);
int UO.FindMobile(object? arg0, object? arg1, object? arg2);
int UO.FindMobile(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.FindMobile(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

ジョイント文字列フィルターを使用して、ロードされた最も近い 1 つのキャラクター/クリーチャーを検索します。プレイヤー本人は対象外となります。

<a name="uo-findmobile-引数"></a>
### 引数

- `stateFilter` - 通常はすべて / 生きている / 死んでいます。オプション。実装内のすべての引数はフィルター文字列であるため、1 つの引数で複数の単語を組み合わせることができます。
- `rangeFilter` - 通常、すべて / 近い (0..4) / 中 (5..9) / 遠い (10 から合計半径まで)。この位置では数値半径は受け入れられません。全体の制限は UO.FindDistance(value) を通じて変化します。
- `verticalFilter` - すべて / 上 / 下。上:candidate.Z > self.Z、下:candidate.Z < self.Z。これはフロアまたは Z の数値許容差ではありません。
- `directionOrKind` — 4 つの引数を持つフォームの 4 番目の位置: all、北/南/東/西、または人間/NPC/Mob。複合文字列も可能です。
- `directionFilter` — 5 つの引数を持つフォームの 4 番目の位置: all または比較 X/Y 北/南/東/西。これはself を基準とした相対的な位置であり、視点の方向ではありません。
- `kindFilter` - 5 番目の位置: すべて / 人間 / NPC / Mob。人間には男性と女性のボディが含まれます: 0x0190 - 男性の人間、0x0191 - 女性の人間、および標準的なエルフ/ガーゴイルとゴーストのボディ。完全なリスト: 人間。 NPC - IsNpc と人間。暴徒 - IsNpc で人間ではありません。モンスターや女性という言葉は受け入れられません。

<a name="uo-findmobile-戻り値"></a>
### 戻り値

int: 1 つの mobile の serial、または一致しない場合は 0。それは数量でも、配列でも、type や bool でもありません。チェックが見つかりました != 0 は結果が存在することを意味します。比較が見つかりました == true は C# では無効です: int は bool と比較できません。

<a name="uo-findmobile-動作"></a>
### 動作

- UO.FindMobile: 0 ～ 5 引数に適用されます。欠落している末尾の引数はすべてです。各引数には、スペース、タブ、カンマ、セミコロン、| で区切られた 1 つの単語または複数の単語を含めることができます。または+。すべての条件は AND を通じて結合されます。記号 |ここではORという意味ではありません。
- 検索はダウンロードされたモバイルのみを参照し、self を除外し、距離を最大 (1、UO.FindDistance()) に制限します。距離は、ルール max(abs(dx), abs(dy)) に従って測定されます。対角線上の正方形は 1 つとしてカウントされます。移動するオブジェクトの場合、距離にはステップのキューが考慮され、X/Y/Z の比較により現在の座標が読み取られます。
- 適切なものの中から最も近いものが選択されます。等距離 - 小さい serial。 true/false、カウントまたは配列ではなく、int serial または 0 を返します。
- UO.FindMobile は FindItem/FindCount/GetFoundItems を変更せず、Ignore および UO.FindVertical を適用せず、視認性、通行可能性、視線をチェックしません。リモート オブジェクトを移動したり、ターゲットにしたり、ロードしたりすることはありません。
- 数値の半径/Z/方向、モンスター、北東、北西、南東、南西という単語はフィルターではありません。未知の単語があると、候補をチェックするときにエラーが発生します。候補者がいない場合、このセクションは実行されない可能性があります。斜めのエリアの場合は北東などを組み合わせます。数値検証の場合は、見つかったオブジェクトのプロパティまたは UO.GetMobiles() を使用します。

<a name="uo-findmobile-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-findmobile-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.FindMobile("all", "all", "above");
UO.Print("FindMobile: " + Convert.ToString(result));
```

<a name="uo-findmobile-1検索と結果の確認---直接スクリプト"></a>
#### 1。検索と結果の確認 - 直接スクリプト

**引数と実行の流れ：**

- すべて合格、すべて合格: オブジェクトの高さは厳密にキャラクターの Z よりも大きいです。等しい Z は適切ではありません。
- 0 はプロパティが読み取られる前に処理されます。 Print は ID、名前と身長を示します。ゲームアクションはトリガーされません。

```csharp
var found = UO.FindMobile("all", "all", "above");
if (Truth(found == 0))
{
    UO.Print("No matching mobile");
    return null;
}
UO.Print("ID: " + Convert.ToString(found) + " | Name: " + UO.GetName(found));
UO.Print("Z: " + Convert.ToString(UO.GetZ(found)) + " | Self Z: " + Convert.ToString(UO.GetZ("self")));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findmobile-2条件と時間半径の組み合わせ---スクリプト関数"></a>
#### 2。条件と時間半径の組み合わせ - スクリプト関数

**引数と実行の流れ：**

- 18 - 外部制限。生きている、近い、すべて、すべて、モブは協力条件を設定します。近い場合は 4 までの範囲、中程度 - 5..9、遠い場合 - 10 までです。
- 最後に、正常に完了するかエラーが処理された場合に、前の半径を返します。このスクリプトはワールドの読み込みを拡張しません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindDistance();
    try
    {
        UO.FindDistance(18);
        var found = UO.FindMobile("alive", "near", "all", "all", "mob");
        if (Truth(found != 0))
        {
            UO.Print("Match: " + Convert.ToString(found));
            UO.Print("Distance: " + Convert.ToString(UO.GetDistance(found)));
        }
        else
        {
            UO.Print("No match in the loaded area");
        }
    }
    finally
    {
        UO.FindDistance(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findmobile-3複合フィルタの完全な関数---スクリプト-クラス"></a>
#### 3。複合フィルタの完全な関数 - スクリプト クラス

**引数と実行の流れ：**

- 文字列「north east」がヘルパーに渡されます。これらは 1 つのリクエストの複数の条件であり、異なる目標を順番に検索するものではありません。
- FindAndDescribe は完全に宣言されます。ターゲットやキャラクターを変更せずにID/0を返します。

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
        var id = FindAndDescribe("north east");
        UO.Print("Returned ID: " + Convert.ToString(id));
        return null;
    }

    dynamic FindAndDescribe(dynamic filters)
    {
        var id = UO.FindMobile(filters);
        if (Truth(id == 0))
        {
            UO.Print("Nothing matched: " + filters);
            return 0;
        }

        UO.Print(UO.GetName(id) + " | " + Convert.ToString(id));
        return id;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-findmobile-4生き物を見つけて正確な距離を個別に確認する---直接スクリプト"></a>
#### 4。生き物を見つけて正確な距離を個別に確認する - 直接スクリプト

**引数と実行の流れ：**

- alive/all/all/all/mob - サポートされている 5 つのポジション。距離 2 は、最も近い結果が得られた後にチェックされます。
- このようなスクリプトは、クリーチャーへのパスをチェックせず、移動を開始しません。

```csharp
var found = UO.FindMobile("alive", "all", "all", "all", "mob");
if (Truth(found == 0))
{
    UO.Print("No loaded creature");
    return null;
}
if (Truth(UO.GetDistance(found) <= 2))
{
    UO.Print("Creature within two tiles: " + Convert.ToString(found));
}
else
{
    UO.Print("Nearest creature is farther away");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

---

<a name="uo-findnotoriety"></a>
## UO.FindNotoriety

[Українська](UO-Topic-search#uo-findnotoriety) · [Русский](RU-UO-Topic-search#uo-findnotoriety) · [English](EN-UO-Topic-search#uo-findnotoriety) · [Deutsch](DE-UO-Topic-search#uo-findnotoriety) · [Français](FR-UO-Topic-search#uo-findnotoriety) · [Italiano](IT-UO-Topic-search#uo-findnotoriety) · [Español](ES-UO-Topic-search#uo-findnotoriety) · [繁體中文](ZH-TW-UO-Topic-search#uo-findnotoriety) · [日本語](JA-UO-Topic-search#uo-findnotoriety) · [한국어](KO-UO-Topic-search#uo-findnotoriety)

<a name="uo-findnotoriety-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.FindNotoriety(object? arg0, object? arg1);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

別の mobile を 1 つずつ body/type と許可された悪名を探します。正しい態度を備えた特定の種類のキャラクターが必要な場合に適しています。高度な形状を使用すると、半径、高さ、hue を制限できます。これは単なるオブジェクトの選択であり、攻撃ではありません。

<a name="uo-findnotoriety-引数"></a>
### 引数

- `type` — 1 つの本文数値 graphic または 16 進文字列。着用アイテムのserial、type、およびアレイではありません。 0x0190 (400) - 人間の男性、0x0191 (401) - 人間の女性。これらは異なる精度のフィルターです。 2 つの body には個別の呼び出し、またはマスクを使用した GetMobiles が必要です。 -1 または 0xFFFF - 任意のボディ。
- `notoriety` — サーバーから受け取ったキャラクターとの関係ステータス: 0 — 不明、1 — 無実、2 — 味方、3 — 灰色、4 — 犯罪者、5 — 敵、6 — 殺人者、 7 - 無敵。数字は 1 つのステータスを意味します。 "5|6" または数値の配列 - 上記のいずれか。服の色やクラスではありません。負の数 (通常は -1)、0xFFFF、「任意」、空の文字列または空の配列は、このフィルターを個別に無効にします。有効な数値のない無効な文字列は誰も見つかりません。ステータスの順序によって優先度が設定されるわけではありません。 5 フィルターは、NPC/モンスターを自動的に選択するのではなく、敵を選択します。実際の値はサーバーによって異なります。複数の値は、OR: 数値 5、文字列 "5|6"、または数値/数値文字列のフラット配列として結合されます。フラット配列と個々の引数を混在させることができます。値の順序に優先順位はありません。数値以外のトークンは除外されます。完全に間違ったマスクでは何も検出されません。ネストされた配列は数値ではないため、無効な要素として無視されます。多次元マスクはサポートされていません。 2 引数の数値形式の特徴: 負のコードのみがフィルターを無効にし、数値 0xFFFF はリテラル コードとみなされ、通常は誰も見つかりません。
- `distance` — セル内の水平半径: 5 では、距離 0..5 が許可されます。距離は max(abs(dx),abs(dy)) なので、隣接する対角線も 1 です。デフォルトまたは数値が負の場合、無制限の検索ではなく UO.FindDistance() が使用されます。 0 は同じ X/Y セルを残します。ルートの長さではありません。障害物と床はこのパラメータではチェックされません。
- `nearest` - false/0 デフォルト: ワールド列挙順で最初に一致します。最も近いまたは小さい ID が保証されません。 true/1: 等しい場合、より小さいserial に最も近い。
- `maxZ` — 最大腹筋 (Z ターゲット - キャラクターの Z) を含み、Z ワールドの単位。これはフロアやセル X/Y の数ではありません。 maxZ=4 と Z プレーヤー 10 により、Z が 6..14 をターゲットにすることができます。 0 にはまったく同じ高さが必要です。デフォルトでは、負の数値の場合、UO.FindVertical() が使用されます。階段では、Z に相当するターゲットを排除できます。たとえわずかな違い Z であっても、床へのアクセスのしやすさを証明するものではありません。
- `color` — mobile 自体の色相: int または数値/16 進文字列。負の数 (デフォルトでは -1) および 0xFFFF - 任意の hue; 0 は正確に hue 0 であり、値ではありません。悪評の帯の色や衣服の色合いではありません。このパラメータは、着用されているアイテムの色をチェックしません。
- `container` - デフォルトでは存在しません: 世界。指定した場合、ground/"ground"/UO.Ground()、数値 0/1、および -1/"my" は、この特定のコマンドで互換性のあるワールド指定として受け入れられます。明示的な serial コンテナまたは "backpack" は 0 を返します。コンテナ内にモバイルはありません。物事の検索を追加しません。

<a name="uo-findnotoriety-戻り値"></a>
### 戻り値

選択した mobile の int ～ serial、または適切なものがない場合は 0。これは graphic/type ではなく、ID、見つかったオブジェクトの数、または true/false: if (found != 0) { ... }、not found == true を使用します。見つかった ID は、UO.AddObject、UO.Attack、または UO.Follow に渡すことができますが、各ゲーム アクションは個別に呼び出されます。

<a name="uo-findnotoriety-動作"></a>
### 動作

- 検索では、クライアントによって既にダウンロードされているモバイルのみが読み取られます。破壊されたレコードとIgnoreは除外されます。呼び出し自体はターゲットを開いたり、攻撃したり、ターゲットに到達したり、サーバーにリモート オブジェクトを要求したりすることはありません。
- 距離は幾何学的な max(abs(dx),abs(dy)) であり、ルートの長さではありません。近接しているからといって、壁がないことや、別のフロアにアクセスできることは保証されません。返品時に状態が変わる場合がございます。
- ライフ、ステルス、視線は自動的にチェックされません。重要な場合は、GetMobiles と aliveOnly/visibleOnly または独自の小切手を使用します。サーバーが敵ステータスであっても、NPC は対象になりません。
- 2 から 7 までの引数。 maxZ を送信するには、以前の距離と最も近い距離を指定する必要があります。このコマンドで複数の悪名を得るには、2 番目の引数で単一マスク「5|6」またはフラット配列を使用します。 3 番目の引数は距離であり、2 番目のステータスではありません。
- 形式上の重要な違い: NUMERIC の悪名を伴う 2 つの引数がブリッジを呼び出します。FindNotoriety、古い FindItem/FindCount/GetFoundItems が破棄され、すべての一致が記録されます。 2 つの STRING/ARARY 引数、および 3..7 引数を持つフォームは、同じ Find* フィールドを保持して、ID のみを返します。拡張クエリの結果として FindCount を読み取らないでください。
- すべての形式で self と Ignore が除外され、制限 Z が使用されます。ライブ/可視フィルターがあり、視線がありません。一致しない場合は 0 が返されます。 type/距離/maxZ/color が読み取れない場合、変換エラーが発生します。

<a name="uo-findnotoriety-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-findnotoriety-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.FindNotoriety(0x0190, 5);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findnotoriety-1敵の評判を持つ男女を数える---直接スクリプト"></a>
#### 1。敵の評判を持つ男女を数える - 直接スクリプト

**引数と実行の流れ：**

- 0x0190 (400) は男性の人体、0x0191 (401) は女性の人体です。 5 - 敵。各呼び出しは 1 つの body を受け取ります。文字列 0x0190|0x0191 は、この位置ではサポートされていません。現在のFindDistance/FindVerticalが使用されます。
- 2 回目の呼び出し以降、FindItem/FindCount/GetFoundItems は女性の身体のみを指します。最初の数量は menCount に保存されます。返される男性/女性は番号ではなく、最初の serial または 0 です。このようなボディを持つ NPC も結果に含めることができます。この 2 つのbody にはゴーストやその他の種族は含まれません。

```csharp
var man = UO.FindNotoriety(0x0190, 5);
var menCount = UO.FindCount();
var woman = UO.FindNotoriety(0x0191, 5);
var womenCount = UO.FindCount();
UO.Print("Male humans: " + Convert.ToString(menCount));
UO.Print("Female humans: " + Convert.ToString(womenCount));
UO.Print("Total humans: " + Convert.ToString(menCount + womenCount));
```

<a name="uo-findnotoriety-2-2-つの高さ制限ステータスのうち最も近いもの---スクリプト関数"></a>
#### 2。 2 つの高さ制限ステータスのうち最も近いもの - スクリプト関数

**引数と実行の流れ：**

- 最初のパラメータの -1 — 任意の本文。 -1 6番目 - 任意のhue。 ground - 平和。 FindCount はこのフォーム以降更新されていません。使用が見つかりました。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindNotoriety(-1, "5|6", 12, true, 4, -1, "ground");
    if (Truth(found != 0))
    {
        UO.AddObject("near_enemy", found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findnotoriety-3-2-番目のパラメータのステータスの配列---シナリオ-クラス"></a>
#### 3。 2 番目のパラメータのステータスの配列 - シナリオ クラス

**引数と実行の流れ：**

- 配列には 2 つのコードが含まれています。末尾の引数が欠落している場合は、現在の半径/Z、最も近い=false、および任意の hue を意味します。これはエントリ UO.FindNotoriety(type,5,6) ではありません。そこには 6 が半径になります。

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
        dynamic[] allowed = new dynamic[checked((int)(1) + 1)];
        allowed[0] = 5;
        allowed[1] = 6;
        var found = UO.FindNotoriety(0x0191, allowed);
        if (Truth(found != 0))
        {
            UO.AddObject("allowed_mobile", found);
            UO.Print("Selected ID: " + Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findquantity"></a>
## UO.FindQuantity

[Українська](UO-Topic-search#uo-findquantity) · [Русский](RU-UO-Topic-search#uo-findquantity) · [English](EN-UO-Topic-search#uo-findquantity) · [Deutsch](DE-UO-Topic-search#uo-findquantity) · [Français](FR-UO-Topic-search#uo-findquantity) · [Italiano](IT-UO-Topic-search#uo-findquantity) · [Español](ES-UO-Topic-search#uo-findquantity) · [繁體中文](ZH-TW-UO-Topic-search#uo-findquantity) · [日本語](JA-UO-Topic-search#uo-findquantity) · [한국어](KO-UO-Topic-search#uo-findquantity)

<a name="uo-findquantity-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.FindQuantity();
```

最初の検索結果の現在の数量を読み取ります。

<a name="uo-findquantity-引数"></a>
### 引数

パラメータはありません。

<a name="uo-findquantity-戻り値"></a>
### 戻り値

int - アイテムの現在の金額。serial FindItem、既存のキャラクターの場合は 1、紛失/削除されたオブジェクトの場合は 0 です。他の見つかったスタックは累積されません。 FindFullQuantity とは異なり、呼び出されたときに現在のオブジェクトから数量が読み取られます。

<a name="uo-findquantity-動作"></a>
### 動作

- データは、このスクリプトの最後の通常検索に属します。 FindType と 1–5 引数、FindTypeEx、Count/CountEx/CountGround は結果を置き換えます。このスナップショットを変更するために、高度なフィルター処理された文字コマンドは必要ありません。
- 一致しない新しい検索では、FindItem、FindCount、FindFullQuantity がクリアされ、GetFoundItems がクリアされます。結果を単独で読み取るだけでは、新しい検索はトリガーされません。

<a name="uo-findquantity-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-findquantity-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.FindQuantity();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findquantity-1ゴールド検索結果の測定---直接スクリプト"></a>
#### 1。ゴールド検索結果の測定 - 直接スクリプト

**引数と実行の流れ：**

- type=0x0EED – ゴールド; color=-1 — 任意の hue; backpack - この形式のバックパックの直接の内容のみ FindType。
- int - アイテムの現在の金額。serial FindItem、既存のキャラクターの場合は 1、紛失/削除されたオブジェクトの場合は 0 です。他の見つかったスタックは累積されません。 FindFullQuantity とは異なり、呼び出されたときに現在のオブジェクトから数量が読み取られます。

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindQuantity();
UO.Print(Convert.ToString(value));
```

<a name="uo-findquantity-2項目と単位の比較---スクリプト機能"></a>
#### 2。項目と単位の比較 - スクリプト機能

**引数と実行の流れ：**

- 間に別の検索が呼び出されるまで、4 つの読み取りすべてが 1 つの検索に属します。
- たとえば、50 の 2 つのスタック: アイテム=2、最初のスタック=50、すべてのユニット=100;最初の ID には、1 つのスタックの一意の ID が含まれます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findquantity-3次の検索まで結果を保存---スクリプト-クラス"></a>
#### 3。次の検索まで結果を保存 - スクリプト クラス

**引数と実行の流れ：**

- 最初の type は金で、2 番目の 0x0F7A は別のタイプの試薬です。新しいチームは全体的なショットを変更します。
- 保存された番号は最初の検索の番号のままです。 2 番目の読み取り値は、一致しない場合でも試薬に適用されます。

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindQuantity();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindQuantity()));
        return null;
    }
}
```

---

<a name="uo-findtype"></a>
## UO.FindType

[Українська](UO-Topic-search#uo-findtype) · [Русский](RU-UO-Topic-search#uo-findtype) · [English](EN-UO-Topic-search#uo-findtype) · [Deutsch](DE-UO-Topic-search#uo-findtype) · [Français](FR-UO-Topic-search#uo-findtype) · [Italiano](IT-UO-Topic-search#uo-findtype) · [Español](ES-UO-Topic-search#uo-findtype) · [繁體中文](ZH-TW-UO-Topic-search#uo-findtype) · [日本語](JA-UO-Topic-search#uo-findtype) · [한국어](KO-UO-Topic-search#uo-findtype)

<a name="uo-findtype-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.FindType(object? arg0);
string UO.FindType(object? arg0, object? arg1);
string UO.FindType(object? arg0, object? arg1, object? arg2);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
```

クライアントが既にダウンロードしたアイテムやキャラクターの中から検索します。タイプ、色、コンテナ、距離、および追加のフィルターによって検索できます。結果は、選択したオブジェクトの 16 進文字列 serial です。空の文字列は一致しないことを意味します。このコマンド自体はコンテナを開けたり、アイテムを拾ったり、見つけたターゲットを攻撃したりしません。

<a name="uo-findtype-引数"></a>
### 引数

- `type` - 1 つの graphic 項目または body 文字: 整数または数値文字列。 0x0EED - ゴールド; 0x0190 (400) - 人間の男性。 0x0191 (401) - 人間の女性。 type 0x0190 には 0x0191 は含まれません。両方の性別のキャラクターをリストするには、body="0x0190|0x0191" とともに GetMobiles を使用します。マスクはこの 1 つの引数 FindType には渡されません。負の値または 0xFFFF を指定すると、タイプ フィルタがクリアされます。
- `color` - 色相/色: 整数または数値文字列。 -1 または 0xFFFF は任意の色を意味します。 0 - 具体的には hue 0。 2 引数形式の特徴: 2 番目の行「ground」、「backpack」、「my」は、色の代わりに検索領域を選択します。 「my」は、ロードされたサブコンテナのバイパスを有効にします。
- `container` - 検索エリア: 「ground」 - 世界、「backpack」 - バックパックの最上位レベル、「my」 - 短い形式でロードされたサブコンテナを含むバックパック。コンテナの serial または保存されたオブジェクトの名前を渡すこともできます。コンテナは自動的には開きません。引数の拡張形式 7–14 は、指定されたコンテナーの直接の内容を反復処理し、再帰フラグを持ちません。
- `range` — 4 つの引数形式の 4 番目の引数: セル内の距離。負の値には一般設定 FindDistance が使用されます。 0 は、同じセル上の一致のみを残します。コンテナ内のアイテムの場合、ワールド内でのコンテナの位置が考慮されます。
- `distance` — 5 つの引数の形式での位置 4 のセル内の距離。 -1 は FindDistance を使用します。 0 以上の数値は、明示的な制限を設定します。これはルートの長さではなく、検索半径です。
- `recursive` - 5 つの引数の形式の 5 番目の引数のみ: 1/true - ロードされたサブコンテナも検索します。 0/false - 最上位のみ。これは悪名ではありません。 6 引数形式に変更すると、位置 5 の意味が変わります。
- `notoriety` — 引数形式 6 ～ 14 内の 5 の位置。キャラクターの評判: 0 不明、1 無実、2 味方、3 攻撃可能、4 犯罪者、5 敵、6 殺人者、7 無敵。数値、文字列「3|6」、または値の配列を渡すことができます。 -1、0xFFFF、または「any」はフィルターを無効にします。フィルターがアクティブな場合、アイテムは除外されます。それらには悪名がありません。
- `nearest` - 位置 6: 1/true - 最も近い適切な文字を選択し、拡張形式では 7–14 - 許可されたタイプの最も近い候補。距離が等しい場合は、serial が使用されます。 0/false は検索順序を保持します。 6 引数形式では、項目の検索を進めるときに通常の項目検索順序が使用されます。
- `maxZ` - 位置 7: 自身のキャラクターとの最大絶対 Z 高さの差。 0 - 同じ高さ。 -1 は FindVertical を奪います。コンテナ内のアイテムについては、コンテナの高さがチェックされます。階数ではありません。
- `mobileOnly` — 位置 8: 1/true — キャラクターとモブのみを残します。 0/false - アイテムも許可します。引数がない場合は、false。
- `itemOnly` — 位置 9: 1/true — オブジェクトのみを残します。 0/false - 文字も許可されます。不足している場合は、false。 mobileOnly=true と itemOnly=true を同時に実行すると、空の結果が得られます。
- `includeIgnored` — 位置 10: 1/true — IgnoreList からのオブジェクトを許可します。 0/false - それらを除外します。デフォルトはfalseです。 IgnoreList コマンド自体は変わりません。
- `includeSelf` — ポジション 11: 1/true — 候補 mobile の中で独自のキャラクターを許可します。 0/false - 除外します。デフォルトはfalseです。アイテムには影響しません。
- `aliveOnly` - 位置 12: 1/true - 死亡したキャラクターを除外します。 0/false - 両方の状態を許可します。デフォルトはfalseです。このフィルターはアイテムの健全性をチェックしません。
- `visibleOnly` - ポジション 13: 1/true - ポジティブチェック IsVisible が必要です。 0/false - 使用しないでください。デフォルトはfalseです。このコマンドは依然として、クライアントに既知のオブジェクトに対してのみ機能します。
- `nameMask` — 位置 14: 名前のテキスト部分、大文字と小文字は区別されません。文字列「orc|troll」では、2 つの一致のいずれかが許可されます。区切り文字にはカンマやセミコロンも使用できます。空の文字列、「any」または「-1」はフィルターを削除します。これは部分文字列検索であり、正規表現や * を使用したマスクではありません。引数が欠落している場合、フィルターは無効になります。

<a name="uo-findtype-戻り値"></a>
### 戻り値

string: たとえば、「0x40001234」。何も見つからない場合は - ""。結果を空の文字列と比較して確認します。見つかったオブジェクトの数やオブジェクトまでのステップ数と混同しないでください。

<a name="uo-findtype-動作"></a>
### 動作

- 1–14 引数を持つフォームがありますが、これはパラメータが任意に省略された 1 つの長い署名ではありません。正確な構文行を選択します。引数は位置的に渡されます。
- フォーム 1–5 は通常の検索を使用し、結果のリスト FindItem/FindCount/ を更新します。フォーム 6–14 の場合は、返された文字列を直接使用します。文字フィルタリングは別の方法で行われ、これらの共有値の更新は保証されません。
- 短い形式の場合、デフォルトでは、再帰なしで、ワールド、任意の色、距離 FindDistance が検索されます。文字列「my」は、サブコンテナを備えたバックパックを表す特別な短縮形です。
- 引数が 6 つの形式では、まず一致する文字を探します。悪名フィルターと適切なキャラクターが存在しない場合でも、オブジェクトの検索は可能です。フォーム 7–14 は、解決された候補を結合し、追加のフィルターを適用します。
- 引数の数が 5 つから 6 つになったことは特に重要です。再帰的引数は悪評に置き換えられ、最も近い引数が 6 番目の引数になります。位置 5 の値 1 は、再帰的走査ではなく、無害であることを意味します。

<a name="uo-findtype-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-findtype-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.FindType(0x0EED, -1, "backpack");
UO.Print("FindType: " + Convert.ToString(result));
```

<a name="uo-findtype-1バックパックのトップレベルでゴールドを見つけ結果の不足を処理します---直接スクリプト"></a>
#### 1。バックパックのトップレベルでゴールドを見つけ、結果の不足を処理します - 直接スクリプト

**引数と実行の流れ：**

- 1: type=0x0EED - ゴールドを探しています。
- 2: color=-1 — 任意の hue。
- 3:container="backpack" - バックパックの直接の内容のみ。
- gold は文字列 serial を受け取ります。 gold="" チェックは、見つからない項目と見つかった項目を区別します。 Info (金色) は情報を表示します。金は動かない。

```csharp
var gold = UO.FindType(0x0EED, -1, "backpack");
if (Truth(gold == ""))
{
    UO.Print("Gold was not found in the loaded backpack");
}
else
{
    UO.Print("Gold serial: " + gold);
    UO.Info(gold);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findtype-2ロードされたバックパックバッグ内のアイテムを再帰的に検索---スクリプト機能"></a>
#### 2。ロードされたバックパックバッグ内のアイテムを再帰的に検索 - スクリプト機能

**引数と実行の流れ：**

- 1: wantedType には graphic 0x0EED が含まれます。
- 2: -1 はカラーフィルターを削除します。
- 3: 「backpack」はルートコンテナを選択します。
- 4: -1 は現在の FindDistance を使用します。
- 5: recursive=1 はサブコンテナの走査を有効にします。これは 5 つの引数の形式です。サーバーがまだ送信していない閉じたバッグの内容は、この方法ではロードされません。
- AddObject は、結果を確認した後のみ、見つかった serial を found_gold という名前で保存します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var wantedType = 0x0EED;
    var recursive = 1;
    var found = UO.FindType(wantedType, -1, "backpack", -1, recursive);
    if (Truth(found != ""))
    {
        UO.AddObject("found_gold", found);
        UO.Print("Saved object: " + found);
    }
    else
    {
        UO.Print("No matching item in loaded containers");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findtype-3-2-つの評判のいずれかに最も近いキャラクターを見つける---シナリオ-クラス"></a>
#### 3。 2 つの評判のいずれかに最も近いキャラクターを見つける - シナリオ クラス

**引数と実行の流れ：**

- 1: body=-1 は、任意の body を許可します。
- 2: color=-1 は任意の色を許可します。
- 3: 「ground」はロードされたワールド オブジェクトを意味します。
- 4: radius=10 は、距離を 10 セルに制限します。
- 5: 評判="3|6" - 攻撃可能または殺人者。それは悪評であって、再帰的なものではありません。
- 6: 最も近い=1 は、最も近いものを選択するように求めます。レピュテーション フィルターでは項目が除外されます。この例は情報を表示するだけであり、ターゲットを攻撃しません。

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
        var body = -1;
        var radius = 10;
        var reputation = "3|6";
        var nearest = 1;
        var found = UO.FindType(body, -1, "ground", radius, reputation, nearest);
        if (Truth(found != ""))
        {
            UO.Print("Matching mobile: " + found);
            UO.Info(found);
        }
        else
        {
            UO.Print("No matching mobile within the radius");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-findtype-4-14-個のパラメータすべて-適切な名前を持つライブ表示mob---直接スクリプト"></a>
#### 4。 14 個のパラメータすべて: 適切な名前を持つライブ表示Mob - 直接スクリプト

**引数と実行の流れ：**

- 1 body=-1 と 2 hue=-1 は種類や色を限定しません。
- 3scope="ground" - 世界中を検索します。 4 半径=5 - 5 セル以内。
- 5 評判=-1 はあらゆる悪名を許可します。 6 最も近い=1 は最も近いものを選択します。
- 7 maxZ=16 では、最大 16 単位の絶対高低差が許容されます。
- 8 mobileOnly=1 にはアイテムが含まれません。 9 itemOnly=0 はMob を禁止しません。
- 10 includeIgnored=0 は、IgnoreList の効果を保持します。
- 11 includeSelf=0 はあなたのキャラクターを除外します。
- 12 aliveOnly=1 および 13 visibleOnly=1 は、表示されている候補を生かしたままにします。
- 14 names="orc|troll" には、クライアントがすでに知っている名前の部分文字列 orc または troll が必要です。すべてのフィルターは同時に実行する必要があります。

```csharp
var body = -1;
var hue = -1;
var scope = "ground";
var radius = 5;
var reputation = -1;
var nearest = 1;
var maxZ = 16;
var mobileOnly = 1;
var itemOnly = 0;
var includeIgnored = 0;
var includeSelf = 0;
var aliveOnly = 1;
var visibleOnly = 1;
var names = "orc|troll";
var found = UO.FindType(body, hue, scope, radius, reputation, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly, visibleOnly, names);
if (Truth(found == ""))
{
    UO.Print("No loaded mobile satisfies every filter");
}
else
{
    UO.Print("Selected serial: " + found);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findtype-5バックパック検索の短縮形---スクリプト機能"></a>
#### 5。バックパック検索の短縮形 - スクリプト機能

**引数と実行の流れ：**

- 1 wantedType=0x0EED はゴールドです。
- 2 "my" は 2 つの引数形式の特別な文字列です。バックパックを選択し、再帰と任意の色を含みます。 Here the second argument is not hue.
- 最上位の場合は、「my」の代わりに「backpack」を渡します。世界のために - 「ground」。逆に2番目の番号はカラーフィルターになります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var wantedType = 0x0EED;
    var found = UO.FindType(wantedType, "my");
    if (Truth(found != ""))
    {
        UO.Print("Found in backpack or a loaded subcontainer: " + found);
    }
    else
    {
        UO.Print("Nothing found");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

---

<a name="uo-findtypeex"></a>
## UO.FindTypeEx

[Українська](UO-Topic-search#uo-findtypeex) · [Русский](RU-UO-Topic-search#uo-findtypeex) · [English](EN-UO-Topic-search#uo-findtypeex) · [Deutsch](DE-UO-Topic-search#uo-findtypeex) · [Français](FR-UO-Topic-search#uo-findtypeex) · [Italiano](IT-UO-Topic-search#uo-findtypeex) · [Español](ES-UO-Topic-search#uo-findtypeex) · [繁體中文](ZH-TW-UO-Topic-search#uo-findtypeex) · [日本語](JA-UO-Topic-search#uo-findtypeex) · [한국어](KO-UO-Topic-search#uo-findtypeex)

<a name="uo-findtypeex-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.FindTypeEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

コンテナまたは地面で 1 つのグラフィックと色を検索し、見つかった 1 つ ID を返します。

<a name="uo-findtypeex-引数"></a>
### 引数

- `ObjType` - グラフィック/body、serial アイテムではありません。 0..65534 - 特定のグラフィックス。 -1 または 0xFFFF - 任意。このクライアントの他のネガティブな int もフィルターを削除します。
- `Color` — アイテムの数ではなく色相。 0 - 塗装されていないオブジェクト。 -1 または 0xFFFF - 任意の hue。他のネガintもカラーフィルターを取り外します。
- `Container` - グランド: UO.Ground()、0、-1、0xFFFFFFFF または文字列 ground。バックパック: 紐 backpack またはその serial。 10 進数/16 進数 serial および名前 AddObject が受け入れられます。 my は、装備や付属のバッグを含むキャラクターのインベントリ全体を選択します。不明な名前を使用するとスクリプト エラーが発生します。結果の serial を確認します。明示的な 0 はグランドを選択します。 ground/backpack という名前は、コマンド ファミリによって異なる数値指定よりも明確です。
- `InSub` - 必須 true/false (1/0)。 false - 特定のコンテナの直接の内容。 true – ネストされたバッグもロードされました。地球にとって、再帰は何も変わりません。 my はすでにすべてのキャラクターのインベントリを選択しています。

<a name="uo-findtypeex-戻り値"></a>
### 戻り値

int: serial ローカル走査順序で最初に一致します。一致するものがない場合は、0。 graphic、カウント、配列、またはbool ではありません。結果 == true または結果 == 1 ではなく、結果 != 0 を確認してください。スタックは 1 つのオブジェクトとみなされます。モバイル - 1 つのオブジェクトと 1 つのユニット。順序は近さを意味するものではなく、検索間で保証されません。

<a name="uo-findtypeex-動作"></a>
### 動作

- 4 つの位置引数がすべて必要です。オプションの引数はありません。
- Earth はこのスクリプトの FindDistance と FindVertical を使用し、self を除外し、適切なアイテムとモバイルを含めます。特定のコンテナ内の検索には、これらの距離/高さの制限は適用されません。どちらの場合も、Ignore と破壊されたオブジェクトは除外されます。
- バイパスの前に、FindItem、FindCount、FindFullQuantity、GetFoundItems はクリアされます。次に、それらはこの検索に関連付けられます。空の検索では、ゼロと空の配列が残ります。 FindFullQuantityは、モバイルの場合、アイテムの最大(1、金額)を1までにまとめます。 FindQuantity は現在の数量 FindItem を読み取ります。別の検索後も前のリストが必要な場合は、GetFoundItems を保存します。
- Bridge はロードされたアイテムを 1 回通過し、陸地が選択されている場合は Mobile を通過します。タイプ、色、および少なくとも 1 つのコンテナが一致する必要があります。複数の条件を満たしている場合でも、1 つのオブジェクトは 1 回としてカウントされます。組み合わせごとに世界を完全に横断することを繰り返すことはありません。
- クライアントが受信したデータのみが読み取られます。コンテナが開かず、マップセルがロードされず、転送も行われません。結果が空であっても、サーバー上のチェストが空であることは証明されません。アクティブなリンクが必要な場合は、Connected を確認してください。検索自体がローカル状態を読み取ります。
- 最初のローカル一致はここに保存されます。不明な名前では検索がバックパックに切り替わりません。 Ground は 0 も受け入れます。あなたのFindDistanceデフォルト18、最大255。以上がこのお客様の特徴です。

<a name="uo-findtypeex-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-findtypeex-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.FindTypeEx(0x0EED, -1, "backpack", false);
UO.Print("FindTypeEx: " + Convert.ToString(result));
```

<a name="uo-findtypeex-1直接のバックパックの内容---直接のスクリプト"></a>
#### 1。直接のバックパックの内容 - 直接のスクリプト

**引数と実行の流れ：**

- 0x0EED - ゴールド、-1 - 任意の hue; backpack/false にはネストされたバッグは含まれません。 3 行は、0x を除いた 16 進数の最初の ID、オブジェクトの数、および 1 の合計を出力します。 20 と 50 の 2 つのスタック: オブジェクト 2、ユニット 70。

```csharp
var item = UO.FindTypeEx(0x0EED, -1, "backpack", false);
UO.Print(Hex(item));
UO.Print(Convert.ToString(UO.FindCount()));
UO.Print(Convert.ToString(UO.FindFullQuantity()));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findtypeex-2常時地上捜索機能---スクリプト機能"></a>
#### 2。常時地上捜索機能 - スクリプト機能

**引数と実行の流れ：**

- 半径=5 と高さ=10 はFindGoldNearSelf 内で動作します。最終的には、リターンまたはエラーの場合でも両方の制限を復元します。この関数は serial gold または 0 を返します。出力前に != 0 を主にチェックします。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = FindGoldNearSelf(5, 10);
    if (Truth(item != 0))
    {
        UO.Print(Hex(item));
    }
    else
    {
        UO.Print("Empty");
    }

    return null;
}

dynamic FindGoldNearSelf(dynamic radius, dynamic height)
{
    var oldDistance = UO.FindDistance();
    var oldVertical = UO.FindVertical();
    try
    {
        UO.FindDistance(radius);
        UO.FindVertical(height);
        return UO.FindTypeEx(0x0EED, -1, UO.Ground(), false);
    }
    finally
    {
        UO.FindDistance(oldDistance);
        UO.FindVertical(oldVertical);
    }
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findtypeex-3コンテナ名とネストされたバッグ---スクリプト-クラス"></a>
#### 3。コンテナ名とネストされたバッグ - スクリプト クラス

**引数と実行の流れ：**

- GetSerial は backpack を許可します。ゼロをチェックすると、ランダムなグラウンド選択が防止されます。 AddObject は ID を search_bag として保存します。 trueには入れ子バッグが含まれます。 GetFoundItems は別の配列を保存します。 IsObjectExists は ID ごとに再チェックします。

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
        var bag = UO.GetSerial("backpack");
        if (Truth(bag != "0x00000000"))
        {
            UO.AddObject("search_bag", bag);
            UO.FindTypeEx(0x0EED, -1, "search_bag", true);
            var items = UO.GetFoundItems();
            foreach (var item in items)
            {
                if (Truth(UO.IsObjectExists(item)))
                {
                    UO.Print(Hex(item));
                }
            }
        }

        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findtypesarrayex"></a>
## UO.FindTypesArrayEx

[Українська](UO-Topic-search#uo-findtypesarrayex) · [Русский](RU-UO-Topic-search#uo-findtypesarrayex) · [English](EN-UO-Topic-search#uo-findtypesarrayex) · [Deutsch](DE-UO-Topic-search#uo-findtypesarrayex) · [Français](FR-UO-Topic-search#uo-findtypesarrayex) · [Italiano](IT-UO-Topic-search#uo-findtypesarrayex) · [Español](ES-UO-Topic-search#uo-findtypesarrayex) · [繁體中文](ZH-TW-UO-Topic-search#uo-findtypesarrayex) · [日本語](JA-UO-Topic-search#uo-findtypesarrayex) · [한국어](KO-UO-Topic-search#uo-findtypesarrayex)

<a name="uo-findtypesarrayex-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.FindTypesArrayEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

1 回の走査で、さまざまなグラフィック、色、コンテナを検索し、見つかったもの ID を返します。完全なリストは GetFoundItems を介して読み取られます。

<a name="uo-findtypesarrayex-引数"></a>
### 引数

- `ObjTypes` - グラフィック/body、serial アイテムではありません。 0..65534 - 特定のグラフィックス。 -1 または 0xFFFF - 任意。このクライアントの他のネガティブな int もフィルターを削除します。
- `Colors` — アイテムの数ではなく色相。 0 - 塗装されていないオブジェクト。 -1 または 0xFFFF - 任意の hue。他のネガintもカラーフィルターを取り外します。
- `Containers` - グランド: UO.Ground()、0、-1、0xFFFFFFFF または文字列 ground。バックパック: 紐 backpack またはその serial。 10 進数/16 進数 serial および名前 AddObject が受け入れられます。 my は、装備や付属のバッグを含むキャラクターのインベントリ全体を選択します。不明な名前を使用するとスクリプト エラーが発生します。結果の serial を確認します。明示的な 0 はグランドを選択します。 ground/backpack という名前は、コマンド ファミリによって異なる数値指定よりも明確です。
- `InSub` - 必須 true/false (1/0)。 false - 特定のコンテナの直接の内容。 true – ネストされたバッグもロードされました。地球にとって、再帰は何も変わりません。 my はすでにすべてのキャラクターのインベントリを選択しています。

<a name="uo-findtypesarrayex-戻り値"></a>
### 戻り値

int: serial ローカル走査順序で最初に一致します。一致するものがない場合は、0。 graphic、カウント、配列、またはbool ではありません。結果 == true または結果 == 1 ではなく、結果 != 0 を確認してください。スタックは 1 つのオブジェクトとみなされます。モバイル - 1 つのオブジェクトと 1 つのユニット。順序は近さを意味するものではなく、検索間で保証されません。

<a name="uo-findtypesarrayex-動作"></a>
### 動作

- 配列が渡されます。単一の値も 1 つの要素の配列として扱われます。変数値[1]を宣言すると、インデックス0と1が作成され、それぞれを埋めます。タイプと色は独立したオプションであり、インデックスによるペアではありません。任意の位置の「任意の」マスク、またはタイプ/色の空の配列は、このフィルタを削除します。コンテナの空の配列がキャラクターのインベントリを選択します。コンテナの繰り返しや交差は ID と重複しません。
- 4 つの位置引数がすべて必要です。オプションの引数はありません。
- Earth はこのスクリプトの FindDistance と FindVertical を使用し、self を除外し、適切なアイテムとモバイルを含めます。特定のコンテナ内の検索には、これらの距離/高さの制限は適用されません。どちらの場合も、Ignore と破壊されたオブジェクトは除外されます。
- バイパスの前に、FindItem、FindCount、FindFullQuantity、GetFoundItems はクリアされます。次に、それらはこの検索に関連付けられます。空の検索では、ゼロと空の配列が残ります。 FindFullQuantityは、モバイルの場合、アイテムの最大(1、金額)を1までにまとめます。 FindQuantity は現在の数量 FindItem を読み取ります。別の検索後も前のリストが必要な場合は、GetFoundItems を保存します。
- Bridge はロードされたアイテムを 1 回通過し、陸地が選択されている場合は Mobile を通過します。タイプ、色、および少なくとも 1 つのコンテナが一致する必要があります。複数の条件を満たしている場合でも、1 つのオブジェクトは 1 回としてカウントされます。組み合わせごとに世界を完全に横断することを繰り返すことはありません。
- クライアントが受信したデータのみが読み取られます。コンテナが開かず、マップセルがロードされず、転送も行われません。結果が空であっても、サーバー上のチェストが空であることは証明されません。アクティブなリンクが必要な場合は、Connected を確認してください。検索自体がローカル状態を読み取ります。
- 最初のローカル一致はここに保存されます。不明な名前では検索がバックパックに切り替わりません。 Ground は 0 も受け入れます。あなたのFindDistanceデフォルト18、最大255。以上がこのお客様の特徴です。

<a name="uo-findtypesarrayex-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-findtypesarrayex-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.FindTypesArrayEx(new[] { 0x0EED }, new[] { -1 }, new[] { "backpack" }, false);
UO.Print("FindTypesArrayEx: " + Convert.ToString(result));
```

<a name="uo-findtypesarrayex-1地上の-2-つのグラフ---直接スクリプト"></a>
#### 1。地上の 2 つのグラフ - 直接スクリプト

**引数と実行の流れ：**

- タイプにはゴールド0x0EEDとブラックパール0x0F7Aが含まれます。 1 つの色=-1 - 任意の hue、1 つの Ground - 地球。 falseは地球上では何も変わりません。現在の検索制限が適用されます。 ID、オブジェクトの数とユニットの合計が出力されます。

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0EED;
types[1] = 0x0F7A;
dynamic[] colors = new dynamic[checked((int)(0) + 1)];
colors[0] = -1;
dynamic[] containers = new dynamic[checked((int)(0) + 1)];
containers[0] = UO.Ground();
var first = UO.FindTypesArrayEx(types, colors, containers, false);
UO.Print(Hex(first));
UO.Print(Convert.ToString(UO.FindCount()));
UO.Print(Convert.ToString(UO.FindFullQuantity()));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findtypesarrayex-2バックパックと地面の金---スクリプト機能"></a>
#### 2。バックパックと地面の金 - スクリプト機能

**引数と実行の流れ：**

- タイプ - ゴールドのみ。色 - 任意の hue。コンテナ - backpack と陸地。 true にはネストされたバッグが含まれます。両方の領域のオブジェクト/スタックとユニットが出力され、各オブジェクトは 1 回カウントされます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] types = new dynamic[checked((int)(0) + 1)];
    types[0] = 0x0EED;
    dynamic[] colors = new dynamic[checked((int)(0) + 1)];
    colors[0] = -1;
    dynamic[] containers = new dynamic[checked((int)(1) + 1)];
    containers[0] = "backpack";
    containers[1] = UO.Ground();
    UO.FindTypesArrayEx(types, colors, containers, true);
    UO.Print(Convert.ToString(UO.FindCount()));
    UO.Print(Convert.ToString(UO.FindFullQuantity()));
    return null;
}
```

<a name="uo-findtypesarrayex-3結果リストを含む完全な関数---スクリプト-クラス"></a>
#### 3。結果リストを含む完全な関数 - スクリプト クラス

**引数と実行の流れ：**

- SearchTypesIn(container,firstType,secondType) は Array<int> を返しますが、組み込みコマンドは単一の int ID を返します。上記の完全な関数は配列を埋め、再帰的に検索し、すぐに GetFoundItems をコピーします。 Mainは格納されているIDをそれぞれ確認して出力します。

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
        var items = SearchTypesIn("backpack", 0x0EED, 0x0F7A);
        foreach (var item in items)
        {
            if (Truth(UO.IsObjectExists(item)))
            {
                UO.Print(Hex(item));
            }
        }

        return null;
    }

    dynamic SearchTypesIn(dynamic container, dynamic firstType, dynamic secondType)
    {
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = firstType;
        types[1] = secondType;
        dynamic[] colors = new dynamic[checked((int)(0) + 1)];
        colors[0] = -1;
        dynamic[] containers = new dynamic[checked((int)(0) + 1)];
        containers[0] = container;
        UO.FindTypesArrayEx(types, colors, containers, true);
        return UO.GetFoundItems();
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findvertical"></a>
## UO.FindVertical

[Українська](UO-Topic-search#uo-findvertical) · [Русский](RU-UO-Topic-search#uo-findvertical) · [English](EN-UO-Topic-search#uo-findvertical) · [Deutsch](DE-UO-Topic-search#uo-findvertical) · [Français](FR-UO-Topic-search#uo-findvertical) · [Italiano](IT-UO-Topic-search#uo-findvertical) · [Español](ES-UO-Topic-search#uo-findvertical) · [繁體中文](ZH-TW-UO-Topic-search#uo-findvertical) · [日本語](JA-UO-Topic-search#uo-findvertical) · [한국어](KO-UO-Topic-search#uo-findvertical)

<a name="uo-findvertical-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.FindVertical();
void UO.FindVertical(object? arg0);
```

デフォルトの検索で許可される高低差を読み取るか変更します。

<a name="uo-findvertical-引数"></a>
### 引数

- `value` - オプションのint。引数なし - 読み取り;値 — 設定。値は 0..120 の範囲に制限されます。マイナスはノーリミットではなく0になります。新しいランタイム: 2;復元された状態には異なる値が含まれる場合があります。小数はゼロに切り捨てられます。数値文字列 double/0x も使用できます。暗黙的な変換を回避するには、int を使用します。

<a name="uo-findvertical-戻り値"></a>
### 戻り値

引数なし: int - 現在の制限 (ワールド単位の差 Z)、ID、オブジェクトの数、または bool が見つかりません。 0 は失敗ではなくゼロ限界を意味します。値あり: void - 値なし。これはtrue/false や古い設定ではありません。インストールしたら、FindVertical() を読み取って、保存されている値を確認します。

<a name="uo-findvertical-動作"></a>
### 動作

- 高さ: abs(object.Z - player.Z)、両方向、境界線を含む。 0 には、同じ Z のみが適しています。これは階数や水平マスの数ではありません。
- 設定は現在のスクリプトのランタイムに保存されます。そのプロシージャでは単一の値が使用されます。独立したランタイムには個別の設定があります。読み取りと書き込みでは、検索、FindItem/FindCount/GetFoundItems のクリア、パケットの送信、キャラクターの移動、または遠くのオブジェクトのロードはトリガーされません。
- FindTypeEx と FindTypesArrayEx は、地上で探索するときにこれらの制限を使用しますが、コンテナ内では使用しません。残りのフィルターは、type、hue、Ignore、およびロードされたオブジェクトの存在です。 FindAtCoord は両方の制限を無視します。拡張コマンドでは、明示的な距離/maxZ で設定をオーバーライドできます。このようなパラメータの -1 は、設定自体を -1 に設定するのではなく、設定を取得することを意味します。 FindList はコンテナを検索するときに Z もフィルタリングします。指定されたコンテナ例外は適用されません。
- 一時的に検索する前に、値を保存して、Finally に戻します。インストールは自動的にはキャンセルされません。最後に、正常に完了し、スクリプト エラーが捕捉された場合に動作します。非常停止をクリーニング機構として使用することはできません。

<a name="uo-findvertical-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-findvertical-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.FindVertical();
UO.Print("FindVertical: " + Convert.ToString(result));
```

<a name="uo-findvertical-1読み取り設定および範囲制限---直接スクリプト"></a>
#### 1。読み取り、設定、および範囲制限 - 直接スクリプト

**引数と実行の流れ：**

- 前回は実際の設定を保存します。 value:=10 は通常の制限を設定します。 1000は120までのリミットを示します。 Print は、引数なしの別の呼び出しとして結果を読み取ります。ようやく以前に戻ります。

```csharp
var previous = UO.FindVertical();
try
{
    UO.FindVertical(10);
    UO.Print(Convert.ToString(UO.FindVertical()));
    UO.FindVertical(1000);
    UO.Print(Convert.ToString(UO.FindVertical()));
}
finally
{
    UO.FindVertical(previous);
}
```

<a name="uo-findvertical-2-temporary-ground-search---script-function"></a>
#### 2。 Temporary Ground Search - Script Function

**引数と実行の流れ：**

- 前に呼び出しコードの設定を保存します。 10 は FindVertical のみを変更します。 2 番目の制限は変わりません。 0x0EED - ゴールドグラフィック、-1 - 任意の hue、Container=-1 - ワールド、false - コンテナ再帰なし。 ID - 1 serial; != 0 は空き状況を確認します。 FindCount はオブジェクト/スタック全体をカウントします。最後に、結果のリストではなく、設定を復元します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindVertical();
    try
    {
        UO.FindVertical(10);
        var id = UO.FindTypeEx(0x0EED, -1, -1, false);
        if (Truth(id != 0))
        {
            UO.Print(Hex(id) + ":" + Convert.ToString(UO.FindCount()));
        }
        else
        {
            UO.Print("0");
        }
    }
    finally
    {
        UO.FindVertical(previous);
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findvertical-3フル機能-countgroundinrange---スクリプトクラス"></a>
#### 3。フル機能 CountGroundInRange - スクリプトクラス

**引数と実行の流れ：**

- CountGroundInRange(graphic, 半径, 高さ) は両方の制限を保存し、半径=5 と高さ=10 を設定し、graphic=0x0EED を探して、FindCount() を返します。スタックは 1 つのオブジェクトとみなされます。完全な関数は Main の後に与えられます。最終的には、リターンで終了する場合でも両方の制限を復元します。検索結果は引き続き利用可能です。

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
        var count = CountGroundInRange(0x0EED, 5, 10);
        UO.Print(Convert.ToString(count));
        return null;
    }

    dynamic CountGroundInRange(dynamic graphic, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypeEx(graphic, -1, -1, false);
            return UO.FindCount();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }
}
```

---

<a name="uo-getfindedlist"></a>
## UO.GetFindedList

[Українська](UO-Topic-search#uo-getfindedlist) · [Русский](RU-UO-Topic-search#uo-getfindedlist) · [English](EN-UO-Topic-search#uo-getfindedlist) · [Deutsch](DE-UO-Topic-search#uo-getfindedlist) · [Français](FR-UO-Topic-search#uo-getfindedlist) · [Italiano](IT-UO-Topic-search#uo-getfindedlist) · [Español](ES-UO-Topic-search#uo-getfindedlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-getfindedlist) · [日本語](JA-UO-Topic-search#uo-getfindedlist) · [한국어](KO-UO-Topic-search#uo-getfindedlist)

<a name="uo-getfindedlist-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetFindedList(object? arg0);
```

最後の通常検索のリスト ID のコピーを作成します。

<a name="uo-getfindedlist-引数"></a>
### 引数

- `UserList` — 必須の互換性引数。現在の実装では、このリストは設定も変更もされません。リストはコマンドの結果として返されます。 0を通過できます。引数のないフォームの場合は、GetFoundItems を使用します。

<a name="uo-getfindedlist-戻り値"></a>
### 戻り値

配列<int>は、最後の検索順序での別の配列serial/IDです。一致するものがなかった場合は空の配列。 graphic、hue、または金額は含まれません。返された配列を変更しても、保存された検索リストは編集されません。

<a name="uo-getfindedlist-動作"></a>
### 動作

- クライアントによって既にダウンロードされているデータが読み込まれます。このコマンドは、コンテナを開いたり、アイテムを移動したり、サーバー全体からオブジェクトをダウンロードしたりしません。
- 配列 - 0 から始まるインデックスを持つ配列。 varに保存し、アクセスする前にArrayLengthを確認してください。スナップショットを作成した後、要素がワールドから消える可能性があります。アクションを実行する前に、Exists(serial) を確認してください。
- データは、このスクリプトの最後の通常検索に属します。 FindType と 1–5 引数、FindTypeEx、Count/CountEx/CountGround は結果を置き換えます。このスナップショットを変更するために、高度なフィルター処理された文字コマンドは必要ありません。
- 一致しない新しい検索では、FindItem、FindCount、FindFullQuantity がクリアされ、GetFoundItems がクリアされます。結果を単独で読み取るだけでは、新しい検索はトリガーされません。

<a name="uo-getfindedlist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-getfindedlist-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.GetFindedList(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getfindedlist-1リスト-サイズの取得---直接スクリプト"></a>
#### 1。リスト サイズの取得 - 直接スクリプト

**引数と実行の流れ：**

- バックパックのゴールド用の通常のFindTypeは事前に作成されています。 UserList=0 は出力パラメータではありません。
- 長さ - レコード数/ID。これはスタック内の Amount の量ではありません。空のリストは 0 を与えます。

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var items = UO.GetFindedList(0);
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getfindedlist-2見つかったすべてのidをトラバース---スクリプト関数"></a>
#### 2。見つかったすべてのIDをトラバース - スクリプト関数

**引数と実行の流れ：**

- バックパックのゴールド用の通常のFindTypeは事前に作成されています。 UserList=0 は出力パラメータではありません。
- items[i] — 数値 serial。 16 進数は出力のみに使用されます。ループは最後のインデックスにはアクセスしません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    var items = UO.GetFindedList(0);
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

<a name="uo-getfindedlist-3読み取る前に最初のレコードを確認する---スクリプト-クラス"></a>
#### 3。読み取る前に最初のレコードを確認する - スクリプト クラス

**引数と実行の流れ：**

- バックパックのゴールド用の通常のFindTypeは事前に作成されています。 UserList=0 は出力パラメータではありません。
- スナップショット内のレコードと現在のオブジェクトの存在という 2 つの異なることがチェックされます。明示的な並べ替えのない順序は、近いことを意味しません。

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var items = UO.GetFindedList(0);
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

---

<a name="uo-getfounditems"></a>
## UO.GetFoundItems

[Українська](UO-Topic-search#uo-getfounditems) · [Русский](RU-UO-Topic-search#uo-getfounditems) · [English](EN-UO-Topic-search#uo-getfounditems) · [Deutsch](DE-UO-Topic-search#uo-getfounditems) · [Français](FR-UO-Topic-search#uo-getfounditems) · [Italiano](IT-UO-Topic-search#uo-getfounditems) · [Español](ES-UO-Topic-search#uo-getfounditems) · [繁體中文](ZH-TW-UO-Topic-search#uo-getfounditems) · [日本語](JA-UO-Topic-search#uo-getfounditems) · [한국어](KO-UO-Topic-search#uo-getfounditems)

<a name="uo-getfounditems-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetFoundItems();
```

最後の通常検索のリスト ID のコピーを作成します。

<a name="uo-getfounditems-引数"></a>
### 引数

パラメータはありません。

<a name="uo-getfounditems-戻り値"></a>
### 戻り値

配列<int>は、最後の検索順序での別の配列serial/IDです。一致するものがなかった場合は空の配列。 graphic、hue、または金額は含まれません。返された配列を変更しても、保存された検索リストは編集されません。

<a name="uo-getfounditems-動作"></a>
### 動作

- クライアントによって既にダウンロードされているデータが読み込まれます。このコマンドは、コンテナを開いたり、アイテムを移動したり、サーバー全体からオブジェクトをダウンロードしたりしません。
- 配列 - 0 から始まるインデックスを持つ配列。 varに保存し、アクセスする前にArrayLengthを確認してください。スナップショットを作成した後、要素がワールドから消える可能性があります。アクションを実行する前に、Exists(serial) を確認してください。
- データは、このスクリプトの最後の通常検索に属します。 FindType と 1–5 引数、FindTypeEx、Count/CountEx/CountGround は結果を置き換えます。このスナップショットを変更するために、高度なフィルター処理された文字コマンドは必要ありません。
- 一致しない新しい検索では、FindItem、FindCount、FindFullQuantity がクリアされ、GetFoundItems がクリアされます。結果を単独で読み取るだけでは、新しい検索はトリガーされません。

<a name="uo-getfounditems-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-getfounditems-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.GetFoundItems();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getfounditems-1リスト-サイズの取得---直接スクリプト"></a>
#### 1。リスト サイズの取得 - 直接スクリプト

**引数と実行の流れ：**

- バックパックのゴールド用の通常のFindTypeは事前に作成されています。パラメータはありません。
- 長さ - レコード数/ID。これはスタック内の Amount の量ではありません。空のリストは 0 を与えます。

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var items = UO.GetFoundItems();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getfounditems-2見つかったすべてのidをトラバース---スクリプト関数"></a>
#### 2。見つかったすべてのIDをトラバース - スクリプト関数

**引数と実行の流れ：**

- バックパックのゴールド用の通常のFindTypeは事前に作成されています。パラメータはありません。
- items[i] — 数値 serial。 16 進数は出力のみに使用されます。ループは最後のインデックスにはアクセスしません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    var items = UO.GetFoundItems();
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

<a name="uo-getfounditems-3読み取る前に最初のレコードを確認する---スクリプト-クラス"></a>
#### 3。読み取る前に最初のレコードを確認する - スクリプト クラス

**引数と実行の流れ：**

- バックパックのゴールド用の通常のFindTypeは事前に作成されています。パラメータはありません。
- スナップショット内のレコードと現在のオブジェクトの存在という 2 つの異なることがチェックされます。明示的な並べ替えのない順序は、近いことを意味しません。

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var items = UO.GetFoundItems();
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

---

<a name="uo-getignorelist"></a>
## UO.GetIgnoreList

[Українська](UO-Topic-search#uo-getignorelist) · [Русский](RU-UO-Topic-search#uo-getignorelist) · [English](EN-UO-Topic-search#uo-getignorelist) · [Deutsch](DE-UO-Topic-search#uo-getignorelist) · [Français](FR-UO-Topic-search#uo-getignorelist) · [Italiano](IT-UO-Topic-search#uo-getignorelist) · [Español](ES-UO-Topic-search#uo-getignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-getignorelist) · [日本語](JA-UO-Topic-search#uo-getignorelist) · [한국어](KO-UO-Topic-search#uo-getignorelist)

<a name="uo-getignorelist-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetIgnoreList();
```

Ignore を介して serial フィルターに追加された特定の ID を表示します。どのアイテムがすでに処理され、再検索から除外されているかを確認するのに役立ちます。 AddIgnoreList の名前付きルール type/hue は、この配列には含まれません。

<a name="uo-getignorelist-引数"></a>
### 引数

パラメータはありません。

<a name="uo-getignorelist-戻り値"></a>
### 戻り値

Ignore リストの配列<int> - serial を数値 ID の昇順で並べます。リストが空の場合は空の配列。 ID はもうこの世に存在しないかもしれません。これらは検索ルールであり、表示される項目のリストではありません。

<a name="uo-getignorelist-動作"></a>
### 動作

- クライアントによって既にダウンロードされているデータが読み込まれます。このコマンドは、コンテナを開いたり、アイテムを移動したり、サーバー全体からオブジェクトをダウンロードしたりしません。
- 配列 - 0 から始まるインデックスを持つ配列。 varに保存し、アクセスする前にArrayLengthを確認してください。スナップショットを作成した後、要素がワールドから消える可能性があります。アクションを実行する前に、Exists(serial) を確認してください。
- クライアントでは、このセットはプロファイル スクリプトの一般的な状態に属します。配列はコピーです。IgnoreOff(serial) は 1 つの例外をクリアし、IgnoreReset はすべての serial をクリアします。選択したルール type/hue は無効になりません。 SelectIgnoreList、DeleteIgnoreList、または ClearIgnoreList が必要です。引数のない GetContent/GetEquipment および GetWorldItems は、このフィルター自体を適用しません。

<a name="uo-getignorelist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-getignorelist-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetIgnoreList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getignorelist-1リスト-サイズの取得---直接スクリプト"></a>
#### 1。リスト サイズの取得 - 直接スクリプト

**引数と実行の流れ：**

- パラメータはありません。明らかな serial 例外のスナップショットが読み取られます。空の配列は、名前付きルール type/hue が欠落していることを意味するものではありません。
- 長さ - レコード数/ID。これはスタック内の Amount の量ではありません。空のリストは 0 を与えます。

```csharp
var items = UO.GetIgnoreList();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getignorelist-2見つかったすべてのidをトラバース---スクリプト関数"></a>
#### 2。見つかったすべてのIDをトラバース - スクリプト関数

**引数と実行の流れ：**

- パラメータはありません。明らかな serial 例外のスナップショットが読み取られます。空の配列は、名前付きルール type/hue が欠落していることを意味するものではありません。
- items[i] — 数値 serial。 16 進数は出力のみに使用されます。ループは最後のインデックスにはアクセスしません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-getignorelist-3読み取る前に最初のレコードを確認する---スクリプト-クラス"></a>
#### 3。読み取る前に最初のレコードを確認する - スクリプト クラス

**引数と実行の流れ：**

- パラメータはありません。明らかな serial 例外のスナップショットが読み取られます。空の配列は、名前付きルール type/hue が欠落していることを意味するものではありません。
- スナップショット内のレコードと現在のオブジェクトの存在という 2 つの異なることがチェックされます。明示的な並べ替えのない順序は、近いことを意味しません。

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

---

<a name="uo-getworlditems"></a>
## UO.GetWorldItems

[Українська](UO-Topic-search#uo-getworlditems) · [Русский](RU-UO-Topic-search#uo-getworlditems) · [English](EN-UO-Topic-search#uo-getworlditems) · [Deutsch](DE-UO-Topic-search#uo-getworlditems) · [Français](FR-UO-Topic-search#uo-getworlditems) · [Italiano](IT-UO-Topic-search#uo-getworlditems) · [Español](ES-UO-Topic-search#uo-getworlditems) · [繁體中文](ZH-TW-UO-Topic-search#uo-getworlditems) · [日本語](JA-UO-Topic-search#uo-getworlditems) · [한국어](KO-UO-Topic-search#uo-getworlditems)

<a name="uo-getworlditems-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetWorldItems();
dynamic UO.GetWorldItems(object? arg0);
dynamic UO.GetWorldItems(object? arg0, object? arg1);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

ワールド アイテムまたは選択したコンテナの配列 ID を返します。

<a name="uo-getworlditems-引数"></a>
### 引数

- `type` - フィルタリングされた形式の最初の引数: graphic/type、-1 または 0xFFFF - 任意。ここはserialではありません。すべての引数を指定しない場合は、フィルタリングのない別のフォームが使用されます。
- `color` - 色相;デフォルト - 1、任意の色。 0xFFFF は、任意の hue も受け入れます。
- `distance` — X/Y に沿ったセルの半径。負の値または不在の場合は FindDistance を使用します。 0 は同じセルを意味します。コンテナの場合、内部の X/Y ではなく、コンテナまでの距離がチェックされます。
- `container` - デフォルトはグランドです。 ground、数値0/1 とその弦はグラウンドされています。 backpack、my、および数値 -1 はバックパックの直接の内容です。コンテナのシリアル/16 進文字列/エイリアス - その直接の内容。 self は、親が文字である項目を選択します。未知の名前と行方不明のバックパックは、土地ではなく空の配列を与えます。
- `nearest` — デフォルトの false。 true は距離で並べ替え、次に数値で並べ替えます serial。 1 つのコンテナーの場合、すべての結果の距離は同じです。
- `maxZ` — self に対する許容高さの差。負の値または不在の場合は FindVertical を使用します。 0 には同じ高さが必要です。コンテナでは、コンテナ自体の高さが考慮されます。

<a name="uo-getworlditems-戻り値"></a>
### 戻り値

配列<int> - type、座標、または量ではなく、serial/ID 項目。一致するものがない空の配列。 GetWorldItems() は、Ignore/range/height を指定せずに、コンテナの外にロードされたすべてのアイテムを返します。 GetWorldItems(type,...) は、リストされたフィルターと Ignore を使用します。 NPC/選手はどのフォームにも含まれません。

<a name="uo-getworlditems-動作"></a>
### 動作

- クライアントによって既にダウンロードされているデータが読み込まれます。このコマンドは、コンテナを開いたり、アイテムを移動したり、サーバー全体からオブジェクトをダウンロードしたりしません。
- 配列 - 0 から始まるインデックスを持つ配列。 varに保存し、アクセスする前にArrayLengthを確認してください。スナップショットを作成した後、要素がワールドから消える可能性があります。アクションを実行する前に、Exists(serial) を確認してください。
- 写真FindItem/FindCount/GetFoundItemsは変わりません。チームは容器を開けたり、封入された袋を調べたりすることはありません。
- 制限を無効にするには、-1 だけでは十分ではありません。これは現在の設定の選択であり、無限の半径ではありません。希望する非負の距離/maxZ を指定するか、読み込まれたすべての土地アイテムに対して引数なしのフォームを使用します。

<a name="uo-getworlditems-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-getworlditems-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetWorldItems();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getworlditems-1ロードされたすべての土地アイテムを数える---直接スクリプト"></a>
#### 1。ロードされたすべての土地アイテムを数える - 直接スクリプト

**引数と実行の流れ：**

- パラメーターなし: フィルターのない特別なフォーム。
- 結果は、すべてのマップまたはサーバー アイテムを意味するわけではありません。 Ignore はここでは適用されません。

```csharp
var items = UO.GetWorldItems();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getworlditems-2目的のタイプと色の最も近いスタックを見つける---スクリプト関数"></a>
#### 2。目的のタイプと色の最も近いスタックを見つける - スクリプト関数

**引数と実行の流れ：**

- type=0x0EED — ゴールド、カラー=-1 — 任意;距離=5、コンテナ=ground、最も近い=true、maxZ=3。
- 最初のエントリは、最もよく一致する無視できない項目です。距離によって壁が確認されたり、アクセシビリティが確保されたりすることはありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetWorldItems(0x0EED, -1, 5, "ground", true, 3);
    if (Truth(ArrayLength(items) > 0))
    {
        var item = items[0];
        if (Truth(UO.Exists(item)))
        {
            UO.Print("Nearest ID: 0x" + Hex(item));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getworlditems-3バックパックの直接の内容をカウントする---スクリプトクラス"></a>
#### 3。バックパックの直接の内容をカウントする - スクリプトクラス

**引数と実行の流れ：**

- 任意の type/色; my はバックパックを選択します。距離 20 と差 Z 255 はコンテナを指します。 false は元の順序を保持します。
- スタック内のユニットやネストされたバッグの内容ではなく、直接のアイテムがカウントされます。バックパックがない場合は、空の配列が返されます。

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
        var items = UO.GetWorldItems(-1, -1, 20, "my", false, 255);
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
