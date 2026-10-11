[Українська](API-UO-FindAtCoord) · [Русский](RU-API-UO-FindAtCoord) · [English](EN-API-UO-FindAtCoord) · [Deutsch](DE-API-UO-FindAtCoord) · [Français](FR-API-UO-FindAtCoord) · [Italiano](IT-API-UO-FindAtCoord) · [Español](ES-API-UO-FindAtCoord) · [繁體中文](ZH-TW-API-UO-FindAtCoord) · [日本語](JA-API-UO-FindAtCoord) · [한국어](KO-API-UO-FindAtCoord)

# UO.FindAtCoord

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.FindAtCoord(object? arg0, object? arg1);
```

現在のマップの 1 つの正確な X/Y タイル上でロードされたワールド オブジェクトを検索します。

## 引数

- `X` — 水平ワールド座標、int 0..65535。必須;これらはコンテナ ウィンドウのピクセルではありません。
- `Y` は垂直世界座標、int 0..65535 です。必須。 Z、地図、type、半径には追加のオプションはありません。

## 戻り値

int - serial そのクライアントの結果リストで最初に一致した項目。 0: 一致しません。文字が欠落/削除されているか、座標が 0..65535 の外にあります。これはオブジェクトの ID であり、type、数量、または bool ではありません。すべての 32 ビットが保存されます。 == true や > 0 ではなく、!= 0 を確認してください。同じIDがFindItem()に書き込まれます。

## 動作

- このセル上のキャラクター自身を含む、地上およびモバイル上の削除されていないアイテムをチェックします。コンテナの中身や着用品は除外されます。それらの X/Y は世界座標とみなされません。シリアルはリストIgnoreから除外されます。
- 指定された X/Y におけるすべての Z 高さが適切です。 FindDistance と FindVertical は、この検索を正確なセルに限定しません。現在の世界のロードされたオブジェクトのみが表示されます。風景、静的、その他のマップは読み込まれません。パケットは送信されず、ターゲットは開かれず、アイテムは移動されません。
- 各呼び出しでは、まず前の検索がクリアされます。 FindCount() はオブジェクトをカウントし、FindFullQuantity() はスタック内のユニットを合計し (モバイルは 1 を追加します)、GetFoundItems() は見つかった serial を返します。アイテムが最初に検索され、次にモバイルが検索されます。コレクション内では、現在の列挙順序が適用されます。結果を置き換える次の検索のためにリストを保存します。
- 上記の選択順序とフィルターは、このクライアントの実装を説明しています。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 ID - ダイレクト スクリプトを 1 つ入手します

**引数と実行の流れ：**

- 1445 と 1690 は世界の X/Y の例です。これらをあなたのセルに置き換えてください。 ID は 1 つの serial を保存します。 HEXは16進数で出力します。 != 0 は、数量ではなく、結果の存在をチェックします。

```csharp
var id = UO.FindAtCoord(1445, 1690);
if (Truth(id != 0))
{
    UO.Print(Hex(id));
}
else
{
    UO.Print("No loaded object");
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。文字正方形上のすべてのオブジェクトを表示 - スクリプト関数

**引数と実行の流れ：**

- x/y は文字から読み取られます。 ids は現在の検索のリストを保存します。各 ID は、スタック全体を含む 1 つのオブジェクトを表します。 GetType(id) は graphic/body となります。アイテムが選択または使用されていません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX("self");
    var y = UO.GetY("self");
    UO.FindAtCoord(x, y);
    var ids = UO.GetFoundItems();
    foreach (var id in ids)
    {
        UO.Print(Hex(id) + " type=" + Hex(UO.GetType(id)));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 3。フル機能 CountGraphicAt - スクリプトクラス

**引数と実行の流れ：**

- CountGraphicAt(x, y, graphic) はセルを 1 回検索し、保存された ID を反復処理して、目的のグラフィックスを持つオブジェクトをカウントします。 graphic=0x0EED – ゴールド。 1 の合計や true/false ではなく、オブジェクト/スタックの数が返されます。 1 つのスタックが 1 つになります。関数は Main の後に完全に定義されます。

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
        var count = CountGraphicAt(1445, 1690, 0x0EED);
        UO.Print("Objects/stacks: " + Convert.ToString(count));
        return null;
    }

    dynamic CountGraphicAt(dynamic x, dynamic y, dynamic graphic)
    {
        UO.FindAtCoord(x, y);
        var ids = UO.GetFoundItems();
        var count = 0;
        foreach (var id in ids)
        {
            if (Truth(UO.GetType(id) == graphic))
            {
                count += 1;
            }
        }

        return count;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
