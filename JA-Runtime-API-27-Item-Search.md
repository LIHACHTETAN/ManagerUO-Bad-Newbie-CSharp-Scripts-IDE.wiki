[Українська](Runtime-API-27-Item-Search) · [Русский](RU-Runtime-API-27-Item-Search) · [English](EN-Runtime-API-27-Item-Search) · [Deutsch](DE-Runtime-API-27-Item-Search) · [Français](FR-Runtime-API-27-Item-Search) · [Italiano](IT-Runtime-API-27-Item-Search) · [Español](ES-Runtime-API-27-Item-Search) · [繁體中文](ZH-TW-Runtime-API-27-Item-Search) · [日本語](JA-Runtime-API-27-Item-Search) · [한국어](KO-Runtime-API-27-Item-Search)

# ランタイム API - 隠しオブジェクト

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-addfindlist"></a>
### [UO.AddFindList](JA-API-UO-AddFindList)

[検索](JA-UO-Topic-search)

検索する項目のプロパティを指定されたリストに追加します。

<a id="api-uo-clearfindlist"></a>
### [UO.ClearFindList](JA-API-UO-ClearFindList)

[検索](JA-UO-Topic-search)

指定された検索セットをクリアします。

<a id="api-uo-deletefindlist"></a>
### [UO.DeleteFindList](JA-API-UO-DeleteFindList)

[検索](JA-UO-Topic-search)

指定された検索セットから指定されたプロパティを削除します。

<a id="api-uo-findanytype"></a>
### [UO.FindAnyType](JA-API-UO-FindAnyType)

[検索](JA-UO-Topic-search)

1 つ以上の body/graphic によって、最も近いロード済み CHARACTER (mobile) を検索します。この実装では、アイテム、ゴールド、コンテナの内容は分類されません。結果がない場合は、serial、または 0 を返します。 2 から 32 までの引数を受け入れます: 距離と最大 31 の値 type;文字列/配列内の結合されたマスクがサポートされています。距離と Ignore が考慮され、結果は距離と serial で並べ替えられます。あなたのキャラクターは自動的に除外されません。これは結果の配列ではありません。

<a id="api-uo-findatcoord"></a>
### [UO.FindAtCoord](JA-API-UO-FindAtCoord)

[検索](JA-UO-Topic-search)

指定されたワールド座標 ( X 、 Y ) にあるすべてのオブジェクトを検索し、最後に見つかったオブジェクトの ID を返します。

<a id="api-uo-findcount"></a>
### [UO.FindCount](JA-API-UO-FindCount)

[検索](JA-UO-Topic-search)

FindType 、 FindTypeEx または FindTypesArrayEx への最後の呼び出し以降に見つかった項目の数を返します。

<a id="api-uo-findfullquantity"></a>
### [UO.FindFullQuantity](JA-API-UO-FindFullQuantity)

[検索](JA-UO-Topic-search)

スタックの内容を含む、最後の検索以降に見つかったアイテムの合計数を返します。

<a id="api-uo-findlist"></a>
### [UO.FindList](JA-API-UO-FindList)

[検索](JA-UO-Topic-search)

実行時状態で作成された名前付きリストを解決し、FindType/FindNotoriety で使用されるのと同じ検索コアを実行します。リスト名は数値 type string として扱われません。

<a id="api-uo-findman"></a>
### [UO.FindMan](JA-API-UO-FindMan)

[検索](JA-UO-Topic-search)

Scans loaded mobiles only and applies notoriety, distance, nearest, Z/body/color/self and Ignore filters supported by the selected overload.

<a id="api-uo-findnotoriety"></a>
### [UO.FindNotoriety](JA-API-UO-FindNotoriety)

[検索](JA-UO-Topic-search)

Scans loaded World.Mobiles using the real Mobile.Notoriety field, body/type, distance/Z and Ignore rules. The registered result uses first-match semantics unless nearest ordering is requested.

<a id="api-uo-findquantity"></a>
### [UO.FindQuantity](JA-API-UO-FindQuantity)

[検索](JA-UO-Topic-search)

最後に見つかった項目のスタック サイズ (カウント) を返します。

<a id="api-uo-findtype"></a>
### [UO.FindType](JA-API-UO-FindType)

[検索](JA-UO-Topic-search)

要求された type/color/container およびオプションの距離/悪名/最近接フィルターに対して共有検索コアを実行します。 Ignore、FindDistance、および FindVertical は、オーバーロードによって明示的に置き換えられない場合には尊重されます。

<a id="api-uo-findtypeex"></a>
### [UO.FindTypeEx](JA-API-UO-FindTypeEx)

[検索](JA-UO-Topic-search)

指定された Container 内で、指定されたタイプ ObjType と色 Color を持つオブジェクトを検索します。

<a id="api-uo-findvertical"></a>
### [UO.FindVertical](JA-API-UO-FindVertical)

[検索](JA-UO-Topic-search)

オーバーロードが独自の明示的な Z 制限を提供しない場合に、`FindType`、`FindTypeEx`、`FindTypesArrayEx` などのground ベースの検索コア操作で使用される共有垂直許容値を取得または設定します。デフォルトのプロファイル/ランタイム値は **2** です。

<a id="api-uo-getfindedlist"></a>
### [UO.GetFindedList](JA-API-UO-GetFindedList)

[検索](JA-UO-Topic-search)

Returns the found-list data directly as a C# Array. This adapts the historical Pascal var/out parameter instead of pretending to mutate an input argument.

<a id="api-uo-infofindlist"></a>
### [UO.InfoFindList](JA-API-UO-InfoFindList)

[検索](JA-UO-Topic-search)

ローカルリスト AddFindList の内容を | で区切って出力します。隠しオブジェクトの検索を開始しません。
