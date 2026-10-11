[Українська](Runtime-API-24-Persistent-State) · [Русский](RU-Runtime-API-24-Persistent-State) · [English](EN-Runtime-API-24-Persistent-State) · [Deutsch](DE-Runtime-API-24-Persistent-State) · [Français](FR-Runtime-API-24-Persistent-State) · [Italiano](IT-Runtime-API-24-Persistent-State) · [Español](ES-Runtime-API-24-Persistent-State) · [繁體中文](ZH-TW-Runtime-API-24-Persistent-State) · [日本語](JA-Runtime-API-24-Persistent-State) · [한국어](KO-Runtime-API-24-Persistent-State)

# Laufzeit API – Persistenter Zustand

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-adddir"></a>
### [UO.AddDir](DE-API-UO-AddDir)

[Bewegung](DE-UO-Topic-movement)

Fügt die übergebenen Werte zur gleichnamigen Kompatibilitätsliste für die aktuelle Laufzeit hinzu. Elemente werden über |; serialisiert. Dies ist eine Änderung der lokalen Liste, keine eigenständige Spielaktion.

<a id="api-uo-addfigure"></a>
### [UO.AddFigure](DE-API-UO-AddFigure)

[Client UI](DE-UO-Topic-client-ui)

Creates a persistent client-side overlay entry used by the actual ClassicUO `WorldMapGump`. The map renders line, ellipse, rectangle, direction-arrow and text figure kinds. World-coordinate figures follow the current map transform/zoom; screen-coordinate figures are relative to the map gump. The returned ID is used by `UpdateFigure` and `RemoveFigure`.

<a id="api-uo-addgate"></a>
### [UO.AddGate](DE-API-UO-AddGate)

[Magie](DE-UO-Topic-magic)

Der Befehl wird verwendet, um dem Standardobjekt-Runbook eine Gate-Gebühr hinzuzufügen.

<a id="api-uo-alarm"></a>
### [UO.Alarm](DE-API-UO-Alarm)

[Sound & Visual Environment](DE-UO-Topic-sound-visual-environment)

Gibt das Wort Alarm im lokalen ClassicUO-Syslog aus. Wird als Hinweis zum Eintreten einer Bedingung im Skript verwendet.

<a id="api-uo-alwaysrun"></a>
### [UO.AlwaysRun](DE-API-UO-AlwaysRun)

[Bewegung](DE-UO-Topic-movement)

Ändert den Status des Kontrollkästchens in den Client-Optionen „Immer ausführen“ (sofern der Client diese Option unterstützt).

<a id="api-uo-apinameexists"></a>
### [UO.ApiNameExists](DE-API-UO-ApiNameExists)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Gibt 1 zurück, wenn der angegebene Befehlsname zur Laufzeit registriert ist, andernfalls 0. Um die Anzahl der Argumente zu überprüfen, verwenden Sie ApiSignatureExists, für Werte ohne Aufruf verwenden Sie ApiParameterExists.

<a id="api-uo-apiparameterexists"></a>
### [UO.ApiParameterExists](DE-API-UO-ApiParameterExists)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Überprüft einen registrierten Laufzeitwert oder ein benanntes Objekt. Gibt 1 oder 0 zurück. Ein leerer Name ergibt 0; Optionen mit UO werden geprüft. und ohne Präfix.

<a id="api-uo-apisignatureexists"></a>
### [UO.ApiSignatureExists](DE-API-UO-ApiSignatureExists)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Gibt 1 zurück, wenn eine Registrierung des angegebenen Namens mit der angegebenen Anzahl von Argumenten vorliegt. Hierbei handelt es sich um eine Namens- und Aritätsprüfung, nicht um eine Bestätigung von Werttypen oder der Verfügbarkeit von Spielobjekten.

<a id="api-uo-arm"></a>
### [UO.Arm](DE-API-UO-Arm)

[Charakter](DE-UO-Topic-character)

Entfernt alle Waffen und bewaffnet sich dann mit dem my_name-Satz, der zuvor mit dem Befehl SetArm gespeichert wurde.

<a id="api-uo-autobuy"></a>
### [UO.AutoBuy](DE-API-UO-AutoBuy)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Installiert einen automatischen Hook für den Einkauf bei Anbietern.

<a id="api-uo-autobuyex"></a>
### [UO.AutoBuyEx](DE-API-UO-AutoBuyEx)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Erweiterte Version von AutoBuy mit zusätzlicher Filterung nach Preis und Artikelname.

<a id="api-uo-autosell"></a>
### [UO.AutoSell](DE-API-UO-AutoSell)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Richtet einen automatischen Hook für den Verkauf an Lieferanten ein.

<a id="api-uo-bandageself"></a>
### [UO.BandageSelf](DE-API-UO-BandageSelf)

[Kampf](DE-UO-Topic-combat)

Versucht, den aktuellen Charakter mit Bandagen zu versehen.

<a id="api-uo-booksetheader"></a>
### [UO.BookSetHeader](DE-API-UO-BookSetHeader)

[Bücher](DE-UO-Topic-books)

Finds the currently open `ModernBookGump`, verifies that it is editable, updates the visible title/author controls and sends `Send_BookHeaderChanged` (or the old-protocol header packet when required by the client version).

<a id="api-uo-bow"></a>
### [UO.Bow](DE-API-UO-Bow)

[Sprache und Chat](DE-UO-Topic-speech-chat)

Führt die „Verbeugung“-Geste aus – der Charakter verbeugt sich.

<a id="api-uo-boxhack"></a>
### [UO.BoxHack](DE-API-UO-BoxHack)

[Konvertierung & Kompatibilität](DE-UO-Topic-conversion-compatibility)

Veralteter Befehl zum Reparieren eines anderen nativen Clients. In ClassicUO wird lediglich eine Meldung ausgegeben, dass ein solcher Patch nicht erforderlich ist. Beeinträchtigt weder Bewegung, Sprache noch Behälter.

<a id="api-uo-buy"></a>
### [UO.Buy](DE-API-UO-Buy)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

An den Namen des Verkäufers hängt name das Schlüsselwort Purchase aus der Datei „injection.ini“ (normalerweise „buy“) an und spricht diesen Satz aus. Anschließend kauft er Dinge gemäß der Liste im Kaufmenü, die der Verkäufer anzeigt.

<a id="api-uo-canchangename"></a>
### [UO.CanChangeName](DE-API-UO-CanChangeName)

[Charaktere und Kreaturen](DE-UO-Topic-mobiles)

Gibt einen Zeiger auf die Möglichkeit zurück, den Namen des angegebenen Zeichens zu ändern.

