[Українська](Runtime-API-37-Search-Filters) · [Русский](RU-Runtime-API-37-Search-Filters) · [English](EN-Runtime-API-37-Search-Filters) · [Deutsch](DE-Runtime-API-37-Search-Filters) · [Français](FR-Runtime-API-37-Search-Filters) · [Italiano](IT-Runtime-API-37-Search-Filters) · [Español](ES-Runtime-API-37-Search-Filters) · [繁體中文](ZH-TW-Runtime-API-37-Search-Filters) · [日本語](JA-Runtime-API-37-Search-Filters) · [한국어](KO-Runtime-API-37-Search-Filters)

# Laufzeit API – Suchfilter

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-addchatuserignore"></a>
### [UO.AddChatUserIgnore](DE-UO-Topic-speech-chat#uoaddchatuserignore)

[Sprache und Chat](DE-UO-Topic-speech-chat)

Fügt den Namen des Absenders zur Filterliste für lokale Protokollnachrichten hinzu. Der Filter arbeitet auf diesem Client und sendet keine Anfrage an den Server.


<a id="api-uo-addgumpignorebyid"></a>
### [UO.AddGumpIgnoreByID](DE-UO-Topic-gumps#uoaddgumpignorebyid)

[Gump-Fenster](DE-UO-Topic-gumps)

Fügt den numerischen ID-Gump zur lokalen Ausnahmeliste hinzu, die von `UO.GetGumpInfo` verwendet wird.


<a id="api-uo-addgumpignorebyserial"></a>
### [UO.AddGumpIgnoreBySerial](DE-UO-Topic-gumps#uoaddgumpignorebyserial)

[Gump-Fenster](DE-UO-Topic-gumps)

Fügt serial gump zur lokalen Ausnahmeliste hinzu, die von `UO.GetGumpInfo` verwendet wird.


<a id="api-uo-addignorelist"></a>
### [UO.AddIgnoreList](DE-UO-Topic-search#uoaddignorelist)

[Suchen](DE-UO-Topic-search)

Bereitet einen benannten Satz von Dingen vor, die bei der Suche übersprungen werden sollten: Wählen Sie beispielsweise kein Gold oder keine Dinge einer bestimmten Farbe aus. Die Regel wird durch type und hue spezifiziert und gilt daher für alle geeigneten Objekte, auch für die später erschienenen. Aktivieren Sie nach der Einstellung das Wählen über SelectIgnoreList.


<a id="api-uo-addjournalignore"></a>
### [UO.AddJournalIgnore](DE-UO-Topic-journal#uoaddjournalignore)

[Journal](DE-UO-Topic-journal)

Fügt einen lokalen Textfilter für ClassicUO-Spielprotokolleinträge hinzu.


<a id="api-uo-clearchatuserignore"></a>
### [UO.ClearChatUserIgnore](DE-UO-Topic-speech-chat#uoclearchatuserignore)

[Sprache und Chat](DE-UO-Topic-speech-chat)

Entfernt alle Filter für Absendernamen, bei denen die Groß-/Kleinschreibung nicht berücksichtigt wird JournalManager.


<a id="api-uo-cleargumpsignore"></a>
### [UO.ClearGumpsIgnore](DE-UO-Topic-gumps#uocleargumpsignore)

[Gump-Fenster](DE-UO-Topic-gumps)

Löscht beide Sätze der ignorierten Laufzeit von Gump ID und Gump serial.


<a id="api-uo-clearignorelist"></a>
### [UO.ClearIgnoreList](DE-UO-Topic-search#uoclearignorelist)

[Suchen](DE-UO-Topic-search)

Setzt Suchausnahmen zurück. Mit einem Namen – nur ein Satz type/hue. Keine Argumente – alle benannten Mengen und alle serial, die bis Ignore hinzugefügt wurden. Es ist sinnvoll, eine neue Sortierung mit sauberen Regeln zu beginnen.


<a id="api-uo-clearjournalignore"></a>
### [UO.ClearJournalIgnore](DE-UO-Topic-journal#uoclearjournalignore)

[Journal](DE-UO-Topic-journal)

Entfernt alle Textfilter JournalManager.


<a id="api-uo-deleteignorelist"></a>
### [UO.DeleteIgnoreList](DE-UO-Topic-search#uodeleteignorelist)

[Suchen](DE-UO-Topic-search)

Entfernt den gesamten benannten Filter oder ausgewählte Regeln darin. Wird verwendet, wenn ein bestimmtes type oder hue unter Beibehaltung anderer Ausnahmen wieder in die Suche aufgenommen werden muss.


<a id="api-uo-getignorelist"></a>
### [UO.GetIgnoreList](DE-UO-Topic-search-Part-2#uogetignorelist)

[Suchen](DE-UO-Topic-search)

Zeigt bestimmte ID an, die dem serial-Filter bis Ignore hinzugefügt wurden. Hilft zu überprüfen, welche Artikel bereits bearbeitet wurden und von der erneuten Suche ausgeschlossen werden. Die benannten Regeln type/hue von AddIgnoreList sind in diesem Array nicht enthalten.


<a id="api-uo-ignore"></a>
### [UO.Ignore](DE-UO-Topic-search-Part-2#uoignore)

[Suchen](DE-UO-Topic-search)

Fügt serial zur normalen Such-Ignorierungsliste hinzu oder entfernt sie daraus.


<a id="api-uo-ignoreoff"></a>
### [UO.IgnoreOff](DE-UO-Topic-search-Part-2#uoignoreoff)

[Suchen](DE-UO-Topic-search)

Entfernt einen serial aus der normalen Ignorierliste.


<a id="api-uo-ignorereset"></a>
### [UO.IgnoreReset](DE-UO-Topic-search-Part-2#uoignorereset)

[Suchen](DE-UO-Topic-search)

Löscht die normale Liste der ignorierten serial.


<a id="api-uo-selectignorelist"></a>
### [UO.SelectIgnoreList](DE-UO-Topic-search-Part-2#uoselectignorelist)

[Suchen](DE-UO-Topic-search)

Schaltet den aktiven benannten Suchfilter um. Es ist sinnvoll, die Ausnahmen zwischen Mining, Sortierung und Targeting zu ändern, ohne die gespeicherten Regeln zu löschen. Dieser Befehl führt nicht die Suche selbst durch.
