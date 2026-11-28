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

ある家のコンポーネントの記録を読み取ります。


<a id="api-uo-getmultipartsatposition"></a>
### [UO.GetMultiPartsAtPosition](JA-UO-Topic-multis-houses#uo-getmultipartsatposition)

[マルチ＆ハウス](JA-UO-Topic-multis-houses)

指定されたワールド セル内の家のコンポーネントを読み取ります。


<a id="api-uo-getmultis"></a>
### [UO.GetMultis](JA-UO-Topic-multis-houses#uo-getmultis)

[マルチ＆ハウス](JA-UO-Topic-multis-houses)

クライアントによってホーム/マルチとして認識されるロードされたオブジェクトのリスト。


<a id="api-uo-getworldcell"></a>
### [UO.GetWorldCell](JA-UO-Topic-world-geometry#uo-getworldcell)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

選択したエリアの拡張地上レコード、地上レコード、およびロードされたワールド アイテムを読み取ります。


<a id="api-uo-getworlditems"></a>
### [UO.GetWorldItems](JA-UO-Topic-search-Part-2#uo-getworlditems)

[検索](JA-UO-Topic-search)

ワールド アイテムまたは選択したコンテナの配列 ID を返します。


<a id="api-uo-isworldcellpassable"></a>
### [UO.IsWorldCellPassable](JA-UO-Topic-world-geometry-Part-2#uo-isworldcellpassable)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

隣接するワールド セルへの 1 つの遷移をチェックし、高さとともに通過可能フラグを返します。


<a id="api-uo-useworldobject"></a>
### [UO.UseWorldObject](JA-UO-Topic-items-Part-2#uo-useworldobject)

[アイテム](JA-UO-Topic-items)

serialOrName から GetObject を有効にし、UseObject を呼び出します。文字列名はオブジェクトのエイリアスであり、名前 graphic/type ではありません。
