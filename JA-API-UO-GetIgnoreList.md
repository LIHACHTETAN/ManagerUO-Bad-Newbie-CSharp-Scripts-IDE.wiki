[Українська](API-UO-GetIgnoreList) · [Русский](RU-API-UO-GetIgnoreList) · [English](EN-API-UO-GetIgnoreList) · [Deutsch](DE-API-UO-GetIgnoreList) · [Français](FR-API-UO-GetIgnoreList) · [Italiano](IT-API-UO-GetIgnoreList) · [Español](ES-API-UO-GetIgnoreList) · [繁體中文](ZH-TW-API-UO-GetIgnoreList) · [日本語](JA-API-UO-GetIgnoreList) · [한국어](KO-API-UO-GetIgnoreList)

# UO.GetIgnoreList

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetIgnoreList();
```

Ignore を介して serial フィルターに追加された特定の ID を表示します。どのアイテムがすでに処理され、再検索から除外されているかを確認するのに役立ちます。 AddIgnoreList の名前付きルール type/hue は、この配列には含まれません。

## 引数

パラメータはありません。

## 戻り値

Ignore リストの配列<int> - serial を数値 ID の昇順で並べます。リストが空の場合は空の配列。 ID はもうこの世に存在しないかもしれません。これらは検索ルールであり、表示される項目のリストではありません。

## 動作

- クライアントによって既にダウンロードされているデータが読み込まれます。このコマンドは、コンテナを開いたり、アイテムを移動したり、サーバー全体からオブジェクトをダウンロードしたりしません。
- 配列 - 0 から始まるインデックスを持つ配列。 varに保存し、アクセスする前にArrayLengthを確認してください。スナップショットを作成した後、要素がワールドから消える可能性があります。アクションを実行する前に、Exists(serial) を確認してください。
- クライアントでは、このセットはプロファイル スクリプトの一般的な状態に属します。配列はコピーです。IgnoreOff(serial) は 1 つの例外をクリアし、IgnoreReset はすべての serial をクリアします。選択したルール type/hue は無効になりません。 SelectIgnoreList、DeleteIgnoreList、または ClearIgnoreList が必要です。引数のない GetContent/GetEquipment および GetWorldItems は、このフィルター自体を適用しません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。リスト サイズの取得 - 直接スクリプト

**引数と実行の流れ：**

- パラメータはありません。明らかな serial 例外のスナップショットが読み取られます。空の配列は、名前付きルール type/hue が欠落していることを意味するものではありません。
- 長さ - レコード数/ID。これはスタック内の Amount の量ではありません。空のリストは 0 を与えます。

```csharp
var items = UO.GetIgnoreList();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2。見つかったすべてのIDをトラバース - スクリプト関数

**引数と実行の流れ：**

- パラメータはありません。明らかな serial 例外のスナップショットが読み取られます。空の配列は、名前付きルール type/hue が欠落していることを意味するものではありません。
- items[i] — 数値 serial。 16 進数は出力のみに使用されます。ループは最後のインデックスにはアクセスしません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetIgnoreList();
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

- パラメータはありません。明らかな serial 例外のスナップショットが読み取られます。空の配列は、名前付きルール type/hue が欠落していることを意味するものではありません。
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
        var items = UO.GetIgnoreList();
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
