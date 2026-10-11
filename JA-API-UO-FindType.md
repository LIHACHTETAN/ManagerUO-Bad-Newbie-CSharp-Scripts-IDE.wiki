[Українська](API-UO-FindType) · [Русский](RU-API-UO-FindType) · [English](EN-API-UO-FindType) · [Deutsch](DE-API-UO-FindType) · [Français](FR-API-UO-FindType) · [Italiano](IT-API-UO-FindType) · [Español](ES-API-UO-FindType) · [繁體中文](ZH-TW-API-UO-FindType) · [日本語](JA-API-UO-FindType) · [한국어](KO-API-UO-FindType)

# UO.FindType

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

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

## 引数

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

## 戻り値

string: たとえば、「0x40001234」。何も見つからない場合は - ""。結果を空の文字列と比較して確認します。見つかったオブジェクトの数やオブジェクトまでのステップ数と混同しないでください。

## 動作

- 1–14 引数を持つフォームがありますが、これはパラメータが任意に省略された 1 つの長い署名ではありません。正確な構文行を選択します。引数は位置的に渡されます。
- フォーム 1–5 は通常の検索を使用し、結果のリスト FindItem/FindCount/ を更新します。フォーム 6–14 の場合は、返された文字列を直接使用します。文字フィルタリングは別の方法で行われ、これらの共有値の更新は保証されません。
- 短い形式の場合、デフォルトでは、再帰なしで、ワールド、任意の色、距離 FindDistance が検索されます。文字列「my」は、サブコンテナを備えたバックパックを表す特別な短縮形です。
- 引数が 6 つの形式では、まず一致する文字を探します。悪名フィルターと適切なキャラクターが存在しない場合でも、オブジェクトの検索は可能です。フォーム 7–14 は、解決された候補を結合し、追加のフィルターを適用します。
- 引数の数が 5 つから 6 つになったことは特に重要です。再帰的引数は悪評に置き換えられ、最も近い引数が 6 番目の引数になります。位置 5 の値 1 は、再帰的走査ではなく、無害であることを意味します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。バックパックのトップレベルでゴールドを見つけ、結果の不足を処理します - 直接スクリプト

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

### 2。ロードされたバックパックバッグ内のアイテムを再帰的に検索 - スクリプト機能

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

### 3。 2 つの評判のいずれかに最も近いキャラクターを見つける - シナリオ クラス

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

### 4。 14 個のパラメータすべて: 適切な名前を持つライブ表示Mob - 直接スクリプト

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

### 5。バックパック検索の短縮形 - スクリプト機能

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
