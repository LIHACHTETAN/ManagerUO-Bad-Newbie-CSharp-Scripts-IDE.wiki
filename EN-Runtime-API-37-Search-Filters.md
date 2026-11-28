[Українська](Runtime-API-37-Search-Filters) · [Русский](RU-Runtime-API-37-Search-Filters) · [English](EN-Runtime-API-37-Search-Filters) · [Deutsch](DE-Runtime-API-37-Search-Filters) · [Français](FR-Runtime-API-37-Search-Filters) · [Italiano](IT-Runtime-API-37-Search-Filters) · [Español](ES-Runtime-API-37-Search-Filters) · [繁體中文](ZH-TW-Runtime-API-37-Search-Filters) · [日本語](JA-Runtime-API-37-Search-Filters) · [한국어](KO-Runtime-API-37-Search-Filters)

# Runtime API — Search filters

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-addchatuserignore"></a>
### [UO.AddChatUserIgnore](EN-UO-Topic-speech-chat#uo-addchatuserignore)

[Speech & Chat](EN-UO-Topic-speech-chat)

Adds the sender's name to the local log message filtering list. The filter operates on this client and does not send a request to the server.


<a id="api-uo-addgumpignorebyid"></a>
### [UO.AddGumpIgnoreByID](EN-UO-Topic-gumps#uo-addgumpignorebyid)

[Gump windows](EN-UO-Topic-gumps)

Adds the numeric ID gump to the local exception list used by `UO.GetGumpInfo`.


<a id="api-uo-addgumpignorebyserial"></a>
### [UO.AddGumpIgnoreBySerial](EN-UO-Topic-gumps#uo-addgumpignorebyserial)

[Gump windows](EN-UO-Topic-gumps)

Adds serial gump to the local exception list used by `UO.GetGumpInfo`.


<a id="api-uo-addignorelist"></a>
### [UO.AddIgnoreList](EN-UO-Topic-search#uo-addignorelist)

[Search](EN-UO-Topic-search)

Prepares a named set of things that should be skipped when searching: for example, do not select gold or do not select things of a certain color. The rule is specified by type and hue, so it applies to all suitable objects, including those that appear later. After setting, enable dialing via SelectIgnoreList.


<a id="api-uo-addjournalignore"></a>
### [UO.AddJournalIgnore](EN-UO-Topic-journal#uo-addjournalignore)

[Journal](EN-UO-Topic-journal)

Adds a local text filter for ClassicUO game log entries.


<a id="api-uo-clearchatuserignore"></a>
### [UO.ClearChatUserIgnore](EN-UO-Topic-speech-chat#uo-clearchatuserignore)

[Speech & Chat](EN-UO-Topic-speech-chat)

Removes all case-insensitive sender name filters JournalManager.


<a id="api-uo-cleargumpsignore"></a>
### [UO.ClearGumpsIgnore](EN-UO-Topic-gumps#uo-cleargumpsignore)

[Gump windows](EN-UO-Topic-gumps)

Clears both sets of ignored gump ID and gump serial runtime.


<a id="api-uo-clearignorelist"></a>
### [UO.ClearIgnoreList](EN-UO-Topic-search#uo-clearignorelist)

[Search](EN-UO-Topic-search)

Resets search exceptions. With a name - only one set of type/hue. Without arguments - all named sets and all serial added via Ignore. It is useful to start a new sort with clean rules.


<a id="api-uo-clearjournalignore"></a>
### [UO.ClearJournalIgnore](EN-UO-Topic-journal#uo-clearjournalignore)

[Journal](EN-UO-Topic-journal)

Removes all text filters JournalManager.


<a id="api-uo-deleteignorelist"></a>
### [UO.DeleteIgnoreList](EN-UO-Topic-search#uo-deleteignorelist)

[Search](EN-UO-Topic-search)

Removes the entire named filter or selected rules within it. Use when a certain type or hue needs to be allowed back into the search, while keeping other exceptions.


<a id="api-uo-getignorelist"></a>
### [UO.GetIgnoreList](EN-UO-Topic-search-Part-2#uo-getignorelist)

[Search](EN-UO-Topic-search)

Shows specific ID added to the serial filter via Ignore. Helps to check which items have already been processed and are excluded from the re-search. The named type/hue rules from AddIgnoreList are not included in this array.


<a id="api-uo-ignore"></a>
### [UO.Ignore](EN-UO-Topic-search-Part-2#uo-ignore)

[Search](EN-UO-Topic-search)

Adds or removes serial to the normal search ignore list.


<a id="api-uo-ignoreoff"></a>
### [UO.IgnoreOff](EN-UO-Topic-search-Part-2#uo-ignoreoff)

[Search](EN-UO-Topic-search)

Removes one serial from the normal ignore list.


<a id="api-uo-ignorereset"></a>
### [UO.IgnoreReset](EN-UO-Topic-search-Part-2#uo-ignorereset)

[Search](EN-UO-Topic-search)

Clears the normal list of ignored serial.


<a id="api-uo-selectignorelist"></a>
### [UO.SelectIgnoreList](EN-UO-Topic-search-Part-2#uo-selectignorelist)

[Search](EN-UO-Topic-search)

Toggles the active named search filter. It is useful to change the set of exceptions between mining, sorting and targeting without deleting the saved rules. This command does not perform the search itself.
