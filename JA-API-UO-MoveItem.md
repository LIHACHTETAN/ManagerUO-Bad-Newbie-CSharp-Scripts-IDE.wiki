[Українська](API-UO-MoveItem) · [Русский](RU-API-UO-MoveItem) · [English](EN-API-UO-MoveItem) · [Deutsch](DE-API-UO-MoveItem) · [Français](FR-API-UO-MoveItem) · [Italiano](IT-API-UO-MoveItem) · [Español](ES-API-UO-MoveItem) · [繁體中文](ZH-TW-API-UO-MoveItem) · [日本語](JA-API-UO-MoveItem) · [한국어](KO-API-UO-MoveItem)

# UO.MoveItem

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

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

## 引数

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

## 戻り値

int 1 - クライアントはキャプチャおよびリセット要求を受け入れました。 0—リクエストを完了できませんでした。 waitConfirmation=true の場合、コンテナ/座標の観察可能な変化、または元のスタックの減少がさらに必要になります。これは新しいスタックの serial ではなく、転送されたアイテムの数でもありません。サーバーが動作を拒否する場合があります。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

## 動作

- 1 から 8 までのすべての引数の長さがサポートされます。 x を指定すると、y/z を省略できます。説明されているデフォルト値がそれらに使用されます。
- 既知の宛先名はキャプチャ前に解決されます。グラウンドの場合は、明示的に ground/0 を使用します。名前のタイプミスによってアイテムが床に投げ込まれてはいけません。
- アイテムはチェスト、バッグ、またはバックパックに入れることができます。 ground は、元のコンテナに関係なく、目的地を地上に設定します。最初の引数は、チェストやtypeではなく、アイテム自体のserialを指定します。チーム自体がタックルを実行します。最初にマウスで項目を掴む必要はありません。
- DropCheckCoord がオンになると、2 セルを超えて地面へのダンプが拒否されます。サーバーはさらに、空きスペースをチェックします。 X/Y はマップ セルであり、ガンプ ピクセルではありません。 Z - 選択したサーフェスの高さ (負の値を含む)。コンテナの場合、X/Y は依然としてガンプ内の位置を意味します。
- 確認の待機では、クライアントの世界の状態が使用されます。部分的なスタックの場合は量の減少、全体の場合はコンテナ、地面の場合は別の X/Y/Z です。コンテナ内でのガンプの正確な位置は、この予想では確認できません。スタックの消失/マージにより検証が複雑になる可能性があります。
- これは別のトランザクション ID の確認ではありません。アイテムがすでに同じコンテナ内にあった場合、コンテナを一致させても、ガンプ内での新しい移動は証明されません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。バックパック内のアイテム全体が直接スクリプトです

**引数と実行の流れ：**

- 戦利品 - 名前 AddObject;金額が不足しており、0 に等しく、宛先はバックパックです。
- 特定のタイプのすべてのアイテムではなく、1 つのアイテム/スタックが転送されます。

```csharp
var ok = UO.MoveItem("loot");
UO.Print("Move request: " + Convert.ToString(ok));
```

### 2。スタックの一部を特定のチェストの位置に移動 - スクリプト関数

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

### 3。キャラクターの下の土地はシナリオクラスです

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

### 4。胸からキャラクターの隣の地面まで - 直接スクリプト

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

### 5。監視可能な確認のリクエスト - スクリプト関数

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