<a id="api-uo-checklag"></a>
### [UO.CheckLag](DE-API-UO-CheckLag)

[Client & Verbindung](DE-UO-Topic-client-connection)

Sends a tokenized 0x73 ping packet and waits for the matching server echo up to timeoutMS. It does not substitute IsOnline() for a network round trip.

<a id="api-uo-checklos"></a>
### [UO.CheckLOS](DE-API-UO-CheckLOS)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

Ein positives Ergebnis erfordert das Erreichen des Endpunkts. Das Überschreiten des Durchquerungslimits und ungültige Koordinaten gelten nicht als Erfolg.

<a id="api-uo-circletrans"></a>
### [UO.CircleTrans](DE-API-UO-CircleTrans)

[Client UI](DE-UO-Topic-client-ui)

Ändert den Status des Kontrollkästchens in den Clientoptionen von Transparency Circle.

<a id="api-uo-clearfigures"></a>
### [UO.ClearFigures](DE-API-UO-ClearFigures)

[Client UI](DE-UO-Topic-client-ui)

Clears every client-side map figure created through the C# `AddFigure` API. Normal World Map marker files/user markers are not affected.

<a id="api-uo-clearinfowindow"></a>
### [UO.ClearInfoWindow](DE-API-UO-ClearInfoWindow)

