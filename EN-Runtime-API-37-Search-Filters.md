[Українська](Runtime-API-37-Search-Filters) · [Русский](RU-Runtime-API-37-Search-Filters) · [English](EN-Runtime-API-37-Search-Filters) · [Deutsch](DE-Runtime-API-37-Search-Filters) · [Français](FR-Runtime-API-37-Search-Filters) · [Italiano](IT-Runtime-API-37-Search-Filters) · [Español](ES-Runtime-API-37-Search-Filters) · [繁體中文](ZH-TW-Runtime-API-37-Search-Filters) · [日本語](JA-Runtime-API-37-Search-Filters) · [한국어](KO-Runtime-API-37-Search-Filters)

# Runtime API — Search filters

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-addchatuserignore"></a>
### [UO.AddChatUserIgnore](EN-API-UO-AddChatUserIgnore)

[Speech & Chat](EN-UO-Topic-speech-chat)

Adds the mobile name to the list of ignored ones in chat.

<a id="api-uo-addgumpignorebyid"></a>
### [UO.AddGumpIgnoreByID](EN-API-UO-AddGumpIgnoreByID)

[Gump windows](EN-UO-Topic-gumps)

Adds ID gumpa to the ignore list.

<a id="api-uo-addgumpignorebyserial"></a>
### [UO.AddGumpIgnoreBySerial](EN-API-UO-AddGumpIgnoreBySerial)

[Gump windows](EN-UO-Topic-gumps)

Adds the gump serial number to the list of ignored ones.

<a id="api-uo-addignorelist"></a>
### [UO.AddIgnoreList](EN-API-UO-AddIgnoreList)

[Search](EN-UO-Topic-search)

Adds the properties of the item to be searched to the specified list.

<a id="api-uo-addjournalignore"></a>
### [UO.AddJournalIgnore](EN-API-UO-AddJournalIgnore)

[Journal](EN-UO-Topic-journal)

Adds a case-insensitive text filter to JournalManager of ClassicUO itself.

<a id="api-uo-clearchatuserignore"></a>
### [UO.ClearChatUserIgnore](EN-API-UO-ClearChatUserIgnore)

[Speech & Chat](EN-UO-Topic-speech-chat)

Clears the list of ignored usernames for incoming chat messages (the list populated via AddChatUserIgnore ).

<a id="api-uo-cleargumpsignore"></a>
### [UO.ClearGumpsIgnore](EN-API-UO-ClearGumpsIgnore)

[Gump windows](EN-UO-Topic-gumps)

Clears the list of ignored gumps by removing all entries added through AddGumpIgnoreByID and AddGumpIgnoreBySerial .

<a id="api-uo-clearignorelist"></a>
### [UO.ClearIgnoreList](EN-API-UO-ClearIgnoreList)

[Search](EN-UO-Topic-search)

Clears the specified ignore set for search.

<a id="api-uo-clearjournalignore"></a>
### [UO.ClearJournalIgnore](EN-API-UO-ClearJournalIgnore)

[Journal](EN-UO-Topic-journal)

Clears the list of ignored log messages populated via AddJournalIgnore .

<a id="api-uo-deleteignorelist"></a>
### [UO.DeleteIgnoreList](EN-API-UO-DeleteIgnoreList)

[Search](EN-UO-Topic-search)

Removes the specified properties from the specified ignore set for the search.

<a id="api-uo-getignorelist"></a>
### [UO.GetIgnoreList](EN-API-UO-GetIgnoreList)

[Search](EN-UO-Topic-search)

Returns the current ignore list (filled with Ignore , cleared with IgnoreReset ).

<a id="api-uo-ignore"></a>
### [UO.Ignore](EN-API-UO-Ignore)

[Search](EN-UO-Topic-search)

Adds the specified object to the ignore list.

<a id="api-uo-ignoreoff"></a>
### [UO.IgnoreOff](EN-API-UO-IgnoreOff)

[Search](EN-UO-Topic-search)

Removes the specified object from the ignore list, making it visible again to search operations.

<a id="api-uo-ignorereset"></a>
### [UO.IgnoreReset](EN-API-UO-IgnoreReset)

[Search](EN-UO-Topic-search)

Clears the entire ignore list, making all previously ignored objects visible to search operations again.

<a id="api-uo-selectignorelist"></a>
### [UO.SelectIgnoreList](EN-API-UO-SelectIgnoreList)

[Search](EN-UO-Topic-search)

Selects the specified ignore list for later use in search functions.
