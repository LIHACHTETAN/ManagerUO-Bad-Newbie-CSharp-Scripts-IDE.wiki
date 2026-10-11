[Українська](API-UO-ObjAtLayerEx) · [Русский](RU-API-UO-ObjAtLayerEx) · [English](EN-API-UO-ObjAtLayerEx) · [Deutsch](DE-API-UO-ObjAtLayerEx) · [Français](FR-API-UO-ObjAtLayerEx) · [Italiano](IT-API-UO-ObjAtLayerEx) · [Español](ES-API-UO-ObjAtLayerEx) · [繁體中文](ZH-TW-API-UO-ObjAtLayerEx) · [日本語](JA-API-UO-ObjAtLayerEx) · [한국어](KO-API-UO-ObjAtLayerEx)

# UO.ObjAtLayerEx

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.ObjAtLayerEx(object? arg0, object? arg1);
```

指定されたロードされたキャラクターの指定されたレイヤー内のアイテム/コンテナを読み取ります。

## 引数

- `LayerType` — レイヤー1..29 の数値。整数または数値文字列 (26 や "0x1A" など) を受け入れます。文字列名 Rhand/ShopBuyRestock と裸のレイヤー定数は、ここでは数値に変換されません。番号を使用します。
- `PlayerID` — 文字シリアル/mobile、数値、16 進文字列、または解決可能なオブジェクト名 (「self」/「lasttarget」など)。アイテムのグラフィック/type またはコンテナ自体のID は適切ではありません。

## 戻り値

int: レイヤー上のアイテム/コンテナの serial、またはレイヤーが空/不明、番号が無効、またはモバイルがロードされていない場合は 0。これはbool やレイヤー番号ではありません。

## 動作

- 読み取りはローカルで、ターゲット、購入、コンテナーのオープン、およびネットワーク要求はありません。
- 範囲 1..29 がチェックされます。不適切な文字列パラメータを変換すると、エラーが発生する可能性があります。任意のレイヤー名を数値の代わりに渡さないでください。
- 文字列レイヤー名を持つカスタム キャラクターには、別の UO.ObjAtLayer が使用できます。レイヤーを、静的インデックスまたはガンプ座標である world Z と混同しないでください。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。ストアコンテナを受け取り、製品をリストする - 直接スクリプト

**引数と実行の流れ：**

- LayerType=26; PlayerID=ベンダー;ショップ — serial コンテナ。 GetContent の場合、レイヤー番号ではなくショップが渡されます。
- 配列には、0 から1 を引いた長さまでインデックスが付けられます。各要素は serial です。空の配列は、ロードされた即時要素がないことを意味します。購入は履行されません。

```csharp
var vendor = UO.GetSerial("lasttarget");
if (Truth(vendor == "0x00000000"))
{
    UO.Print("Vendor not selected");
    return null;
}
var shop = UO.ObjAtLayerEx(26, vendor);
if (Truth(shop == 0))
{
    UO.Print("ShopBuyRestock container is not loaded");
    return null;
}
UO.Print("Shop container ID: " + Convert.ToString(shop));
var items = UO.GetContent(shop);
var i = 0;
while (Truth(i < ArrayLength(items)))
{
    var item = items[i];
    UO.Print(UO.GetName(item) + " | ID: " + Convert.ToString(item));
    UO.Print("Graphic: " + Convert.ToString(UO.GetType(item)));
    i = i + 1;
}
UO.Print("Loaded entries: " + Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。希望のgraphicの商品を選択し、個数をカウントします - スクリプト機能

**引数と実行の流れ：**

- wantedTypeはgraphic、アイテムは個別アイテムのIDです。 stacks はレコード/スタックをカウントします。単位はそれらの数値を加算します。
- これはすでに受け取った数量の読み取り値であり、将来の購入によって保証される残高ではありません。ここでは価格の指定はありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var vendor = UO.GetSerial("lasttarget");
    if (Truth(vendor == "0x00000000"))
    {
        UO.Print("Vendor not selected");
        return null;
    }

    var shop = UO.ObjAtLayerEx(26, vendor);
    if (Truth(shop == 0))
    {
        UO.Print("Shop layer is not loaded");
        return null;
    }

    var wantedType = 0x1766;
    var stacks = 0;
    var units = 0;
    var items = UO.GetContent(shop);
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        var item = items[i];
        if (Truth(UO.GetType(item) == wantedType))
        {
            stacks = stacks + 1;
            units = units + UO.GetQuantity(item);
        }

        i = i + 1;
    }

    UO.Print("Stacks: " + Convert.ToString(stacks) + " | Units: " + Convert.ToString(units));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完全な手順を通じて 3 つの店舗レイヤーを比較 - スクリプト クラス

**引数と実行の流れ：**

- ShowVendorLayer は完全に宣言されます。ベンダー - ID NPC、layerNumber - 26/27/28、キャプション - 署名のみ。
- コンテナはクライアントにとって未知である可能性があります。 0 は GetContent の前にチェックされます。明示的な GetContent(0) は、地上にあるアイテムを要求することを意味しますが、ここでは必要ありません。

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
        var vendor = UO.GetSerial("lasttarget");
        if (Truth(vendor == "0x00000000"))
        {
            UO.Print("Vendor not selected");
            return null;
        }

        ShowVendorLayer(vendor, 26, "ShopBuyRestock / Rstk");
        ShowVendorLayer(vendor, 27, "ShopBuy / NRstk");
        ShowVendorLayer(vendor, 28, "ShopSell / Sell");
        return null;
    }

    void ShowVendorLayer(dynamic vendor, dynamic layerNumber, dynamic caption)
    {
        var container = UO.ObjAtLayerEx(layerNumber, vendor);
        if (Truth(container == 0))
        {
            UO.Print(caption + ": not loaded");
            return;
        }

        var items = UO.GetContent(container);
        UO.Print(caption + " | Container ID: " + Convert.ToString(container));
        UO.Print("Loaded entries: " + Convert.ToString(ArrayLength(items)));
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
