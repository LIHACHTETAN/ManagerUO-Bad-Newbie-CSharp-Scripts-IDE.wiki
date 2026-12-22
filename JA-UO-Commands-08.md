# UO コマンド 8

<a name="entry-api-uo-findcount"></a>

[Українська](UO-Commands-08#entry-api-uo-findcount) · [Русский](RU-UO-Commands-08#entry-api-uo-findcount) · [English](EN-UO-Commands-07#entry-api-uo-findcount) · [Deutsch](DE-UO-Commands-07#entry-api-uo-findcount) · [Français](FR-UO-Commands-07#entry-api-uo-findcount) · [Italiano](IT-UO-Commands-07#entry-api-uo-findcount) · [Español](ES-UO-Commands-07#entry-api-uo-findcount) · [繁體中文](ZH-TW-UO-Commands-06#entry-api-uo-findcount) · [日本語](JA-UO-Commands-08#entry-api-uo-findcount) · [한국어](KO-UO-Commands-07#entry-api-uo-findcount)

<a name="entry-api-uo-findcount-uofindcount"></a>
## UO.FindCount

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-findcount-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.FindCount();
int UO.FindCount(object? id);
```

ID が渡された場合、指定されたスタック内の 1 の数を読み取ります。引数のない形式は、最後の検索のオブジェクトの数という別の意味を保持します。

<a name="entry-api-uo-findcount-引数"></a>
### 引数

- `id` — 特定のオブジェクトのシリアル/ID: int、10 進数/16 進数の文字列、またはセットエイリアス self、backpack、lasttarget、lastobject または名前 AddObject。これはgraphic/typeではありません。オプションの引数。 ID が渡されると、この特定のアイテムの現在の金額が読み取られます。 finditem エイリアスは、最初の検索結果を明示的に選択します。引数を指定しないと、見つかったオブジェクトの数が返されます。

<a name="entry-api-uo-findcount-戻り値"></a>
### 戻り値

int: FindCount(id) — 指定されたスタック内のユニットの数 (Amount);通常の単一アイテムの場合は 1、不明または削除されたアイテム、誤ったエイリアス、またはモバイルの場合は 0 となります。 ID のない FindCount() は、最後の検索でのオブジェクトの数です。Amount に関係なく、1 つのスタックが 1 つのオブジェクトとみなされます。たとえば、20、50、100 の 3 つのスタック: FindCount()=3、FindCount(2 番目のスタックのID)=50、FindFullQuantity()=170。

<a name="entry-api-uo-findcount-動作"></a>
### 動作

- FindCount(id) は GetQuantity(id) の読み取りと同等で、検索はトリガーされず、FindItem/FindCount()/FindFullQuantity/GetFoundItems は変更されません。
- ID は、type ではなく、特定のアイテムの serial を意味します。数量の変更は、次回 FindCount(id) が呼び出されたときに反映されます。削除されたアイテムの数量は 0 です。別のスタックは自動的に検索されません。
- 引数なしの元の互換性は維持されます。 FindCount() はオブジェクトをカウントします。 FindQuantity() は見つかった 1 つのスタックを読み取り、FindFullQuantity() は最後の検索からのユニットを合計します。
- データは、このスクリプトの最後の通常検索に属します。 FindType と 1–5 引数、FindTypeEx、Count/CountEx/CountGround は結果を置き換えます。このスナップショットを変更するために、高度なフィルター処理された文字コマンドは必要ありません。
- 一致しない新しい検索では、FindItem、FindCount、FindFullQuantity がクリアされ、GetFoundItems がクリアされます。結果を単独で読み取るだけでは、新しい検索はトリガーされません。

<a name="entry-api-uo-findcount-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-findcount-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
UO.FindType(0x0EED, -1, "backpack");
var result = UO.FindCount();
UO.Print("FindCount: " + Convert.ToString(result));
```

<a name="entry-api-uo-findcount-1-id-による特定のスタック内の数量---直接スクリプト"></a>
#### 1。 ID による特定のスタック内の数量 - 直接スクリプト

**引数と実行の流れ：**

- id=0x40001234 は、serial スタックの例です。アイテムの ID をあなたのものに置き換えてください。
- 50 ユニットのスタックは 50 を返します。単品 - 1;不明 ID - 0。

```csharp
var amount = UO.FindCount("0x40001234");
UO.Print("Units: " + Convert.ToString(amount));
```

<a name="entry-api-uo-findcount-2アイテムを検索して数量を読み取る---スクリプト関数"></a>
#### 2。アイテムを検索して数量を読み取る - スクリプト関数

**引数と実行の流れ：**

- FindType は、type ゴールド 0x0EED、任意の hue=-1、エリア backpack を受け取り、serial を返します。
- 返された serial 項目は FindCount に渡されます。 type 0x0EED自体はここでは転送できません。

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-findcount-3最後のターゲットと保存された名前の数量はシナリオ-クラスです"></a>
#### 3。最後のターゲットと保存された名前の数量はシナリオ クラスです。

**引数と実行の流れ：**

- lasttarget はオブジェクトを示す必要があります。 AddObject は、この serial を selected_stack という名前で保存します。
- FindCount は名前を ID に解決し、金額を読み取ります。文字ターゲットが選択されている場合は、0 が返されます。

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

<a name="entry-api-uo-findcount-4ゴールド検索結果の測定---直接スクリプト"></a>
#### 4。ゴールド検索結果の測定 - 直接スクリプト

**引数と実行の流れ：**

- type=0x0EED – ゴールド; color=-1 — 任意の hue; backpack - この形式のバックパックの直接の内容のみ FindType。
- int — 見つかった項目/文字の数、0 は一致しませんでした。 1000 ユニットの 1 つのスタックは 1 つのオブジェクトとしてカウントされます。これは単位の合計ではありません。 FindFullQuantity が必要です。

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindCount();
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-findcount-5項目と単位の比較---スクリプト機能"></a>
#### 5。項目と単位の比較 - スクリプト機能

**引数と実行の流れ：**

- 間に別の検索が呼び出されるまで、4 つの読み取りすべてが 1 つの検索に属します。
- たとえば、50 の 2 つのスタック: アイテム=2、最初のスタック=50、すべてのユニット=100;最初の ID には、1 つのスタックの一意の ID が含まれます。

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-findcount-6次の検索まで結果を保存---スクリプト-クラス"></a>
#### 6。次の検索まで結果を保存 - スクリプト クラス

**引数と実行の流れ：**

- 最初の type は金で、2 番目の 0x0F7A は別のタイプの試薬です。新しいチームは全体的なショットを変更します。
- 保存された番号は最初の検索の番号のままです。 2 番目の読み取り値は、一致しない場合でも試薬に適用されます。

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindCount();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindCount()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-findcount-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-findcount-uofindcount--uofindcount"></a>
#### `UO.FindCount()` — `UO.FindCount()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.FindCount`](JA-Runtime-Helpers-4#helper-49efc3e18f25c476).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindCount`](JA-Runtime-Helpers-7#helper-79059a23d493a690): `bridge.FindCount()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int FindCount() => bridge.FindCount();
```

<a name="entry-api-uo-findcount-uofindcountid--uofindcountany"></a>
#### `UO.FindCount(id)` — `UO.FindCount(Any)`

**引数:** `id` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.FindCount`](JA-Runtime-Helpers-2#helper-2992e0807535c40d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity`](JA-Runtime-Helpers-0#helper-0d54b184a9e6f7a0): `bridge.GetQuantity(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int FindCount(InjectionValue id) => bridge.GetQuantity(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-finddistance"></a>

[Українська](UO-Commands-08#entry-api-uo-finddistance) · [Русский](RU-UO-Commands-08#entry-api-uo-finddistance) · [English](EN-UO-Commands-07#entry-api-uo-finddistance) · [Deutsch](DE-UO-Commands-07#entry-api-uo-finddistance) · [Français](FR-UO-Commands-07#entry-api-uo-finddistance) · [Italiano](IT-UO-Commands-07#entry-api-uo-finddistance) · [Español](ES-UO-Commands-07#entry-api-uo-finddistance) · [繁體中文](ZH-TW-UO-Commands-06#entry-api-uo-finddistance) · [日本語](JA-UO-Commands-08#entry-api-uo-finddistance) · [한국어](KO-UO-Commands-07#entry-api-uo-finddistance)

<a name="entry-api-uo-finddistance-uofinddistance"></a>
## UO.FindDistance

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-finddistance-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.FindDistance();
void UO.FindDistance(object? value);
```

デフォルトの水平検索半径を読み取るか変更します。

<a name="entry-api-uo-finddistance-引数"></a>
### 引数

- `value` - オプションのint。引数なし - 読み取り;値 — 設定。値は 0..255 の範囲に制限されます。マイナスはノーリミットではなく0になります。新しいランタイム: 18;復元された状態には異なる値が含まれる場合があります。小数はゼロに切り捨てられます。数値文字列 double/0x も使用できます。暗黙的な変換を回避するには、int を使用します。

<a name="entry-api-uo-finddistance-戻り値"></a>
### 戻り値

引数なし: int は現在の制限 (セル内の距離) であり、ID、オブジェクトの数、または bool は見つかりません。 0 は失敗ではなくゼロ限界を意味します。値あり: void - 値なし。これはtrue/false や古い設定ではありません。インストールしたら、FindDistance() を読み取って、保存されている値を確認します。

<a name="entry-api-uo-finddistance-動作"></a>
### 動作

- 距離: クライアント範囲の現在の参照点からの max(abs(dx), abs(dy))。対角線上の正方形は 1 つとしてカウントされます。境界線がオンになります。 0 の場合、同じ X/Y 上のオブジェクトのみが適しています。モバイルの移動の場合、距離にはステップのキューの最終位置が考慮されます。
- 設定は現在のスクリプトのランタイムに保存されます。そのプロシージャでは単一の値が使用されます。独立したランタイムには個別の設定があります。読み取りと書き込みでは、検索、FindItem/FindCount/GetFoundItems のクリア、パケットの送信、キャラクターの移動、または遠くのオブジェクトのロードはトリガーされません。
- FindTypeEx と FindTypesArrayEx は、地上で探索するときにこれらの制限を使用しますが、コンテナ内では使用しません。残りのフィルターは、type、hue、Ignore、およびロードされたオブジェクトの存在です。 FindAtCoord は両方の制限を無視します。拡張コマンドでは、明示的な距離/maxZ で設定をオーバーライドできます。このようなパラメータの -1 は、設定自体を -1 に設定するのではなく、設定を取得することを意味します。 FindList はコンテナを検索するときに Z もフィルタリングします。指定されたコンテナ例外は適用されません。
- 一時的に検索する前に、値を保存して、Finally に戻します。インストールは自動的にはキャンセルされません。最後に、正常に完了し、スクリプト エラーが捕捉された場合に動作します。非常停止をクリーニング機構として使用することはできません。

<a name="entry-api-uo-finddistance-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-finddistance-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.FindDistance();
UO.Print("FindDistance: " + Convert.ToString(result));
```

<a name="entry-api-uo-finddistance-1読み取り設定および範囲制限---直接スクリプト"></a>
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

<a name="entry-api-uo-finddistance-2-temporary-ground-search---script-function"></a>
#### 2。 Temporary Ground Search - Script Function

**引数と実行の流れ：**

- 前に呼び出しコードの設定を保存します。 5 は FindDistance のみを変更します。 2 番目の制限は変わりません。 0x0EED - ゴールドグラフィック、-1 - 任意の hue、Container=-1 - ワールド、false - コンテナ再帰なし。 ID - 1 serial; != 0 は空き状況を確認します。 FindCount はオブジェクト/スタック全体をカウントします。最後に、結果のリストではなく、設定を復元します。

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-finddistance-3フル機能-countgroundinrange---スクリプトクラス"></a>
#### 3。フル機能 CountGroundInRange - スクリプトクラス

**引数と実行の流れ：**

- CountGroundInRange(graphic, 半径, 高さ) は両方の制限を保存し、半径=5 と高さ=10 を設定し、graphic=0x0EED を探して、FindCount() を返します。スタックは 1 つのオブジェクトとみなされます。完全な関数は Main の後に与えられます。最終的には、リターンで終了する場合でも両方の制限を復元します。検索結果は引き続き利用可能です。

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-finddistance-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-finddistance-uofinddistance--uofinddistance"></a>
#### `UO.FindDistance()` — `UO.FindDistance()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-2#helper-24336082f7e454b4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindDistance`](JA-Runtime-Helpers-9#helper-9e86f2c1751a8fb7): `bridge.SetFindDistance(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`](JA-Runtime-Helpers-1#helper-1ba1e391c6a41b97): `bridge.GetFindDistance()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "finddistance":

                    if (arguments.Length > 0) { bridge.SetFindDistance(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetFindDistance());
```

<a name="entry-api-uo-finddistance-uofinddistancevalue--uofinddistanceany"></a>
#### `UO.FindDistance(value)` — `UO.FindDistance(Any)`

**引数:** `value` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-2#helper-24336082f7e454b4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindDistance`](JA-Runtime-Helpers-9#helper-9e86f2c1751a8fb7): `bridge.SetFindDistance(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`](JA-Runtime-Helpers-1#helper-1ba1e391c6a41b97): `bridge.GetFindDistance()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "finddistance":

                    if (arguments.Length > 0) { bridge.SetFindDistance(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetFindDistance());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-findfullquantity"></a>

[Українська](UO-Commands-08#entry-api-uo-findfullquantity) · [Русский](RU-UO-Commands-09#entry-api-uo-findfullquantity) · [English](EN-UO-Commands-07#entry-api-uo-findfullquantity) · [Deutsch](DE-UO-Commands-07#entry-api-uo-findfullquantity) · [Français](FR-UO-Commands-07#entry-api-uo-findfullquantity) · [Italiano](IT-UO-Commands-07#entry-api-uo-findfullquantity) · [Español](ES-UO-Commands-07#entry-api-uo-findfullquantity) · [繁體中文](ZH-TW-UO-Commands-06#entry-api-uo-findfullquantity) · [日本語](JA-UO-Commands-08#entry-api-uo-findfullquantity) · [한국어](KO-UO-Commands-07#entry-api-uo-findfullquantity)

<a name="entry-api-uo-findfullquantity-uofindfullquantity"></a>
## UO.FindFullQuantity

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-findfullquantity-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.FindFullQuantity();
```

最後の検索スナップショット内のユニットの合計数を読み取ります。

<a name="entry-api-uo-findfullquantity-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-findfullquantity-戻り値"></a>
### 戻り値

int — 見つかったアイテムの合計 max(1, Amount);見つかった各文字は 1 を追加します。 0 一致しません。 50 を 2 スタックすると 100 が生成され、FindCount は 2 が生成されます。これは検索時のスナップショットであり、常に更新される量ではありません。

<a name="entry-api-uo-findfullquantity-動作"></a>
### 動作

- データは、このスクリプトの最後の通常検索に属します。 FindType と 1–5 引数、FindTypeEx、Count/CountEx/CountGround は結果を置き換えます。このスナップショットを変更するために、高度なフィルター処理された文字コマンドは必要ありません。
- 一致しない新しい検索では、FindItem、FindCount、FindFullQuantity がクリアされ、GetFoundItems がクリアされます。結果を単独で読み取るだけでは、新しい検索はトリガーされません。

<a name="entry-api-uo-findfullquantity-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-findfullquantity-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.FindFullQuantity();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-findfullquantity-1ゴールド検索結果の測定---直接スクリプト"></a>
#### 1。ゴールド検索結果の測定 - 直接スクリプト

**引数と実行の流れ：**

- type=0x0EED – ゴールド; color=-1 — 任意の hue; backpack - この形式のバックパックの直接の内容のみ FindType。
- int — 見つかったアイテムの合計 max(1, Amount);見つかった各文字は 1 を追加します。 0 一致しません。 50 を 2 スタックすると 100 が生成され、FindCount は 2 が生成されます。これは検索時のスナップショットであり、常に更新される量ではありません。

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindFullQuantity();
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-findfullquantity-2項目と単位の比較---スクリプト機能"></a>
#### 2。項目と単位の比較 - スクリプト機能

**引数と実行の流れ：**

- 間に別の検索が呼び出されるまで、4 つの読み取りすべてが 1 つの検索に属します。
- たとえば、50 の 2 つのスタック: アイテム=2、最初のスタック=50、すべてのユニット=100;最初の ID には、1 つのスタックの一意の ID が含まれます。

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-findfullquantity-3次の検索まで結果を保存---スクリプト-クラス"></a>
#### 3。次の検索まで結果を保存 - スクリプト クラス

**引数と実行の流れ：**

- 最初の type は金で、2 番目の 0x0F7A は別のタイプの試薬です。新しいチームは全体的なショットを変更します。
- 保存された番号は最初の検索の番号のままです。 2 番目の読み取り値は、一致しない場合でも試薬に適用されます。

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindFullQuantity();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindFullQuantity()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-findfullquantity-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-findfullquantity-uofindfullquantity--uofindfullquantity"></a>
#### `UO.FindFullQuantity()` — `UO.FindFullQuantity()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-B#helper-ba1c72b51005fa6e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindFullQuantity`](JA-Runtime-Helpers-E#helper-ed35e022d34774c5): `bridge.FindFullQuantity()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "findfullquantity": return new InjectionValue(bridge.FindFullQuantity());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-finditem"></a>

[Українська](UO-Commands-09#entry-api-uo-finditem) · [Русский](RU-UO-Commands-09#entry-api-uo-finditem) · [English](EN-UO-Commands-07#entry-api-uo-finditem) · [Deutsch](DE-UO-Commands-07#entry-api-uo-finditem) · [Français](FR-UO-Commands-07#entry-api-uo-finditem) · [Italiano](IT-UO-Commands-07#entry-api-uo-finditem) · [Español](ES-UO-Commands-07#entry-api-uo-finditem) · [繁體中文](ZH-TW-UO-Commands-06#entry-api-uo-finditem) · [日本語](JA-UO-Commands-08#entry-api-uo-finditem) · [한국어](KO-UO-Commands-07#entry-api-uo-finditem)

<a name="entry-api-uo-finditem-uofinditem"></a>
## UO.FindItem

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-finditem-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.FindItem();
```

最後の通常検索の最初の結果の serial を読み取ります。

<a name="entry-api-uo-finditem-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-finditem-戻り値"></a>
### 戻り値

最初に見つかったオブジェクトのint - serial/ID、結果がない場合は0。これは数値の serial ですが、FindType は 16 進文字列または空の文字列を返します。 type が戻りません。

<a name="entry-api-uo-finditem-動作"></a>
### 動作

- データは、このスクリプトの最後の通常検索に属します。 FindType と 1–5 引数、FindTypeEx、Count/CountEx/CountGround は結果を置き換えます。このスナップショットを変更するために、高度なフィルター処理された文字コマンドは必要ありません。
- 一致しない新しい検索では、FindItem、FindCount、FindFullQuantity がクリアされ、GetFoundItems がクリアされます。結果を単独で読み取るだけでは、新しい検索はトリガーされません。

<a name="entry-api-uo-finditem-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-finditem-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.FindItem();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-finditem-1ゴールド検索結果の測定---直接スクリプト"></a>
#### 1。ゴールド検索結果の測定 - 直接スクリプト

**引数と実行の流れ：**

- type=0x0EED – ゴールド; color=-1 — 任意の hue; backpack - この形式のバックパックの直接の内容のみ FindType。
- 最初に見つかったオブジェクトのint - serial/ID、結果がない場合は0。これは数値の serial ですが、FindType は 16 進文字列または空の文字列を返します。 type が戻りません。

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindItem();
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-finditem-2項目と単位の比較---スクリプト機能"></a>
#### 2。項目と単位の比較 - スクリプト機能

**引数と実行の流れ：**

- 間に別の検索が呼び出されるまで、4 つの読み取りすべてが 1 つの検索に属します。
- たとえば、50 の 2 つのスタック: アイテム=2、最初のスタック=50、すべてのユニット=100;最初の ID には、1 つのスタックの一意の ID が含まれます。

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-finditem-3次の検索まで結果を保存---スクリプト-クラス"></a>
#### 3。次の検索まで結果を保存 - スクリプト クラス

**引数と実行の流れ：**

- 最初の type は金で、2 番目の 0x0F7A は別のタイプの試薬です。新しいチームは全体的なショットを変更します。
- 保存された番号は最初の検索の番号のままです。 2 番目の読み取り値は、一致しない場合でも試薬に適用されます。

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindItem();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindItem()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-finditem-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-finditem-uofinditem--uofinditem"></a>
#### `UO.FindItem()` — `UO.FindItem()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-0#helper-053f9cb9ebb8f14b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindItem`](JA-Runtime-Helpers-7#helper-7a3c45512ac91231): `bridge.FindItem`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "finditem": return new InjectionValue(bridge.FindItem);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-findlist"></a>

[Українська](UO-Commands-09#entry-api-uo-findlist) · [Русский](RU-UO-Commands-09#entry-api-uo-findlist) · [English](EN-UO-Commands-07#entry-api-uo-findlist) · [Deutsch](DE-UO-Commands-07#entry-api-uo-findlist) · [Français](FR-UO-Commands-08#entry-api-uo-findlist) · [Italiano](IT-UO-Commands-07#entry-api-uo-findlist) · [Español](ES-UO-Commands-07#entry-api-uo-findlist) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-findlist) · [日本語](JA-UO-Commands-08#entry-api-uo-findlist) · [한국어](KO-UO-Commands-08#entry-api-uo-findlist)

<a name="entry-api-uo-findlist-uofindlist"></a>
## UO.FindList

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-findlist-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.FindList(object? list);
string UO.FindList(object? list, object? container);
string UO.FindList(object? list, object? container, object? distance);
string UO.FindList(object? list, object? container, object? distance, object? notoriety);
string UO.FindList(object? list, object? container, object? distance, object? notoriety, object? nearest);
string UO.FindList(object? list, object? container, object? distance, object? notoriety, object? nearest, object? maxZ);
string UO.FindList(object? list, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? includeIgnored);
```

複数のtype/hueにまたがって、ダウンロードしたアイテムやモバイルを検索します。最初の serial を文字列として返し、FindItem、FindCount、GetFoundItems の順序付けされた結果全体を保存します。

<a name="entry-api-uo-findlist-引数"></a>
### 引数

- `list` — 空ではないセット AddFindList の名前。または数値 type のフラット配列。または、|、カンマ、セミコロン、またはスペースで区切られたタイプの文字列 (「0x0EED|0x0F7A」など)。配列/文字列型は、任意の hue を使用します。配列内の [type,hue] ペアはサポートされていません。 hue の場合は、名前付きセットを作成します。エントリの順序によって優先度が決まります。アイテムのグラフィック/type は、serial ではなく、body mobile です。通常、int 0..65535 (0x0EED を含む)。 -1 または 0xFFFF は、検索時に任意の type を意味します。エントリごとに 1 つの値を指定します。いくつかのタイプは個別の呼び出しによって追加されます。
- `container` — デフォルト - 1: ルートコンテナがキャラクターであるアイテム (ネストされたバッグや装備を含む)。 「my」=-1。 ground、「ground」、UO.Ground()、数値0 または 1 で世界を選択します: self を除く地上およびモバイルのアイテム。コンテナ >1 の「backpack」または serial は、再帰なしで直接コンテンツのみを検索します。オブジェクトのエイリアスは serial に解決されます。エイリアスが間違っていると 0 となる可能性があるため、事前に GetSerial で確認してください。
- `distance` — max(abs(dx),abs(dy)) によるセルの非負の半径。対角 - 1 つのセル。検索 ground に有効です。コンテナの直接の内容は距離によって制限されません。デフォルトでは、負の引数を指定すると、UO.FindDistance() が使用されます。 0 - 同じX/Y。
- `notoriety` — デフォルト - 1、任意のコード。単一の数値、文字列「5|6」、または数値のフラット配列で、許可される携帯電話コードを指定します。このフィルターではアイテムが除外されます。コード: 0 不明、1 無実、2 味方、3 灰色、4 犯罪者、5 敵、6 殺人者、7 無敵。関係の意味はサーバーによって決定されます。特定のコードのない空のマスク /any/-1 には制限がありません。ワイルドカードとコードを混合する場合、特定のコードには制限が残ります。数値以外のトークンは、有効なトークンの次に無視されます。誤ったトークンだけのマスクでは何も見つかりません。
- `nearest` — デフォルトの false。 false/0: リストエントリの優先順位が最初で、次に優先順位が低くなります serial。 true/1: 最初に距離、次に録画優先、次にserial。これは命令であり、追加のフィルターではありません。
- `maxZ` — Z とキャラクターの間の許容される絶対差 (両端を含む)。デフォルトまたは負の引数は UO.FindVertical() です。 0 は同じ Z のみを許可します。明示的な serial コンテナ >1 の場合、ロードされたコンテナの Z を取得します (コンテナがない場合は、Z のもの)。他のモードの場合 - Z 候補。ガンプ内の物の座標は世界の高さではありません。
- `includeIgnored` — デフォルトでは、false: このランタイムの Ignore からの serial は除外されます。 true/1 はこの検索にのみ含まれ、Ignore はクリアされません。

<a name="entry-api-uo-findlist-戻り値"></a>
### 戻り値

string: 最初の結果の 16 進数 - serial (例: "0x40000011")、または一致するものがなかった場合は空の文字列 ""。これは type ではなく ID、数量ではなく bool です。チェック結果 != "" であり、結果 == true ではありません。通常の空ではないクエリでは、FindItem は同じ ID 番号、FindCount() - 個別のオブジェクトの数、GetFoundItems() - それらの数値 serial の配列を格納します。

<a name="entry-api-uo-findlist-動作"></a>
### 動作

- 1 から 7 の位置引数。スキップできるのは尾部のみです。 maxZ を指定するには、前述の引数を明示的に渡します。検索はローカルにロードされた状態に基づいて同期的に行われます。つまり、コンテナを開いたり、コンテンツをロードしたり、見通し線や可用性をチェックしたり、攻撃したりしません。
- 各オブジェクトは、複数のルールに一致する場合でも、一度だけ組み込まれます。その優先順位は、最初に一致したエントリです。不明な名前は型文字列として解析されようとします。読み取れない type/hue は変換エラーを引き起こします。
- 空ではないクエリは、選択前に前の FindItem/FindCount/GetFoundItems をクリアします。一致しないと空の結果が残ります。例外: 空の配列または空の文字列リストは、検索前に "" を返し、以前の結果を保持します。このような呼び出しの後は、FindCount を新しい結果としてカウントしないでください。
- AddFindList/ClearFindList/DeleteFindList の定義を変更しても、すでに見つかったセットは変更されません。このランタイムの他の検索は FindItem と配列全体を置き換えるため、ネストされた検索の前に GetFoundItems を保存します。
- 定義は、指定されたスクリプト ランタイムの状態になります。独立した他のランタイムには独自のセットがあります。 IDE ウィンドウを閉じても、これらのルールはクリアされません。これは設定ファイルやグローバル ゲーム オブジェクトのリストではありません。
- AddFindList はエントリを最後に追加します。繰り返しは削除されません。キットを再プロビジョニングするには、まず ClearFindList("name") を呼び出します。定義を変更しても、すでに受信したFindItem/FindCount/GetFoundItemsはクリアされません。
- レコードにはテキスト フィールドが保存されます。数値リテラル 0x0EED は「3821」として保存され、文字列「0x0EED」は「0x0EED」として保存されます。検索では両方のオプションが数値に変換され、DeleteFindList は保存されたテキストを比較します。追加時も削除時も同じフォームを使用してください。
- FindList の不明な名前は空の登録セットではありません。エンジンはそれを数値型のリストとして解析しようとします。数値以外の名前を使用すると、変換エラーが発生します。最後のエントリを削除した後、その名前を検索する前に新しいセットを作成してください。

<a name="entry-api-uo-findlist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-findlist-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.FindList(new[] { 0x0EED }, "backpack");
UO.Print("FindList: " + Convert.ToString(result));
```

<a name="entry-api-uo-findlist-1優先度によってリソースを選択し1-つのスタックを転送---直接スクリプト"></a>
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

<a name="entry-api-uo-findlist-2-2-つの悪名のうち最も近い-mobile-を保存---スクリプト関数"></a>
#### 2。 2 つの悪名のうち最も近い mobile を保存 - スクリプト関数

**引数と実行の流れ：**

- 7 つのパラメータ: 2 つの body、ワールド、半径 12、コード 5 または 6、最も近いものから順、差分 Z 10 以下、無視され除外されます。あるのは選択と保存だけです。攻撃スクリプトは適切な条件を個別にチェックする必要があります。

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-findlist-3配列から複数の種類の株を数える---スクリプト-クラス"></a>
#### 3。配列から複数の種類の株を数える - スクリプト クラス

**引数と実行の流れ：**

- 変数 type[1] を宣言すると、このエンジンにインデックス 0 と 1 が作成されます。スタック数ではなく、2 つのタイプの単位が合計されます。 backpack は直接的なコンテンツに限定されます。インサートバッグはここには含まれません。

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-findlist-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-findlist-uofindlistlist--uofindlistany"></a>
#### `UO.FindList(list)` — `UO.FindList(Any)`

**引数:** `list` (Any)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindList]`](JA-Runtime-Helpers-0#helper-01fb22d147b142b3).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindList`](JA-Runtime-Helpers-5#helper-55ef4e16209080a1): `CompactFindList(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindList(values))
```

<a name="entry-api-uo-findlist-uofindlistlist-container--uofindlistanyany"></a>
#### `UO.FindList(list, container)` — `UO.FindList(Any,Any)`

**引数:** `list` (Any), `container` (Any)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindList]`](JA-Runtime-Helpers-0#helper-01fb22d147b142b3).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindList`](JA-Runtime-Helpers-5#helper-55ef4e16209080a1): `CompactFindList(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindList(values))
```

<a name="entry-api-uo-findlist-uofindlistlist-container-distance--uofindlistanyanyany"></a>
#### `UO.FindList(list, container, distance)` — `UO.FindList(Any,Any,Any)`

**引数:** `list` (Any), `container` (Any), `distance` (Any)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindList]`](JA-Runtime-Helpers-0#helper-01fb22d147b142b3).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindList`](JA-Runtime-Helpers-5#helper-55ef4e16209080a1): `CompactFindList(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindList(values))
```

<a name="entry-api-uo-findlist-uofindlistlist-container-distance-notoriety--uofindlistanyanyanyany"></a>
#### `UO.FindList(list, container, distance, notoriety)` — `UO.FindList(Any,Any,Any,Any)`

**引数:** `list` (Any), `container` (Any), `distance` (Any), `notoriety` (Any)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindList]`](JA-Runtime-Helpers-0#helper-01fb22d147b142b3).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindList`](JA-Runtime-Helpers-5#helper-55ef4e16209080a1): `CompactFindList(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindList(values))
```

<a name="entry-api-uo-findlist-uofindlistlist-container-distance-notoriety-nearest--uofindlistanyanyanyanyany"></a>
#### `UO.FindList(list, container, distance, notoriety, nearest)` — `UO.FindList(Any,Any,Any,Any,Any)`

**引数:** `list` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindList]`](JA-Runtime-Helpers-0#helper-01fb22d147b142b3).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindList`](JA-Runtime-Helpers-5#helper-55ef4e16209080a1): `CompactFindList(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindList(values))
```

<a name="entry-api-uo-findlist-uofindlistlist-container-distance-notoriety-nearest-maxz--uofindlistanyanyanyanyanyany"></a>
#### `UO.FindList(list, container, distance, notoriety, nearest, maxZ)` — `UO.FindList(Any,Any,Any,Any,Any,Any)`

**引数:** `list` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindList]`](JA-Runtime-Helpers-0#helper-01fb22d147b142b3).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindList`](JA-Runtime-Helpers-5#helper-55ef4e16209080a1): `CompactFindList(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindList(values))
```

<a name="entry-api-uo-findlist-uofindlistlist-container-distance-notoriety-nearest-maxz-includeignored--uofindlistanyanyanyanyanyanyany"></a>
#### `UO.FindList(list, container, distance, notoriety, nearest, maxZ, includeIgnored)` — `UO.FindList(Any,Any,Any,Any,Any,Any,Any)`

**引数:** `list` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `includeIgnored` (Any)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindList]`](JA-Runtime-Helpers-0#helper-01fb22d147b142b3).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindList`](JA-Runtime-Helpers-5#helper-55ef4e16209080a1): `CompactFindList(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindList(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-findman"></a>

[Українська](UO-Commands-09#entry-api-uo-findman) · [Русский](RU-UO-Commands-09#entry-api-uo-findman) · [English](EN-UO-Commands-07#entry-api-uo-findman) · [Deutsch](DE-UO-Commands-07#entry-api-uo-findman) · [Français](FR-UO-Commands-08#entry-api-uo-findman) · [Italiano](IT-UO-Commands-07#entry-api-uo-findman) · [Español](ES-UO-Commands-07#entry-api-uo-findman) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-findman) · [日本語](JA-UO-Commands-08#entry-api-uo-findman) · [한국어](KO-UO-Commands-08#entry-api-uo-findman)

<a name="entry-api-uo-findman-uofindman"></a>
## UO.FindMan

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-findman-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.FindMan();
dynamic UO.FindMan(object? notoriety);
dynamic UO.FindMan(object? notoriety, object? distance);
dynamic UO.FindMan(object? notoriety, object? distance, object? nearest);
dynamic UO.FindMan(object? notoriety, object? distance, object? nearest, object? maxZ);
dynamic UO.FindMan(object? notoriety, object? distance, object? nearest, object? maxZ, object? body);
dynamic UO.FindMan(object? notoriety, object? distance, object? nearest, object? maxZ, object? body, object? color);
dynamic UO.FindMan(object? notoriety, object? distance, object? nearest, object? maxZ, object? body, object? color, object? includeSelf);
```

知名度、距離、身長、体格、および hue から 1 つの serial を見つけます。自動攻撃を行わずにターゲットを事前に選択するために使用されます。

<a name="entry-api-uo-findman-引数"></a>
### 引数

- `notoriety` — サーバーから受け取ったキャラクターとの関係ステータス: 0 — 不明、1 — 無実、2 — 味方、3 — 灰色、4 — 犯罪者、5 — 敵、6 — 殺人者、 7 - 無敵。数字は 1 つのステータスを意味します。 "5|6" または数値の配列 - 上記のいずれか。服の色やクラスではありません。負の数 (通常は -1)、0xFFFF、「任意」、空の文字列または空の配列は、このフィルターを個別に無効にします。有効な数値のない無効な文字列は誰も見つかりません。ステータスの順序によって優先度が設定されるわけではありません。 5 フィルターは、NPC/モンスターを自動的に選択するのではなく、敵を選択します。実際の値はサーバーによって異なります。
- `distance` — セル内の水平半径: 5 では、距離 0..5 が許可されます。距離は max(abs(dx),abs(dy)) なので、隣接する対角線も 1 です。デフォルトまたは数値が負の場合、無制限の検索ではなく UO.FindDistance() が使用されます。 0 は同じ X/Y セルを残します。ルートの長さではありません。障害物と床はこのパラメータではチェックされません。
- デフォルトでは、`nearest` - true/1 - 最も近く、等距離であればserial が小さくなります。 false/0 - クライアントのリストの一番遠いものではなく、最初のものです。
- `maxZ` — 最大腹筋 (Z ターゲット - キャラクターの Z) を含み、Z ワールドの単位。これはフロアやセル X/Y の数ではありません。 maxZ=4 と Z プレーヤー 10 により、Z が 6..14 をターゲットにすることができます。 0 にはまったく同じ高さが必要です。デフォルトでは、負の数値の場合、UO.FindVertical() が使用されます。階段では、Z に相当するターゲットを排除できます。たとえわずかな違い Z であっても、床へのアクセスのしやすさを証明するものではありません。
- `body` - 特定のキャラクターのID や着用している鎧のtype ではなく、キャラクターの身体/NPC のグラフィック。数値、16 進文字列、文字列 "0x0190|0x0191"、または数値の配列。 0x0190 (400) - 人間の男性。 0x0191 (401) - 人間の女性。マスクは両方の体を結合します。リストには、他の種族、ゴースト、または変身は自動的には含まれません。標準グラフィックボディタイプの表。負の数 (デフォルトでは -1)、0xFFFF、「任意」、空の文字列または空の配列単独 - 任意の本体。有効な番号のない不明なテキストは空の結果を生成します。
- `color` — mobile 自体の色相: int または数値/16 進文字列。負の数 (デフォルトでは -1) および 0xFFFF - 任意の hue; 0 は正確に hue 0 であり、値ではありません。悪評の帯の色や衣服の色合いではありません。このパラメータは、着用されているアイテムの色をチェックしません。
- `includeSelf` - true/1 は、他のフィルターの対象となる self を許可します。 false/0 はデフォルトで除外されます。 Ignoreはselfにも適用されます。

<a name="entry-api-uo-findman-戻り値"></a>
### 戻り値

int serial、または 0 結果なし。 ID を確認してください != 0;それはboolではなく、量でもありません。 FindItem/FindCount/GetFoundItems は変化せず、攻撃も開始しません。

<a name="entry-api-uo-findman-動作"></a>
### 動作

- ローカル検索: ダウンロード済みのモバイルのみ。 Ignore が考慮されます。 self は、それをサポートするコマンド内の明示的な includeSelf=true を除き、除外されます。コンテナやアイテムはモバイルではありません。
- 条件は同時に適用されます (AND)。 body/悪評内の有効な代替案は、OR を通じて結合されます。 FindItem、FindCount、GetFoundItems の検索は変わりません。
- body/notoriety では、有効な番号を持つマスクはこれらを使用します: "any|5" は依然として 5 に制限します。有効な数値の隣にある空白/無効な要素は無視されます。制限がない場合は、-1 を個別に渡します。このルールを classMask に適用しないでください。不明なクラス名はリスト全体を拒否します。
- チームは世界のエリアを開拓したり、ゴールまで走ったり、ルートの通行可能性を確認したりしません。選択とサーバーの処理の間に、世界の状態が変化する可能性があります。
- true および 1 を渡すことは、フラグ、false および 0 と同様に同等です。他のゼロ以外の数値も true に変換されますが、8/9 は別個のモードではありません。明確な true/false を使用します。
- 正確な順序: 知名度、距離、最も近い、maxZ、body、色、includeSelf。 AttackNearestやGetMobilesとは異なります。
- パラメータ classMask、aliveOnly、visibleOnly はありません。必要に応じて、見つかった ID を個別に確認してください。すべての生きている/表示されているものの中から選択するには、GetMobiles を使用して、最も近い死んだものが他のものを隠さないようにします。

<a name="entry-api-uo-findman-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-findman-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.FindMan(2, 12);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-findman-1最も近い味方を見つけて保存---直接スクリプト"></a>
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

<a name="entry-api-uo-findman-2さらにアクションを起こす前に各条件を指定する---スクリプト関数"></a>
#### 2。さらにアクションを起こす前に各条件を指定する - スクリプト関数

**引数と実行の流れ：**

- IsDead チェックは個別に実行されました。 body はボディを指定します。 bodyHue=-1 は、hue に限定されません。このチームは服装で分類していません。

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-findman-3特定の-hue-で最初の-mobile-を検索します---スクリプト-クラス"></a>
#### 3。特定の hue で最初の mobile を検索します - スクリプト クラス

**引数と実行の流れ：**

- 最初の -1 は悪名を無効にし、2 番目の -1 は body を無効にします。 3 番目の位置の false は並べ替えをオフにします。最後の false には self が含まれません。衣装の色合いはチェックしておりません。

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-findman-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-findman-uofindman--uofindman"></a>
#### `UO.FindMan()` — `UO.FindMan()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-9#helper-97e5d5bf7186fd53).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`](JA-Runtime-Helpers-D#helper-df514fc24611d9e9): `bridge.GetMobiles()`.
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](JA-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(arguments.Length > 0 ? Text(0) : "findman", mobile)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](JA-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "findman":

                {

                    int mobile = bridge.GetMobiles().FirstOrDefault();

                    if (mobile != 0) state.Objects.Set(arguments.Length > 0 ? Text(0) : "findman", mobile);

                    break;

                }
```

<a name="entry-api-uo-findman-uofindmannotoriety--uofindmanany"></a>
#### `UO.FindMan(notoriety)` — `UO.FindMan(Any)`

**引数:** `notoriety` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`](JA-Runtime-Helpers-6#helper-63f844a063d41b62).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](JA-Runtime-Helpers-5#helper-5b5a72940cbed222): `CompactFindMan(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<a name="entry-api-uo-findman-uofindmannotoriety-distance--uofindmananyany"></a>
#### `UO.FindMan(notoriety, distance)` — `UO.FindMan(Any,Any)`

**引数:** `notoriety` (Any), `distance` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`](JA-Runtime-Helpers-6#helper-63f844a063d41b62).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](JA-Runtime-Helpers-5#helper-5b5a72940cbed222): `CompactFindMan(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<a name="entry-api-uo-findman-uofindmannotoriety-distance-nearest--uofindmananyanyany"></a>
#### `UO.FindMan(notoriety, distance, nearest)` — `UO.FindMan(Any,Any,Any)`

**引数:** `notoriety` (Any), `distance` (Any), `nearest` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`](JA-Runtime-Helpers-6#helper-63f844a063d41b62).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](JA-Runtime-Helpers-5#helper-5b5a72940cbed222): `CompactFindMan(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<a name="entry-api-uo-findman-uofindmannotoriety-distance-nearest-maxz--uofindmananyanyanyany"></a>
#### `UO.FindMan(notoriety, distance, nearest, maxZ)` — `UO.FindMan(Any,Any,Any,Any)`

**引数:** `notoriety` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`](JA-Runtime-Helpers-6#helper-63f844a063d41b62).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](JA-Runtime-Helpers-5#helper-5b5a72940cbed222): `CompactFindMan(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<a name="entry-api-uo-findman-uofindmannotoriety-distance-nearest-maxz-body--uofindmananyanyanyanyany"></a>
#### `UO.FindMan(notoriety, distance, nearest, maxZ, body)` — `UO.FindMan(Any,Any,Any,Any,Any)`

**引数:** `notoriety` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any), `body` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`](JA-Runtime-Helpers-6#helper-63f844a063d41b62).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](JA-Runtime-Helpers-5#helper-5b5a72940cbed222): `CompactFindMan(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<a name="entry-api-uo-findman-uofindmannotoriety-distance-nearest-maxz-body-color--uofindmananyanyanyanyanyany"></a>
#### `UO.FindMan(notoriety, distance, nearest, maxZ, body, color)` — `UO.FindMan(Any,Any,Any,Any,Any,Any)`

**引数:** `notoriety` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any), `body` (Any), `color` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`](JA-Runtime-Helpers-6#helper-63f844a063d41b62).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](JA-Runtime-Helpers-5#helper-5b5a72940cbed222): `CompactFindMan(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<a name="entry-api-uo-findman-uofindmannotoriety-distance-nearest-maxz-body-color-includeself--uofindmananyanyanyanyanyanyany"></a>
#### `UO.FindMan(notoriety, distance, nearest, maxZ, body, color, includeSelf)` — `UO.FindMan(Any,Any,Any,Any,Any,Any,Any)`

**引数:** `notoriety` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any), `body` (Any), `color` (Any), `includeSelf` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`](JA-Runtime-Helpers-6#helper-63f844a063d41b62).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](JA-Runtime-Helpers-5#helper-5b5a72940cbed222): `CompactFindMan(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-findmobile"></a>

[Українська](UO-Commands-09#entry-api-uo-findmobile) · [Русский](RU-UO-Commands-09#entry-api-uo-findmobile) · [English](EN-UO-Commands-07#entry-api-uo-findmobile) · [Deutsch](DE-UO-Commands-07#entry-api-uo-findmobile) · [Français](FR-UO-Commands-08#entry-api-uo-findmobile) · [Italiano](IT-UO-Commands-07#entry-api-uo-findmobile) · [Español](ES-UO-Commands-07#entry-api-uo-findmobile) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-findmobile) · [日本語](JA-UO-Commands-08#entry-api-uo-findmobile) · [한국어](KO-UO-Commands-08#entry-api-uo-findmobile)

<a name="entry-api-uo-findmobile-uofindmobile"></a>
## UO.FindMobile

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-findmobile-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.FindMobile();
int UO.FindMobile(object? stateFilter);
int UO.FindMobile(object? stateFilter, object? rangeFilter);
int UO.FindMobile(object? stateFilter, object? rangeFilter, object? verticalFilter);
int UO.FindMobile(object? stateFilter, object? rangeFilter, object? verticalFilter, object? directionOrKind);
int UO.FindMobile(object? stateFilter, object? rangeFilter, object? verticalFilter, object? directionFilter, object? kindFilter);
```

ジョイント文字列フィルターを使用して、ロードされた最も近い 1 つのキャラクター/クリーチャーを検索します。プレイヤー本人は対象外となります。

<a name="entry-api-uo-findmobile-引数"></a>
### 引数

- `stateFilter` - 通常はすべて / 生きている / 死んでいます。オプション。実装内のすべての引数はフィルター文字列であるため、1 つの引数で複数の単語を組み合わせることができます。
- `rangeFilter` - 通常、すべて / 近い (0..4) / 中 (5..9) / 遠い (10 から合計半径まで)。この位置では数値半径は受け入れられません。全体の制限は UO.FindDistance(value) を通じて変化します。
- `verticalFilter` - すべて / 上 / 下。上:candidate.Z > self.Z、下:candidate.Z < self.Z。これはフロアまたは Z の数値許容差ではありません。
- `directionOrKind` — 4 つの引数を持つフォームの 4 番目の位置: all、北/南/東/西、または人間/NPC/Mob。複合文字列も可能です。
- `directionFilter` — 5 つの引数を持つフォームの 4 番目の位置: all または比較 X/Y 北/南/東/西。これはself を基準とした相対的な位置であり、視点の方向ではありません。
- `kindFilter` - 5 番目の位置: すべて / 人間 / NPC / Mob。人間には男性と女性のボディが含まれます: 0x0190 - 男性の人間、0x0191 - 女性の人間、および標準的なエルフ/ガーゴイルとゴーストのボディ。完全なリスト: 人間。 NPC - IsNpc と人間。暴徒 - IsNpc で人間ではありません。モンスターや女性という言葉は受け入れられません。

<a name="entry-api-uo-findmobile-戻り値"></a>
### 戻り値

int: 1 つの mobile の serial、または一致しない場合は 0。それは数量でも、配列でも、type や bool でもありません。チェックが見つかりました != 0 は結果が存在することを意味します。比較が見つかりました == true は C# では無効です: int は bool と比較できません。

<a name="entry-api-uo-findmobile-動作"></a>
### 動作

- UO.FindMobile: 0 ～ 5 引数に適用されます。欠落している末尾の引数はすべてです。各引数には、スペース、タブ、カンマ、セミコロン、| で区切られた 1 つの単語または複数の単語を含めることができます。または+。すべての条件は AND を通じて結合されます。記号 |ここではORという意味ではありません。
- 検索はダウンロードされたモバイルのみを参照し、self を除外し、距離を最大 (1、UO.FindDistance()) に制限します。距離は、ルール max(abs(dx), abs(dy)) に従って測定されます。対角線上の正方形は 1 つとしてカウントされます。移動するオブジェクトの場合、距離にはステップのキューが考慮され、X/Y/Z の比較により現在の座標が読み取られます。
- 適切なものの中から最も近いものが選択されます。等距離 - 小さい serial。 true/false、カウントまたは配列ではなく、int serial または 0 を返します。
- UO.FindMobile は FindItem/FindCount/GetFoundItems を変更せず、Ignore および UO.FindVertical を適用せず、視認性、通行可能性、視線をチェックしません。リモート オブジェクトを移動したり、ターゲットにしたり、ロードしたりすることはありません。
- 数値の半径/Z/方向、モンスター、北東、北西、南東、南西という単語はフィルターではありません。未知の単語があると、候補をチェックするときにエラーが発生します。候補者がいない場合、このセクションは実行されない可能性があります。斜めのエリアの場合は北東などを組み合わせます。数値検証の場合は、見つかったオブジェクトのプロパティまたは UO.GetMobiles() を使用します。

<a name="entry-api-uo-findmobile-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-findmobile-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.FindMobile("all", "all", "above");
UO.Print("FindMobile: " + Convert.ToString(result));
```

<a name="entry-api-uo-findmobile-1検索と結果の確認---直接スクリプト"></a>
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

<a name="entry-api-uo-findmobile-2条件と時間半径の組み合わせ---スクリプト関数"></a>
#### 2。条件と時間半径の組み合わせ - スクリプト関数

**引数と実行の流れ：**

- 18 - 外部制限。生きている、近い、すべて、すべて、モブは協力条件を設定します。近い場合は 4 までの範囲、中程度 - 5..9、遠い場合 - 10 までです。
- 最後に、正常に完了するかエラーが処理された場合に、前の半径を返します。このスクリプトはワールドの読み込みを拡張しません。

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-findmobile-3複合フィルタの完全な関数---スクリプト-クラス"></a>
#### 3。複合フィルタの完全な関数 - スクリプト クラス

**引数と実行の流れ：**

- 文字列「north east」がヘルパーに渡されます。これらは 1 つのリクエストの複数の条件であり、異なる目標を順番に検索するものではありません。
- FindAndDescribe は完全に宣言されます。ターゲットやキャラクターを変更せずにID/0を返します。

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

<a name="entry-api-uo-findmobile-4生き物を見つけて正確な距離を個別に確認する---直接スクリプト"></a>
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-findmobile-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-findmobile-uofindmobile--uofindmobile"></a>
#### `UO.FindMobile()` — `UO.FindMobile()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](JA-Runtime-Helpers-8#helper-82c664293d06153a).
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](JA-Runtime-Helpers-3#helper-37310f1df27789e1): `FindMobile(new InjectionValue("all"), new InjectionValue("all"), new InjectionValue("all"), new InjectionValue("all"))`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int FindMobile() => FindMobile(new InjectionValue("all"), new InjectionValue("all"),

            new InjectionValue("all"), new InjectionValue("all"));
```

<a name="entry-api-uo-findmobile-uofindmobilestatefilter--uofindmobileany"></a>
#### `UO.FindMobile(stateFilter)` — `UO.FindMobile(Any)`

**引数:** `stateFilter` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](JA-Runtime-Helpers-D#helper-d9141fe30e2b7e6a).
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](JA-Runtime-Helpers-3#helper-37310f1df27789e1): `FindMobile(stateFilter, new InjectionValue("all"), new InjectionValue("all"), new InjectionValue("all"))`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int FindMobile(InjectionValue stateFilter) => FindMobile(stateFilter, new InjectionValue("all"),

            new InjectionValue("all"), new InjectionValue("all"));
```

<a name="entry-api-uo-findmobile-uofindmobilestatefilter-rangefilter--uofindmobileanyany"></a>
#### `UO.FindMobile(stateFilter, rangeFilter)` — `UO.FindMobile(Any,Any)`

**引数:** `stateFilter` (Any), `rangeFilter` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](JA-Runtime-Helpers-C#helper-c40cf04bc1df54c0).
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](JA-Runtime-Helpers-3#helper-37310f1df27789e1): `FindMobile(stateFilter, rangeFilter, new InjectionValue("all"), new InjectionValue("all"))`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter) => FindMobile(stateFilter,

            rangeFilter, new InjectionValue("all"), new InjectionValue("all"));
```

<a name="entry-api-uo-findmobile-uofindmobilestatefilter-rangefilter-verticalfilter--uofindmobileanyanyany"></a>
#### `UO.FindMobile(stateFilter, rangeFilter, verticalFilter)` — `UO.FindMobile(Any,Any,Any)`

**引数:** `stateFilter` (Any), `rangeFilter` (Any), `verticalFilter` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](JA-Runtime-Helpers-A#helper-ab6c551967ac809e).
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](JA-Runtime-Helpers-3#helper-37310f1df27789e1): `FindMobile(stateFilter, rangeFilter, verticalFilter, new InjectionValue("all"))`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter, InjectionValue verticalFilter) =>

            FindMobile(stateFilter, rangeFilter, verticalFilter, new InjectionValue("all"));
```

<a name="entry-api-uo-findmobile-uofindmobilestatefilter-rangefilter-verticalfilter-directionorkind--uofindmobileanyanyanyany"></a>
#### `UO.FindMobile(stateFilter, rangeFilter, verticalFilter, directionOrKind)` — `UO.FindMobile(Any,Any,Any,Any)`

**引数:** `stateFilter` (Any), `rangeFilter` (Any), `verticalFilter` (Any), `directionOrKind` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindMobile]`](JA-Runtime-Helpers-C#helper-c5537f2d211ea9d1).
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](JA-Runtime-Helpers-3#helper-37310f1df27789e1): `FindMobile(values[0], values[1], values[2], values[3])`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(

                    FindMobile(values[0], values[1], values[2], values[3]))
```

<a name="entry-api-uo-findmobile-uofindmobilestatefilter-rangefilter-verticalfilter-directionfilter-kindfilter--uofindmobileanyanyanyanyany"></a>
#### `UO.FindMobile(stateFilter, rangeFilter, verticalFilter, directionFilter, kindFilter)` — `UO.FindMobile(Any,Any,Any,Any,Any)`

**引数:** `stateFilter` (Any), `rangeFilter` (Any), `verticalFilter` (Any), `directionFilter` (Any), `kindFilter` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindMobile]`](JA-Runtime-Helpers-3#helper-3b33ff494f4be826).
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](JA-Runtime-Helpers-5#helper-54ae6763c6d5807d): `FindMobile(values[0], values[1], values[2], values[3], values[4])`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(

                    FindMobile(values[0], values[1], values[2], values[3], values[4]))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-findnotoriety"></a>

[Українська](UO-Commands-09#entry-api-uo-findnotoriety) · [Русский](RU-UO-Commands-09#entry-api-uo-findnotoriety) · [English](EN-UO-Commands-07#entry-api-uo-findnotoriety) · [Deutsch](DE-UO-Commands-07#entry-api-uo-findnotoriety) · [Français](FR-UO-Commands-08#entry-api-uo-findnotoriety) · [Italiano](IT-UO-Commands-07#entry-api-uo-findnotoriety) · [Español](ES-UO-Commands-07#entry-api-uo-findnotoriety) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-findnotoriety) · [日本語](JA-UO-Commands-08#entry-api-uo-findnotoriety) · [한국어](KO-UO-Commands-08#entry-api-uo-findnotoriety)

<a name="entry-api-uo-findnotoriety-uofindnotoriety"></a>
## UO.FindNotoriety

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-findnotoriety-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.FindNotoriety(object? @type, object? notoriety);
dynamic UO.FindNotoriety(object? @type, object? notoriety, object? distance);
dynamic UO.FindNotoriety(object? @type, object? notoriety, object? distance, object? nearest);
dynamic UO.FindNotoriety(object? @type, object? notoriety, object? distance, object? nearest, object? maxZ);
dynamic UO.FindNotoriety(object? @type, object? notoriety, object? distance, object? nearest, object? maxZ, object? color);
dynamic UO.FindNotoriety(object? @type, object? notoriety, object? distance, object? nearest, object? maxZ, object? color, object? container);
```

別の mobile を 1 つずつ body/type と許可された悪名を探します。正しい態度を備えた特定の種類のキャラクターが必要な場合に適しています。高度な形状を使用すると、半径、高さ、hue を制限できます。これは単なるオブジェクトの選択であり、攻撃ではありません。

<a name="entry-api-uo-findnotoriety-引数"></a>
### 引数

- `type` — 1 つの本文数値 graphic または 16 進文字列。着用アイテムのserial、type、およびアレイではありません。 0x0190 (400) - 人間の男性、0x0191 (401) - 人間の女性。これらは異なる精度のフィルターです。 2 つの body には個別の呼び出し、またはマスクを使用した GetMobiles が必要です。 -1 または 0xFFFF - 任意のボディ。
- `notoriety` — サーバーから受け取ったキャラクターとの関係ステータス: 0 — 不明、1 — 無実、2 — 味方、3 — 灰色、4 — 犯罪者、5 — 敵、6 — 殺人者、 7 - 無敵。数字は 1 つのステータスを意味します。 "5|6" または数値の配列 - 上記のいずれか。服の色やクラスではありません。負の数 (通常は -1)、0xFFFF、「任意」、空の文字列または空の配列は、このフィルターを個別に無効にします。有効な数値のない無効な文字列は誰も見つかりません。ステータスの順序によって優先度が設定されるわけではありません。 5 フィルターは、NPC/モンスターを自動的に選択するのではなく、敵を選択します。実際の値はサーバーによって異なります。複数の値は、OR: 数値 5、文字列 "5|6"、または数値/数値文字列のフラット配列として結合されます。フラット配列と個々の引数を混在させることができます。値の順序に優先順位はありません。数値以外のトークンは除外されます。完全に間違ったマスクでは何も検出されません。ネストされた配列は数値ではないため、無効な要素として無視されます。多次元マスクはサポートされていません。 2 引数の数値形式の特徴: 負のコードのみがフィルターを無効にし、数値 0xFFFF はリテラル コードとみなされ、通常は誰も見つかりません。
- `distance` — セル内の水平半径: 5 では、距離 0..5 が許可されます。距離は max(abs(dx),abs(dy)) なので、隣接する対角線も 1 です。デフォルトまたは数値が負の場合、無制限の検索ではなく UO.FindDistance() が使用されます。 0 は同じ X/Y セルを残します。ルートの長さではありません。障害物と床はこのパラメータではチェックされません。
- `nearest` - false/0 デフォルト: ワールド列挙順で最初に一致します。最も近いまたは小さい ID が保証されません。 true/1: 等しい場合、より小さいserial に最も近い。
- `maxZ` — 最大腹筋 (Z ターゲット - キャラクターの Z) を含み、Z ワールドの単位。これはフロアやセル X/Y の数ではありません。 maxZ=4 と Z プレーヤー 10 により、Z が 6..14 をターゲットにすることができます。 0 にはまったく同じ高さが必要です。デフォルトでは、負の数値の場合、UO.FindVertical() が使用されます。階段では、Z に相当するターゲットを排除できます。たとえわずかな違い Z であっても、床へのアクセスのしやすさを証明するものではありません。
- `color` — mobile 自体の色相: int または数値/16 進文字列。負の数 (デフォルトでは -1) および 0xFFFF - 任意の hue; 0 は正確に hue 0 であり、値ではありません。悪評の帯の色や衣服の色合いではありません。このパラメータは、着用されているアイテムの色をチェックしません。
- `container` - デフォルトでは存在しません: 世界。指定した場合、ground/"ground"/UO.Ground()、数値 0/1、および -1/"my" は、この特定のコマンドで互換性のあるワールド指定として受け入れられます。明示的な serial コンテナまたは "backpack" は 0 を返します。コンテナ内にモバイルはありません。物事の検索を追加しません。

<a name="entry-api-uo-findnotoriety-戻り値"></a>
### 戻り値

選択した mobile の int ～ serial、または適切なものがない場合は 0。これは graphic/type ではなく、ID、見つかったオブジェクトの数、または true/false: if (found != 0) { ... }、not found == true を使用します。見つかった ID は、UO.AddObject、UO.Attack、または UO.Follow に渡すことができますが、各ゲーム アクションは個別に呼び出されます。

<a name="entry-api-uo-findnotoriety-動作"></a>
### 動作

- 検索では、クライアントによって既にダウンロードされているモバイルのみが読み取られます。破壊されたレコードとIgnoreは除外されます。呼び出し自体はターゲットを開いたり、攻撃したり、ターゲットに到達したり、サーバーにリモート オブジェクトを要求したりすることはありません。
- 距離は幾何学的な max(abs(dx),abs(dy)) であり、ルートの長さではありません。近接しているからといって、壁がないことや、別のフロアにアクセスできることは保証されません。返品時に状態が変わる場合がございます。
- ライフ、ステルス、視線は自動的にチェックされません。重要な場合は、GetMobiles と aliveOnly/visibleOnly または独自の小切手を使用します。サーバーが敵ステータスであっても、NPC は対象になりません。
- 2 から 7 までの引数。 maxZ を送信するには、以前の距離と最も近い距離を指定する必要があります。このコマンドで複数の悪名を得るには、2 番目の引数で単一マスク「5|6」またはフラット配列を使用します。 3 番目の引数は距離であり、2 番目のステータスではありません。
- 形式上の重要な違い: NUMERIC の悪名を伴う 2 つの引数がブリッジを呼び出します。FindNotoriety、古い FindItem/FindCount/GetFoundItems が破棄され、すべての一致が記録されます。 2 つの STRING/ARARY 引数、および 3..7 引数を持つフォームは、同じ Find* フィールドを保持して、ID のみを返します。拡張クエリの結果として FindCount を読み取らないでください。
- すべての形式で self と Ignore が除外され、制限 Z が使用されます。ライブ/可視フィルターがあり、視線がありません。一致しない場合は 0 が返されます。 type/距離/maxZ/color が読み取れない場合、変換エラーが発生します。

<a name="entry-api-uo-findnotoriety-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-findnotoriety-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.FindNotoriety(0x0190, 5);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-findnotoriety-1敵の評判を持つ男女を数える---直接スクリプト"></a>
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

<a name="entry-api-uo-findnotoriety-2-2-つの高さ制限ステータスのうち最も近いもの---スクリプト関数"></a>
#### 2。 2 つの高さ制限ステータスのうち最も近いもの - スクリプト関数

**引数と実行の流れ：**

- 最初のパラメータの -1 — 任意の本文。 -1 6番目 - 任意のhue。 ground - 平和。 FindCount はこのフォーム以降更新されていません。使用が見つかりました。

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-findnotoriety-3-2-番目のパラメータのステータスの配列---シナリオ-クラス"></a>
#### 3。 2 番目のパラメータのステータスの配列 - シナリオ クラス

**引数と実行の流れ：**

- 配列には 2 つのコードが含まれています。末尾の引数が欠落している場合は、現在の半径/Z、最も近い=false、および任意の hue を意味します。これはエントリ UO.FindNotoriety(type,5,6) ではありません。そこには 6 が半径になります。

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-findnotoriety-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-findnotoriety-uofindnotorietytype-notoriety--uofindnotorietyanyany"></a>
#### `UO.FindNotoriety(type, notoriety)` — `UO.FindNotoriety(Any,Any)`

**引数:** `type` (Any), `notoriety` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindNotoriety]`](JA-Runtime-Helpers-3#helper-349450745b0ef0ed).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`](JA-Runtime-Helpers-F#helper-fd1bfe16034773e2): `CompactFindNotoriety(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindNotoriety(values))
```

<a name="entry-api-uo-findnotoriety-uofindnotorietytype-notoriety-distance--uofindnotorietyanyanyany"></a>
#### `UO.FindNotoriety(type, notoriety, distance)` — `UO.FindNotoriety(Any,Any,Any)`

**引数:** `type` (Any), `notoriety` (Any), `distance` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindNotoriety]`](JA-Runtime-Helpers-3#helper-349450745b0ef0ed).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`](JA-Runtime-Helpers-F#helper-fd1bfe16034773e2): `CompactFindNotoriety(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindNotoriety(values))
```

<a name="entry-api-uo-findnotoriety-uofindnotorietytype-notoriety-distance-nearest--uofindnotorietyanyanyanyany"></a>
#### `UO.FindNotoriety(type, notoriety, distance, nearest)` — `UO.FindNotoriety(Any,Any,Any,Any)`

**引数:** `type` (Any), `notoriety` (Any), `distance` (Any), `nearest` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindNotoriety]`](JA-Runtime-Helpers-3#helper-349450745b0ef0ed).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`](JA-Runtime-Helpers-F#helper-fd1bfe16034773e2): `CompactFindNotoriety(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindNotoriety(values))
```

<a name="entry-api-uo-findnotoriety-uofindnotorietytype-notoriety-distance-nearest-maxz--uofindnotorietyanyanyanyanyany"></a>
#### `UO.FindNotoriety(type, notoriety, distance, nearest, maxZ)` — `UO.FindNotoriety(Any,Any,Any,Any,Any)`

**引数:** `type` (Any), `notoriety` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindNotoriety]`](JA-Runtime-Helpers-3#helper-349450745b0ef0ed).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`](JA-Runtime-Helpers-F#helper-fd1bfe16034773e2): `CompactFindNotoriety(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindNotoriety(values))
```

<a name="entry-api-uo-findnotoriety-uofindnotorietytype-notoriety-distance-nearest-maxz-color--uofindnotorietyanyanyanyanyanyany"></a>
#### `UO.FindNotoriety(type, notoriety, distance, nearest, maxZ, color)` — `UO.FindNotoriety(Any,Any,Any,Any,Any,Any)`

**引数:** `type` (Any), `notoriety` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any), `color` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindNotoriety]`](JA-Runtime-Helpers-3#helper-349450745b0ef0ed).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`](JA-Runtime-Helpers-F#helper-fd1bfe16034773e2): `CompactFindNotoriety(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindNotoriety(values))
```

<a name="entry-api-uo-findnotoriety-uofindnotorietytype-notoriety-distance-nearest-maxz-color-container--uofindnotorietyanyanyanyanyanyanyany"></a>
#### `UO.FindNotoriety(type, notoriety, distance, nearest, maxZ, color, container)` — `UO.FindNotoriety(Any,Any,Any,Any,Any,Any,Any)`

**引数:** `type` (Any), `notoriety` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any), `color` (Any), `container` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindNotoriety]`](JA-Runtime-Helpers-3#helper-349450745b0ef0ed).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`](JA-Runtime-Helpers-F#helper-fd1bfe16034773e2): `CompactFindNotoriety(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindNotoriety(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-findquantity"></a>

[Українська](UO-Commands-09#entry-api-uo-findquantity) · [Русский](RU-UO-Commands-09#entry-api-uo-findquantity) · [English](EN-UO-Commands-07#entry-api-uo-findquantity) · [Deutsch](DE-UO-Commands-07#entry-api-uo-findquantity) · [Français](FR-UO-Commands-08#entry-api-uo-findquantity) · [Italiano](IT-UO-Commands-07#entry-api-uo-findquantity) · [Español](ES-UO-Commands-07#entry-api-uo-findquantity) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-findquantity) · [日本語](JA-UO-Commands-08#entry-api-uo-findquantity) · [한국어](KO-UO-Commands-08#entry-api-uo-findquantity)

<a name="entry-api-uo-findquantity-uofindquantity"></a>
## UO.FindQuantity

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-findquantity-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.FindQuantity();
```

最初の検索結果の現在の数量を読み取ります。

<a name="entry-api-uo-findquantity-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-findquantity-戻り値"></a>
### 戻り値

int - アイテムの現在の金額。serial FindItem、既存のキャラクターの場合は 1、紛失/削除されたオブジェクトの場合は 0 です。他の見つかったスタックは累積されません。 FindFullQuantity とは異なり、呼び出されたときに現在のオブジェクトから数量が読み取られます。

<a name="entry-api-uo-findquantity-動作"></a>
### 動作

- データは、このスクリプトの最後の通常検索に属します。 FindType と 1–5 引数、FindTypeEx、Count/CountEx/CountGround は結果を置き換えます。このスナップショットを変更するために、高度なフィルター処理された文字コマンドは必要ありません。
- 一致しない新しい検索では、FindItem、FindCount、FindFullQuantity がクリアされ、GetFoundItems がクリアされます。結果を単独で読み取るだけでは、新しい検索はトリガーされません。

<a name="entry-api-uo-findquantity-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-findquantity-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.FindQuantity();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-findquantity-1ゴールド検索結果の測定---直接スクリプト"></a>
#### 1。ゴールド検索結果の測定 - 直接スクリプト

**引数と実行の流れ：**

- type=0x0EED – ゴールド; color=-1 — 任意の hue; backpack - この形式のバックパックの直接の内容のみ FindType。
- int - アイテムの現在の金額。serial FindItem、既存のキャラクターの場合は 1、紛失/削除されたオブジェクトの場合は 0 です。他の見つかったスタックは累積されません。 FindFullQuantity とは異なり、呼び出されたときに現在のオブジェクトから数量が読み取られます。

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindQuantity();
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-findquantity-2項目と単位の比較---スクリプト機能"></a>
#### 2。項目と単位の比較 - スクリプト機能

**引数と実行の流れ：**

- 間に別の検索が呼び出されるまで、4 つの読み取りすべてが 1 つの検索に属します。
- たとえば、50 の 2 つのスタック: アイテム=2、最初のスタック=50、すべてのユニット=100;最初の ID には、1 つのスタックの一意の ID が含まれます。

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-findquantity-3次の検索まで結果を保存---スクリプト-クラス"></a>
#### 3。次の検索まで結果を保存 - スクリプト クラス

**引数と実行の流れ：**

- 最初の type は金で、2 番目の 0x0F7A は別のタイプの試薬です。新しいチームは全体的なショットを変更します。
- 保存された番号は最初の検索の番号のままです。 2 番目の読み取り値は、一致しない場合でも試薬に適用されます。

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindQuantity();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindQuantity()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-findquantity-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-findquantity-uofindquantity--uofindquantity"></a>
#### `UO.FindQuantity()` — `UO.FindQuantity()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-4#helper-496cd933fe013ff9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindQuantity`](JA-Runtime-Helpers-D#helper-d1fd026ba4599c59): `bridge.FindQuantity()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "findquantity": return new InjectionValue(bridge.FindQuantity());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-findtype"></a>

[Українська](UO-Commands-09#entry-api-uo-findtype) · [Русский](RU-UO-Commands-09#entry-api-uo-findtype) · [English](EN-UO-Commands-07#entry-api-uo-findtype) · [Deutsch](DE-UO-Commands-08#entry-api-uo-findtype) · [Français](FR-UO-Commands-08#entry-api-uo-findtype) · [Italiano](IT-UO-Commands-08#entry-api-uo-findtype) · [Español](ES-UO-Commands-08#entry-api-uo-findtype) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-findtype) · [日本語](JA-UO-Commands-08#entry-api-uo-findtype) · [한국어](KO-UO-Commands-08#entry-api-uo-findtype)

<a name="entry-api-uo-findtype-uofindtype"></a>
## UO.FindType

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-findtype-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.FindType(object? @type);
string UO.FindType(object? @type, object? color);
string UO.FindType(object? @type, object? color, object? container);
string UO.FindType(object? @type, object? color, object? container, object? range);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? recursive);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly, object? itemOnly);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly, object? itemOnly, object? includeIgnored);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly, object? itemOnly, object? includeIgnored, object? includeSelf);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly, object? itemOnly, object? includeIgnored, object? includeSelf, object? aliveOnly);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly, object? itemOnly, object? includeIgnored, object? includeSelf, object? aliveOnly, object? visibleOnly);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly, object? itemOnly, object? includeIgnored, object? includeSelf, object? aliveOnly, object? visibleOnly, object? nameMask);
```

クライアントが既にダウンロードしたアイテムやキャラクターの中から検索します。タイプ、色、コンテナ、距離、および追加のフィルターによって検索できます。結果は、選択したオブジェクトの 16 進文字列 serial です。空の文字列は一致しないことを意味します。このコマンド自体はコンテナを開けたり、アイテムを拾ったり、見つけたターゲットを攻撃したりしません。

<a name="entry-api-uo-findtype-引数"></a>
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

<a name="entry-api-uo-findtype-戻り値"></a>
### 戻り値

string: たとえば、「0x40001234」。何も見つからない場合は - ""。結果を空の文字列と比較して確認します。見つかったオブジェクトの数やオブジェクトまでのステップ数と混同しないでください。

<a name="entry-api-uo-findtype-動作"></a>
### 動作

- 1–14 引数を持つフォームがありますが、これはパラメータが任意に省略された 1 つの長い署名ではありません。正確な構文行を選択します。引数は位置的に渡されます。
- フォーム 1–5 は通常の検索を使用し、結果のリスト FindItem/FindCount/ を更新します。フォーム 6–14 の場合は、返された文字列を直接使用します。文字フィルタリングは別の方法で行われ、これらの共有値の更新は保証されません。
- 短い形式の場合、デフォルトでは、再帰なしで、ワールド、任意の色、距離 FindDistance が検索されます。文字列「my」は、サブコンテナを備えたバックパックを表す特別な短縮形です。
- 引数が 6 つの形式では、まず一致する文字を探します。悪名フィルターと適切なキャラクターが存在しない場合でも、オブジェクトの検索は可能です。フォーム 7–14 は、解決された候補を結合し、追加のフィルターを適用します。
- 引数の数が 5 つから 6 つになったことは特に重要です。再帰的引数は悪評に置き換えられ、最も近い引数が 6 番目の引数になります。位置 5 の値 1 は、再帰的走査ではなく、無害であることを意味します。

<a name="entry-api-uo-findtype-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-findtype-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.FindType(0x0EED, -1, "backpack");
UO.Print("FindType: " + Convert.ToString(result));
```

<a name="entry-api-uo-findtype-1バックパックのトップレベルでゴールドを見つけ結果の不足を処理します---直接スクリプト"></a>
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

<a name="entry-api-uo-findtype-2ロードされたバックパックバッグ内のアイテムを再帰的に検索---スクリプト機能"></a>
#### 2。ロードされたバックパックバッグ内のアイテムを再帰的に検索 - スクリプト機能

**引数と実行の流れ：**

- 1: wantedType には graphic 0x0EED が含まれます。
- 2: -1 はカラーフィルターを削除します。
- 3: 「backpack」はルートコンテナを選択します。
- 4: -1 は現在の FindDistance を使用します。
- 5: recursive=1 はサブコンテナの走査を有効にします。これは 5 つの引数の形式です。サーバーがまだ送信していない閉じたバッグの内容は、この方法ではロードされません。
- AddObject は、結果を確認した後のみ、見つかった serial を found_gold という名前で保存します。

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-findtype-3-2-つの評判のいずれかに最も近いキャラクターを見つける---シナリオ-クラス"></a>
#### 3。 2 つの評判のいずれかに最も近いキャラクターを見つける - シナリオ クラス

**引数と実行の流れ：**

- 1: body=-1 は、任意の body を許可します。
- 2: color=-1 は任意の色を許可します。
- 3: 「ground」はロードされたワールド オブジェクトを意味します。
- 4: radius=10 は、距離を 10 セルに制限します。
- 5: 評判="3|6" - 攻撃可能または殺人者。それは悪評であって、再帰的なものではありません。
- 6: 最も近い=1 は、最も近いものを選択するように求めます。レピュテーション フィルターでは項目が除外されます。この例は情報を表示するだけであり、ターゲットを攻撃しません。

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

<a name="entry-api-uo-findtype-4-14-個のパラメータすべて-適切な名前を持つライブ表示mob---直接スクリプト"></a>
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

<a name="entry-api-uo-findtype-5バックパック検索の短縮形---スクリプト機能"></a>
#### 5。バックパック検索の短縮形 - スクリプト機能

**引数と実行の流れ：**

- 1 wantedType=0x0EED はゴールドです。
- 2 "my" は 2 つの引数形式の特別な文字列です。バックパックを選択し、再帰と任意の色を含みます。 Here the second argument is not hue.
- 最上位の場合は、「my」の代わりに「backpack」を渡します。世界のために - 「ground」。逆に2番目の番号はカラーフィルターになります。

```csharp
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-findtype-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-findtype-uofindtypetype--uofindtypeany"></a>
#### `UO.FindType(type)` — `UO.FindType(Any)`

**引数:** `type` (Any)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](JA-Runtime-Helpers-0#helper-0bcf4904598b7439).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](JA-Runtime-Helpers-8#helper-8df9db3f1df05390): `FindType(ResolveType(type))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type)

            => FindType(ResolveType(type));
