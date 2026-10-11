[Українська](API-UO-MassMove) · [Русский](RU-API-UO-MassMove) · [English](EN-API-UO-MassMove) · [Deutsch](DE-API-UO-MassMove) · [Français](FR-API-UO-MassMove) · [Italiano](IT-API-UO-MassMove) · [Español](ES-API-UO-MassMove) · [繁體中文](ZH-TW-API-UO-MassMove) · [日本語](JA-API-UO-MassMove) · [한국어](KO-API-UO-MassMove)

# UO.MassMove

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.MassMove();
void UO.MassMove(object? arg0);
void UO.MassMove(object? arg0, object? arg1);
void UO.MassMove(object? arg0, object? arg1, object? arg2);
void UO.MassMove(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.MassMove(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

選択したタイプのアイテムの 1 回限りの一括転送を有効にします。 MassMove をアクティブ化した後、マウスで適切な項目を 1 つドラッグします。そこからソース コンテナが決定されます。同じソースからのこのタイプの他の項目が自動的に続きます。 3 番目のパラメータは、アイテムの ID ではなく、TYPE/Graphic です。すべてのフォームには、最初の手動転送の待機が含まれます。明示的な宛先は、送信先を指定します。

## 引数

- `delay` — 最初のパラメータは、転送リクエスト間の遅延 (ミリ秒単位) で、0 から 2147483647 までの整数です。 350 は 0,35 秒を意味します。 0 では、ゲーム フレームごとに次のキャリーが 1 つだけ送信されます。 GrabDelay には遅延は追加されません。負の値を指定するとモードが無効になり、キューがクリアされます。スイッチをオフにする場合は、明確な UO.MassMove() 表記が推奨されます。
- `quantity` - 2 番目のパラメーターは、最初の手動転送を含む、個々の項目 (アイテム) の合計制限です。中の数量に関係なく、1 スタック/スタックで 1 つのアイテムとみなされます。 50 は、最大 50 スタック全体、または 50 単一アイテムを意味します。スタックはこの制限では分割されません。 0 またはパラメータなし - すべての適切な項目。負の値は許可されません。
- `type` - 3 番目のパラメーターは、アイテム タイプ コード (グラフィック/タイプ)、整数 0..65535、たとえば 0x0EED またはゴールドの場合は文字列 "0x0EED" です。これはserial/ID ではなく、AddObject という名前でもありません。 0の有無は最初の手動転送でタイプを決定します。明示的なタイプの場合、別のタイプをドラッグしてもキューはアクティブになりません。このモードは適切なアイテムを待ち続けます。
- `destination` — 4 番目のパラメーターは目的です。チェストのシリアル (番号/16 進文字列) または保存された名前 AddObject によってコンテナが選択されます。 X/Y はその窓の内側の場所です。 backpack、self、my は、現在のキャラクターのバックパックを選択し、バックパック内の座標も選択します。 ground または 0 は土地を選択します: X/Y/Z - 地図上の絶対位置。3 つのパラメーターすべてが必要です。 lastcontainer — 最後に開いたコンテナ。 lastobject、lasttarget、lastcorpse、finditem、laststatus は、使用可能なコンテナーを指している場合に有効です。 receiving と catchbag は、インストールされている SetCatchBag コンテナを選択し、インストールされていない場合はバックパックを選択します。ここでのself/myはバックパックを意味しますが、GetX(self)はキャラクターの位置を読み取ります。名前は大文字と小文字を区別せずに比較されます。名前が不明であるか、まだ設定されていない場合は、アイテムを地面に落とすのではなく、エラーが発生します。目的地を指定しないと、最初の手動リセットから場所が記憶されます。サンプルをコンテナ内または地面に置くことができます。地球にとっては、最初のリセットの世界X/Y/Zが記憶されます。
- `x` — 5 番目のパラメーター。コンテナの場合は、コンテナ内の座標。 -1 または 65535 は自動配置を意味します。土地の場合は、0 から 65535 までの絶対地図座標。 X/Y/Z のないフォームの場合、明示的なコンテナーで -1 が使用されます。
- `y` — 6 番目のパラメーター。コンテナの場合 - コンテナ内の座標、自動配置の場合は -1/65535。地面の場合 - 絶対マップ座標 0..65535。明示的なコンテナ内に座標のないフォームの場合は、-1 を使用します。
- `z` — 7 番目のパラメータは出力先の高さ、整数 -128..127 です。コンテナには通常、0 が含まれています。地上では実際の高さを示します。短い形式では、高さと X/Y は手動転送から取得されます。

## 戻り値

void: 値がありません。 MassMove を有効にすると、手動転送待機が有効になります。合計行には、最初のものも含め、リクエストが送信された個々のアイテムの数が報告されます。スタックは 1 つのアイテムとみなされます。結果は、サーバーによる各リクエストの受け入れを確認するものではありません。

## 動作

- 0、1、2、3、4、7 引数を持つフォームが登録されます。 X/Y/Zは同時に指定する必要があります。 5、6、または 8 引数を含むフォームはサポートされていません。順序: 遅延、数量、type、目的地、x、y、z。
- BEFORE マウス キャプチャ モードをアクティブにします。最初の手動転送は 1 つのアイテムとみなされます。1000 からのスタックは完全に転送され、制限 50 から 1 つのスペースのみを消費します。有効なモードでは、分割ダイアログなしでフルスタックが使用されます。スタックの一部が取り込まれる前に取得された場合、転送は拒否されます。その部分を元に戻して、再度開始します。
- 1 回のアクティベーションは 1 回の手動転送を指します。サンプルを選択すると、選択モードがオフになります。残りのキューは自動的に処理されます。別のスクリプトからの MoveItem への通常の呼び出しは、手動サンプル選択としてカウントされません。
- グラフィックタイプを比較します。このコマンドでは色はフィルタリングされません。ソースコンテナの直接の内容のみが処理されます。同封されている袋は開きません。キューの作成後に表示される新しい項目はキューに追加されません。サンプルが地面に置かれている場合、キャプチャ半径内の同じタイプのロードされたオブジェクトが考慮されます。
- 数量はリクエストの上限です。このコマンドは、サーバーによって拒否された転送を自動的に再試行しません。サーバーに障害が発生した場合、目的地が利用できない場合、キャラクターが死亡した場合、または次のアイテムを取得できない場合、操作は終了します。カーソルがビジー状態の場合、キューは空になるまで最大 5 秒待機します。
- UO.MassMove() はモードをオフにし、残りのキューをキャンセルします。 UO.TerminateAll()とキャラクターから離れるとキャンセルされます。すでに送信されたリクエストは、キャンセルによってロールバックされません。キューは、コマンドが返された後にクライアントによって実行されます。スクリプトの次の行は、サーバーがすでに転送を完了していることを意味するものではありません。
- さまざまな種類のコンテンツを完全に移行するには、EmptyContainer を使用します。特定のアイテムを 1 つ運ぶ - MoveItem。 8 つの引数ソース、type、カラー、デスティネーション、x、y、z、遅延は、MassMove ではなく、MoveItems を参照します。
- モードがまだ最初のマウスドラッグを待機している間に、同じコマンドを繰り返し正しく呼び出すと、待機がオフになります: Deactivate MassMove/MassPriceMove がゲームウィンドウに直接表示されます。次の呼び出しでは、モードが再びオンになります。最初の転送後、引数なしの形式を使用して残りのキューを停止します。すでに送信されたリクエストはロールバックされません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。数を制限せずにマウス転送を有効にする - 直接スクリプト

**引数と実行の流れ：**

- 遅延=350: 次のリクエストは少なくとも 350 ミリ秒間隔で行われます。数量=0: ユーザーの上限はありません。
- type、宛先、X/Y/Zは送信されません。 MassMove をアクティブ化した後、サンプルをバッグからチェストにドラッグします。タイプとソースはそこから取得され、宛先はドロップ場所から取得されます。
- サンプルが金の場合、同じ元のコンテナにロードされた金スタックが移動されます。他の種類のアイテムは残ります。 Print では、後続の手動アクションのみを説明します。

```csharp
UO.MassMove(350, 0);
UO.Print("Drag one sample item to the destination container");
```

### 2。 50 スタック全体を 100 から転送 - スクリプト関数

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

### 3。ゴールドの種類を選択し、チェストを事前に設定する – シナリオクラス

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

### 4。マウスでサンプルを選択しますが、事前に地面を設定します - 直接スクリプト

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

### 5。既知のタイプの最大 10 個のアイテムをバックパックに移動 - スクリプト機能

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

### 6。すでに横になっているアイテムに基づいてチェスト内の場所を選択する - シナリオ クラス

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

### 7。胸から地面まで：マウスで場所を選択 - ダイレクトスクリプト

**引数と実行の流れ：**

- 遅延=350 — 後続のリクエスト間の間隔は少なくとも 350 ミリ秒です。数量=50 - 最大 50 の個々のアイテム/スタック全体 (サンプルを含む)。これらは同じスタックの 50 ユニットではありません。
- MassMoveをアクティブ化した後、開いたチェストからアイテムを拾い、マウスで地面に置きます。そのタイプと元のチェストはパターンによって決まります。ワールド X/Y/Z の目的地は、このリセットの場所に記憶されます。
- このチェストからロードされた同じ種類の残りのアイテムは、地上の同じポイントに送られます。ネストバッグやその他のタイプの内容には影響しません。一致するすべての項目について、50 を 0 に置き換えます。
- MassMove には戻り値がありません。モードが有効になった後、手順は終了し、キューはクライアントで動作し続けます。最後のメッセージでは、サーバーの確認ではなく、送信されたリクエストがカウントされます。残りのキューをキャンセルするには、UO.MassMove() に電話してください。

```csharp
UO.MassMove(350, 50);
UO.Print("Drag one item from the chest onto the ground");
```
