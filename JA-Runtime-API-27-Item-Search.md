[Українська](Runtime-API-27-Item-Search) · [Русский](RU-Runtime-API-27-Item-Search) · [English](EN-Runtime-API-27-Item-Search) · [Deutsch](DE-Runtime-API-27-Item-Search) · [Français](FR-Runtime-API-27-Item-Search) · [Italiano](IT-Runtime-API-27-Item-Search) · [Español](ES-Runtime-API-27-Item-Search) · [繁體中文](ZH-TW-Runtime-API-27-Item-Search) · [日本語](JA-Runtime-API-27-Item-Search) · [한국어](KO-Runtime-API-27-Item-Search)

# ランタイム API - 隠しオブジェクト

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-addfindlist"></a>
### [UO.AddFindList](JA-UO-Topic-search#uo-addfindlist)

[検索](JA-UO-Topic-search)

ルール type/hue を UO.FindList の名前付きセットに追加します。このセットでは、複数のタイプのオブジェクトまたはモバイルを繰り返し検索し、追加順にタイプの優先順位を設定できます。


<a id="api-uo-clearfindlist"></a>
### [UO.ClearFindList](JA-UO-Topic-search#uo-clearfindlist)

[検索](JA-UO-Topic-search)

現在のランタイムの 1 つの名前付き検索セット、またはすべてのセット AddFindList の定義を削除します。ルールが蓄積するのを防ぐためにフィルターを再構成する前に使用されます。


<a id="api-uo-deletefindlist"></a>
### [UO.DeleteFindList](JA-UO-Topic-search#uo-deletefindlist)

[検索](JA-UO-Topic-search)

指定されたリスト、list/type、または list/type/color プレフィックスに一致するすべての定義を削除します。残りの設定ルールを維持しながら、1 種類のアイテムまたは特定の hue を削除できます。


<a id="api-uo-findanytype"></a>
### [UO.FindAnyType](JA-UO-Topic-search#uo-findanytype)

[検索](JA-UO-Topic-search)

指定された graphic ボディの 1 つで最も近いロード済みの mobile を検索します。特定の種類の生き物を検索するために使用されます。このチームはチェストや地面にあるアイテムを探しません。FindType/FindList が必要です。


<a id="api-uo-findatcoord"></a>
### [UO.FindAtCoord](JA-UO-Topic-search#uo-findatcoord)

[検索](JA-UO-Topic-search)

現在のマップの 1 つの正確な X/Y タイル上でロードされたワールド オブジェクトを検索します。


<a id="api-uo-findcount"></a>
### [UO.FindCount](JA-UO-Topic-search#uo-findcount)

[検索](JA-UO-Topic-search)

ID が渡された場合、指定されたスタック内の 1 の数を読み取ります。引数のない形式は、最後の検索のオブジェクトの数という別の意味を保持します。


<a id="api-uo-findfullquantity"></a>
### [UO.FindFullQuantity](JA-UO-Topic-search#uo-findfullquantity)

[検索](JA-UO-Topic-search)

最後の検索スナップショット内のユニットの合計数を読み取ります。


<a id="api-uo-findlist"></a>
### [UO.FindList](JA-UO-Topic-search#uo-findlist)

[検索](JA-UO-Topic-search)

複数のtype/hueにまたがって、ダウンロードしたアイテムやモバイルを検索します。最初の serial を文字列として返し、FindItem、FindCount、GetFoundItems の順序付けされた結果全体を保存します。


<a id="api-uo-findman"></a>
### [UO.FindMan](JA-UO-Topic-search-Part-2#uo-findman)

[検索](JA-UO-Topic-search)

知名度、距離、身長、体格、および hue から 1 つの serial を見つけます。自動攻撃を行わずにターゲットを事前に選択するために使用されます。


<a id="api-uo-findnotoriety"></a>
### [UO.FindNotoriety](JA-UO-Topic-search-Part-2#uo-findnotoriety)

[検索](JA-UO-Topic-search)

別の mobile を 1 つずつ body/type と許可された悪名を探します。正しい態度を備えた特定の種類のキャラクターが必要な場合に適しています。高度な形状を使用すると、半径、高さ、hue を制限できます。これは単なるオブジェクトの選択であり、攻撃ではありません。


<a id="api-uo-findquantity"></a>
### [UO.FindQuantity](JA-UO-Topic-search-Part-2#uo-findquantity)

[検索](JA-UO-Topic-search)

最初の検索結果の現在の数量を読み取ります。


<a id="api-uo-findtype"></a>
### [UO.FindType](JA-UO-Topic-search-Part-2#uo-findtype)

[検索](JA-UO-Topic-search)

クライアントが既にダウンロードしたアイテムやキャラクターの中から検索します。タイプ、色、コンテナ、距離、および追加のフィルターによって検索できます。結果は、選択したオブジェクトの 16 進文字列 serial です。空の文字列は一致しないことを意味します。このコマンド自体はコンテナを開けたり、アイテムを拾ったり、見つけたターゲットを攻撃したりしません。


<a id="api-uo-findtypeex"></a>
### [UO.FindTypeEx](JA-UO-Topic-search-Part-2#uo-findtypeex)

[検索](JA-UO-Topic-search)

コンテナまたは地面で 1 つのグラフィックと色を検索し、見つかった 1 つ ID を返します。


<a id="api-uo-findvertical"></a>
### [UO.FindVertical](JA-UO-Topic-search-Part-2#uo-findvertical)

[検索](JA-UO-Topic-search)

デフォルトの検索で許可される高低差を読み取るか変更します。


<a id="api-uo-getfindedlist"></a>
### [UO.GetFindedList](JA-UO-Topic-search-Part-2#uo-getfindedlist)

[検索](JA-UO-Topic-search)

最後の通常検索のリスト ID のコピーを作成します。


<a id="api-uo-infofindlist"></a>
### [UO.InfoFindList](JA-UO-Topic-search-Part-2#uo-infofindlist)

[検索](JA-UO-Topic-search)

ローカルリスト AddFindList の内容を | で区切って出力します。隠しオブジェクトの検索を開始しません。
