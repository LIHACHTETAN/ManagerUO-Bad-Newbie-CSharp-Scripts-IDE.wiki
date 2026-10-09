# UO.ObjAtLayerEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

指定されたロードされたキャラクターの指定されたレイヤー内のアイテム/コンテナを読み取ります。

## 正確な構文

```text
UO.ObjAtLayerEx(LayerType:Any, PlayerID:Any) -> Integer
```

## パラメーター

- `LayerType` — 数値レイヤー番号 1..29。整数または数値文字列 (26 や "0x1A" など) を受け入れます。文字列名 Rhand/ShopBuyRestock および bare レイヤー定数は、ここでは数値に変換されません。番号を使用します。
- `PlayerID` — Serial 文字/mobile、数値、hex 文字列、または "self"/"lasttarget" などの解決可能なオブジェクト名。アイテムのGraphic/typeまたはコンテナ自体のIDは適切ではありません。

## 戻り値

Integer: レイヤー上のアイテム/コンテナの serial、またはレイヤーが空/不明、番号が無効、または Mobile がロードされていない場合は 0。これはBooleanやレイヤー番号ではありません。

## 動作

- 読み取りはローカルで行われ、target、購入、コンテナーのオープン、およびネットワーク要求は必要ありません。
- 範囲 1..29 がチェックされます。不適切な文字列パラメータを変換すると、エラーが発生する可能性があります。任意のレイヤー名を数値の代わりに渡さないでください。
- 文字列レイヤー名を持つ独自のキャラクターの場合は、別途 UO.ObjAtLayer を使用できます。 layer を、静的インデックスまたはガンプ座標である world Z と混同しないでください。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. ExecuteClientApiCompatibility

ローカル Arg を通じて、PlayerID と数値 LayerType が解決されます。

これは一般的な数値コンバータ/serial であり、ConvertLayer ではありません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ObjAtLayerEx

ゲーム ストリーム上で、レイヤー 1..29 をチェックし、ID によって Mobile を検索します。 FindItemByLayer は、この mobile のスロットを読み取ります。

スロットから serial を返し、それ以外の場合は 0 を返します。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ObjAtLayerEx`.

この例では、さまざまなストア レイヤと、欠落した結果の安全な処理を示します。


## 使用例

### ストアコンテナを受け取ってアイテムをリストする

```vb
SUB Main()
    # ShopBuyRestock: vendor layer 26 (0x1A)。彼は自分では何も買わない。
    # lasttarget には、選択した NPC 販売者の ID が含まれている必要があります。
    VAR vendor = lasttarget
    IF vendor = 0 THEN
        UO.Print("Vendor not selected")
        RETURN
    END IF

    # 文字列 ShopBuyRestock ではなく、数値が ObjAtLayerEx に送信されます。
    VAR shop = UO.ObjAtLayerEx(26, vendor)
    IF shop = 0 THEN
        UO.Print("ShopBuyRestock container is not loaded")
        RETURN
    END IF
    UO.Print("Shop container ID: " + CStr(shop))

    # 直接ロードされたコンテンツのみ。ネスティングにはコストはかかりません。
    VAR items = UO.GetContent(shop)
    VAR i = 0
    WHILE i < GetArrayLength(items)
        VAR item = items[i]
        UO.Print(UO.GetName(item) + " | ID: " + CStr(item))
        UO.Print("Graphic: " + CStr(UO.GetType(item)))
        i = i + 1
    WEND
    UO.Print("Loaded entries: " + CStr(GetArrayLength(items)))
END SUB
```

**パラメーターと実行の説明:**

- LayerType=26; PlayerID=vendor; shop - serial コンテナ。 GetContent の場合、レイヤ番号ではなく、shop が送信されます。
- 配列には、0 から 1 を引いた長さまでインデックスが付けられます。各要素は serial です。空の配列は、ロードされた即時要素がないことを意味します。購入は履行されません。

### ご希望のgraphicの製品を選択し、個数を数えます

```vb
SUB Main()
    VAR vendor = lasttarget
    IF vendor = 0 THEN
        UO.Print("Vendor not selected")
        RETURN
    END IF
    VAR shop = UO.ObjAtLayerEx(26, vendor)
    IF shop = 0 THEN
        UO.Print("Shop layer is not loaded")
        RETURN
    END IF
    # デモ生地graphic。必要な graphic/type を置き換えます。
    VAR wantedType = 0x1766
    VAR stacks = 0
    VAR units = 0
    VAR items = UO.GetContent(shop)
    VAR i = 0
    WHILE i < GetArrayLength(items)
        VAR item = items[i]
        IF UO.GetType(item) = wantedType THEN
            stacks = stacks + 1
            # GetQuantity は、特定のスタック内のユニットの数を読み取ります。
            units = units + UO.GetQuantity(item)
        END IF
        i = i + 1
    WEND
    UO.Print("Stacks: " + CStr(stacks) + " | Units: " + CStr(units))
END SUB
```

**パラメーターと実行の説明:**

- wantedTypeはgraphic、itemは別項目のIDとなります。 stacks はレコード/スタックをカウントします。 units はそれらの数量を追加します。
- これはすでに受け取った数量の読み取り値であり、将来の購入によって保証される残高ではありません。ここでは価格の指定はありません。

### 完全な手順を通じて 3 つの店舗レイヤーを比較する

```vb
SUB Main()
    VAR vendor = lasttarget
    IF vendor = 0 THEN
        UO.Print("Vendor not selected")
        RETURN
    END IF
    # 各レイヤーは個別に読み取られます。以下の名前は署名、数字はパラメータ API です。
    ShowVendorLayer(vendor, 26, "ShopBuyRestock / Rstk")
    ShowVendorLayer(vendor, 27, "ShopBuy / NRstk")
    ShowVendorLayer(vendor, 28, "ShopSell / Sell")
END SUB

SUB ShowVendorLayer(vendor, layerNumber, caption)
    VAR container = UO.ObjAtLayerEx(layerNumber, vendor)
    IF container = 0 THEN
        UO.Print(caption + ": not loaded")
        RETURN
    END IF
    VAR items = UO.GetContent(container)
    UO.Print(caption + " | Container ID: " + CStr(container))
    UO.Print("Loaded entries: " + CStr(GetArrayLength(items)))
END SUB
```

**パラメーターと実行の説明:**

- ShowVendorLayer は完全に宣言されています。 vendor - ID NPC、layerNumber - 26/27/28、caption - 署名のみ。
- コンテナはクライアントにとって未知である可能性があります。 0 は GetContent の前にチェックされます。明示的な GetContent(0) は、地上にあるアイテムを要求することを意味しますが、ここでは必要ありません。

---

[ru](API-UO-ObjAtLayerEx) · [en](API-UO-ObjAtLayerEx-en) · [uk](API-UO-ObjAtLayerEx-uk) · [de](API-UO-ObjAtLayerEx-de) · [fr](API-UO-ObjAtLayerEx-fr) · [it](API-UO-ObjAtLayerEx-it) · [es](API-UO-ObjAtLayerEx-es) · [zh-tw](API-UO-ObjAtLayerEx-zh-tw) · [ja](API-UO-ObjAtLayerEx-ja) · [ko](API-UO-ObjAtLayerEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
