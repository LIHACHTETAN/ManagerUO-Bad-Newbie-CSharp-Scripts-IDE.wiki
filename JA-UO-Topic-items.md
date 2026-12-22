[Українська](UO-Topic-items) · [Русский](RU-UO-Topic-items) · [English](EN-UO-Topic-items) · [Deutsch](DE-UO-Topic-items) · [Français](FR-UO-Topic-items) · [Italiano](IT-UO-Topic-items) · [Español](ES-UO-Topic-items) · [繁體中文](ZH-TW-UO-Topic-items) · [日本語](JA-UO-Topic-items) · [한국어](KO-UO-Topic-items)

# アイテム

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

オブジェクトのプロパティ、使用、譲渡。シリアルは特定のアイテムを選択します。 type/graphic はビューを選択します。スタックユニットの転送と転送されるアイテムの数には異なるパラメータがあります。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| Item Properties | [UO.GetSerial](JA-UO-Topic-items#uo-getserial) · [UO.GetType](JA-UO-Topic-items#uo-gettype) · [UO.GetGraphic](JA-UO-Topic-items#uo-getgraphic) · [UO.GetColor](JA-UO-Topic-items#uo-getcolor) · [UO.GetQuantity](JA-UO-Topic-items#uo-getquantity) · [UO.GetName](JA-UO-Topic-items#uo-getname) · [UO.GetTooltip](JA-UO-Topic-items#uo-gettooltip) · [UO.ContainerOf](JA-UO-Topic-containers#uo-containerof) · [UO.GetParent](JA-UO-Topic-containers#uo-getparent) · [UO.GetLayer](JA-UO-Topic-items#uo-getlayer) · [UO.IsMovable](JA-UO-Topic-items#uo-ismovable) · [UO.GetX](JA-UO-Topic-world-geometry#uo-getx) · [UO.GetY](JA-UO-Topic-world-geometry#uo-gety) · [UO.GetZ](JA-UO-Topic-world-geometry-Part-2#uo-getz) |
|アイテムを探す | [UO.FindType](JA-UO-Topic-search-Part-2#uo-findtype) · [UO.FindTypeEx](JA-UO-Topic-search-Part-2#uo-findtypeex) · [UO.FindTypesArrayEx](JA-UO-Topic-search-Part-2#uo-findtypesarrayex) · [UO.FindItem](JA-UO-Topic-search#uo-finditem) · [UO.FindAnyType](JA-UO-Topic-search#uo-findanytype) · [UO.FindAtCoord](JA-UO-Topic-search#uo-findatcoord) · [UO.FindList](JA-UO-Topic-search#uo-findlist) · [UO.FindDistance](JA-UO-Topic-search#uo-finddistance) · [UO.FindVertical](JA-UO-Topic-search-Part-2#uo-findvertical) |
|アイテムの使用 | [UO.UseObject](JA-UO-Topic-items-Part-2#uo-useobject) · [UO.UseType](JA-UO-Topic-items-Part-2#uo-usetype) ​​· [UO.UseFromGround](JA-UO-Topic-items-Part-2#uo-usefromground) · [UO.UseWorldObject](JA-UO-Topic-items-Part-2#uo-useworldobject) · [UO.UseItemOnMobile](JA-UO-Topic-items-Part-2#uo-useitemonmobile) |
| Moving アイテム | [UO.Grab](JA-UO-Topic-items#uo-grab) · [UO.Drag](JA-UO-Topic-items#uo-drag) · [UO.Drop](JA-UO-Topic-items#uo-drop) · [UO.MoveItem](JA-UO-Topic-items-Part-2#uo-moveitem) · [UO.MoveItems](JA-UO-Topic-items-Part-2#uo-moveitems) · [UO.MassMove](JA-UO-Topic-items#uo-massmove) · [UO.EmptyContainer](JA-UO-Topic-items#uo-emptycontainer) |
| Ground アイテム | [UO.GetWorldItems](JA-UO-Topic-search-Part-2#uo-getworlditems) · [UO.FindType](JA-UO-Topic-search-Part-2#uo-findtype) ​​· [UO.CountGround](JA-UO-Topic-search#uo-countground) · [UO.MoveItem](JA-UO-Topic-items-Part-2#uo-moveitem) |
|コンテナアイテム | [UO.GetContent](JA-UO-Topic-containers#uo-getcontent) · [UO.FindTypeEx](JA-UO-Topic-search-Part-2#uo-findtypeex) ​​· [UO.OpenContainer](JA-UO-Topic-containers#uo-opencontainer) |
|偽/クライアントアイテム | [UO.MakeFakeItem](JA-UO-Topic-items#uo-makefakeitem) · [UO.DeleteObject](JA-UO-Topic-items#uo-deleteobject) ​​|
| Dye | [UO.Dye](JA-UO-Topic-items#uo-dye) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### アイテムのプロパティ

[UO.Exists](JA-UO-Topic-items#uo-exists) · [UO.IsObjectExists](JA-UO-Topic-items#uo-isobjectexists) · [UO.GetSerial](JA-UO-Topic-items#uo-getserial) · [UO.GetType](JA-UO-Topic-items#uo-gettype) · [UO.GetGraphic](JA-UO-Topic-items#uo-getgraphic) · [UO.GetColor](JA-UO-Topic-items#uo-getcolor) · [UO.GetQuantity](JA-UO-Topic-items#uo-getquantity) · [UO.Name](JA-UO-Topic-items-Part-2#uo-name) · [UO.GetName](JA-UO-Topic-items#uo-getname) · [UO.GetAltName](JA-UO-Topic-items#uo-getaltname) · [UO.GetTooltip](JA-UO-Topic-items#uo-gettooltip) · [UO.GetTooltipRec](JA-UO-Topic-items#uo-gettooltiprec) · [UO.GetLayer](JA-UO-Topic-items#uo-getlayer) · [UO.GetLocked](JA-UO-Topic-items#uo-getlocked) · [UO.IsMovable](JA-UO-Topic-items#uo-ismovable) · [UO.GetFlags](JA-UO-Topic-items#uo-getflags) · [UO.ReceiveObjectName](JA-UO-Topic-items-Part-2#uo-receiveobjectname) · [UO.UpdateObject](JA-UO-Topic-items-Part-2#uo-updateobject)

### アイテムの使用

[UO.UseObject](JA-UO-Topic-items-Part-2#uo-useobject) · [UO.UseType](JA-UO-Topic-items-Part-2#uo-usetype) · [UO.UseFromGround](JA-UO-Topic-items-Part-2#uo-usefromground) · [UO.UseWorldObject](JA-UO-Topic-items-Part-2#uo-useworldobject) · [UO.UseItemOnMobile](JA-UO-Topic-items-Part-2#uo-useitemonmobile) · [UO.ClickOnObject](JA-UO-Topic-items#uo-clickonobject) · [UO.TicksUse](JA-UO-Topic-items-Part-2#uo-ticksuse)

### Moving アイテム

[UO.Grab](JA-UO-Topic-items#uo-grab) · [UO.Drag](JA-UO-Topic-items#uo-drag) · [UO.DragItem](JA-UO-Topic-items#uo-dragitem) · [UO.Drop](JA-UO-Topic-items#uo-drop) · [UO.DropHere](JA-UO-Topic-items#uo-drophere) · [UO.DropItem](JA-UO-Topic-items#uo-dropitem) · [UO.MoveItem](JA-UO-Topic-items-Part-2#uo-moveitem) · [UO.MoveItems](JA-UO-Topic-items-Part-2#uo-moveitems) · [UO.MassMove](JA-UO-Topic-items#uo-massmove) · [UO.EmptyContainer](JA-UO-Topic-items#uo-emptycontainer) · [UO.DropDelay](JA-UO-Topic-items#uo-dropdelay) · [UO.DropCheckCoord](JA-UO-Topic-items#uo-dropcheckcoord) · [UO.Picking](JA-UO-Topic-items-Part-2#uo-picking)

### 偽/クライアントアイテム

[UO.MakeFakeItem](JA-UO-Topic-items#uo-makefakeitem) · [UO.DeleteObject](JA-UO-Topic-items#uo-deleteobject)

### Dye

[UO.Dye](JA-UO-Topic-items#uo-dye)

### 保存されたオブジェクト

[UO.AddObject](JA-UO-Topic-items#uo-addobject) · [UO.AddType](JA-UO-Topic-items#uo-addtype) · [UO.EasyObject](JA-UO-Topic-items#uo-easyobject) · [UO.UserObject](JA-UO-Topic-items-Part-2#uo-userobject) · [UO.LastObject](JA-UO-Topic-items#uo-lastobject) · [UO.Forget](JA-UO-Topic-items#uo-forget)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.MoveItem

[パラメータ、結果、およびすべてのシナリオ](JA-UO-Topic-items-Part-2#uo-moveitem)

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
void UO.AddObject(object? name);
void UO.AddObject(object? name, object? objectRawId);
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
return  RunScenario();
 object? RunScenario()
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
        var selectedSerial = "0x40012345";
        UO.AddObject("supplyBox", selectedSerial);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-addobject-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-addobject-uoaddobjectname--uoaddobjectstring"></a>
#### `UO.AddObject(name)` — `UO.AddObject(String)`

**引数:** `name` (String)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.AddObject`](JA-Runtime-Helpers-8#helper-812cbe9bfc200785).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"What is {name}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddObject`](JA-Runtime-Helpers-B#helper-bae4387b6e5cc548): `bridge.AddObject(name)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void AddObject(string name)

        {

            SystemMessage($"What is {name}");

            bridge.AddObject(name);

        }
```

<a name="uo-addobject-uoaddobjectname-objectrawid--uoaddobjectanyany"></a>
#### `UO.AddObject(name, objectRawId)` — `UO.AddObject(Any,Any)`

**引数:** `name` (Any), `objectRawId` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.AddObject`](JA-Runtime-Helpers-C#helper-c27bb2a862356f8d).
- [`InjectionScript.Runtime.InjectionApiUO.ObjectChecked`](JA-Runtime-Helpers-E#helper-e3fd377b33eb7902): `ObjectChecked(objectRawId, id => AddObject((string)name, id))`.
- [`InjectionScript.Runtime.InjectionApiUO.AddObject`](JA-Runtime-Helpers-9#helper-9d48ce1df5038f82): `AddObject((string)name, id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void AddObject(InjectionValue name, InjectionValue objectRawId) 

            => ObjectChecked(objectRawId, id => AddObject((string)name, id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-addtype"></a>
## UO.AddType

[Українська](UO-Topic-items#uo-addtype) · [Русский](RU-UO-Topic-items#uo-addtype) · [English](EN-UO-Topic-items#uo-addtype) · [Deutsch](DE-UO-Topic-items#uo-addtype) · [Français](FR-UO-Topic-items#uo-addtype) · [Italiano](IT-UO-Topic-items#uo-addtype) · [Español](ES-UO-Topic-items#uo-addtype) · [繁體中文](ZH-TW-UO-Topic-items#uo-addtype) · [日本語](JA-UO-Topic-items#uo-addtype) · [한국어](KO-UO-Topic-items#uo-addtype)

<a name="uo-addtype-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.AddType(object? name);
void UO.AddType(object? name, object? @type);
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
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-addtype-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-addtype-uoaddtypename--uoaddtypeany"></a>
#### `UO.AddType(name)` — `UO.AddType(Any)`

**引数:** `name` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-8#helper-8cca1ac7e21731cf).
- [`InjectionScript.Runtime.InjectionApiUO.AddType`](JA-Runtime-Helpers-F#helper-f2ebe165524baff7): `AddType(arguments)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "addtype":

                    AddType(arguments);

                    break;
```

<a name="uo-addtype-uoaddtypename-type--uoaddtypeanyany"></a>
#### `UO.AddType(name, type)` — `UO.AddType(Any,Any)`

**引数:** `name` (Any), `type` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-8#helper-8cca1ac7e21731cf).
- [`InjectionScript.Runtime.InjectionApiUO.AddType`](JA-Runtime-Helpers-F#helper-f2ebe165524baff7): `AddType(arguments)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "addtype":

                    AddType(arguments);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clickonobject"></a>
## UO.ClickOnObject

[Українська](UO-Topic-items#uo-clickonobject) · [Русский](RU-UO-Topic-items#uo-clickonobject) · [English](EN-UO-Topic-items#uo-clickonobject) · [Deutsch](DE-UO-Topic-items#uo-clickonobject) · [Français](FR-UO-Topic-items#uo-clickonobject) · [Italiano](IT-UO-Topic-items#uo-clickonobject) · [Español](ES-UO-Topic-items#uo-clickonobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-clickonobject) · [日本語](JA-UO-Topic-items#uo-clickonobject) · [한국어](KO-UO-Topic-items#uo-clickonobject)

<a name="uo-clickonobject-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ClickOnObject(object? objID);
```

GameActions.SingleClick 経由でオブジェクトのシングルクリックを送信します。

<a name="uo-clickonobject-引数"></a>
### 引数

- `objID` — オブジェクトのシリアル番号、または self/backpack/lasttarget/saved オブジェクトのサポートされている名前。数値文字列と 0x 文字列は実行時に解決されます。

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
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clickonobject-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-clickonobject-uoclickonobjectobjid--uoclickonobjectany"></a>
#### `UO.ClickOnObject(objID)` — `UO.ClickOnObject(Any)`

**引数:** `objID` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-E#helper-e06e1aab57c89ed6).
- [`InjectionScript.Runtime.InjectionApiUO.Click`](JA-Runtime-Helpers-C#helper-c3c0e744ec0ddecc): `Click(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clickonobject": Click(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-deleteobject"></a>
## UO.DeleteObject

[Українська](UO-Topic-items#uo-deleteobject) · [Русский](RU-UO-Topic-items#uo-deleteobject) · [English](EN-UO-Topic-items#uo-deleteobject) · [Deutsch](DE-UO-Topic-items#uo-deleteobject) · [Français](FR-UO-Topic-items#uo-deleteobject) · [Italiano](IT-UO-Topic-items#uo-deleteobject) · [Español](ES-UO-Topic-items#uo-deleteobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-deleteobject) · [日本語](JA-UO-Topic-items#uo-deleteobject) · [한국어](KO-UO-Topic-items#uo-deleteobject)

<a name="uo-deleteobject-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.DeleteObject(object? name);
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
return  RunScenario();
 object? RunScenario()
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
        var name = "temporary";
        UO.AddObject(name, UO.Self());
        UO.DeleteObject(name);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-deleteobject-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-deleteobject-uodeleteobjectname--uodeleteobjectstring"></a>
#### `UO.DeleteObject(name)` — `UO.DeleteObject(String)`

**引数:** `name` (String)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.DeleteObject`](JA-Runtime-Helpers-6#helper-685209be526cb232).
- [`InjectionScript.Runtime.State.RuntimeDictionary.TryGet`](JA-Runtime-Helpers-1#helper-13a639ed21dbbdd3): `objects.TryGet(name, out int value)`.
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](JA-Runtime-Helpers-C#helper-c398e54996674988): `objects.Remove(name)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"Object {name} has been deleted")`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void DeleteObject(string name)

        {

            if (objects.TryGet(name, out int value))

            {

                objects.Remove(name);

                SystemMessage($"Object {name} has been deleted");

            }

            else

                SystemMessage($"Object {name} not found");

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-drag"></a>
## UO.Drag

[Українська](UO-Topic-items#uo-drag) · [Русский](RU-UO-Topic-items#uo-drag) · [English](EN-UO-Topic-items#uo-drag) · [Deutsch](DE-UO-Topic-items#uo-drag) · [Français](FR-UO-Topic-items#uo-drag) · [Italiano](IT-UO-Topic-items#uo-drag) · [Español](ES-UO-Topic-items#uo-drag) · [繁體中文](ZH-TW-UO-Topic-items#uo-drag) · [日本語](JA-UO-Topic-items#uo-drag) · [한국어](KO-UO-Topic-items#uo-drag)

<a name="uo-drag-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Drag(object? id);
int UO.Drag(object? id, object? amount);
int UO.Drag(object? id, object? amount, object? timeout);
void UO.Drag(object? fromX, object? fromY, object? toX, object? toY);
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
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-drag-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-drag-uodragid--uodragany"></a>
#### `UO.Drag(id)` — `UO.Drag(Any)`

**引数:** `id` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](JA-Runtime-Helpers-0#helper-0022a330bcac4c5c).
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](JA-Runtime-Helpers-F#helper-f319dd5066d7e4f9): `Drag(id, InjectionValue.Zero, InjectionValue.Zero)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id) => Drag(id, InjectionValue.Zero, InjectionValue.Zero);
```

<a name="uo-drag-uodragid-amount--uodraganyany"></a>
#### `UO.Drag(id, amount)` — `UO.Drag(Any,Any)`

**引数:** `id` (Any), `amount` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](JA-Runtime-Helpers-5#helper-550a8aec63d29d04).
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](JA-Runtime-Helpers-F#helper-f319dd5066d7e4f9): `Drag(id, amount, InjectionValue.Zero)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id, InjectionValue amount) => Drag(id, amount, InjectionValue.Zero);
```

<a name="uo-drag-uodragid-amount-timeout--uodraganyanyany"></a>
#### `UO.Drag(id, amount, timeout)` — `UO.Drag(Any,Any,Any)`

**引数:** `id` (Any), `amount` (Any), `timeout` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](JA-Runtime-Helpers-F#helper-f319dd5066d7e4f9).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(amount)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DragItem`](JA-Runtime-Helpers-A#helper-a70cca2f6104a730): `bridge.DragItem(serial, requestedAmount)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Picking`](JA-Runtime-Helpers-A#helper-a3ba5525b22895dd): `bridge.Picking()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](JA-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(10)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"UO.Drag: item pickup was not observable within {timeoutMs} ms.")`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id, InjectionValue amount, InjectionValue timeout)

        {

            int serial = GetObject(id);

            if (serial == 0)

                return 0;

            int requestedAmount = NumberConversions.ToInt(amount);

            int timeoutMs = Math.Max(0, NumberConversions.ToInt(timeout));

            int result = bridge.DragItem(serial, requestedAmount);

            if (result == 0 || timeoutMs <= 0)

                return result;



            DateTime deadline = DateTime.UtcNow.AddMilliseconds(timeoutMs);

            do

            {

                if (bridge.Picking() != 0)

                    return 1;

                if (DateTime.UtcNow >= deadline)

                    break;

                bridge.Wait(10);

            }

            while (true);



            SystemMessage($"UO.Drag: item pickup was not observable within {timeoutMs} ms.");

            return 0;

        }
```

<a name="uo-drag-uodragfromx-fromy-tox-toy--uodragintegerintegerintegerinteger"></a>
#### `UO.Drag(fromX, fromY, toX, toY)` — `UO.Drag(Integer,Integer,Integer,Integer)`

**引数:** `fromX` (Integer), `fromY` (Integer), `toX` (Integer), `toY` (Integer)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](JA-Runtime-Helpers-1#helper-17fa6cdb215a19e2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Drag`](JA-Runtime-Helpers-A#helper-ae6f7f3f0ae62883): `bridge.Drag(fromX, fromY, toX, toY)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Drag(int fromX, int fromY, int toX, int toY) => bridge.Drag(fromX, fromY, toX, toY);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dragitem"></a>
## UO.DragItem

[Українська](UO-Topic-items#uo-dragitem) · [Русский](RU-UO-Topic-items#uo-dragitem) · [English](EN-UO-Topic-items#uo-dragitem) · [Deutsch](DE-UO-Topic-items#uo-dragitem) · [Français](FR-UO-Topic-items#uo-dragitem) · [Italiano](IT-UO-Topic-items#uo-dragitem) · [Español](ES-UO-Topic-items#uo-dragitem) · [繁體中文](ZH-TW-UO-Topic-items#uo-dragitem) · [日本語](JA-UO-Topic-items#uo-dragitem) · [한국어](KO-UO-Topic-items#uo-dragitem)

<a name="uo-dragitem-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.DragItem(object? objID, object? count);
```

特定のアイテムを選択し、それをこのランタイム DropItem のために記憶します。

<a name="uo-dragitem-引数"></a>
### 引数

- `objID` — 特定のアイテム/文字のシリアル: 数値、16 進数/10 進数の文字列、self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus または保存された名前 AddObject。これはtypeではありません。オブジェクトはロードされている必要があります。行動の前にExistsを確認してください。
- `count` — 1 つのスタック内のユニットの数。 0 または負の値はスタック全体を意味します。ポジティブは利用可能な数量によって制限されます。 MassMove を制限するのはスタックの数ではありません。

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
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-dragitem-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-dragitem-uodragitemobjid-count--uodragitemanyany"></a>
#### `UO.DragItem(objID, count)` — `UO.DragItem(Any,Any)`

**引数:** `objID` (Any), `count` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-3#helper-302da9162eb9d8ad).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DragItem`](JA-Runtime-Helpers-A#helper-a70cca2f6104a730): `bridge.DragItem(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "dragitem": return new InjectionValue(bridge.DragItem(Arg(0), Arg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-drop"></a>
## UO.Drop

[Українська](UO-Topic-items#uo-drop) · [Русский](RU-UO-Topic-items#uo-drop) · [English](EN-UO-Topic-items#uo-drop) · [Deutsch](DE-UO-Topic-items#uo-drop) · [Français](FR-UO-Topic-items#uo-drop) · [Italiano](IT-UO-Topic-items#uo-drop) · [Español](ES-UO-Topic-items#uo-drop) · [繁體中文](ZH-TW-UO-Topic-items#uo-drop) · [日本語](JA-UO-Topic-items#uo-drop) · [한국어](KO-UO-Topic-items#uo-drop)

<a name="uo-drop-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Drop(object? @object);
int UO.Drop(object? @object, object? count);
int UO.Drop(object? @object, object? count, object? destination);
dynamic UO.Drop(object? objID, object? count, object? x, object? y, object? z);
```

指定されたアイテムの完全な転送を実行します。デフォルトでは、キャラクターの下の地面に転送されます。

<a name="uo-drop-引数"></a>
### 引数

- `object` — 特定のアイテム/文字のシリアル: 数値、16 進数/10 進数の文字列、self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus または保存された名前 AddObject。これはtypeではありません。オブジェクトはロードされている必要があります。行動の前にExistsを確認してください。
- `objID` — 特定のアイテム/文字のシリアル: 数値、16 進数/10 進数の文字列、self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus または保存された名前 AddObject。これはtypeではありません。オブジェクトはロードされている必要があります。行動の前にExistsを確認してください。
- `count` — 1 つのスタック内のユニットの数。 0 または負の値はスタック全体を意味します。ポジティブは利用可能な数量によって制限されます。 MassMove を制限するのはスタックの数ではありません。カウントのない短い形式では、0 となります。
- `destination` - 3 つの引数を持つ形式のみ: コンテナのシリアル番号またはセット名 AddObject; backpack/self/myはバックパック、receiving/catchbag - SetCatchBag、それなしの場合はバックパックを選択します。 lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus は、正しいコンテナーに解決された場合に有効です。 ground または 0 は土地を明示的に選択します。 -1—同じバックパックセレクター。不明な名前または指定されていない名前を指定すると、アイテムがキャプチャされる前にエラーが発生します。宛先引数を指定しないと、バックパックが使用されます。
- `x` - 5 引数形式のみ: 地球上の世界 X の目的地。
- `y` — 5 引数形式のワールド Y。
- `z` — 5 引数形式のワールド高さ。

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
return  RunScenario();
 object? RunScenario()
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
        var ok = UO.Drop(0x40001234, 0, 1445, 1690, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-drop-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-drop-uodropobject--uodropany"></a>
#### `UO.Drop(object)` — `UO.Drop(Any)`

**引数:** `object` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-A#helper-a6261e0cd4f823c2).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](JA-Runtime-Helpers-8#helper-8a3ec2864d6ecb61): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground"))`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "drop":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));

                    return InjectionValue.False;
```

<a name="uo-drop-uodropobject-count--uodropanyany"></a>
#### `UO.Drop(object, count)` — `UO.Drop(Any,Any)`

**引数:** `object` (Any), `count` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-A#helper-a6261e0cd4f823c2).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](JA-Runtime-Helpers-8#helper-8a3ec2864d6ecb61): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground"))`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "drop":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));

                    return InjectionValue.False;
```

<a name="uo-drop-uodropobject-count-destination--uodropanyanyany"></a>
#### `UO.Drop(object, count, destination)` — `UO.Drop(Any,Any,Any)`

**引数:** `object` (Any), `count` (Any), `destination` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-A#helper-a6261e0cd4f823c2).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](JA-Runtime-Helpers-8#helper-8a3ec2864d6ecb61): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground"))`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "drop":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));

                    return InjectionValue.False;
```

<a name="uo-drop-uodropobjid-count-x-y-z--uodropanyanyanyanyany"></a>
#### `UO.Drop(objID, count, x, y, z)` — `UO.Drop(Any,Any,Any,Any,Any)`

**引数:** `objID` (Any), `count` (Any), `x` (Any), `y` (Any), `z` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-A#helper-ab2cb9723154b58e).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItemChecked`](JA-Runtime-Helpers-6#helper-657b552e86f9f9cf): `MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "drop": return new InjectionValue(MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4)) ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dropcheckcoord"></a>
## UO.DropCheckCoord

[Українська](UO-Topic-items#uo-dropcheckcoord) · [Русский](RU-UO-Topic-items#uo-dropcheckcoord) · [English](EN-UO-Topic-items#uo-dropcheckcoord) · [Deutsch](DE-UO-Topic-items#uo-dropcheckcoord) · [Français](FR-UO-Topic-items#uo-dropcheckcoord) · [Italiano](IT-UO-Topic-items#uo-dropcheckcoord) · [Español](ES-UO-Topic-items#uo-dropcheckcoord) · [繁體中文](ZH-TW-UO-Topic-items#uo-dropcheckcoord) · [日本語](JA-UO-Topic-items#uo-dropcheckcoord) · [한국어](KO-UO-Topic-items#uo-dropcheckcoord)

<a name="uo-dropcheckcoord-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.DropCheckCoord();
dynamic UO.DropCheckCoord(object? value);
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
return  RunScenario();
 object? RunScenario()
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
        var old = UO.DropCheckCoord();
        var temporary = UO.DropCheckCoord(0);
        var restored = UO.DropCheckCoord(old);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-dropcheckcoord-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-dropcheckcoord-uodropcheckcoord--uodropcheckcoord"></a>
#### `UO.DropCheckCoord()` — `UO.DropCheckCoord()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-9#helper-960c8b7162dd468f).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "dropcheckcoord":

                    if (arguments.Length > 0) state.DropCheckCoord = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.DropCheckCoord);
```

<a name="uo-dropcheckcoord-uodropcheckcoordvalue--uodropcheckcoordany"></a>
#### `UO.DropCheckCoord(value)` — `UO.DropCheckCoord(Any)`

**引数:** `value` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-9#helper-960c8b7162dd468f).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "dropcheckcoord":

                    if (arguments.Length > 0) state.DropCheckCoord = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.DropCheckCoord);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dropdelay"></a>
## UO.DropDelay

[Українська](UO-Topic-items#uo-dropdelay) · [Русский](RU-UO-Topic-items#uo-dropdelay) · [English](EN-UO-Topic-items#uo-dropdelay) · [Deutsch](DE-UO-Topic-items#uo-dropdelay) · [Français](FR-UO-Topic-items#uo-dropdelay) · [Italiano](IT-UO-Topic-items#uo-dropdelay) · [Español](ES-UO-Topic-items#uo-dropdelay) · [繁體中文](ZH-TW-UO-Topic-items#uo-dropdelay) · [日本語](JA-UO-Topic-items#uo-dropdelay) · [한국어](KO-UO-Topic-items#uo-dropdelay)

<a name="uo-dropdelay-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.DropDelay();
dynamic UO.DropDelay(object? value);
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
return  RunScenario();
 object? RunScenario()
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
        var previous = UO.DropDelay();
        UO.DropDelay(0);
        UO.Print(Convert.ToString(UO.DropDelay()));
        UO.DropDelay(previous);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-dropdelay-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-dropdelay-uodropdelay--uodropdelay"></a>
#### `UO.DropDelay()` — `UO.DropDelay()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-D#helper-df1c1690ada1d527).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetDropDelay`](JA-Runtime-Helpers-A#helper-accff4580fc00941): `bridge.SetDropDelay(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDropDelay`](JA-Runtime-Helpers-6#helper-6cb9ba66923a2017): `bridge.GetDropDelay()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "dropdelay":

                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetDropDelay());
```

<a name="uo-dropdelay-uodropdelayvalue--uodropdelayany"></a>
#### `UO.DropDelay(value)` — `UO.DropDelay(Any)`

**引数:** `value` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-D#helper-df1c1690ada1d527).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetDropDelay`](JA-Runtime-Helpers-A#helper-accff4580fc00941): `bridge.SetDropDelay(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDropDelay`](JA-Runtime-Helpers-6#helper-6cb9ba66923a2017): `bridge.GetDropDelay()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "dropdelay":

                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetDropDelay());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-drophere"></a>
## UO.DropHere

[Українська](UO-Topic-items#uo-drophere) · [Русский](RU-UO-Topic-items#uo-drophere) · [English](EN-UO-Topic-items#uo-drophere) · [Deutsch](DE-UO-Topic-items#uo-drophere) · [Français](FR-UO-Topic-items#uo-drophere) · [Italiano](IT-UO-Topic-items#uo-drophere) · [Español](ES-UO-Topic-items#uo-drophere) · [繁體中文](ZH-TW-UO-Topic-items#uo-drophere) · [日本語](JA-UO-Topic-items#uo-drophere) · [한국어](KO-UO-Topic-items#uo-drophere)

<a name="uo-drophere-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.DropHere(object? @object);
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
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-drophere-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-drophere-uodrophereobject--uodrophereany"></a>
#### `UO.DropHere(object)` — `UO.DropHere(Any)`

**引数:** `object` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-9#helper-9209528cf2afebe5).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](JA-Runtime-Helpers-C#helper-c6ff602978ef5c0f): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ()))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](JA-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](JA-Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](JA-Runtime-Helpers-7#helper-7c2c437d03dd3523): `GetZ()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "drophere":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ())));

                    return InjectionValue.False;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dropitem"></a>
## UO.DropItem

[Українська](UO-Topic-items#uo-dropitem) · [Русский](RU-UO-Topic-items#uo-dropitem) · [English](EN-UO-Topic-items#uo-dropitem) · [Deutsch](DE-UO-Topic-items#uo-dropitem) · [Français](FR-UO-Topic-items#uo-dropitem) · [Italiano](IT-UO-Topic-items#uo-dropitem) · [Español](ES-UO-Topic-items#uo-dropitem) · [繁體中文](ZH-TW-UO-Topic-items#uo-dropitem) · [日本語](JA-UO-Topic-items#uo-dropitem) · [한국어](KO-UO-Topic-items#uo-dropitem)

<a name="uo-dropitem-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.DropItem(object? moveIntoID, object? x, object? y, object? z);
```

同じランタイムで Drag/DragItem によって以前に正常に選択されたアイテムをリセットします。

<a name="uo-dropitem-引数"></a>
### 引数

- `moveIntoID` — シリアル宛先、backpack またはセット名 AddObject。 0 という数字は地球を意味します。 self ではなく backpack を使用します: この低レベルの引数は、self をキャラクターの serial に解決します。
- `x` — コンテナの場合 — ガンプ内に置きます (-1/65535 自動的に)。地球のために - 世界X。
- `y` — コンテナの場合 — ガンプ内に置きます (-1/65535 自動的に)。地球のために - 世界Y。
- `z` — 高さをリセットします。コンテナ内では通常 0、地上では実際の Z 点です。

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
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-dropitem-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-dropitem-uodropitemmoveintoid-x-y-z--uodropitemanyanyanyany"></a>
#### `UO.DropItem(moveIntoID, x, y, z)` — `UO.DropItem(Any,Any,Any,Any)`

**引数:** `moveIntoID` (Any), `x` (Any), `y` (Any), `z` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-3#helper-37f9ac3837ce0734).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DropDraggedItem`](JA-Runtime-Helpers-C#helper-c21f36c9e1bc73f4): `bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "dropitem": return new InjectionValue(bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dye"></a>
## UO.Dye

[Українська](UO-Topic-items#uo-dye) · [Русский](RU-UO-Topic-items#uo-dye) · [English](EN-UO-Topic-items#uo-dye) · [Deutsch](DE-UO-Topic-items#uo-dye) · [Français](FR-UO-Topic-items#uo-dye) · [Italiano](IT-UO-Topic-items#uo-dye) · [Español](ES-UO-Topic-items#uo-dye) · [繁體中文](ZH-TW-UO-Topic-items#uo-dye) · [日本語](JA-UO-Topic-items#uo-dye) · [한국어](KO-UO-Topic-items#uo-dye)

<a name="uo-dye-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Dye(object? dyeObject);
void UO.Dye(object? dyeObject, object? target);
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
return  RunScenario();
 object? RunScenario()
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
        if (Truth(UO.Exists("dye")) && Truth(UO.Exists("cloth")))
        {
            UO.Dye("dye", "cloth");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-dye-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-dye-uodyedyeobject--uodyeany"></a>
#### `UO.Dye(dyeObject)` — `UO.Dye(Any)`

**引数:** `dyeObject` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-2#helper-2425c091fcb37c46).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](JA-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](JA-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.GetLastObject()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](JA-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "dye":

                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));

                    bridge.UseObject(Arg(0, bridge.GetLastObject()));

                    break;
```

<a name="uo-dye-uodyedyeobject-target--uodyeanyany"></a>
#### `UO.Dye(dyeObject, target)` — `UO.Dye(Any,Any)`

**引数:** `dyeObject` (Any), `target` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-2#helper-2425c091fcb37c46).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](JA-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](JA-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.GetLastObject()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](JA-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "dye":

                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));

                    bridge.UseObject(Arg(0, bridge.GetLastObject()));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-easyobject"></a>
## UO.EasyObject

[Українська](UO-Topic-items#uo-easyobject) · [Русский](RU-UO-Topic-items#uo-easyobject) · [English](EN-UO-Topic-items#uo-easyobject) · [Deutsch](DE-UO-Topic-items#uo-easyobject) · [Français](FR-UO-Topic-items#uo-easyobject) · [Italiano](IT-UO-Topic-items#uo-easyobject) · [Español](ES-UO-Topic-items#uo-easyobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-easyobject) · [日本語](JA-UO-Topic-items#uo-easyobject) · [한국어](KO-UO-Topic-items#uo-easyobject)

<a name="uo-easyobject-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.EasyObject(object? name);
void UO.EasyObject(object? name, object? @object);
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
return  RunScenario();
 object? RunScenario()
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
        UO.EasyObject("temporary", UO.Self());
        UO.Forget("temporary");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-easyobject-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-easyobject-uoeasyobjectname--uoeasyobjectany"></a>
#### `UO.EasyObject(name)` — `UO.EasyObject(Any)`

**引数:** `name` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-D#helper-dd4b65ede3d144f8).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](JA-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](JA-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](JA-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "easyobject":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());

                    break;
```

<a name="uo-easyobject-uoeasyobjectname-object--uoeasyobjectanyany"></a>
#### `UO.EasyObject(name, object)` — `UO.EasyObject(Any,Any)`

**引数:** `name` (Any), `object` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-D#helper-dd4b65ede3d144f8).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](JA-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](JA-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](JA-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "easyobject":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-emptycontainer"></a>
## UO.EmptyContainer

[Українська](UO-Topic-items#uo-emptycontainer) · [Русский](RU-UO-Topic-items#uo-emptycontainer) · [English](EN-UO-Topic-items#uo-emptycontainer) · [Deutsch](DE-UO-Topic-items#uo-emptycontainer) · [Français](FR-UO-Topic-items#uo-emptycontainer) · [Italiano](IT-UO-Topic-items#uo-emptycontainer) · [Español](ES-UO-Topic-items#uo-emptycontainer) · [繁體中文](ZH-TW-UO-Topic-items#uo-emptycontainer) · [日本語](JA-UO-Topic-items#uo-emptycontainer) · [한국어](KO-UO-Topic-items#uo-emptycontainer)

<a name="uo-emptycontainer-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.EmptyContainer(object? delay);
int UO.EmptyContainer(object? delay, object? source);
int UO.EmptyContainer(object? delay, object? source, object? destination);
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
return  RunScenario();
 object? RunScenario()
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
return  RunScenario();
 object? RunScenario()
{
    UO.AddObject("storage", "0x40005678");
    var sent = UO.EmptyContainer(350, 0, "storage");
    return null;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-emptycontainer-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-emptycontainer-uoemptycontainerdelay--uoemptycontainerany"></a>
#### `UO.EmptyContainer(delay)` — `UO.EmptyContainer(Any)`

**引数:** `delay` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-E#helper-e1e7ce7533942a32).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](JA-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<a name="uo-emptycontainer-uoemptycontainerdelay-source--uoemptycontaineranyany"></a>
#### `UO.EmptyContainer(delay, source)` — `UO.EmptyContainer(Any,Any)`

**引数:** `delay` (Any), `source` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-E#helper-e1e7ce7533942a32).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](JA-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<a name="uo-emptycontainer-uoemptycontainerdelay-source-destination--uoemptycontaineranyanyany"></a>
#### `UO.EmptyContainer(delay, source, destination)` — `UO.EmptyContainer(Any,Any,Any)`

**引数:** `delay` (Any), `source` (Any), `destination` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-E#helper-e1e7ce7533942a32).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](JA-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-exists"></a>
## UO.Exists

[Українська](UO-Topic-items#uo-exists) · [Русский](RU-UO-Topic-items#uo-exists) · [English](EN-UO-Topic-items#uo-exists) · [Deutsch](DE-UO-Topic-items#uo-exists) · [Français](FR-UO-Topic-items#uo-exists) · [Italiano](IT-UO-Topic-items#uo-exists) · [Español](ES-UO-Topic-items#uo-exists) · [繁體中文](ZH-TW-UO-Topic-items#uo-exists) · [日本語](JA-UO-Topic-items#uo-exists) · [한국어](KO-UO-Topic-items#uo-exists)

<a name="uo-exists-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Exists(object? id);
```

クライアントのローカル環境に削除されていないオブジェクトが存在するかどうかを確認します。

<a name="uo-exists-引数"></a>
### 引数

- `id` — 特定のオブジェクトの必須 serial/ID: int、16 進文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または name AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しいターゲットを開きません。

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
        var serial = UO.GetSerial("1073746484");
        UO.Print("Serial: " + serial);
        var present = UO.Exists(serial);
        UO.Print("Present 1/0: " + Convert.ToString(present));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-exists-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-exists-uoexistsid--uoexistsinteger"></a>
#### `UO.Exists(id)` — `UO.Exists(Integer)`

**引数:** `id` (Integer/String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Exists`](JA-Runtime-Helpers-6#helper-6fc26f41fe0801c4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](JA-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Exists(int id) => bridge.Exists(id);
```

<a name="uo-exists-uoexistsid--uoexistsstring"></a>
#### `UO.Exists(id)` — `UO.Exists(String)`

**引数:** `id` (Integer/String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Exists`](JA-Runtime-Helpers-9#helper-9b01f9bd1963d6a2).
- [`InjectionScript.Runtime.InjectionApiUO.Exists`](JA-Runtime-Helpers-6#helper-6fc26f41fe0801c4): `Exists(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Exists(string id) => Exists(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-forget"></a>
## UO.Forget

[Українська](UO-Topic-items#uo-forget) · [Русский](RU-UO-Topic-items#uo-forget) · [English](EN-UO-Topic-items#uo-forget) · [Deutsch](DE-UO-Topic-items#uo-forget) · [Français](FR-UO-Topic-items#uo-forget) · [Italiano](IT-UO-Topic-items#uo-forget) · [Español](ES-UO-Topic-items#uo-forget) · [繁體中文](ZH-TW-UO-Topic-items#uo-forget) · [日本語](JA-UO-Topic-items#uo-forget) · [한국어](KO-UO-Topic-items#uo-forget)

<a name="uo-forget-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Forget(object? name);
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
return  RunScenario();
 object? RunScenario()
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
        var name = "temporary";
        UO.EasyObject(name, UO.Self());
        UO.Forget(name);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-forget-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-forget-uoforgetname--uoforgetany"></a>
#### `UO.Forget(name)` — `UO.Forget(Any)`

**引数:** `name` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-D#helper-d3a33f11dfa9fd9d).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](JA-Runtime-Helpers-C#helper-c398e54996674988): `state.Objects.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](JA-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "forget": if (arguments.Length > 0) state.Objects.Remove(Text(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getaltname"></a>
## UO.GetAltName

[Українська](UO-Topic-items#uo-getaltname) · [Русский](RU-UO-Topic-items#uo-getaltname) · [English](EN-UO-Topic-items#uo-getaltname) · [Deutsch](DE-UO-Topic-items#uo-getaltname) · [Français](FR-UO-Topic-items#uo-getaltname) · [Italiano](IT-UO-Topic-items#uo-getaltname) · [Español](ES-UO-Topic-items#uo-getaltname) · [繁體中文](ZH-TW-UO-Topic-items#uo-getaltname) · [日本語](JA-UO-Topic-items#uo-getaltname) · [한국어](KO-UO-Topic-items#uo-getaltname)

<a name="uo-getaltname-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetAltName(object? objID);
```

クライアントが知っているキャラクターのタイトルを読み取ります。たとえば、名前の後の職業や署名などです。

<a name="uo-getaltname-引数"></a>
### 引数

- `objID` — type や cliloc ではなく、serial/ID オブジェクトが必須です。 int、10 進数/16 進数の文字列、self、backpack、lasttarget、finditem、または名前 AddObject を受け入れます。 0 はオブジェクトがないことを意味します。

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
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getaltname-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-getaltname-uogetaltnameobjid--uogetaltnameany"></a>
#### `UO.GetAltName(objID)` — `UO.GetAltName(Any)`

**引数:** `objID` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-0#helper-05c7e88d15fedf6b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAltName`](JA-Runtime-Helpers-2#helper-2fc6d2aa3b88d988): `bridge.GetAltName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getaltname": return new InjectionValue(bridge.GetAltName(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getcolor"></a>
## UO.GetColor

[Українська](UO-Topic-items#uo-getcolor) · [Русский](RU-UO-Topic-items#uo-getcolor) · [English](EN-UO-Topic-items#uo-getcolor) · [Deutsch](DE-UO-Topic-items#uo-getcolor) · [Français](FR-UO-Topic-items#uo-getcolor) · [Italiano](IT-UO-Topic-items#uo-getcolor) · [Español](ES-UO-Topic-items#uo-getcolor) · [繁體中文](ZH-TW-UO-Topic-items#uo-getcolor) · [日本語](JA-UO-Topic-items#uo-getcolor) · [한국어](KO-UO-Topic-items#uo-getcolor)

<a name="uo-getcolor-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.GetColor();
string UO.GetColor(object? id);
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
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getcolor-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-getcolor-uogetcolor--uogetcolor"></a>
#### `UO.GetColor()` — `UO.GetColor()`

**引数:** 引数はありません。

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetColor`](JA-Runtime-Helpers-A#helper-a117d7a67f05eab0).
- [`InjectionScript.Runtime.InjectionApiUO.GetColor`](JA-Runtime-Helpers-4#helper-49b7f200a40f5edb): `GetColor(new InjectionValue(bridge.Self))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetColor() => GetColor(new InjectionValue(bridge.Self));
```

<a name="uo-getcolor-uogetcolorid--uogetcolorany"></a>
#### `UO.GetColor(id)` — `UO.GetColor(Any)`

**引数:** `id` (Any)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetColor`](JA-Runtime-Helpers-4#helper-49b7f200a40f5edb).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](JA-Runtime-Helpers-6#helper-622a4c7af2221548): `NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](JA-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetColor(InjectionValue id) => NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getflags"></a>
## UO.GetFlags

[Українська](UO-Topic-items#uo-getflags) · [Русский](RU-UO-Topic-items#uo-getflags) · [English](EN-UO-Topic-items#uo-getflags) · [Deutsch](DE-UO-Topic-items#uo-getflags) · [Français](FR-UO-Topic-items#uo-getflags) · [Italiano](IT-UO-Topic-items#uo-getflags) · [Español](ES-UO-Topic-items#uo-getflags) · [繁體中文](ZH-TW-UO-Topic-items#uo-getflags) · [日本語](JA-UO-Topic-items#uo-getflags) · [한국어](KO-UO-Topic-items#uo-getflags)

<a name="uo-getflags-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetFlags(object? id);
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
return  RunScenario();
 object? RunScenario()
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
        var flags = UO.GetFlags(0);
        UO.Print(Convert.ToString(flags));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getflags-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-getflags-uogetflagsid--uogetflagsany"></a>
#### `UO.GetFlags(id)` — `UO.GetFlags(Any)`

**引数:** `id` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetFlags`](JA-Runtime-Helpers-3#helper-3927ec42cdd5cad2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFlags`](JA-Runtime-Helpers-6#helper-6bd5b8fe6baef9ce): `bridge.GetFlags(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetFlags(InjectionValue id) => bridge.GetFlags(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getgraphic"></a>
## UO.GetGraphic

[Українська](UO-Topic-items#uo-getgraphic) · [Русский](RU-UO-Topic-items#uo-getgraphic) · [English](EN-UO-Topic-items#uo-getgraphic) · [Deutsch](DE-UO-Topic-items#uo-getgraphic) · [Français](FR-UO-Topic-items#uo-getgraphic) · [Italiano](IT-UO-Topic-items#uo-getgraphic) · [Español](ES-UO-Topic-items#uo-getgraphic) · [繁體中文](ZH-TW-UO-Topic-items#uo-getgraphic) · [日本語](JA-UO-Topic-items#uo-getgraphic) · [한국어](KO-UO-Topic-items#uo-getgraphic)

<a name="uo-getgraphic-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.GetGraphic();
string UO.GetGraphic(object? id);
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
return  RunScenario();
 object? RunScenario()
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
<a name="uo-getgraphic-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-getgraphic-uogetgraphic--uogetgraphic"></a>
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

<a name="uo-getgraphic-uogetgraphicid--uogetgraphicinteger"></a>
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

<a name="uo-getgraphic-uogetgraphicid--uogetgraphicstring"></a>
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

---

<a name="uo-getlayer"></a>
## UO.GetLayer

[Українська](UO-Topic-items#uo-getlayer) · [Русский](RU-UO-Topic-items#uo-getlayer) · [English](EN-UO-Topic-items#uo-getlayer) · [Deutsch](DE-UO-Topic-items#uo-getlayer) · [Français](FR-UO-Topic-items#uo-getlayer) · [Italiano](IT-UO-Topic-items#uo-getlayer) · [Español](ES-UO-Topic-items#uo-getlayer) · [繁體中文](ZH-TW-UO-Topic-items#uo-getlayer) · [日本語](JA-UO-Topic-items#uo-getlayer) · [한국어](KO-UO-Topic-items#uo-getlayer)

<a name="uo-getlayer-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.GetLayer();
string UO.GetLayer(object? id);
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
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getlayer-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-getlayer-uogetlayer--uogetlayer"></a>
#### `UO.GetLayer()` — `UO.GetLayer()`

**引数:** 引数はありません。

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetLayer`](JA-Runtime-Helpers-5#helper-5a8ffc9d0e17bfde).
- [`InjectionScript.Runtime.InjectionApiUO.GetLayer`](JA-Runtime-Helpers-7#helper-731645e8f7334e3c): `GetLayer(new InjectionValue(bridge.Self))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetLayer() => GetLayer(new InjectionValue(bridge.Self));
```

<a name="uo-getlayer-uogetlayerid--uogetlayerany"></a>
#### `UO.GetLayer(id)` — `UO.GetLayer(Any)`

**引数:** `id` (Any)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetLayer`](JA-Runtime-Helpers-7#helper-731645e8f7334e3c).
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](JA-Runtime-Helpers-F#helper-f2f5e82fcd56a770): `ConvertLayer(bridge.GetLayer(GetObject(id)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLayer`](JA-Runtime-Helpers-A#helper-a622243a4c42b56c): `bridge.GetLayer(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetLayer(InjectionValue id) => ConvertLayer(bridge.GetLayer(GetObject(id)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getlocked"></a>
## UO.GetLocked

[Українська](UO-Topic-items#uo-getlocked) · [Русский](RU-UO-Topic-items#uo-getlocked) · [English](EN-UO-Topic-items#uo-getlocked) · [Deutsch](DE-UO-Topic-items#uo-getlocked) · [Français](FR-UO-Topic-items#uo-getlocked) · [Italiano](IT-UO-Topic-items#uo-getlocked) · [Español](ES-UO-Topic-items#uo-getlocked) · [繁體中文](ZH-TW-UO-Topic-items#uo-getlocked) · [日本語](JA-UO-Topic-items#uo-getlocked) · [한국어](KO-UO-Topic-items#uo-getlocked)

<a name="uo-getlocked-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetLocked(object? id);
```

mobile 麻痺をチェックします。

<a name="uo-getlocked-引数"></a>
### 引数

- `id` — 特定のオブジェクトの必須 serial/ID: int、16 進文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または name AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しいターゲットを開きません。引数は必須です。あなた自身のために、self を渡してください。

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
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getlocked-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-getlocked-uogetlockedid--uogetlockedany"></a>
#### `UO.GetLocked(id)` — `UO.GetLocked(Any)`

**引数:** `id` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetLocked`](JA-Runtime-Helpers-4#helper-44f0788249c91f56).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](JA-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetLocked(InjectionValue id) => bridge.GetLocked(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getname"></a>
## UO.GetName

[Українська](UO-Topic-items#uo-getname) · [Русский](RU-UO-Topic-items#uo-getname) · [English](EN-UO-Topic-items#uo-getname) · [Deutsch](DE-UO-Topic-items#uo-getname) · [Français](FR-UO-Topic-items#uo-getname) · [Italiano](IT-UO-Topic-items#uo-getname) · [Español](ES-UO-Topic-items#uo-getname) · [繁體中文](ZH-TW-UO-Topic-items#uo-getname) · [日本語](JA-UO-Topic-items#uo-getname) · [한국어](KO-UO-Topic-items#uo-getname)

<a name="uo-getname-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.GetName();
string UO.GetName(object? id);
```

クライアントが知っているアイテムまたはキャラクターの名前を読み取ります。

<a name="uo-getname-引数"></a>
### 引数

- `id` はオブジェクトのシリアル/ID であり、graphic/type ではありません。数値、16 進文字列、標準名 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse または名前 AddObject。エイリアスを設定する必要があります。 Existsで存在を確認します。引数なしで登録されたフォームは self を使用します。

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
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getname-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-getname-uogetname--uogetname"></a>
#### `UO.GetName()` — `UO.GetName()`

**引数:** 引数はありません。

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetName`](JA-Runtime-Helpers-9#helper-9170ed8d05c0fee2).
- [`InjectionScript.Runtime.InjectionApiUO.GetName`](JA-Runtime-Helpers-B#helper-b0effe3373382b8d): `GetName("self")`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetName() => GetName("self");
```

<a name="uo-getname-uogetnameid--uogetnameany"></a>
#### `UO.GetName(id)` — `UO.GetName(Any)`

**引数:** `id` (Any/Integer/String)

**結果:** `string` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-9#helper-91dd5170c7dc3a97).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](JA-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getname":

                case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

<a name="uo-getname-uogetnameid--uogetnameinteger"></a>
#### `UO.GetName(id)` — `UO.GetName(Integer)`

**引数:** `id` (Any/Integer/String)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetName`](JA-Runtime-Helpers-C#helper-c7c70e739cf45b1d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](JA-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetName(int id) => bridge.GetName(id);
```

<a name="uo-getname-uogetnameid--uogetnamestring"></a>
#### `UO.GetName(id)` — `UO.GetName(String)`

**引数:** `id` (Any/Integer/String)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetName`](JA-Runtime-Helpers-B#helper-b0effe3373382b8d).
- [`InjectionScript.Runtime.InjectionApiUO.GetName`](JA-Runtime-Helpers-C#helper-c7c70e739cf45b1d): `GetName(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetName(string id) => GetName(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getquantity"></a>
## UO.GetQuantity

[Українська](UO-Topic-items#uo-getquantity) · [Русский](RU-UO-Topic-items#uo-getquantity) · [English](EN-UO-Topic-items#uo-getquantity) · [Deutsch](DE-UO-Topic-items#uo-getquantity) · [Français](FR-UO-Topic-items#uo-getquantity) · [Italiano](IT-UO-Topic-items#uo-getquantity) · [Español](ES-UO-Topic-items#uo-getquantity) · [繁體中文](ZH-TW-UO-Topic-items#uo-getquantity) · [日本語](JA-UO-Topic-items#uo-getquantity) · [한국어](KO-UO-Topic-items#uo-getquantity)

<a name="uo-getquantity-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetQuantity(object? id);
```

1 つのアイテムスタック内のユニット数を読み取ります。

<a name="uo-getquantity-引数"></a>
### 引数

- `id` はオブジェクトのシリアル/ID であり、graphic/type ではありません。数値、16 進文字列、標準名 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse または名前 AddObject。エイリアスを設定する必要があります。 Existsで存在を確認します。引数なしで登録されたフォームは self を使用します。このコマンドには ID が必要です。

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
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getquantity-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-getquantity-uogetquantityid--uogetquantityany"></a>
#### `UO.GetQuantity(id)` — `UO.GetQuantity(Any)`

**引数:** `id` (Any/Integer/String)

**結果:** `int` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-5#helper-58cc05a6e2682fcf).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity`](JA-Runtime-Helpers-0#helper-0d54b184a9e6f7a0): `bridge.GetQuantity(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getquantity": return new InjectionValue(bridge.GetQuantity(Arg(0)));
```

<a name="uo-getquantity-uogetquantityid--uogetquantityinteger"></a>
#### `UO.GetQuantity(id)` — `UO.GetQuantity(Integer)`

**引数:** `id` (Any/Integer/String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetQuantity`](JA-Runtime-Helpers-D#helper-db36dc7962fed657).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity`](JA-Runtime-Helpers-0#helper-0d54b184a9e6f7a0): `bridge.GetQuantity(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetQuantity(int id) => bridge.GetQuantity(id);
```

<a name="uo-getquantity-uogetquantityid--uogetquantitystring"></a>
#### `UO.GetQuantity(id)` — `UO.GetQuantity(String)`

**引数:** `id` (Any/Integer/String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetQuantity`](JA-Runtime-Helpers-0#helper-0218717cf47a5805).
- [`InjectionScript.Runtime.InjectionApiUO.GetQuantity`](JA-Runtime-Helpers-D#helper-db36dc7962fed657): `GetQuantity(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetQuantity(string id) => GetQuantity(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getserial"></a>
## UO.GetSerial

[Українська](UO-Topic-items#uo-getserial) · [Русский](RU-UO-Topic-items#uo-getserial) · [English](EN-UO-Topic-items#uo-getserial) · [Deutsch](DE-UO-Topic-items#uo-getserial) · [Français](FR-UO-Topic-items#uo-getserial) · [Italiano](IT-UO-Topic-items#uo-getserial) · [Español](ES-UO-Topic-items#uo-getserial) · [繁體中文](ZH-TW-UO-Topic-items#uo-getserial) · [日本語](JA-UO-Topic-items#uo-getserial) · [한국어](KO-UO-Topic-items#uo-getserial)

<a name="uo-getserial-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.GetSerial();
string UO.GetSerial(object? id);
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
return  RunScenario();
 object? RunScenario()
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
        var serial = UO.GetSerial("1073746484");
        UO.Print(serial);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getserial-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-getserial-uogetserial--uogetserial"></a>
#### `UO.GetSerial()` — `UO.GetSerial()`

**引数:** 引数はありません。

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetSerial`](JA-Runtime-Helpers-0#helper-07f22fdbc32123e6).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](JA-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetSerial() => NumberConversions.ToHex(bridge.Self);
```

<a name="uo-getserial-uogetserialid--uogetserialstring"></a>
#### `UO.GetSerial(id)` — `UO.GetSerial(String)`

**引数:** `id` (String)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetSerial`](JA-Runtime-Helpers-F#helper-f6aaa9b12f9ebb7d).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](JA-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetSerial(string id) => NumberConversions.ToHex(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gettooltip"></a>
## UO.GetTooltip

[Українська](UO-Topic-items#uo-gettooltip) · [Русский](RU-UO-Topic-items#uo-gettooltip) · [English](EN-UO-Topic-items#uo-gettooltip) · [Deutsch](DE-UO-Topic-items#uo-gettooltip) · [Français](FR-UO-Topic-items#uo-gettooltip) · [Italiano](IT-UO-Topic-items#uo-gettooltip) · [Español](ES-UO-Topic-items#uo-gettooltip) · [繁體中文](ZH-TW-UO-Topic-items#uo-gettooltip) · [日本語](JA-UO-Topic-items#uo-gettooltip) · [한국어](KO-UO-Topic-items#uo-gettooltip)

<a name="uo-gettooltip-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetTooltip(object? objID);
```

完成したオブジェクトのプロパティ テキストを OPL から読み取ります。 GetTooltip と GetCliloc は同義語です。

<a name="uo-gettooltip-引数"></a>
### 引数

- `objID` — type や cliloc ではなく、serial/ID オブジェクトが必須です。 int、10 進数/16 進数の文字列、self、backpack、lasttarget、finditem、または名前 AddObject を受け入れます。 0 はオブジェクトがないことを意味します。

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
return  RunScenario();
 object? RunScenario()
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
        var id = UO.GetSerial("lasttarget");
        var saved = UO.GetTooltip(id);
        UO.Print("Object: 0x" + Hex(id));
        UO.Print(saved);
        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-gettooltip-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-gettooltip-uogettooltipobjid--uogettooltipany"></a>
#### `UO.GetTooltip(objID)` — `UO.GetTooltip(Any)`

**引数:** `objID` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-F#helper-fcebda33d6606690).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip`](JA-Runtime-Helpers-A#helper-a6274cedb9841759): `bridge.GetTooltip(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getcliloc":

                case "gettooltip":

                    return new InjectionValue(bridge.GetTooltip(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gettooltiprec"></a>
## UO.GetTooltipRec

[Українська](UO-Topic-items#uo-gettooltiprec) · [Русский](RU-UO-Topic-items#uo-gettooltiprec) · [English](EN-UO-Topic-items#uo-gettooltiprec) · [Deutsch](DE-UO-Topic-items#uo-gettooltiprec) · [Français](FR-UO-Topic-items#uo-gettooltiprec) · [Italiano](IT-UO-Topic-items#uo-gettooltiprec) · [Español](ES-UO-Topic-items#uo-gettooltiprec) · [繁體中文](ZH-TW-UO-Topic-items#uo-gettooltiprec) · [日本語](JA-UO-Topic-items#uo-gettooltiprec) · [한국어](KO-UO-Topic-items#uo-gettooltiprec)

<a name="uo-gettooltiprec-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetTooltipRec(object? objID);
```

構造化プロパティ: cliloc ID および各エントリのパラメータ OPL を読み取ります。

<a name="uo-gettooltiprec-引数"></a>
### 引数

- `objID` — type や cliloc ではなく、serial/ID オブジェクトが必須です。 int、10 進数/16 進数の文字列、self、backpack、lasttarget、finditem、または名前 AddObject を受け入れます。 0 はオブジェクトがないことを意味します。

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
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-gettooltiprec-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-gettooltiprec-uogettooltiprecobjid--uogettooltiprecany"></a>
#### `UO.GetTooltipRec(objID)` — `UO.GetTooltipRec(Any)`

**引数:** `objID` (Any)

**結果:** `dynamic` / `Array`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-4#helper-4d5a2ca7814a1250).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltipRecords`](JA-Runtime-Helpers-F#helper-f1fa2dac15e6c48d): `bridge.GetTooltipRecords(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "gettooltiprec":

                    return new InjectionValue(bridge.GetTooltipRecords(Arg(0)).Select(entry =>

                        new InjectionValue(new[]

                        {

                            new InjectionValue(entry.ClilocID),

                            new InjectionValue(entry.Parameters.Select(value => new InjectionValue(value)).ToArray())

                        })).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gettype"></a>
## UO.GetType

[Українська](UO-Topic-items#uo-gettype) · [Русский](RU-UO-Topic-items#uo-gettype) · [English](EN-UO-Topic-items#uo-gettype) · [Deutsch](DE-UO-Topic-items#uo-gettype) · [Français](FR-UO-Topic-items#uo-gettype) · [Italiano](IT-UO-Topic-items#uo-gettype) · [Español](ES-UO-Topic-items#uo-gettype) · [繁體中文](ZH-TW-UO-Topic-items#uo-gettype) · [日本語](JA-UO-Topic-items#uo-gettype) · [한국어](KO-UO-Topic-items#uo-gettype)

<a name="uo-gettype-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetType(object? objID);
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
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-gettype-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-gettype-uogettypeobjid--uogettypeany"></a>
#### `UO.GetType(objID)` — `UO.GetType(Any)`

**引数:** `objID` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-5#helper-5515e7422f2a4933).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](JA-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "gettype": return new InjectionValue(bridge.GetGraphics(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-grab"></a>
## UO.Grab

[Українська](UO-Topic-items#uo-grab) · [Русский](RU-UO-Topic-items#uo-grab) · [English](EN-UO-Topic-items#uo-grab) · [Deutsch](DE-UO-Topic-items#uo-grab) · [Français](FR-UO-Topic-items#uo-grab) · [Italiano](IT-UO-Topic-items#uo-grab) · [Español](ES-UO-Topic-items#uo-grab) · [繁體中文](ZH-TW-UO-Topic-items#uo-grab) · [日本語](JA-UO-Topic-items#uo-grab) · [한국어](KO-UO-Topic-items#uo-grab)

<a name="uo-grab-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Grab();
int UO.Grab(object? id);
int UO.Grab(object? amount, object? id);
int UO.Grab(object? amount, object? item, object? container);
int UO.Grab(object? amount, object? item, object? container, object? timeout);
```

アイテムを指定/受信コンテナに転送するか、アイテム選択を開きます。

<a name="uo-grab-引数"></a>
### 引数

- `id` — アイテムのシリアル/エイリアス。引数がない場合、対話型の選択が始まります。 1 つの引数を使用すると、正確に 1 この項目の単位が取得されます。
- `item` — アイテムのシリアル/エイリアス。引数がない場合、対話型の選択が始まります。 1 つの引数を使用すると、正確に 1 この項目の単位が取得されます。
- `id / item` — アイテムのシリアル/エイリアス。引数がない場合、対話型の選択が始まります。 1 つの引数を使用すると、正確に 1 この項目の単位が取得されます。
- `amount` - フォーム内 2..4 - 最初の引数として数量、次に品目。 0 は、ルール MoveItem に従ったスタック全体を意味します。 Grab(item) フォームで順序を変更しないでください。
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
return  RunScenario();
 object? RunScenario()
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
        if (Truth(UO.Exists("lastobject")))
        {
            UO.Print(UO.Grab(0, "lastobject", "backpack", 2000));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-grab-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-grab-uograb--uograb"></a>
#### `UO.Grab()` — `UO.Grab()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](JA-Runtime-Helpers-1#helper-1f5633265a73bcf9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveGrabTarget`](JA-Runtime-Helpers-9#helper-94efdc1846dbdcf6): `bridge.RequestInteractiveGrabTarget()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Grab() => bridge.RequestInteractiveGrabTarget();
```

<a name="uo-grab-uograbid--uograbany"></a>
#### `UO.Grab(id)` — `UO.Grab(Any)`

**引数:** `id` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](JA-Runtime-Helpers-7#helper-788f5e1f7de35554).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](JA-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { id })`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Grab(InjectionValue id) => CompactGrab(new[] { id });
```

<a name="uo-grab-uograbamount-id--uograbanyany"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(Any,Any)`

**引数:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**結果:** `int` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-1#helper-122342286e4d804c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](JA-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(arguments)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "grab": return new InjectionValue(CompactGrab(arguments));
```

<a name="uo-grab-uograbamount-id--uograbintegerinteger"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(Integer,Integer)`

**引数:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](JA-Runtime-Helpers-9#helper-9de25da214ad407a).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](JA-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Grab(int amount, int id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```

<a name="uo-grab-uograbamount-id--uograbintegerstring"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(Integer,String)`

**引数:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](JA-Runtime-Helpers-2#helper-2a5f4d88b41ec552).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](JA-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Grab(int amount, string id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```

<a name="uo-grab-uograbamount-id--uograbstringstring"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(String,String)`

**引数:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](JA-Runtime-Helpers-C#helper-cb7addcb2c79b773).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](JA-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Grab(string amount, string id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```

<a name="uo-grab-uograbamount-item-container--uograbanyanyany"></a>
#### `UO.Grab(amount, item, container)` — `UO.Grab(Any,Any,Any)`

**引数:** `amount` (Any), `item` (Any), `container` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Grab]`](JA-Runtime-Helpers-A#helper-aecfe80af7fdacd9).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](JA-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactGrab(values))
```

<a name="uo-grab-uograbamount-item-container-timeout--uograbanyanyanyany"></a>
#### `UO.Grab(amount, item, container, timeout)` — `UO.Grab(Any,Any,Any,Any)`

**引数:** `amount` (Any), `item` (Any), `container` (Any), `timeout` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Grab]`](JA-Runtime-Helpers-A#helper-aecfe80af7fdacd9).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](JA-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactGrab(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ismovable"></a>
## UO.IsMovable

[Українська](UO-Topic-items#uo-ismovable) · [Русский](RU-UO-Topic-items#uo-ismovable) · [English](EN-UO-Topic-items#uo-ismovable) · [Deutsch](DE-UO-Topic-items#uo-ismovable) · [Français](FR-UO-Topic-items#uo-ismovable) · [Italiano](IT-UO-Topic-items#uo-ismovable) · [Español](ES-UO-Topic-items#uo-ismovable) · [繁體中文](ZH-TW-UO-Topic-items#uo-ismovable) · [日本語](JA-UO-Topic-items#uo-ismovable) · [한국어](KO-UO-Topic-items#uo-ismovable)

<a name="uo-ismovable-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.IsMovable(object? objID);
```

クラシック UO 選択ルールを使用して、既知のアイテムの移植性のローカルな兆候をチェックします。

<a name="uo-ismovable-引数"></a>
### 引数

- `objID` — 特定のオブジェクトの必須 serial/ID: int、16 進文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または name AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しいターゲットを開きません。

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
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ismovable-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-ismovable-uoismovableobjid--uoismovableany"></a>
#### `UO.IsMovable(objID)` — `UO.IsMovable(Any)`

**引数:** `objID` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-0#helper-002b01986a2e192e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMovable`](JA-Runtime-Helpers-A#helper-afe81d0015a0c741): `bridge.IsMovable(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "ismovable": return new InjectionValue(bridge.IsMovable(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-isobjectexists"></a>
## UO.IsObjectExists

[Українська](UO-Topic-items#uo-isobjectexists) · [Русский](RU-UO-Topic-items#uo-isobjectexists) · [English](EN-UO-Topic-items#uo-isobjectexists) · [Deutsch](DE-UO-Topic-items#uo-isobjectexists) · [Français](FR-UO-Topic-items#uo-isobjectexists) · [Italiano](IT-UO-Topic-items#uo-isobjectexists) · [Español](ES-UO-Topic-items#uo-isobjectexists) · [繁體中文](ZH-TW-UO-Topic-items#uo-isobjectexists) · [日本語](JA-UO-Topic-items#uo-isobjectexists) · [한국어](KO-UO-Topic-items#uo-isobjectexists)

<a name="uo-isobjectexists-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.IsObjectExists(object? objID);
```

クライアントのローカル環境に削除されていないオブジェクトが存在するかどうかを確認します。

<a name="uo-isobjectexists-引数"></a>
### 引数

- `objID` — 特定のオブジェクトの必須 serial/ID: int、16 進文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または name AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しいターゲットを開きません。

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
        var serial = UO.GetSerial("1073746484");
        UO.Print("Serial: " + serial);
        var present = UO.IsObjectExists(serial);
        UO.Print("Present 1/0: " + Convert.ToString(present));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-isobjectexists-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-isobjectexists-uoisobjectexistsobjid--uoisobjectexistsany"></a>
#### `UO.IsObjectExists(objID)` — `UO.IsObjectExists(Any)`

**引数:** `objID` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-7#helper-77c6b6b10f4b9960).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](JA-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "isobjectexists": return new InjectionValue(bridge.Exists(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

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
return  RunScenario();
 object? RunScenario()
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
        var before = UO.LastObject();
        UO.Wait(500);
        var after = UO.LastObject();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-lastobject-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-lastobject-uolastobject--uolastobject"></a>
#### `UO.LastObject()` — `UO.LastObject()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-E#helper-e28fdf8994b49265).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](JA-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "lastobject": return new InjectionValue(bridge.GetLastObject());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-makefakeitem"></a>
## UO.MakeFakeItem

[Українська](UO-Topic-items#uo-makefakeitem) · [Русский](RU-UO-Topic-items#uo-makefakeitem) · [English](EN-UO-Topic-items#uo-makefakeitem) · [Deutsch](DE-UO-Topic-items#uo-makefakeitem) · [Français](FR-UO-Topic-items#uo-makefakeitem) · [Italiano](IT-UO-Topic-items#uo-makefakeitem) · [Español](ES-UO-Topic-items#uo-makefakeitem) · [繁體中文](ZH-TW-UO-Topic-items#uo-makefakeitem) · [日本語](JA-UO-Topic-items#uo-makefakeitem) · [한국어](KO-UO-Topic-items#uo-makefakeitem)

<a name="uo-makefakeitem-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.MakeFakeItem(object? @type);
void UO.MakeFakeItem(object? @type, object? serial);
void UO.MakeFakeItem(object? @type, object? serial, object? count);
void UO.MakeFakeItem(object? @type, object? serial, object? count, object? color);
void UO.MakeFakeItem(object? @type, object? serial, object? count, object? color, object? x);
void UO.MakeFakeItem(object? @type, object? serial, object? count, object? color, object? x, object? y);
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
return  RunScenario();
 object? RunScenario()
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
        UO.MakeFakeItem(0x0E21, 0, 1, 0, UO.GetX(), UO.GetY());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-makefakeitem-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-makefakeitem-uomakefakeitemtype--uomakefakeitemany"></a>
#### `UO.MakeFakeItem(type)` — `UO.MakeFakeItem(Any)`

**引数:** `type` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](JA-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](JA-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](JA-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a name="uo-makefakeitem-uomakefakeitemtype-serial--uomakefakeitemanyany"></a>
#### `UO.MakeFakeItem(type, serial)` — `UO.MakeFakeItem(Any,Any)`

**引数:** `type` (Any), `serial` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](JA-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](JA-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](JA-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a name="uo-makefakeitem-uomakefakeitemtype-serial-count--uomakefakeitemanyanyany"></a>
#### `UO.MakeFakeItem(type, serial, count)` — `UO.MakeFakeItem(Any,Any,Any)`

**引数:** `type` (Any), `serial` (Any), `count` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](JA-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](JA-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](JA-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a name="uo-makefakeitem-uomakefakeitemtype-serial-count-color--uomakefakeitemanyanyanyany"></a>
#### `UO.MakeFakeItem(type, serial, count, color)` — `UO.MakeFakeItem(Any,Any,Any,Any)`

**引数:** `type` (Any), `serial` (Any), `count` (Any), `color` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](JA-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](JA-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](JA-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a name="uo-makefakeitem-uomakefakeitemtype-serial-count-color-x--uomakefakeitemanyanyanyanyany"></a>
#### `UO.MakeFakeItem(type, serial, count, color, x)` — `UO.MakeFakeItem(Any,Any,Any,Any,Any)`

**引数:** `type` (Any), `serial` (Any), `count` (Any), `color` (Any), `x` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](JA-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](JA-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](JA-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a name="uo-makefakeitem-uomakefakeitemtype-serial-count-color-x-y--uomakefakeitemanyanyanyanyanyany"></a>
#### `UO.MakeFakeItem(type, serial, count, color, x, y)` — `UO.MakeFakeItem(Any,Any,Any,Any,Any,Any)`

**引数:** `type` (Any), `serial` (Any), `count` (Any), `color` (Any), `x` (Any), `y` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](JA-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](JA-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](JA-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-massmove"></a>
## UO.MassMove

[Українська](UO-Topic-items#uo-massmove) · [Русский](RU-UO-Topic-items#uo-massmove) · [English](EN-UO-Topic-items#uo-massmove) · [Deutsch](DE-UO-Topic-items#uo-massmove) · [Français](FR-UO-Topic-items#uo-massmove) · [Italiano](IT-UO-Topic-items#uo-massmove) · [Español](ES-UO-Topic-items#uo-massmove) · [繁體中文](ZH-TW-UO-Topic-items#uo-massmove) · [日本語](JA-UO-Topic-items#uo-massmove) · [한국어](KO-UO-Topic-items#uo-massmove)

<a name="uo-massmove-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.MassMove();
void UO.MassMove(object? delay);
void UO.MassMove(object? delay, object? quantity);
void UO.MassMove(object? delay, object? quantity, object? @type);
void UO.MassMove(object? delay, object? quantity, object? @type, object? destination);
void UO.MassMove(object? delay, object? quantity, object? @type, object? destination, object? x, object? y, object? z);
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
return  RunScenario();
 object? RunScenario()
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
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-massmove-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-massmove-uomassmove--uomassmove"></a>
#### `UO.MassMove()` — `UO.MassMove()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](JA-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](JA-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="uo-massmove-uomassmovedelay--uomassmoveany"></a>
#### `UO.MassMove(delay)` — `UO.MassMove(Any)`

**引数:** `delay` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](JA-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](JA-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="uo-massmove-uomassmovedelay-quantity--uomassmoveanyany"></a>
#### `UO.MassMove(delay, quantity)` — `UO.MassMove(Any,Any)`

**引数:** `delay` (Any), `quantity` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](JA-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](JA-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="uo-massmove-uomassmovedelay-quantity-type--uomassmoveanyanyany"></a>
#### `UO.MassMove(delay, quantity, type)` — `UO.MassMove(Any,Any,Any)`

**引数:** `delay` (Any), `quantity` (Any), `type` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](JA-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](JA-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="uo-massmove-uomassmovedelay-quantity-type-destination--uomassmoveanyanyanyany"></a>
#### `UO.MassMove(delay, quantity, type, destination)` — `UO.MassMove(Any,Any,Any,Any)`

**引数:** `delay` (Any), `quantity` (Any), `type` (Any), `destination` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](JA-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](JA-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="uo-massmove-uomassmovedelay-quantity-type-destination-x-y-z--uomassmoveanyanyanyanyanyanyany"></a>
#### `UO.MassMove(delay, quantity, type, destination, x, y, z)` — `UO.MassMove(Any,Any,Any,Any,Any,Any,Any)`

**引数:** `delay` (Any), `quantity` (Any), `type` (Any), `destination` (Any), `x` (Any), `y` (Any), `z` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](JA-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](JA-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
