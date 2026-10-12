[Українська](Runtime-API-29-Items) · [Русский](RU-Runtime-API-29-Items) · [English](EN-Runtime-API-29-Items) · [Deutsch](DE-Runtime-API-29-Items) · [Français](FR-Runtime-API-29-Items) · [Italiano](IT-Runtime-API-29-Items) · [Español](ES-Runtime-API-29-Items) · [繁體中文](ZH-TW-Runtime-API-29-Items) · [日本語](JA-Runtime-API-29-Items) · [한국어](KO-Runtime-API-29-Items)

# ランタイム API - アイテム

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-addtype"></a>
### [UO.AddType](JA-UO-Topic-items#uo-addtype)

[アイテム](JA-UO-Topic-items)

タイプのリストは、「オブジェクト タイプ」タブにあります。

<a id="api-uo-count"></a>
### [UO.Count](JA-UO-Topic-search#uo-count)

[検索](JA-UO-Topic-search)

キャラクターのバックパック (トップレベルのみ、サブコンテナなし) でタイプ ObjType のアイテムを検索し、スタック ( FindFullQuantity ) を含む合計数を返します。

<a id="api-uo-countex"></a>
### [UO.CountEx](JA-UO-Topic-search#uo-countex)

[検索](JA-UO-Topic-search)

指定されたコンテナー内でタイプ ObjType および色 Color を持つ項目を検索し (トップレベルのみ、サブコンテナーなし)、スタック ( FindFullQuantity ) を含む合計数を返します。

<a id="api-uo-countground"></a>
### [UO.CountGround](JA-UO-Topic-search#uo-countground)

[検索](JA-UO-Topic-search)

地上でタイプ ObjType のアイテムを検索し、スタック ( FindFullQuantity ) を含む合計数を返します。

<a id="api-uo-deleteobject"></a>
### [UO.DeleteObject](JA-UO-Topic-items#uo-deleteobject)

[アイテム](JA-UO-Topic-items)

保存されているオブジェクト名をランタイム テーブルから削除します。ゲーム世界からアイテムを削除しません。名前がない場合は、これを報告します。

<a id="api-uo-dragitem"></a>
### [UO.DragItem](JA-UO-Topic-items#uo-dragitem)

[アイテム](JA-UO-Topic-items)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-euo2type"></a>
### [UO.EUO2Type](JA-UO-Topic-conversion-compatibility#uo-euo2type)

[変換と互換性](JA-UO-Topic-conversion-compatibility)

文字エントリ EasyUO を数値識別子にデコードします。どちらのコマンドも DecodeEasyUoId を使用します。結果は int であり、16 進文字列ではありません。

<a id="api-uo-getfounditems"></a>
### [UO.GetFoundItems](JA-UO-Topic-search-Part-2#uo-getfounditems)

[検索](JA-UO-Topic-search)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getserial"></a>
### [UO.GetSerial](JA-UO-Topic-items#uo-getserial)

[アイテム](JA-UO-Topic-items)

オブジェクトパラメータ (デフォルトではプレイヤーキャラクター) シリーズを返します。

<a id="api-uo-gettype"></a>
### [UO.GetType](JA-UO-Topic-items#uo-gettype)

[アイテム](JA-UO-Topic-items)

指定された ObjID を持つオブジェクトのアート タイプ (アート ID) を返します。

<a id="api-uo-getwordcount"></a>
### [UO.GetWordCount](JA-UO-Topic-files-json-data#uo-getwordcount)

[ファイル / JSON / データ](JA-UO-Topic-files-json-data)

文字列の空でない部分の数を返します。区切り文字がない場合、区切り文字は空白文字になります。明示的に指定された空ではない文字列が正確な区切り文字として使用されます。

<a id="api-uo-isobjectexists"></a>
### [UO.IsObjectExists](JA-UO-Topic-items#uo-isobjectexists)

[アイテム](JA-UO-Topic-items)

指定された ID を持つオブジェクトがローカル オブジェクト キャッシュに存在する場合は true を返し、それ以外の場合は false を返します。

<a id="api-uo-lastobject"></a>
### [UO.LastObject](JA-UO-Topic-items#uo-lastobject)

[アイテム](JA-UO-Topic-items)

UseObject、UseType、または同様のメソッドを介して使用された最後のオブジェクトのシリアル番号 (ID) を返します。

<a id="api-uo-linecount"></a>
### [UO.LineCount](JA-UO-Topic-journal#uo-linecount)

[Journal](JA-UO-Topic-journal)

InJournal または InJournalBetweenTimes への最後の呼び出しで見つかった一致の数を返します。

<a id="api-uo-linemsgtype"></a>
### [UO.LineMsgType](JA-UO-Topic-journal#uo-linemsgtype)

[Journal](JA-UO-Topic-journal)

最後に見つかったログ エントリのメッセージ タイプを返します。

<a id="api-uo-linetype"></a>
### [UO.LineType](JA-UO-Topic-journal#uo-linetype)

[Journal](JA-UO-Topic-journal)

最後に見つかったログ エントリのタイプ コードを返します。

<a id="api-uo-makefakeitem"></a>
### [UO.MakeFakeItem](JA-UO-Topic-items#uo-makefakeitem)

[アイテム](JA-UO-Topic-items)

Creates or updates a **local client-side ground `Item`** through the ClassicUO `World` item collection. The item is made drawable, receives the requested graphic/hue/count and world coordinates, and uses the current player's Z coordinate. When `serial=0`, C# allocates a free local item serial automatically.

<a id="api-uo-receiveobjectname"></a>
### [UO.ReceiveObjectName](JA-UO-Topic-items-Part-2#uo-receiveobjectname)

[アイテム](JA-UO-Topic-items)

オブジェクトを 1 回クリックして名前を要求します。タイムアウトが指定されている場合は、少なくとも 25 ミリ秒を確認しながら、空でない名前が表示されるまで待機します。ミリ秒単位のタイムアウト。 2 番目の引数がなければ、長い待ち時間は発生しません。このコマンドは何も返しません。名前をGetNameと読みます。

<a id="api-uo-setbadobject"></a>
### [UO.SetBadObject](JA-UO-Topic-search-Part-2#uo-setbadobject)

[検索](JA-UO-Topic-search)

指定されたタイプと色のオブジェクトを、経路探索システムの指定された半径内で通行不能としてマークします。
