[Українська](UO-Topic-items) · [Русский](RU-UO-Topic-items) · [English](EN-UO-Topic-items) · [Deutsch](DE-UO-Topic-items) · [Français](FR-UO-Topic-items) · [Italiano](IT-UO-Topic-items) · [Español](ES-UO-Topic-items) · [繁體中文](ZH-TW-UO-Topic-items) · [日本語](JA-UO-Topic-items) · [한국어](KO-UO-Topic-items)

# アイテム

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

オブジェクトのプロパティ、使用、譲渡。シリアルは特定のアイテムを選択します。 type/graphic はビューを選択します。スタックユニットの転送と転送されるアイテムの数には異なるパラメータがあります。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| Item Properties | [UO.GetSerial](JA-UO-Topic-items#uo-getserial) · [UO.GetType](JA-UO-Topic-items#uo-gettype) · [UO.GetGraphic](JA-UO-Topic-items#uo-getgraphic) · [UO.GetColor](JA-UO-Topic-items#uo-getcolor) · [UO.GetQuantity](JA-UO-Topic-items#uo-getquantity) · [UO.GetName](JA-UO-Topic-items#uo-getname) · [UO.GetTooltip](JA-UO-Topic-items#uo-gettooltip) · [UO.ContainerOf](JA-UO-Topic-containers#uo-containerof) · [UO.GetParent](JA-UO-Topic-containers#uo-getparent) · [UO.GetLayer](JA-UO-Topic-items#uo-getlayer) · [UO.IsMovable](JA-UO-Topic-items#uo-ismovable) · [UO.GetX](JA-UO-Topic-world-geometry#uo-getx) · [UO.GetY](JA-UO-Topic-world-geometry#uo-gety) · [UO.GetZ](JA-UO-Topic-world-geometry#uo-getz) |
|アイテムを探す | [UO.FindType](JA-UO-Topic-search#uo-findtype) · [UO.FindTypeEx](JA-UO-Topic-search#uo-findtypeex) · [UO.FindTypesArrayEx](JA-UO-Topic-search#uo-findtypesarrayex) · [UO.FindItem](JA-UO-Topic-search#uo-finditem) · [UO.FindAnyType](JA-UO-Topic-search#uo-findanytype) · [UO.FindAtCoord](JA-UO-Topic-search#uo-findatcoord) · [UO.FindList](JA-UO-Topic-search#uo-findlist) · [UO.FindDistance](JA-UO-Topic-search#uo-finddistance) · [UO.FindVertical](JA-UO-Topic-search#uo-findvertical) |
|アイテムの使用 | [UO.UseObject](JA-UO-Topic-items-Part-2#uo-useobject) · [UO.UseType](JA-UO-Topic-items-Part-2#uo-usetype) ​​· [UO.UseFromGround](JA-UO-Topic-items#uo-usefromground) · [UO.UseWorldObject](JA-UO-Topic-items-Part-2#uo-useworldobject) · [UO.UseItemOnMobile](JA-UO-Topic-items-Part-2#uo-useitemonmobile) |
| Moving アイテム | [UO.Grab](JA-UO-Topic-items#uo-grab) · [UO.Drag](JA-UO-Topic-items#uo-drag) · [UO.Drop](JA-UO-Topic-items#uo-drop) · [UO.MoveItem](JA-UO-Topic-items#uo-moveitem) · [UO.MoveItems](JA-UO-Topic-items#uo-moveitems) · [UO.MassMove](JA-UO-Topic-items#uo-massmove) · [UO.EmptyContainer](JA-UO-Topic-items#uo-emptycontainer) |
| Ground アイテム | [UO.GetWorldItems](JA-UO-Topic-search#uo-getworlditems) · [UO.FindType](JA-UO-Topic-search#uo-findtype) ​​· [UO.CountGround](JA-UO-Topic-search#uo-countground) · [UO.MoveItem](JA-UO-Topic-items#uo-moveitem) |
|コンテナアイテム | [UO.GetContent](JA-UO-Topic-containers#uo-getcontent) · [UO.FindTypeEx](JA-UO-Topic-search#uo-findtypeex) ​​· [UO.OpenContainer](JA-UO-Topic-containers#uo-opencontainer) |
|偽/クライアントアイテム | [UO.MakeFakeItem](JA-UO-Topic-items#uo-makefakeitem) · [UO.DeleteObject](JA-UO-Topic-items#uo-deleteobject) ​​|
| Dye | [UO.Dye](JA-UO-Topic-items#uo-dye) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### アイテムのプロパティ

[UO.Exists](JA-UO-Topic-items#uo-exists) · [UO.IsObjectExists](JA-UO-Topic-items#uo-isobjectexists) · [UO.GetSerial](JA-UO-Topic-items#uo-getserial) · [UO.GetType](JA-UO-Topic-items#uo-gettype) · [UO.GetGraphic](JA-UO-Topic-items#uo-getgraphic) · [UO.GetColor](JA-UO-Topic-items#uo-getcolor) · [UO.GetQuantity](JA-UO-Topic-items#uo-getquantity) · [UO.Name](JA-UO-Topic-items#uo-name) · [UO.GetName](JA-UO-Topic-items#uo-getname) · [UO.GetAltName](JA-UO-Topic-items#uo-getaltname) · [UO.GetTooltip](JA-UO-Topic-items#uo-gettooltip) · [UO.GetTooltipRec](JA-UO-Topic-items#uo-gettooltiprec) · [UO.GetLayer](JA-UO-Topic-items#uo-getlayer) · [UO.GetLocked](JA-UO-Topic-items#uo-getlocked) · [UO.IsMovable](JA-UO-Topic-items#uo-ismovable) · [UO.GetFlags](JA-UO-Topic-items#uo-getflags) · [UO.ReceiveObjectName](JA-UO-Topic-items#uo-receiveobjectname) · [UO.UpdateObject](JA-UO-Topic-items#uo-updateobject)

### アイテムの使用

[UO.UseObject](JA-UO-Topic-items-Part-2#uo-useobject) · [UO.UseType](JA-UO-Topic-items-Part-2#uo-usetype) · [UO.UseFromGround](JA-UO-Topic-items#uo-usefromground) · [UO.UseWorldObject](JA-UO-Topic-items-Part-2#uo-useworldobject) · [UO.UseItemOnMobile](JA-UO-Topic-items-Part-2#uo-useitemonmobile) · [UO.ClickOnObject](JA-UO-Topic-items#uo-clickonobject) · [UO.TicksUse](JA-UO-Topic-items#uo-ticksuse)

### Moving アイテム

[UO.Grab](JA-UO-Topic-items#uo-grab) · [UO.Drag](JA-UO-Topic-items#uo-drag) · [UO.DragItem](JA-UO-Topic-items#uo-dragitem) · [UO.Drop](JA-UO-Topic-items#uo-drop) · [UO.DropHere](JA-UO-Topic-items#uo-drophere) · [UO.DropItem](JA-UO-Topic-items#uo-dropitem) · [UO.MoveItem](JA-UO-Topic-items#uo-moveitem) · [UO.MoveItems](JA-UO-Topic-items#uo-moveitems) · [UO.MassMove](JA-UO-Topic-items#uo-massmove) · [UO.EmptyContainer](JA-UO-Topic-items#uo-emptycontainer) · [UO.DropDelay](JA-UO-Topic-items#uo-dropdelay) · [UO.DropCheckCoord](JA-UO-Topic-items#uo-dropcheckcoord) · [UO.Picking](JA-UO-Topic-items#uo-picking)

### 偽/クライアントアイテム

[UO.MakeFakeItem](JA-UO-Topic-items#uo-makefakeitem) · [UO.DeleteObject](JA-UO-Topic-items#uo-deleteobject)

### Dye

[UO.Dye](JA-UO-Topic-items#uo-dye)

### 保存されたオブジェクト

[UO.AddObject](JA-UO-Topic-items#uo-addobject) · [UO.AddType](JA-UO-Topic-items#uo-addtype) · [UO.EasyObject](JA-UO-Topic-items#uo-easyobject) · [UO.UserObject](JA-UO-Topic-items-Part-2#uo-userobject) · [UO.LastObject](JA-UO-Topic-items#uo-lastobject) · [UO.Forget](JA-UO-Topic-items#uo-forget)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.MoveItem

[パラメータ、結果、およびすべてのシナリオ](JA-UO-Topic-items#uo-moveitem)

```csharp
var ok = UO.MoveItem("loot");
UO.Print("Move request: " + Convert.ToString(ok));
```

### UO.MassMove

[パラメータ、結果、およびすべてのシナリオ](JA-UO-Topic-items#uo-massmove)

```csharp
UO.MassMove(350, 0);
UO.Print("Drag one sample item to the destination container");
```

## リファレンスの各部

[1](JA-UO-Topic-items) · [2](JA-UO-Topic-items-Part-2)

## コマンドの完全なリファレンス

---

<a name="uo-addobject"></a>
## UO.AddObject

[Українська](UO-Topic-items#uo-addobject) · [Русский](RU-UO-Topic-items#uo-addobject) · [English](EN-UO-Topic-items#uo-addobject) · [Deutsch](DE-UO-Topic-items#uo-addobject) · [Français](FR-UO-Topic-items#uo-addobject) · [Italiano](IT-UO-Topic-items#uo-addobject) · [Español](ES-UO-Topic-items#uo-addobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-addobject) · [日本語](JA-UO-Topic-items#uo-addobject) · [한국어](KO-UO-Topic-items#uo-addobject)

<a name="uo-addobject-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.AddObject(object? arg0);
void UO.AddObject(object? arg0, object? arg1);
```

後でスクリプトで使用できるように、名前付きの serial オブジェクトを保存します。 2 つの引数の形式では、オブジェクトがすぐに指定されます。 1 つの引数は、カーソルによるオブジェクトの選択をトリガーします。

<a name="uo-addobject-引数"></a>
### 引数

- `name` は、実行時にオブジェクトを使用できる空ではない名前です。
- `objectRawId` - serial またはすでに保存されているオブジェクト名。 1 引数のオーバーロードはこのパラメーターを受け入れませんが、代わりにオブジェクトの選択を要求します。

<a name="uo-addobject-戻り値"></a>
### 戻り値

`void`。オブジェクトを名前で読み取ることにより、保存されたバインディングを確認します。呼び出しは serial に戻りません。

<a name="uo-addobject-動作"></a>
### 動作

- 2 つの引数を指定すると、ランタイムは `objectRawId` を解決し、serial を `name` に保存します。 1 つの引数を使用して、クライアントはオブジェクトの選択を要求します。項目または mobile は選択されますが、カード セルは選択されません。選択する前に、同じ名前を持つ以前のバインディングが削除されます。カーソルをキャンセルまたは削除しても、カーソルは復元されません。

<a name="uo-addobject-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-addobject-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.AddObject");
UO.AddObject("target");
```

<a name="uo-addobject-1既知の項目の-serial-をわかりやすい名前で保存します---直接スクリプト"></a>
#### 1。既知の項目の serial をわかりやすい名前で保存します。 - 直接スクリプト

**引数と実行の流れ：**

- 既知の項目の serial をわかりやすい名前で保存します。

```csharp
UO.AddObject("supplyBox", "0x40012345");
```

<a name="uo-addobject-2カーソルを使用して項目または-mobile-の選択を要求しそれに-target-という名前を付けます---スクリプト機能"></a>
#### 2。カーソルを使用して項目または mobile の選択を要求し、それに target という名前を付けます。 - スクリプト機能

**引数と実行の流れ：**

- カーソルを使用して項目または mobile の選択を要求し、それに target という名前を付けます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddObject("target");
    return null;
}
```

<a name="uo-addobject-3名前を再度保存するとバインディングが新しい-serial-に置き換えられます---スクリプトクラス"></a>
#### 3。名前を再度保存すると、バインディングが新しい serial に置き換えられます。 - スクリプトクラス

**引数と実行の流れ：**

- 名前を再度保存すると、バインディングが新しい serial に置き換えられます。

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
        var selectedSerial = "0x40012345";
        UO.AddObject("supplyBox", selectedSerial);
        return null;
    }
}
```

---

<a name="uo-addtype"></a>
## UO.AddType

[Українська](UO-Topic-items#uo-addtype) · [Русский](RU-UO-Topic-items#uo-addtype) · [English](EN-UO-Topic-items#uo-addtype) · [Deutsch](DE-UO-Topic-items#uo-addtype) · [Français](FR-UO-Topic-items#uo-addtype) · [Italiano](IT-UO-Topic-items#uo-addtype) · [Español](ES-UO-Topic-items#uo-addtype) · [繁體中文](ZH-TW-UO-Topic-items#uo-addtype) · [日本語](JA-UO-Topic-items#uo-addtype) · [한국어](KO-UO-Topic-items#uo-addtype)

<a name="uo-addtype-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.AddType(object? arg0);
void UO.AddType(object? arg0, object? arg1);
```

アイテムまたは本体グラフィック タイプ mobile のフレンドリ名を保存します。たとえば、UO.AddType("bandage", 0x0E21) の後には、各行で数値 type を繰り返さなくても、「bandage」という名前で包帯を検索または使用できます。これは、名前 → グラフィック マッピングを設定することであり、項目を作成したり、特定の ID を記憶したりするものではありません。

<a name="uo-addtype-引数"></a>
### 引数

- `name` - 引用符で囲まれた必須の文字列 - タイプ名。エッジ スペースは削除されます。大文字と小文字は重要ではありません。「包帯」と「包帯」は 1 つのエントリです。空の文字列、数値名、任意の単語、文字 |および制御文字は禁止されています。これはパラメータ値であり、新しい変数や UO コマンドではありません。後続の呼び出しにも引用符が必要です。
- `type` - オプションの int 0..65535: 0x0E21 や 3617 などのグラフィック/type。 10 進数/16 進数の文字列、またはすでに保存されている型の名前を使用できます。後者は現在の番号をコピーしますが、名前間の接続は作成されません。 0x40001001 形式の ID、負の数、分数、不明な名前は受け入れられません。引数がない場合は、選択カーソルが表示されます。コンテナ内を含むロードされた項目をクリックするか、mobile をクリックします。選択したオブジェクトのグラフィックが保存されます。地面や静止タイルには適しません。

<a name="uo-addtype-戻り値"></a>
### 戻り値

void - 戻り値はありません。 var result = を指定せず、true/1 との比較もせずに、別の行に記述します。このコマンドは、選択された type、serial、または成功フラグを返しません。マウスでキャンセルすると、古いエントリが保持されます。以前に名前がなかった場合は、未定義のままになります。スクリプトの次の行は通常のキャンセルの後に実行されるため、ユーザーが確実に新しい項目を選択したと仮定してアクションを自動的にトリガーしないでください。

<a name="uo-addtype-動作"></a>
### 動作

- AddType(name, type) の形式は、カーソルやネットワーク アクションを使用せずに、番号を即座に保存します。同じ名前の繰り返しにより、そのタイプが置き換えられます。値が間違っていても、前のエントリは破壊されません。フォーム AddType(名前) は選択を待っています。 Esc キー、カーソルを別のアクションに置き換えるキー、または不適切なターゲットを使用すると、エントリは変更されないままになります。スクリプトを強制的に停止すると、待機が中断され、それに属するカーソルのみが解放されます。
- 型名は AddObject とは別に保持されます。同じ単語が FindType では type を、UseObject では serial を表す可能性があります。 AddType("供給", 0x0E21) は、それ自体では UseObject("供給") を有効にしません。特定の項目については、AddObject/GetSerial を使用します。アイテムファミリー - AddType とパラメータ type の場合。
- 名前はパラメータ type FindType (すべての形式)、FindTypeEx、FindTypesArrayEx、FindList、FindNotoriety、GetWorldItems、UseType、UseFromGround、Count、 CountGround、CountEx、EquipT、WaitTargetType、WaitTargetGround、WaitTargetObjectType。 GetMobiles/FindAnyType/WaitTarget タイプのマスクでは、 | を使用して名前を組み合わせることができます。または配列。悪名に関するルールは別のままです。 human/near という単語とその他の FindMobile フィルターは上書きされません。
- グラフィックのみが保存され、色、数量、コンテナ、アイテム名、レイヤー、プロパティは保存されません。同じ種類の異なる色の 2 つのアイテムを検索するには、別の色が必要です。このエントリは、アイテムが現在存在すること、利用可能であること、またはサーバーがアクションを許可することを確認するものではありません。

<a name="uo-addtype-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-addtype-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.AddType");
UO.AddType("my_tool");
```

<a name="uo-addtype-1見つかった金の山を-1-つ増やす---直接スクリプト"></a>
#### 1。見つかった金の山を 1 つ増やす - 直接スクリプト

**引数と実行の流れ：**

- gold_stack - 名前; 0x0EED – Graphic gold. FindType: -1 - 任意の色、ground - 地球、2 - 検索範囲。文字列 serial または空の文字列が返されます。
- MoveItem は、見つかった serial、スタック全体の 0、および宛先として backpack を受け取ります。これは 1 つのスタックであり、半径内のすべてのスタックではありません。転送の可用性と実際の結果はサーバーによって異なります。型定義自体は何も持ちません。

```csharp
UO.AddType("gold_stack", 0x0EED);
var item = UO.FindType("gold_stack", -1, "ground", 2);
if (Truth(item == ""))
{
    UO.Print("No loaded gold stack within 2 tiles");
    return null;
}
var moved = UO.MoveItem(item, 0, "backpack");
if (Truth(moved == 0))
{
    UO.Print("Move request failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addtype-2健康状態が低い場合にのみ包帯を使用する---スクリプト機能"></a>
#### 2。健康状態が低い場合にのみ包帯を使用する - スクリプト機能

**引数と実行の流れ：**

- 文字列番号 0x0E21 は int グラフィックとして保存されます。 Life/MaxHP HP 文字を比較します。 FindType はナップザック内の任意の色を再帰的に検索します。距離の -1 は標準の検索動作を使用します。
- selfは適用目的、FindTypeの後の包帯はserialの変数です。ターゲットのキューはアイテムを使用する前に準備されます。スクリプトは使用状況を送信しますが、処理がすでに完了していることを表明しません。処理タイマー/ルールはサーバーによって異なります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddType("bandage", "0x0E21");
    if (Truth(UO.Life() >= UO.MaxHP()))
    {
        return null;
    }

    var bandage = UO.FindType("bandage", -1, "backpack", -1, true);
    if (Truth(bandage == ""))
    {
        UO.Print("No loaded bandages in backpack");
        return null;
    }

    UO.WaitTargetObject("self");
    UO.UseObject(bandage);
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addtype-3ツールをマウスに割り当て別のプロシージャとして適用します---スクリプト-クラス"></a>
#### 3。ツールをマウスに割り当て、別のプロシージャとして適用します - スクリプト クラス

**引数と実行の流れ：**

- Main には名前のみが含まれるため、カーソルが開きます。 ID や色ではなく、ツールのタイプが保存されます。 UseSavedTool は通常のスタンドアロン プロシージャ C# であり、組み込みコマンドではありません。
- UseType はバックパック内の任意の色の保存済みタイプのインスタンスを検索し、それを使用します。欠落している場合は、int serial または 0 を返します。名前が定義されていない場合、それは 0 の結果ではなく、引数エラーです。割り当て解除後、Main は UseSavedTool を呼び出しません。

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
        UO.AddType("my_tool");
        return null;
    }

    void UseSavedTool()
    {
        var used = UO.UseType("my_tool", -1, "backpack");
        if (Truth(used == 0))
        {
            UO.Print("No matching loaded tool in backpack");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-clickonobject"></a>
## UO.ClickOnObject

[Українська](UO-Topic-items#uo-clickonobject) · [Русский](RU-UO-Topic-items#uo-clickonobject) · [English](EN-UO-Topic-items#uo-clickonobject) · [Deutsch](DE-UO-Topic-items#uo-clickonobject) · [Français](FR-UO-Topic-items#uo-clickonobject) · [Italiano](IT-UO-Topic-items#uo-clickonobject) · [Español](ES-UO-Topic-items#uo-clickonobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-clickonobject) · [日本語](JA-UO-Topic-items#uo-clickonobject) · [한국어](KO-UO-Topic-items#uo-clickonobject)

<a name="uo-clickonobject-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ClickOnObject(object? arg0);
```

GameActions.SingleClick 経由でオブジェクトのシングルクリックを送信します。

<a name="uo-clickonobject-引数"></a>
### 引数

- `ObjID` — オブジェクトのシリアル番号、または self/backpack/lasttarget/saved オブジェクトのサポートされている名前。数値文字列と 0x 文字列は実行時に解決されます。

<a name="uo-clickonobject-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="uo-clickonobject-動作"></a>
### 動作

- Click は、ObjectChecked を介してリンクを解決します。 ClickOnObject はまず serial に Arg を使用し、Click(int) を呼び出します。これはアイテムの署名/情報のリクエストであり、DoubleClick またはアイテムの使用ではありません。サーバーの応答は非同期で届きます。

<a name="uo-clickonobject-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-clickonobject-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ClickOnObject");
UO.ClickOnObject("self");
```

<a name="uo-clickonobject-1キャラクターをクリック---直接スクリプト"></a>
#### 1。キャラクターをクリック - 直接スクリプト

**引数と実行の流れ：**

- シングルクリックがselfに送信されます。

```csharp
UO.ClickOnObject("self");
```

<a name="uo-clickonobject-2最後のターゲットをクリック---スクリプト関数"></a>
#### 2。最後のターゲットをクリック - スクリプト関数

**引数と実行の流れ：**

- 送信する前に、ターゲットがローカルに存在するかどうかがチェックされます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.ClickOnObject(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clickonobject-3バックパック---スクリプト-クラスをクリックします"></a>
#### 3。バックパック - スクリプト クラスをクリックします。

**引数と実行の流れ：**

- バックパックをシングルクリックしても、ダブルクリックのように開きません。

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
        var bag = UO.Backpack();
        if (Truth(bag != 0))
        {
            UO.ClickOnObject(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-deleteobject"></a>
## UO.DeleteObject

[Українська](UO-Topic-items#uo-deleteobject) · [Русский](RU-UO-Topic-items#uo-deleteobject) · [English](EN-UO-Topic-items#uo-deleteobject) · [Deutsch](DE-UO-Topic-items#uo-deleteobject) · [Français](FR-UO-Topic-items#uo-deleteobject) · [Italiano](IT-UO-Topic-items#uo-deleteobject) · [Español](ES-UO-Topic-items#uo-deleteobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-deleteobject) · [日本語](JA-UO-Topic-items#uo-deleteobject) · [한국어](KO-UO-Topic-items#uo-deleteobject)

<a name="uo-deleteobject-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.DeleteObject(object? arg0);
```

保存されているオブジェクト名をランタイム テーブルから削除します。

<a name="uo-deleteobject-引数"></a>
### 引数

- `name` - string オブジェクトテーブル内の名前。このエントリのみが削除されます。

<a name="uo-deleteobject-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="uo-deleteobject-動作"></a>
### 動作

- 名前が見つかった場合は、エントリを削除し、確認を出力します。名前がない場合は、「見つからない」というメッセージが表示されます。サーバー オブジェクトとそのコンテンツは削除されません。

<a name="uo-deleteobject-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-deleteobject-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.DeleteObject");
UO.DeleteObject("temporary");
```

<a name="uo-deleteobject-1作成した名前の削除---直接スクリプト"></a>
#### 1。作成した名前の削除 - 直接スクリプト

**引数と実行の流れ：**

- キャラクターのserialとの一時的な接続のみが削除されます。

```csharp
UO.AddObject("temporary",UO.Self());
UO.DeleteObject("temporary");
```

<a name="uo-deleteobject-2名前がありません---スクリプト関数"></a>
#### 2。名前がありません - スクリプト関数

**引数と実行の流れ：**

- 名前が欠落していると診断メッセージが表示されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.DeleteObject("missing-example-name");
    return null;
}
```

<a name="uo-deleteobject-3変数に名前を保存---スクリプトクラス"></a>
#### 3。変数に名前を保存 - スクリプトクラス

**引数と実行の流れ：**

- string 変数は、削除する正確なエントリを指定します。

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
        var name = "temporary";
        UO.AddObject(name, UO.Self());
        UO.DeleteObject(name);
        return null;
    }
}
```

---

<a name="uo-drag"></a>
## UO.Drag

[Українська](UO-Topic-items#uo-drag) · [Русский](RU-UO-Topic-items#uo-drag) · [English](EN-UO-Topic-items#uo-drag) · [Deutsch](DE-UO-Topic-items#uo-drag) · [Français](FR-UO-Topic-items#uo-drag) · [Italiano](IT-UO-Topic-items#uo-drag) · [Español](ES-UO-Topic-items#uo-drag) · [繁體中文](ZH-TW-UO-Topic-items#uo-drag) · [日本語](JA-UO-Topic-items#uo-drag) · [한국어](KO-UO-Topic-items#uo-drag)

<a name="uo-drag-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Drag(object? arg0);
int UO.Drag(object? arg0, object? arg1);
int UO.Drag(object? arg0, object? arg1, object? arg2);
void UO.Drag(object? arg0, object? arg1, object? arg2, object? arg3);
```

特定の項目をカーソルに移動します。別の 4 つの引数フォームを使用して、Windows ウィンドウ内でマウスをドラッグします。

<a name="uo-drag-引数"></a>
### 引数

- `id` — 特定のアイテム/文字のシリアル: 数値、16 進数/10 進数の文字列、self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus または保存された名前 AddObject。これはtypeではありません。オブジェクトはロードされている必要があります。行動の前にExistsを確認してください。
- `amount` — 1 つのスタック内のユニットの数。 0 または負の値はスタック全体を意味します。ポジティブは利用可能な数量によって制限されます。 MassMove を制限するのはスタックの数ではありません。存在しない場合は、0 に相当します。
- `timeout` - オプションの 3 番目の引数: 指定されたミリ秒数まで監視可能な Picking を待ちます。デフォルトは 0 です。負の値は 0 に相当します。
- `fromX` — 4 つの int 形式のみ: クライアント ウィンドウのピクセル単位のマウスの最初の X。
- `fromY` — クライアント ウィンドウ ピクセルの初期マウス Y。
- `toX` — マウスの末尾の X をピクセル単位で表します。
- `toY` — マウスの末尾の Y をピクセル単位で表します。

<a name="uo-drag-戻り値"></a>
### 戻り値

1..3 int 引数の場合: 1 — リフト要求はクライアントによって受け入れられました (タイムアウト > 0 では、ビジー カーソルも観察されました)。 0 — リフトが拒否されたか、タイムアウトが経過しました。 4 つの引数が null の場合、戻り値はありません。これはID のアイテムではありません。

<a name="uo-drag-動作"></a>
### 動作

- ゲーム転送の場合、推奨される形式は id[,amount[,timeout]] の後に DropItem または 1 つの MoveItem が続く形式です。
- fromX/fromY/toX/toY フォームは、Windows のマウス イベント (移動、押し、移動、解放) を使用します。サーバーの確認はなく、ウィンドウの実際のコンテンツ/フォーカスに依存します。
- カーソルがビジー状態であっても、宛先への転送が成功したことにはなりません。キャプチャとリリースは別のアクションです。

<a name="uo-drag-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-drag-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Drag("lasttarget");
UO.Print("Drag: " + Convert.ToString(result));
```

<a name="uo-drag-1スタック全体を取り出してバックパックに入れます---直接スクリプト"></a>
#### 1。スタック全体を取り出してバックパックに入れます - 直接スクリプト

**引数と実行の流れ：**

- 戦利品 - serial から AddObject。 amount=0 はスタック全体を意味します。 -1/-1 はガンプ内の自動配置を設定します。
- DropItem は同じランタイムのキャプチャを終了します。 1 つは、サーバーの確認ではなく、リクエストが送信されたことを意味します。

```csharp
if (Truth(UO.Drag("loot", 0)))
{
    var dropped = UO.DropItem("backpack", -1, -1, 0);
    UO.Print("Drop request: " + Convert.ToString(dropped));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-drag-2待機を制限してスタックの一部を取得---スクリプト関数"></a>
#### 2。待機を制限してスタックの一部を取得 - スクリプト関数

**引数と実行の流れ：**

- amount=10 — 1 つのスタックで最大 10 ユニットまで。タイムアウト=500ミリ秒。
- 44/55 - 地図ではなく、バックパック内の座標。アイテムを取得できない場合、DropItem は呼び出されません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Drag("loot", 10, 500)))
    {
        var dropped = UO.DropItem("backpack", 44, 55, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-drag-3握る前に忙しい手をチェックする---スクリプトクラス"></a>
#### 3。握る前に忙しい手をチェックする - スクリプトクラス

**引数と実行の流れ：**

- 1 つの引数 Drag はスタック全体とタイムアウト = 0 を意味します。
- Picking はクライアントの共有カーソルをチェックします。 2 つの独立した移行を同時に実行しないでください。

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
        if (Truth(UO.Picking() == 0))
        {
            if (Truth(UO.Drag("loot")))
            {
                var dropped = UO.DropItem("backpack", -1, -1, 0);
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-drag-4-4-つのマウス座標---直接スクリプト"></a>
#### 4。 4 つのマウス座標 - 直接スクリプト

**引数と実行の流れ：**

- これらはウィンドウ ピクセルです: 開始 (100,120)、終了 (260,180)。 serial、量、タイムアウトはありません。
- 必要な要素がこれらの場所にある場合にのみ使用してください。オブジェクトの場合は、serial によるアドレス指定の方が信頼性が高くなります。

```csharp
UO.Drag(100, 120, 260, 180);
```

---

<a name="uo-dragitem"></a>
## UO.DragItem

[Українська](UO-Topic-items#uo-dragitem) · [Русский](RU-UO-Topic-items#uo-dragitem) · [English](EN-UO-Topic-items#uo-dragitem) · [Deutsch](DE-UO-Topic-items#uo-dragitem) · [Français](FR-UO-Topic-items#uo-dragitem) · [Italiano](IT-UO-Topic-items#uo-dragitem) · [Español](ES-UO-Topic-items#uo-dragitem) · [繁體中文](ZH-TW-UO-Topic-items#uo-dragitem) · [日本語](JA-UO-Topic-items#uo-dragitem) · [한국어](KO-UO-Topic-items#uo-dragitem)

<a name="uo-dragitem-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.DragItem(object? arg0, object? arg1);
```

特定のアイテムを選択し、それをこのランタイム DropItem のために記憶します。

<a name="uo-dragitem-引数"></a>
### 引数

- `ObjID` — 特定のアイテム/文字のシリアル: 数値、16 進数/10 進数の文字列、self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus または保存された名前 AddObject。これはtypeではありません。オブジェクトはロードされている必要があります。行動の前にExistsを確認してください。
- `Count` — 1 つのスタック内のユニットの数。 0 または負の値はスタック全体を意味します。ポジティブは利用可能な数量によって制限されます。 MassMove を制限するのはスタックの数ではありません。

<a name="uo-dragitem-戻り値"></a>
### 戻り値

int 1 — クライアントは上昇を受け入れました。 0 - アイテムが見つからないか、PickUp が拒否されました。互換性メタデータ object?任意の結果タイプを意味するものではありません。ここはserialではありません。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="uo-dragitem-動作"></a>
### 動作

- 両方の引数が必要です。確認を待つ組み込み機能はありません。形式 Drag(id,amount,timeout) は、ローカル Picking の待機を追加します。
- キャプチャが成功したら、アクション DropItem を完了します。マウスで手動で選択した項目は、このランタイムの DragItem メモリを設定しません。

<a name="uo-dragitem-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-dragitem-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.DragItem("lasttarget", 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-dragitem-1スタック全体を引き上げる---直接スクリプト"></a>
#### 1。スタック全体を引き上げる - 直接スクリプト

**引数と実行の流れ：**

- ObjID=loot via AddObject、Count=0 はスタック全体です。
- 2番目のチームは同じ拾ったアイテムをドロップします。

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dragitem-2-5つのユニットを上げる---スクリプト機能"></a>
#### 2。 5つのユニットを上げる - スクリプト機能

**引数と実行の流れ：**

- ObjID を serial に置き換えます。 Count=5 は、同じスタックのユニットを指します。
- 場所44/55はバックパックガンプ内にあります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.DragItem(0x40001234, 5)))
    {
        var ok = UO.DropItem("backpack", 44, 55, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dragitem-3失敗したキャプチャを表示---スクリプト-クラス"></a>
#### 3。失敗したキャプチャを表示 - スクリプト クラス

**引数と実行の流れ：**

- picked — int 1/0.
- キャプチャが失敗した後は DropItem を呼び出さないでください。カーソルは別のアクティビティに属している可能性があります。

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
        var picked = UO.DragItem("loot", 0);
        if (Truth(picked == 0))
        {
            UO.Print("Item was not picked up");
        }
        else
        {
            var ok = UO.DropItem("backpack", -1, -1, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-drop"></a>
## UO.Drop

[Українська](UO-Topic-items#uo-drop) · [Русский](RU-UO-Topic-items#uo-drop) · [English](EN-UO-Topic-items#uo-drop) · [Deutsch](DE-UO-Topic-items#uo-drop) · [Français](FR-UO-Topic-items#uo-drop) · [Italiano](IT-UO-Topic-items#uo-drop) · [Español](ES-UO-Topic-items#uo-drop) · [繁體中文](ZH-TW-UO-Topic-items#uo-drop) · [日本語](JA-UO-Topic-items#uo-drop) · [한국어](KO-UO-Topic-items#uo-drop)

<a name="uo-drop-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Drop(object? arg0);
int UO.Drop(object? arg0, object? arg1);
int UO.Drop(object? arg0, object? arg1, object? arg2);
dynamic UO.Drop(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

指定されたアイテムの完全な転送を実行します。デフォルトでは、キャラクターの下の地面に転送されます。

<a name="uo-drop-引数"></a>
### 引数

- `object` — 特定のアイテム/文字のシリアル: 数値、16 進数/10 進数の文字列、self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus または保存された名前 AddObject。これはtypeではありません。オブジェクトはロードされている必要があります。行動の前にExistsを確認してください。
- `ObjID` — 特定のアイテム/文字のシリアル: 数値、16 進数/10 進数の文字列、self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus または保存された名前 AddObject。これはtypeではありません。オブジェクトはロードされている必要があります。行動の前にExistsを確認してください。
- `count` — 1 つのスタック内のユニットの数。 0 または負の値はスタック全体を意味します。ポジティブは利用可能な数量によって制限されます。 MassMove を制限するのはスタックの数ではありません。カウントのない短い形式では、0 となります。
- `Count` — 1 つのスタック内のユニットの数。 0 または負の値はスタック全体を意味します。ポジティブは利用可能な数量によって制限されます。 MassMove を制限するのはスタックの数ではありません。カウントのない短い形式では、0 となります。
- `destination` - 3 つの引数を持つ形式のみ: コンテナのシリアル番号またはセット名 AddObject; backpack/self/myはバックパック、receiving/catchbag - SetCatchBag、それなしの場合はバックパックを選択します。 lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus は、正しいコンテナーに解決された場合に有効です。 ground または 0 は土地を明示的に選択します。 -1—同じバックパックセレクター。不明な名前または指定されていない名前を指定すると、アイテムがキャプチャされる前にエラーが発生します。宛先引数を指定しないと、バックパックが使用されます。
- `X` - 5 引数形式のみ: 地球上の世界 X の目的地。
- `Y` — 5 引数形式のワールド Y。
- `Z` — 5 引数形式のワールド高さ。

<a name="uo-drop-戻り値"></a>
### 戻り値

int 1 — クライアントによって受け入れられた完全な転送リクエスト。 0 - 失敗しました。 5 引数の互換形式には object? というメタデータがありますが、実際には int 1/0 も返します。これは以前に取得した DragItem のリセットではありません。それには DropItem を使用します。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="uo-drop-動作"></a>
### 動作

- 1、2、3、5 引数を持つフォームが登録されます。引数が 4 つある形式はありません。
- Drop(item) はスタック全体をその下の地面に転送します。 Drop(item,count) は単位を指定します。 Drop(item,count,destination) はコンテナを許可します。
- Drop(item,count,X,Y,Z) は常に土地を意味します。ガンプ座標を含むコンテナの場合は、MoveItem を使用します。
- リフティング、DropCheckCoord、サーバーチェック制限が適用されます。チームは納品の個別の確認を待ちません。

<a name="uo-drop-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-drop-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Drop("lasttarget");
UO.Print("Drop: " + Convert.ToString(result));
```

<a name="uo-drop-1スタック全体が足元にあります---直接スクリプト"></a>
#### 1。スタック全体が足元にあります - 直接スクリプト

**引数と実行の流れ：**

- デフォルトでは、object=loot via AddObject、count=0。
- 目的地 - 地面上のキャラクターの現在のポイント。

```csharp
var ok = UO.Drop("loot");
```

<a name="uo-drop-2バックパックに-5-つのユニット---スクリプト機能"></a>
#### 2。バックパックに 5 つのユニット - スクリプト機能

**引数と実行の流れ：**

- count=5 1 つのスタックの単位。目的地=backpack。
- ここの 3 番目の引数は X ではなくコンテナです。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.Drop("loot", 5, "backpack");
    return null;
}
```

<a name="uo-drop-3地上の明示的なポイント---シナリオ-クラス"></a>
#### 3。地上の明示的なポイント - シナリオ クラス

**引数と実行の流れ：**

- ObjID を serial に置き換えます。 Count=0 スタック全体。 X/Y/Z=1445/1690/0。
- このフォームの場合、3 番目の値は X です。予備のDragは必要ありません。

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
        var ok = UO.Drop(0x40001234, 0, 1445, 1690, 0);
        return null;
    }
}
```

---

<a name="uo-dropcheckcoord"></a>
## UO.DropCheckCoord

[Українська](UO-Topic-items#uo-dropcheckcoord) · [Русский](RU-UO-Topic-items#uo-dropcheckcoord) · [English](EN-UO-Topic-items#uo-dropcheckcoord) · [Deutsch](DE-UO-Topic-items#uo-dropcheckcoord) · [Français](FR-UO-Topic-items#uo-dropcheckcoord) · [Italiano](IT-UO-Topic-items#uo-dropcheckcoord) · [Español](ES-UO-Topic-items#uo-dropcheckcoord) · [繁體中文](ZH-TW-UO-Topic-items#uo-dropcheckcoord) · [日本語](JA-UO-Topic-items#uo-dropcheckcoord) · [한국어](KO-UO-Topic-items#uo-dropcheckcoord)

<a name="uo-dropcheckcoord-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.DropCheckCoord();
dynamic UO.DropCheckCoord(object? arg0);
```

地面にアイテムをドロップするときの座標範囲チェックを読み取りまたは変更します。

<a name="uo-dropcheckcoord-引数"></a>
### 引数

- `value` — オプションの値: 0 は無効になり、ゼロ以外の int は有効になります。引数がない場合、状態は読み取られるだけです。

<a name="uo-dropcheckcoord-戻り値"></a>
### 戻り値

int 0/1 — 可能な記録後の現在の状態。どちらの形式も数値を返します。

<a name="uo-dropcheckcoord-動作"></a>
### 動作

- MoveItemChecked が地面に割り当てられ、フラグがオンになると、キャラクターから2 セルを超えるチェビシェフ X/Y 距離が拒否されます。このチェックでは座標は変更されず、サーバーの転送許可もチェックされません。コンテナの割り当てはこのフラグに限定されません。

<a name="uo-dropcheckcoord-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-dropcheckcoord-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.DropCheckCoord();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-dropcheckcoord-1フラグの読み取り---直接スクリプト"></a>
#### 1。フラグの読み取り - 直接スクリプト

**引数と実行の流れ：**

- 読み取りは、現在の正規化された設定を返します。

```csharp
var enabled = UO.DropCheckCoord();
UO.Print(Convert.ToString(enabled));
```

<a name="uo-dropcheckcoord-2範囲保護を有効にする---スクリプト機能"></a>
#### 2。範囲保護を有効にする - スクリプト機能

**引数と実行の流れ：**

- MoveItemChecked を介した地上移動は 2 マスに制限されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var enabled = UO.DropCheckCoord(1);
    UO.Print(Convert.ToString(enabled));
    return null;
}
```

<a name="uo-dropcheckcoord-3設定の復元---スクリプトクラス"></a>
#### 3。設定の復元 - スクリプトクラス

**引数と実行の流れ：**

- 元の値が保存され、明示的に復元されます。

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
        var old = UO.DropCheckCoord();
        var temporary = UO.DropCheckCoord(0);
        var restored = UO.DropCheckCoord(old);
        return null;
    }
}
```

---

<a name="uo-dropdelay"></a>
## UO.DropDelay

[Українська](UO-Topic-items#uo-dropdelay) · [Русский](RU-UO-Topic-items#uo-dropdelay) · [English](EN-UO-Topic-items#uo-dropdelay) · [Deutsch](DE-UO-Topic-items#uo-dropdelay) · [Français](FR-UO-Topic-items#uo-dropdelay) · [Italiano](IT-UO-Topic-items#uo-dropdelay) · [Español](ES-UO-Topic-items#uo-dropdelay) · [繁體中文](ZH-TW-UO-Topic-items#uo-dropdelay) · [日本語](JA-UO-Topic-items#uo-dropdelay) · [한국어](KO-UO-Topic-items#uo-dropdelay)

<a name="uo-dropdelay-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.DropDelay();
dynamic UO.DropDelay(object? arg0);
```

アイテム転送で使用されるGrabDelay 実行時遅延を読み取りまたは変更します。

<a name="uo-dropdelay-引数"></a>
### 引数

- `value` — ミリ秒単位のオプションの遅延。ブリッジ制限は 50..10000 です。

<a name="uo-dropdelay-戻り値"></a>
### 戻り値

現在の GrabDelay で int 引数なし。両方のフォームのメタデータに object? が含まれている場合でも、入力フォームは null を返します。

<a name="uo-dropdelay-動作"></a>
### 動作

- SetDropDelay と GetDropDelay は状態を使用します。 GrabDelay。この設定では、サーバーによる転送の完了の確認ではなく、クライアントによる転送の遅延を指定します。

<a name="uo-dropdelay-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-dropdelay-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.DropDelay();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-dropdelay-1読み取り遅延---直接スクリプト"></a>
#### 1。読み取り遅延 - 直接スクリプト

**引数と実行の流れ：**

- 読み取りはミリ秒を返します。

```csharp
var ms = UO.DropDelay();
UO.Print(Convert.ToString(ms));
```

<a name="uo-dropdelay-2遅延の設定---スクリプト関数"></a>
#### 2。遅延の設定 - スクリプト関数

**引数と実行の流れ：**

- このエントリは 250 ミリ秒を設定します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.DropDelay(250);
    return null;
}
```

<a name="uo-dropdelay-3ボーダーボトム---スクリプトクラス"></a>
#### 3。ボーダーボトム - スクリプトクラス

**引数と実行の流れ：**

- ゼロは 50 ミリ秒に制限され、その後は前の値に戻ります。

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
        var previous = UO.DropDelay();
        UO.DropDelay(0);
        UO.Print(Convert.ToString(UO.DropDelay()));
        UO.DropDelay(previous);
        return null;
    }
}
```

---

<a name="uo-drophere"></a>
## UO.DropHere

[Українська](UO-Topic-items#uo-drophere) · [Русский](RU-UO-Topic-items#uo-drophere) · [English](EN-UO-Topic-items#uo-drophere) · [Deutsch](DE-UO-Topic-items#uo-drophere) · [Français](FR-UO-Topic-items#uo-drophere) · [Italiano](IT-UO-Topic-items#uo-drophere) · [Español](ES-UO-Topic-items#uo-drophere) · [繁體中文](ZH-TW-UO-Topic-items#uo-drophere) · [日本語](JA-UO-Topic-items#uo-drophere) · [한국어](KO-UO-Topic-items#uo-drophere)

<a name="uo-drophere-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.DropHere(object? arg0);
```

指定されたアイテム/スタック全体をキャラクターの現在のポイントの地面に転送します。

<a name="uo-drophere-引数"></a>
### 引数

- `object` — 特定のアイテム/文字のシリアル: 数値、16 進数/10 進数の文字列、self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus または保存された名前 AddObject。これはtypeではありません。オブジェクトはロードされている必要があります。行動の前にExistsを確認してください。

<a name="uo-drophere-戻り値"></a>
### 戻り値

int 1 — 転送リクエストはクライアントによって受け入れられました。 0 - 未完了です。これはserial やサーバーの確認ではありません。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="uo-drophere-動作"></a>
### 動作

- フォームは 1 つの引数だけで登録されています。スタックの一部には、Drop(item,count) または MoveItem を使用します。
- X/Y/Z は通話中にキャラクターから取得されます。事前の DragItem は必要ありません。

<a name="uo-drophere-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-drophere-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.DropHere(UO.LastTarget());
UO.Print("DropHere: " + Convert.ToString(result));
```

<a name="uo-drophere-1既知のアイテムを投げる---直接スクリプト"></a>
#### 1。既知のアイテムを投げる - 直接スクリプト

**引数と実行の流れ：**

- object - serial、実際のものに置き換えます。
- スタック全体がキャラクターに転送されます。

```csharp
var ok = UO.DropHere(0x40001234);
```

<a name="uo-drophere-2保存した名前を使用---スクリプト機能"></a>
#### 2。保存した名前を使用 - スクリプト機能

**引数と実行の流れ：**

- 戦利品はAddObject経由で指定されます。
- Exists は、サーバーの移行許可ではなく、可用性をチェックします。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("loot")))
    {
        var ok = UO.DropHere("loot");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-drophere-3クライアント障害の処理---スクリプト-クラス"></a>
#### 3。クライアント障害の処理 - スクリプト クラス

**引数と実行の流れ：**

- ok — int 1/0.
- サーバー結果を確認するには、アイテムの位置とコンテナを個別に確認してください。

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
        var ok = UO.DropHere("loot");
        if (Truth(ok == 0))
        {
            UO.Print("Drop request was not accepted");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-dropitem"></a>
## UO.DropItem

[Українська](UO-Topic-items#uo-dropitem) · [Русский](RU-UO-Topic-items#uo-dropitem) · [English](EN-UO-Topic-items#uo-dropitem) · [Deutsch](DE-UO-Topic-items#uo-dropitem) · [Français](FR-UO-Topic-items#uo-dropitem) · [Italiano](IT-UO-Topic-items#uo-dropitem) · [Español](ES-UO-Topic-items#uo-dropitem) · [繁體中文](ZH-TW-UO-Topic-items#uo-dropitem) · [日本語](JA-UO-Topic-items#uo-dropitem) · [한국어](KO-UO-Topic-items#uo-dropitem)

<a name="uo-dropitem-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.DropItem(object? arg0, object? arg1, object? arg2, object? arg3);
```

同じランタイムで Drag/DragItem によって以前に正常に選択されたアイテムをリセットします。

<a name="uo-dropitem-引数"></a>
### 引数

- `MoveIntoID` — シリアル宛先、backpack またはセット名 AddObject。 0 という数字は地球を意味します。 self ではなく backpack を使用します: この低レベルの引数は、self をキャラクターの serial に解決します。
- `X` — コンテナの場合 — ガンプ内に置きます (-1/65535 自動的に)。地球のために - 世界X。
- `Y` — コンテナの場合 — ガンプ内に置きます (-1/65535 自動的に)。地球のために - 世界Y。
- `Z` — 高さをリセットします。コンテナ内では通常 0、地上では実際の Z 点です。

<a name="uo-dropitem-戻り値"></a>
### 戻り値

int 1 - リセットが送信され、カーソルはドロップ済みとマークされます。 0 - 成功した DragItem がありません。カーソルが変更されているかアクセスできないか、割り当てが無効です。メタデータ object?互換性によってこの結果は変わりません。量やserialではありません。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="uo-dropitem-動作"></a>
### 動作

- 4 つの引数はすべて必須です。このオプションはアイテムを再取得しません。 Drop と MoveItem は完全なキャリーオーバー serial を実行します。
- 保持しているのがこのランタイムに記憶されている項目であることが確認されます。他人が持って行った物や手で持った物は、誤って落としてはいけません。
- 送信後、キャプチャメモリはクリアされます。 GrabDelay を設定すると、スクリプト フローに一時停止が追加されます。復帰後にサーバー障害が発生する可能性があります。

<a name="uo-dropitem-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-dropitem-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.DropItem("backpack", -1, -1, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-dropitem-1自動バックパックスペース---直接スクリプト"></a>
#### 1。自動バックパックスペース - 直接スクリプト

**引数と実行の流れ：**

- MoveIntoID=backpack, X/Y=-1, Z=0.
- キャプチャが成功したことはリリース前に検証されます。

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dropitem-2胸部内部の空間---スクリプト機能"></a>
#### 2。胸部内部の空間 - スクリプト機能

**引数と実行の流れ：**

- チェストは AddObject 経由で指定されます。 X=60/Y=70 — ガンプの座標。
- amount=10 は Drag を参照し、DropItem には独自の数量がありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Drag("loot", 10)))
    {
        var ok = UO.DropItem("chest", 60, 70, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dropitem-3キャラクターの下の地面に配置---シナリオクラス"></a>
#### 3。キャラクターの下の地面に配置 - シナリオクラス

**引数と実行の流れ：**

- MoveIntoID=0 は明らかに土地を選択します。
- X/Y/Z はワールド ポイントであり、コンテナの座標ではありません。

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
        var z = UO.GetZ();
        if (Truth(UO.DragItem("loot", 0)))
        {
            var ok = UO.DropItem(0, x, y, z);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-dye"></a>
## UO.Dye

[Українська](UO-Topic-items#uo-dye) · [Русский](RU-UO-Topic-items#uo-dye) · [English](EN-UO-Topic-items#uo-dye) · [Deutsch](DE-UO-Topic-items#uo-dye) · [Français](FR-UO-Topic-items#uo-dye) · [Italiano](IT-UO-Topic-items#uo-dye) · [Español](ES-UO-Topic-items#uo-dye) · [繁體中文](ZH-TW-UO-Topic-items#uo-dye) · [日本語](JA-UO-Topic-items#uo-dye) · [한국어](KO-UO-Topic-items#uo-dye)

<a name="uo-dye-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Dye(object? arg0);
void UO.Dye(object? arg0, object? arg1);
```

転写されたカラーリングアイテムを使用します。 2 番目の引数は、オブジェクト UO.Wait-target を事前に設定します。

<a name="uo-dye-引数"></a>
### 引数

- `dyeObject` — オブジェクトのシリアル番号、または self/backpack/lasttarget/saved オブジェクトのサポートされている名前。数値文字列と 0x 文字列は実行時に解決されます。
- `target` - オプションのオブジェクト/serial 次のターゲット。 2 番目の引数がないと、新しい目標は設定されません。

<a name="uo-dye-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="uo-dye-動作"></a>
### 動作

- 2 つの引数の形式は、最初に WaitTargetObject(ターゲット) を呼び出し、次に UseObject(dyeObject) を呼び出します。引数が 1 つの形式では、主語のみが使用されます。これはアクションを送信しています。色、着色権、合計はサーバーによって決定されます。

<a name="uo-dye-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-dye-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.Dye");
UO.Dye(UO.LastObject());
```

<a name="uo-dye-1染料アイテムの使用---ダイレクトスクリプト"></a>
#### 1。染料アイテムの使用 - ダイレクトスクリプト

**引数と実行の流れ：**

- 引数が 1 つの呼び出しでは、ターゲットは指定されません。

```csharp
var dye = UO.LastObject();
if (Truth(UO.Exists(dye)))
{
    UO.Dye(dye);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dye-2カラー選択ターゲット---スクリプト関数"></a>
#### 2。カラー選択ターゲット - スクリプト関数

**引数と実行の流れ：**

- Target は染料をダブルクリックする前に配置されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var dye = UO.LastObject();
    var target = UO.LastTarget();
    if (Truth(UO.Exists(dye)) && Truth(UO.Exists(target)))
    {
        UO.Dye(dye, target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dye-3保存された名前---スクリプト-クラス"></a>
#### 3。保存された名前 - スクリプト クラス

**引数と実行の流れ：**

- この例では、以前に保存した名前「dye」と「cloth」を使用します。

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
        if (Truth(UO.Exists("dye")) && Truth(UO.Exists("cloth")))
        {
            UO.Dye("dye", "cloth");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-easyobject"></a>
## UO.EasyObject

[Українська](UO-Topic-items#uo-easyobject) · [Русский](RU-UO-Topic-items#uo-easyobject) · [English](EN-UO-Topic-items#uo-easyobject) · [Deutsch](DE-UO-Topic-items#uo-easyobject) · [Français](FR-UO-Topic-items#uo-easyobject) · [Italiano](IT-UO-Topic-items#uo-easyobject) · [Español](ES-UO-Topic-items#uo-easyobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-easyobject) · [日本語](JA-UO-Topic-items#uo-easyobject) · [한국어](KO-UO-Topic-items#uo-easyobject)

<a name="uo-easyobject-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.EasyObject(object? arg0);
void UO.EasyObject(object? arg0, object? arg1);
```

インタラクティブなターゲット クエリを使用せずにオブジェクト名を保存します。

<a name="uo-easyobject-引数"></a>
### 引数

- `name` — ランタイム オブジェクト エントリの名前。string に解決されます。
- `object` - オプションのserial/リンク。それがなければ、GetLastObject は保存されます。

<a name="uo-easyobject-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="uo-easyobject-動作"></a>
### 動作

- State.Objects.Set は名前エントリを置き換えます。引数が 1 つの形式では、LastTarget ではなく、最後に使用されたオブジェクトが使用されます。ワールド内のオブジェクトの存在は、このブランチによって個別にチェックされません。

<a name="uo-easyobject-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-easyobject-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.EasyObject");
UO.EasyObject("last-used");
```

<a name="uo-easyobject-1最後のオブジェクトを保存---直接スクリプト"></a>
#### 1。最後のオブジェクトを保存 - 直接スクリプト

**引数と実行の流れ：**

- 現在のLastObjectには名前が付けられています。

```csharp
UO.EasyObject("last-used");
```

<a name="uo-easyobject-2自分自身を保存---スクリプト機能"></a>
#### 2。自分自身を保存 - スクリプト機能

**引数と実行の流れ：**

- 2 引数形式では、渡された serial が保持されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.EasyObject("me", UO.Self());
    return null;
}
```

<a name="uo-easyobject-3一時エントリの削除---スクリプト-クラス"></a>
#### 3。一時エントリの削除 - スクリプト クラス

**引数と実行の流れ：**

- Forget は、保存された名前の関連付けのみを削除します。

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
        UO.EasyObject("temporary", UO.Self());
        UO.Forget("temporary");
        return null;
    }
}
```

---

<a name="uo-emptycontainer"></a>
## UO.EmptyContainer

[Українська](UO-Topic-items#uo-emptycontainer) · [Русский](RU-UO-Topic-items#uo-emptycontainer) · [English](EN-UO-Topic-items#uo-emptycontainer) · [Deutsch](DE-UO-Topic-items#uo-emptycontainer) · [Français](FR-UO-Topic-items#uo-emptycontainer) · [Italiano](IT-UO-Topic-items#uo-emptycontainer) · [Español](ES-UO-Topic-items#uo-emptycontainer) · [繁體中文](ZH-TW-UO-Topic-items#uo-emptycontainer) · [日本語](JA-UO-Topic-items#uo-emptycontainer) · [한국어](KO-UO-Topic-items#uo-emptycontainer)

<a name="uo-emptycontainer-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.EmptyContainer(object? arg0);
int UO.EmptyContainer(object? arg0, object? arg1);
int UO.EmptyContainer(object? arg0, object? arg1, object? arg2);
```

チェスト、バッグ、死体の直接の中身をすべて指定されたコンテナに移します。最初のパラメータは常にミリ秒単位の遅延です。ソースが指定されていない場合は、ローカル スコープが表示されます。ソース コンテナを選択します。デフォルトの宛先は現在のキャラクターのバックパックです。

<a name="uo-emptycontainer-引数"></a>
### 引数

- `delay` — 最初に必要なパラメータ: 転送間の遅延 (ミリ秒単位)。たとえば、350 - 0,35 秒です。整数値が使用されます。マイナスのものは 0 に減ります。 GrabDelay はこの遅延に個別に追加されません。最後の一時停止は、次の行が最後のリクエストを追い越さないように保存されます。
- `source` — 2 番目のオプションのパラメータ: ソースコンテナの serial、数値/16 進文字列、または保存されたオブジェクト名。 lastobject、lastcontainer、lasttarget、lastcorpse、backpack/myがサポートされています。パラメータが欠落しているか、0 に等しい場合は、十字線が表示されます。コンテナアイテムまたは死体を選択します。 Esc はアクションをキャンセルします。
- `destination` - 3 番目のオプションのパラメーターは、serial、または宛先コンテナーの保存された名前です。 backpack/self/my キャラクターのバックパックを選択します。 receiving/catchbag インストールされている SetCatchBag コンテナ (インストールされていない場合はバックパック) を選択します。 lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus は、アクセス可能なコンテナーに解決される場合に有効です。不明なエイリアスまたは未設定のエイリアスではエラーが発生します。パラメータが指定されていない場合は、バックパックが使用されます。 receiving コンテナ設定によってこの選択は変更されません。宛先は存在し、送信元とは異なる必要があります。 Ground/0 は、ここでは有効な宛先コンテナではありません。

<a name="uo-emptycontainer-戻り値"></a>
### 戻り値

int: ソースが空ではなく、選択された各直接アイテムに対して転送リクエストを送信できる場合は、1。 0 ソースが空、スコープがキャンセルされた、宛先が正しくない、ダウンロード タイムアウト、または部分的/完全な送信失敗の場合。これはクライアントのリクエストの結果であり、サーバーによって空になることが確認されたことを保証するものではありません。

<a name="uo-emptycontainer-動作"></a>
### 動作

- 正確な形式: EmptyContainer(遅延)、EmptyContainer(遅延、ソース)、EmptyContainer(遅延、ソース、宛先)。ゲームチャットでは、標準の接頭辞: ,emptycontainer 350; を使用してチャットします。スクリプトより: UO.EmptyContainer(350)。
- 照準を合わせる場合、コマンドは選択、キャンセル、または緊急停止を待ちます。クライアントはイメージとネットワークを更新し続けます。 Esc はキャリーを送信せず、古いオブジェクトを使用せず、0 を返します。この選択を別のサイトに置き換えた場合も、アクションはキャンセルされます。
- コンテンツがまだダウンロードされていない場合、クライアントはソースを開き、サーバーが応答するまで 3000 ミリ秒まで待機します。クライアントから隠蔽されたコンテンツは、サーバー データを取得しない限り転送できません。チェストにアクセスできない/遠すぎる場合、またはサーバーが禁止されている場合は、別のコンテナを選択するのではなく失敗します。
- データを受信後、直接項目のリストが作成されます。各スタックは、一度に 1 つのキャプチャとリセットのリクエストで全体が移行されます。密閉されたバッグを丸ごと持ち運べます。その内容は個別に検索されません。後で追加された新しい項目は現在のリストには含まれていません。
- 各リクエストの前に、アイテムが元のコンテナ内にまだあるかどうかが再チェックされます。コンテナをそれ自体またはその子の中にネストすることはできません。カーソルが別の項目で占有されている場合、コマンドはユーザーに代わってカーソルをリセットしません。
- 宛先コンテナがなくなってもバックパックでは置き換えられません。 1 という結果は、サーバーがすべてのアクションを受け入れたことを意味するものではありません。必要に応じて、サーバーを更新した後に内容を確認してください。緊急停止により待機が中断されます。すでに送信されたアクションはロールバックされません。
- 不明な保存名または無効な引数形式により、0 が返されるのではなく、API エラーが発生します。これを有効な serial 欠落オブジェクトと区別してください。この場合、操作は 0 を返します。

<a name="uo-emptycontainer-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-emptycontainer-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.EmptyContainer(350);
UO.Print("EmptyContainer: " + Convert.ToString(result));
```

<a name="uo-emptycontainer-1照準器付きのチェストまたは死体を選択してバックパックに転送---直接スクリプト"></a>
#### 1。照準器付きのチェストまたは死体を選択してバックパックに転送 - 直接スクリプト

**引数と実行の流れ：**

- 唯一のパラメータ late=350 は、間隔 350 ミリ秒を指定します。ソースが欠落しているため、十字線が表示されます。
- 宛先も欠落しています。中身はキャラクターのバックパックに移動します。その中にある 1 つのアイテムだけでなく、コンテナ/死体自体を選択してください。
- 送信すると、1 または 0 が受信されます。 0 の意味は、キャンセル、空虚、失敗を組み合わせたものです。詳細は誌面もご覧ください。

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-emptycontainer-2有名なチェストからスコープなしのバックパックまで---スクリプト機能"></a>
#### 2。有名なチェストからスコープなしのバックパックまで - スクリプト機能

**引数と実行の流れ：**

- 遅延=350;ソースはチェストの実際の serial です。おおよその ID をあなたのものに置き換えてください。光景は現れない。
- 3 番目のパラメータは指定されていないため、destination=backpack になります。すべてのタイプの直接アイテムとフルスタックがキャリーオーバーに含まれます。
- Print は、項目数やサーバーの確認ではなく、クライアントの送信結果を印刷します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var source = "0x40001234";
    var sent = UO.EmptyContainer(350, source);
    UO.Print("Client request result: " + Convert.ToString(sent));
    return null;
}
```

<a name="uo-emptycontainer-3選択した-2-つのコンテナ間---スクリプト-クラス"></a>
#### 3。選択した 2 つのコンテナ間 - スクリプト クラス

**引数と実行の流れ：**

- AddObject にパラメータを 1 つ指定すると、オブジェクトを選択するよう求められ、その名前が保存されます。 2 つの選択は順番に行われます。
- U EmptyContainer delay=350;ソース=ソース_バッグ;目的地=目的地_バッグ。 3 番目のパラメーターは、バックパックではなく特定のバッグを指定します。
- 名前は異なるコンテナーを参照する必要があります。キャンセルされた AddObject は、その名前の以前の意味を削除するため、古いバッグが誤って使用されることはありません。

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
        UO.Print("Select source");
        UO.AddObject("source_bag");
        UO.Print("Select destination");
        UO.AddObject("destination_bag");
        var sent = UO.EmptyContainer(350, "source_bag", "destination_bag");
        UO.Print("Client request result: " + Convert.ToString(sent));
        return null;
    }
}
```

<a name="uo-emptycontainer-4最後に開いたコンテナから特定のチェストまで---直接スクリプト"></a>
#### 4。最後に開いたコンテナから特定のチェストまで - 直接スクリプト

**引数と実行の流れ：**

- 遅延=500 — 0.5 秒間隔。 source=lastcontainer - このクライアントのサーバーによって開かれた最後のコンテナ。
- 目的地 - 胸の明示的な ID;例を置き換えます。 lastcontainer と lastobject は異なる意味を持ち、最後に開かれたコンテナと最後に使用されたオブジェクトです。
- 開始する前に、最後に開いたソースが必要なものであることを確認してください。キャリーは、ネストされたバッグを再帰的に開きません。

```csharp
var destination = "0x40005678";
UO.EmptyContainer(500, "lastcontainer", destination);
```

<a name="uo-emptycontainer-5ソースを視覚的に選択し宛先を事前に指定---スクリプト機能"></a>
#### 5。ソースを視覚的に選択し、宛先を事前に指定 - スクリプト機能

**引数と実行の流れ：**

- 遅延=350; source=0 は、3 番目のパラメーターを渡す機能を保持しながら、スコープを具体的に呼び出します。
- destination=storage は、以前に保存されたチェストを指します。ソースを選択すると、コンテンツがそこに転送されます。
- Esc は、ラップせずに send=0 を返します。ストレージが不明であるか、存在しない場合、別のコンテナは自動的に選択されません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddObject("storage", "0x40005678");
    var sent = UO.EmptyContainer(350, 0, "storage");
    return null;
}
```

---

<a name="uo-exists"></a>
## UO.Exists

[Українська](UO-Topic-items#uo-exists) · [Русский](RU-UO-Topic-items#uo-exists) · [English](EN-UO-Topic-items#uo-exists) · [Deutsch](DE-UO-Topic-items#uo-exists) · [Français](FR-UO-Topic-items#uo-exists) · [Italiano](IT-UO-Topic-items#uo-exists) · [Español](ES-UO-Topic-items#uo-exists) · [繁體中文](ZH-TW-UO-Topic-items#uo-exists) · [日本語](JA-UO-Topic-items#uo-exists) · [한국어](KO-UO-Topic-items#uo-exists)

<a name="uo-exists-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Exists(object? arg0);
```

クライアントのローカル環境に削除されていないオブジェクトが存在するかどうかを確認します。

<a name="uo-exists-引数"></a>
### 引数

- `id` — 特定のオブジェクトの必須 serial/ID: int、16 進文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または name AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しいターゲットを開きません。
- `ObjID` — 特定のオブジェクトの必須 serial/ID: int、16 進文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または name AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しいターゲットを開きません。

<a name="uo-exists-戻り値"></a>
### 戻り値

int 1 - serial はロードされたアイテムまたは mobile に解決されるようになりました。 int 0 - オブジェクトはクライアントにとって不明であるか、削除されているか、エイリアスが設定されていません。これはオブジェクトの存在に関するサーバー応答ではありません。表示領域外のアイテムがサーバー上に存在する可能性があり、ここで 0 が与えられます。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="uo-exists-動作"></a>
### 動作

- ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。
- 結果は読書の瞬間を指します。 UO.Wait またはその他のアクションの後、オブジェクトとそのフラグが変更される場合があります。

<a name="uo-exists-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-exists-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Exists("backpack");
UO.Print("Exists: " + Convert.ToString(result));
```

<a name="uo-exists-1バックパックが利用可能かどうかを確認する---直接スクリプト"></a>
#### 1。バックパックが利用可能かどうかを確認する - 直接スクリプト

**引数と実行の流れ：**

- 引数 backpack は、自分のキャラクターのバックパックのエイリアス serial です。
- 1 は、バックパックの中身がすでに完全に受け取られたこと、またはバックパックが開封されたことを意味するものではありません。

```csharp
var present = UO.Exists("backpack");
if (Truth(present))
{
    UO.Print("Backpack is loaded");
}
else
{
    UO.Print("Backpack is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-exists-2再チェック保存-serial---スクリプト関数"></a>
#### 2。再チェック保存 serial - スクリプト関数

**引数と実行の流れ：**

- target は特定の serial を保存します。新しい値 lasttarget はこれを置き換えません。
- 一時停止 500 ミリ秒後、オブジェクトが見えなくなった可能性があるため、チェックが再度実行されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    await Delay(500);
    if (Truth(UO.Exists(target)))
    {
        UO.Print(UO.GetName(target));
    }
    else
    {
        UO.Print("Saved target is no longer loaded");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-exists-3-id-フォーマットとオブジェクトの存在を区別する---スクリプト-クラス"></a>
#### 3。 ID フォーマットとオブジェクトの存在を区別する - スクリプト クラス

**引数と実行の流れ：**

- GetSerial は、オブジェクトがない場合でも、数値 1073746484 を 0x40001234 としてフォーマットします。
- 次のチェックのみが、現在のローカル ワールドにおけるこの serial の存在を報告します。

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
        var serial = UO.GetSerial("1073746484");
        UO.Print("Serial: " + serial);
        var present = UO.Exists(serial);
        UO.Print("Present 1/0: " + Convert.ToString(present));
        return null;
    }
}
```

---

<a name="uo-forget"></a>
## UO.Forget

[Українська](UO-Topic-items#uo-forget) · [Русский](RU-UO-Topic-items#uo-forget) · [English](EN-UO-Topic-items#uo-forget) · [Deutsch](DE-UO-Topic-items#uo-forget) · [Français](FR-UO-Topic-items#uo-forget) · [Italiano](IT-UO-Topic-items#uo-forget) · [Español](ES-UO-Topic-items#uo-forget) · [繁體中文](ZH-TW-UO-Topic-items#uo-forget) · [日本語](JA-UO-Topic-items#uo-forget) · [한국어](KO-UO-Topic-items#uo-forget)

<a name="uo-forget-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Forget(object? arg0);
```

メッセージなしで、保存された名前を実行時オブジェクトから削除します。

<a name="uo-forget-引数"></a>
### 引数

- `name` — string に変換されるエントリ名。

<a name="uo-forget-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="uo-forget-動作"></a>
### 動作

- ブランチは state.Objects.Remove を呼び出します。 DeleteObject とは異なり、このフォームは確認を印刷したり、名前の欠落を報告したりしません。ゲーム ワールド オブジェクトは削除されません。

<a name="uo-forget-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-forget-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.Forget");
UO.Forget("temporary");
```

<a name="uo-forget-1一時的な名前の削除---直接スクリプト"></a>
#### 1。一時的な名前の削除 - 直接スクリプト

**引数と実行の流れ：**

- 名前と serial との関連付けのみが削除されます。

```csharp
UO.EasyObject("temporary",UO.Self());
UO.Forget("temporary");
```

<a name="uo-forget-2名前がありません---スクリプト関数"></a>
#### 2。名前がありません - スクリプト関数

**引数と実行の流れ：**

- 名前の欠落はメッセージなしで許可されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Forget("missing-example-name");
    return null;
}
```

<a name="uo-forget-3変数からの名前---スクリプトクラス"></a>
#### 3。変数からの名前 - スクリプトクラス

**引数と実行の流れ：**

- 削除は正確な名前文字列を参照します。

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
        var name = "temporary";
        UO.EasyObject(name, UO.Self());
        UO.Forget(name);
        return null;
    }
}
```

---

<a name="uo-getaltname"></a>
## UO.GetAltName

[Українська](UO-Topic-items#uo-getaltname) · [Русский](RU-UO-Topic-items#uo-getaltname) · [English](EN-UO-Topic-items#uo-getaltname) · [Deutsch](DE-UO-Topic-items#uo-getaltname) · [Français](FR-UO-Topic-items#uo-getaltname) · [Italiano](IT-UO-Topic-items#uo-getaltname) · [Español](ES-UO-Topic-items#uo-getaltname) · [繁體中文](ZH-TW-UO-Topic-items#uo-getaltname) · [日本語](JA-UO-Topic-items#uo-getaltname) · [한국어](KO-UO-Topic-items#uo-getaltname)

<a name="uo-getaltname-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetAltName(object? arg0);
```

クライアントが知っているキャラクターのタイトルを読み取ります。たとえば、名前の後の職業や署名などです。

<a name="uo-getaltname-引数"></a>
### 引数

- `ObjID` — type や cliloc ではなく、serial/ID オブジェクトが必須です。 int、10 進数/16 進数の文字列、self、backpack、lasttarget、finditem、または名前 AddObject を受け入れます。 0 はオブジェクトがないことを意味します。

<a name="uo-getaltname-戻り値"></a>
### 戻り値

string — モバイルのタイトルフィールドのテキスト。タイトルが不明な場合、オブジェクトが文字ではない場合、または ID が欠落している場合は空の文字列。これは、serial、フルネーム、またはプロパティの配列ではありません。 GetAltName は GetTitle と同じフィールドを使用します。

<a name="uo-getaltname-動作"></a>
### 動作

- 呼び出し自体はローカル データを読み取り、サーバーを待機せず、シングル クリックも送信しません。名前/タイトルをリクエストするには、ClickOnObject を単独で使用します。応答は非同期で返されます。
- 既存の文字には空の文字列も使用できます。 Exists チェックは、オブジェクトがロードされているかどうかという別の質問に答えます。
- この実装では、代替名がキャラクターの Title フィールドにマップされます。

<a name="uo-getaltname-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-getaltname-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetAltName("self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getaltname-1あなたのキャラクターのタイトル---直接のスクリプト"></a>
#### 1。あなたのキャラクターのタイトル - 直接のスクリプト

**引数と実行の流れ：**

- ObjID=self — 現在のクライアントの文字。
- タイトルにはタイトルのみが含まれます。フィールドが空であっても、スクリプト エラーを意味するものではありません。

```csharp
var title = UO.GetAltName("self");
UO.Print(title);
```

<a name="uo-getaltname-2選択文字の確認---スクリプト機能"></a>
#### 2。選択文字の確認 - スクリプト機能

**引数と実行の流れ：**

- ObjID=id — 最後のターゲットの serial。 GetNameとタイトルは分けて読みます。
- 項目ターゲットには Title フィールドがないため、空の文字列が返されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)))
    {
        var title = UO.GetAltName(id);
        if (Truth(title != ""))
        {
            UO.Print(UO.GetName(id) + " " + title);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getaltname-3読み取る前に名前の入力を求める---スクリプト-クラス"></a>
#### 3。読み取る前に名前の入力を求める - スクリプト クラス

**引数と実行の流れ：**

- 350 — シングルクリック後のミリ秒単位の一時停止の例。これはゲッター パラメーターではありません。
- サーバーが後で応答するか、タイトルを転送しない可能性があります。空の文字列の処理を保持します。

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ClickOnObject(id);
            UO.Wait(350);
            UO.Print(UO.GetAltName(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getcolor"></a>
## UO.GetColor

[Українська](UO-Topic-items#uo-getcolor) · [Русский](RU-UO-Topic-items#uo-getcolor) · [English](EN-UO-Topic-items#uo-getcolor) · [Deutsch](DE-UO-Topic-items#uo-getcolor) · [Français](FR-UO-Topic-items#uo-getcolor) · [Italiano](IT-UO-Topic-items#uo-getcolor) · [Español](ES-UO-Topic-items#uo-getcolor) · [繁體中文](ZH-TW-UO-Topic-items#uo-getcolor) · [日本語](JA-UO-Topic-items#uo-getcolor) · [한국어](KO-UO-Topic-items#uo-getcolor)

<a name="uo-getcolor-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.GetColor();
string UO.GetColor(object? arg0);
```

hue オブジェクトを読み取り、16 進文字列としてフォーマットします。

<a name="uo-getcolor-引数"></a>
### 引数

- `id` はオブジェクトのシリアル/ID であり、graphic/type ではありません。数値、16 進文字列、標準名 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse または名前 AddObject。エイリアスを設定する必要があります。 Existsで存在を確認します。引数なしで登録されたフォームは self を使用します。

<a name="uo-getcolor-戻り値"></a>
### 戻り値

形式「0x0481」のstring - コードhue/色、0x の後の 4 つの 16 進数。オブジェクトが見つからない場合は、「0x0000」が返されます。未塗装のアイテムでも同じコードが発生します。色は graphic/type または独自の serial ではありません。

<a name="uo-getcolor-動作"></a>
### 動作

- クライアントがすでに知っている最新のデータが読み取られます。更新リクエストはサーバーに送信されません。
- 不明なオブジェクトおよびまだ取得されていないプロパティは、null/空の値を持つ可能性があります。 Exists と特定のアクションの条件を確認してください。

<a name="uo-getcolor-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-getcolor-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetColor("lastobject");
UO.Print("GetColor: " + Convert.ToString(result));
```

<a name="uo-getcolor-1最後の項目の色を調べる---直接スクリプト"></a>
#### 1。最後の項目の色を調べる - 直接スクリプト

**引数と実行の流れ：**

- id=lastobject - 最後に使用されたオブジェクト。
- 結果はすでに 16 進文字列になっているため、Int2Hex は必要ありません。

```csharp
var hue = UO.GetColor("lastobject");
UO.Print(hue);
```

<a name="uo-getcolor-2同じ色のオブジェクトを検索---スクリプト関数"></a>
#### 2。同じ色のオブジェクトを検索 - スクリプト関数

**引数と実行の流れ：**

- type と hue はサンプルの異なる特性です。 FindType は両方の 16 進表現を受け入れます。
- 一致 - serial または空の文字列が見つかりました。色はtypeを置き換えません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sample = UO.GetSerial("lastobject");
    if (Truth(UO.Exists(sample)))
    {
        var type = UO.GetGraphic(sample);
        var hue = UO.GetColor(sample);
        var match = UO.FindType(type, hue, "backpack");
        UO.Print(match);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getcolor-3-hue-を比較のために整数に変換する---スクリプト-クラス"></a>
#### 3。 hue を比較のために整数に変換する - スクリプト クラス

**引数と実行の流れ：**

- GetColor は self を読み取ります。 Hex2Int は 16 進テキストを int に変換します。
- null hue は、それ自体では、キャラクターがワールドに存在するかどうかを示しません。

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
        var hue = UO.Hex2Int(UO.GetColor("self"));
        if (Truth(hue == 0))
        {
            UO.Print("Hue is zero");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getflags"></a>
## UO.GetFlags

[Українська](UO-Topic-items#uo-getflags) · [Русский](RU-UO-Topic-items#uo-getflags) · [English](EN-UO-Topic-items#uo-getflags) · [Deutsch](DE-UO-Topic-items#uo-getflags) · [Français](FR-UO-Topic-items#uo-getflags) · [Italiano](IT-UO-Topic-items#uo-getflags) · [Español](ES-UO-Topic-items#uo-getflags) · [繁體中文](ZH-TW-UO-Topic-items#uo-getflags) · [日本語](JA-UO-Topic-items#uo-getflags) · [한국어](KO-UO-Topic-items#uo-getflags)

<a name="uo-getflags-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetFlags(object? arg0);
```

ローカルの既知のオブジェクトから Entity.Flags ビットマスクを読み取ります。

<a name="uo-getflags-引数"></a>
### 引数

- `id` — オブジェクトのシリアル番号、または self/backpack/lasttarget/saved オブジェクトのサポートされている名前。数値文字列と 0x 文字列は実行時に解決されます。

<a name="uo-getflags-戻り値"></a>
### 戻り値

int - オリジナルの Entity.Flags。不明または欠落しているエンティティは 0 を返します。これはマスクであり、論理的な結果ではありません。

<a name="uo-getflags-動作"></a>
### 動作

- GetObject がリンクを解決し、bridge.World.Get がゲーム ストリーム上の Entity.Flags を読み取ります。 null 値は、フラグまたはモデルのないオブジェクトを意味する可能性があります。 Exists はこれらのケースを分離します。このコマンドはステータスの更新を要求しません。

<a name="uo-getflags-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-getflags-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetFlags("self");
UO.Print("GetFlags: " + Convert.ToString(result));
```

<a name="uo-getflags-1自分にフラグを立てる---直接スクリプト"></a>
#### 1。自分にフラグを立てる - 直接スクリプト

**引数と実行の流れ：**

- 現在のキャラクターのマスクが表示されます。

```csharp
var flags = UO.GetFlags("self");
UO.Print(Convert.ToString(flags));
```

<a name="uo-getflags-2既知のターゲット-フラグ---スクリプト機能"></a>
#### 2。既知のターゲット フラグ - スクリプト機能

**引数と実行の流れ：**

- Exists チェックは、欠落しているモデルを識別します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.LastTarget();
    if (Truth(UO.Exists(id)))
    {
        var flags = UO.GetFlags(id);
        UO.Print(Convert.ToString(flags));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getflags-3-serial---スクリプト-クラスが見つかりません"></a>
#### 3。 serial - スクリプト クラスが見つかりません

**引数と実行の流れ：**

- null serial は通常、エンティティと一致せず、0 を返します。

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
        var flags = UO.GetFlags(0);
        UO.Print(Convert.ToString(flags));
        return null;
    }
}
```

---

<a name="uo-getgraphic"></a>
## UO.GetGraphic

[Українська](UO-Topic-items#uo-getgraphic) · [Русский](RU-UO-Topic-items#uo-getgraphic) · [English](EN-UO-Topic-items#uo-getgraphic) · [Deutsch](DE-UO-Topic-items#uo-getgraphic) · [Français](FR-UO-Topic-items#uo-getgraphic) · [Italiano](IT-UO-Topic-items#uo-getgraphic) · [Español](ES-UO-Topic-items#uo-getgraphic) · [繁體中文](ZH-TW-UO-Topic-items#uo-getgraphic) · [日本語](JA-UO-Topic-items#uo-getgraphic) · [한국어](KO-UO-Topic-items#uo-getgraphic)

<a name="uo-getgraphic-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.GetGraphic();
string UO.GetGraphic(object? arg0);
```

項目の graphic または文字の body を読み取り、16 進数のテキストで返します。

<a name="uo-getgraphic-引数"></a>
### 引数

- `id` — 特定のオブジェクトのシリアルまたは解決可能なエイリアス (例: "self"、"backpack"、"lasttarget"、または AddObject によって保存された名前)。グラフィック/type はここには転送されません。引数のない形式では self を使用します。

<a name="uo-getgraphic-戻り値"></a>
### 戻り値

「0x0EED」形式のstring - グラフィカルなtype/body オブジェクト。これは固有の ID/serial ではありません。不明なオブジェクトの場合、ブリッジは「0x0000」という形式の graphic 0 を返します。コマンドは true/false を返しません。

<a name="uo-getgraphic-動作"></a>
### 動作

- このコマンドはクライアントのローカル データを読み取ります。ターゲットは送信されず、サーバー上のオブジェクトも変更されません。
- 数値 0 は有効なデータ値である可能性があります。オブジェクトの存在をプロパティの値だけでなく、Exists(serial) によってチェックします。

<a name="uo-getgraphic-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-getgraphic-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetGraphic();
UO.Print("GetGraphic: " + Convert.ToString(result));
```

<a name="uo-getgraphic-1見つかったアイテムのtypeを確認する---直接スクリプト"></a>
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

<a name="uo-getgraphic-2キャラクターのbodyを読む---スクリプト機能"></a>
#### 2。キャラクターのbodyを読む - スクリプト機能

**引数と実行の流れ：**

- 引数のない形式では self を使用します。
- body はキャラクターの外観のコードであり、serial ではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var body = UO.GetGraphic();
    UO.Print("Body graphic: " + body);
    return null;
}
```

<a name="uo-getgraphic-3読み取り-graphic-を新しい検索---スクリプト-クラスに渡します"></a>
#### 3。読み取り graphic を新しい検索 - スクリプト クラスに渡します

**引数と実行の流れ：**

- lastobject—サンプル; graphic は、FindType が type として受け入れる 16 進文字列です。
- -1 は任意の色を許可し、backpack は検索領域を指定します。 sameType は再び serial です。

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

---

<a name="uo-getlayer"></a>
## UO.GetLayer

[Українська](UO-Topic-items#uo-getlayer) · [Русский](RU-UO-Topic-items#uo-getlayer) · [English](EN-UO-Topic-items#uo-getlayer) · [Deutsch](DE-UO-Topic-items#uo-getlayer) · [Français](FR-UO-Topic-items#uo-getlayer) · [Italiano](IT-UO-Topic-items#uo-getlayer) · [Español](ES-UO-Topic-items#uo-getlayer) · [繁體中文](ZH-TW-UO-Topic-items#uo-getlayer) · [日本語](JA-UO-Topic-items#uo-getlayer) · [한국어](KO-UO-Topic-items#uo-getlayer)

<a name="uo-getlayer-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.GetLayer();
string UO.GetLayer(object? arg0);
```

<a name="uo-getlayer-引数"></a>
### 引数

- `id` — 特定のオブジェクトのシリアルまたは解決可能なエイリアス (例: "self"、"backpack"、"lasttarget"、または AddObject によって保存された名前)。グラフィック/type はここには転送されません。引数のない形式では self を使用します。

<a name="uo-getlayer-戻り値"></a>
### 戻り値

string は、「Rhand」、「Lhand」、「Hat」、「Bpack」、「Mount」などのレイヤーの名前です。レイヤー番号の最初の正規名が返されるため、ヘルメットは「Hat」、Backpack は「Bpack」として出力されます。レイヤー 0、不明なアイテム、または self は「無効」を与えます。未知のゼロ以外の数値は「0xNN」としてフォーマットされます。 serial でも、graphic でも、高さZ でもありません。

<a name="uo-getlayer-動作"></a>
### 動作

- このコマンドはクライアントのローカル データを読み取ります。ターゲットは送信されず、サーバー上のオブジェクトも変更されません。
- 数値 0 は有効なデータ値である可能性があります。オブジェクトの存在をプロパティの値だけでなく、Exists(serial) によってチェックします。

<a name="uo-getlayer-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-getlayer-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetLayer("backpack");
UO.Print("GetLayer: " + Convert.ToString(result));
```

<a name="uo-getlayer-1右手のオブジェクトのレイヤーを決定する---直接スクリプト"></a>
#### 1。右手のオブジェクトのレイヤーを決定する - 直接スクリプト

**引数と実行の流れ：**

- ObjAtLayer("Rhand") は右側の項目を選択します。 0 は空のスロットを意味します。
- GetLayer は、見つかったアイテムの serial を受け取り、文字列「Rhand」を返します。

```csharp
object? item = UO.ObjAtLayer("Rhand");
if (item is string serial)
{
    var layer = UO.GetLayer(serial);
    UO.Print(layer);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlayer-2バックパックレイヤー名の確認---スクリプト関数"></a>
#### 2。バックパックレイヤー名の確認 - スクリプト関数

**引数と実行の流れ：**

- id="backpack" — 現在のキャラクターのバックパックの serial。
- 別名 Backpack ではなく、正規名 Bpack がチェックされます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var layer = UO.GetLayer("backpack");
    if (Truth(layer == "Bpack"))
    {
        UO.Print("Player backpack layer");
    }
    else
    {
        UO.Print("Layer: " + layer);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlayer-3装備の不足に対処する---スクリプト-クラス"></a>
#### 3。装備の不足に対処する - スクリプト クラス

**引数と実行の流れ：**

- lastobject は項目の実際のエイリアスである必要があります。
- 無効とはレイヤー 0 を意味します。これ自体は、アイテムが不足していることを証明するものではありません。バッグの中のアイテムも装備されていません。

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
        var layer = UO.GetLayer("lastobject");
        if (Truth(layer == "Invalid"))
        {
            UO.Print("No equipment layer");
        }
        else
        {
            UO.Print("Equipment layer: " + layer);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getlocked"></a>
## UO.GetLocked

[Українська](UO-Topic-items#uo-getlocked) · [Русский](RU-UO-Topic-items#uo-getlocked) · [English](EN-UO-Topic-items#uo-getlocked) · [Deutsch](DE-UO-Topic-items#uo-getlocked) · [Français](FR-UO-Topic-items#uo-getlocked) · [Italiano](IT-UO-Topic-items#uo-getlocked) · [Español](ES-UO-Topic-items#uo-getlocked) · [繁體中文](ZH-TW-UO-Topic-items#uo-getlocked) · [日本語](JA-UO-Topic-items#uo-getlocked) · [한국어](KO-UO-Topic-items#uo-getlocked)

<a name="uo-getlocked-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetLocked(object? arg0);
```

mobile 麻痺をチェックします。

<a name="uo-getlocked-引数"></a>
### 引数

- `id` — 特定のオブジェクトの必須 serial/ID: int、16 進文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または name AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しいターゲットを開きません。引数は必須です。あなた自身のために、self を渡してください。
- `ObjID` — 特定のオブジェクトの必須 serial/ID: int、16 進文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または name AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しいターゲットを開きません。引数は必須です。あなた自身のために、self を渡してください。
- `MobID` — 特定のオブジェクトの必須 serial/ID: int、16 進文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または name AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しいターゲットを開きません。引数は必須です。あなた自身のために、self を渡してください。

<a name="uo-getlocked-戻り値"></a>
### 戻り値

int 1 - ロードされた mobile には属性 IsParalyzed があります。 int 0 - 属性が欠落しています。オブジェクトは mobile ではないか、不明または削除されています。 「ロック」という名前にもかかわらず、これはチェストのロックでも、アイテムが固定されているわけでも、動けない理由でもありません。同じフラグは Paralyzed と読み取られます。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="uo-getlocked-動作"></a>
### 動作

- ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。
- 結果は読書の瞬間を指します。 UO.Wait またはその他のアクションの後、オブジェクトとそのフラグが変更される場合があります。
- 「ロック」という名前にもかかわらず、これはチェストのロックでも、アイテムが固定されているわけでも、動けない理由でもありません。同じフラグは「Paralyzed」として読み取られます。

<a name="uo-getlocked-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-getlocked-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetLocked("self");
UO.Print("GetLocked: " + Convert.ToString(result));
```

<a name="uo-getlocked-1自分の状態を確認する---直接スクリプト"></a>
#### 1。自分の状態を確認する - 直接スクリプト

**引数と実行の流れ：**

- self 引数はその文字を明示的に選択します。状態 - 1/0 のみ。
- 「ロック」という名前にもかかわらず、これはチェストのロックでも、アイテムが固定されているわけでも、動けない理由でもありません。同じフラグは「Paralyzed」として読み取られます。

```csharp
var state = UO.GetLocked("self");
var paralyzed = UO.Paralyzed();
UO.Print("GetLocked: " + Convert.ToString(state));
UO.Print("Paralyzed: " + Convert.ToString(paralyzed));
```

<a name="uo-getlocked-2選択されたチェックmobile---スクリプト関数"></a>
#### 2。選択されたチェックmobile - スクリプト関数

**引数と実行の流れ：**

- IsNpc は被写体と未知のオブジェクトを除外します。 target は、変化する lasttarget へのライブ参照ではなく、単一の serial を保存します。
- 結果はフィールド IsParalyzed を参照します。データは、クライアントが適切な状態を受け取った後にのみ更新されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetLocked(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlocked-3一時停止前後の状態の比較---スクリプト-クラス"></a>
#### 3。一時停止前後の状態の比較 - スクリプト クラス

**引数と実行の流れ：**

- UO.Wait(500) — ミリ秒単位で一時停止します。その後、mobile がまだ存在するかどうかが別途確認されます。
- 2 つの画像を比較します。中間の変更は見逃される可能性があり、これはサーバー イベントへの継続的なサブスクリプションではありません。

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.GetLocked(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.GetLocked(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getname"></a>
## UO.GetName

[Українська](UO-Topic-items#uo-getname) · [Русский](RU-UO-Topic-items#uo-getname) · [English](EN-UO-Topic-items#uo-getname) · [Deutsch](DE-UO-Topic-items#uo-getname) · [Français](FR-UO-Topic-items#uo-getname) · [Italiano](IT-UO-Topic-items#uo-getname) · [Español](ES-UO-Topic-items#uo-getname) · [繁體中文](ZH-TW-UO-Topic-items#uo-getname) · [日本語](JA-UO-Topic-items#uo-getname) · [한국어](KO-UO-Topic-items#uo-getname)

<a name="uo-getname-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.GetName();
string UO.GetName(object? arg0);
```

クライアントが知っているアイテムまたはキャラクターの名前を読み取ります。

<a name="uo-getname-引数"></a>
### 引数

- `id` はオブジェクトのシリアル/ID であり、graphic/type ではありません。数値、16 進文字列、標準名 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse または名前 AddObject。エイリアスを設定する必要があります。 Existsで存在を確認します。引数なしで登録されたフォームは self を使用します。
- `ObjID` はオブジェクトのシリアル/ID であり、graphic/type ではありません。数値、16 進文字列、標準名 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse または名前 AddObject。エイリアスを設定する必要があります。 Existsで存在を確認します。引数なしで登録されたフォームは self を使用します。

<a name="uo-getname-戻り値"></a>
### 戻り値

string — オブジェクト名。不明なオブジェクトまたはまだ取得されていない名前の場合は、空の文字列 "" が返されます。これは、serial、type、またはツールチップのプロパティの完全なリストではありません。

<a name="uo-getname-動作"></a>
### 動作

- クライアントがすでに知っている最新のデータが読み取られます。更新リクエストはサーバーに送信されません。
- 不明なオブジェクトおよびまだ取得されていないプロパティは、null/空の値を持つ可能性があります。 Exists と特定のアクションの条件を確認してください。

<a name="uo-getname-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-getname-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetName();
UO.Print("GetName: " + Convert.ToString(result));
```

<a name="uo-getname-1キャラクター名を印刷---直接スクリプト"></a>
#### 1。キャラクター名を印刷 - 直接スクリプト

**引数と実行の流れ：**

- 引数がない場合は、self が使用されます。
- 結果は名前のテキストであり、直接表示できます。

```csharp
var name = UO.GetName();
UO.Print(name);
```

<a name="uo-getname-2不明なターゲット名のプロセス---スクリプト関数"></a>
#### 2。不明なターゲット名のプロセス - スクリプト関数

**引数と実行の流れ：**

- lasttarget — オブジェクトのエイリアス。 GetName は新しいターゲットを開きません。
- 空の名前はオブジェクトが存在しないことを証明するものではありません。名前のない serial に関する情報が最初に来る可能性があります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var name = UO.GetName("lasttarget");
    if (Truth(name == ""))
    {
        UO.Print("Name is not available");
    }
    else
    {
        UO.Print("Target: " + name);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getname-3大文字と小文字を区別しない名前の比較---スクリプト-クラス"></a>
#### 3。大文字と小文字を区別しない名前の比較 - スクリプト クラス

**引数と実行の流れ：**

- ToLowerInvariant は比較のために文字列を小文字に変換します。
- 名前はサーバーによって設定され、ローカライズできます。グラフィック タイプでフィルターするには、FindType/GetGraphic を使用します。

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
        var name = UO.GetName("lastobject");
        if (Truth(Convert.ToString(name) == "gold"))
        {
            UO.Print("Known name matches");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getquantity"></a>
## UO.GetQuantity

[Українська](UO-Topic-items#uo-getquantity) · [Русский](RU-UO-Topic-items#uo-getquantity) · [English](EN-UO-Topic-items#uo-getquantity) · [Deutsch](DE-UO-Topic-items#uo-getquantity) · [Français](FR-UO-Topic-items#uo-getquantity) · [Italiano](IT-UO-Topic-items#uo-getquantity) · [Español](ES-UO-Topic-items#uo-getquantity) · [繁體中文](ZH-TW-UO-Topic-items#uo-getquantity) · [日本語](JA-UO-Topic-items#uo-getquantity) · [한국어](KO-UO-Topic-items#uo-getquantity)

<a name="uo-getquantity-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetQuantity(object? arg0);
```

1 つのアイテムスタック内のユニット数を読み取ります。

<a name="uo-getquantity-引数"></a>
### 引数

- `id` はオブジェクトのシリアル/ID であり、graphic/type ではありません。数値、16 進文字列、標準名 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse または名前 AddObject。エイリアスを設定する必要があります。 Existsで存在を確認します。引数なしで登録されたフォームは self を使用します。このコマンドには ID が必要です。
- `ObjID` はオブジェクトのシリアル/ID であり、graphic/type ではありません。数値、16 進文字列、標準名 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse または名前 AddObject。エイリアスを設定する必要があります。 Existsで存在を確認します。引数なしで登録されたフォームは self を使用します。このコマンドには ID が必要です。

<a name="uo-getquantity-戻り値"></a>
### 戻り値

int — 特定の品目の金額フィールド。 1000 ユニットのスタックは通常、1000 を返します。単品 - 1。不明な serial とキャラクターの場合、0 が返されます。これはチェストの子アイテムの数ではなく、MassMove コマンドのアイテム制限でもありません。

<a name="uo-getquantity-動作"></a>
### 動作

- クライアントがすでに知っている最新のデータが読み取られます。更新リクエストはサーバーに送信されません。
- 不明なオブジェクトおよびまだ取得されていないプロパティは、null/空の値を持つ可能性があります。 Exists と特定のアクションの条件を確認してください。

<a name="uo-getquantity-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-getquantity-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetQuantity("lastobject");
UO.Print("GetQuantity: " + Convert.ToString(result));
```

<a name="uo-getquantity-1見つかったスタックのサイズを表示する---直接スクリプト"></a>
#### 1。見つかったスタックのサイズを表示する - 直接スクリプト

**引数と実行の流れ：**

- FindType は、バックパック内の任意の色の type ゴールドを探しています。
- ゴールドには serial が 1 つ含まれているため、量は見つかった 1 つのスタックにのみ適用されます。

```csharp
var gold = UO.FindType(0x0EED, -1, "backpack");
if (Truth(gold != ""))
{
    var amount = UO.GetQuantity(gold);
    UO.Print("Units in this stack: " + Convert.ToString(amount));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getquantity-2最小数量の確認---スクリプト機能"></a>
#### 2。最小数量の確認 - スクリプト機能

**引数と実行の流れ：**

- id=sample - 最後に使用されたアイテム。
- 50 は、指定されたスタックにあるものを意味します。 50 個々のアイテムはここではカウントされません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sample = UO.GetSerial("lastobject");
    if (Truth(UO.Exists(sample)))
    {
        if (Truth(UO.GetQuantity(sample) >= 50))
        {
            UO.Print("At least 50 units in this item");
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getquantity-3スタックの数と-1-を区別する---シナリオ-クラス"></a>
#### 3。スタックの数と 1 を区別する - シナリオ クラス

**引数と実行の流れ：**

- FindCount は最後の検索の結果を指します。 GetQuantity - 1 つの serial。
- 数値は大きく異なる場合があります。 MassMove の数量は、スタックを含むアイテム全体を制限します。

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        var stacks = UO.FindCount();
        if (Truth(item != ""))
        {
            var units = UO.GetQuantity(item);
            UO.Print("Matching items: " + Convert.ToString(stacks));
            UO.Print("Units in selected item: " + Convert.ToString(units));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getserial"></a>
## UO.GetSerial

[Українська](UO-Topic-items#uo-getserial) · [Русский](RU-UO-Topic-items#uo-getserial) · [English](EN-UO-Topic-items#uo-getserial) · [Deutsch](DE-UO-Topic-items#uo-getserial) · [Français](FR-UO-Topic-items#uo-getserial) · [Italiano](IT-UO-Topic-items#uo-getserial) · [Español](ES-UO-Topic-items#uo-getserial) · [繁體中文](ZH-TW-UO-Topic-items#uo-getserial) · [日本語](JA-UO-Topic-items#uo-getserial) · [한국어](KO-UO-Topic-items#uo-getserial)

<a name="uo-getserial-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.GetSerial();
string UO.GetSerial(object? arg0);
```

オブジェクト名をその serial に解決し、serial を 16 進文字列としてフォーマットします。

<a name="uo-getserial-引数"></a>
### 引数

- `id` - オプションの文字列: 標準エイリアス、名前 AddObject または数値テキスト (10 進数/16 進数)。引数がない場合、現在のキャラクターの serial が使用されます。

<a name="uo-getserial-戻り値"></a>
### 戻り値

"0x40001234" 形式の string は、0x の後に 8 桁の 16 進数が付いた一意の serial/ID オブジェクトです。未解決の名前は「0x00000000」になります。これはtypeではありません。数値テキストは、そのようなオブジェクトがロードされていない場合でも書式設定されます。 GetSerial 自体は Exists をチェックしません。

<a name="uo-getserial-動作"></a>
### 動作

- エイリアス名は、現在のスクリプト/クライアントの状態から読み取られます。保存された文字列 serial は、エイリアスがその後別のオブジェクトを指した場合でも、自動的には変更されません。

<a name="uo-getserial-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-getserial-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetSerial();
UO.Print("GetSerial: " + Convert.ToString(result));
```

<a name="uo-getserial-1あなたのキャラクターのidを取得---直接スクリプト"></a>
#### 1。あなたのキャラクターのIDを取得 - 直接スクリプト

**引数と実行の流れ：**

- パラメータはなく、self が選択されています。
- serial — 16 進文字列。値 0x00000000 は、serial 文字がないことを意味します。

```csharp
var serial = UO.GetSerial();
UO.Print(serial);
```

<a name="uo-getserial-2選択された姓を安全に使用する---スクリプト機能"></a>
#### 2。選択された姓を安全に使用する - スクリプト機能

**引数と実行の流れ：**

- id="lasttarget" は最後のターゲット serial に解決されます。
- Exists はオブジェクトの存在を確認し、GetName はクライアントが知っているその名前を読み取ります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var serial = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(serial)))
    {
        UO.Print(UO.GetName(serial));
    }
    else
    {
        UO.Print("Target is not loaded");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getserial-3数値表現の比較---スクリプト-クラス"></a>
#### 3。数値表現の比較 - スクリプト クラス

**引数と実行の流れ：**

- id は 10 進数の serial 1073746484 の文字列です。
- 結果 0x40001234 はフォーマットを示しています。これは数値の一例であり、オブジェクトを作成するものではなく、その存在を保証するものではありません。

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
        var serial = UO.GetSerial("1073746484");
        UO.Print(serial);
        return null;
    }
}
```

---

<a name="uo-gettooltip"></a>
## UO.GetTooltip

[Українська](UO-Topic-items#uo-gettooltip) · [Русский](RU-UO-Topic-items#uo-gettooltip) · [English](EN-UO-Topic-items#uo-gettooltip) · [Deutsch](DE-UO-Topic-items#uo-gettooltip) · [Français](FR-UO-Topic-items#uo-gettooltip) · [Italiano](IT-UO-Topic-items#uo-gettooltip) · [Español](ES-UO-Topic-items#uo-gettooltip) · [繁體中文](ZH-TW-UO-Topic-items#uo-gettooltip) · [日本語](JA-UO-Topic-items#uo-gettooltip) · [한국어](KO-UO-Topic-items#uo-gettooltip)

<a name="uo-gettooltip-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetTooltip(object? arg0);
```

完成したオブジェクトのプロパティ テキストを OPL から読み取ります。 GetTooltip と GetCliloc は同義語です。

<a name="uo-gettooltip-引数"></a>
### 引数

- `ObjID` — type や cliloc ではなく、serial/ID オブジェクトが必須です。 int、10 進数/16 進数の文字列、self、backpack、lasttarget、finditem、または名前 AddObject を受け入れます。 0 はオブジェクトがないことを意味します。

<a name="uo-gettooltip-戻り値"></a>
### 戻り値

string — 改行で区切られたプロパティの名前とテキスト、または空ではない部分のみ。 ObjID=0 の場合、またはプロパティが受信されない場合は空の文字列。これは既製のテキストです。数値 ID cliloc とパラメータは GetTooltipRec によって返されます。

<a name="uo-gettooltip-動作"></a>
### 動作

- エントリがすでに OPL に存在する場合、そのテキストがすぐに返されます。エントリがない場合は、プロパティ要求が送信され、最大 200 ミリ秒以内に応答が返され、10 ミリ秒ごとにチェックされます。一時停止しても応答は保証されません。
- アクセス可能なオブジェクトと、サーバーによるプロパティのサポートが必要です。空の結果は、オブジェクトが存在しないことを証明するものではありません。Exists を個別に使用してください。
- テキストにはサーバー マークアップが含まれる場合があります。行位置によって数値プロパティを解析しないでください。これには GetTooltipRec を使用します。

<a name="uo-gettooltip-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-gettooltip-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetTooltip("backpack");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gettooltip-1バックパック内のアイテムのプロパティ---直接スクリプト"></a>
#### 1。バックパック内のアイテムのプロパティ - 直接スクリプト

**引数と実行の流れ：**

- FindType: ゴールド 0x0EED、任意の hue=-1、直接コンテンツ backpack。 ObjID=item - serial が見つかりました。
- ゲッターの結果はテキストであり、ゴールドの量ではありません。数量には FindCount(品目) を使用します。

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetTooltip(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettooltip-2応答なしの処理---スクリプト関数"></a>
#### 2。応答なしの処理 - スクリプト関数

**引数と実行の流れ：**

- ObjID=lasttarget は目的のオブジェクトを指している必要があります。
- 空の文字列は個別に処理されます。リクエストを無限ループで自動的に繰り返す必要はありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.GetTooltip("lasttarget");
    if (Truth(text == ""))
    {
        UO.Print("No properties received");
    }
    else
    {
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettooltip-3次のアクションまでテキストを保存---スクリプト-クラス"></a>
#### 3。次のアクションまでテキストを保存 - スクリプト クラス

**引数と実行の流れ：**

- id と Saved は別個の変数です。オブジェクトの一意の ID とそのテキストのスナップショットです。
- 保存された内容は、後でサーバー上のプロパティが変更されても自動的に変更されません。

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
        var id = UO.GetSerial("lasttarget");
        var saved = UO.GetTooltip(id);
        UO.Print("Object: 0x" + Hex(id));
        UO.Print(saved);
        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

---

<a name="uo-gettooltiprec"></a>
## UO.GetTooltipRec

[Українська](UO-Topic-items#uo-gettooltiprec) · [Русский](RU-UO-Topic-items#uo-gettooltiprec) · [English](EN-UO-Topic-items#uo-gettooltiprec) · [Deutsch](DE-UO-Topic-items#uo-gettooltiprec) · [Français](FR-UO-Topic-items#uo-gettooltiprec) · [Italiano](IT-UO-Topic-items#uo-gettooltiprec) · [Español](ES-UO-Topic-items#uo-gettooltiprec) · [繁體中文](ZH-TW-UO-Topic-items#uo-gettooltiprec) · [日本語](JA-UO-Topic-items#uo-gettooltiprec) · [한국어](KO-UO-Topic-items#uo-gettooltiprec)

<a name="uo-gettooltiprec-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetTooltipRec(object? arg0);
```

構造化プロパティ: cliloc ID および各エントリのパラメータ OPL を読み取ります。

<a name="uo-gettooltiprec-引数"></a>
### 引数

- `ObjID` — type や cliloc ではなく、serial/ID オブジェクトが必須です。 int、10 進数/16 進数の文字列、self、backpack、lasttarget、finditem、または名前 AddObject を受け入れます。 0 はオブジェクトがないことを意味します。

<a name="uo-gettooltiprec-戻り値"></a>
### 戻り値

Array<Array> は、プロパティ行の単一のスナップショットです。各行は [clilocID:int,parameters:Array<string>] と等しくなります。 rows[i][0] はローカライズされたメッセージの番号、rows[i][1] はパラメータの配列です。 ArrayLength(行) — プロパティの数。 ArrayLength(パラメータ) — 1 つのプロパティのパラメータの数。 ObjID=0、またはレコードを受信しない場合は空の配列。これは、ID 項目のリストや完成したテキストではありません。

<a name="uo-gettooltiprec-動作"></a>
### 動作

- キャッシュ エントリはすぐに返されます。 OPL が欠落している場合、プロパティは最大 120 ミリ秒待機してクエリされます。手順をキャンセルすると待機が中断されます。既知の空の OPL は期待を引き起こしません。
- 初期サービス タブは、ClilocLoader のようにスキップされます。空の内部パラメータは位置を保存します。 #番号は、後のローカライズのために文字列として保存されます。不明なパラメータは空の配列を生成します。
- 返された配列を変更しても、クライアントのキャッシュは変更されません。テキストには GetTooltip/GetCliloc を使用します。 1 行を翻訳するには - GetClilocByID(clilocID, パラメータ)。

<a name="uo-gettooltiprec-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-gettooltiprec-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetTooltipRec("lasttarget");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gettooltiprec-1すべてのプロパティ番号を表示---直接スクリプト"></a>
#### 1。すべてのプロパティ番号を表示 - 直接スクリプト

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

<a name="uo-gettooltiprec-2各レコードをパラメータとともに翻訳する---スクリプト関数"></a>
#### 2。各レコードをパラメータとともに翻訳する - スクリプト関数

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

<a name="uo-gettooltiprec-3既知のプロパティの数値パラメータを取得する---スクリプト-クラス"></a>
#### 3。既知のプロパティの数値パラメータを取得する - スクリプト クラス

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

---

<a name="uo-gettype"></a>
## UO.GetType

[Українська](UO-Topic-items#uo-gettype) · [Русский](RU-UO-Topic-items#uo-gettype) · [English](EN-UO-Topic-items#uo-gettype) · [Deutsch](DE-UO-Topic-items#uo-gettype) · [Français](FR-UO-Topic-items#uo-gettype) · [Italiano](IT-UO-Topic-items#uo-gettype) · [Español](ES-UO-Topic-items#uo-gettype) · [繁體中文](ZH-TW-UO-Topic-items#uo-gettype) · [日本語](JA-UO-Topic-items#uo-gettype) · [한국어](KO-UO-Topic-items#uo-gettype)

<a name="uo-gettype-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetType(object? arg0);
```

項目の数値 graphic または文字の body を読み取ります。

<a name="uo-gettype-引数"></a>
### 引数

<a name="uo-gettype-戻り値"></a>
### 戻り値

int - アイテムの graphic/type またはキャラクターの body (例: ゴールドの場合は 0x0EED (3821))。オブジェクトが見つからない場合は、値 0 が返されます。 GetType は serial またはテキスト「0x...」を返しません。文字列形式は GetGraphic で与えられます。

<a name="uo-gettype-動作"></a>
### 動作

- このコマンドはクライアントのローカル データを読み取ります。ターゲットは送信されず、サーバー上のオブジェクトも変更されません。
- 数値 0 は有効なデータ値である可能性があります。オブジェクトの存在をプロパティの値だけでなく、Exists(serial) によってチェックします。

<a name="uo-gettype-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-gettype-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetType("lastobject");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gettype-1数値-type-を定数と比較---直接スクリプト"></a>
#### 1。数値 type を定数と比較 - 直接スクリプト

**引数と実行の流れ：**

- ObjID="lastobject" - 特定のオブジェクトのエイリアス。
- 0x0EED は graphic の番号です。比較では、そのような serial を持つオブジェクトは検索されません。

```csharp
var graphic = UO.GetType("lastobject");
if (Truth(graphic == 0x0EED))
{
    UO.Print("Gold graphic");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettype-2-type-自身のバックパックを取得---スクリプト機能"></a>
#### 2。 type 自身のバックパックを取得 - スクリプト機能

**引数と実行の流れ：**

- ObjID="backpack" - 現在のバックパック。
- Convert.ToString は、返された数値を出力用にフォーマットします。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var graphic = UO.GetType("backpack");
    UO.Print("Backpack type: " + Convert.ToString(graphic));
    return null;
}
```

<a name="uo-gettype-3-type---スクリプトクラスを読み取る前にオブジェクトの存在を確認します"></a>
#### 3。 type - スクリプトクラスを読み取る前にオブジェクトの存在を確認します

**引数と実行の流れ：**

- 空の文字列 FindType は、Exists の前にチェックされます。
- Exists はブール値 1/0 を返します。 GetType は数値 graphic を返します。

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            if (Truth(UO.Exists(item)))
            {
                UO.Print("Type: " + Convert.ToString(UO.GetType(item)));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-grab"></a>
## UO.Grab

[Українська](UO-Topic-items#uo-grab) · [Русский](RU-UO-Topic-items#uo-grab) · [English](EN-UO-Topic-items#uo-grab) · [Deutsch](DE-UO-Topic-items#uo-grab) · [Français](FR-UO-Topic-items#uo-grab) · [Italiano](IT-UO-Topic-items#uo-grab) · [Español](ES-UO-Topic-items#uo-grab) · [繁體中文](ZH-TW-UO-Topic-items#uo-grab) · [日本語](JA-UO-Topic-items#uo-grab) · [한국어](KO-UO-Topic-items#uo-grab)

<a name="uo-grab-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Grab();
int UO.Grab(object? arg0);
int UO.Grab(object? arg0, object? arg1);
int UO.Grab(object? arg0, object? arg1, object? arg2);
int UO.Grab(object? arg0, object? arg1, object? arg2, object? arg3);
```

アイテムを指定/受信コンテナに転送するか、アイテム選択を開きます。

<a name="uo-grab-引数"></a>
### 引数

- `id` — アイテムのシリアル/エイリアス。引数がない場合、対話型の選択が始まります。 1 つの引数を使用すると、正確に 1 この項目の単位が取得されます。
- `item` — アイテムのシリアル/エイリアス。引数がない場合、対話型の選択が始まります。 1 つの引数を使用すると、正確に 1 この項目の単位が取得されます。
- `ObjID` — アイテムのシリアル/エイリアス。引数がない場合、対話型の選択が始まります。 1 つの引数を使用すると、正確に 1 この項目の単位が取得されます。
- `amount` - フォーム内 2..4 - 最初の引数として数量、次に品目。 0 は、ルール MoveItem に従ったスタック全体を意味します。 Grab(item) フォームで順序を変更しないでください。
- `Count` - フォーム内 2..4 - 最初の引数として数量、次に品目。 0 は、ルール MoveItem に従ったスタック全体を意味します。 Grab(item) フォームで順序を変更しないでください。
- `container` - フォーム 3/4 のみ: 明示的な割り当て。それがない場合 - 状態。ReceivingContainer、>0、それ以外の場合はbackpack。目的地の行 self/my/backpack はバックパックを意味します。 ground - 地面。
- `timeout` - 4 form only, milliseconds. CompactMoveItem に送信され、確認を待っています。座標 ground は self、コンテナ - 0xFFFF/0xFFFF/0 から取得されます。

<a name="uo-grab-戻り値"></a>
### 戻り値

数値フラグ int: 1 — インタラクティブな選択が受け入れられたか、選択されたフォームに従って転送が受け入れ/確認されました。 0 - 失敗/適切なアイテムがありません。引数のない結果は、項目がすでに転送されたことを意味するものではありません。

<a name="uo-grab-動作"></a>
### 動作

- CompactGrab は、歴史的な形式 Grab(アイテム)=1 ユニットを保持します。タイムアウトのないフォームは、確認待機を強制せずに CompactMoveItem を使用します。タイムアウトのあるフォームでは、UO.Wait=true が指定されます。
- シリアル 0 はすぐに 0 を与えます。未解決/不適切なオブジェクトは、MoveItem によってさらにチェックされます。サーバー ルール、スタック量、および現在のコンテナーが結果に影響します。 3 つまたは 4 つの引数はドロップ座標ではありません。
- amount<=0 はスタック全体を要求します。タイムアウトのあるフォームでは、負の一時停止は 0 になりますが、少なくとも 1 つのローカル チェックが実行されます。チェック UO.Wait(10) の間。部分的な転送は初期数量の減少によって確認され、完全な転送は割り当ておよびground X/Y/Z によって確認されます。これは世界の状況を観察したものであり、ID リクエストからの新しいプロトコル応答ではありません。すでに適切な状態であれば、すぐに 1 を与えることができます。リクエストがすでに送信されている場合でも、タイムアウトにより 0 が返されます。

<a name="uo-grab-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-grab-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Grab();
UO.Print("Grab: " + Convert.ToString(result));
```

<a name="uo-grab-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- アイテムを指定/受信コンテナに転送するか、アイテム選択を開きます。

```csharp
var accepted = UO.Grab();
UO.Print(accepted);
```

<a name="uo-grab-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- CompactGrab は、歴史的な形式 Grab(アイテム)=1 ユニットを保持します。タイムアウトのないフォームは、確認待機を強制せずに CompactMoveItem を使用します。タイムアウトのあるフォームでは、UO.Wait=true が指定されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lastobject")))
    {
        UO.Print(UO.Grab("lastobject"));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-grab-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- シリアル 0 はすぐに 0 を与えます。未解決/不適切なオブジェクトは、MoveItem によってさらにチェックされます。サーバー ルール、スタック量、および現在のコンテナーが結果に影響します。 3 つまたは 4 つの引数はドロップ座標ではありません。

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
        if (Truth(UO.Exists("lastobject")))
        {
            UO.Print(UO.Grab(0, "lastobject", "backpack", 2000));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-ismovable"></a>
## UO.IsMovable

[Українська](UO-Topic-items#uo-ismovable) · [Русский](RU-UO-Topic-items#uo-ismovable) · [English](EN-UO-Topic-items#uo-ismovable) · [Deutsch](DE-UO-Topic-items#uo-ismovable) · [Français](FR-UO-Topic-items#uo-ismovable) · [Italiano](IT-UO-Topic-items#uo-ismovable) · [Español](ES-UO-Topic-items#uo-ismovable) · [繁體中文](ZH-TW-UO-Topic-items#uo-ismovable) · [日本語](JA-UO-Topic-items#uo-ismovable) · [한국어](KO-UO-Topic-items#uo-ismovable)

<a name="uo-ismovable-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.IsMovable(object? arg0);
```

クラシック UO 選択ルールを使用して、既知のアイテムの移植性のローカルな兆候をチェックします。

<a name="uo-ismovable-引数"></a>
### 引数

- `ObjID` — 特定のオブジェクトの必須 serial/ID: int、16 進文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または name AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しいターゲットを開きません。

<a name="uo-ismovable-戻り値"></a>
### 戻り値

int 1 - アイテムは削除されず、マルチでも、地面上のアイテムのローカル重量/移動可能ルールによってブロックされません。 int 0 - mobile、複数の不明/削除されたオブジェクト、または地上にブロックされたオブジェクト。 1 は、Drag/MoveItem の成功を保証しません。範囲、アクセス、カーソル状態、および最終的なサーバーの決定は個別にチェックされます。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="uo-ismovable-動作"></a>
### 動作

- ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。
- 結果は読書の瞬間を指します。 UO.Wait またはその他のアクションの後、オブジェクトとそのフラグが変更される場合があります。
- 地上では、タイルデータ エントリの重みが 90 より大きく、Movable サーバー フラグが欠落している場合、アイテムはロックされているとみなされます。 90 以下の重量にはこのフラグは必要ありません。
- コンテナ内では、地面にあるアイテムをブロックするというルールは適用されません。ここでのタイルデータの重みはサービス属性であり、GetQuantity やキャラクターの現在の重みではありません。
- 他の顧客向けドキュメントには、異なる重量の説明が記載されている場合があります。これは、このクライアントの実際のルール GameActions.PickUp を説明します。

<a name="uo-ismovable-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-ismovable-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.IsMovable(UO.GetSerial("lastobject"));
UO.Print("IsMovable: " + Convert.ToString(result));
```

<a name="uo-ismovable-1移動せずに最後の項目を確認する---直接スクリプト"></a>
#### 1。移動せずに最後の項目を確認する - 直接スクリプト

**引数と実行の流れ：**

- item — 最後に使用したアイテムの serial。可動の数はその量ではない。
- この例では何も取得せず、サーバーに何も送信しません。

```csharp
var item = UO.GetSerial("lastobject");
var movable = UO.IsMovable(item);
UO.Print("Locally movable 1/0: " + Convert.ToString(movable));
```

<a name="uo-ismovable-2符号と距離を個別に推定---スクリプト関数"></a>
#### 2。符号と距離を個別に推定 - スクリプト関数

**引数と実行の流れ：**

- 地上のアイテムの場合、GetDistance はクライアントの既知の範囲を示します。
- 可動=1でもアイテムが遠すぎる可能性があります。肯定的な結果は、サーバーからの転送の許可を示しているわけではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(item)))
    {
        var movable = UO.IsMovable(item);
        var distance = UO.GetDistance(item);
        UO.Print("Movable: " + Convert.ToString(movable));
        UO.Print("Distance: " + Convert.ToString(distance));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ismovable-3見つかったスタック全体を確認する---スクリプト-クラス"></a>
#### 3。見つかったスタック全体を確認する - スクリプト クラス

**引数と実行の流れ：**

- FindType は、バックパック内の任意の色の serial ゴールドを 1 つ選択します。
- IsMovable はアイテム全体をチェックします。 GetQuantity はユニット数を個別に読み取ります。結果 IsMovable はこのカウンターを置き換えません。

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            if (Truth(UO.IsMovable(item)))
            {
                var units = UO.GetQuantity(item);
                UO.Print("Selected stack units: " + Convert.ToString(units));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isobjectexists"></a>
## UO.IsObjectExists

[Українська](UO-Topic-items#uo-isobjectexists) · [Русский](RU-UO-Topic-items#uo-isobjectexists) · [English](EN-UO-Topic-items#uo-isobjectexists) · [Deutsch](DE-UO-Topic-items#uo-isobjectexists) · [Français](FR-UO-Topic-items#uo-isobjectexists) · [Italiano](IT-UO-Topic-items#uo-isobjectexists) · [Español](ES-UO-Topic-items#uo-isobjectexists) · [繁體中文](ZH-TW-UO-Topic-items#uo-isobjectexists) · [日本語](JA-UO-Topic-items#uo-isobjectexists) · [한국어](KO-UO-Topic-items#uo-isobjectexists)

<a name="uo-isobjectexists-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.IsObjectExists(object? arg0);
```

クライアントのローカル環境に削除されていないオブジェクトが存在するかどうかを確認します。

<a name="uo-isobjectexists-引数"></a>
### 引数

- `id` — 特定のオブジェクトの必須 serial/ID: int、16 進文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または name AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しいターゲットを開きません。
- `ObjID` — 特定のオブジェクトの必須 serial/ID: int、16 進文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または name AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しいターゲットを開きません。

<a name="uo-isobjectexists-戻り値"></a>
### 戻り値

int 1 - serial はロードされたアイテムまたは mobile に解決されるようになりました。 int 0 - オブジェクトはクライアントにとって不明であるか、削除されているか、エイリアスが設定されていません。これはオブジェクトの存在に関するサーバー応答ではありません。表示領域外のアイテムがサーバー上に存在する可能性があり、ここで 0 が与えられます。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="uo-isobjectexists-動作"></a>
### 動作

- ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。
- 結果は読書の瞬間を指します。 UO.Wait またはその他のアクションの後、オブジェクトとそのフラグが変更される場合があります。

<a name="uo-isobjectexists-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-isobjectexists-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.IsObjectExists("backpack");
UO.Print("IsObjectExists: " + Convert.ToString(result));
```

<a name="uo-isobjectexists-1バックパックが利用可能かどうかを確認する---直接スクリプト"></a>
#### 1。バックパックが利用可能かどうかを確認する - 直接スクリプト

**引数と実行の流れ：**

- 引数 backpack は、自分のキャラクターのバックパックのエイリアス serial です。
- 1 は、バックパックの中身がすでに完全に受け取られたこと、またはバックパックが開封されたことを意味するものではありません。

```csharp
var present = UO.IsObjectExists("backpack");
if (Truth(present))
{
    UO.Print("Backpack is loaded");
}
else
{
    UO.Print("Backpack is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isobjectexists-2再チェック保存-serial---スクリプト関数"></a>
#### 2。再チェック保存 serial - スクリプト関数

**引数と実行の流れ：**

- target は特定の serial を保存します。新しい値 lasttarget はこれを置き換えません。
- 一時停止 500 ミリ秒後、オブジェクトが見えなくなった可能性があるため、チェックが再度実行されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    await Delay(500);
    if (Truth(UO.IsObjectExists(target)))
    {
        UO.Print(UO.GetName(target));
    }
    else
    {
        UO.Print("Saved target is no longer loaded");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isobjectexists-3-id-フォーマットとオブジェクトの存在を区別する---スクリプト-クラス"></a>
#### 3。 ID フォーマットとオブジェクトの存在を区別する - スクリプト クラス

**引数と実行の流れ：**

- GetSerial は、オブジェクトがない場合でも、数値 1073746484 を 0x40001234 としてフォーマットします。
- 次のチェックのみが、現在のローカル ワールドにおけるこの serial の存在を報告します。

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
        var serial = UO.GetSerial("1073746484");
        UO.Print("Serial: " + serial);
        var present = UO.IsObjectExists(serial);
        UO.Print("Present 1/0: " + Convert.ToString(present));
        return null;
    }
}
```

---

<a name="uo-lastobject"></a>
## UO.LastObject

[Українська](UO-Topic-items#uo-lastobject) · [Русский](RU-UO-Topic-items#uo-lastobject) · [English](EN-UO-Topic-items#uo-lastobject) · [Deutsch](DE-UO-Topic-items#uo-lastobject) · [Français](FR-UO-Topic-items#uo-lastobject) · [Italiano](IT-UO-Topic-items#uo-lastobject) · [Español](ES-UO-Topic-items#uo-lastobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-lastobject) · [日本語](JA-UO-Topic-items#uo-lastobject) · [한국어](KO-UO-Topic-items#uo-lastobject)

<a name="uo-lastobject-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.LastObject();
```

最後に使用されたオブジェクトのserialを読み取ります。

<a name="uo-lastobject-引数"></a>
### 引数

パラメータはありません。

<a name="uo-lastobject-戻り値"></a>
### 戻り値

int — 保存済み serial; 0 は、serial がインストールされていないことを意味します。 bool ではなく、graphic/type でもありません。ゼロ以外の ID はもう世界に存在しない可能性があります。

<a name="uo-lastobject-動作"></a>
### 動作

- フィールドソース: _world.LastObject。このコマンドはオブジェクトを選択、使用、または攻撃しません。
- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

<a name="uo-lastobject-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-lastobject-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.LastObject();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-lastobject-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 最後に使用されたオブジェクトのserialを読み取ります。

```csharp
var id = UO.LastObject();
UO.Print(Hex(id));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-lastobject-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- フィールドソース: _world.LastObject。このコマンドはオブジェクトを選択、使用、または攻撃しません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.LastObject();
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print(UO.GetName(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-lastobject-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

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
        var before = UO.LastObject();
        UO.Wait(500);
        var after = UO.LastObject();
        UO.Print(before = after);
        return null;
    }
}
```

---

<a name="uo-makefakeitem"></a>
## UO.MakeFakeItem

[Українська](UO-Topic-items#uo-makefakeitem) · [Русский](RU-UO-Topic-items#uo-makefakeitem) · [English](EN-UO-Topic-items#uo-makefakeitem) · [Deutsch](DE-UO-Topic-items#uo-makefakeitem) · [Français](FR-UO-Topic-items#uo-makefakeitem) · [Italiano](IT-UO-Topic-items#uo-makefakeitem) · [Español](ES-UO-Topic-items#uo-makefakeitem) · [繁體中文](ZH-TW-UO-Topic-items#uo-makefakeitem) · [日本語](JA-UO-Topic-items#uo-makefakeitem) · [한국어](KO-UO-Topic-items#uo-makefakeitem)

<a name="uo-makefakeitem-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.MakeFakeItem(object? arg0);
void UO.MakeFakeItem(object? arg0, object? arg1);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

ローカル クライアント アイテムのみを作成または変更します。

<a name="uo-makefakeitem-引数"></a>
### 引数

- `type` - 必須 graphic 1..65535; unnamed type から ResolveType: このレガシー ブランチは Arg/int を使用します。
- `serial` - オプションのserial アイテム。 0 (デフォルト) は、0x7FFEFFFF の周りのローカル範囲から空き ID を割り当てます。明示的な項目 serial は、すでにロードされている項目と一致し、そのローカル モデルを変更できます。
- `count` - オプションの数量、デフォルトは 1。非陽性は 1 になります。最大65535。
- `color` - オプションの hue、デフォルトの 0; 0..65535 に限定されます。
- `x` - オプションの世界座標。デフォルトは self です。否定的なものは self を使用し、それから自分自身を 0..65535 に制限します。 Z は常に現在の Player.Z です。
- `y` - オプションの世界座標。デフォルトは self です。否定的なものは self を使用し、それから自分自身を 0..65535 に制限します。 Z は常に現在の Player.Z です。

<a name="uo-makefakeitem-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-makefakeitem-動作"></a>
### 動作

- CreateFakeItem にはプレーヤーと有効な graphic/アイテム serial が必要です。 GetOrCreateItem はローカル モデルを返します。コンテナ内にある場合は、接続を削除します。 ground コンテナ 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false および IsMulti=false。
- Legacy コマンドは、返された serial を破棄します。 0 にエラーメッセージが表示される場合。サーバーはアイテムを作成しません。アクションは実際のアイテム、戦利品、譲渡の権利を提供しません。たとえば、serial=0 のままにします。

<a name="uo-makefakeitem-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-makefakeitem-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.MakeFakeItem");
UO.MakeFakeItem(0x0E21);
```

<a name="uo-makefakeitem-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- ローカル クライアント アイテムのみを作成または変更します。

```csharp
UO.MakeFakeItem(0x0E21);
```

<a name="uo-makefakeitem-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- CreateFakeItem にはプレーヤーと有効な graphic/アイテム serial が必要です。 GetOrCreateItem はローカル モデルを返します。コンテナ内にある場合は、接続を削除します。 ground コンテナ 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false および IsMulti=false。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MakeFakeItem(0x0E21, 0, 5, 0);
    return null;
}
```

<a name="uo-makefakeitem-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- Legacy コマンドは、返された serial を破棄します。 0 にエラーメッセージが表示される場合。サーバーはアイテムを作成しません。アクションは実際のアイテム、戦利品、譲渡の権利を提供しません。たとえば、serial=0 のままにします。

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
        UO.MakeFakeItem(0x0E21, 0, 1, 0, UO.GetX(), UO.GetY());
        return null;
    }
}
```

---

<a name="uo-massmove"></a>
## UO.MassMove

[Українська](UO-Topic-items#uo-massmove) · [Русский](RU-UO-Topic-items#uo-massmove) · [English](EN-UO-Topic-items#uo-massmove) · [Deutsch](DE-UO-Topic-items#uo-massmove) · [Français](FR-UO-Topic-items#uo-massmove) · [Italiano](IT-UO-Topic-items#uo-massmove) · [Español](ES-UO-Topic-items#uo-massmove) · [繁體中文](ZH-TW-UO-Topic-items#uo-massmove) · [日本語](JA-UO-Topic-items#uo-massmove) · [한국어](KO-UO-Topic-items#uo-massmove)

<a name="uo-massmove-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.MassMove();
void UO.MassMove(object? arg0);
void UO.MassMove(object? arg0, object? arg1);
void UO.MassMove(object? arg0, object? arg1, object? arg2);
void UO.MassMove(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.MassMove(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

選択したタイプのアイテムの 1 回限りの一括転送を有効にします。 MassMove をアクティブ化した後、マウスで適切な項目を 1 つドラッグします。そこからソース コンテナが決定されます。同じソースからのこのタイプの他の項目が自動的に続きます。 3 番目のパラメータは、アイテムの ID ではなく、TYPE/Graphic です。すべてのフォームには、最初の手動転送の待機が含まれます。明示的な宛先は、送信先を指定します。

<a name="uo-massmove-引数"></a>
### 引数

- `delay` — 最初のパラメータは、転送リクエスト間の遅延 (ミリ秒単位) で、0 から 2147483647 までの整数です。 350 は 0,35 秒を意味します。 0 では、ゲーム フレームごとに次のキャリーが 1 つだけ送信されます。 GrabDelay には遅延は追加されません。負の値を指定するとモードが無効になり、キューがクリアされます。スイッチをオフにする場合は、明確な UO.MassMove() 表記が推奨されます。
- `quantity` - 2 番目のパラメーターは、最初の手動転送を含む、個々の項目 (アイテム) の合計制限です。中の数量に関係なく、1 スタック/スタックで 1 つのアイテムとみなされます。 50 は、最大 50 スタック全体、または 50 単一アイテムを意味します。スタックはこの制限では分割されません。 0 またはパラメータなし - すべての適切な項目。負の値は許可されません。
- `type` - 3 番目のパラメーターは、アイテム タイプ コード (グラフィック/タイプ)、整数 0..65535、たとえば 0x0EED またはゴールドの場合は文字列 "0x0EED" です。これはserial/ID ではなく、AddObject という名前でもありません。 0の有無は最初の手動転送でタイプを決定します。明示的なタイプの場合、別のタイプをドラッグしてもキューはアクティブになりません。このモードは適切なアイテムを待ち続けます。
- `destination` — 4 番目のパラメーターは目的です。チェストのシリアル (番号/16 進文字列) または保存された名前 AddObject によってコンテナが選択されます。 X/Y はその窓の内側の場所です。 backpack、self、my は、現在のキャラクターのバックパックを選択し、バックパック内の座標も選択します。 ground または 0 は土地を選択します: X/Y/Z - 地図上の絶対位置。3 つのパラメーターすべてが必要です。 lastcontainer — 最後に開いたコンテナ。 lastobject、lasttarget、lastcorpse、finditem、laststatus は、使用可能なコンテナーを指している場合に有効です。 receiving と catchbag は、インストールされている SetCatchBag コンテナを選択し、インストールされていない場合はバックパックを選択します。ここでのself/myはバックパックを意味しますが、GetX(self)はキャラクターの位置を読み取ります。名前は大文字と小文字を区別せずに比較されます。名前が不明であるか、まだ設定されていない場合は、アイテムを地面に落とすのではなく、エラーが発生します。目的地を指定しないと、最初の手動リセットから場所が記憶されます。サンプルをコンテナ内または地面に置くことができます。地球にとっては、最初のリセットの世界X/Y/Zが記憶されます。
- `x` — 5 番目のパラメーター。コンテナの場合は、コンテナ内の座標。 -1 または 65535 は自動配置を意味します。土地の場合は、0 から 65535 までの絶対地図座標。 X/Y/Z のないフォームの場合、明示的なコンテナーで -1 が使用されます。
- `y` — 6 番目のパラメーター。コンテナの場合 - コンテナ内の座標、自動配置の場合は -1/65535。地面の場合 - 絶対マップ座標 0..65535。明示的なコンテナ内に座標のないフォームの場合は、-1 を使用します。
- `z` — 7 番目のパラメータは出力先の高さ、整数 -128..127 です。コンテナには通常、0 が含まれています。地上では実際の高さを示します。短い形式では、高さと X/Y は手動転送から取得されます。

<a name="uo-massmove-戻り値"></a>
### 戻り値

void: 値がありません。 MassMove を有効にすると、手動転送待機が有効になります。合計行には、最初のものも含め、リクエストが送信された個々のアイテムの数が報告されます。スタックは 1 つのアイテムとみなされます。結果は、サーバーによる各リクエストの受け入れを確認するものではありません。

<a name="uo-massmove-動作"></a>
### 動作

- 0、1、2、3、4、7 引数を持つフォームが登録されます。 X/Y/Zは同時に指定する必要があります。 5、6、または 8 引数を含むフォームはサポートされていません。順序: 遅延、数量、type、目的地、x、y、z。
- BEFORE マウス キャプチャ モードをアクティブにします。最初の手動転送は 1 つのアイテムとみなされます。1000 からのスタックは完全に転送され、制限 50 から 1 つのスペースのみを消費します。有効なモードでは、分割ダイアログなしでフルスタックが使用されます。スタックの一部が取り込まれる前に取得された場合、転送は拒否されます。その部分を元に戻して、再度開始します。
- 1 回のアクティベーションは 1 回の手動転送を指します。サンプルを選択すると、選択モードがオフになります。残りのキューは自動的に処理されます。別のスクリプトからの MoveItem への通常の呼び出しは、手動サンプル選択としてカウントされません。
- グラフィックタイプを比較します。このコマンドでは色はフィルタリングされません。ソースコンテナの直接の内容のみが処理されます。同封されている袋は開きません。キューの作成後に表示される新しい項目はキューに追加されません。サンプルが地面に置かれている場合、キャプチャ半径内の同じタイプのロードされたオブジェクトが考慮されます。
- 数量はリクエストの上限です。このコマンドは、サーバーによって拒否された転送を自動的に再試行しません。サーバーに障害が発生した場合、目的地が利用できない場合、キャラクターが死亡した場合、または次のアイテムを取得できない場合、操作は終了します。カーソルがビジー状態の場合、キューは空になるまで最大 5 秒待機します。
- UO.MassMove() はモードをオフにし、残りのキューをキャンセルします。 UO.TerminateAll()とキャラクターから離れるとキャンセルされます。すでに送信されたリクエストは、キャンセルによってロールバックされません。キューは、コマンドが返された後にクライアントによって実行されます。スクリプトの次の行は、サーバーがすでに転送を完了していることを意味するものではありません。
- さまざまな種類のコンテンツを完全に移行するには、EmptyContainer を使用します。特定のアイテムを 1 つ運ぶ - MoveItem。 8 つの引数ソース、type、カラー、デスティネーション、x、y、z、遅延は、MassMove ではなく、MoveItems を参照します。
- モードがまだ最初のマウスドラッグを待機している間に、同じコマンドを繰り返し正しく呼び出すと、待機がオフになります: Deactivate MassMove/MassPriceMove がゲームウィンドウに直接表示されます。次の呼び出しでは、モードが再びオンになります。最初の転送後、引数なしの形式を使用して残りのキューを停止します。すでに送信されたリクエストはロールバックされません。

<a name="uo-massmove-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-massmove-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.MassMove");
UO.MassMove(350, 0);
```

<a name="uo-massmove-1数を制限せずにマウス転送を有効にする---直接スクリプト"></a>
#### 1。数を制限せずにマウス転送を有効にする - 直接スクリプト

**引数と実行の流れ：**

- 遅延=350: 次のリクエストは少なくとも 350 ミリ秒間隔で行われます。数量=0: ユーザーの上限はありません。
- type、宛先、X/Y/Zは送信されません。 MassMove をアクティブ化した後、サンプルをバッグからチェストにドラッグします。タイプとソースはそこから取得され、宛先はドロップ場所から取得されます。
- サンプルが金の場合、同じ元のコンテナにロードされた金スタックが移動されます。他の種類のアイテムは残ります。 Print では、後続の手動アクションのみを説明します。

```csharp
UO.MassMove(350, 0);
UO.Print("Drag one sample item to the destination container");
```

<a name="uo-massmove-2-50-スタック全体を-100-から転送---スクリプト関数"></a>
#### 2。 50 スタック全体を 100 から転送 - スクリプト関数

**引数と実行の流れ：**

- 遅延は 350 ミリ秒を設定します。合計は 2 番目の数量パラメーターに渡され、操作全体 50 を個々の項目に制限します。
- ソースに同じタイプの 100 スタックが含まれている場合、50 スタック全体 (最初の手動スタックともう 1 つ 49) が転送されます。各スタックには異なる量が含まれる場合があります。カウンターには影響しません。単品の場合は50単品が転送されます。
- 他のオプションはありません。最初のキャプチャと割り当ては、呼び出し後にマウスで選択されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var delay = 350;
    var total = 50;
    UO.MassMove(delay, total);
    return null;
}
```

<a name="uo-massmove-3ゴールドの種類を選択しチェストを事前に設定する--シナリオクラス"></a>
#### 3。ゴールドの種類を選択し、チェストを事前に設定する – シナリオクラス

**引数と実行の流れ：**

- goldType - TYPE ゴールド、ID は別個のスタックです。 AddObjectはチェストのserialをチェストに保存します。 0x40005678 を ID に置き換えてください。
- 遅延=350ミリ秒、数量=50個別アイテム、type=0x0EED、目的地=チェスト。制限には最初の山が含まれ、49 までです。全部。
- x=-1 および y=-1 は胸部への自動配置を設定します (z=0)。これらはすべて 7 つのパラメータです。
- ゴールドを手動でドラッグするとキューが開始されます。彼のオリジナルバッグがソースとなります。マウスのリセット位置が明示的なチェストに置き換えられます。別のタイプの項目はキューを開始しません。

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
        var goldType = "0x0EED";
        UO.AddObject("chest", "0x40005678");
        UO.MassMove(350, 50, goldType, "chest", -1, -1, 0);
        UO.Print("Now drag one gold stack from the source bag");
        return null;
    }
}
```

<a name="uo-massmove-4マウスでサンプルを選択しますが事前に地面を設定します---直接スクリプト"></a>
#### 4。マウスでサンプルを選択しますが、事前に地面を設定します - 直接スクリプト

**引数と実行の流れ：**

- 遅延=350 ミリ秒、数量=0 — すべての適切なアイテム。 type=0 は、将来の手動転送からタイプを取得します。
- destination=0 は土地を意味するため、完全なトリプル x、y、z が与えられます。ここでの GetX/GetY/GetZ は、キャラクターの現在位置を返します。
- 呼び出し後、マウスでサンプルを拾い上げてドロップします。このコマンドは、マウスがコンテナー上にあった場合でも、コンテナーとその他の一致するアイテムを指定された座標に送信します。サーバーは土地の空き状況を確認します。

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
UO.MassMove(350, 0, 0, 0, x, y, z);
```

<a name="uo-massmove-5既知のタイプの最大-10-個のアイテムをバックパックに移動---スクリプト機能"></a>
#### 5。既知のタイプの最大 10 個のアイテムをバックパックに移動 - スクリプト機能

**引数と実行の流れ：**

- 遅延=500 — 0.5秒;数量=10 - 操作全体で 10 個の個別アイテム/スタック。
- type=0x0F7A — アイテムのグラフィックタイプ。あなたのタイプを教えてください。ここでは、0x40001234 形式のシリアル番号は使用できません。
- destination=backpack — キャラクターのバックパック。座標は送信されないので、内部ではx=-1、y=-1、z=0が使用されます。
- ソースは、最初に適切なアイテムを手動で転送することによって選択されます。ソースがすでにバックパックである場合は、持ち運びに便利な別のソース バッグを選択してください。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MassMove(500, 10, "0x0F7A", "backpack");
    UO.Print("Drag one matching item from the source chest");
    return null;
}
```

<a name="uo-massmove-6すでに横になっているアイテムに基づいてチェスト内の場所を選択する---シナリオ-クラス"></a>
#### 6。すでに横になっているアイテムに基づいてチェスト内の場所を選択する - シナリオ クラス

**引数と実行の流れ：**

- まず、アイテムをチェスト内の目的の場所に手動で配置します。最初の AddObject はチェスト自体を選択し、それをチェスト ID に保存します。 2 つ目は、その中の項目を選択し、ID をposition_sample に保存します。
- コンテナ内のアイテムの GetX/GetY は、そのコンテナ内のアイテムの座標を返します。これらは、胸部ウィンドウが画面上のどこに配置されているかには依存しません。
- 遅延=350ミリ秒、数量=50整数アイテム、type=0はソースからの将来の手動転送によって決定され、宛先=チェスト。
- x と y は胸部内の選択された位置、最後の z=0 を定義します。 Position_sample オブジェクトは座標を読み取るためにのみ機能します。移行されるソースとタイプは、その後の手動移行によって決定されます。
- バックパックの場合は、チェストをbackpackまたはselfに交換してください。土地の場合は、ground を使用し、キャラクターの現在位置の引数なしで、UO.GetX()、UO.GetY()、UO.GetZ() などのマップ座標を使用します。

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
        UO.Print("Select the destination chest");
        UO.AddObject("chest");
        UO.Print("Select an item already at the desired position inside that chest");
        UO.AddObject("position_sample");
        var x = UO.GetX("position_sample");
        var y = UO.GetY("position_sample");
        UO.MassMove(350, 50, 0, "chest", x, y, 0);
        UO.Print("Drag one source item to start the transfer");
        return null;
    }
}
```

<a name="uo-massmove-7胸から地面までマウスで場所を選択---ダイレクトスクリプト"></a>
#### 7。胸から地面まで：マウスで場所を選択 - ダイレクトスクリプト

**引数と実行の流れ：**

- 遅延=350 — 後続のリクエスト間の間隔は少なくとも 350 ミリ秒です。数量=50 - 最大 50 の個々のアイテム/スタック全体 (サンプルを含む)。これらは同じスタックの 50 ユニットではありません。
- MassMoveをアクティブ化した後、開いたチェストからアイテムを拾い、マウスで地面に置きます。そのタイプと元のチェストはパターンによって決まります。ワールド X/Y/Z の目的地は、このリセットの場所に記憶されます。
- このチェストからロードされた同じ種類の残りのアイテムは、地上の同じポイントに送られます。ネストバッグやその他のタイプの内容には影響しません。一致するすべての項目について、50 を 0 に置き換えます。
- MassMove には戻り値がありません。モードが有効になった後、手順は終了し、キューはクライアントで動作し続けます。最後のメッセージでは、サーバーの確認ではなく、送信されたリクエストがカウントされます。残りのキューをキャンセルするには、UO.MassMove() に電話してください。

```csharp
UO.MassMove(350, 50);
UO.Print("Drag one item from the chest onto the ground");
```

---

<a name="uo-moveitem"></a>
## UO.MoveItem

[Українська](UO-Topic-items#uo-moveitem) · [Русский](RU-UO-Topic-items#uo-moveitem) · [English](EN-UO-Topic-items#uo-moveitem) · [Deutsch](DE-UO-Topic-items#uo-moveitem) · [Français](FR-UO-Topic-items#uo-moveitem) · [Italiano](IT-UO-Topic-items#uo-moveitem) · [Español](ES-UO-Topic-items#uo-moveitem) · [繁體中文](ZH-TW-UO-Topic-items#uo-moveitem) · [日本語](JA-UO-Topic-items#uo-moveitem) · [한국어](KO-UO-Topic-items#uo-moveitem)

<a name="uo-moveitem-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.MoveItem(object? arg0);
int UO.MoveItem(object? arg0, object? arg1);
int UO.MoveItem(object? arg0, object? arg1, object? arg2);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
```

serial によって特定のアイテム/スタックを 1 つ輸送します。捕獲してコンテナまたは地面に落とします。

<a name="uo-moveitem-引数"></a>
### 引数

- `id` — 特定のアイテム/文字のシリアル: 数値、16 進数/10 進数の文字列、self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus または保存された名前 AddObject。これはtypeではありません。オブジェクトはロードされている必要があります。行動の前にExistsを確認してください。
- `item` — 特定のアイテム/文字のシリアル: 数値、16 進数/10 進数の文字列、self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus または保存された名前 AddObject。これはtypeではありません。オブジェクトはロードされている必要があります。行動の前にExistsを確認してください。
- `amount` — 1 つのスタック内のユニットの数。 0 または負の値はスタック全体を意味します。ポジティブは利用可能な数量によって制限されます。 MassMove を制限するのはスタックの数ではありません。デフォルトは0です。
- `targetContainer` — コンテナまたはセット名のシリアル番号 AddObject; backpack/self/myはバックパック、receiving/catchbag - SetCatchBag、それなしの場合はバックパックを選択します。 lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus は、正しいコンテナーに解決された場合に有効です。 ground または 0 は土地を明示的に選択します。 -1—同じバックパックセレクター。不明な名前または指定されていない名前を指定すると、アイテムがキャプチャされる前にエラーが発生します。宛先引数を指定しないと、バックパックが使用されます。
- `container` — コンテナまたはセット名のシリアル番号 AddObject; backpack/self/myはバックパック、receiving/catchbag - SetCatchBag、それなしの場合はバックパックを選択します。 lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus は、正しいコンテナーに解決された場合に有効です。 ground または 0 は土地を明示的に選択します。 -1—同じバックパックセレクター。不明な名前または指定されていない名前を指定すると、アイテムがキャプチャされる前にエラーが発生します。宛先引数を指定しないと、バックパックが使用されます。
- `x` — コンテナあり — ガンプの X、デフォルト 65535 (自動)。地上にいるとき - ワールド X、デフォルトのキャラクター X。
- `y` — ガンプまたはワールド Y の Y。デフォルトはコンテナの場合は 65535、土地の場合は Y 文字です。
- `z` — コンテナ内の高さ、デフォルトでは 0、または地面上のキャラクターの Z。
- `timeout` — 7 番目の引数: 最大待機時間 (ミリ秒)、デフォルトは 1000;負の値は 0 と同等です。 8 番目の waitConfirmation=true でのみ使用されます。
- `waitConfirmation` — 8 番目の引数: true/1 には、世界の観察された変化の期待が含まれます。 false/0 (デフォルト) は、リクエストの送信結果を返します。

<a name="uo-moveitem-戻り値"></a>
### 戻り値

int 1 - クライアントはキャプチャおよびリセット要求を受け入れました。 0—リクエストを完了できませんでした。 waitConfirmation=true の場合、コンテナ/座標の観察可能な変化、または元のスタックの減少がさらに必要になります。これは新しいスタックの serial ではなく、転送されたアイテムの数でもありません。サーバーが動作を拒否する場合があります。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="uo-moveitem-動作"></a>
### 動作

- 1 から 8 までのすべての引数の長さがサポートされます。 x を指定すると、y/z を省略できます。説明されているデフォルト値がそれらに使用されます。
- 既知の宛先名はキャプチャ前に解決されます。グラウンドの場合は、明示的に ground/0 を使用します。名前のタイプミスによってアイテムが床に投げ込まれてはいけません。
- アイテムはチェスト、バッグ、またはバックパックに入れることができます。 ground は、元のコンテナに関係なく、目的地を地上に設定します。最初の引数は、チェストやtypeではなく、アイテム自体のserialを指定します。チーム自体がタックルを実行します。最初にマウスで項目を掴む必要はありません。
- DropCheckCoord がオンになると、2 セルを超えて地面へのダンプが拒否されます。サーバーはさらに、空きスペースをチェックします。 X/Y はマップ セルであり、ガンプ ピクセルではありません。 Z - 選択したサーフェスの高さ (負の値を含む)。コンテナの場合、X/Y は依然としてガンプ内の位置を意味します。
- 確認の待機では、クライアントの世界の状態が使用されます。部分的なスタックの場合は量の減少、全体の場合はコンテナ、地面の場合は別の X/Y/Z です。コンテナ内でのガンプの正確な位置は、この予想では確認できません。スタックの消失/マージにより検証が複雑になる可能性があります。
- これは別のトランザクション ID の確認ではありません。アイテムがすでに同じコンテナ内にあった場合、コンテナを一致させても、ガンプ内での新しい移動は証明されません。

<a name="uo-moveitem-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-moveitem-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.MoveItem("lasttarget");
UO.Print("MoveItem: " + Convert.ToString(result));
```

<a name="uo-moveitem-1バックパック内のアイテム全体が直接スクリプトです"></a>
#### 1。バックパック内のアイテム全体が直接スクリプトです

**引数と実行の流れ：**

- 戦利品 - 名前 AddObject;金額が不足しており、0 に等しく、宛先はバックパックです。
- 特定のタイプのすべてのアイテムではなく、1 つのアイテム/スタックが転送されます。

```csharp
var ok = UO.MoveItem("loot");
UO.Print("Move request: " + Convert.ToString(ok));
```

<a name="uo-moveitem-2スタックの一部を特定のチェストの位置に移動---スクリプト関数"></a>
#### 2。スタックの一部を特定のチェストの位置に移動 - スクリプト関数

**引数と実行の流れ：**

- amount=10 1スタックの単位、チェストはコンテナの名前、x/y=60/70、ガンプ内、z=0。
- この数量には、MassMove で採用されている「10 スタック」の値がありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.MoveItem("loot", 10, "chest", 60, 70, 0);
    return null;
}
```

<a name="uo-moveitem-3キャラクターの下の土地はシナリオクラスです"></a>
#### 3。キャラクターの下の土地はシナリオクラスです

**引数と実行の流れ：**

- ground は明示的にグラウンドを選択します。欠落している X/Y/Z はキャラクターから取得されます。
- 別の点については、範囲と DropCheckCoord を考慮して、その世界座標を渡します。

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
        var ok = UO.MoveItem("loot", 0, "ground");
        return null;
    }
}
```

<a name="uo-moveitem-4胸からキャラクターの隣の地面まで---直接スクリプト"></a>
#### 4。胸からキャラクターの隣の地面まで - 直接スクリプト

**引数と実行の流れ：**

- ground_item - 選択したアイテムのserialが開いたチェストに保存されます。元のチェストは別のパラメータとして渡されません。 amount=0 はスタック全体を取得します。たとえば、10 はこのスタックの最大 10 ユニットを使用します。
- ground は明示的にグラウンドを選択します。 x/y - 文字から X 内の 1 セル目のセルの絶対座標。 z はキャラクターから取得され、隣接するサーフェスが同じ高さにある場合に適しています。階段、テーブル、またはその他の床で、目的のサーフェスの実際の Z を設定します。
- send=1 は、クライアントによるリクエストの送信を意味します。 8 番目のパラメータを指定しないと、サーバーの確認は期待されません。値 0 は、リクエストが失敗したことを意味します。これは数値フラグ int 1/0: 送信済み != 0 または送信済み == 0 をチェックします。 bool との比較は無効です。
- 足元で直接リセットするには、UO.MoveItem('ground_item', 0, 'ground') で十分です。3 つの座標はすべてキャラクターから取得されます。チェスト内に配置するには、ground の代わりに、serial/チェストの名前とガンプの座標を指定します。

```csharp
UO.AddObject("ground_item");
var x = UO.GetX() + 1;
var y = UO.GetY();
var z = UO.GetZ();
var sent = UO.MoveItem("ground_item", 0, "ground", x, y, z);
if (Truth(sent == 1))
{
    UO.Print("Ground move request sent");
}
else
{
    UO.Print("Ground move request was not sent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-moveitem-5監視可能な確認のリクエスト---スクリプト関数"></a>
#### 5。監視可能な確認のリクエスト - スクリプト関数

**引数と実行の流れ：**

- waitConfirmation=true であるため、timeout=1500 ms が使用されます。 x/y=-1 — 自動配置。
- 0 は、すでに送信されたリクエストのタイムアウトを示す場合があります。やみくもに転送を繰り返さないでください。まずは商品の現状をご確認ください。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.MoveItem("loot", 0, "backpack", -1, -1, 0, 1500, true);
    if (Truth(ok == 0))
    {
        UO.Print("Move was rejected or not confirmed");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

---

<a name="uo-moveitems"></a>
## UO.MoveItems

[Українська](UO-Topic-items#uo-moveitems) · [Русский](RU-UO-Topic-items#uo-moveitems) · [English](EN-UO-Topic-items#uo-moveitems) · [Deutsch](DE-UO-Topic-items#uo-moveitems) · [Français](FR-UO-Topic-items#uo-moveitems) · [Italiano](IT-UO-Topic-items#uo-moveitems) · [Español](ES-UO-Topic-items#uo-moveitems) · [繁體中文](ZH-TW-UO-Topic-items#uo-moveitems) · [日本語](JA-UO-Topic-items#uo-moveitems) · [한국어](KO-UO-Topic-items#uo-moveitems)

<a name="uo-moveitems-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.MoveItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
```

すべての適切なアイテムをあるコンテナから別のコンテナまたは地面に直接移します。アイテムはgraphicとhueによって選択されます。各スタックは完全に転送されます。これは物を運ぶことであり、キャラクターの歩行や MassMove のインタラクティブな起動ではありません。

<a name="uo-moveitems-引数"></a>
### 引数

- `Container` — ソースコンテナのシリアル (backpack、「backpack」、名前 AddObject、または 16 進数のID)。コンテンツはすでにダウンロードされている必要があります。 0 は有効な情報源ではありません。 ground はキャラクターの周囲のものを選択しません。バックパックの場合は、self ではなく、backpack を使用してください。
- `ItemsType` - グラフィックアイテム、例: 0x0EED - ゴールド。 ID のものでも、mobile 体でもない。負の数または 0xFFFF - すべてのタイプ。配列/型マスクは受け入れられません。
- `ItemsColor` — 色合いに関すること。 -1 (または他の負の数) および 0xFFFF - 任意。 0 - hue 0 のみ。 serial ではないし、悪名もありません。
- `MoveIntoID` — 宛先コンテナーまたはオブジェクトのエイリアスのシリアル。バックパック用 - backpack。土地の場合 - 番号 0 (また ground/"ground"/UO.Ground())。送信元と宛先は異なっていなければなりません。 -1 は、このコマンドの backpack の短縮形ではありません。バックパックを自動的に交換するのではなく、Self - serial mobile に変更します。
- `X` — ゼロ以外のコンテナの場合、ガンプ内の位置。 -1、-1 は配置をサーバーに任せます。地上 - 世界座標 0..65535 では、両方とも必須であり、負ではありません。ゲーム世界の画面ピクセルでも、ルートの終点でもありません。
- `Y` — ゼロ以外のコンテナの場合、ガンプ内の位置。 -1、-1 は配置をサーバーに任せます。地上 - 世界座標 0..65535 では、両方とも必須であり、負ではありません。ゲーム世界の画面ピクセルでも、ルートの終点でもありません。
- `Z` — 地面に配置したときのワールドの高さ。サイトの実際の高度を使用します (プロトコル範囲 -128..127)。コンテナの例では、0 と指定します。これは機器レイヤのインデックスではありません。
- `DelayMS` — 受け付けられたリクエスト間の遅延 (ミリ秒単位)。実際には、max(GrabDelay, max(0, DelayMS));最後の転送が送信された後も待機が発生します。 350 は 350 項目を意味するものではなく、350 ミリ秒以内の確認を保証するものでもありません。

<a name="uo-moveitems-戻り値"></a>
### 戻り値

登録object?実際には、少なくとも 1 つの転送リクエストが受け入れられた場合は int 1/true を返し、そうでない場合は 0/false を返します。これはアイテムの数ではなく、すべての一致が引き継がれることを保証するものでもありません。サーバーが応答したら、内容を確認します。緊急キャンセルの場合は手続きが中止されるため、false を返却する必要はありません。

<a name="uo-moveitems-動作"></a>
### 動作

- 8 つの引数はすべて必須です。元のコンテナの直接の子のリストが一度作成されます。再帰的な走査はありません。バッグがリストに追加されると、開梱されるのではなく、その内容とともに 1 つのアイテムとして移動されます。
- 各一致の現在のスタック全体を取得します。アイテムまたはユニットの数の制限は、このコマンドでは設定されません。このようなシナリオについては、[UO.MassMove](JA-UO-Topic-items#uo-massmove) を参照してください。このサンプルの追加フィルターとして Ignore は使用されません。
- 各アクションの前に、アイテムがまだ元のコンテナ内にあるかどうかが再チェックされます。コンテナ自体/子孫内でコンテナをネストすることが禁止されており、アイテムが利用できない場合はスキップされる可能性があります。キューはトランザクションではありません。すでに送信されたアクションはロールバックされません。
- ソース=0、同一のソース/デスティネーション、または負の X/Y を持つグランドの場合、0 を返し、エラーを報告します。サーバーは解像度、範囲、容量、および最終結果を決定します。物を持ち上げた状態で他の作業を同時に行わないでください。

<a name="uo-moveitems-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-moveitems-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.MoveItems("lasttarget", 0x0EED, -1, "backpack", -1, -1, 0, 350);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveitems-1選択した宝箱からゴールドを集めてバックパックに入れる---直接スクリプト"></a>
#### 1。選択した宝箱からゴールドを集めてバックパックに入れる - 直接スクリプト

**引数と実行の流れ：**

- 0x0EED - type ゴールド; -1 ～ ItemsColor - 任意の hue。 backpack の後の -1、-1 は、地上ではなくガンプ内の自動位置です。 350 ms - GrabDelay を考慮した、必要な最小遅延。まっすぐに積み重ねられた金はすべて丸ごと取り出されます。

```csharp
var source = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(source == 0) || Truth(source == UO.Backpack()) || !(Truth(UO.Exists(source))))
{
    return null;
}
var sent = UO.MoveItems(source, 0x0EED, -1, "backpack", -1, -1, 0, 350);
if (Truth(Truth(sent) == false))
{
    UO.Print("No gold transfer request was accepted");
}

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-moveitems-2胸ガンプの指定された位置に包帯を置きます---スクリプト関数"></a>
#### 2。胸ガンプの指定された位置に包帯を置きます - スクリプト関数

**引数と実行の流れ：**

- 0x0E21 - 人体ではなく包帯です。 backpack が送信元、宛先はチェストの serial です。すべての試合は 1 点 30,40 に向けられます。サーバーはスタックをマージしたり、位置を調整したりできます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var destination = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(destination == 0) || Truth(destination == UO.Backpack()) || !(Truth(UO.Exists(destination))))
    {
        return null;
    }

    var sent = UO.MoveItems("backpack", 0x0E21, -1, destination, 30, 40, 0, 350);
    if (Truth(sent != 0))
    {
        UO.Print("Transfer requested; verify the destination contents");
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

<a name="uo-moveitems-3選択したtypeのすべてのストレートスタックを地面に並べて配置します---シナリオクラス"></a>
#### 3。選択したtypeのすべてのストレートスタックを地面に並べて配置します - シナリオクラス

**引数と実行の流れ：**

- itemType は数量ではなくタイプを指定します。そのストレートスタックはすべてバックパックに入れて持ち運ばれます。 X+1/Y/Z は、同じ高さにある隣接点の例です。斜面/壁の場合は、正しい座標を選択します。ワールドモードでは0の割り当てが必要です。 true は、解放されたバックパックではなく、受け入れられたリクエストのみを示します。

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
        if (!(Truth(DropTypeBesideMe(0x0EED))))
        {
            UO.Print("No ground drop request was accepted");
        }

        return null;
    }

    dynamic DropTypeBesideMe(dynamic itemType)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        var x = UO.GetX() + 1;
        var y = UO.GetY();
        var z = UO.GetZ();
        return UO.MoveItems("backpack", itemType, -1, 0, x, y, z, 350);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-name"></a>
## UO.Name

[Українська](UO-Topic-items#uo-name) · [Русский](RU-UO-Topic-items#uo-name) · [English](EN-UO-Topic-items#uo-name) · [Deutsch](DE-UO-Topic-items#uo-name) · [Français](FR-UO-Topic-items#uo-name) · [Italiano](IT-UO-Topic-items#uo-name) · [Español](ES-UO-Topic-items#uo-name) · [繁體中文](ZH-TW-UO-Topic-items#uo-name) · [日本語](JA-UO-Topic-items#uo-name) · [한국어](KO-UO-Topic-items#uo-name)

<a name="uo-name-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.Name();
```

キャラクターの名前を読み上げます。

<a name="uo-name-引数"></a>
### 引数

パラメータはありません。

<a name="uo-name-戻り値"></a>
### 戻り値

string はクライアントに知られている名前です。空の文字列は、空/不明な値、またはオブジェクトがないことを意味します。これは、serial またはプロファイル パスではありません。ゲーム名/タイトルは言語 IDE によって翻訳されません。

<a name="uo-name-動作"></a>
### 動作

- 受信済みのローカルデータを読み込みます。このリクエストはステータスをオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。
- これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

<a name="uo-name-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-name-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Name();
UO.Print("Name: " + Convert.ToString(result));
```

<a name="uo-name-1ログイン後にテキストを表示---直接スクリプト"></a>
#### 1。ログイン後にテキストを表示 - 直接スクリプト

**引数と実行の流れ：**

- パラメータはありません。self が読み取られます。
- 空の文字列は明示的に処理されます。これは「0」というテキストではありません。

```csharp
var text = UO.Name();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-name-2ログメッセージにテキストを追加---スクリプト関数"></a>
#### 2。ログメッセージにテキストを追加 - スクリプト関数

**引数と実行の流れ：**

- 文字が読み取られ、値が行として保存されます。
- + 演算子は文字列を結合します。この結果には Convert.ToString は必要ありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.Name();
    UO.Print("Player имя: " + text);
    return null;
}
```

<a name="uo-name-3-2-つのスナップショットを比較する---シナリオ-クラス"></a>
#### 3。 2 つのスナップショットを比較する - シナリオ クラス

**引数と実行の流れ：**

- どちらの呼び出しも self を参照します。 UO.Wait は一時停止1000 ミリ秒を設定します。
- その違いは、データの更新や世界からの離脱を意味する可能性があります。この例では、名前やタイトルは変更されません。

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
        var previous = UO.Name();
        await Delay(1000);
        var current = UO.Name();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-picking"></a>
## UO.Picking

[Українська](UO-Topic-items#uo-picking) · [Русский](RU-UO-Topic-items#uo-picking) · [English](EN-UO-Topic-items#uo-picking) · [Deutsch](DE-UO-Topic-items#uo-picking) · [Français](FR-UO-Topic-items#uo-picking) · [Italiano](IT-UO-Topic-items#uo-picking) · [Español](ES-UO-Topic-items#uo-picking) · [繁體中文](ZH-TW-UO-Topic-items#uo-picking) · [日本語](JA-UO-Topic-items#uo-picking) · [한국어](KO-UO-Topic-items#uo-picking)

<a name="uo-picking-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Picking();
```

クライアントのカーソルが選択されたアイテムによって占められているかどうかを確認します。

<a name="uo-picking-引数"></a>
### 引数

パラメータはありません。

<a name="uo-picking-戻り値"></a>
### 戻り値

int 1 - ItemHold.有効なセット; 0 - インストールされていません。これはクライアントの状態であり、ID やサーバーの配信確認ではありません。マウスまたは他のスクリプトによって選択されたオブジェクトが考慮されます。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="uo-picking-動作"></a>
### 動作

- 読み取りではオブジェクトを拾ったり落としたりしません。
- 自分の転送については、Drag/DragItem; の結果も確認してください。他の誰かのビジーカーソルは、目的のアイテムが正常に取得されたことを意味するものではありません。

<a name="uo-picking-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-picking-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Picking();
UO.Print("Picking: " + Convert.ToString(result));
```

<a name="uo-picking-1ステータスの表示---直接スクリプト"></a>
#### 1。ステータスの表示 - 直接スクリプト

**引数と実行の流れ：**

- 議論はありません。
- 1または0が表示されます。

```csharp
UO.Print(Convert.ToString(UO.Picking()));
```

<a name="uo-picking-2握る前に使用中の手を確認---スクリプト機能"></a>
#### 2。握る前に使用中の手を確認 - スクリプト機能

**引数と実行の流れ：**

- 1 つの引数 Drag はスタック全体とタイムアウト = 0 を意味します。
- Picking はクライアントの共有カーソルをチェックします。 2 つの独立した移行を同時に実行しないでください。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Picking() == 0))
    {
        if (Truth(UO.Drag("loot")))
        {
            var dropped = UO.DropItem("backpack", -1, -1, 0);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-picking-3制限付きでカーソルが空くまで待機---スクリプト-クラス"></a>
#### 3。制限付きでカーソルが空くまで待機 - スクリプト クラス

**引数と実行の流れ：**

- チェックは、50 ミリ秒の休止を挟みながら、最大 20 回繰り返されます。
- このコマンドはカーソルを解放したり、他の人の移動をキャンセルしたりしません。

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
        var tries = 0;
        while (Truth(UO.Picking()) && Truth(tries < 20))
        {
            await Delay(50);
            tries = tries + 1;
        }

        if (Truth(UO.Picking()))
        {
            UO.Print("Cursor is still occupied");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-receiveobjectname"></a>
## UO.ReceiveObjectName

[Українська](UO-Topic-items#uo-receiveobjectname) · [Русский](RU-UO-Topic-items#uo-receiveobjectname) · [English](EN-UO-Topic-items#uo-receiveobjectname) · [Deutsch](DE-UO-Topic-items#uo-receiveobjectname) · [Français](FR-UO-Topic-items#uo-receiveobjectname) · [Italiano](IT-UO-Topic-items#uo-receiveobjectname) · [Español](ES-UO-Topic-items#uo-receiveobjectname) · [繁體中文](ZH-TW-UO-Topic-items#uo-receiveobjectname) · [日本語](JA-UO-Topic-items#uo-receiveobjectname) · [한국어](KO-UO-Topic-items#uo-receiveobjectname)

<a name="uo-receiveobjectname-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ReceiveObjectName(object? arg0);
void UO.ReceiveObjectName(object? arg0, object? arg1);
```

シングルクリック要求でオブジェクトの名前を要求します。

<a name="uo-receiveobjectname-引数"></a>
### 引数

- `id` — シリアル/ID オブジェクト: int、数値/16 進文字列、または確立されたエイリアス (例: "lasttarget")。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `timeout` — オプションの int、ミリ秒。デフォルトは 0 です。負の値は期待値を追加しません。

<a name="uo-receiveobjectname-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-receiveobjectname-動作"></a>
### 動作

- Bridge.ReceiveObjectName は Click(id) を呼び出し、GetName(id) が空になるまで max(0,timeout) まで待機します。 25 ミリ秒以内に一時停止してください。すでによく知られている名前であれば、待機はすぐに終了します。
- タイムアウトなしでは、Click のみが実行されます。戻り名はありません: GetName を個別に読んでください。待機の終了はタイムアウトを意味する場合があります。

<a name="uo-receiveobjectname-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-receiveobjectname-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ReceiveObjectName");
UO.ReceiveObjectName("lasttarget");
```

<a name="uo-receiveobjectname-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- シングルクリック要求でオブジェクトの名前を要求します。

```csharp
UO.ReceiveObjectName("lasttarget");
```

<a name="uo-receiveobjectname-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Bridge.ReceiveObjectName は Click(id) を呼び出し、GetName(id) が空になるまで max(0,timeout) まで待機します。 25 ミリ秒以内に一時停止してください。すでによく知られている名前であれば、待機はすぐに終了します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.ReceiveObjectName("lasttarget", 1000);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-receiveobjectname-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- タイムアウトなしでは、Click のみが実行されます。戻り名はありません: GetName を個別に読んでください。待機の終了はタイムアウトを意味する場合があります。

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ReceiveObjectName(id, 1000);
            UO.Print(UO.GetName(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-ticksuse"></a>
## UO.TicksUse

[Українська](UO-Topic-items#uo-ticksuse) · [Русский](RU-UO-Topic-items#uo-ticksuse) · [English](EN-UO-Topic-items#uo-ticksuse) · [Deutsch](DE-UO-Topic-items#uo-ticksuse) · [Français](FR-UO-Topic-items#uo-ticksuse) · [Italiano](IT-UO-Topic-items#uo-ticksuse) · [Español](ES-UO-Topic-items#uo-ticksuse) · [繁體中文](ZH-TW-UO-Topic-items#uo-ticksuse) · [日本語](JA-UO-Topic-items#uo-ticksuse) · [한국어](KO-UO-Topic-items#uo-ticksuse)

<a name="uo-ticksuse-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.TicksUse();
```

保存されたマークTicksUseを読み取ります。

<a name="uo-ticksuse-引数"></a>
### 引数

パラメータはありません。

<a name="uo-ticksuse-戻り値"></a>
### 戻り値

int — ランタイムの開始から 10 分の 1 秒で UO.Timer をマークします。 0 - マークがまだ設定されていない、またはイベントが最初の 10 分の 1 秒以内に発生しました。ミリ秒やカレンダー時間ではありません。

<a name="uo-ticksuse-動作"></a>
### 動作

- フィールド ticksUse を返します。 UseObject によって更新されます。すべての手動/サーバーアクティビティを自動的に監視するわけではありません。コマンド自体はマークを変更しません。
- UO.Timer() - マークは年齢を 10 分の 1 秒単位で計算します。異なるランタイム間ではマークは比較されません。

<a name="uo-ticksuse-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-ticksuse-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.TicksUse();
UO.Print("TicksUse: " + Convert.ToString(result));
```

<a name="uo-ticksuse-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 保存されたマークTicksUseを読み取ります。

```csharp
var stamp = UO.TicksUse();
UO.Print(stamp);
```

<a name="uo-ticksuse-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- フィールド ticksUse を返します。 UseObject によって更新されます。すべての手動/サーバーアクティビティを自動的に監視するわけではありません。コマンド自体はマークを変更しません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var stamp = UO.TicksUse();
    var ageTenths = UO.Timer() - stamp;
    UO.Print(ageTenths);
    return null;
}
```

<a name="uo-ticksuse-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- UO.Timer() - マークは年齢を 10 分の 1 秒単位で計算します。異なるランタイム間ではマークは比較されません。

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
        var before = UO.TicksUse();
        UO.Wait(250);
        var after = UO.TicksUse();
        UO.Print(before = after);
        return null;
    }
}
```

---

<a name="uo-updateobject"></a>
## UO.UpdateObject

[Українська](UO-Topic-items#uo-updateobject) · [Русский](RU-UO-Topic-items#uo-updateobject) · [English](EN-UO-Topic-items#uo-updateobject) · [Deutsch](DE-UO-Topic-items#uo-updateobject) · [Français](FR-UO-Topic-items#uo-updateobject) · [Italiano](IT-UO-Topic-items#uo-updateobject) · [Español](ES-UO-Topic-items#uo-updateobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-updateobject) · [日本語](JA-UO-Topic-items#uo-updateobject) · [한국어](KO-UO-Topic-items#uo-updateobject)

<a name="uo-updateobject-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.UpdateObject(object? arg0);
```

すでにロードされているオブジェクトの更新を要求します。

<a name="uo-updateobject-引数"></a>
### 引数

- `id` — シリアル/ID オブジェクト: int、数値/16 進文字列、または確立されたエイリアス (例: "lasttarget")。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `ObjID` — シリアル/ID オブジェクト: int、数値/16 進文字列、または確立されたエイリアス (例: "lasttarget")。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `serialOrName` — シリアル/ID オブジェクト: int、数値/16 進文字列、または確立されたエイリアス (例: "lasttarget")。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。

<a name="uo-updateobject-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-updateobject-動作"></a>
### 動作

- モバイルの場合、アイテム - SingleClick の場合、RequestMobileStatus(..., true) が呼び出されます。 serial が両方のローカル テーブルに存在しない場合、アクションはありません。これは、不明なオブジェクトをダウンロードしたり、更新を確認したりするものではありません。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

<a name="uo-updateobject-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-updateobject-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.UpdateObject");
UO.UpdateObject(UO.GetSerial("lasttarget"));
```

<a name="uo-updateobject-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- すでにロードされているオブジェクトの更新を要求します。

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UpdateObject(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-updateobject-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- モバイルの場合、アイテム - SingleClick の場合、RequestMobileStatus(..., true) が呼び出されます。 serial が両方のローカル テーブルに存在しない場合、アクションはありません。これは、不明なオブジェクトをダウンロードしたり、更新を確認したりするものではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UpdateObject(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-updateobject-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.UpdateObject(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-usefromground"></a>
## UO.UseFromGround

[Українська](UO-Topic-items#uo-usefromground) · [Русский](RU-UO-Topic-items#uo-usefromground) · [English](EN-UO-Topic-items#uo-usefromground) · [Deutsch](DE-UO-Topic-items#uo-usefromground) · [Français](FR-UO-Topic-items#uo-usefromground) · [Italiano](IT-UO-Topic-items#uo-usefromground) · [Español](ES-UO-Topic-items#uo-usefromground) · [繁體中文](ZH-TW-UO-Topic-items#uo-usefromground) · [日本語](JA-UO-Topic-items#uo-usefromground) · [한국어](KO-UO-Topic-items#uo-usefromground)

<a name="uo-usefromground-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.UseFromGround(object? arg0);
int UO.UseFromGround(object? arg0, object? arg1);
```

地上/世界で指定された graphic のオブジェクトを検索し、即座にそのアプリケーションを呼び出します。通常、バックパックを開けるなど、近くにある物体に使用されます。このランタイムの重要な機能: 検索は FindType に基づいており、同じ body で mobile も見つけることができます。これは厳密には項目のみの選択ではありません。明示的な半径と最も近い選択範囲を持つ項目の場合は、UseType(..., ground, ...) を使用します。

<a name="uo-usefromground-引数"></a>
### 引数

- `type` - 必須 graphic。たとえば、0x0E75 はバックパックです。数値または数値の 16 進文字列。負の数/0xFFFF — 任意の graphic。 0x0190 (男性) や 0x0191 (女性) などの身体値は mobile を選択できます。 type アイテムの代わりに使用しないでください。このフォームでは2種類を同時に送信することはできません。
- `color` - オプションの hue、デフォルト - 1 (任意)。負の数/0xFFFF - 任意、0 - hue 0 のみ。他のパラメータはありません。コンテナ、距離、最近接、および maxZ はこのコマンドに追加されません。

<a name="uo-usefromground-戻り値"></a>
### 戻り値

最初に見つかったオブジェクトの int - serial は、UseObject または 0 に渡されます。これはオブジェクトの数ではなく、graphic や true/false ではありません。オブジェクトは見つかったかもしれませんが、サーバーがその使用を許可していない可能性があります。 id != 0 と期待されるゲーム効果を個別に確認してください。

<a name="uo-usefromground-動作"></a>
### 動作

- Ignore を考慮して、現在の FindDistance と FindVertical を使用します。検索コンテナは ground として固定され、ネストされたコンテンツは走査されません。携帯電話にはselfは含まれません。生命、知名度、悪名については別個の制限はありません。
- すべての検索一致で FindItem/FindCount/GetFoundItems を更新しますが、最初の結果のみが適用されます。最も近いものは保証されません。ワールド オブジェクトはモバイルの前にチェックされます。
- バックパック内のアイテムを拾ったり、キャラクターを動かしたり、サーバーの応答やターゲットの終了を待ちません。一致するものがない場合は、メッセージを出力します。アクションを行わずに検索するには、[UO.FindType](JA-UO-Topic-search#uo-findtype) を使用します。

<a name="uo-usefromground-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-usefromground-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.UseFromGround(0x0E75);
UO.Print("UseFromGround: " + Convert.ToString(result));
```

<a name="uo-usefromground-1標準タイプの横たわっているバックパックを開く---直接スクリプト"></a>
#### 1。標準タイプの横たわっているバックパックを開く - 直接スクリプト

**引数と実行の流れ：**

- type のみ。どれかのhue。現在のFindDistance/FindVerticalが使用されます。バッグ - 最初の結果の ID ですが、必ずしも最も近いものではありません。コンテンツはサーバーが許可した場合にのみ開きます。

```csharp
var bag = UO.UseFromGround(0x0E75);
if (Truth(bag != 0))
{
    UO.AddObject("ground_bag", bag);
}
else
{
    UO.Print("No loaded ground backpack matches the search settings");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-usefromground-2希望の色のバックパックを同じ高さの近くに適用---スクリプト機能"></a>
#### 2。希望の色のバックパックを同じ高さの近くに適用 - スクリプト機能

**引数と実行の流れ：**

- 検索は 2 つのセルと同じ Z に限定されます。色0x0044は例として示されています。アイテムのhueと置き換えてください。エラーが発生しても設定は復元されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var oldDistance = UO.FindDistance();
    var oldZ = UO.FindVertical();
    try
    {
        UO.FindDistance(2);
        UO.FindVertical(0);
        var bag = UO.UseFromGround(0x0E75, 0x0044);
        if (Truth(bag != 0))
        {
            UO.AddObject("colored_ground_bag", bag);
        }
    }
    finally
    {
        UO.FindDistance(oldDistance);
        UO.FindVertical(oldZ);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-usefromground-3明示的な検索範囲を使用した完全な機能---スクリプト-クラス"></a>
#### 3。明示的な検索範囲を使用した完全な機能 - スクリプト クラス

**引数と実行の流れ：**

- radius は 3 番目の引数 UseFromGround ではなく FindDistance を指定します。 3000 ms — 開封の確認ではなく、例を表示する時間。ウィンドウタイプ 3 - コンテナ。この検索の結果は Find* に残ります。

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
        var selected = OpenGroundBagWithin(2);
        if (Truth(selected != 0))
        {
            await Delay(3000);
            UO.CloseClientUIWindow(3, selected);
        }

        return null;
    }

    dynamic OpenGroundBagWithin(dynamic radius)
    {
        var previous = UO.FindDistance();
        try
        {
            UO.FindDistance(radius);
            return UO.UseFromGround(0x0E75, -1);
        }
        finally
        {
            UO.FindDistance(previous);
        }
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
