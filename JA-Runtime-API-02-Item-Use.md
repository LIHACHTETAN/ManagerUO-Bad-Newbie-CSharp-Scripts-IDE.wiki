[Українська](Runtime-API-02-Item-Use) · [Русский](RU-Runtime-API-02-Item-Use) · [English](EN-Runtime-API-02-Item-Use) · [Deutsch](DE-Runtime-API-02-Item-Use) · [Français](FR-Runtime-API-02-Item-Use) · [Italiano](IT-Runtime-API-02-Item-Use) · [Español](ES-Runtime-API-02-Item-Use) · [繁體中文](ZH-TW-Runtime-API-02-Item-Use) · [日本語](JA-Runtime-API-02-Item-Use) · [한국어](KO-Runtime-API-02-Item-Use)

# ランタイム API - アイテムの使用

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-useitemonmobile"></a>
### [UO.UseItemOnMobile](JA-UO-Topic-items-Part-2#uo-useitemonmobile)

[アイテム](JA-UO-Topic-items)

キャラクターのターゲットを用意し、アイテムを使用します。


<a id="api-uo-useobject"></a>
### [UO.UseObject](JA-UO-Topic-items-Part-2#uo-useobject)

[アイテム](JA-UO-Topic-items)

serial によるオブジェクトの使用を要求します。ブリッジコール GameActions.DoubleClick; type ではアイテムは検索されません。


<a id="api-uo-usetype"></a>
### [UO.UseType](JA-UO-Topic-items-Part-2#uo-usetype)

[アイテム](JA-UO-Topic-items)

目的の graphic/type の項目を 1 つ検索し、適用します。たとえば、バックパックからポーションを飲んだり、近くのバックパックを開けたり、選択したコンテナからアイテムを使用したりできます。このコマンドはキャラクターの検索や移動を行いません。アイテムにスコープが必要な場合は、ターゲットを別途用意する必要があります。
