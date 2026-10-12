[Українська](Runtime-API-37-Search-Filters) · [Русский](RU-Runtime-API-37-Search-Filters) · [English](EN-Runtime-API-37-Search-Filters) · [Deutsch](DE-Runtime-API-37-Search-Filters) · [Français](FR-Runtime-API-37-Search-Filters) · [Italiano](IT-Runtime-API-37-Search-Filters) · [Español](ES-Runtime-API-37-Search-Filters) · [繁體中文](ZH-TW-Runtime-API-37-Search-Filters) · [日本語](JA-Runtime-API-37-Search-Filters) · [한국어](KO-Runtime-API-37-Search-Filters)

# Runtime API — Search filters

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-addchatuserignore"></a>
### [UO.AddChatUserIgnore](EN-UO-Topic-speech-chat#uo-addchatuserignore)

[Speech & Chat](EN-UO-Topic-speech-chat)

Adds the mobile name to the list of ignored ones in chat.

<a id="api-uo-addgumpignorebyid"></a>
### [UO.AddGumpIgnoreByID](EN-UO-Topic-gumps#uo-addgumpignorebyid)

[Gump windows](EN-UO-Topic-gumps)

Adds ID gumpa to the ignore list.

<a id="api-uo-addgumpignorebyserial"></a>
### [UO.AddGumpIgnoreBySerial](EN-UO-Topic-gumps#uo-addgumpignorebyserial)

[Gump windows](EN-UO-Topic-gumps)

Adds the gump serial number to the list of ignored ones.

<a id="api-uo-addignorelist"></a>
### [UO.AddIgnoreList](EN-UO-Topic-search#uo-addignorelist)

[Search](EN-UO-Topic-search)

Adds the properties of the item to be searched to the specified list.

<a id="api-uo-addjournalignore"></a>
### [UO.AddJournalIgnore](EN-UO-Topic-journal#uo-addjournalignore)

[Journal](EN-UO-Topic-journal)

Adds a case-insensitive text filter to JournalManager of ClassicUO itself.

<a id="api-uo-clearchatuserignore"></a>
### [UO.ClearChatUserIgnore](EN-UO-Topic-speech-chat#uo-clearchatuserignore)

[Speech & Chat](EN-UO-Topic-speech-chat)

Clears the list of ignored usernames for incoming chat messages (the list populated via AddChatUserIgnore ).

<a id="api-uo-cleargumpsignore"></a>
### [UO.ClearGumpsIgnore](EN-UO-Topic-gumps#uo-cleargumpsignore)

[Gump windows](EN-UO-Topic-gumps)

Clears the list of ignored gumps by removing all entries added through AddGumpIgnoreByID and AddGumpIgnoreBySerial .

<a id="api-uo-clearignorelist"></a>
### [UO.ClearIgnoreList](EN-UO-Topic-search#uo-clearignorelist)

[Search](EN-UO-Topic-search)

Clears the specified ignore set for search.

<a id="api-uo-clearjournalignore"></a>
### [UO.ClearJournalIgnore](EN-UO-Topic-journal#uo-clearjournalignore)

[Journal](EN-UO-Topic-journal)

Clears the list of ignored log messages populated via AddJournalIgnore .

<a id="api-uo-deleteignorelist"></a>
### [UO.DeleteIgnoreList](EN-UO-Topic-search#uo-deleteignorelist)

[Search](EN-UO-Topic-search)

Removes the specified properties from the specified ignore set for the search.

<a id="api-uo-getignorelist"></a>
### [UO.GetIgnoreList](EN-UO-Topic-search-Part-2#uo-getignorelist)

[Search](EN-UO-Topic-search)

Returns the current ignore list (filled with Ignore , cleared with IgnoreReset ).

<a id="api-uo-ignore"></a>
### [UO.Ignore](EN-UO-Topic-search-Part-2#uo-ignore)

[Search](EN-UO-Topic-search)

Adds the specified object to the ignore list.

<a id="api-uo-ignoreoff"></a>
### [UO.IgnoreOff](EN-UO-Topic-search-Part-2#uo-ignoreoff)

[Search](EN-UO-Topic-search)

Removes the specified object from the ignore list, making it visible again to search operations.

<a id="api-uo-ignorereset"></a>
### [UO.IgnoreReset](EN-UO-Topic-search-Part-2#uo-ignorereset)

[Search](EN-UO-Topic-search)

Clears the entire ignore list, making all previously ignored objects visible to search operations again.

<a id="api-uo-selectignorelist"></a>
### [UO.SelectIgnoreList](EN-UO-Topic-search-Part-2#uo-selectignorelist)

[Search](EN-UO-Topic-search)

Selects the specified ignore list for later use in search functions.
