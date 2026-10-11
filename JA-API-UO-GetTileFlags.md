[Українська](API-UO-GetTileFlags) · [Русский](RU-API-UO-GetTileFlags) · [English](EN-API-UO-GetTileFlags) · [Deutsch](DE-API-UO-GetTileFlags) · [Français](FR-API-UO-GetTileFlags) · [Italiano](IT-API-UO-GetTileFlags) · [Español](ES-API-UO-GetTileFlags) · [繁體中文](ZH-TW-API-UO-GetTileFlags) · [日本語](JA-API-UO-GetTileFlags) · [한국어](KO-API-UO-GetTileFlags)

# UO.GetTileFlags

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetTileFlags(object? arg0, object? arg1);
```

プロパティ ビットマスク graphic をタイルデータ エントリから読み取ります。

## 引数

- `group` - 0 - 土地テーブル。 1 — 静的graphic のテーブル。実装では、null 以外のグループはすべて 2 番目のテーブルであると見なされます。 0 または 1 を使用してください。
- `tileId` — タイルデータ内のグラフィック/type エントリ。通常は整数 0…65535。これはオブジェクトの serial やセル内の静的なインデックスではありません。

## 戻り値

int — タイルデータ フラグの下位 32 ビット。最上位ビットを設定すると、負の符号の数値になります。 0 は、これらのフラグが存在しない、または無効な tileId を意味します。これは、bool ではなく、エラーの独立した兆候ではありません。複数のプロパティを同時に設定できます。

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
var value = UO.GetTileFlags(1, 0x0CCA);
if (Truth((Convert.ToUInt64(value) & 0x40UL) != 0))
{
    UO.Print("Impassable flag is set");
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
        var value = UO.GetTileFlags(1, graphic);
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
            var value = UO.GetTileFlags(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
