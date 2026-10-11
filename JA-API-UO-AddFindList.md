[Українська](API-UO-AddFindList) · [Русский](RU-API-UO-AddFindList) · [English](EN-API-UO-AddFindList) · [Deutsch](DE-API-UO-AddFindList) · [Français](FR-API-UO-AddFindList) · [Italiano](IT-API-UO-AddFindList) · [Español](ES-API-UO-AddFindList) · [繁體中文](ZH-TW-API-UO-AddFindList) · [日本語](JA-API-UO-AddFindList) · [한국어](KO-API-UO-AddFindList)

# UO.AddFindList

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.AddFindList(object? arg0, object? arg1);
void UO.AddFindList(object? arg0, object? arg1, object? arg2);
```

ルール type/hue を UO.FindList の名前付きセットに追加します。このセットでは、複数のタイプのオブジェクトまたはモバイルを繰り返し検索し、追加順にタイプの優先順位を設定できます。

## 引数

- `list` — ルールセットの名前 (例: 「loot」)。 | を付けずに文字列を渡します。この文字はレコード内の区切り文字として使用されます。名前では大文字と小文字は区別されません。これは、serial コンテナーや見つかったアイテムの配列ではありません。
- `type` - アイテムのグラフィック/type または body mobile、その serial ではありません。通常は int 0..65535 (0x0EED を含む) -1 または 0xFFFF は、検索時に任意の type を意味します。エントリごとに 1 つの値を指定します。いくつかのタイプは個別の呼び出しによって追加されます。
- `color` — RGB ではなく、オブジェクト/ボディの色相。 int 0..65535; 0 - 通常の hue 0、-1 または 0xFFFF - 任意。 AddFindList では、色をスキップすることは検索時に任意の hue を意味します。

## 戻り値

void: 戻り値はありません。呼び出しを変数に割り当てたり、true/1 でテストしたりしないでください。定義の状態は推測できます UO.InfoFindList();検索自体は、UO.FindList() 経由で個別に起動されます。

## 動作

- 定義は、指定されたスクリプト ランタイムの状態になります。独立した他のランタイムには独自のセットがあります。 IDE ウィンドウを閉じても、これらのルールはクリアされません。これは設定ファイルやグローバル ゲーム オブジェクトのリストではありません。
- AddFindList はエントリを最後に追加します。繰り返しは削除されません。キットを再プロビジョニングするには、まず ClearFindList("name") を呼び出します。定義を変更しても、すでに受信したFindItem/FindCount/GetFoundItemsはクリアされません。
- レコードにはテキスト フィールドが保存されます。数値リテラル 0x0EED は「3821」として保存され、文字列「0x0EED」は「0x0EED」として保存されます。検索では両方のオプションが数値に変換され、DeleteFindList は保存されたテキストを比較します。追加時も削除時も同じフォームを使用してください。
- FindList の不明な名前は空の登録セットではありません。エンジンはそれを数値型のリストとして解析しようとします。数値以外の名前を使用すると、変換エラーが発生します。最後のエントリを削除した後、その名前を検索する前に新しいセットを作成してください。
- 引数はすぐに保存されます。数値 type/hue チェックは FindList で実行されます。 AddFindList は、アイテムを検索したり、運んだり、serial を Ignore に追加したりしません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。独自の戦利品セットを準備して結果を取得 - 直接スクリプト

**引数と実行の流れ：**

- 0x0EED はゴールド、0x0F7A はセットの 2 番目の graphic です。他のサーバー データの場合は、グラフィックを置き換えます。完全な BuildLoot 手順は上記に記載されています。
- FindCount(item) は、特定のスタックのユニット数を読み取ります。 GetFoundItems には個別の serial が含まれています。この例では転送は実行されません。

```csharp
BuildLoot();
var first = UO.FindList("loot", "ground", 2, -1, false, 5, false);
if (Truth(first == ""))
{
    UO.Print("No matching loot nearby");
    return null;
}
var items = UO.GetFoundItems();
foreach (var item in items)
{
    UO.Print(UO.GetName(item) + " | stack: " + Convert.ToString(UO.FindCount(item)));
}

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。バックパックの中から希望の色のアイテムだけを検索 - スクリプト機能

**引数と実行の流れ：**

- 0x0044 フィルター hue;これはserialではありません。 backpack はバックパックの直接の中身を検索します。 AddObject は、選択したオブジェクトをこのランタイムに名前を付けて保存します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearFindList("colored");
    UO.AddFindList("colored", 0x0EED, 0x0044);
    var first = UO.FindList("colored", "backpack");
    if (Truth(first != ""))
    {
        UO.AddObject("colored_item", first);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。体型と複数の悪名 - スクリプトクラス

**引数と実行の流れ：**

- 各エントリで、欠落している色はいずれかの hue を意味します。 「5|6」行では 2 つの悪名コードが許可されます。このフィルターでは通常のアイテムが除外されます。検索は Follow を攻撃したり起動したりしません。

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
        UO.ClearFindList("watch");
        UO.AddFindList("watch", 0x0190);
        UO.AddFindList("watch", 0x0191);
        var nearby = UO.FindList("watch", "ground", 12, "5|6", true, 10);
        if (Truth(nearby != ""))
        {
            UO.AddObject("watched_mobile", nearby);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
