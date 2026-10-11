[Українська](API-UO-GetContent) · [Русский](RU-API-UO-GetContent) · [English](EN-API-UO-GetContent) · [Deutsch](DE-API-UO-GetContent) · [Français](FR-API-UO-GetContent) · [Italiano](IT-API-UO-GetContent) · [Español](ES-API-UO-GetContent) · [繁體中文](ZH-TW-API-UO-GetContent) · [日本語](JA-API-UO-GetContent) · [한국어](KO-API-UO-GetContent)

# UO.GetContent

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetContent(object? arg0);
```

コンテナまたは地上に積まれているアイテムの内容を直接読み取ります。

## 引数

- `ID` — 特定のオブジェクトのシリアル/ID: int、10 進数/16 進数の文字列、またはセットエイリアス self、backpack、lasttarget、lastobject または名前 AddObject。これはgraphic/typeではありません。 my/backpack 行はバックパックを選択します。明示的な 0、「0」、または「ground」のみが土地を選択します。不明なエイリアス、バックパックの欠落、負の ID、または不適切な値の型の場合は、空の配列になります。

## 戻り値

各直接の子の配列<int> - serial。 ground/0 - コンテナ外のアイテム。通常のグランド マーク 0 と 0xFFFFFFFF の両方が考慮されます。エントリがない場合は、空の配列が返されます。リストには type ではなく ID が含まれており、レイヤーも含まれていません。

## 動作

- クライアントによって既にダウンロードされているデータが読み込まれます。このコマンドは、コンテナを開いたり、アイテムを移動したり、サーバー全体からオブジェクトをダウンロードしたりしません。
- 配列 - 0 から始まるインデックスを持つ配列。 varに保存し、アクセスする前にArrayLengthを確認してください。スナップショットを作成した後、要素がワールドから消える可能性があります。アクションを実行する前に、Exists(serial) を確認してください。
- ネストされたバッグの再帰的走査、距離ソート、Ignore または FindDistance/FindVertical フィルターはありません。通常の FindType スナップショットは変更されません。
- 未開封のチェストは空であるように見える場合があります。受信したデータがないことは、サーバーが空であることを証明するものではありません。まず開いたコンテナを使用し、中身が入るまで待ちます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。リスト サイズの取得 - 直接スクリプト

**引数と実行の流れ：**

- ID="backpack" - 現在のキャラクターのバックパック、直接ネストされたアイテムのみ。
- 長さ - レコード数/ID。これはスタック内の Amount の量ではありません。空のリストは 0 を与えます。

```csharp
var items = UO.GetContent("backpack");
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2。見つかったすべてのIDをトラバース - スクリプト関数

**引数と実行の流れ：**

- ID="backpack" - 現在のキャラクターのバックパック、直接ネストされたアイテムのみ。
- items[i] — 数値 serial。 16 進数は出力のみに使用されます。ループは最後のインデックスにはアクセスしません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetContent("backpack");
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

### 3。読み取る前に最初のレコードを確認する - スクリプト クラス

**引数と実行の流れ：**

- ID="backpack" - 現在のキャラクターのバックパック、直接ネストされたアイテムのみ。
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
        var items = UO.GetContent("backpack");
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

### 4。ダウンロードされたすべての土地アイテムを取得 - 直接スクリプト

**引数と実行の流れ：**

- ID="ground" は明示的にグランドを選択します。 NPC/プレイヤーはこのリストには含まれていません。
- ここでの検索範囲はFindDistanceに限定されません。フィルターtype と距離には、GetWorldItems(type,色,距離)があります。

```csharp
var groundItems = UO.GetContent("ground");
UO.Print(Convert.ToString(ArrayLength(groundItems)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```
