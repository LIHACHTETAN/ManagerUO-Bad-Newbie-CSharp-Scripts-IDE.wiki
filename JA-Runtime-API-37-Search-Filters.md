[Українська](Runtime-API-37-Search-Filters) · [Русский](RU-Runtime-API-37-Search-Filters) · [English](EN-Runtime-API-37-Search-Filters) · [Deutsch](DE-Runtime-API-37-Search-Filters) · [Français](FR-Runtime-API-37-Search-Filters) · [Italiano](IT-Runtime-API-37-Search-Filters) · [Español](ES-Runtime-API-37-Search-Filters) · [繁體中文](ZH-TW-Runtime-API-37-Search-Filters) · [日本語](JA-Runtime-API-37-Search-Filters) · [한국어](KO-Runtime-API-37-Search-Filters)

# ランタイム API — 検索フィルター

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-addchatuserignore"></a>
### [UO.AddChatUserIgnore](JA-UO-Topic-speech-chat#uo-addchatuserignore)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

送信者の名前をローカルのログ メッセージ フィルタリング リストに追加します。フィルターはこのクライアント上で動作し、サーバーにリクエストを送信しません。


<a id="api-uo-addgumpignorebyid"></a>
### [UO.AddGumpIgnoreByID](JA-UO-Topic-gumps#uo-addgumpignorebyid)

[Gump ウィンドウ](JA-UO-Topic-gumps)

`UO.GetGumpInfo` によって使用されるローカル例外リストに数値 ID ガンプを追加します。


<a id="api-uo-addgumpignorebyserial"></a>
### [UO.AddGumpIgnoreBySerial](JA-UO-Topic-gumps#uo-addgumpignorebyserial)

[Gump ウィンドウ](JA-UO-Topic-gumps)

`UO.GetGumpInfo` によって使用されるローカル例外リストに serial ガンプを追加します。


<a id="api-uo-addignorelist"></a>
### [UO.AddIgnoreList](JA-UO-Topic-search#uo-addignorelist)

[検索](JA-UO-Topic-search)

検索時にスキップする必要があるものの名​​前付きセットを準備します。たとえば、金を選択しない、または特定の色のものを選択しないでください。ルールは type と hue によって指定されるため、後で出現するオブジェクトを含むすべての適切なオブジェクトに適用されます。設定後、SelectIgnoreList経由でダイヤルできるようにしてください。


<a id="api-uo-addjournalignore"></a>
### [UO.AddJournalIgnore](JA-UO-Topic-journal#uo-addjournalignore)

[Journal](JA-UO-Topic-journal)

ClassicUO ゲーム ログ エントリ用のローカル テキスト フィルターを追加します。


<a id="api-uo-clearchatuserignore"></a>
### [UO.ClearChatUserIgnore](JA-UO-Topic-speech-chat#uo-clearchatuserignore)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

大文字と小文字を区別しない送信者名フィルター JournalManager をすべて削除します。


<a id="api-uo-cleargumpsignore"></a>
### [UO.ClearGumpsIgnore](JA-UO-Topic-gumps#uo-cleargumpsignore)

[Gump ウィンドウ](JA-UO-Topic-gumps)

無視されたガンプ ID とガンプ serial ランタイムの両方のセットをクリアします。


<a id="api-uo-clearignorelist"></a>
### [UO.ClearIgnoreList](JA-UO-Topic-search#uo-clearignorelist)

[検索](JA-UO-Topic-search)

検索例外をリセットします。名前付き - type/hue の 1 セットのみ。引数なし - すべての名前付きセットと、Ignore を通じて追加されたすべての serial。クリーンなルールで新しい並べ替えを開始すると便利です。


<a id="api-uo-clearjournalignore"></a>
### [UO.ClearJournalIgnore](JA-UO-Topic-journal#uo-clearjournalignore)

[Journal](JA-UO-Topic-journal)

すべてのテキスト フィルター JournalManager を削除します。


<a id="api-uo-deleteignorelist"></a>
### [UO.DeleteIgnoreList](JA-UO-Topic-search#uo-deleteignorelist)

[検索](JA-UO-Topic-search)

名前付きフィルター全体、またはそのフィルター内で選択されたルールを削除します。他の例外を除いて、特定の type または hue を検索に戻す必要がある場合に使用します。


<a id="api-uo-getignorelist"></a>
### [UO.GetIgnoreList](JA-UO-Topic-search-Part-2#uo-getignorelist)

[検索](JA-UO-Topic-search)

Ignore を介して serial フィルターに追加された特定の ID を表示します。どのアイテムがすでに処理され、再検索から除外されているかを確認するのに役立ちます。 AddIgnoreList の名前付きルール type/hue は、この配列には含まれません。


<a id="api-uo-ignore"></a>
### [UO.Ignore](JA-UO-Topic-search-Part-2#uo-ignore)

[検索](JA-UO-Topic-search)

通常の検索無視リストに serial を追加または削除します。


<a id="api-uo-ignoreoff"></a>
### [UO.IgnoreOff](JA-UO-Topic-search-Part-2#uo-ignoreoff)

[検索](JA-UO-Topic-search)

通常の無視リストから 1 つの serial を削除します。


<a id="api-uo-ignorereset"></a>
### [UO.IgnoreReset](JA-UO-Topic-search-Part-2#uo-ignorereset)

[検索](JA-UO-Topic-search)

無視されたserialの通常リストをクリアします。


<a id="api-uo-selectignorelist"></a>
### [UO.SelectIgnoreList](JA-UO-Topic-search-Part-2#uo-selectignorelist)

[検索](JA-UO-Topic-search)

アクティブな名前付き検索フィルターを切り替えます。保存されたルールを削除せずに、マイニング、ソート、ターゲティングの間で例外セットを変更すると便利です。このコマンドは検索自体を実行しません。
