[Українська](Runtime-API-24-Persistent-State) · [Русский](RU-Runtime-API-24-Persistent-State) · [English](EN-Runtime-API-24-Persistent-State) · [Deutsch](DE-Runtime-API-24-Persistent-State) · [Français](FR-Runtime-API-24-Persistent-State) · [Italiano](IT-Runtime-API-24-Persistent-State) · [Español](ES-Runtime-API-24-Persistent-State) · [繁體中文](ZH-TW-Runtime-API-24-Persistent-State) · [日本語](JA-Runtime-API-24-Persistent-State) · [한국어](KO-Runtime-API-24-Persistent-State)

# Laufzeit API – Persistenter Zustand

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-adddir"></a>
### [UO.AddDir](DE-UO-Topic-movement#uo-adddir)

[Bewegung](DE-UO-Topic-movement)

Fügt die übergebenen Werte zur gleichnamigen Kompatibilitätsliste für die aktuelle Laufzeit hinzu. Elemente werden über |; serialisiert. Dies ist eine Änderung der lokalen Liste, keine eigenständige Spielaktion.

<a id="api-uo-addfigure"></a>
### [UO.AddFigure](DE-UO-Topic-client-ui#uo-addfigure)

[Client UI](DE-UO-Topic-client-ui)

Creates a persistent client-side overlay entry used by the actual ClassicUO `WorldMapGump`. The map renders line, ellipse, rectangle, direction-arrow and text figure kinds. World-coordinate figures follow the current map transform/zoom; screen-coordinate figures are relative to the map gump. The returned ID is used by `UpdateFigure` and `RemoveFigure`.

<a id="api-uo-addgate"></a>
### [UO.AddGate](DE-UO-Topic-magic#uo-addgate)

[Magie](DE-UO-Topic-magic)

Der Befehl wird verwendet, um dem Standardobjekt-Runbook eine Gate-Gebühr hinzuzufügen.

<a id="api-uo-alarm"></a>
### [UO.Alarm](DE-UO-Topic-sound-visual-environment#uo-alarm)

[Sound & Visual Environment](DE-UO-Topic-sound-visual-environment)

Gibt das Wort Alarm im lokalen ClassicUO-Syslog aus. Wird als Hinweis zum Eintreten einer Bedingung im Skript verwendet.

<a id="api-uo-alwaysrun"></a>
### [UO.AlwaysRun](DE-UO-Topic-movement#uo-alwaysrun)

[Bewegung](DE-UO-Topic-movement)

Ändert den Status des Kontrollkästchens in den Client-Optionen „Immer ausführen“ (sofern der Client diese Option unterstützt).

<a id="api-uo-apinameexists"></a>
### [UO.ApiNameExists](DE-UO-Topic-diagnostics-introspection#uo-apinameexists)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Gibt 1 zurück, wenn der angegebene Befehlsname zur Laufzeit registriert ist, andernfalls 0. Um die Anzahl der Argumente zu überprüfen, verwenden Sie ApiSignatureExists, für Werte ohne Aufruf verwenden Sie ApiParameterExists.

<a id="api-uo-apiparameterexists"></a>
### [UO.ApiParameterExists](DE-UO-Topic-diagnostics-introspection#uo-apiparameterexists)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Überprüft einen registrierten Laufzeitwert oder ein benanntes Objekt. Gibt 1 oder 0 zurück. Ein leerer Name ergibt 0; Optionen mit UO werden geprüft. und ohne Präfix.

<a id="api-uo-apisignatureexists"></a>
### [UO.ApiSignatureExists](DE-UO-Topic-diagnostics-introspection#uo-apisignatureexists)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Gibt 1 zurück, wenn eine Registrierung des angegebenen Namens mit der angegebenen Anzahl von Argumenten vorliegt. Hierbei handelt es sich um eine Namens- und Aritätsprüfung, nicht um eine Bestätigung von Werttypen oder der Verfügbarkeit von Spielobjekten.

<a id="api-uo-arm"></a>
### [UO.Arm](DE-UO-Topic-character#uo-arm)

[Charakter](DE-UO-Topic-character)

Entfernt alle Waffen und bewaffnet sich dann mit dem my_name-Satz, der zuvor mit dem Befehl SetArm gespeichert wurde.

<a id="api-uo-autobuy"></a>
### [UO.AutoBuy](DE-UO-Topic-shops-vendors#uo-autobuy)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Installiert einen automatischen Hook für den Einkauf bei Anbietern.

<a id="api-uo-autobuyex"></a>
### [UO.AutoBuyEx](DE-UO-Topic-shops-vendors#uo-autobuyex)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Erweiterte Version von AutoBuy mit zusätzlicher Filterung nach Preis und Artikelname.

<a id="api-uo-autosell"></a>
### [UO.AutoSell](DE-UO-Topic-shops-vendors#uo-autosell)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Richtet einen automatischen Hook für den Verkauf an Lieferanten ein.

<a id="api-uo-bandageself"></a>
### [UO.BandageSelf](DE-UO-Topic-combat#uo-bandageself)

[Kampf](DE-UO-Topic-combat)

Versucht, den aktuellen Charakter mit Bandagen zu versehen.

<a id="api-uo-booksetheader"></a>
### [UO.BookSetHeader](DE-UO-Topic-books#uo-booksetheader)

[Bücher](DE-UO-Topic-books)

Finds the currently open `ModernBookGump`, verifies that it is editable, updates the visible title/author controls and sends `Send_BookHeaderChanged` (or the old-protocol header packet when required by the client version).

<a id="api-uo-bow"></a>
### [UO.Bow](DE-UO-Topic-speech-chat#uo-bow)

[Sprache und Chat](DE-UO-Topic-speech-chat)

Führt die „Verbeugung“-Geste aus – der Charakter verbeugt sich.

<a id="api-uo-boxhack"></a>
### [UO.BoxHack](DE-UO-Topic-conversion-compatibility#uo-boxhack)

[Konvertierung & Kompatibilität](DE-UO-Topic-conversion-compatibility)

Veralteter Befehl zum Reparieren eines anderen nativen Clients. In ClassicUO wird lediglich eine Meldung ausgegeben, dass ein solcher Patch nicht erforderlich ist. Beeinträchtigt weder Bewegung, Sprache noch Behälter.

<a id="api-uo-buy"></a>
### [UO.Buy](DE-UO-Topic-shops-vendors#uo-buy)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

An den Namen des Verkäufers hängt name das Schlüsselwort Purchase aus der Datei „injection.ini“ (normalerweise „buy“) an und spricht diesen Satz aus. Anschließend kauft er Dinge gemäß der Liste im Kaufmenü, die der Verkäufer anzeigt.

<a id="api-uo-canchangename"></a>
### [UO.CanChangeName](DE-UO-Topic-mobiles#uo-canchangename)

[Charaktere und Kreaturen](DE-UO-Topic-mobiles)

Gibt einen Zeiger auf die Möglichkeit zurück, den Namen des angegebenen Zeichens zu ändern.

