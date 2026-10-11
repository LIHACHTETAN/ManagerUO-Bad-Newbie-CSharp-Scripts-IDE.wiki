[Українська](API-UO-Ground) · [Русский](RU-API-UO-Ground) · [English](EN-API-UO-Ground) · [Deutsch](DE-API-UO-Ground) · [Français](FR-API-UO-Ground) · [Italiano](IT-API-UO-Ground) · [Español](ES-API-UO-Ground) · [繁體中文](ZH-TW-API-UO-Ground) · [日本語](JA-API-UO-Ground) · [한국어](KO-API-UO-Ground)

# UO.Ground

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.Ground();
```

検索コンテナパラメータまたは転送先の特別なランド指定子を返します。

## 引数

パラメータはありません。

## 戻り値

int、常に 0。このゼロは有効な地上指定子であり、false、検索エラー、ID 項目、graphic、地図番号または座標ではありません。成功の兆候として Ground() をチェックしないでください。この値が渡された検索または転送の結果を確認してください。

## 動作

- パラメータはありません。 Ground() 呼び出し自体は、何も検索せず、何も移動せず、ターゲットを開いたり、パケットを送信したり、前の検索の結果を変更したりしません。ゲームに入る前には、0 も返されます。
- FindType、FindList、Count、FindTypeEx、FindTypesArrayEx、CountEx、MoveItem コマンドをコンテナ/宛先の位置に送信します。検索では、読み込まれたワールド オブジェクトが表示されますが、離れたセルは読み込まれません。地面への転送用 X/Y/Z - コンテナ ウィンドウのピクセルではなく、世界座標。
- FindType(type, color) は引き続きインベントリに表示されます。2 番目のパラメータは color です。土地の場合は、FindType(type、カラー、UO.Ground())と記入します。古いコンパクト FindType/MoveItem では、数字 -1 は在庫を示します。互換性のある FindTypeEx/FindTypesArrayEx/CountEx - 1 もアースとして使用できます。 UO.Ground() または明示的な名前 ground を使用し、チェックせずに異なるコマンド間で数値指定を転送しないでください。
- コマンドと上記の例の間の表記の違いは、このクライアントについて説明しています。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。土地記号の読み取り - 直接スクリプト

**引数と実行の流れ：**

- 宛先は int 0 を受信し、Print はこの番号を出力します。呼び出し自体は何も破棄しません。

```csharp
var destination = UO.Ground();
UO.Print(Convert.ToString(destination));
```

### 2。地面にある金の山を見つける - スクリプト関数

**引数と実行の流れ：**

- 0x0EED - ゴールドのグラフィック。 2 番目の -1 は、任意の hue を意味します。 Ground() はワールド内の検索を設定し、false はコンテナーの再帰を無効にします。結果がない場合、FindTypeEx は 1 つの serial または 0 を返します。 != 0 は、この serial をチェックします。現在の FindDistance/FindVertical とリスト Ignore が使用されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.FindTypeEx(0x0EED, -1, UO.Ground(), false);
    if (Truth(id != 0))
    {
        UO.Print(Hex(id));
    }
    else
    {
        UO.Print("0");
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。地球上の 2 つのグラフを見つけるための完全な関数 - スクリプト クラス

**引数と実行の流れ：**

- FindGroundTypes(firstType, secondType, 半径, 高さ) は、半径=5、高さ=10で金0x0EEDと黒真珠0x0F7Aを検索します。変数 type[1] を宣言すると 2 つのセルが作成されます。カラー[0]とコンテナ[0] - 各1つ。スタック全体が 1 つの結果としてカウントされます。タイプ/色は代替であり、交差するコンテナは ID と重複しません。この関数は保存された配列 serial を返します。最後に両方の制限を復元します。メイン出力はIDごとに出力されます。機能コードは完全に記載されています。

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
        var ids = FindGroundTypes(0x0EED, 0x0F7A, 5, 10);
        foreach (var id in ids)
        {
            UO.Print(Hex(id));
        }

        return null;
    }

    dynamic FindGroundTypes(dynamic firstType, dynamic secondType, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = firstType;
        types[1] = secondType;
        dynamic[] colors = new dynamic[checked((int)(0) + 1)];
        colors[0] = -1;
        dynamic[] containers = new dynamic[checked((int)(0) + 1)];
        containers[0] = UO.Ground();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypesArrayEx(types, colors, containers, false);
            return UO.GetFoundItems();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

### 4。既知のアイテムをキャラクターのセルに移動 - 直接スクリプト

**引数と実行の流れ：**

- 0x40001001 を入手可能なアイテムの serial に置き換えます。 IsObjectExists はまずロードされたオブジェクトをチェックします。 MoveItem(アイテム、金額、目的地、X、Y、Z): 金額=0 - スタック全体、Ground() - 土地、GetX/GetY/GetZ - キャラクターのワールドセル。クライアントが転送リクエストを受け入れた場合、結果は 1、それ以外の場合は 0 です。これは Ground() ではなく MoveItem の結果であり、サーバーからの配信確認ではありません。

```csharp
var item = 0x40001001;
if (Truth(UO.IsObjectExists(item)))
{
    var result = UO.MoveItem(item, 0, UO.Ground(), UO.GetX("self"), UO.GetY("self"), UO.GetZ("self"));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