```

<a name="entry-api-uo-findtype-uofindtypetype-color--uofindtypeanyany"></a>
#### `UO.FindType(type, color)` — `UO.FindType(Any,Any)`

**引数:** `type` (Any), `color` (Any)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](JA-Runtime-Helpers-7#helper-7de8216d2a645787).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](JA-Runtime-Helpers-4#helper-4c39f6d71e8788ef): `FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](JA-Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(color)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type, InjectionValue color)

        {

            if (color.Kind == InjectionValueKind.String

                && (color.String.Equals("ground", StringComparison.OrdinalIgnoreCase)

                    || color.String.Equals("backpack", StringComparison.OrdinalIgnoreCase)

                    || color.String.Equals("my", StringComparison.OrdinalIgnoreCase)))

            {

                return FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase));

            }



            return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);

        }
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container--uofindtypeanyanyany"></a>
#### `UO.FindType(type, color, container)` — `UO.FindType(Any,Any,Any)`

**引数:** `type` (Any), `color` (Any), `container` (Any)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](JA-Runtime-Helpers-8#helper-8060738c230a8785).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](JA-Runtime-Helpers-2#helper-2ab81841a345092b): `FindType(type, color, container, new InjectionValue(-1))`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)

            => FindType(type, color, container, new InjectionValue(-1));
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-range--uofindtypeanyanyanyany"></a>
#### `UO.FindType(type, color, container, range)` — `UO.FindType(Any,Any,Any,Any)`

**引数:** `type` (Any), `color` (Any), `container` (Any), `range` (Any)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](JA-Runtime-Helpers-2#helper-2ab81841a345092b).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](JA-Runtime-Helpers-4#helper-4c39f6d71e8788ef): `FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](JA-Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(container)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)

        {

            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))

                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);

            else

                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);

        }
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-distance-recursive--uofindtypeanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, recursive)` — `UO.FindType(Any,Any,Any,Any,Any)`

**引数:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `recursive` (Any)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](JA-Runtime-Helpers-B#helper-b1b92b1fab6922d0).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](JA-Runtime-Helpers-5#helper-5bf18893f49e3e3e): `FindType(values[0], values[1], values[2], values[3], values[4])`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values =>

                new InjectionValue(FindType(values[0], values[1], values[2], values[3], values[4]))
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest--uofindtypeanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest)` — `UO.FindType(Any,Any,Any,Any,Any,Any)`

