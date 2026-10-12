[Українська](Runtime-API-27-Item-Search) · [Русский](RU-Runtime-API-27-Item-Search) · [English](EN-Runtime-API-27-Item-Search) · [Deutsch](DE-Runtime-API-27-Item-Search) · [Français](FR-Runtime-API-27-Item-Search) · [Italiano](IT-Runtime-API-27-Item-Search) · [Español](ES-Runtime-API-27-Item-Search) · [繁體中文](ZH-TW-Runtime-API-27-Item-Search) · [日本語](JA-Runtime-API-27-Item-Search) · [한국어](KO-Runtime-API-27-Item-Search)

# ランタイム API - 隠しオブジェクト

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-addfindlist"></a>
### [UO.AddFindList](JA-UO-Topic-search#uo-addfindlist)

[検索](JA-UO-Topic-search)

検索する項目のプロパティを指定されたリストに追加します。

<a id="api-uo-clearfindlist"></a>
### [UO.ClearFindList](JA-UO-Topic-search#uo-clearfindlist)

[検索](JA-UO-Topic-search)

指定された検索セットをクリアします。

<a id="api-uo-deletefindlist"></a>
### [UO.DeleteFindList](JA-UO-Topic-search#uo-deletefindlist)

[検索](JA-UO-Topic-search)

指定された検索セットから指定されたプロパティを削除します。

<a id="api-uo-findanytype"></a>
### [UO.FindAnyType](JA-UO-Topic-search#uo-findanytype)

[検索](JA-UO-Topic-search)

1 つ以上の body/graphic によって、最も近いロード済み CHARACTER (mobile) を検索します。この実装では、アイテム、ゴールド、コンテナの内容は分類されません。結果がない場合は、serial、または 0 を返します。 2 から 32 までの引数を受け入れます: 距離と最大 31 の値 type;文字列/配列内の結合されたマスクがサポートされています。距離と Ignore が考慮され、結果は距離と serial で並べ替えられます。あなたのキャラクターは自動的に除外されません。これは結果の配列ではありません。

<a id="api-uo-findatcoord"></a>
### [UO.FindAtCoord](JA-UO-Topic-search#uo-findatcoord)

[検索](JA-UO-Topic-search)

指定されたワールド座標 ( X 、 Y ) にあるすべてのオブジェクトを検索し、最後に見つかったオブジェクトの ID を返します。

<a id="api-uo-findcount"></a>
### [UO.FindCount](JA-UO-Topic-search#uo-findcount)

[検索](JA-UO-Topic-search)

FindType 、 FindTypeEx または FindTypesArrayEx への最後の呼び出し以降に見つかった項目の数を返します。

<a id="api-uo-findfullquantity"></a>
### [UO.FindFullQuantity](JA-UO-Topic-search#uo-findfullquantity)

[検索](JA-UO-Topic-search)

スタックの内容を含む、最後の検索以降に見つかったアイテムの合計数を返します。

<a id="api-uo-findlist"></a>
### [UO.FindList](JA-UO-Topic-search#uo-findlist)

[検索](JA-UO-Topic-search)

実行時状態で作成された名前付きリストを解決し、FindType/FindNotoriety で使用されるのと同じ検索コアを実行します。リスト名は数値 type string として扱われません。

<a id="api-uo-findman"></a>
### [UO.FindMan](JA-UO-Topic-search-Part-2#uo-findman)

[検索](JA-UO-Topic-search)

Scans loaded mobiles only and applies notoriety, distance, nearest, Z/body/color/self and Ignore filters supported by the selected overload.

<a id="api-uo-findnotoriety"></a>
### [UO.FindNotoriety](JA-UO-Topic-search-Part-2#uo-findnotoriety)

[検索](JA-UO-Topic-search)

Scans loaded World.Mobiles using the real Mobile.Notoriety field, body/type, distance/Z and Ignore rules. The registered result uses first-match semantics unless nearest ordering is requested.

<a id="api-uo-findquantity"></a>
### [UO.FindQuantity](JA-UO-Topic-search-Part-2#uo-findquantity)

[検索](JA-UO-Topic-search)

最後に見つかった項目のスタック サイズ (カウント) を返します。

<a id="api-uo-findtype"></a>
### [UO.FindType](JA-UO-Topic-search-Part-2#uo-findtype)

[検索](JA-UO-Topic-search)

要求された type/color/container およびオプションの距離/悪名/最近接フィルターに対して共有検索コアを実行します。 Ignore、FindDistance、および FindVertical は、オーバーロードによって明示的に置き換えられない場合には尊重されます。

<a id="api-uo-findtypeex"></a>
### [UO.FindTypeEx](JA-UO-Topic-search-Part-2#uo-findtypeex)

[検索](JA-UO-Topic-search)

指定された Container 内で、指定されたタイプ ObjType と色 Color を持つオブジェクトを検索します。

<a id="api-uo-findvertical"></a>
### [UO.FindVertical](JA-UO-Topic-search-Part-2#uo-findvertical)

[検索](JA-UO-Topic-search)

オーバーロードが独自の明示的な Z 制限を提供しない場合に、`FindType`、`FindTypeEx`、`FindTypesArrayEx` などのground ベースの検索コア操作で使用される共有垂直許容値を取得または設定します。デフォルトのプロファイル/ランタイム値は **2** です。

<a id="api-uo-getfindedlist"></a>
### [UO.GetFindedList](JA-UO-Topic-search-Part-2#uo-getfindedlist)

[検索](JA-UO-Topic-search)

Returns the found-list data directly as a C# Array. This adapts the historical Pascal var/out parameter instead of pretending to mutate an input argument.

<a id="api-uo-infofindlist"></a>
### [UO.InfoFindList](JA-UO-Topic-search-Part-2#uo-infofindlist)

[検索](JA-UO-Topic-search)

ローカルリスト AddFindList の内容を | で区切って出力します。隠しオブジェクトの検索を開始しません。
