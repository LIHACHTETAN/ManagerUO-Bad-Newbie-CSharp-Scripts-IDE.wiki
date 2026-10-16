[Українська](Runtime-API-29-Items) · [Русский](RU-Runtime-API-29-Items) · [English](EN-Runtime-API-29-Items) · [Deutsch](DE-Runtime-API-29-Items) · [Français](FR-Runtime-API-29-Items) · [Italiano](IT-Runtime-API-29-Items) · [Español](ES-Runtime-API-29-Items) · [繁體中文](ZH-TW-Runtime-API-29-Items) · [日本語](JA-Runtime-API-29-Items) · [한국어](KO-Runtime-API-29-Items)

# ランタイム API - アイテム

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-addtype"></a>
### [UO.AddType](JA-UO-Topic-items#uo-addtype)

[アイテム](JA-UO-Topic-items)

アイテムまたは本体グラフィック タイプ mobile のフレンドリ名を保存します。たとえば、UO.AddType("bandage", 0x0E21) の後には、各行で数値 type を繰り返さなくても、「bandage」という名前で包帯を検索または使用できます。これは、名前 → グラフィック マッピングを設定することであり、項目を作成したり、特定の ID を記憶したりするものではありません。


<a id="api-uo-count"></a>
### [UO.Count](JA-UO-Topic-search#uo-count)

[検索](JA-UO-Topic-search)

検索を実行し、見つかったアイテムの単位を集計します。


<a id="api-uo-countex"></a>
### [UO.CountEx](JA-UO-Topic-search#uo-countex)

[検索](JA-UO-Topic-search)

検索を実行し、見つかったアイテムの単位を集計します。


<a id="api-uo-countground"></a>
### [UO.CountGround](JA-UO-Topic-search#uo-countground)

[検索](JA-UO-Topic-search)

検索を実行し、見つかったアイテムの単位を集計します。


<a id="api-uo-deleteobject"></a>
### [UO.DeleteObject](JA-UO-Topic-items#uo-deleteobject)

[アイテム](JA-UO-Topic-items)

保存されているオブジェクト名をランタイム テーブルから削除します。


<a id="api-uo-dragitem"></a>
### [UO.DragItem](JA-UO-Topic-items#uo-dragitem)

[アイテム](JA-UO-Topic-items)

特定のアイテムを選択し、それをこのランタイム DropItem のために記憶します。


<a id="api-uo-euo2type"></a>
### [UO.EUO2Type](JA-UO-Topic-conversion-compatibility#uo-euo2type)

[変換と互換性](JA-UO-Topic-conversion-compatibility)

EasyUO リテラル表記を基数 26 で A=0 でデコードします。


<a id="api-uo-getfounditems"></a>
### [UO.GetFoundItems](JA-UO-Topic-search-Part-2#uo-getfounditems)

[検索](JA-UO-Topic-search)

最後の通常検索のリスト ID のコピーを作成します。


<a id="api-uo-getserial"></a>
### [UO.GetSerial](JA-UO-Topic-items#uo-getserial)

[アイテム](JA-UO-Topic-items)

オブジェクト名をその serial に解決し、serial を 16 進文字列としてフォーマットします。


<a id="api-uo-gettype"></a>
### [UO.GetType](JA-UO-Topic-items#uo-gettype)

[アイテム](JA-UO-Topic-items)

項目の数値 graphic または文字の body を読み取ります。


<a id="api-uo-getwordcount"></a>
### [UO.GetWordCount](JA-UO-Topic-files-json-data#uo-getwordcount)

[ファイル / JSON / データ](JA-UO-Topic-files-json-data)

空ではないテキストフィールドをカウントします。解析する前に座標の数を確認し、リストの列挙の境界を決定できます。


<a id="api-uo-isobjectexists"></a>
### [UO.IsObjectExists](JA-UO-Topic-items#uo-isobjectexists)

[アイテム](JA-UO-Topic-items)

クライアントのローカル環境に削除されていないオブジェクトが存在するかどうかを確認します。


<a id="api-uo-lastobject"></a>
### [UO.LastObject](JA-UO-Topic-items#uo-lastobject)

[アイテム](JA-UO-Topic-items)

最後に使用されたオブジェクトのserialを読み取ります。


<a id="api-uo-linecount"></a>
### [UO.LineCount](JA-UO-Topic-journal#uo-linecount)

[Journal](JA-UO-Topic-journal)

最後の検索から一致する行の数を読み取ります。


<a id="api-uo-linemsgtype"></a>
### [UO.LineMsgType](JA-UO-Topic-journal#uo-linemsgtype)

[Journal](JA-UO-Topic-journal)

選択したログ エントリのネットワーク メッセージ タイプを返します。


<a id="api-uo-linetype"></a>
### [UO.LineType](JA-UO-Topic-journal#uo-linetype)

[Journal](JA-UO-Topic-journal)

選択したログ エントリのテキスト カテゴリを返します。


<a id="api-uo-makefakeitem"></a>
### [UO.MakeFakeItem](JA-UO-Topic-items#uo-makefakeitem)

[アイテム](JA-UO-Topic-items)

ローカル クライアント アイテムのみを作成または変更します。


<a id="api-uo-receiveobjectname"></a>
### [UO.ReceiveObjectName](JA-UO-Topic-items-Part-2#uo-receiveobjectname)

[アイテム](JA-UO-Topic-items)

シングルクリック要求でオブジェクトの名前を要求します。


<a id="api-uo-setbadobject"></a>
### [UO.SetBadObject](JA-UO-Topic-search-Part-2#uo-setbadobject)

[検索](JA-UO-Topic-search)

次のルートから除外し、graphic と hue で選択されたロードされたワールド オブジェクトの周囲のセルのパスをクエリします。