[Client UI](DE-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-closeuo"></a>
### [UO.CloseUO](DE-API-UO-CloseUO)

[Client & Verbindung](DE-UO-Topic-client-connection)

Schließen Sie das Ultima Online-Clientfenster.

<a id="api-uo-concolor"></a>
### [UO.ConColor](DE-API-UO-ConColor)

[Client UI](DE-UO-Topic-client-ui)

Ändert die Farbe des Textes, den Injection in die Konsole schreibt.

<a id="api-uo-connect"></a>
### [UO.Connect](DE-API-UO-Connect)

[Client & Verbindung](DE-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-consoleentryreply"></a>
### [UO.ConsoleEntryReply](DE-API-UO-ConsoleEntryReply)

[Menüs und Kontextmenüs](DE-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-consoleentryunicodereply"></a>
### [UO.ConsoleEntryUnicodeReply](DE-API-UO-ConsoleEntryUnicodeReply)

[Menüs und Kontextmenüs](DE-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-convertintegertoflags"></a>
### [UO.ConvertIntegerToFlags](DE-API-UO-ConvertIntegerToFlags)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-disarm"></a>
### [UO.Disarm](DE-API-UO-Disarm)

[Charakter](DE-UO-Topic-character)

Entfernt Gegenstände aus beiden Händen (rechts und links) in den Rucksack des Charakters.

<a id="api-uo-disconnect"></a>
### [UO.Disconnect](DE-API-UO-Disconnect)

[Client & Verbindung](DE-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-dismount"></a>
### [UO.Dismount](DE-API-UO-Dismount)

[Charakter](DE-UO-Topic-character)

Steigen Sie vom Pferd und stecken Sie einen „Sattel“ in Ihren Rucksack – einen Gegenstand, der mit dem Pferd verbunden ist.

<a id="api-uo-dist"></a>
### [UO.Dist](DE-API-UO-Dist)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

Gibt den Abstand in Kacheln zwischen zwei Punkten (X1, Y1) und (X2, Y2) zurück.

<a id="api-uo-drag"></a>
### [UO.Drag](DE-API-UO-Drag)

[Gegenstände](DE-UO-Topic-items)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dump"></a>
### [UO.Dump](DE-API-UO-Dump)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Schreibt alle weltweit bekannten Dinge in eine Protokolldatei und gibt die wichtigsten Parameter an.

<a id="api-uo-dye"></a>
### [UO.Dye](DE-API-UO-Dye)

[Gegenstände](DE-UO-Topic-items)

Aus Kompatibilitätsgründen wird der alte Befehl beibehalten.

<a id="api-uo-emoteaction"></a>
### [UO.EmoteAction](DE-API-UO-EmoteAction)

[Sprache und Chat](DE-UO-Topic-speech-chat)

Übergibt den Stringnamen der Animation/Aktion an GameActions.EmoteAction. Dies ist eine Charakteraktion, kein Drucken von normalem Text in ein Tagebuch.

<a id="api-uo-euo2id"></a>
### [UO.EUO2ID](DE-API-UO-EUO2ID)

[Konvertierung & Kompatibilität](DE-UO-Topic-conversion-compatibility)

Dekodiert den Buchstabeneintrag EasyUO in eine numerische Kennung. Beide Befehle verwenden DecodeEasyUoId; Das Ergebnis ist int, keine Hex-Zeichenfolge.

<a id="api-uo-euo2inj"></a>
### [UO.EUO2Inj](DE-API-UO-EUO2Inj)

[Konvertierung & Kompatibilität](DE-UO-Topic-conversion-compatibility)

Konvertiert die Literalnotation serial EasyUO (Basis 26, A=0) in die Hex-String-Injection. Bei Buchstaben wird die Groß-/Kleinschreibung nicht beachtet; Nicht-Buchstabenzeichen werden übersprungen. Die Umkehrfunktion ist Inj2EUO.

<a id="api-uo-exists"></a>
### [UO.Exists](DE-API-UO-Exists)

[Gegenstände](DE-UO-Topic-items)

Überprüft, ob serial in der geladenen Client-Welt vorhanden ist: 1 – Objekt gefunden, 0 – nicht. Die Zeichenfolgenüberladung löst zunächst den Objektnamen auf. Die Abwesenheit in der Client-Welt ist kein Beweis für eine Löschung auf dem Server.

<a id="api-uo-extendedinfo"></a>
### [UO.ExtendedInfo](DE-API-UO-ExtendedInfo)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Gibt erweiterte Informationen zu einem Zeichen als TExtendedInfo-Eintrag zurück.

<a id="api-uo-fillinfowindow"></a>
### [UO.FillInfoWindow](DE-API-UO-FillInfoWindow)

[Client UI](DE-UO-Topic-client-ui)

Writes to the Info Window through the client text-information route. It does not merely emit a normal in-game/system chat message.

<a id="api-uo-fillnewwindow"></a>
### [UO.FillNewWindow](DE-API-UO-FillNewWindow)

[Client UI](DE-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-filterspeech"></a>
### [UO.FilterSpeech](DE-API-UO-FilterSpeech)

[Sprache und Chat](DE-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-filterweather"></a>
### [UO.FilterWeather](DE-API-UO-FilterWeather)

[Sound & Visual Environment](DE-UO-Topic-sound-visual-environment)

Aktiviert/deaktiviert die Berechtigung zum Ändern des Wetters.

<a id="api-uo-fixtalk"></a>
### [UO.FixTalk](DE-API-UO-FixTalk)

[Sprache und Chat](DE-UO-Topic-speech-chat)

Veralteter Befehl zum Reparieren eines anderen nativen Clients. In ClassicUO wird lediglich eine Meldung ausgegeben, dass ein solcher Patch nicht erforderlich ist. Beeinträchtigt weder Bewegung, Sprache noch Behälter.

<a id="api-uo-flying"></a>
### [UO.Flying](DE-API-UO-Flying)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-fontcolor"></a>
### [UO.FontColor](DE-API-UO-FontColor)

[Client UI](DE-UO-Topic-client-ui)

Legt die Sprachfarbe Ihres Charakters fest.

<a id="api-uo-forget"></a>
### [UO.Forget](DE-API-UO-Forget)

[Gegenstände](DE-UO-Topic-items)

Entfernt ein Objekt aus dem Injektionsspeicher.

<a id="api-uo-foundedparamid"></a>
### [UO.FoundedParamId](DE-API-UO-FoundedParamId)

[Journal](DE-UO-Topic-journal)

Compatibility alias for the pattern-selection state used by journal searches. For `'first|second|third'`, matching `second` sets `FoundedParamId()` to `1`. It no longer exposes the internal ClassicUO journal text/message type.

<a id="api-uo-frozen"></a>
### [UO.Frozen](DE-API-UO-Frozen)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-funrunning"></a>
### [UO.FunRunning](DE-API-UO-FunRunning)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Gibt 1 zurück, wenn die Prozedur vom Manager C# gefunden wurde und derzeit ausgeführt wird, andernfalls 0. Argument ist der Name der Prozedur.

<a id="api-uo-gameserveripstring"></a>
### [UO.GameServerIPString](DE-API-UO-GameServerIPString)

[Client & Verbindung](DE-UO-Topic-client-connection)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getaltname"></a>
### [UO.GetAltName](DE-API-UO-GetAltName)

[Gegenstände](DE-UO-Topic-items)

Gibt den „alternativen Namen“ des Objekts mit ObjID zurück.

<a id="api-uo-getautobuydelay"></a>
### [UO.GetAutoBuyDelay](DE-API-UO-GetAutoBuyDelay)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Gibt die Verzögerung (in Millisekunden) zurück, die nach jedem automatischen Kaufvorgang über AutoBuy oder AutoBuyEx angewendet wird.

<a id="api-uo-getautoselldelay"></a>
### [UO.GetAutoSellDelay](DE-API-UO-GetAutoSellDelay)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Gibt die Verzögerung (in Millisekunden) zurück, die nach jedem automatischen Verkaufsvorgang bis AutoSell angewendet wird.

<a id="api-uo-getbuffbarinfo"></a>
### [UO.GetBuffBarInfo](DE-API-UO-GetBuffBarInfo)

[Buffs & Effekte](DE-UO-Topic-buffs-effects)

Gibt eine Liste der aktiven Buffs und Debuffs des Charakters zurück.

<a id="api-uo-getcliloc"></a>
### [UO.GetCliloc](DE-API-UO-GetCliloc)

[Lokalisierung](DE-UO-Topic-localization)

Gibt den Text des Tooltips eines Objekts mit ObjID als vorgefertigten String zurück.

<a id="api-uo-getclilocbyid"></a>
### [UO.GetClilocByID](DE-API-UO-GetClilocByID)

[Lokalisierung](DE-UO-Topic-localization)

Gibt eine lokalisierte Cliloc-Zeichenfolge an der angegebenen ClilocID zurück.

<a id="api-uo-getcolor"></a>
### [UO.GetColor](DE-API-UO-GetColor)

[Gegenstände](DE-UO-Topic-items)

Gibt die Farbe (hue) des Objekts mit ObjID zurück.

<a id="api-uo-getcontent"></a>
### [UO.GetContent](DE-API-UO-GetContent)

[Container](DE-UO-Topic-containers)

Gibt den Inhalt des Containers mit ID als Array von TContentItemData-Einträgen zurück.

<a id="api-uo-getdex"></a>
### [UO.GetDex](DE-API-UO-GetDex)

[Charakter](DE-UO-Topic-character)

Reads Dexterity from `PlayerMobile`. `UO.GetDex()` is equivalent to reading the active player's value. `UO.GetDex(self)` reads the same value.

<a id="api-uo-getdir"></a>
### [UO.GetDir](DE-API-UO-GetDir)

[Bewegung](DE-UO-Topic-movement)

Gibt einen Objektparameter zurück (standardmäßig Spielercharakter) – Richtung, von 0 bis 7

<a id="api-uo-geteasyuo"></a>
### [UO.GetEasyUO](DE-API-UO-GetEasyUO)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Gibt den Wert der globalen EasyUO-Variable anhand ihrer Indexnummer zurück.

<a id="api-uo-getflags"></a>
### [UO.GetFlags](DE-API-UO-GetFlags)

[Gegenstände](DE-UO-Topic-items)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getflying"></a>
### [UO.GetFlying](DE-API-UO-GetFlying)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-getfrozen"></a>
### [UO.GetFrozen](DE-API-UO-GetFrozen)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-getgraphic"></a>
### [UO.GetGraphic](DE-API-UO-GetGraphic)

[Gegenstände](DE-UO-Topic-items)

Gibt einen Objektparameter zurück (standardmäßig Spielercharakter) – Objekttyp

<a id="api-uo-getinfo"></a>
### [UO.GetInfo](DE-API-UO-GetInfo)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

In der aktuellen Implementierung nimmt es die genaue Zeichenfolge „character“ und gibt den Namen seines Charakters zurück. Für jeden anderen Wert wird die Zeichenfolge „UNKNOWN“ zurückgegeben. Dies ist weder ein Info-Fensterbefehl noch eine allgemeine Abfrage beliebiger Eigenschaften.

<a id="api-uo-getint"></a>
### [UO.GetInt](DE-API-UO-GetInt)

[Charakter](DE-UO-Topic-character)

Reads Intelligence from `PlayerMobile`. `UO.GetInt()` is equivalent to reading the active player's value. `UO.GetInt(self)` reads the same value.

<a id="api-uo-getlocked"></a>
### [UO.GetLocked](DE-API-UO-GetLocked)

[Gegenstände](DE-UO-Topic-items)

Liest das Paralyse-Flag des geladenen Charakters: 1 – IsParalyzed ist gesetzt, andernfalls 0. Überprüft weder Truhen- noch Türschlösser.

<a id="api-uo-getmapcell"></a>
### [UO.GetMapCell](DE-API-UO-GetMapCell)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-getmobile"></a>
### [UO.GetMobile](DE-API-UO-GetMobile)

[Charaktere und Kreaturen](DE-UO-Topic-mobiles)

Gibt detaillierte Daten über das Mobiltelefon von ID als TMobileData-Datensatz zurück.

<a id="api-uo-getmobiles"></a>
### [UO.GetMobiles](DE-API-UO-GetMobiles)

[Charaktere und Kreaturen](DE-UO-Topic-mobiles)

Zählt nur geladene World.Mobiles auf; Gewöhnliche Item-Objekte sind ausgeschlossen. Optionale Filter und die nächstgelegene Reihenfolge werden vom gemeinsamen Suchkern angewendet.

<a id="api-uo-getname"></a>
### [UO.GetName](DE-API-UO-GetName)

[Gegenstände](DE-UO-Topic-items)

Gibt den Namen des Objekts mit ObjID zurück.

<a id="api-uo-getparalisa"></a>
### [UO.GetParalisa](DE-API-UO-GetParalisa)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-getparalysed"></a>
### [UO.GetParalysed](DE-API-UO-GetParalysed)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-getparalyzed"></a>
### [UO.GetParalyzed](DE-API-UO-GetParalyzed)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-getparent"></a>
### [UO.GetParent](DE-API-UO-GetParent)

[Container](DE-UO-Topic-containers)

Gibt ID des übergeordneten Containers des Objekts mit ObjID zurück.

<a id="api-uo-getprice"></a>
### [UO.GetPrice](DE-API-UO-GetPrice)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Gibt den Preis eines Objekts mit ObjID zurück.

<a id="api-uo-getquantity"></a>
### [UO.GetQuantity](DE-API-UO-GetQuantity)

[Gegenstände](DE-UO-Topic-items)

Gibt die Stapelgröße (Anzahl) des Objekts mit ObjID zurück.

<a id="api-uo-getquestarrow"></a>
### [UO.GetQuestArrow](DE-API-UO-GetQuestArrow)

[Quests & Tugenden](DE-UO-Topic-quests-virtues)

Returns the quest-arrow state directly as [exists, x, y]. This is the C# adaptation of the historical Pascal var/out point.

<a id="api-uo-getresist"></a>
### [UO.GetResist](DE-API-UO-GetResist)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getrun"></a>
### [UO.GetRun](DE-API-UO-GetRun)

[Bewegung](DE-UO-Topic-movement)

Gibt einen Parameter des Objekts zurück (standardmäßig der Spielercharakter) – ob es läuft.

<a id="api-uo-getstatlockstate"></a>
### [UO.GetStatLockState](DE-API-UO-GetStatLockState)

[Charakter](DE-UO-Topic-character)

Gibt den Sperrstatus des angegebenen Merkmals zurück.

<a id="api-uo-getstr"></a>
### [UO.GetStr](DE-API-UO-GetStr)

[Charakter](DE-UO-Topic-character)

Reads Strength from `PlayerMobile`. `UO.GetStr()` is equivalent to reading the active player's value. `UO.GetStr(self)` reads the same value.

<a id="api-uo-getsurfacez"></a>
### [UO.GetSurfaceZ](DE-API-UO-GetSurfaceZ)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

Gibt die durchschnittliche Oberflächenhöhe (Z) von Landschaftskacheln an einem angegebenen Kartenpunkt zurück.

<a id="api-uo-gettitle"></a>
### [UO.GetTitle](DE-API-UO-GetTitle)

[Charakter](DE-UO-Topic-character)

Gibt den Titel (Suffix) eines Objekts oder Mobiles mit der angegebenen ObjID zurück.

<a id="api-uo-gettooltip"></a>
### [UO.GetTooltip](DE-API-UO-GetTooltip)

[Gegenstände](DE-UO-Topic-items)

Reads the current Object Property List. If the OPL is not cached yet, C# requests it from the shard and waits up to approximately **200 ms**, polling without blocking the ClassicUO UI thread. If data arrives, the object name and property text are combined into one string.

<a id="api-uo-gettooltiprec"></a>
### [UO.GetTooltipRec](DE-API-UO-GetTooltipRec)

[Gegenstände](DE-UO-Topic-items)

If structured OPL data is not cached, requests it and waits up to approximately **120 ms** without blocking the UI thread.

<a id="api-uo-getusercodepage"></a>
### [UO.GetUserCodepage](DE-API-UO-GetUserCodepage)

[Lokalisierung](DE-UO-Topic-localization)

Gibt die CodePage-Kodierung zurück. Standardkodierung der aktuellen .NET-Laufzeit. Hierbei handelt es sich nicht um einen Client-Sprachwechsel oder ein Windows-ANSI-Kodierungsversprechen; modern .NET gibt normalerweise UTF-8 (65001) zurück.

<a id="api-uo-getword"></a>
### [UO.GetWord](DE-API-UO-GetWord)

[Dateien / JSON / Daten](DE-UO-Topic-files-json-data)

Teilt eine Zeichenfolge in Wörter auf und gibt das Wort mit dem Index FROM NULL zurück. Ohne Trennzeichen werden Leerzeichen verwendet, leere Teile werden entfernt. Ein nicht erreichbarer Index gibt eine leere Zeichenfolge zurück.

<a id="api-uo-ground"></a>
### [UO.Ground](DE-API-UO-Ground)

[Container](DE-UO-Topic-containers)

Gibt einen speziellen Wert zurück, der den Boden als Ziel oder Bestimmungsort in den Objekthandhabungs- und Suchmethoden angibt.

<a id="api-uo-help"></a>
### [UO.Help](DE-API-UO-Help)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Druckt einen Hinweis zur Verwendung von UO.* und den Pfad zu „Manuell“ in den C#-Einstellungen. Dies ist ein kurzer Tipp und kein Hilfe-Download aus dem Internet.

<a id="api-uo-helprequest"></a>
### [UO.HelpRequest](DE-API-UO-HelpRequest)

[Client UI](DE-UO-Topic-client-ui)

Sendet eine Anfrage an den Server, um ein Hilfefenster anzuzeigen (ähnlich dem Drücken der Schaltfläche „Help“ im Spielclient).

<a id="api-uo-hex2int"></a>
### [UO.Hex2Int](DE-API-UO-Hex2Int)

[Konvertierung & Kompatibilität](DE-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-http-body"></a>
### [UO.HTTP_Body](DE-API-UO-HTTP_Body)

[HTTP](DE-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-http-get"></a>
### [UO.HTTP_Get](DE-API-UO-HTTP_Get)

[HTTP](DE-UO-Topic-http)

Performs an HTTP GET. The one-argument form returns/uses the registered text semantics; the LStream overload writes raw response bytes to a supported C# MemoryStream/File target.

<a id="api-uo-http-header"></a>
### [UO.HTTP_Header](DE-API-UO-HTTP_Header)

[HTTP](DE-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-http-post"></a>
### [UO.HTTP_Post](DE-API-UO-HTTP_Post)

[HTTP](DE-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-info"></a>
### [UO.Info](DE-API-UO-Info)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Ermöglicht ohne Argument die lokale Ausrichtung zur Auswahl eines geladenen Gegenstands oder Charakters. Nach der Auswahl öffnet sich das Fenster C# Objektinformationen und zeigt die Informationen im Protokoll an. Das Info(serial)-Formular zeigt sofort Text über das angegebene Objekt im Protokoll an und öffnet den Inspektor nicht. Wenn keine interaktive Auswahl verfügbar ist, verwendet das Formular ohne Argument lasttarget. Für Land- und statische Kacheln verwenden Sie InfoTile.

<a id="api-uo-infocolor"></a>
### [UO.InfoColor](DE-API-UO-InfoColor)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Protokolliert die Farbe des Objekts im Hexadezimalformat 0xHHHH. Ohne Argument wird lasttarget verwendet; Es gibt keinen Rückgabewert.

<a id="api-uo-inj2euo"></a>
### [UO.Inj2EUO](DE-API-UO-Inj2EUO)

[Konvertierung & Kompatibilität](DE-UO-Topic-conversion-compatibility)

Konvertiert 32-Bit serial in Literalnotation mit Basis 26 (A=0). Serial=0 ergibt „A“. Die Umkehrfunktion ist EUO2Inj.

<a id="api-uo-inparty"></a>
### [UO.InParty](DE-API-UO-InParty)

[Gruppe](DE-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-int"></a>
### [UO.Int](DE-API-UO-Int)

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-int2hex"></a>
### [UO.Int2Hex](DE-API-UO-Int2Hex)

[Konvertierung & Kompatibilität](DE-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-invitetoparty"></a>
### [UO.InviteToParty](DE-API-UO-InviteToParty)

[Gruppe](DE-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-isfemale"></a>
### [UO.IsFemale](DE-API-UO-IsFemale)

[Charakter](DE-UO-Topic-character)

true wenn für den ausgewählten Charakter oder die ausgewählte Kreatur die weibliche Geschlechtsflagge gesetzt ist; andernfalls false.

<a id="api-uo-isflying"></a>
### [UO.IsFlying](DE-API-UO-IsFlying)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-isfrozen"></a>
### [UO.IsFrozen](DE-API-UO-IsFrozen)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-ishouse"></a>
### [UO.IsHouse](DE-API-UO-IsHouse)

[Multis & Häuser](DE-UO-Topic-multis-houses)

Gibt true zurück, wenn das angegebene Objekt ein Mehrfachobjekt ist (Haus, Schiff oder eine andere Struktur mit mehreren Kacheln), andernfalls false.

<a id="api-uo-ismovable"></a>
### [UO.IsMovable](DE-API-UO-IsMovable)

[Gegenstände](DE-UO-Topic-items)

Gibt true zurück, wenn das angegebene Objekt beweglich ist, andernfalls false .

<a id="api-uo-isparalysed"></a>
### [UO.IsParalysed](DE-API-UO-IsParalysed)

[Charakter](DE-UO-Topic-character)

Liest den registrierten Wert des aktuellen Zeichen-/Clientstatus oder der aktuellen Laufzeit. Der Typ wird in der Signatur angegeben; Verwenden Sie zum Schreiben die entsprechende Set-Methode, sofern diese registriert ist.

<a id="api-uo-isparalyzed"></a>
### [UO.IsParalyzed](DE-API-UO-IsParalyzed)

[Charakter](DE-UO-Topic-character)

true, wenn der ausgewählte Charakter oder die ausgewählte Kreatur gelähmt (eingefroren) ist; andernfalls false.

<a id="api-uo-isrunning"></a>
### [UO.IsRunning](DE-API-UO-IsRunning)

[Bewegung](DE-UO-Topic-movement)

true wenn der ausgewählte Charakter oder die ausgewählte Kreatur gerade läuft; andernfalls false.

<a id="api-uo-isyellowhits"></a>
### [UO.IsYellowHits](DE-API-UO-IsYellowHits)

[Charakter](DE-UO-Topic-character)

Gibt true zurück, wenn das angegebene Mobiltelefon einen gelben Gesundheitsbalken hat (der Unverwundbarkeit oder einen Sonderstatus anzeigt), andernfalls false .

<a id="api-uo-keypress"></a>
### [UO.KeyPress](DE-API-UO-KeyPress)

[Maus und Tastatur](DE-UO-Topic-mouse-keyboard)

Emuliert einen Tastendruck mithilfe des virtuellen Windows-Tastencodes. Die optionale Anzahl und Verzögerung geben die Anzahl der Wiederholungen und die Verzögerung nach jedem Drücken an: standardmäßig 1 und 105 ms. Press ist ein Alias ​​von KeyPress. Die Eingabe wird vom aktiven Betriebssystemfenster empfangen; Der Befehl selbst aktiviert den Client nicht.

<a id="api-uo-launch"></a>
### [UO.Launch](DE-API-UO-Launch)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Führt das externe Programm Dateiname mit Parametern aus

<a id="api-uo-light"></a>
### [UO.Light](DE-API-UO-Light)

[Sound & Visual Environment](DE-UO-Topic-sound-visual-environment)

Ändert die Beleuchtung im Spiel.

<a id="api-uo-lineid"></a>
### [UO.LineID](DE-API-UO-LineID)

[Journal](DE-UO-Topic-journal)

Gibt die Seriennummer (ID) des Lautsprechers aus dem letzten gefundenen Protokolleintrag zurück.

<a id="api-uo-lineindex"></a>
### [UO.LineIndex](DE-API-UO-LineIndex)

[Journal](DE-UO-Topic-journal)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-linename"></a>
### [UO.LineName](DE-API-UO-LineName)

[Journal](DE-UO-Topic-journal)

Gibt den Sprechernamen aus dem letzten gefundenen Protokolleintrag zurück.

<a id="api-uo-losoptions"></a>
### [UO.LOSOptions](DE-API-UO-LOSOptions)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

`LOSOptions` is no longer a state-only setting. `UO.CheckLOS(...)` consumes the current value on every check. The C# implementation evaluates the currently loaded ClassicUO map, land, static, multi and world-item tile data. Walls and impassable tiles block LOS; RunUO mode also respects `NoShoot`; POL can opt into `NoShoot` and window-through behavior with the flags above.

<a id="api-uo-mfgi"></a>
### [UO.MFGI](DE-API-UO-MFGI)

[Suchen](DE-UO-Topic-search)

Zeigt die aktuelle Liste der gefundenen serial über | an im Format 0xXXXXXXXX. Startet keine neue Suche.

<a id="api-uo-mobilecanberenamed"></a>
### [UO.MobileCanBeRenamed](DE-API-UO-MobileCanBeRenamed)

[Charaktere und Kreaturen](DE-UO-Topic-mobiles)

Gibt true zurück, wenn das angegebene Mobiltelefon umbenannt werden kann (z. B. Haustier oder Anhänger), andernfalls false .

<a id="api-uo-morph"></a>
### [UO.Morph](DE-API-UO-Morph)

[Client UI](DE-UO-Topic-client-ui)

Ändert den Körper Ihres Charakters in den angegebenen Typ.

<a id="api-uo-msg"></a>
### [UO.Msg](DE-API-UO-Msg)

[Sprache und Chat](DE-UO-Topic-speech-chat)

Gibt Text an den Server aus.

<a id="api-uo-opendoor"></a>
### [UO.OpenDoor](DE-API-UO-OpenDoor)

[Bewegung](DE-UO-Topic-movement)

Sendet eine Anfrage an den Server, die Tür für den Charakter zu öffnen.

<a id="api-uo-paralyzed"></a>
### [UO.Paralyzed](DE-API-UO-Paralyzed)

[Charakter](DE-UO-Topic-character)

Gibt true zurück, wenn der eigene Charakter derzeit gelähmt (eingefroren) ist, andernfalls false.

<a id="api-uo-partyacceptinvite"></a>
### [UO.PartyAcceptInvite](DE-API-UO-PartyAcceptInvite)

[Gruppe](DE-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partycanlootme"></a>
### [UO.PartyCanLootMe](DE-API-UO-PartyCanLootMe)

[Gruppe](DE-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partydeclineinvite"></a>
### [UO.PartyDeclineInvite](DE-API-UO-PartyDeclineInvite)

[Gruppe](DE-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partyleave"></a>
### [UO.PartyLeave](DE-API-UO-PartyLeave)

[Gruppe](DE-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-picking"></a>
### [UO.Picking](DE-API-UO-Picking)

[Gegenstände](DE-UO-Topic-items)

Gibt 1 zurück, wenn der Cursor des Clients ein ausgewähltes Element hält, andernfalls 0. Dies ist der Status des Übertragungsvorgangs, nicht der Status des Ziels.

<a id="api-uo-playwav"></a>
### [UO.PlayWav](DE-API-UO-PlayWav)

[Sound & Visual Environment](DE-UO-Topic-sound-visual-environment)

Spielt die WAV-Datei asynchron ab.

<a id="api-uo-predictedx"></a>
### [UO.PredictedX](DE-API-UO-PredictedX)

[Bewegung](DE-UO-Topic-movement)

Gibt die vorhergesagte X-Koordinate eines Zeichens basierend auf dem aktuellen Bewegungspfad zurück.

<a id="api-uo-predictedy"></a>
### [UO.PredictedY](DE-API-UO-PredictedY)

[Bewegung](DE-UO-Topic-movement)

Gibt die vorhergesagte Y-Koordinate eines Zeichens basierend auf dem aktuellen Bewegungspfad zurück.

<a id="api-uo-predictedz"></a>
### [UO.PredictedZ](DE-API-UO-PredictedZ)

[Bewegung](DE-UO-Topic-movement)

Gibt die vorhergesagte Z-Koordinate (Höhe) eines Zeichens basierend auf dem aktuellen Bewegungspfad zurück.

<a id="api-uo-press"></a>
### [UO.Press](DE-API-UO-Press)

[Maus und Tastatur](DE-UO-Topic-mouse-keyboard)

Emuliert einen Tastendruck mithilfe des virtuellen Windows-Tastencodes. Die optionale Anzahl und Verzögerung geben die Anzahl der Wiederholungen und die Verzögerung nach jedem Drücken an: standardmäßig 1 und 105 ms. Press ist ein Alias ​​von KeyPress. Die Eingabe wird vom aktiven Betriebssystemfenster empfangen; Der Befehl selbst aktiviert den Client nicht.

<a id="api-uo-proxyip"></a>
### [UO.ProxyIP](DE-API-UO-ProxyIP)

[Proxy](DE-UO-Topic-proxy)

Reports proxy state only. It deliberately does **not** return the game-server IP as a fake proxy address.

<a id="api-uo-proxyport"></a>
### [UO.ProxyPort](DE-API-UO-ProxyPort)

[Proxy](DE-UO-Topic-proxy)

Reports proxy state only and does not mirror the game-server port.

<a id="api-uo-questrequest"></a>
### [UO.QuestRequest](DE-API-UO-QuestRequest)

[Quests & Tugenden](DE-UO-Topic-quests-virtues)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-random"></a>
### [UO.Random](DE-API-UO-Random)

[Dateien / JSON / Daten](DE-UO-Topic-files-json-data)

Gibt eine zufällige Ganzzahl im Bereich 0..maxnumber zurück

<a id="api-uo-rename"></a>
### [UO.Rename](DE-API-UO-Rename)

[Charaktere und Kreaturen](DE-UO-Topic-mobiles)

Sendet eine Anfrage zum Umbenennen des Zeichens mobile in newName. Der Server entscheidet, ob eine Umbenennung zulässig ist. Der Befehl gibt nichts zurück.

<a id="api-uo-renamemobile"></a>
### [UO.RenameMobile](DE-API-UO-RenameMobile)

[Charaktere und Kreaturen](DE-UO-Topic-mobiles)

Sendet eine Anfrage an den Server, das angegebene Mobiltelefon umzubenennen.

<a id="api-uo-requeststats"></a>
### [UO.RequestStats](DE-API-UO-RequestStats)

[Charakter](DE-UO-Topic-character)

Sendet ein Statusanforderungspaket an den Server für das angegebene Mobiltelefon.

<a id="api-uo-resend"></a>
### [UO.Resend](DE-API-UO-Resend)

[Client & Verbindung](DE-UO-Topic-client-connection)

Aktualisiert mindestens die genauen Koordinaten des Charakters und auf vielen Shards auch die umliegenden Objekte.

<a id="api-uo-salute"></a>
### [UO.Salute](DE-API-UO-Salute)

[Sprache und Chat](DE-UO-Topic-speech-chat)

Führt eine Feuerwerksanimation (Emotion) für den Charakter durch.

<a id="api-uo-scanint"></a>
### [UO.ScanInt](DE-API-UO-ScanInt)

[Konvertierung & Kompatibilität](DE-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-set"></a>
### [UO.Set](DE-API-UO-Set)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

In dieser Implementierung werden nur drei benannte Einstellungen geändert: finddistance (Suchentfernung), grabdelay (Übertragsverzögerung in ms), equipfordress (Ausrüstungsmodus bei Dress). Beim Vergleich der Namen wird die Groß-/Kleinschreibung nicht beachtet. Numerische und String-Überladungen verwenden denselben Pfad; Die Zeichenfolge unterstützt 0x/0X, eine ungültige Zahl wird zu 0. Ein unbekannter Name ändert die Einstellungen nicht und verursacht keinen Fehler. Dies ist kein universeller Setter aller 310-Laufzeitwerte.

<a id="api-uo-setarextparams"></a>
### [UO.SetARExtParams](DE-API-UO-SetARExtParams)

[Charakter](DE-UO-Topic-character)

The values are no longer stored as inert runtime-only strings. C# passes them into the actual ClassicUO reconnect selection pipeline:

<a id="api-uo-setarm"></a>
### [UO.SetArm](DE-API-UO-SetArm)

[Charakter](DE-UO-Topic-character)

Merkt sich die Waffe, mit der der Charakter ausgerüstet ist, unter dem festgelegten Namen Name.

<a id="api-uo-setautobuydelay"></a>
### [UO.SetAutoBuyDelay](DE-API-UO-SetAutoBuyDelay)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Legt die Verzögerung (in Millisekunden) zwischen automatischen Käufen fest, die durch AutoBuy / AutoBuyEx ausgelöst werden.

<a id="api-uo-setautoselldelay"></a>
### [UO.SetAutoSellDelay](DE-API-UO-SetAutoSellDelay)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Legt die Verzögerung (in Millisekunden) zwischen automatischen Verkäufen fest, die durch AutoSell ausgelöst werden.

<a id="api-uo-setbadlocation"></a>
### [UO.SetBadLocation](DE-API-UO-SetBadLocation)

[Suchen](DE-UO-Topic-search)

Markiert eine Kartenkachel als unpassierbar für das Wegfindungssystem.

<a id="api-uo-setcatchbag"></a>
### [UO.SetCatchBag](DE-API-UO-SetCatchBag)

[Container](DE-UO-Topic-containers)

Bezeichnet einen Container als „Fangbeutel“ – alle vom Charakter erhaltenen Gegenstände (Beute, Tausch usw.) werden automatisch in diesen Container verschoben.

<a id="api-uo-setdefault"></a>
### [UO.SetDefault](DE-API-UO-SetDefault)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Der Befehl wird verwendet, um die Standardrune im Standard-Runbook festzulegen.

<a id="api-uo-seteasyuo"></a>
### [UO.SetEasyUO](DE-API-UO-SetEasyUO)

[Profile & Konfiguration](DE-UO-Topic-profiles-configuration)

Schreibt den Wert in die allgemeine EasyUO-Registrierung (nur Windows).

<a id="api-uo-setevent"></a>
### [UO.SetEvent](DE-API-UO-SetEvent)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Registers or removes a legacy C# event handler. Registration captures the current state and does **not** execute the handler immediately. Supported live events are `SeeNewPlayer`, `Death`, `ChangeHitPoints`, `ChangeMana`, and `ChangeStamina`; they are evaluated while the script yields through `UO.Wait`. `repeat=false/0` is one-shot and is automatically disabled after the first matching transition; `repeat=true/1` remains armed. For historical compatibility, a non-numeric third argument such as `'exec OnChange'` is treated as the handler name and enables repeating mode.

<a id="api-uo-seteventproc"></a>
### [UO.SetEventProc](DE-API-UO-SetEventProc)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Registers a repeating handler through the same live-state event engine as `UO.SetEvent`. `Procname=''` unregisters the event. Registration does not execute the handler immediately; the handler is evaluated on subsequent `UO.Wait` yields when the documented event transition occurs.

<a id="api-uo-setrec"></a>
### [UO.SetRec](DE-API-UO-SetRec)

[Aufnahme / Wiedergabe](DE-UO-Topic-record-playback)

`UO.SetRec()` is the one-shot recorder. It clears the previous recording, arms capture, then lets the next compatible legacy `UO.*` command execute normally while storing the command name together with its typed arguments. The recorder disarms immediately after that one capture; `UO.UseRec()` replays the saved action.

<a id="api-uo-setseason"></a>
### [UO.SetSeason](DE-API-UO-SetSeason)

[Sound & Visual Environment](DE-UO-Topic-sound-visual-environment)

Legt die Jahreszeit entsprechend der Jahreszeitennummer fest: 0 – Standard (aktuell) 1 – Frühling 2 – Sommer 3 – Herbst 4 – Winter 5 – Trostlosigkeit (Dürre)

<a id="api-uo-setshowz"></a>
### [UO.SetShowZ](DE-API-UO-SetShowZ)

[Client UI](DE-UO-Topic-client-ui)

Speichert die lokale Flagge showZ (0/1). Dieses Flag ist nicht mit dem Rendern verbunden: Der Befehl selbst beinhaltet keine Höhenanzeige. Es sollte nicht als aktiver Schalter UI beschrieben werden.

<a id="api-uo-setsilentmode"></a>
### [UO.SetSilentMode](DE-API-UO-SetSilentMode)

[Client UI](DE-UO-Topic-client-ui)

Controls automatic diagnostic output to the Info Window. When silent mode is disabled (`false`), Gump description/query helpers may both return their data and mirror the lines into the Info Window. When silent mode is enabled (`true`), those helpers return data without automatic Info Window output.

<a id="api-uo-setstatlockstate"></a>
### [UO.SetStatLockState](DE-API-UO-SetStatLockState)

[Charakter](DE-UO-Topic-character)

Sendet eine Anfrage an den Server, den Sperrstatus der Eigenschaften eines Charakters zu ändern.

<a id="api-uo-setstatstate"></a>
### [UO.SetStatState](DE-API-UO-SetStatState)

[Charakter](DE-UO-Topic-character)

Alias ​​​​für SetStatLockState .

<a id="api-uo-shardname"></a>
### [UO.ShardName](DE-API-UO-ShardName)

[Client & Verbindung](DE-UO-Topic-client-connection)

Gibt den Namen des Shards zurück, mit dem der Charakter aktuell verbunden ist (oder zuletzt verbunden war).

<a id="api-uo-shutdownwindows"></a>
### [UO.ShutdownWindows](DE-API-UO-ShutdownWindows)

[Konvertierung & Kompatibilität](DE-UO-Topic-conversion-compatibility)

Ein registrierter kompatibler Name, dessen Ausführung in ClassicUO ausdrücklich verboten ist: löst NativeSubrutineException aus. Windows lässt sich nicht herunterfahren. Nicht als Befehl zum Herunterfahren des Betriebssystems verwenden.

<a id="api-uo-snap"></a>
### [UO.Snap](DE-API-UO-Snap)

[Client UI](DE-UO-Topic-client-ui)

Speichert einen Snapshot des Clients über TakeScreenshot. Ohne Argumente werden der Standardname, quality=100 und includeUi=1 ausgewählt. Qualität ist auf 1–100 beschränkt; includeUi bestimmt, ob die Schnittstelle aktiviert ist. Gibt das Ergebnis eines Client-Speichervorgangs zurück.

<a id="api-uo-snoop"></a>
### [UO.Snoop](DE-API-UO-Snoop)

[Fähigkeiten](DE-UO-Topic-skills)

Öffnet einen leeren Container, ähnlich wie bei Object, oder wird durch das Fadenkreuz angezeigt, wenn keine Parameter angegeben sind.

<a id="api-uo-sound"></a>
### [UO.Sound](DE-API-UO-Sound)

[Sound & Visual Environment](DE-UO-Topic-sound-visual-environment)

Spielt den Spielsound entsprechend der SND-Nummer ab.

<a id="api-uo-stealthcnt"></a>
### [UO.StealthCnt](DE-API-UO-StealthCnt)

[Fähigkeiten](DE-UO-Topic-skills)

Gibt die Anzahl der Schritte zurück, die der Charakter im Stealth-Modus zurückgelegt hat.

<a id="api-uo-stealthinfo"></a>
### [UO.ClientInfo](DE-API-UO-ClientInfo)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Returns information about the actual product version and embedded ClassicUO / BadNewbie / C# IDE runtime as `[productName, productVersion, clientPath]`. The version is sourced from the current C# IDE product version instead of the old hard-coded compatibility value `1.0`.

<a id="api-uo-Convert.ToString"></a>
### UO.Str

[Charakter](DE-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksanim"></a>
### [UO.TicksAnim](DE-API-UO-TicksAnim)

[Sound & Visual Environment](DE-UO-Topic-sound-visual-environment)

Gibt die gespeicherte Timer-Beschriftung in Zehntelsekunden zurück. In dieser Implementierung wird es insbesondere dann aktualisiert, wenn die Move()-Prüfung erfolgreich ist. Dies ist kein separater Animationsbildzähler.

<a id="api-uo-ticksuse"></a>
### [UO.TicksUse](DE-API-UO-TicksUse)

[Gegenstände](DE-UO-Topic-items)

Gibt die gespeicherte Bezeichnung UO.Timer zum Anwenden des Objekts zurück. Die Einheit ist eine Zehntelsekunde.

<a id="api-uo-togglefly"></a>
### [UO.ToggleFly](DE-API-UO-ToggleFly)

[Charakter](DE-UO-Topic-character)

Schaltet den Flugmodus für den Gargoyle-Charakter um.

<a id="api-uo-unsetarm"></a>
### [UO.UnsetArm](DE-API-UO-UnsetArm)

[Charakter](DE-UO-Topic-character)

Entfernt das gespeicherte Waffenset „Name“ aus dem Speicher.

<a id="api-uo-unsetcatchbag"></a>
### [UO.UnsetCatchBag](DE-API-UO-UnsetCatchBag)

[Container](DE-UO-Topic-containers)

Setzt den aktuellen „Fangsack“ zurück.

<a id="api-uo-usefromground"></a>
### [UO.UseFromGround](DE-API-UO-UseFromGround)

[Gegenstände](DE-UO-Topic-items)

Sucht nach einem Objekt des angegebenen Typs und der angegebenen Farbe auf dem Boden und verwendet es dann (double-Klick).

<a id="api-uo-useotherpaperdollscroll"></a>
### [UO.UseOtherPaperdollScroll](DE-API-UO-UseOtherPaperdollScroll)

[Charakter](DE-UO-Topic-character)

Öffnet die Charakterstatus-Schriftrolle (Charakterstatus, aus dem Paperdoll-Fenster) für das angegebene Mobiltelefon.

<a id="api-uo-useproxy"></a>
### [UO.UseProxy](DE-API-UO-UseProxy)

[Proxy](DE-UO-Topic-proxy)

Compatibility query for proxy mode. The current ClassicUO/C# embedded runtime does not expose a separate proxy transport, so this returns `0` rather than pretending the normal game connection is a proxy.

<a id="api-uo-userec"></a>
### [UO.UseRec](DE-API-UO-UseRec)

[Aufnahme / Wiedergabe](DE-UO-Topic-record-playback)

Replays the command and typed arguments stored by the `UO.SetRec()` recorder through the same legacy compatibility dispatcher. Replay does not consume the recording, so the same action can be executed repeatedly. If no valid recording exists, `UO.UseRec()` performs no action and reports the missing recording in a connected client.

<a id="api-uo-useselfpaperdollscroll"></a>
### [UO.UseSelfPaperdollScroll](DE-API-UO-UseSelfPaperdollScroll)

[Charakter](DE-UO-Topic-character)

Öffnet den Charakterstatus-Scroller (aus dem Paperdoll-Fenster) für den aktuellen Charakter.

<a id="api-uo-usevirtue"></a>
### [UO.UseVirtue](DE-API-UO-UseVirtue)

[Quests & Tugenden](DE-UO-Topic-quests-virtues)

Aktiviert die angegebene Tugend.

<a id="api-uo-version"></a>
### [UO.Version](DE-API-UO-Version)

[Diagnose und Selbstbeobachtung](DE-UO-Topic-diagnostics-introspection)

Prints the real C# product version from the active ClassicUO / BadNewbie / C# IDE client. The value is sourced from the live product-version bridge and is not a hard-coded compatibility placeholder.