<a id="api-uo-checklag"></a>
### [UO.CheckLag](DE-UO-Topic-client-connection#uo-checklag)

[Client & Verbindung](DE-UO-Topic-client-connection)

Sends a tokenized 0x73 ping packet and waits for the matching server echo up to timeoutMS. It does not substitute IsOnline() for a network round trip.

<a id="api-uo-checklos"></a>
### [UO.CheckLOS](DE-UO-Topic-world-geometry#uo-checklos)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

Ein positives Ergebnis erfordert das Erreichen des Endpunkts. Das Überschreiten des Durchquerungslimits und ungültige Koordinaten gelten nicht als Erfolg.

<a id="api-uo-circletrans"></a>
### [UO.CircleTrans](DE-UO-Topic-client-ui#uo-circletrans)

[Client UI](DE-UO-Topic-client-ui)

Ändert den Status des Kontrollkästchens in den Clientoptionen von Transparency Circle.

<a id="api-uo-clearfigures"></a>
### [UO.ClearFigures](DE-UO-Topic-client-ui#uo-clearfigures)

[Client UI](DE-UO-Topic-client-ui)

Clears every client-side map figure created through the C# `AddFigure` API. Normal World Map marker files/user markers are not affected.

<a id="api-uo-clearinfowindow"></a>
### [UO.ClearInfoWindow](DE-UO-Topic-client-ui#uo-clearinfowindow)

