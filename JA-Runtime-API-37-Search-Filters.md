[Українська](Runtime-API-37-Search-Filters) · [Русский](RU-Runtime-API-37-Search-Filters) · [English](EN-Runtime-API-37-Search-Filters) · [Deutsch](DE-Runtime-API-37-Search-Filters) · [Français](FR-Runtime-API-37-Search-Filters) · [Italiano](IT-Runtime-API-37-Search-Filters) · [Español](ES-Runtime-API-37-Search-Filters) · [繁體中文](ZH-TW-Runtime-API-37-Search-Filters) · [日本語](JA-Runtime-API-37-Search-Filters) · [한국어](KO-Runtime-API-37-Search-Filters)

# ランタイム API — 検索フィルター

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-addchatuserignore"></a>
### [UO.AddChatUserIgnore](JA-UO-Topic-speech-chat#uo-addchatuserignore)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

チャットで無視されるもののリストにモバイル名を追加します。

<a id="api-uo-addgumpignorebyid"></a>
### [UO.AddGumpIgnoreByID](JA-UO-Topic-gumps#uo-addgumpignorebyid)

[Gump ウィンドウ](JA-UO-Topic-gumps)

ID ガンパを無視リストに追加します。

<a id="api-uo-addgumpignorebyserial"></a>
### [UO.AddGumpIgnoreBySerial](JA-UO-Topic-gumps#uo-addgumpignorebyserial)

[Gump ウィンドウ](JA-UO-Topic-gumps)

無視されるもののリストにガンプのシリアル番号を追加します。

<a id="api-uo-addignorelist"></a>
### [UO.AddIgnoreList](JA-UO-Topic-search#uo-addignorelist)

[検索](JA-UO-Topic-search)

検索する項目のプロパティを指定されたリストに追加します。

<a id="api-uo-addjournalignore"></a>
### [UO.AddJournalIgnore](JA-UO-Topic-journal#uo-addjournalignore)

[Journal](JA-UO-Topic-journal)

ClassicUO 自体の JournalManager に大文字と小文字を区別しないテキスト フィルターを追加します。

<a id="api-uo-clearchatuserignore"></a>
### [UO.ClearChatUserIgnore](JA-UO-Topic-speech-chat#uo-clearchatuserignore)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

受信チャット メッセージの無視されたユーザー名のリスト ( AddChatUserIgnore を介して入力されたリスト) をクリアします。

<a id="api-uo-cleargumpsignore"></a>
### [UO.ClearGumpsIgnore](JA-UO-Topic-gumps#uo-cleargumpsignore)

[Gump ウィンドウ](JA-UO-Topic-gumps)

AddGumpIgnoreByID および AddGumpIgnoreBySerial によって追加されたすべてのエントリを削除して、無視されたガンプのリストをクリアします。

<a id="api-uo-clearignorelist"></a>
### [UO.ClearIgnoreList](JA-UO-Topic-search#uo-clearignorelist)

[検索](JA-UO-Topic-search)

指定された検索用無視セットをクリアします。

<a id="api-uo-clearjournalignore"></a>
### [UO.ClearJournalIgnore](JA-UO-Topic-journal#uo-clearjournalignore)

[Journal](JA-UO-Topic-journal)

AddJournalIgnore を介して設定された無視されたログ メッセージのリストをクリアします。

<a id="api-uo-deleteignorelist"></a>
### [UO.DeleteIgnoreList](JA-UO-Topic-search#uo-deleteignorelist)

[検索](JA-UO-Topic-search)

指定された検索用の無視セットから指定されたプロパティを削除します。

<a id="api-uo-getignorelist"></a>
### [UO.GetIgnoreList](JA-UO-Topic-search-Part-2#uo-getignorelist)

[検索](JA-UO-Topic-search)

現在の無視リストを返します ( Ignore で埋められ、 IgnoreReset でクリアされます)。

<a id="api-uo-ignore"></a>
### [UO.Ignore](JA-UO-Topic-search-Part-2#uo-ignore)

[検索](JA-UO-Topic-search)

指定されたオブジェクトを無視リストに追加します。

<a id="api-uo-ignoreoff"></a>
### [UO.IgnoreOff](JA-UO-Topic-search-Part-2#uo-ignoreoff)

[検索](JA-UO-Topic-search)

指定されたオブジェクトを無視リストから削除し、検索操作に再度表示できるようにします。

<a id="api-uo-ignorereset"></a>
### [UO.IgnoreReset](JA-UO-Topic-search-Part-2#uo-ignorereset)

[検索](JA-UO-Topic-search)

無視リスト全体をクリアし、以前に無視されたすべてのオブジェクトを再び検索操作に表示できるようにします。

<a id="api-uo-selectignorelist"></a>
### [UO.SelectIgnoreList](JA-UO-Topic-search-Part-2#uo-selectignorelist)

[検索](JA-UO-Topic-search)

後で検索機能で使用するために、指定された無視リストを選択します。
