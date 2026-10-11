[Українська](API-UO-GetTileName) · [Русский](RU-API-UO-GetTileName) · [English](EN-API-UO-GetTileName) · [Deutsch](DE-API-UO-GetTileName) · [Français](FR-API-UO-GetTileName) · [Italiano](IT-API-UO-GetTileName) · [Español](ES-API-UO-GetTileName) · [繁體中文](ZH-TW-API-UO-GetTileName) · [日本語](JA-API-UO-GetTileName) · [한국어](KO-API-UO-GetTileName)

# UO.GetTileName

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
string UO.GetTileName(object? arg0, object? arg1);
```

tiledata エントリから名前 graphic を読み取ります。

## 引数

- `group` - 0 - 土地テーブル。 1 — 静的graphic のテーブル。実装では、null 以外のグループはすべて 2 番目のテーブルであると見なされます。 0 または 1 を使用してください。
- `tileId` — タイルデータ内のグラフィック/type エントリ。通常は整数 0…65535。これはオブジェクトの serial やセル内の静的なインデックスではありません。

## 戻り値

string - ゲームのタイルデータ ファイルからの名前。空の文字列は、空の名前または無効な tileId を意味します。名前はゲーム リソースから取得され、インターフェイス言語 IDE に自動的に翻訳されません。これは、サーバーからの特定のアイテムの名前ではありません。

## 動作

- このコマンドは、参照エントリ graphic を読み取ります。世界座標は必要ありません。 group=0 と group=1 は、tileId が同じであっても、異なるテーブルを選択します。
- プロパティは、特定の項目の現在の状態からではなく、graphic データから読み取られます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。既知の静的 graphic のプロパティの読み取り - 直接スクリプト

**引数と実行の流れ：**

- group=1 は静的タイルデータを選択します。 tileId=0x0CCA - graphic ツリー。
- value には、「戻り値」セクションで説明されている結果が含まれます。その意味はserialとは一致しません。

```csharp
var value = UO.GetTileName(1, 0x0CCA);
if (Truth(value != ""))
{
    UO.Print(value);
}
else
{
    UO.Print("No tiledata name");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。見つかったアイテムのプロパティgraphicを読み取る - スクリプト関数

**引数と実行の流れ：**

- FindType は serial を返します。 GetType はそれを数値の graphic に変換します。
- group=1 は項目に使用されます。 tileId graphic ではアイテムではなく送信されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileName(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。キャラクターの下の地面のプロパティを読み取る - シナリオクラス

**引数と実行の流れ：**

- 最初の 2 つの引数 GetLandscapeTile は現在のワールド X/Y です。 3 番目は現在のマップです。
- land[0] には graphic ランドが含まれています。 group=0 は土地タイルデータを選択します。 GetTileLayer/GetTileHeight の場合、地面は 0 を与えます。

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
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileName(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