[Client UI](DE-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-closeuo"></a>
### [UO.CloseUO](DE-UO-Topic-client-connection#uo-closeuo)

[Client & Verbindung](DE-UO-Topic-client-connection)

Schließen Sie das Ultima Online-Clientfenster.

<a id="api-uo-concolor"></a>
### [UO.ConColor](DE-UO-Topic-client-ui#uo-concolor)

[Client UI](DE-UO-Topic-client-ui)

Ändert die Farbe des Textes, den Injection in die Konsole schreibt.

<a id="api-uo-connect"></a>
### [UO.Connect](DE-UO-Topic-client-connection#uo-connect)

[Client & Verbindung](DE-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-consoleentryreply"></a>
### [UO.ConsoleEntryReply](DE-UO-Topic-menus-context-menus#uo-consoleentryreply)

[Menüs und Kontextmenüs](DE-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-consoleentryunicodereply"></a>
### [UO.ConsoleEntryUnicodeReply](DE-UO-Topic-menus-context-menus#uo-consoleentryunicodereply)

[Menüs und Kontextmenüs](DE-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-convertintegertoflags"></a>
### [UO.ConvertIntegerToFlags](DE-UO-Topic-world-geometry#uo-convertintegertoflags)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-disarm"></a>
### [UO.Disarm](DE-UO-Topic-character#uo-disarm)

[Charakter](DE-UO-Topic-character)

Entfernt Gegenstände aus beiden Händen (rechts und links) in den Rucksack des Charakters.

<a id="api-uo-disconnect"></a>
### [UO.Disconnect](DE-UO-Topic-client-connection#uo-disconnect)

[Client & Verbindung](DE-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-dismount"></a>
### [UO.Dismount](DE-UO-Topic-character#uo-dismount)

[Charakter](DE-UO-Topic-character)

Steigen Sie vom Pferd und stecken Sie einen „Sattel“ in Ihren Rucksack – einen Gegenstand, der mit dem Pferd verbunden ist.

<a id="api-uo-dist"></a>
### [UO.Dist](DE-UO-Topic-world-geometry#uo-dist)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

Gibt den Abstand in Kacheln zwischen zwei Punkten (X1, Y1) und (X2, Y2) zurück.

<a id="api-uo-drag"></a>
### [UO.Drag](DE-UO-Topic-items#uo-drag)

[Gegenstände](DE-UO-Topic-items)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dump"></a>
### [UO.Dump](DE-UO-Topic-diagnostics-introspection#uo-dump)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Schreibt alle weltweit bekannten Dinge in eine Protokolldatei und gibt die wichtigsten Parameter an.

<a id="api-uo-dye"></a>
### [UO.Dye](DE-UO-Topic-items#uo-dye)

[Gegenstände](DE-UO-Topic-items)

Aus Kompatibilitätsgründen wird der alte Befehl beibehalten.

<a id="api-uo-emoteaction"></a>
### [UO.EmoteAction](DE-UO-Topic-speech-chat#uo-emoteaction)

[Sprache und Chat](DE-UO-Topic-speech-chat)

Übergibt den Stringnamen der Animation/Aktion an GameActions.EmoteAction. Dies ist eine Charakteraktion, kein Drucken von normalem Text in ein Tagebuch.

<a id="api-uo-euo2id"></a>
### [UO.EUO2ID](DE-UO-Topic-conversion-compatibility#uo-euo2id)

[Konvertierung & Kompatibilität](DE-UO-Topic-conversion-compatibility)

Dekodiert den Buchstabeneintrag EasyUO in eine numerische Kennung. Beide Befehle verwenden DecodeEasyUoId; Das Ergebnis ist int, keine Hex-Zeichenfolge.

<a id="api-uo-euo2inj"></a>
### [UO.EUO2Inj](DE-UO-Topic-conversion-compatibility#uo-euo2inj)

[Konvertierung & Kompatibilität](DE-UO-Topic-conversion-compatibility)

Konvertiert die Literalnotation serial EasyUO (Basis 26, A=0) in die Hex-String-Injection. Bei Buchstaben wird die Groß-/Kleinschreibung nicht beachtet; Nicht-Buchstabenzeichen werden übersprungen. Die Umkehrfunktion ist Inj2EUO.

<a id="api-uo-exists"></a>
### [UO.Exists](DE-UO-Topic-items#uo-exists)

[Gegenstände](DE-UO-Topic-items)

Überprüft, ob serial in der geladenen Client-Welt vorhanden ist: 1 – Objekt gefunden, 0 – nicht. Die Zeichenfolgenüberladung löst zunächst den Objektnamen auf. Die Abwesenheit in der Client-Welt ist kein Beweis für eine Löschung auf dem Server.

<a id="api-uo-extendedinfo"></a>
### [UO.ExtendedInfo](DE-UO-Topic-diagnostics-introspection#uo-extendedinfo)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Gibt erweiterte Informationen zu einem Zeichen als TExtendedInfo-Eintrag zurück.

<a id="api-uo-fillinfowindow"></a>
### [UO.FillInfoWindow](DE-UO-Topic-client-ui#uo-fillinfowindow)

[Client UI](DE-UO-Topic-client-ui)

Writes to the Info Window through the client text-information route. It does not merely emit a normal in-game/system chat message.

<a id="api-uo-fillnewwindow"></a>
### [UO.FillNewWindow](DE-UO-Topic-client-ui#uo-fillnewwindow)

[Client UI](DE-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-filterspeech"></a>
### [UO.FilterSpeech](DE-UO-Topic-speech-chat#uo-filterspeech)

[Sprache und Chat](DE-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-filterweather"></a>
### [UO.FilterWeather](DE-UO-Topic-sound-visual-environment#uo-filterweather)

[Sound & Visual Environment](DE-UO-Topic-sound-visual-environment)

Aktiviert/deaktiviert die Berechtigung zum Ändern des Wetters.

<a id="api-uo-fixtalk"></a>
### [UO.FixTalk](DE-UO-Topic-speech-chat#uo-fixtalk)

[Sprache und Chat](DE-UO-Topic-speech-chat)

Veralteter Befehl zum Reparieren eines anderen nativen Clients. In ClassicUO wird lediglich eine Meldung ausgegeben, dass ein solcher Patch nicht erforderlich ist. Beeinträchtigt weder Bewegung, Sprache noch Behälter.

<a id="api-uo-flying"></a>
### [UO.Flying](DE-UO-Topic-character#uo-flying)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-fontcolor"></a>
### [UO.FontColor](DE-UO-Topic-client-ui#uo-fontcolor)

[Client UI](DE-UO-Topic-client-ui)

Legt die Sprachfarbe Ihres Charakters fest.

<a id="api-uo-forget"></a>
### [UO.Forget](DE-UO-Topic-items#uo-forget)

[Gegenstände](DE-UO-Topic-items)

Entfernt ein Objekt aus dem Injektionsspeicher.

<a id="api-uo-foundedparamid"></a>
### [UO.FoundedParamId](DE-UO-Topic-journal#uo-foundedparamid)

[Journal](DE-UO-Topic-journal)

Compatibility alias for the pattern-selection state used by journal searches. For `'first|second|third'`, matching `second` sets `FoundedParamId()` to `1`. It no longer exposes the internal ClassicUO journal text/message type.

<a id="api-uo-frozen"></a>
### [UO.Frozen](DE-UO-Topic-character#uo-frozen)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-funrunning"></a>
### [UO.FunRunning](DE-UO-Topic-scripts-runtime#uo-funrunning)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Gibt 1 zurück, wenn die Prozedur vom Manager C# gefunden wurde und derzeit ausgeführt wird, andernfalls 0. Argument ist der Name der Prozedur.

<a id="api-uo-gameserveripstring"></a>
### [UO.GameServerIPString](DE-UO-Topic-client-connection#uo-gameserveripstring)

[Client & Verbindung](DE-UO-Topic-client-connection)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getaltname"></a>
### [UO.GetAltName](DE-UO-Topic-items#uo-getaltname)

[Gegenstände](DE-UO-Topic-items)

Gibt den „alternativen Namen“ des Objekts mit ObjID zurück.

<a id="api-uo-getautobuydelay"></a>
### [UO.GetAutoBuyDelay](DE-UO-Topic-shops-vendors#uo-getautobuydelay)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Gibt die Verzögerung (in Millisekunden) zurück, die nach jedem automatischen Kaufvorgang über AutoBuy oder AutoBuyEx angewendet wird.

<a id="api-uo-getautoselldelay"></a>
### [UO.GetAutoSellDelay](DE-UO-Topic-shops-vendors#uo-getautoselldelay)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Gibt die Verzögerung (in Millisekunden) zurück, die nach jedem automatischen Verkaufsvorgang bis AutoSell angewendet wird.

<a id="api-uo-getbuffbarinfo"></a>
### [UO.GetBuffBarInfo](DE-UO-Topic-buffs-effects#uo-getbuffbarinfo)

[Buffs & Effekte](DE-UO-Topic-buffs-effects)

Gibt eine Liste der aktiven Buffs und Debuffs des Charakters zurück.

<a id="api-uo-getcliloc"></a>
### [UO.GetCliloc](DE-UO-Topic-localization#uo-getcliloc)

[Lokalisierung](DE-UO-Topic-localization)

Gibt den Text des Tooltips eines Objekts mit ObjID als vorgefertigten String zurück.

<a id="api-uo-getclilocbyid"></a>
### [UO.GetClilocByID](DE-UO-Topic-localization#uo-getclilocbyid)

[Lokalisierung](DE-UO-Topic-localization)

Gibt eine lokalisierte Cliloc-Zeichenfolge an der angegebenen ClilocID zurück.

<a id="api-uo-getcolor"></a>
### [UO.GetColor](DE-UO-Topic-items#uo-getcolor)

[Gegenstände](DE-UO-Topic-items)

Gibt die Farbe (hue) des Objekts mit ObjID zurück.

<a id="api-uo-getcontent"></a>
### [UO.GetContent](DE-UO-Topic-containers#uo-getcontent)

[Container](DE-UO-Topic-containers)

Gibt den Inhalt des Containers mit ID als Array von TContentItemData-Einträgen zurück.

<a id="api-uo-getdex"></a>
### [UO.GetDex](DE-UO-Topic-character#uo-getdex)

[Charakter](DE-UO-Topic-character)

Reads Dexterity from `PlayerMobile`. `UO.GetDex()` is equivalent to reading the active player's value. `UO.GetDex(self)` reads the same value.

<a id="api-uo-getdir"></a>
### [UO.GetDir](DE-UO-Topic-movement#uo-getdir)

[Bewegung](DE-UO-Topic-movement)

Gibt einen Objektparameter zurück (standardmäßig Spielercharakter) – Richtung, von 0 bis 7

<a id="api-uo-geteasyuo"></a>
### [UO.GetEasyUO](DE-UO-Topic-profiles-configuration#uo-geteasyuo)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Gibt den Wert der globalen EasyUO-Variable anhand ihrer Indexnummer zurück.

<a id="api-uo-getflags"></a>
### [UO.GetFlags](DE-UO-Topic-items#uo-getflags)

[Gegenstände](DE-UO-Topic-items)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getflying"></a>
### [UO.GetFlying](DE-UO-Topic-character-Part-2#uo-getflying)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-getfrozen"></a>
### [UO.GetFrozen](DE-UO-Topic-character-Part-2#uo-getfrozen)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-getgraphic"></a>
### [UO.GetGraphic](DE-UO-Topic-items#uo-getgraphic)

[Gegenstände](DE-UO-Topic-items)

Gibt einen Objektparameter zurück (standardmäßig Spielercharakter) – Objekttyp

<a id="api-uo-getinfo"></a>
### [UO.GetInfo](DE-UO-Topic-diagnostics-introspection#uo-getinfo)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

In der aktuellen Implementierung nimmt es die genaue Zeichenfolge „character“ und gibt den Namen seines Charakters zurück. Für jeden anderen Wert wird die Zeichenfolge „UNKNOWN“ zurückgegeben. Dies ist weder ein Info-Fensterbefehl noch eine allgemeine Abfrage beliebiger Eigenschaften.

<a id="api-uo-getint"></a>
### [UO.GetInt](DE-UO-Topic-character-Part-2#uo-getint)

[Charakter](DE-UO-Topic-character)

Reads Intelligence from `PlayerMobile`. `UO.GetInt()` is equivalent to reading the active player's value. `UO.GetInt(self)` reads the same value.

<a id="api-uo-getlocked"></a>
### [UO.GetLocked](DE-UO-Topic-items#uo-getlocked)

[Gegenstände](DE-UO-Topic-items)

Liest das Paralyse-Flag des geladenen Charakters: 1 – IsParalyzed ist gesetzt, andernfalls 0. Überprüft weder Truhen- noch Türschlösser.

<a id="api-uo-getmapcell"></a>
### [UO.GetMapCell](DE-UO-Topic-world-geometry#uo-getmapcell)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-getmobile"></a>
### [UO.GetMobile](DE-UO-Topic-mobiles#uo-getmobile)

[Charaktere und Kreaturen](DE-UO-Topic-mobiles)

Gibt detaillierte Daten über das Mobiltelefon von ID als TMobileData-Datensatz zurück.

<a id="api-uo-getmobiles"></a>
### [UO.GetMobiles](DE-UO-Topic-mobiles#uo-getmobiles)

[Charaktere und Kreaturen](DE-UO-Topic-mobiles)

Zählt nur geladene World.Mobiles auf; Gewöhnliche Item-Objekte sind ausgeschlossen. Optionale Filter und die nächstgelegene Reihenfolge werden vom gemeinsamen Suchkern angewendet.

<a id="api-uo-getname"></a>
### [UO.GetName](DE-UO-Topic-items#uo-getname)

[Gegenstände](DE-UO-Topic-items)

Gibt den Namen des Objekts mit ObjID zurück.

<a id="api-uo-getparalisa"></a>
### [UO.GetParalisa](DE-UO-Topic-character-Part-2#uo-getparalisa)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-getparalysed"></a>
### [UO.GetParalysed](DE-UO-Topic-character-Part-2#uo-getparalysed)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-getparalyzed"></a>
### [UO.GetParalyzed](DE-UO-Topic-character-Part-2#uo-getparalyzed)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-getparent"></a>
### [UO.GetParent](DE-UO-Topic-containers#uo-getparent)

[Container](DE-UO-Topic-containers)

Gibt ID des übergeordneten Containers des Objekts mit ObjID zurück.

<a id="api-uo-getprice"></a>
### [UO.GetPrice](DE-UO-Topic-shops-vendors#uo-getprice)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Gibt den Preis eines Objekts mit ObjID zurück.

<a id="api-uo-getquantity"></a>
### [UO.GetQuantity](DE-UO-Topic-items#uo-getquantity)

[Gegenstände](DE-UO-Topic-items)

Gibt die Stapelgröße (Anzahl) des Objekts mit ObjID zurück.

<a id="api-uo-getquestarrow"></a>
### [UO.GetQuestArrow](DE-UO-Topic-quests-virtues#uo-getquestarrow)

[Quests & Tugenden](DE-UO-Topic-quests-virtues)

Returns the quest-arrow state directly as [exists, x, y]. This is the C# adaptation of the historical Pascal var/out point.

<a id="api-uo-getresist"></a>
### [UO.GetResist](DE-UO-Topic-character-Part-2#uo-getresist)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getrun"></a>
### [UO.GetRun](DE-UO-Topic-movement#uo-getrun)

[Bewegung](DE-UO-Topic-movement)

Gibt einen Parameter des Objekts zurück (standardmäßig der Spielercharakter) – ob es läuft.

<a id="api-uo-getstatlockstate"></a>
### [UO.GetStatLockState](DE-UO-Topic-character-Part-3#uo-getstatlockstate)

[Charakter](DE-UO-Topic-character)

Gibt den Sperrstatus des angegebenen Merkmals zurück.

<a id="api-uo-getstr"></a>
### [UO.GetStr](DE-UO-Topic-character-Part-3#uo-getstr)

[Charakter](DE-UO-Topic-character)

Reads Strength from `PlayerMobile`. `UO.GetStr()` is equivalent to reading the active player's value. `UO.GetStr(self)` reads the same value.

<a id="api-uo-getsurfacez"></a>
### [UO.GetSurfaceZ](DE-UO-Topic-world-geometry#uo-getsurfacez)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

Gibt die durchschnittliche Oberflächenhöhe (Z) von Landschaftskacheln an einem angegebenen Kartenpunkt zurück.

<a id="api-uo-gettitle"></a>
### [UO.GetTitle](DE-UO-Topic-character-Part-3#uo-gettitle)

[Charakter](DE-UO-Topic-character)

Gibt den Titel (Suffix) eines Objekts oder Mobiles mit der angegebenen ObjID zurück.

<a id="api-uo-gettooltip"></a>
### [UO.GetTooltip](DE-UO-Topic-items#uo-gettooltip)

[Gegenstände](DE-UO-Topic-items)

Reads the current Object Property List. If the OPL is not cached yet, C# requests it from the shard and waits up to approximately **200 ms**, polling without blocking the ClassicUO UI thread. If data arrives, the object name and property text are combined into one string.

<a id="api-uo-gettooltiprec"></a>
### [UO.GetTooltipRec](DE-UO-Topic-items#uo-gettooltiprec)

[Gegenstände](DE-UO-Topic-items)

If structured OPL data is not cached, requests it and waits up to approximately **120 ms** without blocking the UI thread.

<a id="api-uo-getusercodepage"></a>
### [UO.GetUserCodepage](DE-UO-Topic-localization#uo-getusercodepage)

[Lokalisierung](DE-UO-Topic-localization)

Gibt die CodePage-Kodierung zurück. Standardkodierung der aktuellen .NET-Laufzeit. Hierbei handelt es sich nicht um einen Client-Sprachwechsel oder ein Windows-ANSI-Kodierungsversprechen; modern .NET gibt normalerweise UTF-8 (65001) zurück.

<a id="api-uo-getword"></a>
### [UO.GetWord](DE-UO-Topic-files-json-data#uo-getword)

[Dateien / JSON / Daten](DE-UO-Topic-files-json-data)

Teilt eine Zeichenfolge in Wörter auf und gibt das Wort mit dem Index FROM NULL zurück. Ohne Trennzeichen werden Leerzeichen verwendet, leere Teile werden entfernt. Ein nicht erreichbarer Index gibt eine leere Zeichenfolge zurück.

<a id="api-uo-ground"></a>
### [UO.Ground](DE-UO-Topic-containers#uo-ground)

[Container](DE-UO-Topic-containers)

Gibt einen speziellen Wert zurück, der den Boden als Ziel oder Bestimmungsort in den Objekthandhabungs- und Suchmethoden angibt.

<a id="api-uo-help"></a>
### [UO.Help](DE-UO-Topic-diagnostics-introspection#uo-help)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Druckt einen Hinweis zur Verwendung von UO.* und den Pfad zu „Manuell“ in den C#-Einstellungen. Dies ist ein kurzer Tipp und kein Hilfe-Download aus dem Internet.

<a id="api-uo-helprequest"></a>
### [UO.HelpRequest](DE-UO-Topic-client-ui#uo-helprequest)

[Client UI](DE-UO-Topic-client-ui)

Sendet eine Anfrage an den Server, um ein Hilfefenster anzuzeigen (ähnlich dem Drücken der Schaltfläche „Help“ im Spielclient).

<a id="api-uo-hex2int"></a>
### [UO.Hex2Int](DE-UO-Topic-conversion-compatibility#uo-hex2int)

[Konvertierung & Kompatibilität](DE-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-http-body"></a>
### [UO.HTTP_Body](DE-UO-Topic-http#uo-http_body)

[HTTP](DE-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-http-get"></a>
### [UO.HTTP_Get](DE-UO-Topic-http#uo-http_get)

[HTTP](DE-UO-Topic-http)

Performs an HTTP GET. The one-argument form returns/uses the registered text semantics; the LStream overload writes raw response bytes to a supported C# MemoryStream/File target.

<a id="api-uo-http-header"></a>
### [UO.HTTP_Header](DE-UO-Topic-http#uo-http_header)

[HTTP](DE-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-http-post"></a>
### [UO.HTTP_Post](DE-UO-Topic-http#uo-http_post)

[HTTP](DE-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-info"></a>
### [UO.Info](DE-UO-Topic-diagnostics-introspection#uo-info)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Ermöglicht ohne Argument die lokale Ausrichtung zur Auswahl eines geladenen Gegenstands oder Charakters. Nach der Auswahl öffnet sich das Fenster C# Objektinformationen und zeigt die Informationen im Protokoll an. Das Info(serial)-Formular zeigt sofort Text über das angegebene Objekt im Protokoll an und öffnet den Inspektor nicht. Wenn keine interaktive Auswahl verfügbar ist, verwendet das Formular ohne Argument lasttarget. Für Land- und statische Kacheln verwenden Sie InfoTile.

<a id="api-uo-infocolor"></a>
### [UO.InfoColor](DE-UO-Topic-diagnostics-introspection#uo-infocolor)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Protokolliert die Farbe des Objekts im Hexadezimalformat 0xHHHH. Ohne Argument wird lasttarget verwendet; Es gibt keinen Rückgabewert.

<a id="api-uo-inj2euo"></a>
### [UO.Inj2EUO](DE-UO-Topic-conversion-compatibility#uo-inj2euo)

[Konvertierung & Kompatibilität](DE-UO-Topic-conversion-compatibility)

Konvertiert 32-Bit serial in Literalnotation mit Basis 26 (A=0). Serial=0 ergibt „A“. Die Umkehrfunktion ist EUO2Inj.

<a id="api-uo-inparty"></a>
### [UO.InParty](DE-UO-Topic-party#uo-inparty)

[Gruppe](DE-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-int"></a>
### [UO.Int](DE-UO-Topic-character-Part-3#uo-int)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-int2hex"></a>
### [UO.Int2Hex](DE-UO-Topic-conversion-compatibility#uo-int2hex)

[Konvertierung & Kompatibilität](DE-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-invitetoparty"></a>
### [UO.InviteToParty](DE-UO-Topic-party#uo-invitetoparty)

[Gruppe](DE-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-isfemale"></a>
### [UO.IsFemale](DE-UO-Topic-character-Part-3#uo-isfemale)

[Charakter](DE-UO-Topic-character)

true wenn für den ausgewählten Charakter oder die ausgewählte Kreatur die weibliche Geschlechtsflagge gesetzt ist; andernfalls false.

<a id="api-uo-isflying"></a>
### [UO.IsFlying](DE-UO-Topic-character-Part-3#uo-isflying)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-isfrozen"></a>
### [UO.IsFrozen](DE-UO-Topic-character-Part-3#uo-isfrozen)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-ishouse"></a>
### [UO.IsHouse](DE-UO-Topic-multis-houses#uo-ishouse)

[Multis & Häuser](DE-UO-Topic-multis-houses)

Gibt true zurück, wenn das angegebene Objekt ein Mehrfachobjekt ist (Haus, Schiff oder eine andere Struktur mit mehreren Kacheln), andernfalls false.

<a id="api-uo-ismovable"></a>
### [UO.IsMovable](DE-UO-Topic-items#uo-ismovable)

[Gegenstände](DE-UO-Topic-items)

Gibt true zurück, wenn das angegebene Objekt beweglich ist, andernfalls false .

<a id="api-uo-isparalysed"></a>
### [UO.IsParalysed](DE-UO-Topic-character-Part-3#uo-isparalysed)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-isparalyzed"></a>
### [UO.IsParalyzed](DE-UO-Topic-character-Part-3#uo-isparalyzed)

[Charakter](DE-UO-Topic-character)

true, wenn der ausgewählte Charakter oder die ausgewählte Kreatur gelähmt (eingefroren) ist; andernfalls false.

<a id="api-uo-isrunning"></a>
### [UO.IsRunning](DE-UO-Topic-movement#uo-isrunning)

[Bewegung](DE-UO-Topic-movement)

true wenn der ausgewählte Charakter oder die ausgewählte Kreatur gerade läuft; andernfalls false.

<a id="api-uo-isyellowhits"></a>
### [UO.IsYellowHits](DE-UO-Topic-character-Part-3#uo-isyellowhits)

[Charakter](DE-UO-Topic-character)

Gibt true zurück, wenn das angegebene Mobiltelefon einen gelben Gesundheitsbalken hat (der Unverwundbarkeit oder einen Sonderstatus anzeigt), andernfalls false .

<a id="api-uo-keypress"></a>
### [UO.KeyPress](DE-UO-Topic-mouse-keyboard#uo-keypress)

[Maus und Tastatur](DE-UO-Topic-mouse-keyboard)

Emuliert einen Tastendruck mithilfe des virtuellen Windows-Tastencodes. Die optionale Anzahl und Verzögerung geben die Anzahl der Wiederholungen und die Verzögerung nach jedem Drücken an: standardmäßig 1 und 105 ms. Press ist ein Alias ​​von KeyPress. Die Eingabe wird vom aktiven Betriebssystemfenster empfangen; Der Befehl selbst aktiviert den Client nicht.

<a id="api-uo-launch"></a>
### [UO.Launch](DE-UO-Topic-scripts-runtime#uo-launch)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Führt das externe Programm Dateiname mit Parametern aus

<a id="api-uo-light"></a>
### [UO.Light](DE-UO-Topic-sound-visual-environment#uo-light)

[Sound & Visual Environment](DE-UO-Topic-sound-visual-environment)

Ändert die Beleuchtung im Spiel.

<a id="api-uo-lineid"></a>
### [UO.LineID](DE-UO-Topic-journal#uo-lineid)

[Journal](DE-UO-Topic-journal)

Gibt die Seriennummer (ID) des Lautsprechers aus dem letzten gefundenen Protokolleintrag zurück.

<a id="api-uo-lineindex"></a>
### [UO.LineIndex](DE-UO-Topic-journal#uo-lineindex)

[Journal](DE-UO-Topic-journal)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-linename"></a>
### [UO.LineName](DE-UO-Topic-journal#uo-linename)

[Journal](DE-UO-Topic-journal)

Gibt den Sprechernamen aus dem letzten gefundenen Protokolleintrag zurück.

<a id="api-uo-losoptions"></a>
### [UO.LOSOptions](DE-UO-Topic-world-geometry-Part-2#uo-losoptions)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

`LOSOptions` is no longer a state-only setting. `UO.CheckLOS(...)` consumes the current value on every check. The C# implementation evaluates the currently loaded ClassicUO map, land, static, multi and world-item tile data. Walls and impassable tiles block LOS; RunUO mode also respects `NoShoot`; POL can opt into `NoShoot` and window-through behavior with the flags above.

<a id="api-uo-mfgi"></a>
### [UO.MFGI](DE-UO-Topic-search-Part-2#uo-mfgi)

[Suchen](DE-UO-Topic-search)

Zeigt die aktuelle Liste der gefundenen serial über | an im Format 0xXXXXXXXX. Startet keine neue Suche.

<a id="api-uo-mobilecanberenamed"></a>
### [UO.MobileCanBeRenamed](DE-UO-Topic-mobiles#uo-mobilecanberenamed)

[Charaktere und Kreaturen](DE-UO-Topic-mobiles)

Gibt true zurück, wenn das angegebene Mobiltelefon umbenannt werden kann (z. B. Haustier oder Anhänger), andernfalls false .

<a id="api-uo-morph"></a>
### [UO.Morph](DE-UO-Topic-client-ui#uo-morph)

[Client UI](DE-UO-Topic-client-ui)

Ändert den Körper Ihres Charakters in den angegebenen Typ.

<a id="api-uo-msg"></a>
### [UO.Msg](DE-UO-Topic-speech-chat#uo-msg)

[Sprache und Chat](DE-UO-Topic-speech-chat)

Gibt Text an den Server aus.

<a id="api-uo-opendoor"></a>
### [UO.OpenDoor](DE-UO-Topic-movement-Part-2#uo-opendoor)

[Bewegung](DE-UO-Topic-movement)

Sendet eine Anfrage an den Server, die Tür für den Charakter zu öffnen.

<a id="api-uo-paralyzed"></a>
### [UO.Paralyzed](DE-UO-Topic-character-Part-4#uo-paralyzed)

[Charakter](DE-UO-Topic-character)

Gibt true zurück, wenn der eigene Charakter derzeit gelähmt (eingefroren) ist, andernfalls false.

<a id="api-uo-partyacceptinvite"></a>
### [UO.PartyAcceptInvite](DE-UO-Topic-party#uo-partyacceptinvite)

[Gruppe](DE-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partycanlootme"></a>
### [UO.PartyCanLootMe](DE-UO-Topic-party#uo-partycanlootme)

[Gruppe](DE-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partydeclineinvite"></a>
### [UO.PartyDeclineInvite](DE-UO-Topic-party#uo-partydeclineinvite)

[Gruppe](DE-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partyleave"></a>
### [UO.PartyLeave](DE-UO-Topic-party#uo-partyleave)

[Gruppe](DE-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-picking"></a>
### [UO.Picking](DE-UO-Topic-items-Part-2#uo-picking)

[Gegenstände](DE-UO-Topic-items)

Gibt 1 zurück, wenn der Cursor des Clients ein ausgewähltes Element hält, andernfalls 0. Dies ist der Status des Übertragungsvorgangs, nicht der Status des Ziels.

<a id="api-uo-playwav"></a>
### [UO.PlayWav](DE-UO-Topic-sound-visual-environment#uo-playwav)

[Sound & Visual Environment](DE-UO-Topic-sound-visual-environment)

Spielt die WAV-Datei asynchron ab.

<a id="api-uo-predictedx"></a>
### [UO.PredictedX](DE-UO-Topic-movement-Part-2#uo-predictedx)

[Bewegung](DE-UO-Topic-movement)

Gibt die vorhergesagte X-Koordinate eines Zeichens basierend auf dem aktuellen Bewegungspfad zurück.

<a id="api-uo-predictedy"></a>
### [UO.PredictedY](DE-UO-Topic-movement-Part-2#uo-predictedy)

[Bewegung](DE-UO-Topic-movement)

Gibt die vorhergesagte Y-Koordinate eines Zeichens basierend auf dem aktuellen Bewegungspfad zurück.

<a id="api-uo-predictedz"></a>
### [UO.PredictedZ](DE-UO-Topic-movement-Part-2#uo-predictedz)

[Bewegung](DE-UO-Topic-movement)

Gibt die vorhergesagte Z-Koordinate (Höhe) eines Zeichens basierend auf dem aktuellen Bewegungspfad zurück.

<a id="api-uo-press"></a>
### [UO.Press](DE-UO-Topic-mouse-keyboard#uo-press)

[Maus und Tastatur](DE-UO-Topic-mouse-keyboard)

Emuliert einen Tastendruck mithilfe des virtuellen Windows-Tastencodes. Die optionale Anzahl und Verzögerung geben die Anzahl der Wiederholungen und die Verzögerung nach jedem Drücken an: standardmäßig 1 und 105 ms. Press ist ein Alias ​​von KeyPress. Die Eingabe wird vom aktiven Betriebssystemfenster empfangen; Der Befehl selbst aktiviert den Client nicht.

<a id="api-uo-proxyip"></a>
### [UO.ProxyIP](DE-UO-Topic-proxy#uo-proxyip)

[Proxy](DE-UO-Topic-proxy)

Reports proxy state only. It deliberately does **not** return the game-server IP as a fake proxy address.

<a id="api-uo-proxyport"></a>
### [UO.ProxyPort](DE-UO-Topic-proxy#uo-proxyport)

[Proxy](DE-UO-Topic-proxy)

Reports proxy state only and does not mirror the game-server port.

<a id="api-uo-questrequest"></a>
### [UO.QuestRequest](DE-UO-Topic-quests-virtues#uo-questrequest)

[Quests & Tugenden](DE-UO-Topic-quests-virtues)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-random"></a>
### [UO.Random](DE-UO-Topic-files-json-data#uo-random)

[Dateien / JSON / Daten](DE-UO-Topic-files-json-data)

Gibt eine zufällige Ganzzahl im Bereich 0..maxnumber zurück

<a id="api-uo-rename"></a>
### [UO.Rename](DE-UO-Topic-mobiles#uo-rename)

[Charaktere und Kreaturen](DE-UO-Topic-mobiles)

Sendet eine Anfrage zum Umbenennen des Zeichens mobile in newName. Der Server entscheidet, ob eine Umbenennung zulässig ist. Der Befehl gibt nichts zurück.

<a id="api-uo-renamemobile"></a>
### [UO.RenameMobile](DE-UO-Topic-mobiles#uo-renamemobile)

[Charaktere und Kreaturen](DE-UO-Topic-mobiles)

Sendet eine Anfrage an den Server, das angegebene Mobiltelefon umzubenennen.

<a id="api-uo-requeststats"></a>
### [UO.RequestStats](DE-UO-Topic-character-Part-4#uo-requeststats)

[Charakter](DE-UO-Topic-character)

Sendet ein Statusanforderungspaket an den Server für das angegebene Mobiltelefon.

<a id="api-uo-resend"></a>
### [UO.Resend](DE-UO-Topic-client-connection#uo-resend)

[Client & Verbindung](DE-UO-Topic-client-connection)

Aktualisiert mindestens die genauen Koordinaten des Charakters und auf vielen Shards auch die umliegenden Objekte.

<a id="api-uo-salute"></a>
### [UO.Salute](DE-UO-Topic-speech-chat#uo-salute)

[Sprache und Chat](DE-UO-Topic-speech-chat)

Führt eine Feuerwerksanimation (Emotion) für den Charakter durch.

<a id="api-uo-scanint"></a>
### [UO.ScanInt](DE-UO-Topic-conversion-compatibility#uo-scanint)

[Konvertierung & Kompatibilität](DE-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-set"></a>
### [UO.Set](DE-UO-Topic-profiles-configuration#uo-set)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

In dieser Implementierung werden nur drei benannte Einstellungen geändert: finddistance (Suchentfernung), grabdelay (Übertragsverzögerung in ms), equipfordress (Ausrüstungsmodus bei Dress). Beim Vergleich der Namen wird die Groß-/Kleinschreibung nicht beachtet. Numerische und String-Überladungen verwenden denselben Pfad; Die Zeichenfolge unterstützt 0x/0X, eine ungültige Zahl wird zu 0. Ein unbekannter Name ändert die Einstellungen nicht und verursacht keinen Fehler. Dies ist kein universeller Setter aller 310-Laufzeitwerte.

<a id="api-uo-setarextparams"></a>
### [UO.SetARExtParams](DE-UO-Topic-character-Part-4#uo-setarextparams)

[Charakter](DE-UO-Topic-character)

The values are no longer stored as inert runtime-only strings. C# passes them into the actual ClassicUO reconnect selection pipeline:

<a id="api-uo-setarm"></a>
### [UO.SetArm](DE-UO-Topic-character-Part-4#uo-setarm)

[Charakter](DE-UO-Topic-character)

Merkt sich die Waffe, mit der der Charakter ausgerüstet ist, unter dem festgelegten Namen Name.

<a id="api-uo-setautobuydelay"></a>
### [UO.SetAutoBuyDelay](DE-UO-Topic-shops-vendors#uo-setautobuydelay)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Legt die Verzögerung (in Millisekunden) zwischen automatischen Käufen fest, die durch AutoBuy / AutoBuyEx ausgelöst werden.

<a id="api-uo-setautoselldelay"></a>
### [UO.SetAutoSellDelay](DE-UO-Topic-shops-vendors#uo-setautoselldelay)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Legt die Verzögerung (in Millisekunden) zwischen automatischen Verkäufen fest, die durch AutoSell ausgelöst werden.

<a id="api-uo-setbadlocation"></a>
### [UO.SetBadLocation](DE-UO-Topic-search-Part-2#uo-setbadlocation)

[Suchen](DE-UO-Topic-search)

Markiert eine Kartenkachel als unpassierbar für das Wegfindungssystem.

<a id="api-uo-setcatchbag"></a>
### [UO.SetCatchBag](DE-UO-Topic-containers#uo-setcatchbag)

[Container](DE-UO-Topic-containers)

Bezeichnet einen Container als „Fangbeutel“ – alle vom Charakter erhaltenen Gegenstände (Beute, Tausch usw.) werden automatisch in diesen Container verschoben.

<a id="api-uo-setdefault"></a>
### [UO.SetDefault](DE-UO-Topic-profiles-configuration#uo-setdefault)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Der Befehl wird verwendet, um die Standardrune im Standard-Runbook festzulegen.

<a id="api-uo-seteasyuo"></a>
### [UO.SetEasyUO](DE-UO-Topic-profiles-configuration#uo-seteasyuo)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Schreibt den Wert in die allgemeine EasyUO-Registrierung (nur Windows).

<a id="api-uo-setevent"></a>
### [UO.SetEvent](DE-UO-Topic-scripts-runtime#uo-setevent)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Registers or removes a legacy C# event handler. Registration captures the current state and does **not** execute the handler immediately. Supported live events are `SeeNewPlayer`, `Death`, `ChangeHitPoints`, `ChangeMana`, and `ChangeStamina`; they are evaluated while the script yields through `UO.Wait`. `repeat=false/0` is one-shot and is automatically disabled after the first matching transition; `repeat=true/1` remains armed. For historical compatibility, a non-numeric third argument such as `'exec OnChange'` is treated as the handler name and enables repeating mode.

<a id="api-uo-seteventproc"></a>
### [UO.SetEventProc](DE-UO-Topic-scripts-runtime#uo-seteventproc)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Registers a repeating handler through the same live-state event engine as `UO.SetEvent`. `Procname=''` unregisters the event. Registration does not execute the handler immediately; the handler is evaluated on subsequent `UO.Wait` yields when the documented event transition occurs.

<a id="api-uo-setrec"></a>
### [UO.SetRec](DE-UO-Topic-record-playback#uo-setrec)

[Aufnahme / Wiedergabe](DE-UO-Topic-record-playback)

`UO.SetRec()` is the one-shot recorder. It clears the previous recording, arms capture, then lets the next compatible legacy `UO.*` command execute normally while storing the command name together with its typed arguments. The recorder disarms immediately after that one capture; `UO.UseRec()` replays the saved action.

<a id="api-uo-setseason"></a>
### [UO.SetSeason](DE-UO-Topic-sound-visual-environment#uo-setseason)

[Sound & Visual Environment](DE-UO-Topic-sound-visual-environment)

Legt die Jahreszeit entsprechend der Jahreszeitennummer fest: 0 – Standard (aktuell) 1 – Frühling 2 – Sommer 3 – Herbst 4 – Winter 5 – Trostlosigkeit (Dürre)

<a id="api-uo-setshowz"></a>
### [UO.SetShowZ](DE-UO-Topic-client-ui#uo-setshowz)

[Client UI](DE-UO-Topic-client-ui)

Speichert die lokale Flagge showZ (0/1). Dieses Flag ist nicht mit dem Rendern verbunden: Der Befehl selbst beinhaltet keine Höhenanzeige. Es sollte nicht als aktiver Schalter UI beschrieben werden.

<a id="api-uo-setsilentmode"></a>
### [UO.SetSilentMode](DE-UO-Topic-client-ui#uo-setsilentmode)

[Client UI](DE-UO-Topic-client-ui)

Controls automatic diagnostic output to the Info Window. When silent mode is disabled (`false`), Gump description/query helpers may both return their data and mirror the lines into the Info Window. When silent mode is enabled (`true`), those helpers return data without automatic Info Window output.

<a id="api-uo-setstatlockstate"></a>
### [UO.SetStatLockState](DE-UO-Topic-character-Part-4#uo-setstatlockstate)

[Charakter](DE-UO-Topic-character)

Sendet eine Anfrage an den Server, den Sperrstatus der Eigenschaften eines Charakters zu ändern.

<a id="api-uo-setstatstate"></a>
### [UO.SetStatState](DE-UO-Topic-character-Part-4#uo-setstatstate)

[Charakter](DE-UO-Topic-character)

Alias ​​​​für SetStatLockState .

<a id="api-uo-shardname"></a>
### [UO.ShardName](DE-UO-Topic-client-connection#uo-shardname)

[Client & Verbindung](DE-UO-Topic-client-connection)

Gibt den Namen des Shards zurück, mit dem der Charakter aktuell verbunden ist (oder zuletzt verbunden war).

<a id="api-uo-shutdownwindows"></a>
### [UO.ShutdownWindows](DE-UO-Topic-conversion-compatibility#uo-shutdownwindows)

[Konvertierung & Kompatibilität](DE-UO-Topic-conversion-compatibility)

Ein registrierter kompatibler Name, dessen Ausführung in ClassicUO ausdrücklich verboten ist: löst NativeSubrutineException aus. Windows lässt sich nicht herunterfahren. Nicht als Befehl zum Herunterfahren des Betriebssystems verwenden.

<a id="api-uo-snap"></a>
### [UO.Snap](DE-UO-Topic-client-ui#uo-snap)

[Client UI](DE-UO-Topic-client-ui)

Speichert einen Snapshot des Clients über TakeScreenshot. Ohne Argumente werden der Standardname, quality=100 und includeUi=1 ausgewählt. Qualität ist auf 1–100 beschränkt; includeUi bestimmt, ob die Schnittstelle aktiviert ist. Gibt das Ergebnis eines Client-Speichervorgangs zurück.

<a id="api-uo-snoop"></a>
### [UO.Snoop](DE-UO-Topic-skills#uo-snoop)

[Fähigkeiten](DE-UO-Topic-skills)

Öffnet einen leeren Container, ähnlich wie bei Object, oder wird durch das Fadenkreuz angezeigt, wenn keine Parameter angegeben sind.

<a id="api-uo-sound"></a>
### [UO.Sound](DE-UO-Topic-sound-visual-environment#uo-sound)

[Sound & Visual Environment](DE-UO-Topic-sound-visual-environment)

Spielt den Spielsound entsprechend der SND-Nummer ab.

<a id="api-uo-stealthcnt"></a>
### [UO.StealthCnt](DE-UO-Topic-skills#uo-stealthcnt)

[Fähigkeiten](DE-UO-Topic-skills)

Gibt die Anzahl der Schritte zurück, die der Charakter im Stealth-Modus zurückgelegt hat.

<a id="api-uo-stealthinfo"></a>
### [UO.ClientInfo](DE-UO-Topic-diagnostics-introspection#uo-clientinfo)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Returns information about the actual product version and embedded ClassicUO / BadNewbie / C# IDE runtime as `[productName, productVersion, clientPath]`. The version is sourced from the current C# IDE product version instead of the old hard-coded compatibility value `1.0`.

<a id="api-uo-Convert.ToString"></a>
### UO.Str

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksanim"></a>
### [UO.TicksAnim](DE-UO-Topic-sound-visual-environment#uo-ticksanim)

[Sound & Visual Environment](DE-UO-Topic-sound-visual-environment)

Gibt die gespeicherte Timer-Beschriftung in Zehntelsekunden zurück. In dieser Implementierung wird es insbesondere dann aktualisiert, wenn die Move()-Prüfung erfolgreich ist. Dies ist kein separater Animationsbildzähler.

<a id="api-uo-ticksuse"></a>
### [UO.TicksUse](DE-UO-Topic-items-Part-2#uo-ticksuse)

[Gegenstände](DE-UO-Topic-items)

Gibt die gespeicherte Bezeichnung UO.Timer zum Anwenden des Objekts zurück. Die Einheit ist eine Zehntelsekunde.

<a id="api-uo-togglefly"></a>
### [UO.ToggleFly](DE-UO-Topic-character-Part-4#uo-togglefly)

[Charakter](DE-UO-Topic-character)

Schaltet den Flugmodus für den Gargoyle-Charakter um.

<a id="api-uo-unsetarm"></a>
### [UO.UnsetArm](DE-UO-Topic-character-Part-5#uo-unsetarm)

[Charakter](DE-UO-Topic-character)

Entfernt das gespeicherte Waffenset „Name“ aus dem Speicher.

<a id="api-uo-unsetcatchbag"></a>
### [UO.UnsetCatchBag](DE-UO-Topic-containers#uo-unsetcatchbag)

[Container](DE-UO-Topic-containers)

Setzt den aktuellen „Fangsack“ zurück.

<a id="api-uo-usefromground"></a>
### [UO.UseFromGround](DE-UO-Topic-items-Part-2#uo-usefromground)

[Gegenstände](DE-UO-Topic-items)

Sucht nach einem Objekt des angegebenen Typs und der angegebenen Farbe auf dem Boden und verwendet es dann (double-Klick).

<a id="api-uo-useotherpaperdollscroll"></a>
### [UO.UseOtherPaperdollScroll](DE-UO-Topic-character-Part-5#uo-useotherpaperdollscroll)

[Charakter](DE-UO-Topic-character)

Öffnet die Charakterstatus-Schriftrolle (Charakterstatus, aus dem Paperdoll-Fenster) für das angegebene Mobiltelefon.

<a id="api-uo-useproxy"></a>
### [UO.UseProxy](DE-UO-Topic-proxy#uo-useproxy)

[Proxy](DE-UO-Topic-proxy)

Compatibility query for proxy mode. The current ClassicUO/C# embedded runtime does not expose a separate proxy transport, so this returns `0` rather than pretending the normal game connection is a proxy.

<a id="api-uo-userec"></a>
### [UO.UseRec](DE-UO-Topic-record-playback#uo-userec)

[Aufnahme / Wiedergabe](DE-UO-Topic-record-playback)

Replays the command and typed arguments stored by the `UO.SetRec()` recorder through the same legacy compatibility dispatcher. Replay does not consume the recording, so the same action can be executed repeatedly. If no valid recording exists, `UO.UseRec()` performs no action and reports the missing recording in a connected client.

<a id="api-uo-useselfpaperdollscroll"></a>
### [UO.UseSelfPaperdollScroll](DE-UO-Topic-character-Part-5#uo-useselfpaperdollscroll)

[Charakter](DE-UO-Topic-character)

Öffnet den Charakterstatus-Scroller (aus dem Paperdoll-Fenster) für den aktuellen Charakter.

<a id="api-uo-usevirtue"></a>
### [UO.UseVirtue](DE-UO-Topic-quests-virtues#uo-usevirtue)

[Quests & Tugenden](DE-UO-Topic-quests-virtues)

Aktiviert die angegebene Tugend.

<a id="api-uo-version"></a>
### [UO.Version](DE-UO-Topic-diagnostics-introspection#uo-version)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Prints the real C# product version from the active ClassicUO / BadNewbie / C# IDE client. The value is sourced from the live product-version bridge and is not a hard-coded compatibility placeholder.
