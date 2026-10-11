[Українська](Runtime-API-23-Client-Messages) · [Русский](RU-Runtime-API-23-Client-Messages) · [English](EN-Runtime-API-23-Client-Messages) · [Deutsch](DE-Runtime-API-23-Client-Messages) · [Français](FR-Runtime-API-23-Client-Messages) · [Italiano](IT-Runtime-API-23-Client-Messages) · [Español](ES-Runtime-API-23-Client-Messages) · [繁體中文](ZH-TW-Runtime-API-23-Client-Messages) · [日本語](JA-Runtime-API-23-Client-Messages) · [한국어](KO-Runtime-API-23-Client-Messages)

# Runtime API — Messages clients

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-bookcleartext"></a>
### [UO.BookClearText](FR-API-UO-BookClearText)

[Livres](FR-UO-Topic-books)

Clears all pages of the currently open editable ClassicUO book through the same real page-update packet path used by `BookSetPageText`.

<a id="api-uo-bookgetpagetext"></a>
### [UO.BookGetPageText](FR-API-UO-BookGetPageText)

[Livres](FR-UO-Topic-books)

Reads page text from the currently open `ModernBookGump` first. If no live page text is available, the C# compatibility buffer is used as a fallback.

<a id="api-uo-booksetpagetext"></a>
### [UO.BookSetPageText](FR-API-UO-BookSetPageText)

[Livres](FR-UO-Topic-books)

Writes a page into the currently open editable `ModernBookGump`, updates the page buffer/UI and sends `Send_BookPageData` for that page.

<a id="api-uo-booksettext"></a>
### [UO.BookSetText](FR-API-UO-BookSetText)

[Livres](FR-UO-Topic-books)

Updates the currently open editable book rather than only storing a C#-side string. Without explicit form-feed separators, lines are divided automatically into groups of up to ten lines per page. Each affected page is updated locally and sent to the server.

<a id="api-uo-clearcontextmenu"></a>
### [UO.ClearContextMenu](FR-API-UO-ClearContextMenu)

[Menus et menus contextuels](FR-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientprintex"></a>
### [UO.ClientPrintEx](FR-API-UO-ClientPrintEx)

[Client UI](FR-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getcontextmenu"></a>
### [UO.GetContextMenu](FR-API-UO-GetContextMenu)

[Menus et menus contextuels](FR-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getfoundedtext"></a>
### [UO.GetFoundedText](FR-API-UO-GetFoundedText)

[Journal](FR-UO-Topic-journal)

Renvoie le texte de la dernière ligne de journal trouvée par la recherche. Si aucun index n'est trouvé, renvoie une chaîne vide. Ce n'est pas la même chose que GetJournal(0), qui lit la ligne la plus récente.

<a id="api-uo-getfoundedtextcolor"></a>
### [UO.GetFoundedTextColor](FR-API-UO-GetFoundedTextColor)

[Journal](FR-UO-Topic-journal)

Renvoie la couleur de la dernière ligne de journal trouvée sous forme de chaîne hexadécimale. Si aucune chaîne n'est trouvée, renvoie "0x0000".

<a id="api-uo-getfoundedtextid"></a>
### [UO.GetFoundedTextID](FR-API-UO-GetFoundedTextID)

[Journal](FR-UO-Topic-journal)

Reads the pattern ID saved by the last successful journal search. For the search text `'first|second|third'`, a match on `second` returns `1`.

<a id="api-uo-getfoundedtextindex"></a>
### [UO.GetFoundedTextIndex](FR-API-UO-GetFoundedTextIndex)

[Journal](FR-UO-Topic-journal)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getfoundedtextserial"></a>
### [UO.GetFoundedTextSerial](FR-API-UO-GetFoundedTextSerial)

[Journal](FR-UO-Topic-journal)

Renvoie la source serial de la dernière ligne de journal trouvée sous forme de chaîne hexadécimale. Si aucune chaîne n'est trouvée, renvoie "0x00000000".

<a id="api-uo-getfoundedtexttimer"></a>
### [UO.GetFoundedTextTimer](FR-API-UO-GetFoundedTextTimer)

[Journal](FR-UO-Topic-journal)

Returns the same timestamp contract as `UO.JournalTimer(index)`, but for the line stored by the most recent successful journal search/UO.Wait operation.

<a id="api-uo-gumpautotextentry"></a>
### [UO.GumpAutoTextEntry](FR-API-UO-GumpAutoTextEntry)

[Fenêtres Gump](FR-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-numgumptextentry"></a>
### [UO.NumGumpTextEntry](FR-API-UO-NumGumpTextEntry)

[Fenêtres Gump](FR-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-requestcontextmenu"></a>
### [UO.RequestContextMenu](FR-API-UO-RequestContextMenu)

[Menus et menus contextuels](FR-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-setcontextmenuhook"></a>
### [UO.SetContextMenuHook](FR-API-UO-SetContextMenuHook)

[Menus et menus contextuels](FR-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-textclear"></a>
### [UO.TextClear](FR-API-UO-TextClear)

[Client UI](FR-UO-Topic-client-ui)

Efface une fenêtre de texte ouverte à l'aide d'Injection ou de la commande TextOpen.

<a id="api-uo-textclose"></a>
### [UO.TextClose](FR-API-UO-TextClose)

[Client UI](FR-UO-Topic-client-ui)

Ferme une fenêtre de texte ouverte par Injection ou par la commande TextOpen.

<a id="api-uo-textopen"></a>
### [UO.TextOpen](FR-API-UO-TextOpen)

[Client UI](FR-UO-Topic-client-ui)

Ouvre une fenêtre de texte.

<a id="api-uo-waittextentry"></a>
### [UO.WaitTextEntry](FR-API-UO-WaitTextEntry)

[Menus et menus contextuels](FR-UO-Topic-menus-context-menus)

Recherche et répond à la boîte de dialogue de saisie de texte en attente actuelle ; s'il n'y en a pas, il tend un piège au prochain entrant.
