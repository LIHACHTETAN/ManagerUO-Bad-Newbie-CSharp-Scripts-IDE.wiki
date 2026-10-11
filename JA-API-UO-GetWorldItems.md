[Українська](API-UO-GetWorldItems) · [Русский](RU-API-UO-GetWorldItems) · [English](EN-API-UO-GetWorldItems) · [Deutsch](DE-API-UO-GetWorldItems) · [Français](FR-API-UO-GetWorldItems) · [Italiano](IT-API-UO-GetWorldItems) · [Español](ES-API-UO-GetWorldItems) · [繁體中文](ZH-TW-API-UO-GetWorldItems) · [日本語](JA-API-UO-GetWorldItems) · [한국어](KO-API-UO-GetWorldItems)

# UO.GetWorldItems

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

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

## 引数

- `type` - フィルタリングされた形式の最初の引数: graphic/type、-1 または 0xFFFF - 任意。ここはserialではありません。すべての引数を指定しない場合は、フィルタリングのない別のフォームが使用されます。
- `color` - 色相;デフォルト - 1、任意の色。 0xFFFF は、任意の hue も受け入れます。
- `distance` — X/Y に沿ったセルの半径。負の値または不在の場合は FindDistance を使用します。 0 は同じセルを意味します。コンテナの場合、内部の X/Y ではなく、コンテナまでの距離がチェックされます。
- `container` - デフォルトはグランドです。 ground、数値0/1 とその弦はグラウンドされています。 backpack、my、および数値 -1 はバックパックの直接の内容です。コンテナのシリアル/16 進文字列/エイリアス - その直接の内容。 self は、親が文字である項目を選択します。未知の名前と行方不明のバックパックは、土地ではなく空の配列を与えます。
- `nearest` — デフォルトの false。 true は距離で並べ替え、次に数値で並べ替えます serial。 1 つのコンテナーの場合、すべての結果の距離は同じです。
- `maxZ` — self に対する許容高さの差。負の値または不在の場合は FindVertical を使用します。 0 には同じ高さが必要です。コンテナでは、コンテナ自体の高さが考慮されます。

## 戻り値

配列<int> - type、座標、または量ではなく、serial/ID 項目。一致するものがない空の配列。 GetWorldItems() は、Ignore/range/height を指定せずに、コンテナの外にロードされたすべてのアイテムを返します。 GetWorldItems(type,...) は、リストされたフィルターと Ignore を使用します。 NPC/選手はどのフォームにも含まれません。

## 動作

- クライアントによって既にダウンロードされているデータが読み込まれます。このコマンドは、コンテナを開いたり、アイテムを移動したり、サーバー全体からオブジェクトをダウンロードしたりしません。
- 配列 - 0 から始まるインデックスを持つ配列。 varに保存し、アクセスする前にArrayLengthを確認してください。スナップショットを作成した後、要素がワールドから消える可能性があります。アクションを実行する前に、Exists(serial) を確認してください。
- 写真FindItem/FindCount/GetFoundItemsは変わりません。チームは容器を開けたり、封入された袋を調べたりすることはありません。
- 制限を無効にするには、-1 だけでは十分ではありません。これは現在の設定の選択であり、無限の半径ではありません。希望する非負の距離/maxZ を指定するか、読み込まれたすべての土地アイテムに対して引数なしのフォームを使用します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。ロードされたすべての土地アイテムを数える - 直接スクリプト

**引数と実行の流れ：**

- パラメーターなし: フィルターのない特別なフォーム。
- 結果は、すべてのマップまたはサーバー アイテムを意味するわけではありません。 Ignore はここでは適用されません。

```csharp
var items = UO.GetWorldItems();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2。目的のタイプと色の最も近いスタックを見つける - スクリプト関数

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

### 3。バックパックの直接の内容をカウントする - スクリプトクラス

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
