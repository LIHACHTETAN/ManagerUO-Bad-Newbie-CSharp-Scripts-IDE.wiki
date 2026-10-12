[Українська](Runtime-API-26-Mobile-Search) · [Русский](RU-Runtime-API-26-Mobile-Search) · [English](EN-Runtime-API-26-Mobile-Search) · [Deutsch](DE-Runtime-API-26-Mobile-Search) · [Français](FR-Runtime-API-26-Mobile-Search) · [Italiano](IT-Runtime-API-26-Mobile-Search) · [Español](ES-Runtime-API-26-Mobile-Search) · [繁體中文](ZH-TW-Runtime-API-26-Mobile-Search) · [日本語](JA-Runtime-API-26-Mobile-Search) · [한국어](KO-Runtime-API-26-Mobile-Search)

# ランタイム API - 文字の検索

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-findbynotoriety"></a>
### [UO.FindByNotoriety](JA-UO-Topic-search#uo-findbynotoriety)

[検索](JA-UO-Topic-search)

ロードされたキャラクターを距離と悪名マスクによって検索します。 serial または 0 を返します。 2 から 32 までの引数を受け入れます: 距離と最大 31 の知名度の値。マスクは文字列または配列として渡すこともできます。一般的な検索フィルターが適用されます。

<a id="api-uo-findmobile"></a>
### [UO.FindMobile](JA-UO-Topic-search-Part-2#uo-findmobile)

ジョイント文字列フィルターを使用して、ロードされた最も近い 1 つのキャラクター/クリーチャーを検索します。プレイヤー本人は対象外となります。

ロードされた ClassicUO モバイルを、段階的に狭くなる状態/範囲/垂直/方向/種類フィルターで検索します。引数なしの形式は、「all」に設定されたすべてのフィルターと同等です。 mobile が一致しない場合は、選択された mobile serial または 0 を返します。
