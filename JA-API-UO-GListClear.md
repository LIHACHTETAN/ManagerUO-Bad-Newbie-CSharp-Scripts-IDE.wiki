[Українська](API-UO-GListClear) · [Русский](RU-API-UO-GListClear) · [English](EN-API-UO-GListClear) · [Deutsch](DE-API-UO-GListClear) · [Français](FR-API-UO-GListClear) · [Italiano](IT-API-UO-GListClear) · [Español](ES-API-UO-GListClear) · [繁體中文](ZH-TW-API-UO-GListClear) · [日本語](JA-API-UO-GListClear) · [한국어](KO-API-UO-GListClear)

# UO.GListClear

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.GListClear();
```

新しい一連のアクションの前に、一時リスト全体をクリアします。

## 引数

パラメータはありません。

## 戻り値

void - 結果はありません。クリア後​​、GListSize()は0を返します。

## 動作

- リストはランタイム インスタンスに属します。他のスクリプト実行には独自のリストがあります。 GList は、クロスプロファイル共有ストレージではありません。これらのコマンドはファイルを書き込まず、保存されたプロファイル状態に入りません。新しいランタイムは空のリストを取得します。また、var/変数宣言でも、UO.SetGlobal でもありません。
- 新しい名前が末尾に追加されます。大文字と小文字を区別しない名前を繰り返すと、名前の意味とスペルが元の場所に置き換えられます。読んでも何も削除されません。安定したインデックスが必要な場合は、検索の途中でレコードをクリアしたり追加したりすることはできません。
- 操作はローカルです。パケット、オブジェクト検索、遅延はありません。 Set/Get は名前を順番に検索します。大きなセットの場合は辞書を使用します。このファミリーの 1 つのキーを削除するための個別のコマンドはありません。 Clear はすべてのエントリをクリアします。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 GListClear - 1 - 直接スクリプト

**引数と実行の流れ：**

- Clear は両方のルールを削除し、Size は空を確認します。キャラクターのアイテムはそのまま残ります。

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
UO.GListClear();
if (Truth(UO.GListSize() == 0))
{
    UO.Print("Batch rules cleared");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。 GListClear — 2 — スクリプト関数

**引数と実行の流れ：**

- 古いルールは鉱石が追加される前に削除されます。検索では、graphic 0x19B9 を含む新しいルールのみが表示されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    UO.GListClear();
    UO.GListSet("ore", 0x19B9);
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        var name = UO.GListPosName(i);
        var graphic = UO.GListPosValue(i);
        UO.Print(name + " | graphic: " + Convert.ToString(graphic));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。 GListClear - 3 - シナリオクラス

**引数と実行の流れ：**

- 以前に読み込まれて保持された番号は、リストがクリアされた後も使用可能になります。リストにはすでに 0 エントリが含まれています。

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
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        var retained = UO.GListGet("bandage");
        UO.GListClear();
        UO.Print("Retained graphic: " + Convert.ToString(retained));
        UO.Print("Remaining entries: " + Convert.ToString(UO.GListSize()));
        return null;
    }
}
```