**引数:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](JA-Runtime-Helpers-7#helper-79ad20afd9049d96).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindType`](JA-Runtime-Helpers-D#helper-d2dcfa8f8037ede2): `CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5])`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values =>

                CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5])
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz--uofindtypeanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any)`

**引数:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](JA-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](JA-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly--uofindtypeanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any)`

**引数:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](JA-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](JA-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly-itemonly--uofindtypeanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly, itemOnly)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**引数:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any), `itemOnly` (Any)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](JA-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](JA-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly-itemonly-includeignored--uofindtypeanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly, itemOnly, includeIgnored)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**引数:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any), `itemOnly` (Any), `includeIgnored` (Any)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](JA-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](JA-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly-itemonly-includeignored-includeself--uofindtypeanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**引数:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any), `itemOnly` (Any), `includeIgnored` (Any), `includeSelf` (Any)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](JA-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](JA-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly-itemonly-includeignored-includeself-aliveonly--uofindtypeanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**引数:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any), `itemOnly` (Any), `includeIgnored` (Any), `includeSelf` (Any), `aliveOnly` (Any)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](JA-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](JA-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly-itemonly-includeignored-includeself-aliveonly-visibleonly--uofindtypeanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly, visibleOnly)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**引数:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any), `itemOnly` (Any), `includeIgnored` (Any), `includeSelf` (Any), `aliveOnly` (Any), `visibleOnly` (Any)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](JA-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](JA-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly-itemonly-includeignored-includeself-aliveonly-visibleonly-namemask--uofindtypeanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly, visibleOnly, nameMask)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**引数:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any), `itemOnly` (Any), `includeIgnored` (Any), `includeSelf` (Any), `aliveOnly` (Any), `visibleOnly` (Any), `nameMask` (Any)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](JA-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](JA-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-findtypeex"></a>

[Українська](UO-Commands-09#entry-api-uo-findtypeex) · [Русский](RU-UO-Commands-09#entry-api-uo-findtypeex) · [English](EN-UO-Commands-07#entry-api-uo-findtypeex) · [Deutsch](DE-UO-Commands-08#entry-api-uo-findtypeex) · [Français](FR-UO-Commands-08#entry-api-uo-findtypeex) · [Italiano](IT-UO-Commands-08#entry-api-uo-findtypeex) · [Español](ES-UO-Commands-08#entry-api-uo-findtypeex) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-findtypeex) · [日本語](JA-UO-Commands-08#entry-api-uo-findtypeex) · [한국어](KO-UO-Commands-08#entry-api-uo-findtypeex)

<a name="entry-api-uo-findtypeex-uofindtypeex"></a>
## UO.FindTypeEx

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-findtypeex-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.FindTypeEx(object? objType, object? color, object? container, object? inSub);
```

コンテナまたは地面で 1 つのグラフィックと色を検索し、見つかった 1 つ ID を返します。

<a name="entry-api-uo-findtypeex-引数"></a>
### 引数

- `objType` - グラフィック/body、serial アイテムではありません。 0..65534 - 特定のグラフィックス。 -1 または 0xFFFF - 任意。このクライアントの他のネガティブな int もフィルターを削除します。
- `color` — アイテムの数ではなく色相。 0 - 塗装されていないオブジェクト。 -1 または 0xFFFF - 任意の hue。他のネガintもカラーフィルターを取り外します。
- `container` - グランド: UO.Ground()、0、-1、0xFFFFFFFF または文字列 ground。バックパック: 紐 backpack またはその serial。 10 進数/16 進数 serial および名前 AddObject が受け入れられます。 my は、装備や付属のバッグを含むキャラクターのインベントリ全体を選択します。不明な名前を使用するとスクリプト エラーが発生します。結果の serial を確認します。明示的な 0 はグランドを選択します。 ground/backpack という名前は、コマンド ファミリによって異なる数値指定よりも明確です。
- `inSub` - 必須 true/false (1/0)。 false - 特定のコンテナの直接の内容。 true – ネストされたバッグもロードされました。地球にとって、再帰は何も変わりません。 my はすでにすべてのキャラクターのインベントリを選択しています。

<a name="entry-api-uo-findtypeex-戻り値"></a>
### 戻り値

int: serial ローカル走査順序で最初に一致します。一致するものがない場合は、0。 graphic、カウント、配列、またはbool ではありません。結果 == true または結果 == 1 ではなく、結果 != 0 を確認してください。スタックは 1 つのオブジェクトとみなされます。モバイル - 1 つのオブジェクトと 1 つのユニット。順序は近さを意味するものではなく、検索間で保証されません。

<a name="entry-api-uo-findtypeex-動作"></a>
### 動作

- 4 つの位置引数がすべて必要です。オプションの引数はありません。
- Earth はこのスクリプトの FindDistance と FindVertical を使用し、self を除外し、適切なアイテムとモバイルを含めます。特定のコンテナ内の検索には、これらの距離/高さの制限は適用されません。どちらの場合も、Ignore と破壊されたオブジェクトは除外されます。
- バイパスの前に、FindItem、FindCount、FindFullQuantity、GetFoundItems はクリアされます。次に、それらはこの検索に関連付けられます。空の検索では、ゼロと空の配列が残ります。 FindFullQuantityは、モバイルの場合、アイテムの最大(1、金額)を1までにまとめます。 FindQuantity は現在の数量 FindItem を読み取ります。別の検索後も前のリストが必要な場合は、GetFoundItems を保存します。
- Bridge はロードされたアイテムを 1 回通過し、陸地が選択されている場合は Mobile を通過します。タイプ、色、および少なくとも 1 つのコンテナが一致する必要があります。複数の条件を満たしている場合でも、1 つのオブジェクトは 1 回としてカウントされます。組み合わせごとに世界を完全に横断することを繰り返すことはありません。
- クライアントが受信したデータのみが読み取られます。コンテナが開かず、マップセルがロードされず、転送も行われません。結果が空であっても、サーバー上のチェストが空であることは証明されません。アクティブなリンクが必要な場合は、Connected を確認してください。検索自体がローカル状態を読み取ります。
- 最初のローカル一致はここに保存されます。不明な名前では検索がバックパックに切り替わりません。 Ground は 0 も受け入れます。あなたのFindDistanceデフォルト18、最大255。以上がこのお客様の特徴です。

<a name="entry-api-uo-findtypeex-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-findtypeex-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.FindTypeEx(0x0EED, -1, "backpack", false);
UO.Print("FindTypeEx: " + Convert.ToString(result));
```

<a name="entry-api-uo-findtypeex-1直接のバックパックの内容---直接のスクリプト"></a>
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

<a name="entry-api-uo-findtypeex-2常時地上捜索機能---スクリプト機能"></a>
#### 2。常時地上捜索機能 - スクリプト機能

**引数と実行の流れ：**

- 半径=5 と高さ=10 はFindGoldNearSelf 内で動作します。最終的には、リターンまたはエラーの場合でも両方の制限を復元します。この関数は serial gold または 0 を返します。出力前に != 0 を主にチェックします。

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-findtypeex-3コンテナ名とネストされたバッグ---スクリプト-クラス"></a>
#### 3。コンテナ名とネストされたバッグ - スクリプト クラス

**引数と実行の流れ：**

- GetSerial は backpack を許可します。ゼロをチェックすると、ランダムなグラウンド選択が防止されます。 AddObject は ID を search_bag として保存します。 trueには入れ子バッグが含まれます。 GetFoundItems は別の配列を保存します。 IsObjectExists は ID ごとに再チェックします。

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-findtypeex-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-findtypeex-uofindtypeexobjtype-color-container-insub--uofindtypeexanyanyanyany"></a>
#### `UO.FindTypeEx(objType, color, container, inSub)` — `UO.FindTypeEx(Any,Any,Any,Any)`

**引数:** `objType` (Any), `color` (Any), `container` (Any), `inSub` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-6#helper-69f8cd050831ea82).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](JA-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, Arg(3) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::StealthContainer`](JA-Runtime-Helpers-0#helper-09b9a361f969b594): `StealthContainer(2)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "findtypeex": return new InjectionValue(bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, Arg(3) != 0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-findtypesarrayex"></a>

[Українська](UO-Commands-09#entry-api-uo-findtypesarrayex) · [Русский](RU-UO-Commands-09#entry-api-uo-findtypesarrayex) · [English](EN-UO-Commands-07#entry-api-uo-findtypesarrayex) · [Deutsch](DE-UO-Commands-08#entry-api-uo-findtypesarrayex) · [Français](FR-UO-Commands-08#entry-api-uo-findtypesarrayex) · [Italiano](IT-UO-Commands-08#entry-api-uo-findtypesarrayex) · [Español](ES-UO-Commands-08#entry-api-uo-findtypesarrayex) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-findtypesarrayex) · [日本語](JA-UO-Commands-08#entry-api-uo-findtypesarrayex) · [한국어](KO-UO-Commands-08#entry-api-uo-findtypesarrayex)

<a name="entry-api-uo-findtypesarrayex-uofindtypesarrayex"></a>
## UO.FindTypesArrayEx

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-findtypesarrayex-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.FindTypesArrayEx(object? objTypes, object? colors, object? containers, object? inSub);
```

1 回の走査で、さまざまなグラフィック、色、コンテナを検索し、見つかったもの ID を返します。完全なリストは GetFoundItems を介して読み取られます。

<a name="entry-api-uo-findtypesarrayex-引数"></a>
### 引数

- `objTypes` - グラフィック/body、serial アイテムではありません。 0..65534 - 特定のグラフィックス。 -1 または 0xFFFF - 任意。このクライアントの他のネガティブな int もフィルターを削除します。
- `colors` — アイテムの数ではなく色相。 0 - 塗装されていないオブジェクト。 -1 または 0xFFFF - 任意の hue。他のネガintもカラーフィルターを取り外します。
- `containers` - グランド: UO.Ground()、0、-1、0xFFFFFFFF または文字列 ground。バックパック: 紐 backpack またはその serial。 10 進数/16 進数 serial および名前 AddObject が受け入れられます。 my は、装備や付属のバッグを含むキャラクターのインベントリ全体を選択します。不明な名前を使用するとスクリプト エラーが発生します。結果の serial を確認します。明示的な 0 はグランドを選択します。 ground/backpack という名前は、コマンド ファミリによって異なる数値指定よりも明確です。
- `inSub` - 必須 true/false (1/0)。 false - 特定のコンテナの直接の内容。 true – ネストされたバッグもロードされました。地球にとって、再帰は何も変わりません。 my はすでにすべてのキャラクターのインベントリを選択しています。

<a name="entry-api-uo-findtypesarrayex-戻り値"></a>
### 戻り値

int: serial ローカル走査順序で最初に一致します。一致するものがない場合は、0。 graphic、カウント、配列、またはbool ではありません。結果 == true または結果 == 1 ではなく、結果 != 0 を確認してください。スタックは 1 つのオブジェクトとみなされます。モバイル - 1 つのオブジェクトと 1 つのユニット。順序は近さを意味するものではなく、検索間で保証されません。

<a name="entry-api-uo-findtypesarrayex-動作"></a>
### 動作

- 配列が渡されます。単一の値も 1 つの要素の配列として扱われます。変数値[1]を宣言すると、インデックス0と1が作成され、それぞれを埋めます。タイプと色は独立したオプションであり、インデックスによるペアではありません。任意の位置の「任意の」マスク、またはタイプ/色の空の配列は、このフィルタを削除します。コンテナの空の配列がキャラクターのインベントリを選択します。コンテナの繰り返しや交差は ID と重複しません。
- 4 つの位置引数がすべて必要です。オプションの引数はありません。
- Earth はこのスクリプトの FindDistance と FindVertical を使用し、self を除外し、適切なアイテムとモバイルを含めます。特定のコンテナ内の検索には、これらの距離/高さの制限は適用されません。どちらの場合も、Ignore と破壊されたオブジェクトは除外されます。
- バイパスの前に、FindItem、FindCount、FindFullQuantity、GetFoundItems はクリアされます。次に、それらはこの検索に関連付けられます。空の検索では、ゼロと空の配列が残ります。 FindFullQuantityは、モバイルの場合、アイテムの最大(1、金額)を1までにまとめます。 FindQuantity は現在の数量 FindItem を読み取ります。別の検索後も前のリストが必要な場合は、GetFoundItems を保存します。
- Bridge はロードされたアイテムを 1 回通過し、陸地が選択されている場合は Mobile を通過します。タイプ、色、および少なくとも 1 つのコンテナが一致する必要があります。複数の条件を満たしている場合でも、1 つのオブジェクトは 1 回としてカウントされます。組み合わせごとに世界を完全に横断することを繰り返すことはありません。
- クライアントが受信したデータのみが読み取られます。コンテナが開かず、マップセルがロードされず、転送も行われません。結果が空であっても、サーバー上のチェストが空であることは証明されません。アクティブなリンクが必要な場合は、Connected を確認してください。検索自体がローカル状態を読み取ります。
- 最初のローカル一致はここに保存されます。不明な名前では検索がバックパックに切り替わりません。 Ground は 0 も受け入れます。あなたのFindDistanceデフォルト18、最大255。以上がこのお客様の特徴です。

<a name="entry-api-uo-findtypesarrayex-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-findtypesarrayex-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.FindTypesArrayEx(new[] { 0x0EED }, new[] { -1 }, new[] { "backpack" }, false);
UO.Print("FindTypesArrayEx: " + Convert.ToString(result));
```

<a name="entry-api-uo-findtypesarrayex-1地上の-2-つのグラフ---直接スクリプト"></a>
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

<a name="entry-api-uo-findtypesarrayex-2バックパックと地面の金---スクリプト機能"></a>
#### 2。バックパックと地面の金 - スクリプト機能

**引数と実行の流れ：**

- タイプ - ゴールドのみ。色 - 任意の hue。コンテナ - backpack と陸地。 true にはネストされたバッグが含まれます。両方の領域のオブジェクト/スタックとユニットが出力され、各オブジェクトは 1 回カウントされます。

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-findtypesarrayex-3結果リストを含む完全な関数---スクリプト-クラス"></a>
#### 3。結果リストを含む完全な関数 - スクリプト クラス

**引数と実行の流れ：**

- SearchTypesIn(container,firstType,secondType) は Array<int> を返しますが、組み込みコマンドは単一の int ID を返します。上記の完全な関数は配列を埋め、再帰的に検索し、すぐに GetFoundItems をコピーします。 Mainは格納されているIDをそれぞれ確認して出力します。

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-findtypesarrayex-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-findtypesarrayex-uofindtypesarrayexobjtypes-colors-containers-insub--uofindtypesarrayexanyanyanyany"></a>
#### `UO.FindTypesArrayEx(objTypes, colors, containers, inSub)` — `UO.FindTypesArrayEx(Any,Any,Any,Any)`

**引数:** `objTypes` (Any), `colors` (Any), `containers` (Any), `inSub` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-5#helper-5cc810478c26d940).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindTypes`](JA-Runtime-Helpers-3#helper-3e7af55ca025133f): `bridge.FindTypes(arguments[0].Kind == InjectionValueKind.Array ? arguments[0].Array.Select(ResolveType).ToArray() : new[] { ResolveType(arguments[0]) }, ArrayArg(1), searchContainers.Select(ConvertClientSearchContainer).ToArray(), Arg(3) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](JA-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "findtypesarrayex":

                    InjectionValue[] searchContainers = arguments[2].Kind == InjectionValueKind.Array

                        ? arguments[2].Array : new[] { arguments[2] };

                    return new InjectionValue(bridge.FindTypes(arguments[0].Kind == InjectionValueKind.Array

                        ? arguments[0].Array.Select(ResolveType).ToArray() : new[] { ResolveType(arguments[0]) }, ArrayArg(1),

                        searchContainers.Select(ConvertClientSearchContainer).ToArray(), Arg(3) != 0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-findvertical"></a>

[Українська](UO-Commands-09#entry-api-uo-findvertical) · [Русский](RU-UO-Commands-09#entry-api-uo-findvertical) · [English](EN-UO-Commands-07#entry-api-uo-findvertical) · [Deutsch](DE-UO-Commands-08#entry-api-uo-findvertical) · [Français](FR-UO-Commands-08#entry-api-uo-findvertical) · [Italiano](IT-UO-Commands-08#entry-api-uo-findvertical) · [Español](ES-UO-Commands-08#entry-api-uo-findvertical) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-findvertical) · [日本語](JA-UO-Commands-08#entry-api-uo-findvertical) · [한국어](KO-UO-Commands-08#entry-api-uo-findvertical)

<a name="entry-api-uo-findvertical-uofindvertical"></a>
## UO.FindVertical

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-findvertical-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.FindVertical();
void UO.FindVertical(object? value);
```

デフォルトの検索で許可される高低差を読み取るか変更します。

<a name="entry-api-uo-findvertical-引数"></a>
### 引数

- `value` - オプションのint。引数なし - 読み取り;値 — 設定。値は 0..120 の範囲に制限されます。マイナスはノーリミットではなく0になります。新しいランタイム: 2;復元された状態には異なる値が含まれる場合があります。小数はゼロに切り捨てられます。数値文字列 double/0x も使用できます。暗黙的な変換を回避するには、int を使用します。

<a name="entry-api-uo-findvertical-戻り値"></a>
### 戻り値

引数なし: int - 現在の制限 (ワールド単位の差 Z)、ID、オブジェクトの数、または bool が見つかりません。 0 は失敗ではなくゼロ限界を意味します。値あり: void - 値なし。これはtrue/false や古い設定ではありません。インストールしたら、FindVertical() を読み取って、保存されている値を確認します。

<a name="entry-api-uo-findvertical-動作"></a>
### 動作

- 高さ: abs(object.Z - player.Z)、両方向、境界線を含む。 0 には、同じ Z のみが適しています。これは階数や水平マスの数ではありません。
- 設定は現在のスクリプトのランタイムに保存されます。そのプロシージャでは単一の値が使用されます。独立したランタイムには個別の設定があります。読み取りと書き込みでは、検索、FindItem/FindCount/GetFoundItems のクリア、パケットの送信、キャラクターの移動、または遠くのオブジェクトのロードはトリガーされません。
- FindTypeEx と FindTypesArrayEx は、地上で探索するときにこれらの制限を使用しますが、コンテナ内では使用しません。残りのフィルターは、type、hue、Ignore、およびロードされたオブジェクトの存在です。 FindAtCoord は両方の制限を無視します。拡張コマンドでは、明示的な距離/maxZ で設定をオーバーライドできます。このようなパラメータの -1 は、設定自体を -1 に設定するのではなく、設定を取得することを意味します。 FindList はコンテナを検索するときに Z もフィルタリングします。指定されたコンテナ例外は適用されません。
- 一時的に検索する前に、値を保存して、Finally に戻します。インストールは自動的にはキャンセルされません。最後に、正常に完了し、スクリプト エラーが捕捉された場合に動作します。非常停止をクリーニング機構として使用することはできません。

<a name="entry-api-uo-findvertical-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-findvertical-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.FindVertical();
UO.Print("FindVertical: " + Convert.ToString(result));
```

<a name="entry-api-uo-findvertical-1読み取り設定および範囲制限---直接スクリプト"></a>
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

<a name="entry-api-uo-findvertical-2-temporary-ground-search---script-function"></a>
#### 2。 Temporary Ground Search - Script Function

**引数と実行の流れ：**

- 前に呼び出しコードの設定を保存します。 10 は FindVertical のみを変更します。 2 番目の制限は変わりません。 0x0EED - ゴールドグラフィック、-1 - 任意の hue、Container=-1 - ワールド、false - コンテナ再帰なし。 ID - 1 serial; != 0 は空き状況を確認します。 FindCount はオブジェクト/スタック全体をカウントします。最後に、結果のリストではなく、設定を復元します。

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-findvertical-3フル機能-countgroundinrange---スクリプトクラス"></a>
#### 3。フル機能 CountGroundInRange - スクリプトクラス

**引数と実行の流れ：**

- CountGroundInRange(graphic, 半径, 高さ) は両方の制限を保存し、半径=5 と高さ=10 を設定し、graphic=0x0EED を探して、FindCount() を返します。スタックは 1 つのオブジェクトとみなされます。完全な関数は Main の後に与えられます。最終的には、リターンで終了する場合でも両方の制限を復元します。検索結果は引き続き利用可能です。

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-findvertical-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-findvertical-uofindvertical--uofindvertical"></a>
#### `UO.FindVertical()` — `UO.FindVertical()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-C#helper-c8671ba0e30df4a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindVertical`](JA-Runtime-Helpers-8#helper-8a6e36f69d4d46ac): `bridge.SetFindVertical(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](JA-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "findvertical":

                    if (arguments.Length > 0) { bridge.SetFindVertical(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetFindVertical());
```

<a name="entry-api-uo-findvertical-uofindverticalvalue--uofindverticalany"></a>
#### `UO.FindVertical(value)` — `UO.FindVertical(Any)`

**引数:** `value` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-C#helper-c8671ba0e30df4a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindVertical`](JA-Runtime-Helpers-8#helper-8a6e36f69d4d46ac): `bridge.SetFindVertical(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](JA-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "findvertical":

                    if (arguments.Length > 0) { bridge.SetFindVertical(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetFindVertical());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-fireresist"></a>

[Українська](UO-Commands-09#entry-api-uo-fireresist) · [Русский](RU-UO-Commands-09#entry-api-uo-fireresist) · [English](EN-UO-Commands-07#entry-api-uo-fireresist) · [Deutsch](DE-UO-Commands-08#entry-api-uo-fireresist) · [Français](FR-UO-Commands-08#entry-api-uo-fireresist) · [Italiano](IT-UO-Commands-08#entry-api-uo-fireresist) · [Español](ES-UO-Commands-08#entry-api-uo-fireresist) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-fireresist) · [日本語](JA-UO-Commands-08#entry-api-uo-fireresist) · [한국어](KO-UO-Commands-08#entry-api-uo-fireresist)

<a name="entry-api-uo-fireresist-uofireresist"></a>
## UO.FireResist

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-fireresist-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.FireResist();
```

現在のキャラクターの抵抗フィールド (火) を読み取ります。

<a name="entry-api-uo-fireresist-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-fireresist-戻り値"></a>
### 戻り値

int は、クライアント モデルの署名付きステータス値 -32768..32767 です。負の値は保持されます。 0 は、実際のレジスタンス、データの欠如、プレーヤーの紛失/破壊である可能性があります。 GetResist は、不明なセレクターに対して 0 も与えます。 bool、ID、スキルや耐性の制限ではありません。 1 は成功ではなく、1 ポイントを意味します。

<a name="entry-api-uo-fireresist-動作"></a>
### 動作

- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- 現在の Player が存在し、破棄されていない場合、ゲーム スレッドの読み取りには Player.FireResistance がかかります。それ以外の場合は、0。装備はソートされず、ボーナスは再計算されず、ステータスは要求されず、更新を待つこともありません。現在のゴーストは破壊されたプレイヤーと同等ではありません。
- 要素フィールドは拡張 CharacterStatus (0x11)、type >= 4 になります。コマンド自体はサーバー エポックをチェックしません。これらのフィールドのないコンパクト/古いステータスは、以前のキャッシュを残します。新しいプレーヤーは最初は 0 です。毒耐性は Poisoned フラグではありません。また、これは Resisting Spells スキルでもありません。
- CharacterStatus は、名前、健康状態、自身の特性を変更する前に必要な本体をチェックし、各抵抗ワードを符号付き Int16 に変換します。トリミングされた必須ボディは以前のデータを変更しません。オプションの末尾 type 6 も同じルールを保持します。抵抗コマンドはそこから最大制限を読み取りません。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。
- これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。 C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-fireresist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-fireresist-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.FireResist();
UO.Print("FireResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-fireresist-1保存された値を印刷---直接スクリプト"></a>
#### 1。保存された値を印刷 - 直接スクリプト

**引数と実行の流れ：**

- value には 1 回の呼び出しの結果が格納されます。 Convert.ToString はログの数値をフォーマットします。議論はありません。自分の文字を読み取ることができます。

```csharp
var value = UO.FireResist();
UO.Print("FireResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-fireresist-2-2-つの画像を比較---スクリプト関数"></a>
#### 2。 2 つの画像を比較 - スクリプト関数

**引数と実行の流れ：**

- 前後の間には UO.Wait(500) ミリ秒があります。差がマイナスになることもあります。中間更新が失われる可能性があります。一時停止は例を指しており、遅延 API ではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.FireResist();
    await Delay(500);
    var after = UO.FireResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-fireresist-3完全な最小抵抗テスト関数---スクリプト-クラス"></a>
#### 3。完全な最小抵抗テスト関数 - スクリプト クラス

**引数と実行の流れ：**

- minimum=50 は要件の一例であり、クライアントの制限ではありません。 ResistanceAtLeast は、見つからないプレーヤーを拒否し、値を 1 つ読み取り、値 >= 最小値の場合は bool: true または false を返します。抵抗自体はboolではありません。関数は以下で完全に宣言されています。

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.FireResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-fireresist-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-fireresist-uofireresist--uofireresist"></a>
#### `UO.FireResist()` — `UO.FireResist()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-F#helper-f10bb012b7c803ed).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](JA-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): `bridge.FireResistance`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "fireresist": return new InjectionValue(bridge.FireResistance);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-flying"></a>

[Українська](UO-Commands-09#entry-api-uo-flying) · [Русский](RU-UO-Commands-09#entry-api-uo-flying) · [English](EN-UO-Commands-07#entry-api-uo-flying) · [Deutsch](DE-UO-Commands-08#entry-api-uo-flying) · [Français](FR-UO-Commands-08#entry-api-uo-flying) · [Italiano](IT-UO-Commands-08#entry-api-uo-flying) · [Español](ES-UO-Commands-08#entry-api-uo-flying) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-flying) · [日本語](JA-UO-Commands-08#entry-api-uo-flying) · [한국어](KO-UO-Commands-08#entry-api-uo-flying)

<a name="entry-api-uo-flying-uoflying"></a>
## UO.Flying

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-flying-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Flying();
int UO.Flying(object? id);
```

キャラクターが現在飛行しているかどうかを確認します。これは通常、Gargoyle で必要です。たとえば、ルートを開始する前、またはフライトの有効化をリクエストする前です。 「私のキャラクターは今飛んでいますか?」という質問に答えます。議論なしで。このコマンドは状態を読み取るだけであり、キャラクターの飛行、着陸、移動を可能にするものではありません。

<a name="entry-api-uo-flying-引数"></a>
### 引数

- `id` - オプションの serial 文字: 数値、16 進文字列、self、lasttarget、または UO.AddObject によって保存された名前。引数がなければ、あなたのキャラクターが使用されます。これは特定の mobile の ID であり、graphic/type ではなく、Z の座標でもありません。不明な名前、欠落/削除された mobile、またはアイテムが 0 を示します。

<a name="entry-api-uo-flying-戻り値"></a>
### 戻り値

数値フラグ int: 1 (条件が満たされた)、0 (条件が満たされていない)。これは数値フラグです: C# チェック結果 != 0 または結果 == 0 。 int と true/false の直接比較、および if (結果) は許可されません。 1 - mobile には IsFlying があり、0 にはフラグがないか、mobile がありません。高度Z 自体は飛行を意味しません。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="entry-api-uo-flying-動作"></a>
### 動作

- メインのゲーム アプリケーションはガーゴイルの飛行です。ただし、ゲッターは競合をチェックしません。このクライアントでは、プロトコル バージョン 7.0.0.0 以降の mobile から 0x04 ビットを読み取ります。古いプロトコルでは、0 が返されます。屋根の上に立ったり、高いZ、翼のアニメーション、またはガーゴイルレース自体は飛行可能であることの証明にはなりません。
- 状態を変更するための別の UO.ToggleFly() があります。これは、「オン」コマンドではなくスイッチ要求を送信します。すでに飛行している場合は、着陸を要求する再度の呼び出しが行われます。サーバーに障害が発生する可能性があります。プロンプトが表示されたら、少し待ってから Flying をもう一度読んでください。 falseはキャラクター/データが無くても可能ですので、アクションをプレイする前にConnectedを確認してください。
- ローカル モデルを読み取ります。ターゲットを開いたり、ステータスを要求したり、フラグを変更したり、パケットを送信したりしません。破壊されたオブジェクトは、エントリが辞書から削除される前であっても、紛失したものとみなされます。
- 結果は別の読み物になります。 Exists と次の挑戦の間に世界は変わるかもしれません。複数のクエリはアトミック スナップショットを形成しません。

<a name="entry-api-uo-flying-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-flying-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Flying();
UO.Print("Flying: " + Convert.ToString(result));
```

<a name="entry-api-uo-flying-1次のスクリプトステップの前にモードをチェック---直接スクリプト"></a>
#### 1。次のスクリプトステップの前にモードをチェック - 直接スクリプト

**引数と実行の流れ：**

- 空の括弧はselfを示します。 true は 1 に等しく、false は 0 に等しい。 UO.Flying() { ... } が許容される場合。この例では何も切り替えません。

```csharp
var active = UO.Flying();
if (Truth(Truth(active) == true))
{
    UO.Print("Flying mode active");
}
else
{
    UO.Print("Ground mode or character data unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-flying-2以前に選択した文字を確認する---スクリプト機能"></a>
#### 2。以前に選択した文字を確認する - スクリプト機能

**引数と実行の流れ：**

- ReadState(obj) は serial/alias を受け取り、状態を返します。完全な定義は以下のとおりです。オブジェクトの不在は読み取り前に処理されます。他の人のキャラクターも、クライアントがすでに受信したデータと照合してチェックされます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(target != 0) && Truth(UO.Exists(target)))
    {
        if (Truth(ReadState(target)))
        {
            UO.AddObject("flying_mobile", target);
        }
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    if (!(Truth(UO.Exists(obj))))
    {
        return false;
    }

    return UO.Flying(obj);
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

<a name="entry-api-uo-flying-3一度フライトをリクエストして結果を待つ---シナリオクラス"></a>
#### 3。一度フライトをリクエストして結果を待つ - シナリオクラス

**引数と実行の流れ：**

- この例は、飛行をサポートするサーバー上の Gargoyle の場合です。 EnsureFlight(timeoutMs) ​​は、飛行が観察された場合は 1/true を返し、そうでない場合は 0/false を返します。 2000 — ミリ秒単位の待機制限。 50 ミリ秒ごとにチェックします。すでに飛行している場合、ToggleFly は呼び出されません。最大 1 つのリクエストが送信され、その後、応答ステータスがチェックされます。スクリプトの一時停止/スケジューラの遅延により、リアルタイム時間が増加する可能性があります。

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
        if (Truth(await EnsureFlight(2000)))
        {
            UO.Print("Flight confirmed; ready for the next stage");
        }
        else
        {
            UO.Print("Flight not confirmed; route was not started");
        }

        return null;
    }

    async Task<dynamic> EnsureFlight(dynamic timeoutMs)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        if (Truth(UO.Flying()))
        {
            return true;
        }

        UO.ToggleFly();
        var waited = 0;
        while (Truth(waited < timeoutMs))
        {
            if (!(Truth(UO.Connected())))
            {
                return false;
            }

            if (Truth(UO.Flying()))
            {
                return true;
            }

            await Delay(50);
            waited += 50;
        }

        return UO.Flying();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-flying-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-flying-uoflying--uoflying"></a>
#### `UO.Flying()` — `UO.Flying()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Flying`](JA-Runtime-Helpers-B#helper-ba1d4031a6773bc6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](JA-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Flying() => bridge.Flying(bridge.Self);
```

<a name="entry-api-uo-flying-uoflyingid--uoflyingany"></a>
#### `UO.Flying(id)` — `UO.Flying(Any)`

**引数:** `id` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Flying`](JA-Runtime-Helpers-E#helper-e6eaa8d95ceee015).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](JA-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Flying(InjectionValue id) => bridge.Flying(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


