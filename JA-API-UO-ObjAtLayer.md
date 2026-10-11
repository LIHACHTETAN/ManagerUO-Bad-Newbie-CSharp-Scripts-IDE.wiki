[Українська](API-UO-ObjAtLayer) · [Русский](RU-API-UO-ObjAtLayer) · [English](EN-API-UO-ObjAtLayer) · [Deutsch](DE-API-UO-ObjAtLayer) · [Français](FR-API-UO-ObjAtLayer) · [Italiano](IT-API-UO-ObjAtLayer) · [Español](ES-API-UO-ObjAtLayer) · [繁體中文](ZH-TW-API-UO-ObjAtLayer) · [日本語](JA-API-UO-ObjAtLayer) · [한국어](KO-API-UO-ObjAtLayer)

# UO.ObjAtLayer

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.ObjAtLayer(object? arg0);
```

自分のキャラクターの装備の指定されたレイヤーにあるアイテムを検索します。

## 引数

- `layer` — 1 つの必須引数: レイヤー番号 1..29 または以下のリストの文字列名。番号 0 と名前 Invalid により 0 が与えられます。名前の大文字と小文字と末尾のスペースは無視されます。不明な文字列名はスクリプト エラーの原因となります。数値文字列「1」は数値1を置き換えません。
- `LayerType` — 1 つの必須引数: レイヤー番号 1..29 または以下のリストの文字列名。番号 0 と名前 Invalid により 0 が与えられます。名前の大文字と小文字と末尾のスペースは無視されます。不明な文字列名はスクリプト エラーの原因となります。数値文字列「1」は数値1を置き換えません。

## 戻り値

数値形式は、アイテムの場合は int - serial、空/無効なレイヤーの場合は 0 を返します。文字列形式は、項目が見つかった場合は "0x40001001" 形式の string を返し、それ以外の場合は int 0 を返します。これはアイテムの ID であり、レイヤー番号、graphic/type、または数量ではありません。メタデータ object?文字列形式は 2 つの可能な結果タイプを反映しています。

## 動作

- ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。
- 結果は読書の瞬間を指します。 UO.Wait またはその他のアクションの後、オブジェクトとそのフラグが変更される場合があります。
- 機器データselfを確認します。チームはバッグを開けたり、アイテムを装着したり、検査リクエストを送ったりすることはありません。
- 1..29 の外側の数値は、モジュロ変換なしで 0 256 を与えます。たとえば、257 は右手を選択できません。
- サポートされているすべての数値レイヤーと文字列名:
- 1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.
- 11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.
- 21 Backpack/Bpack/BackpackLayer; 22 Robe; 23 Skirt; 24 Legs; 25 Mount; 26 ShopBuyRestock/Rstk; 27 ShopBuy/NRstk; 28 ShopSell/Sell; 29 Bank.

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。レイヤー名ごとに右側の項目 - 直接スクリプト

**引数と実行の流れ：**

- Rhand はレイヤー 1 を選択します。成功した場合、hand は 16 進文字列になります。存在しない場合は、番号 0。
- Convert.ToString を使用すると、可能な両方のタイプを出力できます。その結果を武器のgraphicとして受け取ることはできません。

```csharp
object? hand = UO.ObjAtLayer("Rhand");
if (hand is string serial)
{
    UO.Print("Right hand serial: " + serial);
}
else
{
    UO.Print("Right hand is empty or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。番号レイヤーとアイテムのプロパティ - スクリプト関数

**引数と実行の流れ：**

- 番号 2 は TwoHanded を選択します。このフォームは常に int を返します。
- Exists は、アイテムがそのプロパティを読み取ることができるかどうかを確認します。 GetGraphic は別の type を返します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.ObjAtLayer(2);
    if (Truth(UO.Exists(item)))
    {
        UO.Print("Two-handed layer serial: " + Convert.ToString(item));
        UO.Print("Graphic: " + UO.GetGraphic(item));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。バックパックを取得し、無効なレイヤーを確認します - スクリプト クラス

**引数と実行の流れ：**

- 21 - レイヤー Backpack;結果0は機器をロードする前に可能です。
- 257 はリストの外にあり、常に 0 を与えます。これは、1 層の代替指定ではありません。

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
        var bag = UO.ObjAtLayer(21);
        var invalid = UO.ObjAtLayer(257);
        UO.Print("Backpack serial: " + Convert.ToString(bag));
        UO.Print("Invalid layer: " + Convert.ToString(invalid));
        return null;
    }
}
```
