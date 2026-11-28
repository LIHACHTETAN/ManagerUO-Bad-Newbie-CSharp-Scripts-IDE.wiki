[Українська](Runtime-API-20-Equipment-Operations) · [Русский](RU-Runtime-API-20-Equipment-Operations) · [English](EN-Runtime-API-20-Equipment-Operations) · [Deutsch](DE-Runtime-API-20-Equipment-Operations) · [Français](FR-Runtime-API-20-Equipment-Operations) · [Italiano](IT-Runtime-API-20-Equipment-Operations) · [Español](ES-Runtime-API-20-Equipment-Operations) · [繁體中文](ZH-TW-Runtime-API-20-Equipment-Operations) · [日本語](JA-Runtime-API-20-Equipment-Operations) · [한국어](KO-Runtime-API-20-Equipment-Operations)

# ランタイム API - 機器の操作

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-dress"></a>
### [UO.Dress](JA-UO-Topic-character#uo-dress)

[キャラクター](JA-UO-Topic-character)

以前に保存した名前付き衣類セットを復元します。


<a id="api-uo-dresssavedset"></a>
### [UO.DressSavedSet](JA-UO-Topic-character#uo-dresssavedset)

[キャラクター](JA-UO-Topic-character)

名前なしで UO.SetDress() を呼び出して保存した服のセットを復元します。


<a id="api-uo-dressspeed"></a>
### [UO.DressSpeed](JA-UO-Topic-character#uo-dressspeed)

[キャラクター](JA-UO-Topic-character)

現在のランタイムでの着脱操作間の一時停止を読み取るか設定します。一連のアクションの送信がサーバー ルールに対して速すぎることを回避できます。


<a id="api-uo-equip"></a>
### [UO.Equip](JA-UO-Topic-character#uo-equip)

[キャラクター](JA-UO-Topic-character)

選択したアイテムをキャラクターの指定したレイヤーに装備します。


<a id="api-uo-equipdressset"></a>
### [UO.EquipDressSet](JA-UO-Topic-character#uo-equipdressset)

[キャラクター](JA-UO-Topic-character)

代替名 DressSavedSet: 同じ名前のない服のセットを復元します。


<a id="api-uo-equipitems"></a>
### [UO.EquipItems](JA-UO-Topic-character#uo-equipitems)

[キャラクター](JA-UO-Topic-character)

1 つのアイテムまたは一連のアイテムを装備します。各アイテムのレイヤーはウェアラブルデータによって決定されるため、アイテムはバックパックの上から着用できます。


<a id="api-uo-equiplastweapon"></a>
### [UO.EquipLastWeapon](JA-UO-Topic-character#uo-equiplastweapon)

[キャラクター](JA-UO-Topic-character)

最後に保存した右手と左手のアイテムの再装備を要求します。


<a id="api-uo-equipt"></a>
### [UO.EquipT](JA-UO-Topic-character#uo-equipt)

[キャラクター](JA-UO-Topic-character)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-getequipment"></a>
### [UO.GetEquipment](JA-UO-Topic-character-Part-2#uo-getequipment)

[キャラクター](JA-UO-Topic-character)

ゼロ以外のオブジェクト レイヤー上の機器のリストを読み取ります。


<a id="api-uo-getlayer"></a>
### [UO.GetLayer](JA-UO-Topic-items#uo-getlayer)

[アイテム](JA-UO-Topic-items)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-getlayercount"></a>
### [UO.GetLayerCount](JA-UO-Topic-world-geometry#uo-getlayercount)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

1 つのセル内の地球以外のジオメトリ レコードをカウントします。


<a id="api-uo-getplayerstatustext"></a>
### [UO.GetPlayerStatusText](JA-UO-Topic-character-Part-2#uo-getplayerstatustext)

[キャラクター](JA-UO-Topic-character)

オブジェクトの名前と状態の短いテキストを生成します。


<a id="api-uo-gettilelayer"></a>
### [UO.GetTileLayer](JA-UO-Topic-world-geometry#uo-gettilelayer)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

タイルデータエントリから機器レイヤー番号を読み取ります。


<a id="api-uo-objatlayer"></a>
### [UO.ObjAtLayer](JA-UO-Topic-character-Part-4#uo-objatlayer)

[キャラクター](JA-UO-Topic-character)

自分のキャラクターの装備の指定されたレイヤーにあるアイテムを検索します。


<a id="api-uo-objatlayerex"></a>
### [UO.ObjAtLayerEx](JA-UO-Topic-character-Part-4#uo-objatlayerex)

指定されたロードされたキャラクターの指定されたレイヤー内のアイテム/コンテナを読み取ります。

指定されたモバイルの指定されたレイヤーに装備されているアイテムのシリアル番号 (ID) を返します。

<a id="api-uo-setdress"></a>
### [UO.SetDress](JA-UO-Topic-character-Part-4#uo-setdress)

[キャラクター](JA-UO-Topic-character)

現在着用している衣服や鎧を後で修復するために記憶します。


<a id="api-uo-setdressspeed"></a>
### [UO.SetDressSpeed](JA-UO-Topic-character-Part-4#uo-setdressspeed)

[キャラクター](JA-UO-Topic-character)

着替えのリクエストの間に一時停止を設定します。


<a id="api-uo-undress"></a>
### [UO.Undress](JA-UO-Topic-character-Part-5#uo-undress)

[キャラクター](JA-UO-Topic-character)

レイヤー3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24から衣服と鎧を削除します。手、髪の毛、ひげ、バックパック、マウント、銀行には影響しません。


<a id="api-uo-unequip"></a>
### [UO.Unequip](JA-UO-Topic-character-Part-5#uo-unequip)

[キャラクター](JA-UO-Topic-character)

指定されたレイヤーから自分のアイテムを自分のバックパックに削除します。


<a id="api-uo-unequipitems"></a>
### [UO.UnequipItems](JA-UO-Topic-character-Part-5#uo-unequipitems)

[キャラクター](JA-UO-Topic-character)

リストされた私物をバックパックに入れます。他の人のアイテムの ID は、同じレイヤーからあなたのアイテムを削除しません。


<a id="api-uo-unsetdress"></a>
### [UO.UnsetDress](JA-UO-Topic-character-Part-5#uo-unsetdress)

[キャラクター](JA-UO-Topic-character)

アイテムを削除せずに、名前付きの服のセットのエントリを削除します。


<a id="api-uo-wearitem"></a>
### [UO.WearItem](JA-UO-Topic-character-Part-5#uo-wearitem)

[キャラクター](JA-UO-Topic-character)

選択したアイテムをキャラクターのナンバーレイヤーに装備します。
