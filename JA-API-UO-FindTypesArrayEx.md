[Українська](API-UO-FindTypesArrayEx) · [Русский](RU-API-UO-FindTypesArrayEx) · [English](EN-API-UO-FindTypesArrayEx) · [Deutsch](DE-API-UO-FindTypesArrayEx) · [Français](FR-API-UO-FindTypesArrayEx) · [Italiano](IT-API-UO-FindTypesArrayEx) · [Español](ES-API-UO-FindTypesArrayEx) · [繁體中文](ZH-TW-API-UO-FindTypesArrayEx) · [日本語](JA-API-UO-FindTypesArrayEx) · [한국어](KO-API-UO-FindTypesArrayEx)

# UO.FindTypesArrayEx

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.FindTypesArrayEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

1 回の走査で、さまざまなグラフィック、色、コンテナを検索し、見つかったもの ID を返します。完全なリストは GetFoundItems を介して読み取られます。

## 引数

- `ObjTypes` - グラフィック/body、serial アイテムではありません。 0..65534 - 特定のグラフィックス。 -1 または 0xFFFF - 任意。このクライアントの他のネガティブな int もフィルターを削除します。
- `Colors` — アイテムの数ではなく色相。 0 - 塗装されていないオブジェクト。 -1 または 0xFFFF - 任意の hue。他のネガintもカラーフィルターを取り外します。
- `Containers` - グランド: UO.Ground()、0、-1、0xFFFFFFFF または文字列 ground。バックパック: 紐 backpack またはその serial。 10 進数/16 進数 serial および名前 AddObject が受け入れられます。 my は、装備や付属のバッグを含むキャラクターのインベントリ全体を選択します。不明な名前を使用するとスクリプト エラーが発生します。結果の serial を確認します。明示的な 0 はグランドを選択します。 ground/backpack という名前は、コマンド ファミリによって異なる数値指定よりも明確です。
- `InSub` - 必須 true/false (1/0)。 false - 特定のコンテナの直接の内容。 true – ネストされたバッグもロードされました。地球にとって、再帰は何も変わりません。 my はすでにすべてのキャラクターのインベントリを選択しています。

## 戻り値

int: serial ローカル走査順序で最初に一致します。一致するものがない場合は、0。 graphic、カウント、配列、またはbool ではありません。結果 == true または結果 == 1 ではなく、結果 != 0 を確認してください。スタックは 1 つのオブジェクトとみなされます。モバイル - 1 つのオブジェクトと 1 つのユニット。順序は近さを意味するものではなく、検索間で保証されません。

## 動作

- 配列が渡されます。単一の値も 1 つの要素の配列として扱われます。変数値[1]を宣言すると、インデックス0と1が作成され、それぞれを埋めます。タイプと色は独立したオプションであり、インデックスによるペアではありません。任意の位置の「任意の」マスク、またはタイプ/色の空の配列は、このフィルタを削除します。コンテナの空の配列がキャラクターのインベントリを選択します。コンテナの繰り返しや交差は ID と重複しません。
- 4 つの位置引数がすべて必要です。オプションの引数はありません。
- Earth はこのスクリプトの FindDistance と FindVertical を使用し、self を除外し、適切なアイテムとモバイルを含めます。特定のコンテナ内の検索には、これらの距離/高さの制限は適用されません。どちらの場合も、Ignore と破壊されたオブジェクトは除外されます。
- バイパスの前に、FindItem、FindCount、FindFullQuantity、GetFoundItems はクリアされます。次に、それらはこの検索に関連付けられます。空の検索では、ゼロと空の配列が残ります。 FindFullQuantityは、モバイルの場合、アイテムの最大(1、金額)を1までにまとめます。 FindQuantity は現在の数量 FindItem を読み取ります。別の検索後も前のリストが必要な場合は、GetFoundItems を保存します。
- Bridge はロードされたアイテムを 1 回通過し、陸地が選択されている場合は Mobile を通過します。タイプ、色、および少なくとも 1 つのコンテナが一致する必要があります。複数の条件を満たしている場合でも、1 つのオブジェクトは 1 回としてカウントされます。組み合わせごとに世界を完全に横断することを繰り返すことはありません。
- クライアントが受信したデータのみが読み取られます。コンテナが開かず、マップセルがロードされず、転送も行われません。結果が空であっても、サーバー上のチェストが空であることは証明されません。アクティブなリンクが必要な場合は、Connected を確認してください。検索自体がローカル状態を読み取ります。
- 最初のローカル一致はここに保存されます。不明な名前では検索がバックパックに切り替わりません。 Ground は 0 も受け入れます。あなたのFindDistanceデフォルト18、最大255。以上がこのお客様の特徴です。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。地上の 2 つのグラフ - 直接スクリプト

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

### 2。バックパックと地面の金 - スクリプト機能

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

### 3。結果リストを含む完全な関数 - スクリプト クラス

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
