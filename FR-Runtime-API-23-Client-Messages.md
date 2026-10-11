[Українська](Runtime-API-23-Client-Messages) · [Русский](RU-Runtime-API-23-Client-Messages) · [English](EN-Runtime-API-23-Client-Messages) · [Deutsch](DE-Runtime-API-23-Client-Messages) · [Français](FR-Runtime-API-23-Client-Messages) · [Italiano](IT-Runtime-API-23-Client-Messages) · [Español](ES-Runtime-API-23-Client-Messages) · [繁體中文](ZH-TW-Runtime-API-23-Client-Messages) · [日本語](JA-Runtime-API-23-Client-Messages) · [한국어](KO-Runtime-API-23-Client-Messages)

# Runtime API — Messages clients

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-bookcleartext"></a>
### [UO.BookClearText](FR-UO-Topic-books#uo-bookcleartext)

[Livres](FR-UO-Topic-books)

Clears all pages of the currently open editable ClassicUO book through the same real page-update packet path used by `BookSetPageText`.

<a id="api-uo-bookgetpagetext"></a>
### [UO.BookGetPageText](FR-UO-Topic-books#uo-bookgetpagetext)

[Livres](FR-UO-Topic-books)

Reads page text from the currently open `ModernBookGump` first. If no live page text is available, the C# compatibility buffer is used as a fallback.

<a id="api-uo-booksetpagetext"></a>
### [UO.BookSetPageText](FR-UO-Topic-books#uo-booksetpagetext)

[Livres](FR-UO-Topic-books)

Writes a page into the currently open editable `ModernBookGump`, updates the page buffer/UI and sends `Send_BookPageData` for that page.

<a id="api-uo-booksettext"></a>
### [UO.BookSetText](FR-UO-Topic-books#uo-booksettext)

[Livres](FR-UO-Topic-books)

Updates the currently open editable book rather than only storing a C#-side string. Without explicit form-feed separators, lines are divided automatically into groups of up to ten lines per page. Each affected page is updated locally and sent to the server.

<a id="api-uo-clearcontextmenu"></a>
### [UO.ClearContextMenu](FR-UO-Topic-menus-context-menus#uo-clearcontextmenu)

[Menus et menus contextuels](FR-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientprintex"></a>
### [UO.ClientPrintEx](FR-UO-Topic-client-ui#uo-clientprintex)

[Client UI](FR-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getcontextmenu"></a>
### [UO.GetContextMenu](FR-UO-Topic-menus-context-menus#uo-getcontextmenu)

[Menus et menus contextuels](FR-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-getfoundedtext"></a>
### [UO.GetFoundedText](FR-UO-Topic-journal#uo-getfoundedtext)

[Journal](FR-UO-Topic-journal)

Renvoie le texte de la dernière ligne de journal trouvée par la recherche. Si aucun index n'est trouvé, renvoie une chaîne vide. Ce n'est pas la même chose que GetJournal(0), qui lit la ligne la plus récente.

<a id="api-uo-getfoundedtextcolor"></a>
### [UO.GetFoundedTextColor](FR-UO-Topic-journal#uo-getfoundedtextcolor)

[Journal](FR-UO-Topic-journal)

Renvoie la couleur de la dernière ligne de journal trouvée sous forme de chaîne hexadécimale. Si aucune chaîne n'est trouvée, renvoie "0x0000".

<a id="api-uo-getfoundedtextid"></a>
### [UO.GetFoundedTextID](FR-UO-Topic-journal#uo-getfoundedtextid)

[Journal](FR-UO-Topic-journal)

Reads the pattern ID saved by the last successful journal search. For the search text `'first|second|third'`, a match on `second` returns `1`.

<a id="api-uo-getfoundedtextindex"></a>
### [UO.GetFoundedTextIndex](FR-UO-Topic-journal#uo-getfoundedtextindex)

[Journal](FR-UO-Topic-journal)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getfoundedtextserial"></a>
### [UO.GetFoundedTextSerial](FR-UO-Topic-journal#uo-getfoundedtextserial)

[Journal](FR-UO-Topic-journal)

Renvoie la source serial de la dernière ligne de journal trouvée sous forme de chaîne hexadécimale. Si aucune chaîne n'est trouvée, renvoie "0x00000000".

<a id="api-uo-getfoundedtexttimer"></a>
### [UO.GetFoundedTextTimer](FR-UO-Topic-journal#uo-getfoundedtexttimer)

[Journal](FR-UO-Topic-journal)

Returns the same timestamp contract as `UO.JournalTimer(index)`, but for the line stored by the most recent successful journal search/UO.Wait operation.

<a id="api-uo-gumpautotextentry"></a>
### [UO.GumpAutoTextEntry](FR-UO-Topic-gumps#uo-gumpautotextentry)

[Fenêtres Gump](FR-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-numgumptextentry"></a>
### [UO.NumGumpTextEntry](FR-UO-Topic-gumps#uo-numgumptextentry)

[Fenêtres Gump](FR-UO-Topic-gumps)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-requestcontextmenu"></a>
### [UO.RequestContextMenu](FR-UO-Topic-menus-context-menus#uo-requestcontextmenu)

[Menus et menus contextuels](FR-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-setcontextmenuhook"></a>
### [UO.SetContextMenuHook](FR-UO-Topic-menus-context-menus#uo-setcontextmenuhook)

[Menus et menus contextuels](FR-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-textclear"></a>
### [UO.TextClear](FR-UO-Topic-client-ui#uo-textclear)

[Client UI](FR-UO-Topic-client-ui)

Efface une fenêtre de texte ouverte à l'aide d'Injection ou de la commande TextOpen.

<a id="api-uo-textclose"></a>
### [UO.TextClose](FR-UO-Topic-client-ui#uo-textclose)

[Client UI](FR-UO-Topic-client-ui)

Ferme une fenêtre de texte ouverte par Injection ou par la commande TextOpen.

<a id="api-uo-textopen"></a>
### [UO.TextOpen](FR-UO-Topic-client-ui#uo-textopen)

[Client UI](FR-UO-Topic-client-ui)

Ouvre une fenêtre de texte.

<a id="api-uo-waittextentry"></a>
### [UO.WaitTextEntry](FR-UO-Topic-menus-context-menus#uo-waittextentry)

[Menus et menus contextuels](FR-UO-Topic-menus-context-menus)

Recherche et répond à la boîte de dialogue de saisie de texte en attente actuelle ; s'il n'y en a pas, il tend un piège au prochain entrant.
