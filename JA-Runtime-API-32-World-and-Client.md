[Українська](Runtime-API-32-World-and-Client) · [Русский](RU-Runtime-API-32-World-and-Client) · [English](EN-Runtime-API-32-World-and-Client) · [Deutsch](DE-Runtime-API-32-World-and-Client) · [Français](FR-Runtime-API-32-World-and-Client) · [Italiano](IT-Runtime-API-32-World-and-Client) · [Español](ES-Runtime-API-32-World-and-Client) · [繁體中文](ZH-TW-Runtime-API-32-World-and-Client) · [日本語](JA-Runtime-API-32-World-and-Client) · [한국어](KO-Runtime-API-32-World-and-Client)

# ランタイム API - ワールドとクライアント

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-activatehandle"></a>
### [UO.ActivateHandle](JA-UO-Topic-client-ui#uo-activatehandle)

[Client UI](JA-UO-Topic-client-ui)

Windows/SDL に現在のクライアント ウィンドウを最前面に表示するよう要求します。引数や結果はありません。これはウィンドウ コマンドであり、アイテム、スキル、ターゲット アプリケーションではありません。実際のフォーカスはウィンドウ システムによって異なります。

<a id="api-uo-getmultiallparts"></a>
### [UO.GetMultiAllParts](JA-UO-Topic-multis-houses#uo-getmultiallparts)

[マルチ＆ハウス](JA-UO-Topic-multis-houses)

Reads the actual loaded ClassicUO multi/house component collection. Each returned component is a C# array with this layout:

<a id="api-uo-getmultipartsatposition"></a>
### [UO.GetMultiPartsAtPosition](JA-UO-Topic-multis-houses#uo-getmultipartsatposition)

[マルチ＆ハウス](JA-UO-Topic-multis-houses)

現在ロードされているすべての ClassicUO ハウス/マルチを検索し、要求された world タイルにあるコンポーネントを返します。各コンポーネントは `GetMultiAllParts` と同じレイアウトを使用します。

<a id="api-uo-getmultis"></a>
### [UO.GetMultis](JA-UO-Topic-multis-houses#uo-getmultis)

[マルチ＆ハウス](JA-UO-Topic-multis-houses)

クライアントが IsHouse を定義する、ロードされたワールド オブジェクトの配列 serial を返します。これは数値識別子の配列であり、Pascal TMultiItem エントリではありません。特定のマルチコンポーネントには、GetMultiAllParts を使用します。

<a id="api-uo-getworldcell"></a>
### [UO.GetWorldCell](JA-UO-Topic-world-geometry#uo-getworldcell)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

セル x、y にある土地、静的、およびロードされたワールド アイテムのレコードの配列を返します。マップがない場合は、現在のマップが使用されます。各エントリは、レイヤー タイプ、serial、graphic、座標、色、およびタイルデータのプロパティを説明します。これは文字列 serial ではなく、レコードの配列です。

<a id="api-uo-getworlditems"></a>
### [UO.GetWorldItems](JA-UO-Topic-search-Part-2#uo-getworlditems)

[検索](JA-UO-Topic-search)

Enumerates world/container Item objects and applies type/hue/distance/container/Z plus optional nearest ordering.

<a id="api-uo-isworldcellpassable"></a>
### [UO.IsWorldCellPassable](JA-UO-Topic-world-geometry-Part-2#uo-isworldcellpassable)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

Evaluates passability against the currently loaded world/map data and uses the destination Z input in the passability result/fallback semantics.

<a id="api-uo-useworldobject"></a>
### [UO.UseWorldObject](JA-UO-Topic-items-Part-2#uo-useworldobject)

[アイテム](JA-UO-Topic-items)

serial または保存された名前を解決し、UseObject (ダブルクリック) でオブジェクトを適用します。 UseWorldObject は UserObject のエイリアスです。これは新しい世界オブジェクトの作成ではありません。
