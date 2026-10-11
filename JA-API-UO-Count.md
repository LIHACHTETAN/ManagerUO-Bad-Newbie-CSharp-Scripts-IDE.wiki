[Українська](API-UO-Count) · [Русский](RU-API-UO-Count) · [English](EN-API-UO-Count) · [Deutsch](DE-API-UO-Count) · [Français](FR-API-UO-Count) · [Italiano](IT-API-UO-Count) · [Español](ES-API-UO-Count) · [繁體中文](ZH-TW-API-UO-Count) · [日本語](JA-API-UO-Count) · [한국어](KO-API-UO-Count)

# UO.Count

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.Count(object? arg0);
int UO.Count(object? arg0, object? arg1);
int UO.Count(object? arg0, object? arg1, object? arg2);
```

検索を実行し、見つかったアイテムの単位を集計します。

## 引数

- `type` - serial ではなく、アイテムのグラフィック/type (例: 0x0EED)。 -1 または 0xFFFF - 任意の type。
- `ObjType` - serial ではなく、アイテムのグラフィック/type (例: 0x0EED)。 -1 または 0xFFFF - 任意の type。
- `color` — アイテムの色合い。 -1 または 0xFFFF - 任意の色。 Count(type) と CountGround(type) のデフォルトは 1 です。
- `Color` — アイテムの色合い。 -1 または 0xFFFF - 任意の色。 Count(type) と CountGround(type) のデフォルトは 1 です。
- `container` - Count(type,color,container): my または数値 -1 - ルート所有者が self であるすべてのアイテム (機器およびネストされたバッグを含む)。 backpack/serial — 指定されたコンテナーの内容は再帰的です。 UO.Ground()、明示的な 0/「0」、ground または 1 - 地上のアイテムとモバイル。 CountEx では、数字の -1 と 0xFFFFFFFF も地面を意味しますが、具体的な serial は直接の内容のみを意味します。 CountEx は backpack を受け取り、AddObject という名前を付けます。不明な名前によりスクリプト エラーが発生します。呼び出す前に、結果の serial を確認してください。明示的な null は、欠落しているコンテナではなく地面を選択します。
- `Container` - Count(type,color,container): my または数値 -1 - ルート所有者が self であるすべてのアイテム (機器およびネストされたバッグを含む)。 backpack/serial — 指定されたコンテナーの内容は再帰的です。 UO.Ground()、明示的な 0/「0」、ground または 1 - 地上のアイテムとモバイル。 CountEx では、数字の -1 と 0xFFFFFFFF も地面を意味しますが、具体的な serial は直接の内容のみを意味します。 CountEx は backpack を受け取り、AddObject という名前を付けます。不明な名前によりスクリプト エラーが発生します。呼び出す前に、結果の serial を確認してください。明示的な null は、欠落しているコンテナではなく地面を選択します。

## 戻り値

int — 見つかったアイテムの合計 max(1, Amount);すべてのモバイルに 1 が追加されます。 0 一致しません。これはスタックの数ではなく、ユニットの数です。 FindItem、FindCount、FindFullQuantity、GetFoundItems は同時に更新されます。

## 動作

- Count は、1 つまたは 2 つの引数を指定して、機器やネストされたバッグなど、self が所有するアイテムを検索します。 CountGround は常に土地を検索します。これには一致するモバイルも含まれますが、self は除外されます。
- Count(type,color,serial) はネストされたバッグをバイパスし、CountEx(type,color,serial) - 直接のコンテンツのみをバイパスします。制約 FindDistance/FindVertical が土地に適用されます。 Ignore は発見されたオブジェクトに適用されます。
- 結果は、すでに受信したコンテナの内容によって異なります。完全なインベントリを自動的に開くことも、サーバーへのリクエストもありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。ゴールド単位の計算 - 直接スクリプト

**引数と実行の流れ：**

- type=0x0EED、カラー=-1。エリア - バックパック;再帰性の差 Count/CountEx を考慮してください。
- 1000 ダストユニット = 1000 から 1 フィート、1 ではありません。

```csharp
var units = UO.Count(0x0EED, -1, "backpack");
UO.Print("Units: " + Convert.ToString(units));
```

### 2。単位とオブジェクト数を分けて表示 - スクリプト関数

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

### 3。十分な量がある場合にのみ続行 - シナリオ クラス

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
