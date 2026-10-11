[Українська](API-UO-GListSet) · [Русский](RU-API-UO-GListSet) · [English](EN-API-UO-GListSet) · [Deutsch](DE-API-UO-GListSet) · [Français](FR-API-UO-GListSet) · [Italiano](IT-API-UO-GListSet) · [Español](ES-API-UO-GListSet) · [繁體中文](ZH-TW-API-UO-GListSet) · [日本語](JA-API-UO-GListSet) · [한국어](KO-API-UO-GListSet)

# UO.GListSet

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.GListSet(object? arg0, object? arg1);
```

名前付きの値を一時リストに書き込みます: 例: graphic 戦利品ルールやアイテム処理カウンター。

## 引数

- `nameValue` — object?文字列に変換されます。名前は大文字と小文字を区別せずに比較されます。「bandage」と「BANDAGE」は 1 つのキーです。空ではない文字列名を使用することをお勧めします。空の名前も受け入れられます。

## 戻り値

void - 結果なし。割り当てのない別のコマンド。

## 動作

- リストはランタイム インスタンスに属します。他のスクリプト実行には独自のリストがあります。 GList は、クロスプロファイル共有ストレージではありません。これらのコマンドはファイルを書き込まず、保存されたプロファイル状態に入りません。新しいランタイムは空のリストを取得します。また、var/変数宣言でも、UO.SetGlobal でもありません。
- 新しい名前が末尾に追加されます。大文字と小文字を区別しない名前を繰り返すと、名前の意味とスペルが元の場所に置き換えられます。読んでも何も削除されません。安定したインデックスが必要な場合は、検索の途中でレコードをクリアしたり追加したりすることはできません。
- 操作はローカルです。パケット、オブジェクト検索、遅延はありません。 Set/Get は名前を順番に検索します。大きなセットの場合は辞書を使用します。このファミリーの 1 つのキーを削除するための個別のコマンドはありません。 Clear はすべてのエントリをクリアします。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 GListSet - 1 - 直接スクリプト

**引数と実行の流れ：**

- 包帯と金はルールの名前で、番号はgraphicです。 BANDAGE は最初のエントリを置き換えますが、3 番目のエントリは作成しません。出力には順序が表示されます。

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
UO.GListSet("BANDAGE", 0x0E21);
var i = 0;
while (Truth(i < UO.GListSize()))
{
    var name = UO.GListPosName(i);
    var graphic = UO.GListPosValue(i);
    UO.Print(name + " | graphic: " + Convert.ToString(graphic));
    i = i + 1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。 GListSet — 2 — スクリプト関数

**引数と実行の流れ：**

- 処理されるのは 0 で始まります。 3 つのステップで、保存されているカウンターが 3 まで増加します。ゲームアイテムはここでは移動しません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    for (int i = (int)(1); i <= 3; i += (int)(1))
    {
        UO.GListSet("processed", UO.GListGet("processed") + 1);
    }

    UO.Print("Recorded count: " + Convert.ToString(UO.GListGet("processed")));
    return null;
}
```

### 3。 GListSet - 3 - シナリオクラス

**引数と実行の流れ：**

- モード — 文字列、制限 — 数値 2。モードは分岐を選択し、番号は処理を 2 つのステップに制限します。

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
        UO.GListClear();
        UO.GListSet("mode", "inspect");
        UO.GListSet("limit", 2);
        if (Truth(UO.GListGet("mode") == "inspect"))
        {
            for (int i = (int)(1); i <= UO.GListGet("limit"); i += (int)(1))
            {
                UO.Print("Inspect batch: " + Convert.ToString(i));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
